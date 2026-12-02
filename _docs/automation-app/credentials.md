---
layout: single
title: Azure Automation Credentials
permalink: /automation-app/credentials/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

Azure Automation Credentials are a powerful and secure way to store usernames and passwords in your Automation Account. The credentials can be accessed from multiple Runbooks and centrally managed using **Automation App** and/or the **Azure Portal**.

You work with credentials from the [Editor Tools](/automation-app/editor-tools/) panel in the Runbook editor in Automation Workspace.

## Create a new Credential

1. Open a Runbook in [Runbook Manager](/automation-app/runbooks/) and click **Editor tools**.
2. Select the **Credentials** category and click **Create credential**.
3. Enter a **Name**, an optional **Description**, the **Username** and the password.
4. Click **Create credential**.

The password is sent to Azure and is never stored or shown in ServiceNow.

## Accessing a Credential

1. Open **Editor tools** and select the **Credentials** category.
2. Expand the credential you need.
3. Click **Insert** next to **Get-AutomationPSCredential** to insert the command at your cursor.

![Insert a credential](/assets/images/x_autps_azure_auto_ws_get_credential.webp)

Assign the result to a PowerShell variable, for example:

```powershell
$cred = Get-AutomationPSCredential -Name "MyCredential"
```

## Updating a Credential

1. Open **Editor tools**, select the **Credentials** category and expand the credential.
2. Click **Modify**.
3. Change the **Description** or **Username**, or enter a **Replacement password (optional)**, and click **Update Azure asset**.

![Modify a credential](/assets/images/x_autps_azure_auto_ws_modify_credential.webp)

The current password is never shown. Leave **Replacement password (optional)** empty to keep it.

> Notice: The change takes effect immediately in Azure for all Runbooks that use the credential.

## Delete a Credential

1. Open **Editor tools**, select the **Credentials** category and expand the credential.
2. Click the trash icon next to **Modify** and confirm.

> Notice: Runbooks that use the credential will fail when they run until the credential is created again.
