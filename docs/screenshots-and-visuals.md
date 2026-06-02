---
title: Screenshots and Visuals
layout: default
nav_order: 11
---

### 11.1 Capture Tools

Use Snagit or the built-in macOS screenshot tool (Command+Shift+4) to capture screenshots. Both are acceptable.

### 11.2 Annotation Style

- Use red boxes to highlight the UI element the reader must interact with in the current step.
- Use simple, default arrow styles when arrows are needed. Avoid decorative or custom arrow styles.
- Keep annotations minimal — annotate only what the reader needs to locate or click.

### 11.3 Image File Names

- Give every image a descriptive file name that identifies the article and the content shown: `rtp-policy-add-dialog.png`.
- Use hyphens between words. No spaces, no special characters.
- Avoid generic names such as `screenshot1.png` or `image.png` — some browsers display the file name on hover, and generic names confuse readers and make asset management harder.

### 11.4 Size and Quality

- Screenshots must be clear and readable. If text in the screenshot is not legible, re-capture at a higher resolution.
- Size screenshots proportionally to the surrounding text. They must not be so small that details are indistinguishable, or so large that they overwhelm the page.
- WordPress handles responsive resizing. Use the default alignment unless a specific size is required for clarity.

### 11.5 Confidential and Personal Data

Screenshots must not contain real names, email addresses, user IDs, IP addresses, domain names, API keys, or any other personally identifiable or sensitive information.

- Replace sensitive data with realistic dummy data so the reader understands what the field should contain.
- Masking (blurring or black bars) is acceptable but dummy data is preferred.
- Use IANA-reserved example domains in any visible domain fields: `example.com`, `example.org`, `example.net`.

| Field | Dummy example |
|---|---|
| Email address | `sample@domain.com`, `sample-admin@domain.com` |
| Any form of ID | `<unique-id>` |
| IP address | `xxx.xxx.xxx.xxx` |
| Username | `<sample-username>` |

> **⚠️ WARNING**
> Review every screenshot before publishing. One screenshot containing real credentials or PII can cause a security or compliance incident.

### 11.6 Alt Text

Every image must have descriptive alt text. Alt text is required for screen reader accessibility and for AI translation quality.

- Describe the content and purpose of the image, not its visual appearance.
- Do not begin alt text with "Image of" or "Screenshot of" — screen readers announce the element type automatically.
- For decorative images, use an empty alt attribute.

| ✔ Do | ✘ Don't |
|---|---|
| Alt text: 'The Add Policy dialog box with the Name field highlighted in red.' | Alt text: 'Screenshot' |
| Alt text: 'Steering configuration page showing three active policies.' | Alt text: 'Image showing the UI' |
|  | No alt text at all |

### 11.7 Updating Screenshots

Screenshots must be updated when the UI changes. The process is:

1. Create a documentation ticket for the screenshot update.
2. Capture the new screenshot following the guidelines in this section.
3. Replace the image in WordPress and update the alt text if needed.
4. Mark the ticket as complete.

Do not leave outdated screenshots in published articles. Outdated screenshots erode reader trust and generate support tickets.

---
