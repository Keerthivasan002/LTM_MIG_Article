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

<table border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; width: 100%;"><tbody><tr><td style="background-color: #f3f5f7; width: 30%;"><strong>Alert Name</strong></td><td>{{alert.custom_field.alertname}}</td></tr><tr><td style="background-color: #f3f5f7;"><strong>Description</strong></td><td>{{alert.custom_field.description}}</td></tr><tr><td style="background-color: #f3f5f7;"><strong>Cluster</strong></td><td>{{alert.custom_field.cluster}}</td></tr><tr><td style="background-color: #f3f5f7;"><strong>Prometheus</strong></td><td>{{alert.custom_field.prometheus}}</td></tr><tr><td style="background-color: #f3f5f7;"><strong>Pod</strong></td><td>{{alert.custom_field.pod}}</td></tr></tbody></table>

Hi Chris, Travis and I are reviewing the CWT Decom setup and noticed there are two old templates (one each for Phase 1 and Phase 2). Could you share some context on why they were split originally and if there are any key differences between them? We're trying to see if we should consolidate them into a single template or build a brand-new one from scratch.

