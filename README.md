# Power Automate for beginners

**Training request workshop · 3 of 3**

[1. SharePoint Online](https://github.com/pullagoramouika/sharepoint-online-for-beginners) → [2. Power Apps](https://github.com/pullagoramouika/power-apps-for-beginners) → **3. Power Automate**

## Automate a training approval

A **trigger** starts a flow. An **action** performs a task. A **condition** chooses a path using a result from an earlier action.

You need the [practice list](https://github.com/pullagoramouika/sharepoint-online-for-beginners), access to [Power Automate](https://make.powerautomate.com), and permission to use SharePoint, Approvals and Outlook. The app is optional. Use fictional data and your own test mailbox for every recipient.

### 1 · Start once per request

Create an **Automated cloud flow** named **Training review**. Choose SharePoint **When an item is created**. Select your practice site and TrainingRequests. A creation trigger avoids starting another approval when the flow updates the item.

### 2 · Ask for a decision

Add **Start and wait for an approval**. Choose **Approve/Reject – First to respond**. Assign it to yourself. In the title, type “Training request” and insert ID and Title from the trigger using dynamic content. Include CourseDate and Cost in Details.

### 3 · Write back to the same item

Add a Condition comparing **Outcome** from the approval to the text **Approve**. Add a SharePoint **Update item** action in each branch.

| Field | Yes branch | No branch |
|---|---|---|
| Site and list | Same as trigger | Same as trigger |
| Id | Trigger ID | Trigger ID |
| Title, CourseDate, Cost | Original trigger values | Original trigger values |
| Status Value | Approved | Rejected |
| ReviewNotes | Responses Comments | Responses Comments |

The approval ID identifies a decision. The SharePoint ID identifies the row to update. Select the latter. Comments may create an **Apply to each** loop because responses are a collection. Keep the update inside that loop for this single reviewer.

### 4 · Notify and test

After each branch’s update, outside any response loop but inside the branch, add **Send an email (V2)** to your own mailbox. Include the course title, decision and trigger’s Link to item. Save the flow. Create a fresh request and respond from **Approvals**. Check run history, the original list item and your inbox.

[Run the end-to-end tests](./PRACTICE.md) · [Microsoft approval tutorial](https://learn.microsoft.com/en-us/power-automate/modern-approvals)

---

[More from Mounika Pullagora](https://github.com/pullagoramouika)
