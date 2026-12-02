---
layout: single
title: Scheduled Processing
excerpt: "Configure stored-inventory assessment and understand the required event-queue processors"
permalink: /automation-app/scheduled-processing/
last_modified_at: 2026-12-01T10:43:07+01:00
sidebar:
  nav: "aa"
toc: true
---

## Daily stored-inventory assessment

**Assess stored module inventory** runs once daily at **02:00 UTC** and is enabled by default. It evaluates existing ServiceNow Runtime Environment/package inventory against the module-health lifecycle catalog and refreshes the stored health report. It does not collect Azure inventory, change Azure resources or start runbooks. Relevant inventory changes also queue reassessment independently of this daily schedule.

An administrator can open **System Definition > Scheduled Jobs**, locate **Assess stored module inventory** (`sysauto_script` record `214cd990e8da42f19f674671298780f8`), and configure **Run**, **Time**, **Time zone** and **Active** through the native form. The shipped Run setting is Daily; no source-code or system-property change is required to adjust the recurrence or disable this periodic pass. Select a suitable low-traffic time and retain the existing record and script.

Disabling the daily pass does not disable discovery-triggered assessment. Authorized administrators can also use **Reassess stored inventory** in [Module & Cmdlet Health](/automation-app/runtime-environments/#module-and-cmdlet-health) when an immediate evaluation is required. With daily scheduling, catalog changes and retries after a failed assessment may wait until the next daily run unless reassessment is explicitly requested. Inventory freshness and lifecycle deadlines are evaluated at calendar-day precision; reassessment does not make old Azure discovery data current. To refresh Azure inventory, [import the Automation Account](/automation-app/servicenow-setup/#import-now).

## Required event-queue processors

The following existing `sys_trigger` records are required for the application's custom asynchronous queues and retain their current intervals:

| Processor | Interval | Purpose |
| --- | --- | --- |
| `x_autps_azure_auto_job events process` | 30 seconds | Processes queued job lifecycle events for final output/state synchronization, runbook completion/failure metadata and supported Hybrid Worker capacity-recovery handling. |
| `x_autps_azure_auto_module events process` | 1 minute | Processes queued module updates and deferred module/activity/cmdlet discovery work. |

These records invoke ServiceNow's `GlideEventManager` for their named queues. Their intervals determine how promptly pending events are processed; they are not full-account discovery schedules and do not start a new runbook job on each interval. Event handlers may contact Azure when the queued operation requires it. Disabling either processor can leave its queued work unprocessed, delaying job finalization/recovery or module/cmdlet availability. Keep both processors enabled at their supplied intervals unless queue processing is deliberately reconfigured and validated with the application owner; do not convert them to daily execution.

The job processor is `15f39bb38713e1105bf4ed3e8bbb3576`; the module processor is `0bb93b181b3fed101d52c950604bcb77`. Preserve their records and queue names. Stored module-health assessment uses ServiceNow's default event queue, so changing the daily assessment schedule does not replace or control either custom processor.
