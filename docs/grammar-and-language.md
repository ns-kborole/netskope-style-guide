---
title: "4. Grammar and Language"
layout: default
nav_order: 4
---

### 4.1 Write in English

Write in English. Do not use Latin terms or abbreviations when an English equivalent is available.

| ✔ Do | ✘ Don't |
|---|---|
| for example | e.g. |
| that is | i.e. |
| and so on | etc. |
| among others | et al. |
| note that | N.B. |

### 4.2 Present Tense

Write in the present tense. Exceptions:

- Release notes — Fixed Issues section uses past tense.
- Conditional statements where a future system state is logically required.

| ✔ Do | ✘ Don't |
|---|---|
| The client downloads the image. | The client will download the image. |
| The dialog box appears. | The dialog box will appear. |
| The system blocks the request. | The system will block the request. |

### 4.3 Second Person

Address the reader directly using "you". Use third person only when describing actions the user, admin/administrator, or system performs. Do not use "customer" or "end user" to refer to the reader — these create distance and are ambiguous when the documentation is processed by AI tools or translated.

| Do | Don't |
|---|---|
| You can configure RBAC in the Settings page. | The tenant allows admins to configure RBAC. |
| Click Save to apply your changes. | The user should click Save to apply changes. |
| The system blocks traffic from non-compliant applications. | The customer can configure RBAC in the Settings page. |
| Configure the policy for your environment. | End users must configure the policy for their environment. |

### 4.4 Gender-Neutral Language

All documentation must use gender-neutral language. Use one of these approaches:

1. Write around the pronoun — restructure to avoid a gendered pronoun entirely.
2. Use plural pronouns — "they", "their", and "them" are always neutral.
3. Write in second person — this eliminates the problem altogether.

| ✔ Do | ✘ Don't |
|---|---|
| Users must create their new password. | He/she must create a new password. |
| Create your new password. | The customer must create a new password. |
| Each administrator can configure their own profile. | End users should update their profile. |

### 4.5 Articles

Always include articles (a, an, the). Omitting them reduces clarity and reads as non-native English.

| ✔ Do | ✘ Don't |
|---|---|
| Choose **Edit** from the **File** menu. | Choose **Edit** from File menu. |
| Select the policy from the list. | Select policy from list. |
| Click the **Save** button. | Click Save button. |
| Navigate to the Policies page. | Navigate to Policies page. |

### 4.6 Serial (Oxford) Comma

Always use the serial comma in lists of three or more items.

| ✔ Do | ✘ Don't |
|---|---|
| The settings include users, groups, and policies. | The settings include users, groups and policies. |
| Configure users, assign roles, and set permissions. | Configure users, assign roles and set permissions. |

### 4.7 Parallelism

Use parallel grammatical structure in headings, list items, and procedures.

| ✔ Do | ✘ Don't |
|---|---|
| Configure users, assign roles, and set permissions. | Configure users, role assignment, and then you set permissions. |
| Creating a Policy / Editing a Policy / Deleting a Policy | Creating a Policy / How to Edit Policies / Delete Policy |

### 4.8 Consistency

Use one term for each concept throughout a document and across the documentation set. Do not substitute synonyms for variety.

For UI elements, always use the exact label shown in the product UI — do not paraphrase or substitute. If the UI says **Save**, write **Save**. If the UI says **Confirm**, write **Confirm**. Changing UI labels in documentation causes confusion when readers try to locate the element on screen.

| Do | Don't |
|---|---|
| Click **Save**. | Click **Submit** or **Confirm** (when the UI label says Save). |
| Select **Enable Policy**. | Select **Turn On Policy** (when the UI label says Enable Policy). |
| Click **Add Rule**. | Click **Create Rule** or **New Rule** (when the UI label says Add Rule). |

---
