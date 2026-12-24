# Day 23 Notes: AWS IAM

## Quick reference

Review users, groups, roles, identity policies, resource policies, and trust policies. `sts:AssumeRole` requires both caller permission and a trusting role. Restrict S3 and Lambda access, use temporary credentials, apply least privilege, and monitor role assumptions with CloudTrail.

## Review checklist

- What evidence supports the finding?
- What is the root cause or permission boundary involved?
- Which defensive control would prevent or detect the behaviour?
- What must be documented before closing the investigation?

## Safety reminder

Use commands and techniques only in the TryHackMe lab or another explicitly authorised environment. Verify syntax and current platform behaviour before applying them elsewhere.
