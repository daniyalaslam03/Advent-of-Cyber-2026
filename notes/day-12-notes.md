# Day 12 Notes: Race-condition prevention

## Quick reference

Race condition: outcome depends on the timing of concurrent operations.

TOCTOU: a resource changes between the time it is checked and the time it is used.

Atomicity: an operation happens completely or not at all.

Use transactions, locks, unique constraints, idempotency keys, and concurrency tests. Define the invariant first, then enforce it at the database or service layer.

## Review questions

- What was the main security concept demonstrated in this room?
- What evidence would confirm that the behaviour occurred?
- Which defensive control would prevent or reduce the risk?
- What should be documented before declaring a finding?

## Reminder

Use these techniques only within an authorised scope. Verify tool syntax and platform behaviour against current documentation before applying them outside the training environment.
