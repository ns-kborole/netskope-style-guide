---
title: "17. Prerequisites and Verification"
layout: default
nav_order: 17
---

### 17.1 Prerequisites Section

Include a Prerequisites section only when the procedure has dependencies the reader must complete or verify before starting. It is not required for every procedural article.

- List only non-obvious prerequisites that are specific to the feature or procedure. Do not include general requirements that all users are expected to have, such as an active Netskope tenant, a valid licence, or administrator access.
- Place it immediately after the introductory paragraph, before the first procedure heading.
- List prerequisites as a bulleted list — they are not sequential steps.
- Each prerequisite must be a complete, actionable statement the reader can verify before starting.

**Example lead-in:** Before you begin, ensure that:

- The Netskope Client is deployed on the endpoints you want to monitor.
- You have configured at least one steering configuration in your tenant.
- The required integration (for example: Okta or Azure AD) is connected and authenticated.

### 17.2 Conditional Steps

- If a step applies only under certain conditions, state the condition at the start of the step before the action.
- Use 'If [condition],' to open the step.

**Example:** If your tenant uses multi-factor authentication, complete the MFA prompt before continuing.

### 17.3 Verification Section

- For complex procedures, optionally add a **Verify** or **Verify Your Configuration** section at the end.
- Write verification steps as a short numbered procedure.
- State the expected result clearly so the reader knows what success looks like.

**Example:** To verify the policy is active:

1. Go to **Policies** > **Real-Time Protection**.
2. Confirm the policy status shows Active.

### 17.4 Known Issues, Limitations, and Troubleshooting

For procedures or features where known issues, limitations, or troubleshooting guidance exists, add an optional section at the end of the article. Use your judgment on the heading — **Known Issues**, **Limitations**, or **Troubleshooting** are all acceptable depending on the content:

- Use **Limitations** for constraints that are by design or inherent to the feature.
- Use **Known Issues** for bugs or unexpected behaviour that is documented but not yet fixed.
- Use **Troubleshooting** for guidance that helps the reader diagnose and resolve a problem.

Keep this section focused on content specific to the article. Do not repeat general product limitations or issues covered elsewhere in the documentation.
---
