# 8 · Duplicate prevention and concurrency

**Power Automate · Advanced** · [Course map](../README.md)

Idempotency means repeating the same operation leaves the intended business state unchanged. Two runs can both pass a simple existence check.

## Guided lab

1. Create a test ProcessingLog list with a unique single-line EventKey and a State choice of Started, Completed or NeedsReview.
2. Before sending an approval try to create a log item with key TrainingRequests-ID-v1 using the actual ID. Only the successful creator proceeds.
3. Replay the same key from two manual tests. Inspect failures to distinguish a duplicate from an outage. Update the successful log after processing.

## Check your work

Only one claim should succeed. A crash after sending can leave Started. Reconcile it against the approval history before retrying. This design alone cannot guarantee exactly one email.

## Interview practice

Why not just limit concurrency to one?

<details><summary>Compare your answer</summary>

Serial execution reduces overlap but later retries can still repeat an operation. A durable key persists across runs.

</details>

---

[Previous lesson](07-scopes-and-failure-handling.md) · [Next lesson](09-timeouts-and-escalation.md)
