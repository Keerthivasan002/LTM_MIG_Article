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


  ​Hi Kelly,
  
​Following up on our previous update regarding the Counselor Name 1 ID and Counselor Name 2 ID fields created in Sandbox (Test Ticket #73461).
  
​Please let us know whenever you get a chance to validate the changes. If we don't hear back by the end of the week, we'll assume everything looks good on your end and go ahead with closing this ticket—of course, feel free to reach back out anytime if anything comes up.
​Thanks,
Keerthi