---
title: "14. Examples and Sample Data"
layout: default
nav_order: 14
---

### 14.1 Domain Names

Obscure real domain names in screenshots and output samples. Use IANA-reserved example domains when a domain name must appear:

- `example.com`
- `example.org`
- `example.net`

### 14.2 Credentials and Sensitive Data

Never include real API keys, passwords, tokens, or credentials in documentation or examples. Replace with clearly marked placeholders such as `YOUR_API_KEY` or `<api-key>`.

> **WARNING**
> Never publish real credentials, even in internal drafts or sample files.

> **TIP**
> Use the Stitch skill in Claude to automatically detect and replace confidential information in screenshots before publishing. Stitch identifies sensitive data such as IP addresses, email addresses, usernames, and tenant URLs, and replaces them with approved dummy values.

### 14.3 CLI Examples

Avoid visually ambiguous characters in command-line examples: `1` (one), `l` (lowercase L), `I` (uppercase i), `0` (zero), and `O` (uppercase o).

---
