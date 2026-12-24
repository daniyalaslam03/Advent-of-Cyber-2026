# Day 17: Unwrap the Evidence

**Room:** Unwrap the Evidence  
**Focus:** File signatures, metadata, and hidden data

## Overview

The room explores how files can be identified and investigated beyond their visible appearance. File signatures (magic bytes) help identify formats; corruption to a signature can cause a valid file to appear as generic data. Hex inspection can help an analyst understand what is missing and repair a copy when the evidence supports the change.

Metadata can preserve timestamps, software details, and GPS coordinates. These fields can support a timeline or location hypothesis, but they may be changed and should be corroborated. The room also demonstrates searching for printable strings and scanning an image for embedded archives or other files. A file that looks like a normal image may contain additional data appended or embedded within it.

Forensic discipline is essential: preserve the original, calculate hashes, work from copies, record each command and transformation, and maintain a clear evidence trail. Treat recovered content and metadata as investigative leads rather than unquestionable facts.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
