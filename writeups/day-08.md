# Day 8: Behind Every Door

**Room:** Behind Every Door  
**Focus:** Content discovery with Gobuster

## Overview

Web applications often expose resources that are not linked from the home page. Directory and file enumeration tests a web server for common paths using a wordlist. Gobuster automates these requests and reports responses that may indicate directories, files, or application endpoints. This is useful during an authorised assessment because a forgotten administration route or exposed configuration file can create a security weakness even when the public website looks ordinary.

The room demonstrates how a discovery workflow can lead from an unlinked administrative panel to a configuration file and then to an application login. The key security lesson is that obscurity is not access control. Hiding a URL from navigation does not stop a visitor from requesting it directly. Configuration files may contain credentials, API keys, database settings, or other secrets and should never be served as public web content.

Enumeration must be scoped and rate-conscious. Use an approved target, a suitable wordlist, and conservative request rates. Interpret status codes and response sizes rather than assuming every result is valid. Once a potentially exposed resource is found, document its path and evidence without accessing unrelated data. Remediation includes server-side access controls, removal of secrets from web roots, secret rotation, safe deployment configuration, and monitoring for unusual path discovery.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
