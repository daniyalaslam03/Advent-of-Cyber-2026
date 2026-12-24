# Day 16 Notes: SSH brute-force detection

## Quick reference

Review authentication logs for failed passwords, invalid users, and accepted logins. Correlate source IP, username, timestamp, and outcome. Repeated failures followed by a success may indicate compromise. Use MFA or keys, rate limits, restricted SSH exposure, and alerting.

## Review checklist

- What evidence supports the finding?
- What is the root cause or permission boundary involved?
- Which defensive control would prevent or detect the behaviour?
- What must be documented before closing the investigation?

## Safety reminder

Use commands and techniques only in the TryHackMe lab or another explicitly authorised environment. Verify syntax and current platform behaviour before applying them elsewhere.
