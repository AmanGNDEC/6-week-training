# Day 4: Architecture and the three active pages

**Day number:** 4

**Date:** Thursday, 25 June 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Map the current interface to its processing modules and keep archived experiments outside the active architecture.

## Work performed

This draft session traces navigation through Message scanner, Transactions and Reports. The review follows each page from user input to its processing function and then to displayed findings or session metadata. It also notes that presentation changes can simplify labels without removing the underlying message or transaction analysis.

## Technical implementation details

app.py coordinates Streamlit widgets and session state. local_ai.py handles local language-model requests with supporting rules from safety.py. transaction_engine.py processes statement data and reuses validation and export support from statements.py. public_runtime.py guards concurrent public requests. ui.css supplies styling and responsive layouts.

## Tools and technologies used

Module imports, navigation definitions, interface tests and CSS breakpoints provide the architecture evidence.

## Problems encountered

Old training controls and previous page names can create an inaccurate diagram of the present application.

## Solutions implemented

Trace active imports and navigation first, then label archived modules as historical reference rather than runtime components.

## Outcome of the day

The source supports a concise responsibility map linking the three pages to their actual processing paths.

## Next day's plan

Inspect input validation boundaries, session retention and the distinction between current results and report history.

**Project evidence:** `app.py`; `local_ai.py`; `transaction_engine.py`; `statements.py`; `public_runtime.py`; `ui.css`.
