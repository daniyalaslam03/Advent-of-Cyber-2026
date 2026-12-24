# Day 6: hLLM Alone

**Room:** hLLM Alone  
**Focus:** LLMs and AI-assisted security

## Overview

Large language models generate text by repeatedly predicting a likely next token from the preceding context. A token may be a word, part of a word, or punctuation. Transformer architecture allows models to process relationships between tokens and use context when producing an answer. This is not the same as human understanding: a fluent response can still be inaccurate, incomplete, or fabricated. Such confidently presented incorrect output is commonly called a hallucination.

The practical tasks use an LLM as an assistant for security research and email triage. A useful workflow is to provide a clear role and objective, supply the complete message or relevant evidence, ask for suspicious indicators, and request reasoning that can be checked independently. The phishing example highlights the value of examining sender identity, lookalike domains, urgency, unexpected benefits, and links that do not match the claimed organisation. The research exercise demonstrates using an LLM to organise questions about critical services, assets, and potential threats.

An LLM should support an analyst, not replace verification. Treat outputs as hypotheses, validate technical claims against trusted sources, do not paste secrets or sensitive organisational data into unapproved services, and never follow operational recommendations blindly. The room also illustrates that AI can help defenders work through large amounts of text, but attackers can use the same technology to personalise convincing messages at scale.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
