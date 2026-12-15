# 6 · Routing with conditions and switches

**Power Automate · Intermediate** · [Course map](../README.md)

A condition splits a yes or no decision. A Switch selects one of several exact values. Each rule needs a defined fallback.

## Guided lab

1. Use the numeric condition from lesson 2 to label requests Standard or Finance in Compose. Keep recipients pointed at yourself.
2. Use a Switch on the label and record the chosen route. Put a review-required result in Default.
3. Test 4999, 5000, 5001 and an unknown label. Document the threshold as a sample policy.

## Check your work

The three amounts route Standard, Finance, Finance. Unknown must stop for review. Do not route malformed amounts as zero.

## Interview practice

Where should a changing threshold live?

<details><summary>Compare your answer</summary>

Use an access-controlled configuration source. Validate its value and record which policy was applied to each request.

</details>

---

[Previous lesson](05-schedules-and-time-zones.md) · [Next lesson](07-scopes-and-failure-handling.md)
