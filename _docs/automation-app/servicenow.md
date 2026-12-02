---
layout: single
title: ServiceNow Setup
permalink: /automation-app/servicenow-setup/
last_modified_at: 2026-12-01T16:00:10+01:00
sidebar:
  nav: "aa"
toc: true
---

In this guide we will configure **Automation App** in ServiceNow to connect to Microsoft Azure. To complete this guide you must have the **admin** role in ServiceNow, and you must have completed the [Microsoft Azure Setup](/automation-app/azure-setup/).

All configuration is done in **Setup** in [Automation Workspace](/automation-app/workspace/).

## Open Setup

Open the **Automation App** in the Navigator of ServiceNow and click on **Automation Workspace**. Then click the **Setup** (wrench) icon in the rail.

![Setup](/assets/images/x_autps_azure_auto_ws_setup.webp)

Setup has four tabs:

- **Applications**: the connections to your Microsoft Entra app registrations.
- **Tenants**: your Microsoft Entra tenants.
- **Scheduled imports**: when your Automation Accounts are imported.
- **Automation Accounts**: settings for each Automation Account.

## Setup connection to Microsoft Azure

Select the **Applications** tab and click **New application registration**.

![New application registration](/assets/images/x_autps_azure_auto_ws_new_application.webp)

1. Select an existing **Tenant**, or enable **New tenant** and enter a **Tenant name** and the **Directory (tenant) ID** that you collected in the Azure setup.
2. Enter the **Application (client) ID**.
3. Select the **Authentication method**. See below.
4. Click **Save**.

Repeat this step for each app registration you want to connect. You can also create tenants on their own from the **Tenants** tab.

### Authenticate using a Secret

Select **Client secret** as **Authentication method** and paste in the secret that you created in Azure.

### Authenticate using a Certificate

Automation App does not create keystore records or upload keystore files. Before you configure the application, a ServiceNow administrator must create the Java Key Store record and upload the JKS file you created in the Azure setup using ServiceNow's native Certificates administration. See [Create the Java Key Store record](#create-the-java-key-store-record) below.

Then select **Java keystore (certificate)** as **Authentication method**.

1. Select the existing **Java keystore**.
2. Enter the **Certificate entry name (alias)** and the **Keystore password** as required.

> Notice: Saved secrets and passwords are never shown again. Leave the field empty when you edit an application to keep the saved value.

### Create the Java Key Store record

A ServiceNow administrator creates the keystore in the native Certificates module, for example **System Definition** -> **Certificates**:

1. Click **New** and enter a **Name** for the keystore.
2. Select **Java Key Store** as **Type** and enter the keystore password.
3. Attach the JKS file to the record and save it.

If your JKS file contains PKCS12 data, which is the case for files created with newer versions of keytool, ServiceNow may need an instance-wide MIME type mapping before it accepts the file. See [Keystore MIME configuration](#keystore-mime-configuration) below.

The keystore and its attachment are managed by your organization. They are not removed when Automation App is uninstalled. Before you remove them manually, review whether other integrations use them and whether retention requirements apply.

### Keystore MIME configuration

PKCS12 keystores with a `.jks` filename may require an instance-wide MIME mapping. Automation App does not create or modify system properties and never disables MIME validation.

#### Administrator setup

A ServiceNow administrator must complete these steps before uploading the keystore:

1. Open the System Properties (`sys_properties`) list and search for `glide.security.mime_type.extension_mapping`.
2. If the property does not exist, select the **Global** application and create a **String** property with:
   - **Name:** `glide.security.mime_type.extension_mapping`
   - **Value:** `jks=application/x-x509-key; format=der`
3. If the property already exists, preserve its other comma-separated mappings. Add the required entry only after reviewing any existing `jks` mapping. Do not create duplicate properties or duplicate/conflicting `jks` entries.
4. Verify that the property belongs to **Global**. Conflicting mappings, duplicate properties or wrong-scope records require manual administrator review; the app will not overwrite, move or delete them.
5. Keep `glide.security.file.mime_type.validation` enabled (`true`). Never disable it to make an upload succeed.

#### Instance-wide impact

This mapping persists independently of Automation App and affects every `.jks` upload on the instance, including genuine JKS containers. Review compatibility with other integrations and preserve unrelated mappings.

The mapping does not convert keystore formats or validate passwords, aliases or cryptographic contents. The app does not remove customer-managed mappings on uninstall.

#### Restore MIME validation

If MIME validation was disabled by an earlier release or another process, have an administrator investigate and restore the approved security configuration through normal change control. The app does not change it automatically.

## Test connection

Open the application and click **Test connection**.

![Test connection result](/assets/images/x_autps_azure_auto_ws_test_connection.webp)

You should now see that the connection was successful with HTTP status 200.

If you do not, the result shows the HTTP status and the error returned by Microsoft. Review the data you have entered and make sure that the app registration has been given sufficient access in Azure.

## Configure the scheduled import

When you save an application, a scheduled import is automatically created that runs once a day. The import keeps your instance up to date with the latest changes to Runbooks, runtime environments, Hybrid Worker Groups etc.

Select the **Scheduled imports** tab to see the scheduled imports, and click **Open schedule** to change when and how often the import runs. It is recommended to run the import daily.

This schedule is separate from the [stored-inventory assessment and event-queue processors](/automation-app/scheduled-processing/).

![Scheduled imports](/assets/images/x_autps_azure_auto_ws_scheduled_imports.webp)

To import an Automation Account right away, see [Import now](#import-now) below.

## Automation Account settings

Select the **Automation Accounts** tab to see all imported Automation Accounts with their discovery state and when they were last imported. Click **Settings** next to an Automation Account to configure it.

![Automation Account settings](/assets/images/x_autps_azure_auto_ws_account_settings.webp)

Change the settings and click **Save settings**.

### Select what is imported

Under **Discovery** select what is imported from the Automation Account:

- Import User Hybrid Worker Groups
- Import System Hybrid Worker Groups
- Import Certificates
- Import Modules
- Import Credentials
- Import Variables
- Import Jobs

Runbooks and runtime environments are always imported.

> If you do not enable **Import Jobs**, only jobs created from the current ServiceNow instance are shown. This is the recommended setup.

**Stage imported data for customer transforms** copies the imported data to import set tables, so you can use it in your own integrations, for example to populate the CMDB. Read more in [Import Set Staging](/automation-app/import-set-staging/).

### Import now

Click **Import now** and confirm to import the Automation Account immediately. The page shows the progress of the import.

### Configure Archiving

The purpose of archiving in the Automation App is to enable you to keep as much history as possible while minimising the time that sensitive data is stored.

All jobs in Microsoft Azure Automation are by default deleted after 30 days. Jobs in Automation App in ServiceNow are by default never deleted, so you can do detailed reporting on your automation success.

Under **Archiving**, select **Enable archiving** and enter the number of days before a job is archived in **Archive after days**.

When a job is archived the job record is retained, but all input and output data from the job is removed. This way you can continue to report on your automation success, while potentially sensitive data in the input or output of the job is removed.

### Debugging

Select **Enable debugging** under **Debugging** to write detailed logs for the Automation Account. Only enable this while troubleshooting.

### Repositories

Click **Repositories** next to an Automation Account to connect it to GitHub or Azure DevOps. Read more in [Source Control](/automation-app/source-control/).

## Remove a connection

To remove a connection to Azure, open the application on the **Applications** tab, click **Remove connection** and confirm. The connection and all data imported through it are removed from ServiceNow. Nothing is changed in Azure.

## Automation App Roles

Automation App comes with three roles with different levels of access to data and functionality.

| Role | Access |
| --- | --- |
| x_autps_azure_auto.read_only | The least privileged role. Can only read jobs and their output. |
| x_autps_azure_auto.user | Can open Automation Workspace and work with Runbooks, jobs, aliases and other assets. Cannot create, modify or remove applications, tenants or repository connections. |
| x_autps_azure_auto.admin | Includes the x_autps_azure_auto.user role, and can also create, modify and remove applications, tenants, repository connections and module health rules. |

What a user can do with a Runbook also depends on the permissions the Azure app registration has. See [Azure permissions in the workspace](/automation-app/workspace/#azure-permissions-in-the-workspace).

## Domain Separation

This app has full support for Domain Separation. The domain of Automation Accounts, Runbooks etc. follows the domain of the Application record that imported or created it.

For security reasons the app does not allow any data in the global domain by default. Instead it creates data in the default domain if no domain is specified. If you want to add an application in the global domain, set the system property **x_autps_azure_auto.allow_global_domain_data** to **true**.
