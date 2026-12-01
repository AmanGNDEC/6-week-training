# Day 7: Strict CSV and numeric validation

**Day number:** 7

**Date:** Tuesday, 30 June 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Identify the validation checks that protect transaction analysis from missing, ambiguous or invalid input.

## Work performed

This reconstructed session traces a CSV upload through decoding, header checks and statement validation. The review considers empty files, repeated column names, missing required fields, malformed dates, blank descriptions and invalid amounts. These inspection scenarios come from source and tests, not claimed historical incidents.

## Technical implementation details

The interface accepts UTF-8 CSV content with a five-megabyte limit and at most 10,000 rows. Fields initially remain strings so identifiers are not silently converted. Transaction validation requires finite positive amounts, valid dates, nonblank descriptions and recognized directions. Boolean amounts, missing values and overflowing totals are rejected. Invalid input should produce a useful error rather than invented replacement values.

## Tools and technologies used

CSV parsing code, pandas conversion functions and validation regression tests provide the technical evidence.

## Problems encountered

Permissive conversion can disguise malformed data and produce misleading totals or model inputs.

## Solutions implemented

Validate the schema and numeric boundaries before deriving features, retaining clear errors for correction.

## Outcome of the day

The source supports a validation checklist connecting each input risk to an existing check or test.

## Next day's plan

Examine accepted header aliases, ISO timestamps and preservation of identifiers and row order.

**Project evidence:** `app.py`; `statements.py`; `transaction_engine.py`; `test_statements.py`; `test_transaction_engine.py`.
