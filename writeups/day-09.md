# Day 9: Next Door Neighbour

**Room:** Next Door Neighbour  
**Focus:** Insecure Direct Object References (IDOR)

## Overview

An Insecure Direct Object Reference occurs when an application uses a user-controlled identifier to select an object but fails to verify that the current user is authorised to access that object. For example, an account page may contain a user_id parameter. Changing that value may cause the server to return another account’s information if authorisation is missing or incorrectly implemented.

The room uses an account portal to show how a seemingly ordinary URL parameter can determine which record is displayed. The vulnerability is not simply that an identifier is visible or predictable. The root cause is the server trusting the supplied identifier without enforcing ownership or an appropriate access policy. Random or complex identifiers can make guessing harder, but they do not replace authorisation checks.

A secure application should validate access on every request and every object operation. The server should derive the authenticated identity from the session or token, then verify that the requested record belongs to that identity or that the user has a legitimate role-based permission. Tests should cover reading, updating, deleting, and exporting objects across multiple user accounts. Logging and alerting can help identify repeated attempts to access other users’ records.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
