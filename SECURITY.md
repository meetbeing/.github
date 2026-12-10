# Security Policy

English | [中文](SECURITY.zh.md)

## Reporting a vulnerability

Use GitHub private vulnerability reporting for any repository in this organization:

<https://github.com/meetbeing/.github/security/advisories/new>

Please do not open a public issue, pull request or discussion containing anything that
could be used against users: working exploit code, credentials, or reproduction steps
against a live service.

## What makes a report actionable

- The repository, and the version, tag or commit you tested
- A minimal path that reproduces it, and whether it reproduces every time
- What you observed, and what you expected instead
- Who can trigger it, what it requires, and the worst outcome you can see

Screenshots and logs help. Redact tokens and personal data first.

## Scope

**In scope** — the code and the protocol documents published by this organization.

**Out of scope** — any hosted service we operate, and any third-party service. Please do
not scan, load-test or attempt to access them. If you believe one of them is affected,
report it to us first; we will agree on what may be tested and how, in writing.

**Not treated as a vulnerability** — findings that require a compromised device or an
already privileged local user; missing hardening headers on static documentation; scanner
output without a demonstrated impact.

## What we commit to

- Acknowledge the report, and say whether we can reproduce it
- Keep you informed until it is fixed
- Agree disclosure timing with you before publishing
- Credit you by name or handle if you want credit

There is no paid bounty program at this time.
