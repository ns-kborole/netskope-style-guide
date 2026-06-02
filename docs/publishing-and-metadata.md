---
title: Publishing and Metadata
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

### 27.4 Review and Approval Process

The documentation review process at Netskope is:

1. Writer researches the feature using PRDs, use cases, Figma designs, demos, and hands-on tenant testing.
2. Writer produces a draft in Google Docs.
3. Engineering SME reviews the draft in Google Docs for technical accuracy.
4. PM reviews the draft in Google Docs for completeness and alignment with product intent.
5. Writer addresses feedback, then publishes directly in WordPress.

There is no mandatory peer review step between writers — AI review tools are used for that purpose. For urgent feature fixes, the PM or engineering lead defines the timeline.

### 27.5 Localisation

Netskope documentation is translated into French and Japanese using AI translation. Writers do not manage the translation process, but writing quality directly affects translation accuracy.

- Use simple, plain language. Avoid idioms, metaphors, and culturally specific examples.
- Keep sentences short and grammatically straightforward.
- Use consistent terminology throughout.
- Avoid passive constructions where possible.
- Do not embed important information only in images — translated docs may not include re-translated images.

---
