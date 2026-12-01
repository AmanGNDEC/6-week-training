# Day 12: Combining transaction signals and summaries

**Day number:** 12

**Date:** Tuesday, 07 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Understand how separate transaction indicators become understandable row-level concern labels, explanatory reasons, and a compact scan summary.

## Work performed

Follow the duplicate, repeated-activity, extreme-amount, and local AI branches through the aggregation logic. Inspect how each row retains its identity and how overlapping findings are presented without silently changing transaction order.

## Technical implementation details

Signals are collected separately for every row. Related duplicate and same-day-repeat indicators alone do not escalate the concern level. Stronger combinations can produce High concern, while isolated findings produce Review advised. Credits remain outside review rules and anomaly fitting.

## Tools and technologies used

Use the transaction engine, its test cases, the fictional CSV, pandas filtering, and the documented result-column definitions as reading materials.

## Problems encountered

Counting every overlapping indicator as independent evidence could exaggerate concern, while counting individual reasons could be confused with counting flagged transactions.

## Solutions implemented

Distinguish the per-row Boolean review flag from reason totals, duplicate groups, debit totals, credit totals, and the explicit AI-availability note.

## Outcome of the day

Expected learning outcome: explain why a flagged row needs investigation and why a high concern label still does not establish fraud.

## Next day's plan

Examine the contextual message rules that support the separate message-scanning workflow.

**Project evidence:** `transaction_engine.py`; `test_transaction_engine.py`; `README.md`.
