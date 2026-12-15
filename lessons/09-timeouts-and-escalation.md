# 9 · Timeouts and escalation

**Power Automate · Advanced** · [Course map](../README.md)

An approval can remain unanswered. A cloud flow run has a finite lifetime. A timeout is a separate business state from rejection.

## Guided lab

1. In a test copy open the approval action settings and set Timeout to PT5M where supported. Add TimedOut to the practice Status choices.
2. Create a parallel branch after the approval configured to run only on timeout. Record TimedOut and notify yourself. Keep the decision branch success-only.
3. Leave a test unanswered and compare with a prompt approval. Check for outstanding approval tasks and close them before cleanup.

## Check your work

Only the timeout branch should run on expiry. For long processes persist state and correlate later responses in separate runs. Verify the current state before applying late decisions.

## Interview practice

Why avoid a month-long delay?

<details><summary>Compare your answer</summary>

The run duration limit includes waiting. A durable request and scheduled review can survive independent run lifetimes.

</details>

---

[Previous lesson](08-duplicate-prevention-and-concurrency.md) · [Next lesson](10-pagination-and-monitoring.md)
