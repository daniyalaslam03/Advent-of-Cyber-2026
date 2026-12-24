# Day 11 Notes: Prompt-injection defence

## Quick reference

System prompt: the high-priority instruction context supplied by the application.

Direct prompt injection: malicious instructions supplied directly by a user.

Do not place secrets in prompts as a substitute for access control.

Enforce authorisation in application code, limit tool capabilities, validate arguments and outputs, isolate untrusted content, and require confirmation for sensitive actions.

## Review questions

- What was the main security concept demonstrated in this room?
- What evidence would confirm that the behaviour occurred?
- Which defensive control would prevent or reduce the risk?
- What should be documented before declaring a finding?

## Reminder

Use these techniques only within an authorised scope. Verify tool syntax and platform behaviour against current documentation before applying them outside the training environment.
