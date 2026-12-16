---
title: "6. Lists"
layout: default
nav_order: 6
---

### 6.1 Bulleted Lists

Use a bulleted list when the order of items does not matter.

- Introduce the list with a lead-in sentence ending in a colon.
- List items must complete the lead-in sentence grammatically.
- Do not capitalise the first word of a list item unless it is a proper noun, a complete sentence, or a UI field label. When documenting fields on a page, bold the field label and capitalise it as it appears in the UI, followed by a colon and the description.
- Do not use end punctuation unless items are complete sentences. If one item uses a full stop, all items must.
- A list requires at least two items. A single item is a sentence, not a list.

**Example of field label formatting:**

- **Base URL**: The URL used to connect to the application.
- **Secret ID**: The unique identifier for the integration.

### 6.2 Numbered Lists

Use a numbered list when order matters or when items need to be counted. Introduce the list with a lead-in sentence.

> **NOTE** Example lead-in: "The wizard includes four steps:"

### 6.3 Nested Lists

Nest only when sub-items are meaningfully related to the parent item. Do not nest more than two levels deep.

### 6.4 Parallel Structure

Every item in a list must follow the same grammatical pattern.

| Do | Don't |
|---|---|
| configure the policy | configure policy |
| assign users to groups | Users are assigned to groups by the administrator |
| set the enforcement level | Setting enforcement level |

### Example

**Good example:**

The policy includes the following settings:

- **Base URL**: The URL used to connect to the application.
- **Secret ID**: The unique identifier for the integration.
- **Timeout**: The number of seconds before the connection times out.

**Bad example:**

Policy settings:

- Base URL is the URL that you use to connect.
- You should enter the Secret ID for the integration.
- Timeout (This controls seconds before connection times out)

The good example has a proper lead-in ending in a colon, parallel structure, bolded UI field labels capitalised as they appear in the UI, and no end punctuation. The bad example has an incomplete lead-in, inconsistent structure, no bolding, and mixed punctuation.

---
