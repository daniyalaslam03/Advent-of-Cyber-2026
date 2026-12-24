# Day 15: Who Turned Out the Lights?

**Room:** Who Turned Out the Lights?  
**Focus:** Wireshark and network traffic analysis

## Overview

The room investigates a blackout by examining a saved packet capture. A packet is a unit of network communication; a PCAP preserves traffic for later analysis. Wireshark’s packet list, protocol details, and raw-byte panes let an analyst move from a high-level view to the exact fields and payload of a selected packet.

The practical workflow is to open the capture, establish its time range, identify relevant endpoints, apply display filters, and follow conversations when a sequence of packets needs to be reconstructed. DNS, TCP, and HTTP traffic can reveal name lookups, connection behaviour, and application requests. Repeated connections or unusual destinations may provide clues, but conclusions should be based on multiple fields and the surrounding context.

A capture is evidence: preserve the original, work on a copy, record filters and timestamps, and correlate findings with endpoint and server logs. Cleartext protocols can expose sensitive information, reinforcing the importance of encryption. This room develops the habit of turning raw network data into a concise, reproducible investigation.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
