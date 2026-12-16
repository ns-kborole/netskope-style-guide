---
title: "25. Release Notes"
layout: default
nav_order: 25
---

### 25.1 Standard Structure

Netskope release notes use the following tab structure in WordPress:

1. What's New
2. Fixed Issues
3. Known Issues
4. (optional) Deprecated Feature

### 25.2 Tense by Section

| Section | Tense | Example |
|---|---|---|
| What's New | Present | You can now configure multi-factor authentication for API access. |
| Fixed Issues | Past | Resolved an issue where policies were not applied to new users. |
| Known Issues | Present | An issue exists where the dashboard does not refresh automatically. |
| Deprecated Features | Future | The legacy admin console will be deprecated in version 110.0.0. |

### 25.3 Release Notes Entry Formats

Each release notes type follows a specific format. Use the table below as a reference when writing entries.

| Type | Template | Example |
|---|---|---|
| New Feature & Enhancement | **[Feature name]**: [What you can now do, or what has changed. Optional second sentence with additional context.] See [Article Title] to learn more. | **Malware Scan Sensitivity Configuration**: You can now configure scan sensitivity levels per policy in Netskope Real-Time Protection. See **Configuring Real-Time Protection Policies** to learn more. |
| Bug Fix | Resolved an issue where [symptom]. | Resolved an issue where steering rules were not applied to users added to a group after the policy was created. |
| Known Issue | An issue exists where [symptom]. As a workaround, [steps]. | An issue exists where the dashboard does not refresh after a policy update. As a workaround, refresh the page manually. |
| Deprecated Feature | [Feature/item] will deprecate [specifics]. Effective [dd/mm/yyyy], [consequence]. | Netskope SSPM will deprecate support for CIS-Microsoft versions 2.0, 3.0, 3.1, and 4.0. Effective 04/06/2026, all affected policies will be automatically migrated to CIS-Microsoft 5.0. |

### 25.4 Feature Availability Labels in Release Notes

Append the availability stage label in parentheses after the feature name in the **What's New** section:

- Multiple IDPs with Browser Access (Beta)
- Next Generation API Data Protection — General Availability (GA) of Box

For Beta features, check the Beta option in the release notes EA page to mark the item as Beta. For GA features, no banner is required. Follow the guidance in Section 13.4 for the exact wording and process for each availability stage.

### 25.5 Hotfix Versions

Hotfix release notes follow the same structure and standards as major release notes. There is no separate process or format for hotfix versions.

---
