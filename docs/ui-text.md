---
title: UI Text
layout: default
nav_order: 12
---

This section covers all visible text in the Netskope tenant UI: tooltips, labels, inline notifications, error and warning messages, and report text.

### 12.1 General Rules for UI Text

- Write in present tense.
- Write in second person when describing what the administrator does.
- Write in third person when describing what the system does.
- Do not use polite filler words: 'please', 'kindly', 'thank you'.
- Do not use all caps. Use bold to emphasise.
- Use bold for UI navigation elements only.

### 12.2 Tooltips

- Write one sentence. Use a second sentence only when essential.
- Omit end punctuation for a single-sentence tooltip.
- Use sentence case.
- Do not add a tooltip to self-explanatory UI elements such as **Save** or **Cancel**.
- Hyperlinks are discouraged — include only when there is a compelling reason.

Think of tooltips as haiku: tight, precise, and exactly what the reader needs in that moment.

| ✔ Do | ✘ Don't |
|---|---|
| Inspects all files, including files with up to 5 layers of recursive compression, across all selected protocols. | Enable to scan inbound traffic for malicious content in real time. The service scans traffic for all protocols that have been selected. It scans all files, including those with up to 5 layers of recursive compression. |

### 12.3 Labels

- Use Title Case.
- Use only the words that are absolutely necessary.
- No end punctuation.
- No inline explanatory text — use a tooltip for that.

### 12.4 Inline Notifications

- Use sentence case.
- Be direct and descriptive.
- Include both an explanation and a recommended action.

> **ℹ️ INFO**
> Example: Your session is about to expire. Save your work and refresh the page to continue.

### 12.5 Navigation

Bold all navigation items. Do not use quotation marks around navigation elements.

| ✔ Do | ✘ Don't |
|---|---|
| Click **Settings** > **Policies** > **Add Policy**. | Click on the "Settings" button. |
| From the **File** menu, click **Save**. | Choose 'Add Policy' from Policies. |

### 12.6 Reports

**Widget and Section Titles**

- Use Title Case.
- Make titles descriptive enough to distinguish between similar widgets.

**Report Body Text**

- Use sentence case.
- Be more detailed than tooltips — explain the graphic, methodology, or data source.
- Use short sentences and lists to break up text. Avoid large blocks of prose.
- Write in second person for administrator actions; third person for system actions.

### 12.7 Referencing UI Text in Documentation

When referencing a UI label in documentation, match the capitalisation, spacing, and punctuation of the UI exactly — including any unusual capitalisation. Exception: do not replicate typographic errors; instead, document the text as it appears and raise a bug report to fix the UI.

### 12.8 Referencing UI Text in Documentation

When referencing a UI label in documentation, match the spacing and punctuation of the UI exactly. For capitalisation, follow these rules:

- Do not replicate typographic errors — document the correct spelling and raise a bug report to fix the UI.
- For hyphenated terms, mirror the UI capitalisation exactly even if it differs from Title Case rules. For example, if the UI shows **Real-time Protection**, write **Real-time Protection**. See Section 5.2 for heading capitalisation rules.
- Do not replicate ALL CAPS from the UI. Convert to Title Case when referencing it in documentation. ALL CAPS in navigation paths and procedures are difficult to read and inconsistent with documentation standards.

| Do | Don't |
|---|---|
| Click **Settings** > **Policies** > **File Profiles**. | Click **Settings** > **POLICIES** > **FILE PROFILES**. |

This applies to both Netskope UI and third-party UI references.

---
