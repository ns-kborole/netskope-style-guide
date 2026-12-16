---
title: "13. Terminology"
layout: default
nav_order: 13
---

### 13.1 UI Element Terms

| Term | Definition |
|---|---|
| Screen | The physical monitor or laptop screen. |
| Page | The browser-based web UI; everything visible in the browser window. |
| Window | A pop-up or overlaid element displayed on top of the page. |
| Pane | A defined section within a page or window. |
| Dialog box | A system-generated window that appears for a specific purpose, such as a confirmation or warning. |
| Tab | A labelled navigational element that reveals a section of a page or window. |
| Panel | A collapsible or expandable section of the UI. |

### 13.2 Prepositions with UI Elements

| Preposition | Use with |
|---|---|
| in | Items inside a boundary: in a box, in a list, in a drop-down, in a window, in a dialog box |
| on | Items in contact with a surface: on the desktop, on a menu, on a page, on a tab, on the toolbar |
| Do not use 'on' with buttons or keys. | Click **Save**. Not: Click on **Save**. |

### 13.3 Interaction Verbs

| Action | Correct verb |
|---|---|
| Selecting a UI option | click, select, choose |
| Pressing a keyboard key | press |
| Entering text in a field | enter, type |
| Toggling a switch | enable, disable, turn on, turn off |
| Navigating to a page | go to, navigate to, open |
| Do not use: | 'click on', 'press on', 'hit' |

### 13.4 Feature Availability Stages

Netskope features are either in Beta or General Availability (GA). Each stage requires specific documentation treatment. Use the exact text specified below — do not paraphrase.

**Beta**

Beta features are available to customers who request early access. Check the Beta option in the release notes EA page to mark an item as Beta.

**General Availability (GA)**

No availability banner is required for features at General Availability. In the release notes feature list, append `(GA)` in parentheses after the feature name when the feature transitions from Beta to GA:

- Next Generation API Data Protection — General Availability (GA) of Box

**End of Life / End of Support (EOL/EOS)**

EOL and EOS announcements have their own article format on docs.netskope.com. When documenting a deprecation:

- State the feature name, the version it is deprecated in, and the date it will be removed.
- Link to the EOL/EOS announcements page.
- Update the affected feature articles with a deprecation notice.

See Section 20. Deprecated Content for details.

---

### 13.5 Approved Terminology List

The following terms are approved or rejected for use in Netskope documentation. This list is maintained by the Technical Publications team in collaboration with Product Marketing.

| Approved Term | Rejected Synonyms | Notes |
|---|---|---|
| Beta | Preview, Early Access | Use 'Beta' exactly as written. Append (Beta) in release notes. |
| General Availability (GA) | Generally Available | Use full term on first mention. Abbreviate to GA after. |
| dialog box | dialog, dialogue, popup | Always two words, lowercase. |
| select | tick, check (for checkboxes) | Use 'select' for checkboxes; 'click' for buttons. |
| enable / disable | turn on / turn off (for UI toggles) | Either form is acceptable for toggles; be consistent within an article. |
| Netskope tenant | instance, environment | Use 'tenant' when referring to the customer's Netskope environment. |
| choose | pick, opt for | Use when asking the reader to make a selection from a list or menu. |
| allowlist | whitelist | Use for lists of permitted IPs, domains, URLs, or apps. |
| blocklist, denylist | blacklist | Use for lists of blocked IPs, domains, URLs, or apps. |
| primary, main | master | Use in database relationships and steering configurations. |
| secondary, replica | slave | Use in database relationships and device configurations. |
| main branch | master branch | Use when referencing Git or version control. |
| drop, discard, null route | blackhole | Use in network routing and traffic steering contexts. |
| on-path attack | man-in-the-middle, MITM | Use when describing this category of security attack. |
| stop, terminate | kill | Use in CLI commands and process management. |
| confidence check, smoke test | sanity check | Use in QA and testing procedures. |
| legacy, previously approved | grandfathered | Use in policy exceptions and licence terms. |
| built-in, default, core | native | Use in feature and integration descriptions. |
| limit, restrict, degrade | cripple | Use when describing feature limitations or licence restrictions. |
| stop, cancel, terminate | abort | Use in CLI commands and API operations. |
| unresponsive, stalled | hung | Use when describing system or client states. |
| FedRAMP tenant, PBMM tenant | GovCloud, Compliance Stack, Compliance Environment, Compliance Account, Gov tenant | FedRAMP is the US government cloud environment; PBMM is the Canadian equivalent. Always use the specific term — do not combine them unless both apply. |

---
