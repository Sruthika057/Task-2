# Phishing Email Analysis - Task 2

## Overview
This repository contains the analysis of a sample phishing email created for educational purposes during my Cyber Security Internship.

## Objective
Identify phishing characteristics in an email by examining:
- Sender address spoofing
- Email header anomalies
- Suspicious links and attachments
- Urgency and social engineering tactics

## Tool Used
- MXToolbox Email Header Analyzer(https://mxtoolbox.com/EmailHeaders.aspx)


## Steps Followed
1. Created a **synthetic phishing email** (`phishing-sample.txt`) with:
   - Fake sender domain
   - Simulated header fields
   - Safe but mismatched URLs
2. Extracted email headers and analyzed them using MXToolbox.
3. Inspected embedded links for mismatches.
4. Reviewed email content for urgency, threats, and generic greetings.
5. Documented all phishing indicators in a report.

## Files in this Repository
- `phishing-sample.txt` - The safe phishing email used for analysis.
- `header-analysis.png` - Screenshot of MXToolbox header analysis output.
- `README.md` - This file.

## Key Findings
- Spoofed domain: m1crosoft.com instead of microsoft.com.
- Return-path mismatch and SPF/DKIM/DMARC failures.
- Mismatched URLs between displayed and actual links.
- Urgent and threatening language in the body.
- Generic greeting instead of personalized message.

## Note
This phishing email is synthetic and created purely for educational purposes.  
It contains no malicious payloads or active phishing links.
