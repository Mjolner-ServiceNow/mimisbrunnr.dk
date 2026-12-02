---
layout: single
title: Aliases
excerpt: "Use aliases to run the right Runbook on each ServiceNow instance"
permalink: /automation-app/aliases/
last_modified_at: 2026-10-28T10:00:00+01:00
sidebar:
  nav: "aa"
toc: true
---

An **Alias** is a stable name for a Runbook that you can use in Flow Designer instead of selecting the Runbook directly. For each ServiceNow instance you map the alias to a Runbook and, optionally, a Hybrid Worker Group.

This lets you move your Flows between development, test and production instances without changing them, even when each instance uses its own Automation Account.

## The list of aliases

Click the **Aliases** (link) icon in the rail.

![List of aliases](/assets/images/x_autps_azure_auto_ws_aliases.webp)

The list shows each alias and the Runbook it points to on the current instance. The state tells you whether the alias is **Mapped**, has **No mapping** or has **Multiple mappings** on this instance.

Use **Search aliases** to find an alias.

## Create an alias

1. Click **New alias**.
2. Enter an **Alias name**, for example "Create-AD-User".
3. Click **Save alias**.

To rename an alias, open it and click **Edit alias**.

## Map an alias to a Runbook

Open the alias and click **Add mapping**.

![Alias mapping](/assets/images/x_autps_azure_auto_ws_alias_mapping.webp)

1. Enter the **Instance name** of the ServiceNow instance, for example "contosodev". The name of the current instance is suggested.
2. Select the **Automation Account** and the **Runbook**.
3. Optionally select a **Hybrid Worker Group**. If you leave it empty, the job runs in Azure.
4. Click **Save mapping**.

Repeat this for each of your instances. The alias detail shows all mappings, with the current instance highlighted. Click **Open mapping** to change a mapping.

> Notice: An alias can only have one mapping per instance. Changing a mapping changes which Runbook future Flow executions on that instance will run.

## Use an alias in Flow Designer

In Flow Designer, add the action **Automation App** -> **Start job from Alias** and select the alias. When the Flow runs, the action starts the Runbook that the alias is mapped to on the current instance. Read more in [Flow Designer](/automation-app/flow-designer/#start-a-job-from-an-alias).

## Delete an alias or a mapping

Open the alias and click **Delete alias**, or open a mapping and click **Delete mapping**, and confirm.

> Notice: Deleting an alias also deletes all its mappings. Flows that use the alias will fail until a new alias is created and mapped.
