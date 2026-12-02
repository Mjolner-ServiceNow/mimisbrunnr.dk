---
layout: single
title: Source Control
excerpt: "Pull Runbook code from GitHub or Azure DevOps into the Runbook editor"
permalink: /automation-app/source-control/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

If you keep your Runbooks in Git, you can link a PowerShell Runbook to a `.ps1` file in a repository and pull the file into the Runbook editor in [Runbook Manager](/automation-app/runbooks/).

Supported repositories:

- **GitHub** (github.com)
- **Azure DevOps Git** (dev.azure.com)

Code is only pulled from Git into the editor. Nothing is pushed back to Git, and nothing is saved, published or run until you do it yourself.

> Notice: GitHub Enterprise, other Git hosts and TFVC are not supported. This feature is not the same as the Source Control integration in Azure Automation, which can be used independently of Automation App.

## Prepare authentication

Public repositories can be read without authentication.

For a private repository, a ServiceNow administrator must create a **Basic Auth Configuration** in ServiceNow:

1. Create a personal access token (PAT) in GitHub or Azure DevOps that can only **read** the repository.
2. In ServiceNow, navigate to **System Web Services** -> **REST Message** -> **Basic Auth Configuration** and click **New**.
3. Enter a name, a username and the PAT as password. For Azure DevOps any non-empty username works.

> Notice: Everyone who can read a Runbook linked to the repository can read the linked file through this connection. Use a token that only has read access to the repositories you need.

## Add a repository connection

Repository connections are added per Automation Account. You need the **x_autps_azure_auto.admin** role.

1. In Automation Workspace, open **Setup** and select the **Automation Accounts** tab.
2. Click **Repositories** next to the Automation Account.
3. Click **New repository connection**.

![Repository connection](/assets/images/x_autps_azure_auto_ws_repository_connection.webp)

Fill out the form:

| Field | Description |
| --- | --- |
| Repository connection name | A name that makes sense to you. |
| Git provider | **GitHub** or **Azure DevOps Git**. |
| Repository HTTPS URL | The HTTPS URL of the repository, for example `https://github.com/contoso/runbooks`. |
| Default Git branch | The branch used unless a Runbook overrides it, for example `main`. |
| Allowed base folder | Runbooks can only be linked to files in this folder, for example `Runbooks`. |
| Native authentication profile | The Basic Auth Configuration created above, or **No authentication (public repository)** for public repositories. |
| Repository connection active | Clear it to stop the connection from being used. |

Click **Save repository connection**. Saving does not contact Git or Azure. You can add more than one connection to an Automation Account.

## Link a Runbook to a file

1. Open a PowerShell Runbook in Runbook Manager.
2. Click **Source control**.
3. Select the **Repository connection**.
4. Optionally enter a **Git branch override**.
5. Enter the **Repository .ps1 path**, including the file name, for example `Runbooks/Windows/Restart-Service.ps1`.
6. Click **Save repository binding**.

![Link a Runbook to a file](/assets/images/x_autps_azure_auto_ws_source_control.webp)

You can link a published Runbook without entering edit mode. The link does not change the Runbook.

## Pull code from Git

1. Open **Source control** in the Runbook.
2. Click **Check for Git updates**. The latest commit on the branch is read, and the file is shown next to your current editor content.
3. If the Runbook is published, click **Enter Edit** to create a draft.
4. Click **Load into editor**. If you have unsaved changes, you are asked to confirm that they are replaced.
5. Review the code and click **Save draft**.
6. Test and publish the Runbook as usual. See [Runbooks](/automation-app/runbooks/).

When you save a draft loaded from Git, Automation App records which commit the code came from, and whether you changed it before saving. **Matches last verified Git snapshot** tells you if your editor content still matches that commit. Click **Check for Git updates** again to look for newer commits.

If the commit could not be recorded after a successful save, click **Retry saved-draft verification**. This does not save the draft again.

## Limitations

- Only PowerShell Runbooks can be linked.
- Files must be UTF-8 text of at most 65,000 characters.
- Binary files, Git LFS files, symbolic links and submodules are not supported.
- A missing file, deleted branch or failed check never changes the code in your Runbook.
