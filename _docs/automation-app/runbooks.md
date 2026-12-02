---
layout: single
title: Runbooks
excerpt: "Create, edit, test, publish and run Azure Automation Runbooks from Automation Workspace"
permalink: /automation-app/runbooks/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true

---

With **Runbook Manager** in [Automation Workspace](/automation-app/workspace/) you can work with Runbooks directly from ServiceNow. All code is saved in your Azure Automation Account, and the expected input parameters etc. are automatically kept up to date in ServiceNow.

You can also work with Runbooks using the Azure Portal or an editor like Visual Studio Code. If you do, the scheduled import will inform ServiceNow of the changes. Before a job is started, Automation App also checks the Runbook's current parameters in Azure, so a job is never started with outdated input. You can also keep your Runbook code in Git and pull it into the editor. See [Source Control](/automation-app/source-control/).

## The list of Runbooks

Click the **Runbook Manager** (code) icon in the rail to open the list of Runbooks.

![List of Runbooks](/assets/images/x_autps_azure_auto_ws_runbooks.webp)

At the top you see the number of Runbooks in total, and how many are **Published**, **In edit** and **New**.

Use the filters to narrow the list:

- **Automation Account** limits both the numbers at the top and the list to a single Automation Account.
- **Search runbooks** finds Runbooks by name or Automation Account.
- **Type** and **State** narrow the list.

For each Runbook the list shows:

| Column | Description |
| --- | --- |
| State | **Published**, **Edit** or **New**. |
| Expected runtime | The average duration of the Runbook's completed jobs over the last 30 days. |
| Last completion | When ServiceNow last registered a completed job for the Runbook. |
| Last failure | When ServiceNow last registered a failed job for the Runbook. |
| Azure modified | When the Runbook was last modified in Azure. Changes that are only saved as a draft may not update this value. |

Hover over a value, or move to it with the keyboard, to see a description. Click the **Open** (eye) icon at the end of a row to open the Runbook.

## Create a Runbook

Click **Create Runbook** above the list.

![Create Runbook](/assets/images/x_autps_azure_auto_ws_create_runbook.webp)

1. Select the **Automation Account** for your Runbook. If you have already filtered the list to an Automation Account, it is selected for you.
2. Select a **Runtime Environment**. The list shows the runtime environments discovered in the Automation Account with their language and version, for example *PowerShell-7.2* or *Python-3.10*. PowerShell 5.1, PowerShell 7.x and Python 3 are supported.
3. Enter a **Runbook name**, for example "Hello-World", and optionally a **Description**.
4. Click **Create Runbook**.

The Runbook is created in Azure as a new, empty draft and opens in the editor. Azure may add a default header, for example `#!/usr/bin/env python` for Python Runbooks.

> Notice: If a runtime environment is missing from the list, run an import of the Automation Account from [Setup](/automation-app/servicenow-setup/#configure-the-scheduled-import). Read more in [Runtime Environments](/automation-app/runtime-environments/).

## Edit a Runbook

Open the Runbook from the list. A published Runbook is shown read-only.

> Notice: You can only edit PowerShell and Python Runbooks in ServiceNow. Graphical Runbooks are shown read-only.

Click **Edit**. Azure will now create a draft of the Runbook, or reuse the draft if one already exists. Wait until the editor becomes editable. Entering edit mode never publishes anything.

![Edit a Runbook](/assets/images/x_autps_azure_auto_ws_editor.webp)

In the editor we will now enter the PowerShell code that we want Azure Automation to run when we start a new Job from the Runbook. Here is some sample code that we will use as an example:

```powershell
Param(
  [string]$testInput
)
$ErrorActionPreference = "Stop"
try {
  Write-Verbose "Runbook started"
  $output = @{'result' = $testInput
              'error' = ''
  }
} catch {
  $output.error = "Runbook failed"
  Write-Verbose "Runbook failed"
  throw
} finally {
  Write-Output $output | ConvertTo-Json
  Write-Verbose "Runbook completed"
}
```

In the above example we require one input which is of type "string". We set the error action preference of the Runbook to stop, so PowerShell stops processing if an error is thrown. We then wrap our code in a try, catch and finally block. This is not mandatory, but it is recommended because it makes the Runbook easier to manage.

We use Write-Verbose and Write-Output. For a complete list of output streams and how to use them, refer to the Azure Automation documentation. Notice that we output an object as JSON. This makes it easier to handle the output in ServiceNow once the job has completed.

While you type in a PowerShell Runbook, the editor suggests cmdlet names, and after a cmdlet and a dash it suggests the cmdlet's parameters. Use the [Editor Tools](/automation-app/editor-tools/) to insert cmdlets, variables, credentials, certificates, other Runbooks and templates.

### Save the draft

Click **Save draft** to save your changes to the draft in Azure. Saving does not publish the Runbook or start a job.

> Notice: **Test draft**, **Publish** and **Refresh** are disabled while you have unsaved changes. Save your draft first.

### Compare with the published version

Click **Compare** to see the published version and your current draft side by side. The comparison includes changes you have not saved yet. Nothing is saved or published when you compare.

![Compare draft and published version](/assets/images/x_autps_azure_auto_ws_compare.webp)

## Test a Runbook

You can test the draft of a Runbook before you publish it.

1. Save your draft.
2. Click **Test draft**.
3. Fill out the input parameters. Required parameters are marked.
4. Under **Run on**, select **Azure** or a **Hybrid Worker Group**.
5. Click **Run test**.

![Test a draft](/assets/images/x_autps_azure_auto_ws_test_runbook.webp)

The job view opens and shows the progress of the test job. It refreshes every five seconds until the job has finished.

![Test job output](/assets/images/x_autps_azure_auto_ws_test_output.webp)

The **Input** section shows the parameters that were submitted to the job. The **Output** section shows all output streams from the job. **Extracted output variables** shows the JSON values found in the output as output variables.

Outputting JSON is the recommended way of working with output and makes it easier to build your flows in ServiceNow.

Click **Editor** to return to the draft.

> Notice: A test job runs your code for real. Any effect on other systems must be rolled back manually. Avoid running several tests of the same Runbook at the same time.

## Publish a Runbook

When you are satisfied with the draft, click **Publish** and confirm. This makes the saved draft the active version that is used for all future jobs. Publishing does not start a job.

![Publish a Runbook](/assets/images/x_autps_azure_auto_ws_publish.webp)

> Notice: It is only when you publish that the Runbook used by jobs is updated in Azure. You can save the draft as often as you like without affecting the published version.

## Run a Runbook

Running a Runbook, also referred to as starting a "job", can be done directly from the editor of a published Runbook.

1. Open the Runbook and click **Run**.
2. Fill out the input parameters.
3. Under **Run on**, select **Azure** or a **Hybrid Worker Group**.
4. Click **Run** to start the job.

![Run a Runbook](/assets/images/x_autps_azure_auto_ws_run_runbook.webp)

Before the job is started, Automation App checks the Runbook's parameters in Azure. If someone has changed them since you opened the dialog, the dialog is updated and you are asked to confirm again. Values you have entered are kept where they still fit.

You can follow the job in the job view, or later under [Jobs](/automation-app/jobs/).

## Runbook properties

Click **Properties** to change the Runbook's:

- **Description**.
- **Enable verbose output** and **Enable progress output**. Verbose output is not captured by default. It is recommended to enable it only while testing.
- **Create incident on failure** and the **Incident template** used. When enabled, an Incident is created automatically if a job of the Runbook fails.

Click **Update properties** to save the properties. This does not change the Runbook's code.

![Runbook properties](/assets/images/x_autps_azure_auto_ws_properties.webp)

## Delete a Runbook

Click **Delete** in the editor and confirm to delete the Runbook in Azure. When Azure has confirmed the deletion, the Runbook is also removed from ServiceNow.

**Delete** is only available when the Runbook has no unsaved changes, when the Azure application is allowed to delete Runbooks and when your ServiceNow role allows it.

> Notice: Deleting a Runbook also deletes it in Azure and cannot be undone. Your ServiceNow administrator controls who is allowed to delete Runbooks.
