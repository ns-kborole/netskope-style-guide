---
title: "27. Publishing and Metadata"
layout: default
nav_order: 27
---

### 27.1 WordPress Metadata Fields

When creating a new article in WordPress, complete the following fields:

| Field | Requirement | Notes |
|---|---|---|
| Page title | Required | Set as H1 by WordPress. Write a descriptive noun or gerund phrase. See [Section 5.3](#53-page-title-h1). |
| Version number | Required | Enter the release version the article goes live with — for example: Release 133 (Dec 2025). Applies to new articles only. |
| Topic tags | Required | Add relevant product and feature tags to improve discoverability. |
| Yoast SEO | Recommended | Check the Yoast SEO panel before publishing. Aim for a green score. |
| Slug / URL | Review | WordPress generates the slug from the title. Review and edit for clarity and length before publishing. |

### 27.2 Version Numbering

- Use the format `Release [number] ([Month YYYY])` — for example: Release 133 (Dec 2025).
- Use this format whenever referencing a release in article body text, release notes, or deprecation notices.
- Version number applies to new articles. You can update it later — do not add a version change note inside the article body.
- Hotfix versions use the same process as major releases.

### 27.3 Mobile Review

Before publishing, check the article's mobile appearance in WordPress. Verify that:

- Tables do not overflow the screen width.
- Images are proportionally sized and readable on a small screen.
- Admonition boxes render correctly.
- Code blocks scroll horizontally rather than wrapping awkwardly.

### 27.4 Localization

Netskope documentation is translated into French and Japanese using ML translation. Writers do not manage the translation process, but writing quality directly affects translation accuracy.

- Use simple, plain language. Avoid idioms, metaphors, and culturally specific examples.
- Keep sentences short and grammatically straightforward.
- Use consistent terminology throughout.
- Avoid passive constructions where possible.
- Do not embed important information only in images — translated docs may not include re-translated images.

### 27.6 WordPress Block Editor Rules

- Use only the default WordPress blocks provided by the theme. Do not create custom styled boxes, custom HTML blocks, or manually override block styles.
- Do not apply inline CSS or custom styling to any block.
- For admonitions, use the default Note, Warning, Info, and Error blocks. Do not recreate these using custom HTML or styled paragraphs.


---
