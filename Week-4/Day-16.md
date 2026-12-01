# Day 16: Understanding honest fallback and rule overrides

**Day number:** 16

**Date:** Monday, 13 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Study how service failures and conflicting model interpretations are handled without hiding the source or limitations of the final result.

## Work performed

Trace unavailable-model, timeout, malformed-response, and rejected-evidence pathways. Compare a complete bank safety advisory with a mixed message containing a later request for an OTP, and examine the different handling required by those contexts.

## Technical implementation details

The fallback sets ai_used to false, identifies the engine as Rules only, removes the model identifier, and returns the explicit rule findings. A narrowly matched complete bank advisory can reject contradictory model escalation. In valid combined analyses, a weaker model result cannot downgrade a stronger critical rule finding.

## Tools and technologies used

Review the fallback and advisory helpers, output validation, concern ordering, and focused tests in the local AI test module.

## Problems encountered

Silently replacing a bad model response could misrepresent AI availability, while treating every negative phrase as protective could miss a harmful follow-on instruction.

## Solutions implemented

Explain the narrow advisory match, the rejection of mixed-message exemptions, and the visible distinction between accepted AI analysis and limited rule checks.

## Outcome of the day

Expected learning outcome: describe predictable failure handling without claiming that these safeguards eliminate all false alarms or prompt-injection risks.

## Next day's plan

Review how the three-workspace interface communicates these analysis states.

**Project evidence:** `local_ai.py`; `test_local_ai.py`; `safety.py`.
