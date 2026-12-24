# Day 14: The Pickpocket

**Room:** The Pickpocket  
**Focus:** Malware and information stealers

## Overview

Malware is software designed to perform harmful or unauthorised actions. The room compares common categories: viruses attach to files or programs, worms spread independently, Trojans disguise themselves as legitimate software, ransomware blocks access to data, spyware monitors activity, and adware delivers unwanted advertising. An information stealer is particularly concerning because it quietly collects valuable data such as browser credentials, session information, and other locally stored secrets.

A common infection route is a fake download or cracked application that looks useful or legitimate. Search advertisements, lookalike websites, email attachments, and misleading installers can all be used to persuade someone to execute malicious code. Browser-saved passwords are an attractive target because malware running under the user’s account may be able to access the browser’s local credential store or the material needed to decrypt it.

The room demonstrates a safe stand-in stealer and contrasts browser storage with a dedicated password manager. A password manager can reduce exposure when configured correctly, especially when protected by a strong master password and MFA. It does not make a compromised endpoint harmless: malware may still capture keystrokes or access an unlocked vault. Download software from official sources, avoid cracked installers, enable MFA, keep systems updated, and use endpoint protection.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
