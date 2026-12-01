# Six-week weekly summary

> **Project-based draft, prepared 1 December 2026.** No daily activity records were supplied. Dates below organise a reconstructed study and development sequence; activities and deliverables are draft topics for student review, not certified historical completion. Current implementation and test evidence are distinct from the assigned dates.

## Week 1 — 22–26 June 2026

**Weekly objectives:** Establish the problem, recognise the inherited starting code and understand the active application's scope.

**Activities performed — draft sequence:** Days 1–5 examine source attribution, user needs, practical requirements, Python dependencies, the three-workspace architecture and the contracts connecting inputs, results and session state.

**Technologies used:** Python 3.12, Streamlit, pandas, NumPy, scikit-learn, Ollama and Markdown, as evidenced in the source and dependency files.

**Major achievements — expected learning:** Explain the difference between message inference, deterministic checks and transaction anomaly detection. Distinguish the current prototype from archived training controls.

**Challenges and solutions:** Inherited descriptions include features absent from the current workflow. Resolve this by tracing active imports and navigation, rather than treating the supplied README as the final specification.

**Deliverables:** Draft scope note, requirements checklist, environment guide, architecture outline and data-contract notes.

**Next week's objectives:** Study the fictional transaction data, CSV validation, normalisation and review features.

## Week 2 — 29 June–3 July 2026

**Weekly objectives:** Understand how supported transaction data becomes a validated and explainable review input.

**Activities performed — draft sequence:** Days 6–10 inspect the 40-row fictional sample, required and optional columns, positive INR amounts, credit/debit direction, file limits, ISO dates, aliases and identifier preservation. Later topics examine deterministic debit indicators and anomaly-model eligibility and features.

**Technologies used:** pandas, NumPy, Python CSV/date handling, `statements.py` and `transaction_engine.py`.

**Major achievements — expected learning:** Explain input errors, credit exclusion, possible duplicate groups, repeated descriptions and the comparison baseline for unusually large amounts.

**Challenges and solutions:** Bank exports vary, and a repeated row need not represent an unauthorised payment. Accept documented aliases, reject ambiguous inputs and retain qualified reasons for manual follow-up.

**Deliverables:** Draft schema guide, validation checklist, normalisation notes, rule explanations and a four-feature outline.

**Next week's objectives:** Follow eligible data through Isolation Forest and connect message rules to local inference.

## Week 3 — 6–10 July 2026

**Weekly objectives:** Understand the two model pathways and their distinct evidence boundaries.

**Activities performed — draft sequence:** Days 11–15 examine automatic Isolation Forest fitting, combined row signals, contextual message rules, fixed-loopback Ollama requests and structured-response validation. The sequence explains pretrained inference separately from training a language model.

**Technologies used:** scikit-learn Isolation Forest, NumPy, pandas, Python regular expressions, HTTP and JSON, and local Ollama inference.

**Major achievements — expected learning:** Describe the model's 100 trees, fixed seed, four features and exploratory cutoff. Explain exact evidence matching and why schema-compliant text still needs contextual checks.

**Challenges and solutions:** Rare payments can be genuine, and generated explanations can invent evidence. Use qualified anomaly findings, exact excerpt validation, constrained fields and explicit failure handling.

**Deliverables:** Draft algorithm walkthrough, signal-aggregation notes, paired message examples, inference-flow outline and validation checklist.

**Next week's objectives:** Examine fallback behaviour and connect results to the responsive interface and session reports.

## Week 4 — 13–17 July 2026

**Weekly objectives:** Understand a simple, consistent workflow from user input to visible findings and export.

**Activities performed — draft sequence:** Days 16–20 review service failures and critical-rule overrides, three-page navigation, responsive CSS, message-form callbacks, safe HTML display, transaction upload/filter controls and metadata-only history.

**Technologies used:** Streamlit forms, callbacks and session state, Python HTML escaping, CSS, SVG, pandas and CSV exports.

**Major achievements — expected learning:** Trace how a new example or invalid submission clears stale results, how a limited check is identified, and how up to 50 summaries are retained without original message bodies or statement rows.

**Challenges and solutions:** Stale state can misrepresent an earlier result as current, and clearing history does not clear every session value. Review callback boundaries and document the exact behaviour of each reset action.

**Deliverables:** Draft fallback explanation, interface walkthrough, state-transition notes, transaction workflow and report-field inventory.

**Next week's objectives:** Review component, integration and defensive-handling tests against those contracts.

## Week 5 — 20–24 July 2026

**Weekly objectives:** Understand the evidence supplied by automated checks and the limits of that evidence.

**Activities performed — draft sequence:** Days 21–25 inspect statement-helper cases, transaction-engine reproducibility, mocked inference and transport cases, Streamlit AppTest flows, escaped HTML, spreadsheet-safe CSV text and session-data boundaries.

**Technologies used:** Python unittest and unittest.mock, Streamlit AppTest, pandas, NumPy and the real transaction Isolation Forest implementation.

**Major achievements — expected learning:** Connect input and output contracts to regression cases. Separate real anomaly fitting from mocked language-model responses and distinguish retained helper tests from visible product pages.

**Challenges and solutions:** Passing tests do not establish general fraud accuracy or prove a live local model is available. Describe precisely which boundary each test exercises and keep live checks separate.

**Deliverables:** Draft test matrix, boundary-case checklist, state regression map and input/display/export review. The recorded 88-test passing run occurred on 1 December 2026; it is not attributed to July.

**Next week's objectives:** Interpret fixture results and prepare qualified demonstration, documentation and publication material.

## Week 6 — 27–31 July 2026

**Weekly objectives:** Prepare a clear handover and organise the reconstructed diary for review and publication.

**Activities performed — draft sequence:** Days 26–30 interpret the fictional 40-row example, plan a simple walkthrough, study temporary sharing, consolidate limitations and attribution, and define package and repository checks.

**Technologies used:** The current Python application, browser evidence, Markdown, Python pathlib/datetime/zipfile, and Windows PowerShell/GitHub Desktop guidance.

**Major achievements — expected learning:** Explain seven review flags as fixture behaviour, identify earlier screenshot versions and distinguish temporary host-dependent sharing from independent deployment.

**Challenges and solutions:** Assigned diary dates can be mistaken for activity evidence, and suggested commit groups can be mistaken for historical development. Retain draft labels, use actual commit times and leave online checks pending until completed.

**Deliverables:** Draft sample-results note, demonstration outline, sharing limitations, project README, 30 daily entries, weekly summaries, GitHub guide and ZIP. Actual package preparation occurs on 1 December 2026.

**Next week's objectives:** No seventh training week is assigned. Student review and a one-step-at-a-time GitHub upload remain the handover actions.

## Review and publication checklist

- [ ] Student has reviewed each reconstructed entry and corrected contribution wording.
- [ ] Assigned dates have been checked against any attendance records that become available.
- [ ] Current implementation facts remain separate from historical claims.
- [ ] GitHub repository and local clone have been selected and verified.
- [ ] Seven documentation commits use actual execution times.
- [ ] Online files, branch and commit history have been inspected after pushing.
- [ ] Any existing files and backups are preserved until publication is verified.

Generating the local ZIP does not complete the online items.
