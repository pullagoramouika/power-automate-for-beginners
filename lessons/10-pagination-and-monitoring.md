# 10 · Pagination and monitoring

**Power Automate · Expert** · [Course map](../README.md)

A successful query may return a partial page. Run counts alone cannot prove that every eligible record was processed.

## Guided lab

1. Build a fixture with known IDs in a small test list. Set Get items Top Count to 2 to simulate truncation.
2. Remove that cap and configure pagination where available. Compare returned IDs with the fixture and inspect action duration.
3. Track eligible, completed, failed and outstanding totals in a report. Test a deliberate omission.

## Check your work

For ten eligible records, seven completed and one failed must leave two outstanding. Avoid logging course details when an ID is enough.

## Interview practice

How do you find silent failures?

<details><summary>Compare your answer</summary>

Reconcile business records with run outcomes. Alert on overdue records, count mismatches and absent scheduled runs.

</details>

---

[Previous lesson](09-timeouts-and-escalation.md) · [Next lesson](11-solutions-and-ownership.md)
