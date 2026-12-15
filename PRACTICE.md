# Power Automate practice

[Back to the workshop](./README.md)

## Run two complete tests

Save and enable the flow first. Use your own mailbox for all notifications. Record the SharePoint ID before responding.

| Test | Reviewer action | Expected evidence |
|---|---|---|
| Create Course A through the app | Approve with “Budget confirmed” | Same ID, Approved, comment recorded, one decision email |
| Create Course B directly in the list | Reject with “Choose a later date” | Same ID, Rejected, comment recorded, one decision email |
| Edit Course A’s cost after the test | No action | No new run for this edit |

Refresh the app and compare both statuses with SharePoint. The edit test exposes a design limitation. A real system may need another approval if a cost changes.

## Diagnose a failed test

- **No run** — Verify the site, list and enabled state. Existing rows do not trigger a new flow.
- **Still running** — Open the approval action in run history. Check the assigned mailbox and pending approvals.
- **Wrong branch** — Inspect Outcome. Compare it to Approve, not Approved.
- **Update failed** — Verify the original list ID and required fields. Inspect the failed action before retrying to avoid duplicate messages.

Turn off the practice flow after testing. Before sharing a production version, define who can edit decisions and how overdue requests should be handled.
