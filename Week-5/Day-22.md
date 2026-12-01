# Day 22: Checking transaction rules and model reproducibility

**Day number:** 22

**Date:** Tuesday, 21 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Review how transaction tests distinguish unusual patterns from confirmed fraud.

## Work performed

The reconstructed session follows test_transaction_engine.py through minimal uploads, duplicate groups, repeated descriptions and unusually large debits. Separate cases examine files containing only credits, uniform amounts and too few outgoing entries. These examples explain why a transaction workflow must remain useful when anomaly analysis cannot run.

## Technical implementation details

Tests exercise the real Isolation Forest implementation with a fixed random seed, verify repeatable scores and exclude credits from model fitting. Other cases preserve identifiers, index values, extra columns and canonical output order. The detector does not impose a fixed fraction of flagged rows.

## Tools and technologies used

Python unittest, pandas, NumPy and scikit-learn.

## Problems encountered

A large payment or statistically rare purchase can be legitimate.

## Solutions implemented

Check reason wording and keep review flags separate from allegations or calibrated probabilities.

## Outcome of the day

Draft deliverable: a reproducibility and boundary-case checklist grounded in existing tests, rather than a claimed historical run.

## Next day's plan

Inspect message-model response validation and service-failure tests.

**Project evidence:** `test_transaction_engine.py`; `transaction_engine.py`.
