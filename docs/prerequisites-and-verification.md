---
title: Prerequisites and Verification
layout: default
nav_order: 17
---

### 17.1 Prerequisites Section

- Every procedural article with dependencies must include a **Prerequisites** section.
- Place it immediately after the introductory paragraph, before the first procedure heading.
- List prerequisites as a bulleted list — they are not sequential steps.
- Each prerequisite must be a complete, actionable statement the reader can verify before starting.

> **ℹ️ INFO**
> Example lead-in: 'Before you begin, ensure that:'
> - You have an Administrator role in your Netskope tenant.
> - The Cloud Firewall licence is enabled on your tenant.
> - You have access to the **Steering Configuration** page.

### 17.2 Conditional Steps

- If a step applies only under certain conditions, state the condition at the start of the step before the action.
- Use 'If [condition],' to open the step.

> **ℹ️ INFO**
> Example: If your tenant uses multi-factor authentication, complete the MFA prompt before continuing.

### 17.3 Verification Section

- For complex procedures, add a **Verify** or **Verify Your Configuration** section at the end.
- Write verification steps as a short numbered procedure.
- State the expected result clearly so the reader knows what success looks like.

> **ℹ️ INFO**
> Example: To verify the policy is active:
> 1. Go to **Policies > Real-Time Protection**.
> 2. Confirm the policy status shows Active.

### 17.4 Optional Troubleshooting Section

For procedures where known issues exist, add an optional **Troubleshooting** section at the end of the article. This section is not a full troubleshooting guide — it documents known issues specific to this procedure and their workarounds only.

- Use an H2 heading: **Troubleshooting**.
- List each known issue as an H3 heading written as a symptom: for example 'Policy Does Not Apply to New Users'.
- Under each H3, state the cause and the workaround.
- If a permanent fix is in progress, state the target release if known.

---
