# FAQ

### Do I need an Enterprise plan?

No, but the plan decides what you get. Enterprise gives full access logs with a seven-day backfill, Business gives a real-time stream with no backfill, Pro and Free give security events, meaning blocked requests only. If you need access logs and are on Pro, the answer is the plan rather than the tool. See [What your Cloudflare plan gives you](Plan-Coverage).

### I am on Business and the worker was down for two hours. Can I recover that?

No. Instant Logs is a stream with no backfill, so an outage is a permanent gap. Alert on the stream dropping, and record the gap so the archive's coverage stays honest.

### Does a valid hash chain mean my logs are complete?

No. It means nothing archived was altered, removed or reordered. Completeness is operational: it depends on the worker running, the plan exposing the data, and the zone being configured. See [What the hash chain proves](The-Hash-Chain).

### Can someone with database access rewrite history?

Someone who can write both the objects and the chain metadata can recompute a consistent chain. What prevents it is WORM on the object store, separation of duties, and recording the chain head somewhere outside the system. The mathematics is necessary and not sufficient.

### How long should I keep logs?

The default is 395 days, chosen because NIS2 asks for at least three months and thirteen is a safety margin. Your actual answer depends on your sector and contracts, and it cuts both ways: access logs contain IP addresses, so GDPR's storage limitation argues for the shortest period that satisfies your obligations. Decide it, write down the reasoning.

### Which storage providers work?

Any S3-compatible one. Garage locally for development, Hetzner Frankfurt and Contabo EU as documented production examples. Check that every provider in your failover list is in the EU, since a secondary elsewhere quietly undoes the data-residency property.

### What happens if my primary storage is down?

Secondaries are tried in order. Objects written during the outage live on the secondary, so know which provider holds what before you need to retrieve something in a hurry.

### Where are the Cloudflare API keys stored?

Encrypted at rest with AES-256-GCM under `RAINLOGS_KMS_KEY`. Back that key up separately from the database it protects: losing it means re-entering every credential.

### The scheduler interval is one minute. Am I pulling logs every minute?

No. That is how often the worker checks for zones that are due. The pull rate is hourly and the interval does not change it.

### What should I alert on?

Job failures, queue depth, `rainlogs-verify` failing, and **per zone** whether objects are still being written. A zone that silently stops archiving looks identical to a zone with no traffic, and that is the failure that surfaces a year later.

### Is it ready for production?

It is v0.9.3, so pre-1.0: configuration, API shapes and storage layout can still change. Pin the version, read release notes before upgrading, and verify the chain after any upgrade touching storage layout.

### Does this make me NIS2 compliant?

No tool does. It gives you retention, data residency and integrity evidence, which are three things an auditor will ask about. Your lawful basis, retention justification, access control and incident procedures are still yours. The [NIS2 page](https://fabriziosalmi.github.io/rainlogs/compliance/nis2) covers how the pieces map.
