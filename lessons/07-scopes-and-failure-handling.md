# 7 · Scopes and failure handling

**Power Automate · Advanced** · [Course map](../README.md)

A Scope groups actions. Configure run after determines whether another action runs on success, failure, timeout or skip. A handled error can otherwise look like success.

## Guided lab

1. In an isolated manual flow create a Try scope containing Compose with expression `int('invalid')`. If design validation rejects it, pass invalid text from a trigger input instead.
2. Add a Catch scope configured after Try fails or times out. Log the run name and a short reason.
3. After Catch add a condition configured for succeeded and skipped. Inspect Try status and use Terminate with Failed on the error path. Test again with valid input.

## Check your work

Run history should show a skipped Catch on success and a recorded failure on invalid input. Never put raw confidential payloads into alerts.

## Interview practice

Which errors deserve retries?

<details><summary>Compare your answer</summary>

Temporary throttling or service outages may recover. Invalid data and permission failures require correction. Bound retries and check side effects.

</details>

---

[Previous lesson](06-routing-with-conditions-and-switches.md) · [Next lesson](08-duplicate-prevention-and-concurrency.md)
