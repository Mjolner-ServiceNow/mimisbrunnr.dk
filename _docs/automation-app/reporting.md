---
layout: single
title: Dashboard
excerpt: "Report on your automation success with the Automation Workspace dashboard"
permalink: /automation-app/reporting/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

Reporting on your automation success is key to keeping the momentum on your automation journey and to highlight the value that has been created.

## Open the dashboard

The dashboard is the first page you see when you open [Automation Workspace](/automation-app/workspace/). You can always return to it by clicking the **Dashboard** (column chart) icon in the rail.

![Dashboard](/assets/images/x_autps_azure_auto_ws_dashboard.webp)

## Filters

Use the filters at the top to focus the dashboard:

- **Automation Account** limits all figures to one Automation Account. Select **All accounts** to see everything.
- **Period** limits the jobs to the **Last 12 months** (default), **Last 6 months**, **Last 3 months**, **Last 30 days** or **Last 7 days**. The number of Runbooks is not affected by the period.

## Summary

At the top four figures summarise your automation:

- **Runbooks**: the current number of Runbooks.
- **Jobs**: the number of jobs in the period.
- **Manual effort saved**: the estimated time saved in the period.
- **Lead time eliminated**: the estimated waiting time removed in the period.

## Charts

### Job outcomes

**Monthly job outcomes** shows the number of jobs per month by status. **Job outcomes** shows the distribution of statuses for the whole period.

### Manual effort saved

Manual effort is the time that it would have taken a person to carry out the given task manually.

**Monthly manual effort saved** shows the trend over time, and **Manual effort saved by runbook** shows which Runbooks save the most time.

### Lead time eliminated

Eliminated lead time is the time that the requester no longer has to wait before the request is fulfilled.

In other words, it is the manual effort it would have taken to carry out the task manually, plus the time that the task would sit in a queue waiting for someone to pick it up.

**Monthly lead time eliminated** and **Lead time eliminated by runbook** show this over time and per Runbook.

### Drill down to the jobs

Click a bar, a slice or a value in a chart to open the matching jobs in [Jobs](/automation-app/jobs/). For example, clicking the **Failed** slice of **Job outcomes** shows the failed jobs in the selected period and Automation Account.

Each chart can also be shown as a table, which is useful if you prefer reading exact values or use a screen reader.

## Data source

The dashboard is based on the records in the **Jobs** table. Manual effort saved and lead time eliminated are only counted for **Completed** jobs, using the fields **Average manual time to complete** and **Average manual lead time to complete** on each job. Make sure these fields are filled with the correct estimates when the job is created in your [Flow](/automation-app/flow-designer/) or [Workflow](/automation-app/workflow/).

> Notice: The savings are estimates based on the values you provide, not measured time or money.
