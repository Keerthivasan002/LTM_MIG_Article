# LTM_MIG_Article

Migrate ServiceNow knowledge articles into Freshservice, including attachments and inline images.

## Setup

1. Copy `.env.example` to `.env` and fill in ServiceNow and Freshservice credentials.
2. Set `FS_FOLDER_ID` to an existing Freshservice solutions folder.
3. Put article `sys_id` values in `articles.xlsx` under the `SNOW_ARTICLE_SYS_ID` column.
4. Install dependencies and run:

```powershell
npm install
node migrate-sample.js
```

`.env` and `node_modules` are not committed. Successful rows are skipped on later runs; see `migration-results.csv` on your machine.


As Travis Randolph (SNAP Stakeholder / IT Administrator),
I want the ability to schedule Server Automation requests for a specific future date (Run On Date) and specify a dynamic Scream Test Period for Server Decommission requests,
So that GitHub issues and post-scream-test decommission tasks execute automatically on the exact required dates without manual tracking.  
​Configuration & Acceptance Criteria
​1. Service Catalog Form Updates (Server Automation Request)
​Added Run On Date field: Configured and visible across all request types within the Server Automation Request service item.
​Added Scream Test Period field: Configured and visible only when the request type is set to Server Decommission (options: 3, 7, or 31 days).  
​2. Workflow Logic (Run On Date & GitHub Issue Creation)
​Immediate Execution (Run On Date is blank/null): When a ticket is submitted without a Run On Date, the primary event-based workflow triggers immediately upon ticket creation to create the GitHub issue.
​Scheduled Execution (Run On Date is populated): When a Run On Date is selected, immediate execution is skipped. The Scheduled Workflow evaluates pending tickets daily and triggers GitHub issue creation on the exact date entered in the Run On Date field.
​3. Dynamic Scream Test Logic (Server Decommission Request Type)
​For Server Decommission requests, the workflow dynamically calculates the post-scream-test target date based on the selected Scream Test Period (3, 7, or 31 days):  
​If Run On Date is present: Target Date = Run On Date + selected Scream Test Period (3, 7, or 31 days).  
​If Run On Date is null (blank): Target Date = SR Created Date + selected Scream Test Period (3, 7, or 31 days).  
​Technical References
​Primary Workflow URL: [Paste Workflow URL here]
​Scheduled Workflow URL: [Paste Scheduled Flow URL here]