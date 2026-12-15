# 11 · Solutions and ownership

**Power Automate · Expert** · [Course map](../README.md)

A solution packages related components. Connection references point to connections. Environment variables hold settings that change between environments.

## Guided lab

1. In a solution-enabled sandbox create a solution and add the test flow. Inventory connections, site URL, list and recipient configuration.
2. Configure supported environment variables and connection references. Export and import into a separate test environment if authorised.
3. Keep the imported flow off until all targets are verified. Record owner, backup owner, connection renewal procedure and rollback version.

## Check your work

Run one synthetic request against test resources only. Without import rights deliver a dependency matrix and mark deployment unverified.

## Interview practice

Does exporting a flow migrate the list?

<details><summary>Compare your answer</summary>

No. Provision the destination schema and verify permissions and connections before enabling the flow.

</details>

---

[Previous lesson](10-pagination-and-monitoring.md) · [Next lesson](12-capstone-resilient-approval-service.md)
