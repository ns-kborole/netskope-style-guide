---
title: "26. Accessibility"
layout: default
nav_order: 26
---

Netskope documentation is translated into French and Japanese via AI translation. Accessible, well-structured writing improves both translation quality and screen reader compatibility.

### 26.1 Writing for Accessibility and Translation

- Use simple, plain language. Avoid idioms, slang, and culturally specific references.
- Keep sentences short. Long, complex sentences are harder to translate accurately.
- Use an active voice. Passive constructions are more likely to be mistranslated.
- Be consistent with terminology. Inconsistent terms confuse both readers and AI translation systems.

### 26.2 Alt Text for Images

Every image must have descriptive alt text. Alt text is required for screen readers and AI translation pipelines.

- Describe the content and purpose of the image, not its visual appearance.
- Do not begin with "Image of" or "Screenshot of" — screen readers announce the element type automatically.
- For decorative images, use an empty alt attribute.

> **⚠️ WARNING**
> An article published without alt text fails accessibility standards and degrades translation quality. Review all images before publishing.

### 26.3 Images Must Not Be the Only Source of Information

- Never convey critical information only through a screenshot or diagram.
- If a screenshot shows a configuration value, field name, or setting, that information must also appear in the surrounding text or a table.
- Readers using screen readers or translated versions of the article may not have full access to image content.

### 26.4 Tables

- All tables must have a header row.
- Do not use tables for layout — use tables for data only.
- Keep table structure simple. Merged cells and complex nesting reduce screen reader compatibility.
- Provide a brief introductory sentence above complex tables.

### 26.5 Heading Hierarchy

Use headings in order without skipping levels. Do not jump from H2 to H4. Screen readers use heading hierarchy to navigate documents, and a broken hierarchy disorients screen reader users.

---
