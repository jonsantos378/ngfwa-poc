# Rebuild runbook: ngfwa-poc on SSD Nodes

How to bring the Stage 1 pipeline (and the Stage 2 knowledge-base ingest) back up on a new SSD Nodes VPS. **No secrets go in this file.** Host IPs, API keys and passwords live in the gitignored `VPS-handoff.md` on the laptop and in Kubernetes Secrets on the cluster.

## What was torn down (Dec 1, 2026)

The POC was fully decommissioned to stop Confluent, AWS and Vultr charges.

| Component | State after teardown | Rebuild needed |
|---|---|---|
| GitHub repo, Actions workflow | Kept | No |
| GHCR images (`ngfwa-producer`, `ngfwa-consumer`, `ngfwa-agent`) | Kept | No, unless code changes |
| `k8s/` manifests | Kept; **producer and consumer set to `replicas: 0`** | Set back to 1 (step 9) |
| Vultr VPS (64.177.51.202) | Destroyed | Yes: new SSD Nodes VPS |
| Confluent S3 sink connector + DLQ topic `dlq-lcc-w7yrr9j` | Deleted | Yes |
| Confluent Kafka API keys (both) | Deleted | Yes |
| Confluent Basic cluster + topic `ngfwa-telemetry` | Deleted (teardown step) | Yes |
| Schema subject `ngfwa-telemetry-value` + SR API key | Deleted (teardown step) | Yes |
| Confluent AWS provider integration | Deleted (teardown step) | Yes |
| S3 bucket, IAM role, IAM policy | Deleted (teardown step) | Yes |
| Postgres data (`telemetry_events`, `kb_chunks`) | Lost with the VPS | No: telemetry is synthetic; `kb-ingest` rebuilds `kb_chunks` |

**The Confluent Cloud organization itself was deleted**, so a rebuild starts with a fresh Confluent sign-up: new organization, new environment, and a new Schema Registry endpoint URL.

If any teardown step was skipped, reuse that resource instead of recreating it.

## 0. Prerequisites

- SSD Nodes account; Confluent Cloud account; AWS account (us-east-1)
- **AWS account `jonsantos-lab` is on the Free plan, which expires Apr 10, 2027.** If you're rebuilding after that date, upgrade it to the Paid plan before then. If you don't, AWS closes the account and erases it 90 days later.
- Laptop with `ssh`, `git`, and optionally the `confluent` and `aws` CLIs
- Local clone of this repo

## 1. Provision the SSD Nodes VPS

- **Size:** at least 2 vCPU / 4 GB RAM. The workload requests are small (Postgres 256Mi to 512Mi, `kb-ingest` up to 768Mi, producer and consumer 128Mi each), but k3s plus Argo CD use about 1 GB on their own.
- **Disk:** 20 GB is workable but tight. Budget roughly 5 GB for the Postgres PVC, a few GB for k3s and Argo CD images, and the `ngfwa-agent` image, which carries the embedding model. Pick a larger disk if the price difference is small.
- **OS:** Ubuntu LTS.
- **Billing:** SSD Nodes advertises its lowest prices on multi-year terms and offers a 14-day money-back window. Check the term before buying. *(Pricing seen Dec 2026, unverified for your exact plan: 4 GB / 2-core / 20 GB listed at $4.99/mo against a $20/mo monthly price.)*
- Add your SSH public key at provisioning time.

Record the new IP in `VPS-handoff.md`, not here.

## 2. Harden the host

```bash
# Ubuntu, as root on the new VPS
apt update && apt -y upgrade
# Key-only SSH
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart ssh

# Firewall: SSH only from outside; allow k3s pod and service CIDRs internally
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow from 10.42.0.0/16
ufw allow from 10.43.0.0/16
ufw enable
```

Nothing else gets exposed. The Kubernetes API, Postgres and the Argo CD UI are reached through SSH tunnels. Also check whether SSD Nodes runs a provider-level firewall in its control panel, and confirm IPv6 is either firewalled the same way or disabled.

## 3. Install k3s

```bash
curl -sfL https://get.k3s.io | sh -
kubectl get nodes          # should show Ready
```

## 4. Recreate Confluent Cloud resources

Use the Console, or the CLI commands below. *(CLI syntax not verified against a specific CLI version; check with `--help`.)*

1. **Cluster:** create a **Basic** cluster on AWS us-east-1. Onboarding may default to **Standard**, which costs about $540/month in base charges. Make sure it's Basic.
2. **Topic:**
   ```bash
   confluent kafka topic create ngfwa-telemetry --partitions 6
   ```
3. **Schema:** register `schema/telemetry-value.avsc` as subject `ngfwa-telemetry-value`, with BACKWARD compatibility (the default).
   ```bash
   confluent schema-registry schema create --subject ngfwa-telemetry-value \
     --schema schema/telemetry-value.avsc --type avro
   ```
4. **API keys:** create one Kafka key scoped to the cluster, and one Schema Registry key scoped to Schema Registry only. Save both in `VPS-handoff.md` or a password manager. Never commit them.

## 5. Recreate the AWS side of the S3 sink

1. Create bucket `ngfwa-poc-telemetry-<aws-account-id>` in us-east-1, with Block Public Access on.
2. Create an IAM policy from `aws/confluent-s3-sink-policy.json`, replacing `<aws-account-id>`.
3. In Confluent, go to **Integrations → Provider integrations → AWS**. The wizard gives you the trust policy (Confluent's role ARN plus an external ID). Create the IAM role with that trust policy and attach the policy from the previous step. There are no AWS access keys anywhere.

## 6. Recreate the S3 sink connector

Add the **Amazon S3 Sink** connector to the cluster:

| Setting | Value |
|---|---|
| Topic | `ngfwa-telemetry` |
| Input format | AVRO |
| Output format | JSON |
| Partitioner | TimeBasedPartitioner, hourly |
| Flush size | 1000 |
| Authentication | IAM role (provider integration from step 5) |
| Tasks | 1 |

**Cost note:** the connector bills about $0.035 per task-hour plus $0.025/GB, which comes to roughly $0.85/day. Confluent keeps billing a **paused** connector, so to stop the charge you have to **delete** it.

## 7. Create the Secrets on the cluster

```bash
kubectl create namespace ngfwa-poc

kubectl -n ngfwa-poc create secret generic postgres-auth \
  --from-literal=POSTGRES_USER=ngfwa \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 24)" \
  --from-literal=POSTGRES_DB=ngfwa_poc
```

Build an env file from `templates/secret.example.yaml`, fill in the new Kafka and Schema Registry values, and set `DATABASE_URL` to the same Postgres password. Then:

```bash
kubectl -n ngfwa-poc create secret generic ngfwa-poc-secrets --from-env-file=ngfwa.env
shred -u ngfwa.env
```

## 8. Install Argo CD and point it at the repo

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server

# From your clone of this repo (copy argocd/application.yaml to the VPS, or apply through a tunnel)
kubectl apply -f argocd/application.yaml
```

Argo CD syncs `k8s/` from `main`. That brings up Postgres and runs `kb-ingest`, which rebuilds the knowledge base. The producer and consumer stay at 0 for now.

Reach the Argo CD UI through a tunnel:

```bash
ssh -L 8080:127.0.0.1:8080 root@<new-vps-ip> \
  'kubectl -n argocd port-forward svc/argocd-server 8080:443'
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

## 9. Turn streaming back on

Do this only once you want to start paying for Confluent usage again. Commit the change in Git. Don't use `kubectl scale`, because Argo CD's self-heal reverts it.

- `k8s/producer-deployment.yaml`: `replicas: 0` → `replicas: 1`
- `k8s/consumer-deployment.yaml`: `replicas: 0` → `replicas: 1`

```bash
git commit -am "Resume streaming: producer/consumer replicas 1" && git push
```

## 10. Verify

```bash
kubectl -n ngfwa-poc get pods                       # postgres, producer, consumer Running; kb-ingest Completed
kubectl -n ngfwa-poc logs deploy/ngfwa-consumer --tail=20
kubectl -n ngfwa-poc logs job/kb-ingest
```

```sql
-- via: ssh -t -L 15432:127.0.0.1:15432 root@<new-vps-ip> 'kubectl -n ngfwa-poc port-forward svc/postgres 15432:5432'
SELECT count(*), count(*) FILTER (WHERE is_anomaly) AS anomalies FROM telemetry_events;
SELECT count(*) FROM kb_chunks WHERE is_current;
```

- Confluent: topic throughput is about 10 msg/s, and Stream Lineage shows producer → topic → connector + consumer group.
- S3: objects appear under `topics/ngfwa-telemetry/year=…/month=…/day=…/hour=…/` once 1,000 records per partition have accumulated.

## Shutdown checklist (for next time)

1. Delete the S3 sink connector. Pausing it doesn't stop billing.
2. Set producer and consumer `replicas: 0` in Git.
3. Delete the Kafka API keys.
4. Optionally delete the Basic cluster. Its first eCKU is free, so the only remaining cost is retained storage.

## Gotchas learned

- Argo CD runs with `selfHeal: true`, so `kubectl scale` doesn't last. Change replica counts in Git.
- A paused Confluent connector still bills task-hours.
- Confluent onboarding can default to a Standard cluster. Choose Basic.
- Deleting the connector offers to delete its auto-created DLQ topic (`dlq-lcc-…`). That's safe; your data topic was created by hand and isn't included.
