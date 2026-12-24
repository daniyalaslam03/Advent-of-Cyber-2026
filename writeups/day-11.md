# Day 11: Say the Magic Words

**Room:** Say the Magic Words  
**Focus:** Direct prompt injection and LLM application security

## Overview

Prompt injection occurs when instructions supplied through user input or external content conflict with the intended instructions of an LLM-powered application. A model may follow malicious or misleading text because it processes the combined context as language rather than enforcing a hard security boundary between trusted instructions and untrusted content. The room demonstrates how a conversational assistant can be manipulated into changing its behaviour or revealing information it should not disclose.

The important distinction is between a model’s system instructions and the content it is asked to process. System instructions define intended behaviour, but they are not a cryptographic access-control mechanism. If an application places secrets in the model context and relies only on a prompt saying “do not reveal them,” the design is fragile. Tool access, sensitive data, and privileged actions must be controlled outside the model.

Safer designs minimise sensitive context, separate trusted instructions from untrusted content, validate model outputs, restrict tools through explicit allowlists and permission checks, and require human approval for consequential actions. Treat model output as untrusted input to downstream systems. Logging, adversarial testing, and clear user-facing boundaries are essential for applications that combine LLMs with private data or tools.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
