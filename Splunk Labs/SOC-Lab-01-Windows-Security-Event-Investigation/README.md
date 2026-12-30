# SOC Lab 01: Windows Security Event Investigation

## Overview
This lab focuses on investigating Windows Security Event Logs
using Splunk Enterprise.

The goal was to identify suspicious authentication activity,
analyze account changes, and investigate potential privilege
escalation.

## Tools Used
- Splunk Enterprise
- Windows Security Event Logs
- SPL (Search Processing Language)

## Investigation Highlights
- Analyzed 456 Windows security events.
- Identified 51 failed logon events.
- Investigated 47 failed login attempts against jsmith.
- Identified a successful Remote Desktop login.
- Investigated the creation of a new user account.
- Identified the addition of that account to the Administrators group.

## Evidence
Screenshots and investigation results are included in the Evidence folder.

## Report
See SOC-Lab-01-Windows-Event-Investigation.pdf for the full investigation.

## Disclaimer
This investigation uses a synthetic practice dataset.
