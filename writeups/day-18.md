# Day 18: Homemade

**Room:** Homemade  
**Focus:** Living Off the Land and Windows telemetry

## Overview

Living Off the Land (LOTL) describes the abuse of legitimate operating-system tools for malicious purposes. PowerShell, certutil, and Task Scheduler are useful administration utilities, but can also be used to download payloads, execute scripts, or establish persistence. Their presence is not inherently malicious; context and behaviour matter.

The investigation uses process telemetry and command-line evidence to reconstruct suspicious execution. Parent-child process relationships, encoded PowerShell, download destinations, files written to disk, and scheduled-task configuration help establish a sequence. Sysmon process-creation events are especially useful when correlated with network and file activity. LOLBAS documents Windows binaries, scripts, and libraries that can be abused.

Defenders should enable appropriate logging, monitor unusual command lines and process trees, restrict execution where practical, apply least privilege, and review scheduled tasks. Detection should focus on suspicious combinations of behaviour rather than blindly blocking legitimate utilities.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
