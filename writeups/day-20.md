# Day 20: Casing the Joint

**Room:** Casing the Joint  
**Focus:** Nmap, service detection, and port knocking

## Overview

Nmap helps discover hosts, open ports, and exposed services. A default scan does not test every possible TCP port, so scan coverage must be selected deliberately. Service/version detection can provide additional context about what is listening. UDP requires separate consideration because its scanning behaviour differs from TCP.

The room combines port scanning with service banners and port knocking. A port-knocking service watches for a specific sequence of connection attempts and may change firewall behaviour when the sequence is observed. This can hide a service from casual discovery, but it is not strong authentication: anyone who learns the sequence may be able to trigger it.

In an authorised assessment, document the target, scan type, ports, timing, and observed service information. Avoid aggressive scans on production systems without approval. Defenders should use strong authentication, segmentation, restrictive firewall rules, service hardening, and monitoring rather than relying on obscurity.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
