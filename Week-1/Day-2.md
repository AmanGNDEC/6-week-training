# Day 2: Requirements and everyday review scenarios

**Day number:** 2

**Date:** Tuesday, 23 June 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Identify useful scenarios and define the limits of a payment-safety review tool.

## Work performed

This draft session examines three representative needs: reviewing a suspicious message, investigating unusual statement entries and retaining a summary for follow-up. A legitimate delivery notice and an urgent request for an OTP provide contrasting message examples. Repeated statement entries provide an ambiguous transaction scenario rather than automatic proof of wrongdoing.

## Technical implementation details

Functional requirements include text submission, understandable reasons, suggested next steps, CSV validation, transaction findings and downloadable reports. Nonfunctional considerations include local inference, input limits, cautious wording and a responsive layout. The application does not connect to banks, authorize transfers or verify a sender's identity.

## Tools and technologies used

The interface source, example CSV, safety rules and existing application tests inform the requirement review.

## Problems encountered

Treating every warning as confirmed fraud would misrepresent the tool and could encourage incorrect user decisions.

## Solutions implemented

Describe outputs as review indicators, retain uncertainty and require independent verification of important payment requests.

## Outcome of the day

The project evidence supports a practical use-case list and measurable interface expectations without a fraud-prevention guarantee.

## Next day's plan

Review the runtime environment and pinned dependencies needed to reproduce these workflows.

**Project evidence:** `app.py`; `safety.py`; `examples/transactions.csv`; `test_app.py`.
