# Day 9: Deterministic debit warning rules

**Day number:** 9

**Date:** Thursday, 02 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Explain the explicit transaction rules and distinguish review evidence from a conclusion of confirmed fraud.

## Work performed

This reconstructed session reviews repeated and unusually large debit scenarios using existing source and tests. A repeated purchase can represent two intended payments, an unintended repeat or a duplicated export row. The study explains flags without declaring fraud.

## Technical implementation details

The first rule groups equal dates, normalized descriptions and debit amounts, marking all members of a repeated group. Another rule identifies four or more same-day debits sharing a description. The extreme-amount rule requires at least eight other debits and compares the current payment with their median, excluding itself. A value above five times that baseline receives a review reason. Credits are excluded throughout; personal budgets and absolute spending limits are not active fraud rules.

## Tools and technologies used

Transaction rule functions, leave-one-out median calculations and regression examples provide the study evidence.

## Problems encountered

Large or repeated purchases can be legitimate without further evidence about authorization.

## Solutions implemented

Present specific, auditable reasons and require independent verification of flagged entries.

## Outcome of the day

The evidence supports a rule catalogue with explicit prerequisites, ambiguity and credit-exclusion boundaries.

## Next day's plan

Introduce the feature representation and eligibility checks used before unsupervised pattern analysis.

**Project evidence:** `transaction_engine.py`; `test_transaction_engine.py`; `examples/transactions.csv`.
