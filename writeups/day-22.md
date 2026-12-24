# Day 22: Booby-Trapped Invite

**Room:** Booby-Trapped Invite  
**Focus:** Indirect prompt injection

## Overview

Indirect prompt injection occurs when an LLM application reads external content—such as a webpage, document, or email—that contains malicious instructions. The user may not see those instructions, but the model may still interpret them as part of its context and change its behaviour. The risk increases when the model can access private data or invoke tools.

The key lesson is that prompts alone cannot enforce security boundaries. A model may confuse untrusted content with instructions, so the application must enforce permissions outside the model. Limit the information and tools available, isolate retrieved content, validate tool arguments and outputs, and require confirmation before consequential actions.

Treat model output as untrusted input to downstream systems. Test the complete workflow—including retrieval, model reasoning, and tool execution—and log actions so unexpected behaviour can be investigated.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
