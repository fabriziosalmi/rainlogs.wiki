# Operating it

## Secrets that have no safe default

```bash
RAINLOGS_KMS_KEY=      # AES-256-GCM key encrypting Cloudflare API keys at rest
                       # openssl rand -hex 32   (exactly 64 hex chars)
RAINLOGS_JWT_SECRET=   # openssl rand -hex 32
```

`RAINLOGS_KMS_KEY` is the one to think about carefully: it encrypts your customers' Cloudflare API keys in the database. Losing it means those credentials are unrecoverable and have to be re-entered; leaking it means the encryption at rest was decorative. Treat it as the most sensitive value in the deployment, and back it up somewhere separate from the database it protects.

The example file also ships `changeme` for PostgreSQL and Redis and a zeroed `GARAGE_RPC_SECRET`. Those are development values. Generating your own is step one of any real deployment.

## Retention

```bash
RAINLOGS_WORKER_LOG_RETENTION_DAYS=395
```

The comment in the file explains the choice: NIS2 asks for at least three months, and thirteen is the safety margin. That default is deliberately generous.

Two things to decide rather than inherit:

**Your actual obligation.** Sector rules, contracts and national implementations vary, and 395 days is a sensible default rather than your answer.

**GDPR's storage limitation.** Access logs contain IP addresses, which are personal data. Keeping them longer than you can justify is a compliance problem in the opposite direction from keeping them too briefly. The right retention is the shortest period that satisfies your obligations, written down with the reasoning.

## Storage

Development runs against **Garage** locally. Production is any EU S3-compatible provider, with Hetzner Frankfurt and Contabo EU given as worked examples:

```bash
RAINLOGS_S3_ENDPOINT=https://fsn1.your-objectstorage.com
RAINLOGS_S3_REGION=eu-central-1
```

Multi-provider failover exists: if the primary is unreachable, secondaries are tried in order. Two notes on that.

**Failover is for availability, not durability.** Objects written to a secondary during an outage live there. Know which provider holds what, or the retrieval you need in a hurry becomes an investigation.

**Residency applies to every provider in the list.** A secondary outside the EU quietly undoes the sovereignty property that motivated the whole deployment. Check the endpoints, not the company's headquarters.

## Worker tuning

```bash
RAINLOGS_WORKER_CONCURRENCY=10
RAINLOGS_WORKER_SCHEDULER_INTERVAL=1m   # checks for due zones; does not change the 1h pull rate
RAINLOGS_CLOUDFLARE_MAX_WINDOW_SIZE=1h
RAINLOGS_CLOUDFLARE_REQUEST_TIMEOUT=30s
```

The comment on the scheduler interval is worth reading twice: it controls **how often the worker looks for due zones**, not how often logs are pulled. Lowering it does not give you fresher data, it gives you a busier loop.

Concurrency is the knob for a large estate. Raise it and watch Cloudflare's rate limits and your own queue depth together.

## What to watch

Prometheus metrics and structured logs are exposed. The four alerts worth having:

| Signal | Why |
| --- | --- |
| **Job failures rising** | Cloudflare API trouble, or credentials expiring |
| **Queue depth growing** | The worker is not keeping up, and on Business plans backlog means loss |
| **No objects written for a zone** | The quietest and worst failure: a zone that stopped archiving looks exactly like a zone with no traffic |
| **`rainlogs-verify` failing** | Chain break. Investigate before anything overwrites the context |

The third deserves a per-zone alert rather than an aggregate. A total object count that stays healthy while one zone silently stops is the failure that surfaces a year later, in front of an auditor.

## It is v0.9.3

Pre-1.0, which is a statement about the interface as much as the behaviour: configuration, API shapes and storage layout may still change. Pin the version you deployed, read the release notes before upgrading, and verify the chain after an upgrade that touches storage layout.

For an archive you intend to keep for thirteen months, the upgrade path matters more than it would elsewhere.

## The installer

```bash
curl -fsSL https://raw.githubusercontent.com/fabriziosalmi/rainlogs/main/install.sh | bash
```

Convenient, and it is a remote script into a shell on the host that will hold your log archive and your Cloudflare credentials. Read [`install.sh`](https://github.com/fabriziosalmi/rainlogs/blob/main/install.sh) first. Kubernetes manifests are provided for the production path, with Ingress, HPA and External Secrets.
