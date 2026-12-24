# Day 12: Last Cookie Standing

**Room:** Last Cookie Standing  
**Focus:** Race conditions and TOCTOU

## Overview

A race condition occurs when a system’s behaviour depends on the timing or ordering of concurrent operations. If two requests check and modify the same resource at nearly the same time, both may pass a check that should only succeed once. The room demonstrates this through a report workflow that should issue one valid investigation token per report but can be manipulated by sending concurrent requests.

This is an example of a time-of-check to time-of-use (TOCTOU) problem. The application checks that a token has not yet been issued, but before the state is safely updated, another request performs the same check. Both requests can then proceed. The underlying issue is not necessarily the AI classifier or the HTTP method; it is the lack of an atomic state transition and concurrency control around a business rule.

The correct design makes the check-and-update operation atomic. Depending on the database and workflow, this may use a transaction with appropriate isolation, row-level locking, a unique constraint, compare-and-swap logic, or an idempotency key. Tests should send concurrent requests and verify that the invariant remains true under load. A rule such as “one report has one valid token” must be enforced by the data layer, not just by the user interface.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
