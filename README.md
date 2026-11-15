# Email Validator — Oracle APEX Item Plugin

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Oracle APEX](https://img.shields.io/badge/Oracle%20APEX-Item%20Plugin-F80000)
![PL/SQL](https://img.shields.io/badge/PL%2FSQL-Oracle-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E)
![Version](https://img.shields.io/badge/version-3.3.0-informational)

> Real-time email validation for Oracle APEX: a live rule checklist under the field while the user types, with zero server round trips.

<p align="center">
  <img src="docs/images/email-validator-rules.png" alt="Real-time email validator popover listing failed rules and active notices under an email field" width="560">
</p>

**By Hassaan Ahmed Tahir — Senior Oracle APEX Developer · [Read the full tutorial](https://apexwithhassaan.vercel.app/blog/email-validator-plugin)**

Lightweight, fully configurable Oracle APEX **Item Plugin** that validates email addresses in real time — while the user types, with zero round trips to the server.

Client-side email checks usually mean one of two things: a weak `type="email"` browser check, or a jarring error message that only appears after the user hits Submit. This plugin instead watches the field on every keystroke, evaluates a configurable rule set (required, single `@`, no double dots, TLD pattern, domain whitelist, disposable-domain blocklist, length limits, and more), and renders a live checklist popover under the field — green when everything passes, red rows for whatever still fails.

> ✅ **End result:** A fully reusable, config-driven email validator plugin — over a dozen toggleable rules, bilingual (DE/EN) messaging, and an optional "block this button until valid" behavior — all controlled from the page designer, zero extra plumbing.

---

## ✨ Features

- **16 independent rules** — required value, no spaces, exactly one `@`, text before and after `@`, top-level domain required, no double dots, no leading/trailing dots or hyphens, allowed-character patterns for the local part, domain and TLD, min/max length, approved-domain list and blocked (disposable) domains
- **Live popover** — red rows for every rule that still fails, a single green line once the value passes
- **Helpful notices** — auto-lowercase, maximum length and allowed domains shown as blue info rows
- **Button gating** — optionally blocks a button (by Static ID) until the email is valid, with a hover hint explaining why
- **Bilingual** — every message switches between German and English from the browser language
- **Portal popover** — attached to `<body>`, so no container can clip it
- **Zero external libraries** — native PL/SQL, pure-CSS icons and vanilla JavaScript

---

## 📁 Repository structure

```
apex-email-validator-plugin/
├── src/
│   ├── email_validator.sql       # PL/SQL render procedure (plugin Source)
│   ├── email_validator.css       # plugin file: field states, popover, hint
│   └── email_validator.js        # plugin file: rule engine and popover
├── docs/images/                  # screenshots used in this README
├── CHANGELOG.md
├── LICENSE                       # MIT
└── README.md
```

> ⚠️ **Note:** To install the plugin into your own APEX workspace, follow the steps below and paste each file into the matching section of the plugin definition — Source, Files (CSS) and Files (JavaScript).

---

## 🚀 Quick install

1. In your APEX app, go to **App Builder → Shared Components → Plug-ins → Create**
2. Follow the steps below to configure the plugin's Name, Callbacks, Attributes, and Files sections
3. Paste [`src/email_validator.sql`](./src/email_validator.sql) into the plugin's **Source**
4. Upload `email_validator.css` and `email_validator.js` under **Files**
5. Create a page item, set its **Type** to `Email validator`, configure the rules you want, and run the page

---

## 📑 Table of Contents

1. [Create the Plugin (Name, Internal Name, Type)](#1-create-the-plugin-name-internal-name-type)
2. [Add the PL/SQL Source Code](#2-add-the-plsql-source-code)
3. [Set the Callback — Render Procedure Name](#3-set-the-callback--render-procedure-name)
4. [Configure "Supported For"](#4-configure-supported-for)
5. [Check the Standard Attributes](#5-check-the-standard-attributes)
6. [Create the Attribute Groups First](#6-create-the-attribute-groups-first)
7. [Set Up the Custom Attributes](#7-set-up-the-custom-attributes)
8. [Add the CSS File](#8-add-the-css-file)
9. [Add the JavaScript File](#9-add-the-javascript-file)
10. [Link Both Files Under "File URLs to Load"](#10-link-both-files-under-file-urls-to-load)
11. [Apply Changes to the Plugin](#11-apply-changes-to-the-plugin)
12. [Create the Page Item and Test It](#12-create-the-page-item-and-test-it)

---

## 1. Create the Plugin (Name, Internal Name, Type)

Head to **Shared Components → Plug-ins → Create** and fill in the Name section exactly as shown below:

| Field | Value |
|---|---|
| Name | Email validator |
| Internal Name | EMAIL_VALIDATOR |
| Type | Item |

---

## 2. Add the PL/SQL Source Code

In the **Source** section, paste the full contents of [`src/email_validator.sql`](./src/email_validator.sql).

This procedure reads every configured attribute, prints them all as `data-*` attributes on a wrapper span (so the client-side script can pick up the exact rule configuration with zero extra AJAX calls), renders the actual `<input type="email">` with the standard APEX icon markup, and finally builds the empty popover skeleton that JavaScript fills in at runtime.

> 💡 **Tip:** Client-side checks are UX feedback only. Never rely on this popover alone for security — the authoritative check must still run server-side in a page or item validation, since JavaScript can always be disabled or bypassed.

---

## 3. Set the Callback — Render Procedure Name

Scroll to the **Callbacks** section and enter the render procedure's name so APEX knows which procedure to call whenever this plugin needs to be drawn:

| Field | Value |
|---|---|
| Render Procedure/Function Name | `render_email_validator` |

Meta Data, AJAX, and Validation Procedure fields stay empty — every check runs client-side against the `data-*` attributes already printed on the wrapper.

---

## 4. Configure "Supported For"

Under **Supported for**, tick both Component Types:

- ☑️ Page Items
- ☑️ Interactive Grid Columns

---

## 5. Check the Standard Attributes

In **Standard Attributes**, enable the checkboxes below. Since this plugin renders its own native `<input type="email">` with a real icon and placeholder, we expose all of the standard text-item behaviors a developer would expect:

| ✅ Enabled | ✅ Enabled |
|---|---|
| Is Visible Widget | Standard Form Element |
| Session State Changeable | Has Source Attributes |
| Has Escape Special Characters Attribute | Has Quick Pick Attributes |
| Has Element Attributes | Has Placeholder Attribute |
| Has Icon Attribute | Has Encrypt Session State Attribute |

Everything else (Has List of Values, Has Link, Has Filter, Format Mask, etc.) stays unchecked — this is a plain text-style item, not an LOV-driven one.

---

## 6. Create the Attribute Groups First

With over a dozen configurable rules, throwing every custom attribute into one flat list would be unusable in the page designer. Before adding any attributes, create these **Attribute Groups** so everything lands in a logical, collapsible section:

| Title | Sequence |
|---|---|
| Button control | 5 |
| Basic validation | 10 |
| Format validation | 20 |
| Character validation | 30 |
| Allowed patterns | 40 |
| Length validation | 60 |
| Approved domains | 70 |
| Blocked domains | 80 |

> 💡 **Tip:** Groups are created once, up front, precisely so that when you add each custom attribute in the next step you simply pick its group from a dropdown instead of reorganizing things afterward.

---

## 7. Set Up the Custom Attributes

Now add each Custom Attribute, mapped to its `p_item.attribute_0N` value and assigned to the group it belongs to. A few attributes (the regex patterns, min/max length, and domain lists) are marked **Required** and use **Depending on** so they only appear once their matching Yes/No gate is switched on:

| Label | Group | Seq | Attr # | Type | Req. | Default | Depends On |
|---|---|---|---|---|---|---|---|
| Button Static ID | Button control | 20 | 2 | Text | No | — | — |
| Required value | Basic validation | 100 | 1 | Yes/No | No | N | — |
| Auto lowercase | Basic validation | 50 | 3 | Yes/No | No | N | — |
| No spaces | Basic validation | 200 | 11 | Yes/No | No | N | — |
| Only 1 @ | Basic validation | 300 | 12 | Yes/No | No | N | — |
| Text before @ | Basic validation | 400 | 13 | Yes/No | No | N | — |
| Text after @ | Basic validation | 500 | 14 | Yes/No | No | N | — |
| Require TLD | Basic validation | 600 | 18 | Yes/No | No | N | — |
| No double dots | Format validation | 100 | 15 | Yes/No | No | N | — |
| Local edge | Format validation | 200 | 16 | Yes/No | No | N | — |
| Domain edge | Format validation | 300 | 17 | Yes/No | No | N | — |
| Local check | Character validation | 100 | 4 | Yes/No | No | N | — |
| Domain check | Character validation | 500 | 25 | Yes/No | No | N | — |
| TLD check | Character validation | 500 | 24 | Yes/No | No | N | — |
| Local regex | Allowed patterns | 250 | 21 | Text | Yes | `` ^[A-Za-z0-9!#$%&'*+/=?^_`{\|}~.-]+$ `` | Character validation – Local check |
| Domain regex | Allowed patterns | 400 | 20 | Text | Yes | `^[A-Za-z0-9.-]+$` | Character validation – Domain check |
| TLD regex | Allowed patterns | 600 | 19 | Text | Yes | `^[A-Za-z]+$` | Character validation – TLD check |
| Min. check | Length validation | 100 | 22 | Yes/No | No | N | — |
| Min. length | Length validation | 200 | 7 | Number | Yes | 5 | Length validation – Min. check |
| Max. check | Length validation | 300 | 23 | Yes/No | No | N | — |
| Max. length | Length validation | 400 | 8 | Number | Yes | 50 | Length validation – Max. check |
| Restrict access | Approved domains | 100 | 6 | Yes/No | No | N | — |
| Domain list | Approved domains | 200 | 9 | Text | Yes | gmail.com,outlook.com,hotmail.com,yahoo.com,icloud.com,gmx.de,web.de | Approved domains – Restrict access |
| Block domains | Blocked domains | 100 | 5 | Yes/No | No | N | — |
| Domain list | Blocked domains | 200 | 10 | Text | Yes | mailinator.com,yopmail.com,10minutemail.com,guerrillamail.com,temp-mail.org | Blocked domains – Block domains |

> ✅ **Why "Depending on" matters here:** A developer only ever sees the "Local regex" text field once they've switched "Local check" to Yes. This keeps the attribute list clean for the common case (most people just want a handful of toggles on) while still exposing full pattern control for anyone who needs it.

---

## 8. Add the CSS File

Under **Files**, create `email_validator.css` and paste the contents of [`src/email_validator.css`](./src/email_validator.css) from this repo.

This stylesheet handles the invalid-field red outline, the fixed-position popover (attached to `<body>` so no ancestor overflow can clip it), the red/green/blue rule rows drawn with pure CSS icons — no icon-font dependency — and the "blocked button" hint tooltip.

---

## 9. Add the JavaScript File

Now create `email_validator.js` and paste the contents of [`src/email_validator.js`](./src/email_validator.js) from this repo.

This is the heart of the plugin — it reads every `data-*` attribute back off the wrapper, builds a rule table, re-evaluates it on every keystroke, renders the live popover (bilingual DE/EN based on `navigator.language`), and — if a Button Static ID was configured — disables that button and shows a floating "please enter a valid email first" hint until the field passes.

**Core capabilities of the script:**
- Reads all configuration straight from `data-*` attributes — no extra AJAX call needed
- Builds an array of active rules based on which Yes/No gates are switched on
- Re-validates on every `input` event and re-renders the popover
- Positions the popover using `getBoundingClientRect()`, attached to `<body>` (portal pattern) so no parent container can clip it
- Optional: disables a target button by Static ID until the field is valid, and shows a floating hint on hover explaining why

---

## 10. Link Both Files Under "File URLs to Load"

Scroll to **File URLs to Load** and reference both minified files using APEX's plugin file substitution syntax — APEX automatically generates and serves the `#MIN#` versions once the files are uploaded:

| Field | Value |
|---|---|
| Cascading Style Sheet | `#PLUGIN_FILES#email_validator#MIN#.css` |
| JavaScript | `#PLUGIN_FILES#email_validator#MIN#.js` |

---

## 11. Apply Changes to the Plugin

Click **Apply Changes** — the plugin is now fully registered and ready to be attached to any page item in the application.

> ✅ We're finished with the plugin itself. Everything from here is about testing it on a real page.

---

## 12. Create the Page Item and Test It

On your page, create a new page item:

| Field | Value |
|---|---|
| Name | P3_EMAIL |
| Type | Email validator |

Then, in the item's attribute groups, switch on the rules you want to test — for a solid first pass, turn on *Required value*, *Only 1 @*, *Text before @*, *Text after @*, *Require TLD*, *No double dots*, and *Min. check*. Save and run the page.

Start typing in the field — the popover appears immediately underneath it and updates on every keystroke: red rows for whatever rule currently fails, collapsing down to a single green "All validations passed" line the moment the value is clean. No page submit, no round trip — pure real-time feedback.

> 💡 **Tip:** To try the button-blocking behavior, give your Submit (or Create) button a Static ID, then paste that same ID into the plugin's *Button Static ID* attribute. The button will visibly dim and refuse clicks until the email field passes every active rule — hover it while blocked to see the floating reason box.

---

## Why This Approach Works So Well

- **Truly real-time** — validates on every keystroke via the native `input` event, not on blur or on submit
- **Fully configurable** — 16 independent rules, each gated by its own Yes/No attribute, so a developer only turns on what they need
- **Bilingual out of the box** — every message switches between German and English based on `navigator.language`, with zero extra configuration
- **Optional button gating** — point it at any button's Static ID and it disables that button (with a floating explanation) until the field is valid
- **Portal-pattern popover** — attached to `<body>` and positioned with `getBoundingClientRect()`, so it always floats correctly no matter what container the item sits in

---

## 📸 Screenshots

<p align="center">
  <img src="docs/images/email-validator-rules.png" alt="Real-time email validator popover listing failed rules and active notices under an email field" width="814"><br>
  <em>The validator popover live on a login page — failed rules in red, active notices (auto-lowercase, max length) in blue</em>
</p>

---

That's the full build — from an empty plugin shell to a production-ready, fully bilingual, real-time email validator with optional button control. If you build this into your own app, feel free to open an issue and share which rule combinations you use most!

---

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## 📄 License

Released under the [MIT License](LICENSE) — free to use, modify and redistribute in personal and commercial projects.

---

## 🙏 Credits

Built by **Hassaan Ahmed Tahir** — Senior Oracle APEX Developer.
Special thanks to **Sajjad Hanifa** for his continued guidance and support in shaping these features and building them right.

📌 Read the full step-by-step write-up on **[APEX with Hassaan](https://apexwithhassaan.vercel.app/blog/email-validator-plugin)**, and keep an eye on the blog for more Oracle APEX plugins and tutorials.
