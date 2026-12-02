---
layout: single
title: Azure Automation Variables
permalink: /automation-app/variables/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

Azure Automation Variables are a powerful and secure way to store values in your Automation Account. The variables can be accessed from multiple Runbooks and centrally managed using **Automation App** and/or the **Azure Portal**.

You work with variables from the [Editor Tools](/automation-app/editor-tools/) panel in the Runbook editor in Automation Workspace.

## Create a new variable

1. Open a Runbook in [Runbook Manager](/automation-app/runbooks/) and click **Editor tools**.
2. Select the **Variables** category and click **Create variable**.
3. Enter a **Name** and an optional **Description**.
4. Enable **Encrypted** if the value is sensitive. An encrypted value can never be read again from ServiceNow, and a variable cannot be changed between encrypted and not encrypted later.
5. Enter the **Value (JSON)**, for example `"Hello World"`.
6. Click **Create variable**.

![Create a variable](/assets/images/x_autps_azure_auto_ws_create_variable.webp)

The variable is created in the Automation Account and can be used by all Runbooks in it.

## Accessing a Variable

1. Open **Editor tools** and select the **Variables** category.
2. Expand the variable you need.
3. Click **Insert** next to **Get-AutomationVariable** to insert the command at your cursor.

![Insert a variable](/assets/images/x_autps_azure_auto_ws_get_variable.webp)

Assign the result to a PowerShell variable, for example:

```powershell
$var = Get-AutomationVariable -Name "MyVariable"
```

## Updating a Variable

You can update a variable while the Runbook runs by inserting the **Set-AutomationVariable** command from **Editor tools**.

You can also change the value of the variable from the workspace:

1. Open **Editor tools**, select the **Variables** category and expand the variable.
2. Click **Modify**.
3. Enter the new value in **Value (JSON)** and click **Update Azure asset**.

![Modify a variable](/assets/images/x_autps_azure_auto_ws_modify_variable.webp)

The value is entered as JSON. Write text in quotes, for example `"Hello"`. Numbers (`42`), booleans (`true`), `null` and JSON objects are written without quotes.

For encrypted variables the current value is never shown. Enable **Replace encrypted value** to enter a new value. Otherwise the existing value is kept.

> Notice: The change takes effect immediately in Azure for all Runbooks that use the variable.

## Delete a variable

1. Open **Editor tools**, select the **Variables** category and expand the variable.
2. Click the trash icon next to **Modify** and confirm.

> Notice: Runbooks that use the variable will fail when they run until the variable is created again.
