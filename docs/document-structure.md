---
title: "5. Document Structure"
layout: default
nav_order: 5
---

### 5.1 Heading Levels

Documentation articles use heading levels H2 through H4. H1 is reserved for the page title, which is set by WordPress automatically. Writers do not create H1 headings inside article body content.

| Heading Level | Use |
|---|---|
| H2 | Major section within the article (for example: Prerequisites, Procedure, Configuration Options) |
| H3 | Subsection within an H2 section |
| H4 | Subsection within an H3 section — use sparingly |
| H1 | Page title only — set by WordPress, not the writer |

### 5.2 Heading Rules

- All headings are Title Case (for example: Overview of DLP Profile).
- Use the base verb form for task-based headings: Configure Users, Add a Policy, Enable Real-Time Protection.
- For hyphenated terms in headings and titles, apply Title Case to both parts of the hyphen: Real-Time Protection, Role-Based Access Control.
- Always follow a heading with introductory text before the next heading or subheading.
- Never place two headings consecutively without body text between them.
- Never place a Note, Warning, Info, or Error admonition immediately after a heading. Always include introductory body text before an admonition. Placing an admonition directly under a heading is bad content practice and negatively impacts SEO scoring.
- Use descriptive headings. The reader must understand the section from the heading alone.
- Use at least two headings at each level. A single subheading usually means that level is unnecessary.
- Do not use "Overview" or "Introduction" as headings. If introductory content is needed, write it as body text without a heading.
- Do not use symbols in headings. Use plain words instead — for example, use "and" instead of "&".
- Headings within a section must be parallel in grammatical structure.

| Do | Don't |
|---|---|
| Configure DLP and Threat Protection | Configure DLP & Threat Protection |
| Set Up Two-Factor Authentication | Set Up 2FA / Two-Factor Authentication |
| Real-Time Protection Overview | Real-Time Protection: An Overview |
| Add a User to the Allow List | Add a User to the Allow List (Admin Only) |

---

### 5.3 Page Title (H1)

The page title is the H1 heading set automatically by WordPress. Write it as a concise, descriptive phrase that tells the reader exactly what the article covers. A reader should be able to understand the article's purpose from the title alone.

| Style | Example | Notes |
|---|---|---|
| Noun phrase — for concept or reference articles | Real-Time Protection Policies | Use when the article explains what something is. |
| Task phrase — for procedural articles | Configure a Real-Time Protection Policy | Use when the article walks the reader through a task. Start with a base verb. |
| "About" phrase — use sparingly | About the Netskope Client | Acceptable only when the article is a high-level product overview with no better alternative. |
| Avoid: vague labels | Overview, Introduction, Getting Started | These are not descriptive and do not tell the reader what the article covers. |

Do not use "Overview" or "Introduction" as headings within an article body. If introductory content is needed, write it as body text without a heading.

---

### 5.4 Introductory Text

Every article and every H2 section must open with a short introductory sentence or paragraph that:

- Tells the reader what the section covers.
- Confirms they are in the right place.
- Provides enough context in case the section is read in isolation.

| | Example |
|---|---|
| **Good** | This section describes how to configure a Real-Time Protection policy to block access to restricted applications. Before you begin, ensure you have an Administrator role in your Netskope tenant. |
| **Bad** | This section is about policies. Read below for more information. |

---
