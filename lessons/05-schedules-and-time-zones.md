# 5 · Schedules and time zones

**Power Automate · Intermediate** · [Course map](../README.md)

A scheduled flow checks outstanding work independently of new submissions. Time zone mistakes can shift the calendar day of a reminder.

## Guided lab

1. Make a scheduled copy of the report using Recurrence at 09:00 in India Standard Time. Disable it after testing.
2. Use the [expression sheet](../EXPRESSIONS.md) to compute a date key and an elapsed-time cutoff.
3. Add a Filter array on Created for pending rows older than 48 hours. Test the rule with fixed sample timestamps in Compose.

## Check your work

A request exactly 48 hours old fails a strict older-than condition. Test just before and after midnight. Use manual tests to avoid waiting two days.

## Interview practice

Are 48 hours the same as two business days?

<details><summary>Compare your answer</summary>

No. Business days need a working calendar with local weekends and holidays.

</details>

---

[Previous lesson](04-collections-and-summaries.md) · [Next lesson](06-routing-with-conditions-and-switches.md)
