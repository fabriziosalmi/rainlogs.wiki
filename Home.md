# RainLogs Wiki

Collects Cloudflare logs, archives them to EU-sovereign S3-compatible storage with a tamper-evident hash chain, and keeps them for as long as your obligations require. Go, Apache-2.0, currently **v0.9.3**.

The [documentation site](https://fabriziosalmi.github.io/rainlogs/) is the reference: getting started, architecture, configuration, storage, deployment, the API reference and a NIS2 compliance page. This wiki covers three things you want settled before you rely on it.

## Pages

- **[What your Cloudflare plan gives you](Plan-Coverage)**: the collection method depends on your plan, and on Pro or Free what you archive is **not** an access log. Read this before anything else
- **[What the hash chain proves](The-Hash-Chain)**: it is genuinely good evidence of one thing and no evidence at all of another
- **[Operating it](Operating-It)**: secrets, retention, storage failover and what to watch
- **[FAQ](FAQ)**

## Reference

[Introduction](https://fabriziosalmi.github.io/rainlogs/guide/introduction) · [Getting started](https://fabriziosalmi.github.io/rainlogs/guide/getting-started) · [Architecture](https://fabriziosalmi.github.io/rainlogs/guide/architecture) · [Configuration](https://fabriziosalmi.github.io/rainlogs/guide/configuration) · [Storage](https://fabriziosalmi.github.io/rainlogs/guide/storage) · [Deployment](https://fabriziosalmi.github.io/rainlogs/guide/deployment) · [API reference](https://fabriziosalmi.github.io/rainlogs/guide/api-reference) · [NIS2](https://fabriziosalmi.github.io/rainlogs/compliance/nis2)

## The problem it solves

Cloudflare keeps Logpull data for **seven days**. Most retention obligations are measured in months or years. RainLogs pulls the data out before it expires and puts it somewhere you control, in a jurisdiction you chose, with evidence that nobody edited it afterwards.

The default retention is **395 days**, and the reasoning is written into the configuration: NIS2 asks for at least three months, and thirteen is the safety margin.

## Two things to be clear about

**Your plan determines what can be collected.** Enterprise gets full access logs with backfill, Business gets a real-time stream, Pro and Free get security events only. That last one is a meaningful limitation rather than a smaller version of the same thing. See [What your Cloudflare plan gives you](Plan-Coverage).

**This is a tool, not compliance.** It gives you retention, residency and integrity evidence, which are three of the things an auditor asks about. It does not decide your lawful basis, your retention period, who may read the archive, or whether your logs contain personal data that needs handling. Those remain yours.
