# Security Policy

## Reporting a vulnerability

Please **do not** open a public GitHub issue for security problems.

Report vulnerabilities privately through GitHub:
**Security** tab → **Report a vulnerability** (private vulnerability reporting).

Include:
- a description of the issue and its impact,
- steps to reproduce,
- the affected version or commit.

We aim to acknowledge reports within 5 working days.

## Supported versions

This project is in early development and is **not yet approved for patient data**.
Only the default branch receives fixes.

## Known issues

The project runs on Laravel 5.4, which no longer receives security updates.
A migration to a supported Laravel and PHP version is planned before any
patient-facing release. Until then, the CI dependency audits are expected to fail.
