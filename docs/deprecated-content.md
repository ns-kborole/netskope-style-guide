---
title: "20. Deprecated Content"
layout: default
nav_order: 20
---

### 20.1 Deprecation Process

- PM owns the deprecation decision and notifies Tech Pubs.
- The deprecation warning goes into the release notes AND as a banner on the affected documentation page at the same time.
- Include this deprecation notice in: https://docs.netskope.com/en/netskope-product-eol-announcements.

### 20.2 Deprecation Banner

Add this banner at the top of any article for a feature that is deprecated but not yet removed. Use the exact pattern below — state what is being deprecated, the effective date, and the consequence:

> **⚠️ WARNING**
> [Feature/item] will deprecate [specifics]. Effective [dd/mm/yyyy], [consequence — what happens automatically or what is removed].
>
> Example: Netskope SSPM will deprecate support for CIS-Microsoft versions 2.0, 3.0, 3.1, and 4.0. Effective 04/06/2026, all SSPM policies based on these versions will be automatically migrated to CIS-Microsoft 5.0.

If only part of an article covers deprecated functionality, add a Warning admonition at the start of that section instead of a page-level banner.

### 20.3 Release Notes Entry

In release notes, list deprecated features in a dedicated **Deprecated Features** section using the same pattern — state what is deprecated, the effective date, and the consequence:

- Netskope SSPM will deprecate support for CIS-Microsoft versions 2.0, 3.0, 3.1, and 4.0. Effective 04/06/2026, all SSPM policies based on these versions will be automatically migrated to CIS-Microsoft 5.0.

### 20.4 Removing Content

- Do not delete a deprecated article immediately — keep it published with the deprecation banner until the feature is fully removed.
- When the feature is removed, unpublish the article and redirect the URL to the nearest relevant replacement article.
- Raise a documentation ticket to track the removal.

### 20.5 Update EOL/EOS Page

- Include the deprecation notice in: https://docs.netskope.com/en/netskope-product-eol-announcements 

---
