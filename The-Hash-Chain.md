# What the hash chain proves

Each archived object is hashed, and the hashes are linked:

```
ChainHash = SHA256(prevHash ∥ objectSHA256 ∥ jobID)
```

`rainlogs-verify` walks the chain independently and reports where it breaks.

That construction is the right one, and it is worth being precise about what it establishes, because a compliance conversation will eventually ask.

## What it does prove

**That an archived object has not been modified since it was archived.** Change one byte in a stored file and its SHA-256 changes, so its chain hash no longer matches what the next link recorded.

**That an object has not been removed from the middle of the sequence.** Each link commits to its predecessor, so a deletion breaks the chain from that point onward rather than closing over the gap.

**That the order is fixed.** The chain is a sequence, so objects cannot be reordered without detection.

This is the property NIS2 and forensic work actually want: **tamper evidence**. Not that tampering is impossible, but that it cannot be done quietly.

## What it does not prove

**That the archive is complete.** The chain covers what was archived. It says nothing about a request that was never collected because the worker was down, the plan did not expose it, or a zone was not configured. **Completeness is an operational property, not a cryptographic one.**

This is the misunderstanding worth guarding against: a valid chain is sometimes read as "the logs are complete and correct". It means the opposite of nothing, but it means something narrower.

**That the content is accurate.** The chain hashes what Cloudflare sent. If the upstream data was wrong, the chain faithfully preserves it.

**That an insider did not rewrite history.** Anyone who can write the storage **and** the chain metadata can recompute a consistent chain over altered data. What stops that is not the mathematics, it is:

- **WORM on the object store**, so the objects cannot be replaced even by someone with credentials
- **Separation of duties**, so the person who can write logs cannot silently reissue the chain
- **An external anchor**: recording the chain head somewhere outside the system, periodically. A hash published in a place the log operator does not control turns "the chain is consistent" into "the chain matches what was true last Tuesday"

The first is provided by the storage configuration. The other two are yours.

## Using it as evidence

1. **Verify on a schedule, not on demand.** A chain checked only when someone asks tells you about corruption long after it happened. Run `rainlogs-verify` regularly and alert on failure
2. **Record the head.** Keep a dated note of the current chain hash somewhere separate, ideally somewhere append-only that a different team controls
3. **Keep the verification output.** A dated report saying the chain verified is itself part of the evidence
4. **Document the coverage alongside it**, per [What your Cloudflare plan gives you](Plan-Coverage). Integrity plus documented coverage is a defensible position; integrity alone invites the completeness question you cannot answer

## Why it matters that verification is a separate CLI

`rainlogs-verify` audits the chain independently of the service that wrote it. That separation is what makes the verification worth anything: a system that only checks itself is asserting, not proving.

Run it from somewhere other than the machine that produced the archive, with read-only credentials, and the assertion becomes an audit.
