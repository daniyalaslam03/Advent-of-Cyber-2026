# Day 13: Neighbourhood Watch

**Room:** Neighbourhood Watch  
**Focus:** SIEM fundamentals and alert investigation

## Overview

A Security Information and Event Management platform collects and correlates logs from endpoints, servers, network devices, and applications. It normalises and stores events, applies detection rules, and raises alerts when activity matches suspicious patterns. The room frames an investigation around a blackout and a potentially compromised industrial controller, showing how defenders move from a broad alert to a specific, evidence-backed incident assessment.

A log source may be host-based, network-based, application-based, or security-device-based. An event is an individual recorded occurrence; an alert is generated when one or more events satisfy a detection condition. A notable event should be investigated in context: identify the asset, establish the expected behaviour, inspect timestamps and destinations, compare activity with approved baselines, and determine whether the sequence indicates a real incident.

The room reinforces that an alert is not automatically proof of compromise. Analysts should preserve evidence, document what is known and unknown, assess impact, and escalate according to procedure. In operational technology environments, safety and availability matter: do not make changes to controllers or production systems without authorisation and an approved response plan.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
