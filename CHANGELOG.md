# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/).

Each source file carries its own version in its header: `email_validator.sql` **3.1.0**, `email_validator.css` **3.2.0**, `email_validator.js` **3.3.0**.

## [3.3.0] - 2026-11-15

### Changed
- Repository restructured: source files moved to `src/`, screenshots to `docs/images/`, MIT `LICENSE` and this changelog added.
- `email_validator_plsql.sql` renamed to `src/email_validator.sql`, matching the naming of the CSS and JS files. The code is unchanged.

### Fixed (docs)
- The *Local regex* default in the custom attributes table now renders correctly on GitHub — its backtick and `|` characters previously broke the code formatting and the table.
- The rule count is now accurate: 16 independent rules.
- The server-side validation tip now points to a page or item validation, matching Step 3 (the plugin's Validation Procedure field stays empty).

## [3.1.0]

- Version published in the original blog post: render procedure 3.1.0, stylesheet 3.2.0, client-side script 3.3.0.
