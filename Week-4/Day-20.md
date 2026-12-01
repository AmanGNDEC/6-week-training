# Day 20: Understanding session reports and retention boundaries

**Day number:** 20

**Date:** Friday, 17 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Study how message and transaction checks share a compact reporting workflow without placing original content in the report history.

## Work performed

Trace save_report from both analysis pages into Reports. Inspect the generated identifier, timestamp, result type, concern level, category, engine, AI-use flag, transaction count, and flagged count, then compare that metadata with the current scan's detailed results.

## Technical implementation details

New summaries are inserted first and history is capped at 50 entries. Timestamps explicitly use Asia/Kolkata and display IST. Export uses the shared CSV escaping helper. Clear history removes the saved summary list, while current message input and current analysis results remain separate session-state items.

## Tools and technologies used

Read app.py, Python datetime and ZoneInfo, statements.py, and the reporting and reset checks in the application tests.

## Problems encountered

Users may assume that a history-clearing control erases every input, downloaded file, or copy retained elsewhere by a local runtime.

## Solutions implemented

Explain the exact state boundary, the absence of original messages and transaction rows from summaries, and the fact that downloaded reports remain wherever saved.

## Outcome of the day

Expected learning outcome: describe practical data minimization and session retention without claiming secure deletion, permanent storage, or production-grade privacy protection.

## Next day's plan

Carry these boundaries into the following review of integration checks and documentation.

**Project evidence:** `app.py`; `statements.py`; `test_app.py`; `README.md`.
