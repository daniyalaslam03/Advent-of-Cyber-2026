# Day 7: Home (Page) Alone

**Room:** Home (Page) Alone  
**Focus:** Web fundamentals and HTTP

## Overview

A web page is assembled from several technologies with different responsibilities. HTML defines the document structure and content, CSS controls presentation and layout, and JavaScript adds behaviour and interactivity. The browser requests resources from a web server and interprets the returned content to display the page. Understanding this separation makes it easier to inspect what a site is doing and identify where suspicious behaviour may occur.

The room introduces the request-response model through a suspicious holiday-themed website. A browser sends an HTTP request containing information such as the method, path, headers, and User-Agent. The server responds with a status code, response headers, and often a body containing HTML or other data. A URL should be read as structured information: scheme, hostname, optional port, path, query string, and fragment. A convincing page design does not establish that a domain is legitimate.

For investigations, inspect the actual hostname, resolve where it leads, review redirects and response codes, and compare the destination with the organisation being impersonated. Browser developer tools and command-line HTTP clients can expose details not obvious from the rendered page. Defenders should use HTTPS, maintain accurate links, monitor lookalike domains, and educate users to verify destinations before entering credentials.

## What I took away

This room added another layer to my understanding of how cybersecurity work connects technical details with real-world risk. The recurring lesson is to investigate methodically, validate evidence, and understand the defensive control behind each technique—not simply learn a tool or command in isolation. I want to carry that approach into future labs and projects: work within clear authorisation, keep useful notes, and distinguish what the evidence proves from what it only suggests.

## Defensive perspective

The techniques covered here are useful to understand from both sides. Knowing how a weakness is discovered helps explain why the corresponding control matters, how to detect misuse, and what evidence should be retained during an investigation.

## Scope and safety

All practical testing described in this write-up belongs in the TryHackMe lab or another explicitly authorised environment. This summary intentionally excludes room flags and direct answers to room questions.
