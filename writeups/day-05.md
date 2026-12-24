# Day 5: OSINT: The Town's Digital Footprint

**Room:** OSINT: The Town's Digital Footprint  
**Focus:** OSINT

## Overview

Public information can reveal far more than a person or organisation intends. The room follows an attacker’s research process: inspect a public website, consult its robots.txt file for paths that crawlers should avoid, review a publicly downloadable annual report, inspect its PDF metadata, and correlate a username with a staff identity. The important lesson is that information does not need to be stolen to be useful to an attacker; it may already be exposed through ordinary publishing practices.

The investigation demonstrates a practical OSINT chain: identify public sources, discover overlooked content, extract metadata, and connect small clues. robots.txt is a convention for web crawlers, not an access-control mechanism. A path listed there may still be reachable by anyone who knows its URL. PDF metadata can retain creator names, timestamps, software details, and other identifying information. A username reused across public platforms can help link otherwise separate pieces of a person’s digital footprint.

Defensively, organisations should review public websites and documents before publication, remove unnecessary metadata, avoid publishing sensitive internal paths, use proper authentication and authorisation for private content, and periodically assess their public exposure. The room reinforced that targeted phishing often begins with reconnaissance rather than a technical exploit.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
