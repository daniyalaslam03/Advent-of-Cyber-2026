# Day 23: IAM Home Alone

**Room:** IAM Home Alone  
**Focus:** AWS IAM enumeration and role chaining

## Overview

AWS IAM determines which principals can access AWS resources and which actions they can perform. Enumeration begins with users, groups, roles, attached policies, and trust relationships. Effective access depends on both a principal’s permissions and the trust policy of a role it wants to assume.

The room follows a path from a temporary account to an allowed role assumption, then examines an S3 bucket and a second operational role. The second role permits interaction with a Lambda function. This demonstrates how permissions can chain across cloud services and why accessible storage objects or overly broad role policies can expose sensitive operational workflows.

Defenders should apply least privilege, use short-lived credentials, scope sts:AssumeRole permissions and trust policies, restrict S3 access, protect secrets, and limit Lambda invocation and modification rights. CloudTrail logging helps identify unexpected role assumptions and sensitive service actions. Review access regularly and remove permissions that are no longer required.

## What I took away

This room reinforced a learning approach I want to keep building: understand what the tool is showing, identify the evidence behind a conclusion, and connect the technical behaviour to the defensive control. I am documenting the main concepts now so I can revisit them and add my own lab-specific observations later.

## Practical and defensive lessons

The same technique can help an assessor understand risk and help a defender recognise misuse. Context, authorisation, evidence preservation, and least privilege remain important throughout the investigation.

## Scope and safety

Practical testing belongs only in the TryHackMe room or another explicitly authorised environment. This write-up intentionally excludes flags and direct answers to room questions.
