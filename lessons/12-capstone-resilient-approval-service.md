# 12 · Capstone resilient approval service

**Power Automate · Expert** · [Course map](../README.md)

Build a training approval service that routes costs, tracks decisions and gives an operator a way to recover stalled work.

## Guided lab

1. Combine the creation trigger, durable claim, cost rule, approval and outcome update. Keep notifications separate from the authoritative decision.
2. Add a scheduled report for overdue Started items and a recovery checklist covering evidence, owner and safe retry criteria.
3. Run the [assessment](../ASSESSMENT.md). Turn off practice flows and resolve open test approvals.

## Check your work

Demonstrate both decision branches, one duplicate and one timeout. Record every untested assumption, including connector access and late response handling.

## Interview practice

How would you recover an email failure after approval?

<details><summary>Compare your answer</summary>

Keep the decision, mark notification pending and retry just the notification after checking prior delivery. Do not issue another approval.

</details>

---

[Previous lesson](11-solutions-and-ownership.md) · [Final assessment](../ASSESSMENT.md)
