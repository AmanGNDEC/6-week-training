# Day 19: Tracing transaction uploads and downloadable findings

**Day number:** 19

**Date:** Thursday, 16 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Study the complete CSV review flow from uploaded bytes through validation and scanning to a readable table and downloadable results.

## Work performed

Trace the upload callback, example-file path, scan trigger, error display, and result filtering. Compare the Needs review and All transactions views, noting that the simplified table emphasizes explanations rather than presenting anomaly scores as fraud probabilities.

## Technical implementation details

The reader limits files to five megabytes and 10,000 rows, checks duplicate headers, accepts UTF-8 input, and reads strings to preserve identifiers. The engine normalizes supported aliases and validates dates, positive amounts, and directions. Changing the upload clears an earlier result before another scan.

## Tools and technologies used

Review app.py, transaction_engine.py, statements.py, pandas CSV handling, and the fictional transaction example with its related tests.

## Problems encountered

Malformed uploads, lost leading-zero identifiers, or stale tables can make a technically correct detector difficult to trust and use.

## Solutions implemented

Explain the visible validation messages, stable row identity, scope filters, and CSV export escaping that reduces spreadsheet-formula interpretation risks.

## Outcome of the day

Expected learning outcome: explain the complete transaction workflow while acknowledging that unfamiliar bank formats still require preparation and manual verification.

## Next day's plan

Review which scan metadata enters session reports and what clearing history actually removes.

**Project evidence:** `app.py`; `transaction_engine.py`; `statements.py`; `test_app.py`; `examples/transactions.csv`.
