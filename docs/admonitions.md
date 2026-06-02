---
title: Admonitions
layout: default
nav_order: 8
---

Admonitions are formatted callout boxes that draw the reader's attention to information outside the normal flow of text. Use them sparingly so they retain impact. In WordPress, use the default admonition blocks — do not create custom styled boxes.

### 8.1 Note

Use a Note for supplementary information that is useful but not essential to completing the task. A Note does not block the reader from proceeding safely.

> **📝 NOTE**
> Notes provide supplementary context: tips, background information, or behaviour that may surprise the reader.

| ✔ Do | ✘ Don't |
|---|---|
| To view archived logs, enable log retention in your tenant settings. | Using a Note when the information affects safety or data integrity — use a Warning instead. |
| This setting applies to all users in the group, including users added after the policy was created. | Using a Note to repeat information already stated in the body text. |

### 8.2 Warning

Use a Warning when the action can cause data loss, a security risk, or behaviour that is difficult or impossible to reverse. The Warning must appear before the relevant step, not after it.

> **⚠️ WARNING**
> Warnings precede actions with significant or irreversible consequences. Place the Warning before the step it relates to.

| ✔ Do | ✘ Don't |
|---|---|
| Deleting a policy is permanent. You cannot restore a deleted policy. | Placing the Warning after the step it relates to. |
| This action logs out all active user sessions immediately. | Using a Warning for minor inconveniences — use a Note instead. |

### 8.3 Info

Use an Info box for background context, related concepts, or informational content that enriches the topic but does not fit naturally in the body text.

> **ℹ️ INFO**
> Info boxes provide background context or related concepts. They are less urgent than Notes and must not contain action items or warnings.

| ✔ Do | ✘ Don't |
|---|---|
| For a full list of supported protocols, see the **Supported Protocols** reference article. | Using an Info box for warnings or action items. |
| Netskope processes steering rules in order from top to bottom. | Using an Info box when a Note is more appropriate. |

### 8.4 Error

Use an Error box to document an error state, error message, or known issue the reader may encounter. Include the error text, cause, and resolution.

> **🚫 ERROR**
> Error: Authentication failed. Your session token has expired. Sign out and sign back in to generate a new session token.

- Reproduce the exact error message text.
- State the cause if known.
- Provide a resolution or a link to a troubleshooting article.

### 8.5 Admonition Usage Rules

| Rule | Guidance |
|---|---|
| Place admonitions close to the content they relate to. | A Warning must appear before the step it relates to, not after. |
| Use sparingly. | If every other paragraph is an admonition, none of them are effective. |
| Do not nest admonitions. | One admonition at a time. |
| Do not use admonitions as structural substitutes. | An admonition is not a heading or a paragraph. |
| Use the WordPress default blocks. | Do not create custom styled boxes. Use the default admonition block types provided by the theme. |

---
