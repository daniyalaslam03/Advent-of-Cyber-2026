# Day 9 Notes: IDOR review checklist

## Quick reference

Look for object identifiers in paths, query parameters, request bodies, and API calls.

Test with two authorised test accounts and compare access boundaries; do not access real users’ data.

Do not rely on hidden buttons, client-side checks, unguessable IDs, or URL secrecy.

Enforce object-level authorisation on the server for every read and write operation. Return an appropriate denial response and log suspicious cross-account access attempts.

## Review questions

- What was the main security concept demonstrated in this room?
- What evidence would confirm that the behaviour occurred?
- Which defensive control would prevent or reduce the risk?
- What should be documented before declaring a finding?

## Reminder

Use these techniques only within an authorised scope. Verify tool syntax and platform behaviour against current documentation before applying them outside the training environment.
