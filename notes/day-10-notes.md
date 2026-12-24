# Day 10 Notes: SQL injection prevention

## Quick reference

Vulnerable pattern to avoid: building SQL by concatenating raw user input into a query string.

Preferred pattern: parameterised statements / prepared queries, where values are bound separately from SQL syntax.

The SQL comment marker can affect how a query is parsed, but testing payloads should remain within an explicitly authorised lab.

Defence in depth: least-privilege database accounts, safe error handling, secure ORM usage, code review, and automated regression tests.

## Review questions

- What was the main security concept demonstrated in this room?
- What evidence would confirm that the behaviour occurred?
- Which defensive control would prevent or reduce the risk?
- What should be documented before declaring a finding?

## Reminder

Use these techniques only within an authorised scope. Verify tool syntax and platform behaviour against current documentation before applying them outside the training environment.
