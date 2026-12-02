---
layout: single
title: Upgrade Instructions
permalink: /automation-app/upgrade-instructions/
last_modified_at: 2026-12-01T16:00:10+01:00
sidebar:
  nav: "aa"
toc: true
---

As the customer contact you will be automatically notified once there is an update available. Reach out to us to get the customer contact updated.

Always start by upgrading your development or test system.

![Navigate to All under Available Apps](/assets/images/x_autps_azure_auto_menu_install_app.webp)

Go to **System Applications** -> **All Available Applications** -> **All**.

Search for **Automation App** and select the latest version and then click on Update.

The system will now update the **Automation App** to the selected version.

Once you have tested that everything works repeat this step for all your instances.

## Verify upgrade success

It is important to verify that no critical updates where skipped.

![Navigate to All under Available Apps](/assets/images/x_autps_azure_auto_menu_upgrade_history.webp)

Go to **Automation App** -> **Configuration** -> **Upgrade History**.

Open the latest record and verify that there are no important skipped records.

Make sure to resolve any conflicts if there are any. A conflict could arrise if an application file has been modified locally.

## Upgrading to version 4.0

Version 4.0 introduces [Automation Workspace](/automation-app/workspace/), which replaces Runbook Manager. Read the following before you upgrade.

### Before you upgrade

- Make sure nobody has unsaved work open in Runbook Manager.
- Check the permissions of your Azure app registrations. Version 4.0 also reads runtime environments and their packages, and can resume jobs suspended by a Hybrid Worker. If your app registrations have the **Contributor** role, no changes are needed. Otherwise see [Required permissions](/automation-app/azure-setup/#required-permissions).
- If your own scripts call **Get output variable** synchronously, note that the action now waits briefly when the variable is not found. Use it from a Flow.

### After you upgrade

1. Refresh the Navigator and open **Automation App** -> **Automation Workspace**.
2. Run an import of each Automation Account from **Setup** -> **Automation Accounts** -> **Settings** -> **Import now**, so runtime environments and packages are imported.
3. Verify that you can open a Runbook, start a test job and see the output on a development Automation Account.
4. Review the [Module & Cmdlet Health](/automation-app/runtime-environments/#module-and-cmdlet-health) report for deprecated modules.
5. Automation App no longer creates keystore records or uploads keystore files. A ServiceNow administrator must create new Java Key Store records in ServiceNow's native Certificates administration. See [Create the Java Key Store record](/automation-app/servicenow-setup/#create-the-java-key-store-record).
6. If `glide.security.file.mime_type.validation` was disabled by an earlier release or another process, have an administrator investigate and restore the approved security configuration through normal change control. The app does not change it automatically.

Existing Runbooks, jobs, Flows and Workflows continue to work. Runbooks created before 4.0 keep their Runbook type and are linked to their runtime environment at the next import.
