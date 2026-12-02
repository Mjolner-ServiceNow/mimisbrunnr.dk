---
layout: single
title: Automation Workspace
excerpt: "The Automation Workspace is the home of Automation App in ServiceNow from version 4.0"
permalink: /automation-app/workspace/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

From version 4.0 **Automation Workspace** is the place where you work with Automation App in ServiceNow. It replaces the former **Runbook Manager** UI and brings runbooks, jobs, aliases, runtime environments, reporting and configuration together in one ServiceNow workspace.

![Automation Workspace](/assets/images/x_autps_azure_auto_ws_overview.webp)

## Open Automation Workspace

Open the **Automation App** in the Navigator of ServiceNow and click on **Automation Workspace**. The workspace opens in a new browser window.

![Open Automation Workspace](/assets/images/x_autps_azure_auto_ws_menu.webp)

You can also bookmark the workspace directly using the URL:

`https://<your-instance>.service-now.com/x/autps/x_autps_azure_auto_automation/home`

> Notice: You need the **x_autps_azure_auto.user** role to open Automation Workspace. Users with only the **x_autps_azure_auto.read_only** role can read jobs from the **Automation App** -> **Jobs** list in the Navigator. See [Automation App Roles](/automation-app/servicenow-setup/#automation-app-roles).

If the Navigator still shows an old name or link after an upgrade, refresh the Navigator.

## Navigating the workspace

Use the rail to the left to move between the different areas of the workspace.

| Icon | Area | What you can do |
| --- | --- | --- |
| Column chart | [Dashboard](/automation-app/reporting/) | Follow up on jobs, manual effort saved and lead time eliminated. |
| Code | [Runbook Manager](/automation-app/runbooks/) | Create, edit, test, publish and run runbooks. |
| Link | [Aliases](/automation-app/aliases/) | Map an alias to a runbook per ServiceNow instance for use in Flow Designer. |
| Clock | [Jobs](/automation-app/jobs/) | Follow up on jobs, their output and output variables. |
| Cube | [Runtime Environments](/automation-app/runtime-environments/) | See the runtime environments and packages in your Automation Accounts. |
| Heart | [Module & Cmdlet Health](/automation-app/runtime-environments/#module-and-cmdlet-health) | Find runtime environments that use deprecated or retired modules. |
| Wrench | [Setup](/automation-app/servicenow-setup/) | Configure applications, tenants, scheduled imports and Automation Accounts. |
| Information | Help & Support | Find contact information, documentation and the privacy policy. |

Each area keeps its own filters, search and paging while you work with it. When you open a record, for example a job, use the **Back** button inside the page to return to the list with your filters intact.

## Unsaved changes

The workspace warns you when you are about to leave a page with unsaved changes, for example a runbook draft or Automation Account settings.

> Notice: The warning covers navigation inside a page. Switching area using the rail or closing the browser tab is handled by ServiceNow and is not covered. Always save your work before switching area.

## Help & Support

Click the **Help & Support** icon at the bottom of the rail to find our support contact information, a link to this documentation and a link to our privacy policy.

![Help & Support](/assets/images/x_autps_azure_auto_ws_help.webp)

## Azure permissions in the workspace

The workspace checks what the Azure application connected to an Automation Account is allowed to do before it offers an action. If the application, for example, only has the **Reader** and **Automation Job Operator** roles in Azure, you can view and run published runbooks, but you will not be offered **Edit**, **Save draft**, **Publish**, **Delete** or **Test draft**.

When access is limited, a warning explains why at the top of the page. Click **Retry access** to check again, for example after you have changed a role assignment in Azure. Your editor content is kept.

Read more about the Azure permissions that the app needs in [Microsoft Azure Setup](/automation-app/azure-setup/#required-permissions).
