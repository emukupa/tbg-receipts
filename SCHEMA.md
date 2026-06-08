# Receipt schema

One prediction = one JSON file in `predictions/`, named
`YYYY-MM-DD-<short-slug>.json` (the date it was locked).

```jsonc
{
  "id": "2026-06-10-portugal-not-semifinals",  // = filename without .json
  "claim": "Portugal do not reach the semi-finals if Ronaldo starts >3 group matches.",
  "subject": "PT",            // FIFA/3-letter code or flag — what the call is about (nullable)
  "market": "reach-semifinals", // the falsifiable hook (free text)
  "confidence": 0.78,         // 0–1, the model's conviction at lock time
  "lockedAt": "2026-06-10T12:00:00Z", // ISO-8601 UTC; matches the commit time
  "sourceCommit": "abc1234",  // private-engine commit hash when the call was made
  "outcome": "pending",       // "pending" | "correct" | "wrong"
  "resolvedAt": null,         // ISO-8601 UTC, set once when graded
  "note": ""                  // optional context, added at resolution
}
```

This mirrors the `Prediction` contract in the private app (`@tbg/schema`'s zod
object ↔ `wcsim/schema.py` pydantic twin), so the same receipts can later power
the verified prediction cards on the site without reshaping the data.

**Rules**
- Files are append-only in spirit: create once `pending`, update once to a final
  `outcome`. Never rewrite the `claim`, `lockedAt`, or `sourceCommit`.
- One claim per file. Keep it falsifiable — a result must be able to prove it wrong.
