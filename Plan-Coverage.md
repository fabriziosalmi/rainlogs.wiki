# What your Cloudflare plan gives you

RainLogs adapts to what your plan exposes. The difference between the tiers is not throughput, it is **what data exists to collect**.

| Plan | Method | What you archive | Backfill |
| --- | --- | --- | --- |
| **Enterprise** | Logpull API | Full access logs | Yes, Cloudflare's 7-day window |
| **Business** | Instant Logs, WebSocket | Full access logs | **No.** Real-time only |
| **Pro / Free** | Security Events | **Blocked requests only** | No |

## Why this is the first thing to check

**On Pro or Free you are not archiving an access log.** You are archiving WAF security events: the requests Cloudflare blocked. That is genuinely useful for security review and incident evidence, and it is silent about every request that was served normally.

If your obligation is phrased as retaining access logs, or if the question you expect to answer later is "who reached this endpoint and when", security events do not answer it. No amount of retention fixes a collection gap.

## Business: real-time only, which has a consequence

Instant Logs is a WebSocket stream: you receive what happens while you are connected. There is no backfill.

So **downtime is data loss**. If the worker is stopped for an hour, that hour is gone and cannot be recovered later, unlike Enterprise where the 7-day Logpull window forgives a short outage.

That makes two things more important on Business than they would otherwise be:

- **Uptime of the worker**, and an alert when the stream drops rather than a dashboard nobody reads
- **Knowing your gaps.** An archive with an unrecorded hole is worse than one with a documented hole, because you will only discover it when someone asks for that hour

## Enterprise: the seven-day forgiveness

Logpull lets you pull historical data within Cloudflare's retention window. That is the safety net: an outage shorter than seven days can be backfilled once the worker returns.

It is a window, not an archive. Past seven days, Cloudflare no longer has it either.

## What to do about a plan limitation

**Be explicit about what your archive contains.** Write it down where the auditor will find it: which zones, which method, which fields, and from what date. An archive whose coverage is documented is evidence; one whose coverage is assumed is a liability.

**If you need full access logs and are on Pro, the fix is the plan**, not the tool. That is worth knowing before evaluating whether RainLogs solves your problem, rather than after configuring it.

**Mixed estates are normal.** Zones on different plans get different methods, and that is handled automatically. Just remember that "all our zones are archived" then means different things for different zones.
