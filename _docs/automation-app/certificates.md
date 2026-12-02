---
layout: single
title: Azure Automation Certificates
permalink: /automation-app/certificates/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

Azure Automation Certificates are a powerful and secure way to store certificates in your Automation Account. The certificates can be accessed from multiple Runbooks and centrally managed using **Automation App** and/or the **Azure Portal**.

You work with certificates from the [Editor Tools](/automation-app/editor-tools/) panel in the Runbook editor in Automation Workspace.

## Create a new certificate

1. Open a Runbook in [Runbook Manager](/automation-app/runbooks/) and click **Editor tools**.
2. Select the **Certificates** category and click **Create certificate**.
3. Enter a **Name** and an optional **Description**.
4. Under **Certificate file**, select a .cer, .der or .pem file.
5. Enable **Exportable** if the certificate should be exportable in Azure.
6. Click **Create certificate**.

![Create a certificate](/assets/images/x_autps_azure_auto_ws_create_certificate.webp)

The certificate is uploaded to Azure. The file is not stored in ServiceNow.

## Accessing a Certificate

1. Open **Editor tools** and select the **Certificates** category.
2. Expand the certificate you need.
3. Click **Insert** next to **Get-AutomationCertificate** to insert the command at your cursor.

Assign the result to a PowerShell variable, for example:

```powershell
$cert = Get-AutomationCertificate -Name "MyCertificate"
```

## Updating a Certificate

You can update the description of a certificate:

1. Open **Editor tools**, select the **Certificates** category and expand the certificate.
2. Click **Modify**.
3. Update the **Description** and click **Update Azure asset**.

To replace the certificate itself, delete it and create it again with the same name.

## Delete a Certificate

1. Open **Editor tools**, select the **Certificates** category and expand the certificate.
2. Click the trash icon next to **Modify** and confirm.

> Notice: Runbooks that use the certificate will fail when they run until the certificate is created again.
