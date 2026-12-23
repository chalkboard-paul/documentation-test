\[Home](../../README.md)

# Updating Tableau from Databricks

Refresh a Tableau workbook or data source automatically once Databricks code has updated its source data, by adding a notebook as a task in a Databricks workflow.

## Overview

The notebook **Tableau API - List & Refresh Workbooks & Datasources** in our Production workspace folder can be added as a task in a workflow. It updates a Tableau workbook or data source after the code that refreshes the Databricks source data has finished.

- The notebook uses **widgets** to set the values of the Tableau resource you want to update.
- You set these values separately for each job, so one notebook can refresh many different workbooks and data sources.
- The Tableau access token is saved as a Databricks client secret under the author's profile.

This was implemented following the WDBI "How to" Confluence page (see [More information](#more-information)).

## Find the ID of your workbook or data source

Each job needs the ID of the Tableau workbook or data source it will refresh.

1. Open the notebook in the workspace.
2. Set the widget to list **workbooks** or **data sources**.
3. Run the notebook and copy the ID of the item you need.

> [!NOTE]
> When you run the notebook in the workspace to look up IDs, the defaults are already set for `api_version`, `secret_name`, `site_name` and `tableau_url`.

## Set up a job

1. Go to **Data Engineering > Job Runs > Create Job**.
2. Add a task linked to the notebook above.
3. In the task's **Parameters** section, click **JSON** and add or edit the following:

```json
{
  "api_version": "3.17",
  "secret_name": "xxx",
  "site_name": "xxx",
  "id_param": "THE ID OF YOUR WORKBOOK/DATASOURCE",
  "tableau_url": "xxx",
  "action": "PICK ONE OF THESE: Refresh Workbook, Refresh Datasource"
}
```

Replace the `xxx` placeholders and the upper-case text with your own values.

### Parameters

| Parameter | What to enter |
|:----------|:--------------|
| `api_version` | Tableau API version (currently `3.17`) |
| `secret_name` | Name of the Databricks secret holding the Tableau access token |
| `site_name` | Name of the Tableau site |
| `id_param` | ID of the workbook or data source to refresh |
| `tableau_url` | URL of the Tableau server |
| `action` | `Refresh Workbook` or `Refresh Datasource` |

> [!IMPORTANT]
> Choose exactly one `action`, and make sure it matches the type of ID in `id_param`. A workbook ID needs `Refresh Workbook`, and a data source ID needs `Refresh Datasource`.

## Access token

The Tableau access token is saved as a Databricks client secret on the author's profile. If a new token is needed, follow the Confluence instructions linked below.

## More information

These pages are on Confluence and need an account with access to the WDBI space.

- [WDBI "How to" page for updating Tableau from Databricks](https://jllbusinessintelligence.atlassian.net/wiki/x/AQDAK)
- [Instructions for creating a new Tableau access token and Databricks secret](https://jllbusinessintelligence.atlassian.net/wiki/x/PoBcDQ)
