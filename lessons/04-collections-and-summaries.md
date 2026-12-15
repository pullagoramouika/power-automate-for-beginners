# 4 · Collections and summaries

**Power Automate · Intermediate** · [Course map](../README.md)

Get items returns a collection in value. Apply to each performs an action per row. A summary normally belongs outside that loop.

## Guided lab

1. In a separate manual flow add SharePoint Get items, using filter query `Status eq 'Pending'` on the workshop schema.
2. Use Select with value as input. Map Request to ID and Course to Title. Pass the result to Create HTML table.
3. Add one email to yourself after the table. Add a zero-row condition using `empty(body('Get_items')?['value'])` before Select to skip empty reports.

## Check your work

With only the original sample rows, expect one email with two courses. Many emails indicate the send action is inside a loop.

## Interview practice

Why filter before Select?

<details><summary>Compare your answer</summary>

Source filtering reduces transferred rows. Select changes the shape of records already returned.

</details>

---

[Previous lesson](03-approvals-and-conditions.md) · [Next lesson](05-schedules-and-time-zones.md)
