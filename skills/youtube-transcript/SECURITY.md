# Security policy

## Supported versions

Only the latest version of this skill on the `main` branch is supported. Fixes are made there and are not backported.

| Version | Supported |
| ------- | --------- |
| 1.x     | Yes       |
| < 1.0   | No        |

## What the skill does

The skill tells an agent to call one API, `https://transcriptfetch.com` (or `$TRANSCRIPTFETCH_BASE_URL` if set), with the user's key from `$TRANSCRIPTFETCH_API_KEY`. It never reads local files, never sends workspace data and never asks for a password.

## Reporting a vulnerability

Please report a vulnerability privately, not in a public issue:

- Use GitHub's private vulnerability reporting on this repository (Security tab, "Report a vulnerability"), or
- Email support@transcriptfetch.com with "Security" in the subject.

We reply within 3 business days and tell you when a fix is published.
