# Day 13: Reviewing contextual message safety rules

**Day number:** 13

**Date:** Wednesday, 08 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Study the deterministic message checks and understand why the requested action matters more than the presence of a security-related keyword.

## Work performed

Compare affirmative requests for OTPs or PINs with protective advice such as never sharing an OTP. Trace how bounded negation is evaluated near each request and why a later affirmative instruction remains a concern.

## Technical implementation details

Regular expressions identify credential requests, receiving-money PIN or QR tricks, urgent account threats, upfront fees, and remote-access requests. Sentence boundaries help avoid combining unrelated payment and receiving statements. URL parsing examines visible structure without visiting destinations or checking reputation.

## Tools and technologies used

Read safety.py, its message tests, Python regular expressions, urllib parsing, and the illustrative messages included in the interface.

## Problems encountered

A simple keyword detector can flag a legitimate security warning, while a blanket negation exemption can conceal a mixed warning followed by a harmful request.

## Solutions implemented

Explain the existing contextual checks with paired benign, suspicious, and mixed examples, recording their intended interpretation rather than promising universal language coverage.

## Outcome of the day

Expected learning outcome: distinguish transparent heuristic rules from machine learning and describe their likely false alarms and missed cases.

## Next day's plan

Connect these explicit checks to the local language-model inference pathway.

**Project evidence:** `safety.py`; `test_safety.py`; `app.py`.
