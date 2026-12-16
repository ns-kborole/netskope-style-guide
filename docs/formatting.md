---
title: "10. Formatting"
layout: default
nav_order: 10
---

### 10.1 Bold

Bold only UI elements that the reader interacts with or clicks — menu names, button labels, tab names, and field names. Do not bold punctuation, symbols, separators, or descriptive text surrounding a UI element.

**What to bold:**
- Button labels: Click **Save**
- Menu names: Go to **Settings**
- Tab names: Click the **Policies** tab
- Field names: In the **Name** field, enter a name

**What not to bold:**
- The `>` separator in navigation paths: **Settings** > **Policies** > **Add Policy** — not **Settings** **>** **Policies** **>** **Add Policy**
- Colons after field names: **Name**: Enter a name — not **Name:** Enter a name
- Descriptive text following a field name: **Base URL**: The URL used to connect — not **Base URL: The URL used to connect**

| Do | Don't |
|---|---|
| Go to **Settings** > **Policies** > **Add Policy**. | Go to **Settings** **>** **Policies** **>** **Add Policy**. |
| In the **Name** field, enter a name. | In the **Name:** field, enter a name. |
| Click **Save** to apply your changes. | Click **Save** to apply your **changes**. |
| **Base URL**: The URL used to connect. | **Base URL: The URL used to connect.** |

### 10.2 Italics

- Use italics for titles of external publications (for example: *Chicago Manual of Style*).
- Use italics for a technical term on first use, followed immediately by a definition.
- Do not use italics for emphasis.

### 10.3 All Caps

Do not use all caps for emphasis or labels. All caps are harder to read and are interpreted as shouting.

| Do | Don't |
|---|---|
| Authentication Profile | AUTHENTICATION PROFILE |
| Click **Save** to continue. | CLICK SAVE TO CONTINUE. |

### 10.4 Code and Command Formatting

Use inline code formatting for:

- Command-line commands and flags
- API endpoints and parameters
- File paths and filenames
- Configuration keys and values
- Values the reader types exactly as written

> **NOTE** In CLI examples, avoid visually ambiguous characters: `1` (one), `l` (lowercase L), `I` (uppercase i), `0` (zero), and `O` (uppercase o).

### 10.5 Tables

Use tables for comparing options across multiple attributes, or for reference data with consistent structure (for example: configuration parameters and their values). Do not use tables for procedures, admonitions, or content better presented as a list.

All tables must have a header row. Provide a brief introductory sentence above complex tables.

**Choosing a table type in WordPress:**

- Use **TablePress** when a table is reused across multiple articles, requires sorting, or contains a large amount of data.
- Use a **simple WordPress table block** for one-off tables that are straightforward and article-specific.
- The choice is left to the writer's judgment based on the content and context.

**Example — when a table works well:**

| Parameter | Description | Required |
|---|---|---|
| Base URL | The URL used to connect to the application. | Yes |
| Secret ID | The unique identifier for the integration. | Yes |
| Timeout | The number of seconds before the connection times out. | No |

**Example — when a list works better:**

The policy applies to the following user groups:

- Administrators
- Standard users
- Guest users

---
