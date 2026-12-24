# Day 21 Notes: Linux privilege escalation

## Quick reference

`id` identifies current user and groups. `sudo --version` reports installed sudo version. Review SUID files and privilege boundaries. CVE-2025-32463 is a sudo privilege-escalation issue covered in the lab; patch affected systems and verify vendor guidance.

## Review checklist

- What evidence supports the finding?
- What is the root cause or permission boundary involved?
- Which defensive control would prevent or detect the behaviour?
- What must be documented before closing the investigation?

## Safety reminder

Use commands and techniques only in the TryHackMe lab or another explicitly authorised environment. Verify syntax and current platform behaviour before applying them elsewhere.
