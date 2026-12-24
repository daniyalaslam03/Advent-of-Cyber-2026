# Day 21: Top of the Stairs

**Room:** Top of the Stairs  
**Focus:** Linux privilege escalation and sudo

## Overview

Privilege escalation occurs when a user obtains permissions beyond those intended for their account. On Linux, root has broad control over the machine. The room introduces SUID permissions and demonstrates why privileged components and administrative tools must be configured and patched carefully.

The investigation begins with enumeration: identify the current user and groups, inspect privileges, review SUID files, and check software versions. It focuses on CVE-2025-32463, a sudo privilege-escalation vulnerability. Checking the installed version and understanding the affected behaviour helps determine whether a system may be exposed. Any proof of exploitation belongs only in the provided lab.

Defenders should patch affected sudo versions, minimise privileged software, review SUID executables, restrict administrative access, and monitor unexpected privilege transitions. Least privilege limits the impact of a compromised low-privilege account.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
