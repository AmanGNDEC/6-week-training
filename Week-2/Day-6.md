# Day 6: Fictional statement schema and debit-credit meaning

**Day number:** 6

**Date:** Monday, 29 June 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Understand the fictional transaction data and minimum statement fields.

## Work performed

This draft session examines the fictional example file rather than a real banking record. Its forty entries comprise thirty-seven debits and three credits. Ordinary purchases, repeats and a large purchase illustrate review situations without establishing unauthorized activity.

## Technical implementation details

The required fields are date, description and a positive amount in INR. Direction is optional and defaults to debit; explicit debit and credit values distinguish outgoing payments from incoming funds. A transaction identifier is optional. Credits remain visible in the reviewed data and summary totals but are excluded from debit warning rules and the anomaly model.

## Tools and technologies used

The example CSV, transaction schema definitions and application example-flow tests provide the data references.

## Problems encountered

Using negative amounts or assuming every positive value is spending can confuse credits, refunds and payment totals.

## Solutions implemented

Use a positive amount with a separate direction field and explain any required conversion from a bank-specific export.

## Outcome of the day

The evidence supports an annotated sample-data contract and a clear explanation of fictional versus real transaction evidence.

## Next day's plan

Review how malformed CSV files and invalid field values are rejected before analysis.

**Project evidence:** `examples/transactions.csv`; `transaction_engine.py`; `statements.py`; `test_app.py`.
