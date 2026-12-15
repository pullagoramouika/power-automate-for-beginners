# 2 · Dynamic content and data types

**Power Automate · Foundations** · [Course map](../README.md)

Dynamic content carries earlier values into later steps. The expression editor lets you transform them. Text, numbers and objects require different handling.

## Guided lab

1. Build step 1 of the [workshop](../WORKSHOP.md). Add a Compose named CostRaw with the trigger Cost token.
2. Add another Compose with expression `greaterOrEquals(float(outputs('CostRaw')), 5000)`. Save and create a fresh item costing 5000.
3. Repeat at 4999. Use a required Number field so a missing amount cannot become a low-cost approval.

## Check your work

Expect true then false. If the expression fails, inspect the actual output type and action name before changing the formula.

## Interview practice

Why avoid comparing numeric strings?

<details><summary>Compare your answer</summary>

Text comparisons can sort by character. Convert validated amounts to numbers for numeric rules.

</details>

---

[Previous lesson](01-triggers-and-actions.md) · [Next lesson](03-approvals-and-conditions.md)
