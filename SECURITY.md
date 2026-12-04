# Security policy

## Supported versions

| Version | Supported |
| --- | --- |
| 1.x | ✅ |
| Below 1.0 | ❌ |

## Reporting a vulnerability

Please don't open a public issue for security problems.

Report privately through GitHub instead: go to the **Security** tab of this repo and choose **Report a vulnerability**. Include what you found, the steps to reproduce it and the version you used.

You'll get a reply within 7 days. If the report is confirmed, a fix will follow as soon as practical, and you'll be credited unless you'd rather not be.

## Scope

ux-boards is a local command-line tool. It reads a YAML spec you wrote, renders HTML with Jinja2 (autoescaping on), and optionally opens that HTML in a headless browser to export PDF and PNG. It makes no network calls of its own; the only outside requests are the font stylesheet a spec names in `visual.type.import_url`.

The most useful reports are about a spec that can run script or break out of the page when the boards are opened, or anything in the export step that reaches beyond the output folder.
