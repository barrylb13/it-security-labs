
# SOC Lab 02: Phishing Email Investigation

## Overview

This lab demonstrates a SOC-style investigation of a synthetic phishing email. The investigation focused on identifying signs of brand impersonation, reviewing email headers and authentication results, and checking URL reputation using VirusTotal.

This exercise is for training and portfolio purposes only. It does not involve a real phishing email or confirmed malicious infrastructure.

## Objectives

- Identify suspicious characteristics in a phishing email.
- Review the sender, Reply-To, and Return-Path fields.
- Understand SPF, DKIM, and DMARC authentication results.
- Examine Received header information.
- Use VirusTotal to check suspicious and baseline URLs.
- Document findings and classify the email based on available evidence.

## Tools Used

- VirusTotal
- Email header analysis
- Synthetic phishing email sample
- Simulated raw email headers
- Screenshots and investigation documentation

## Investigation Summary

The sample email impersonated Microsoft Account Support and used an urgent account-suspension warning to pressure the recipient into clicking a verification link.

**Suspicious sender:**

`security-alert@micros0ft-support.example`

The domain uses a lookalike spelling in which the letter "o" in Microsoft is replaced with the number "0".

**Suspicious URL:**

`https://micros0ft-support.example/verify`

The simulated email header also contained:

- A Reply-To address using `unknown-mail.example`.
- A Return-Path address using `unknown-mail.example`.
- A sending host identified as `mail.unknown-mail.example`.
- Simulated SPF, DKIM, and DMARC results showing FAIL.

## VirusTotal Findings

The suspicious training URL returned "Item not found" in VirusTotal. This means no report was available for the URL at the time of the check. It does not mean the URL is safe or malicious.

The baseline Microsoft website (`https://www.microsoft.com`) showed 0/93 detections in the screenshot captured during the exercise.

A zero-detection result does not guarantee that a website is safe.

## Key Findings

The following indicators supported the phishing classification:

1. Lookalike domain impersonating Microsoft.
2. Urgent language attempting to pressure the recipient.
3. Reply-To and Return-Path domains unrelated to the claimed Microsoft sender identity.
4. Simulated SPF, DKIM, and DMARC authentication failures.
5. Verification link hosted on the suspicious lookalike domain.

## Classification

**Phishing / Suspected Phishing**

The combined indicators suggest a phishing attempt designed to impersonate Microsoft and encourage the recipient to visit a suspicious verification page.

No single indicator automatically proves malicious activity. Findings should be evaluated together and validated against available evidence.

## Evidence

Screenshots documenting the investigation are included in the Evidence folder:

1. Original phishing email.
2. Suspicious URL VirusTotal results.
3. Microsoft baseline VirusTotal results.
4. Email header analysis summary.
5. Simulated raw email header.

## Limitations

- The email sample was synthetic.
- SPF, DKIM, and DMARC results were simulated.
- The `.example` domains are reserved for documentation and training.
- The IP address `203.0.113.50` is reserved for documentation.
- VirusTotal results reflect the time the screenshots were captured.

This exercise does not establish that a real Microsoft account was targeted or compromised.

## Conclusion

This lab provided hands-on practice identifying phishing indicators, analyzing email headers, understanding email authentication, reviewing URL reputation, and documenting findings from a SOC analyst perspective.
