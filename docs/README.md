# Marketing Campaign Approval Workflow

A workflow template that runs a marketing campaign through an approval chain.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Marketing campaign approval** draft.
3. Edit the two budget figures if they do not suit you.
4. Map every approver slot to a role.
5. Activate the workflow.
6. Start it with `campaignId`, `owner`, `budget`, `audiences`, `assets` and `riskTier`.

## 2. What it does and does not do

**Marketing campaign approval** (`marketing_campaign_approval`)

- Trigger: manual. An operator starts it with `campaignId`, `owner`, `budget`, `audiences`, `assets` and `riskTier`.
- Approvals, in order:
  1. **Marketing manager**.
  2. **Legal reviewer**, only when `riskTier` is `high`.
  3. **Brand reviewer**.
  4. Budget: no approval below 5000. From 5000 up to 50000, the **Budget approver**. Above 50000, the **CFO**. Both figures are literal defaults to edit in the draft.
  5. **Launch authorizer**.

Each approval step has a slot. Map every slot to a role before activating.

**Not included.** The compliance check, launch execution and post-launch monitoring are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Marketing manager**, **Legal reviewer**, **Brand reviewer**, **Budget approver**, **CFO**, **Launch authorizer**.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_legal_review` | project | on | Run the legal-review step for high-risk campaigns. |
| `enable_compliance_check` | project | on | Run the GDPR/CCPA opt-in and suppression-list adherence check before launch. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| No legal review is requested | `riskTier` is not `high`. | Start the run with `riskTier` set to `high`. |
| No budget approval is requested | `budget` is below 5000. | Edit the figure in the draft. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The template writes no collection rows. Approvals are recorded by the workflow engine. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
