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


  Currently implementing the Change Request workflow for the Server Automation Request – VM Decommission request type, following the flow provided by Travis.
  
​Workflow Scope in Progress:
​Phase 1 (Initial Decom): Triggers on the specified Run On Date (or immediately if not set) to create a Change Request from the Phase 1 template and open an Initial Decom GitHub issue via FS Workflow Automator.
  
​Phase 2 (Finalize Decom): Uses the Phase 1 timing plus the selected Scream Test Period to create a Change Request from the Phase 2 template and open a Finalize Decom GitHub issue.
  
​Automation & Fallback Handling: Integrates Conductor to accept and close successful Change Requests, or route manual fallback tasks to the Commercial or Gov teams if automation fails, followed by additional server cleanup Service Request tasks after Phase 2.