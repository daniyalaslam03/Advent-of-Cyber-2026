# Day 8 Notes: Gobuster and defensive notes

## Quick reference

Typical Gobuster directory-enumeration pattern:

`gobuster dir -u https://TARGET -w /path/to/wordlist`

Useful options vary by version; review `gobuster dir --help` before use. Only scan systems for which explicit permission and scope exist.

A 200 response may indicate a resource, while 301/302 may reveal redirects and 403 may reveal an existing but forbidden path. Response codes alone are not proof of a vulnerability.

Never store credentials in publicly served configuration files. Keep secrets outside the document root and rotate any exposed credentials.

## Review questions

- What was the main security concept demonstrated in this room?
- What evidence would confirm that the behaviour occurred?
- Which defensive control would prevent or reduce the risk?
- What should be documented before declaring a finding?

## Reminder

Use these techniques only within an authorised scope. Verify tool syntax and platform behaviour against current documentation before applying them outside the training environment.
