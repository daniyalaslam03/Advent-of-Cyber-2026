# Day 16: Footprints in the Snow

**Room:** Footprints in the Snow  
**Focus:** SSH brute-force detection

## Overview

SSH provides remote access to Linux systems and is a frequent target for password-guessing attacks. Automated tools can attempt many credentials, especially when attackers have usernames or information about an organisation. The room shows how the same activity appears from the attacker’s perspective and how defenders identify it in authentication logs.

Linux authentication records distinguish failed passwords, invalid usernames, and accepted logins. Repeated failures from one source, attempts across several accounts, and a successful login after many failures form a stronger signal than any single event. Analysts should correlate source IPs, timestamps, usernames, and outcomes to determine whether an account was actually accessed.

Defences include strong unique credentials, MFA or SSH keys, limiting SSH exposure, rate limiting, account monitoring, and tools such as fail2ban. If a successful compromise is suspected, preserve logs, contain the source, reset affected credentials from a trusted device, and review what the account could access.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
