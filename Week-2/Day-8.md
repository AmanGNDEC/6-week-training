# Day 8: Header aliases, calendar dates and identifier preservation

**Day number:** 8

**Date:** Wednesday, 01 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Review controlled normalization while preserving transaction identity and avoiding guesses about ambiguous statement formats.

## Work performed

This draft session studies how familiar headings map into the statement schema. Examples include merchant or payee descriptions, narration text, transaction timestamps and reference identifiers. The review distinguishes documented normalization from unsupported universal bank-format recognition.

## Technical implementation details

Heading matching is case-insensitive and accommodates common separators. Dr and Cr direction values normalize to debit and credit. ISO dates and timestamps are accepted, retaining each entry's stated calendar day rather than guessing an alternative date order. Ambiguous slash-formatted dates are rejected. The result preserves row order, original indices, transaction identifiers and extra fields. Upload parsing keeps strings so leading zeroes in identifiers can survive.

## Tools and technologies used

normalize_statement_columns, calendar-date validation, string-based CSV reading and schema tests provide the references.

## Problems encountered

Overaggressive conversion can merge conflicting columns, change payment identities or group transactions under the wrong day.

## Solutions implemented

Accept documented aliases, reject conflicting mappings and preserve identity fields while validating dates explicitly.

## Outcome of the day

The evidence supports a normalization policy that improves usability without promising universal statement recognition.

## Next day's plan

Trace the deterministic debit rules using normalized descriptions, dates and validated amounts.

**Project evidence:** `transaction_engine.py`; `app.py`; `test_transaction_engine.py`.
