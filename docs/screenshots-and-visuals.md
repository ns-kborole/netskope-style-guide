---
title: "11. Screenshots and Visuals"
layout: default
nav_order: 11
---

### 11.1 Capture Tools

Use Snagit to capture screenshots.

### 11.2 Annotation Style

- Use orange boxes (#FF8200) to highlight the UI element the reader must interact with in the current step. The approved orange annotation Quick Style (`#FF8200`) is available for download in the team's shared folder. See [Snagit Quick Styles](https://drive.google.com/drive/folders/1uFkvY1I7SvLZ7ibcYuATDz2l8jItPhoB?usp=drive_link) to download and import it into Snagit.
- Use simple, default arrow styles when arrows are needed. Avoid decorative or custom arrow styles.
- Keep annotations minimal — annotate only what the reader needs to locate or click.

### 11.3 Image File Names

- Give every image a descriptive file name that identifies the article or product name and the content shown: `rtp-policy-add-dialog.png`.
- Use hyphens or underscores between words. No spaces, no special characters.
- Avoid generic names such as `screenshot1.png` or `image.png` — some browsers display the file name on hover, and generic names confuse readers and make asset management harder.
- Always save and upload images with a descriptive file name before adding them to WordPress. Auto-generated file names harm SEO and make images harder to manage.
- Screenshots must be saved as **.png** format only.
- (Optional) Include the release version number at the end of the file name to help track when the image was added. For example: `rtp-policy-add-dialog-R139.png`.

### 11.4 Size and Quality

- Screenshots must be clear and readable. If text in the screenshot is not legible, re-capture at a higher resolution.
- Size screenshots proportionally to the surrounding text. They must not be so small that details are indistinguishable, or so large that they overwhelm the page.
- WordPress handles responsive resizing. Use the default alignment unless a specific size is required for clarity.
- Do not add borders to screenshots. WordPress applies a border to images by default.
- Use PNG format for screenshots and UI captures. Use JPG format for non-UI and non-technical illustrations such as diagrams or conceptual artwork.
- Capture screenshots at a minimum width of 1200 pixels. When embedding in WordPress, set the display width between 800 and 1000 pixels.
- Keep file size between 300 KB and 500 KB where possible.

### 11.5 Confidential and Personal Data

Screenshots must not contain real names, email addresses, user IDs, IP addresses, domain names, API keys, or any other personally identifiable or sensitive information.

- Replace sensitive data with realistic dummy data so the reader understands what the field should contain.
- Masking (blurring or black bars) is acceptable but dummy data is preferred.
- Use IANA-reserved example domains in any visible domain fields: `example.com`, `example.org`, `example.net`.

| Data Type | Replace With |
|---|---|
| IP addresses | `192.0.2.0/24` |
| MAC addresses | `<mac-address>` |
| Internal hostnames / FQDNs | `sample-hostname` |
| Non-standard port numbers | `<port>` |
| API keys | `api-key` |
| URLs containing internal domains | `<internal-url>` |
| Email address | `sample@domain.com`, `sample-admin@domain.com` |
| Phone / mobile numbers | `<contact-no>` |
| Human names (first, last, or full) | `User` |
| Usernames / login IDs | `sample-username` |
| Any type of ID | `<unique-id>` |
| SSO / OAuth tokens | `auth-token` |
| Internal domain names | `<domain>` |
| Netskope tenant URLs | `sample.goskope.com` |
| Customer / org names | `Sample Org` |
| Config names with customer identifiers | `<config-name>` |
| License keys | `<license-key>` |
| Policy names containing confidential data | `sample-policy-name` |

> **WARNING** Review every screenshot before publishing. One screenshot containing real credentials or PII can cause a security or compliance incident.

### 11.6 Alt Text

Every image must have descriptive alt text. Alt text is required for screen reader accessibility, improving SEO and AI translation quality.

- Describe the content and purpose of the image, not its visual appearance.
- Do not begin alt text with "Image of" or "Screenshot of" — screen readers announce the element type automatically.
- For decorative images, use an empty alt attribute.

| Do | Don't |
|---|---|
| Alt text: 'The Add Policy dialog box with the Name field highlighted in red.' | Alt text: 'Screenshot' |
| Alt text: 'Steering configuration page showing three active policies.' | Alt text: 'Image showing the UI' |
| Alt text: 'Onboard Zoom instance in SSPM.' | No alt text at all |

### 11.7 Updating Screenshots

Screenshots must be updated when the UI changes. Capture the new screenshot following the guidelines in this section, and replace the image in WordPress along with the alt text if needed.

Do not leave outdated screenshots in published articles. Outdated screenshots reduce reader trust and generate support tickets.

---
