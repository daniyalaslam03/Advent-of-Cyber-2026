# Day 10: Let Myself In

**Room:** Let Myself In  
**Focus:** SQL injection and authentication bypass

## Overview

SQL injection occurs when untrusted input is incorporated into a database query as executable SQL rather than treated strictly as data. If an application constructs a login query through unsafe string concatenation, specially crafted input may change the query’s logic and bypass intended authentication checks. The room demonstrates the impact against a fictional bank portal and explains why the problem exists at the boundary between application input and database execution.

The central defensive principle is to use parameterised queries or prepared statements. These separate the query structure from user-supplied values, preventing input from changing the SQL syntax. Input validation and output handling remain important, but filtering suspicious characters is not a reliable substitute for parameterisation. Database accounts should also have only the permissions required by the application, and sensitive authentication logic should be implemented carefully.

During an assessment, identify where user input reaches database operations, use a controlled test environment, and record evidence of the behaviour without extracting unrelated records. Developers should avoid exposing detailed database errors to users, keep database drivers and frameworks updated, and add regression tests for authentication and query handling.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
