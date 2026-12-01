# Day 15: Validating structured model output and evidence

**Day number:** 15

**Date:** Friday, 10 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Study how the application turns generated model text into a constrained result that can be checked against the submitted message.

## Work performed

Read the JSON schema and trace the independent validation routine. Compare complete responses with missing fields, extra fields, unsupported categories, oversized details, invented excerpts, and generated recommendations that should not be displayed.

## Technical implementation details

Required fields include level, summary, reasons, actions, evidence, and category. Types, list sizes, and text lengths are bounded. Evidence excerpts must match contiguous input text exactly. Concerned outputs require both reasons and evidence; unsupported certainty claims and unsafe advice are rejected.

## Tools and technologies used

Use local_ai.py, Python JSON parsing, the schema definition, and mocked-response tests covering accepted and rejected output structures.

## Problems encountered

A fluent response may invent supporting facts or disguise an unsafe instruction as a useful next step, even when it resembles valid JSON.

## Solutions implemented

Separate parsing from semantic checks, trace exact evidence matching, and explain why failed validation leads to a disclosed limited check instead of fabricated AI analysis.

## Outcome of the day

Expected learning outcome: explain why schema compliance improves reliability but cannot guarantee that a model understands every message correctly.

## Next day's plan

Examine fallback behavior and the safeguards around contradictory advice and critical findings.

**Project evidence:** `local_ai.py`; `test_local_ai.py`.
