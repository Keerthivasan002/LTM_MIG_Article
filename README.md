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


  ​Moving to Next Year
Moving this ticket to next year as it is currently waiting for user approval (waiting for Kelly Brandt to validate the "Counselor Name 1 ID" and "Counselor Name 2 ID" fields in sandbox). 

Moving this ticket to next year. The Change Request workflow build is currently in progress in Sandbox, and we still need to complete UAT in Sandbox before moving it to Production.


Hi @Travis Randolph,
​I've updated the workflow to match the diagram—for Phase 1 (Initial Decom), it creates the Change Request from the Phase 1 template first and then opens the Initial Decom GitHub issue; for Phase 2 (Finalize Decom), it creates the Change Request from the Phase 2 template first and then opens the Finalize Decom GitHub issue. Please let me know if that looks good or if you'd like any adjustments.