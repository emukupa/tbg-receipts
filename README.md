# The Beautiful Game — Receipts 🧾

Public, timestamped, append-only **predictions**. The deal is simple:

> Every call is committed here **before** the event, with a timestamp you can
> check. When the result lands, the `outcome` is updated in the open — **good or
> bad.** No quiet deletions, no edits after the fact.

This repo is the *proof layer*. The model, the data, and the app that produce the
calls live elsewhere — here you only get the locked prediction and its receipt, so
you can verify the claim was made when it says it was.

## How to verify a receipt

Each prediction is one JSON file in [`predictions/`](predictions/). To confirm it
wasn't backdated, check when its commit actually landed:

```bash
git log --diff-filter=A --format='%ci  %h' -- predictions/2026-06-10-portugal-not-semifinals.json
```

The commit time is the lock time. `sourceCommit` points at the private engine's
state when the call was made.

## The lifecycle

```
pending ──(result lands)──▶ correct   ✅
                         └─▶ wrong     ❌
```

A prediction is born `pending`. It is only ever updated **once** — to `correct`
or `wrong`, with a `resolvedAt` timestamp. That update is itself a public commit.

See [`SCHEMA.md`](SCHEMA.md) for the file format.

> "I show you the prediction, and I show you the receipt — good and bad."
