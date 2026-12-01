# AI Powered Fraud Detection System — FraudShield

## Six-week project-based training diary

**Status: reconstructed draft for student review.** No daily activity records were available. The 30 entries use the student-confirmed calendar of **22 June–31 July 2026**, Monday to Friday. Their sequence is based on the current project, not verified attendance or proof that features were implemented on those dates. Review and correct each entry before academic submission. Do not add hours, mentor approvals or signatures without supporting records.

Prepared on **1 December 2026**. Current implementation and verification evidence from that date is identified separately from the assigned diary dates. This package contains documentation, not the runnable application or its dependencies. GitHub upload and online history verification remain pending.

## Project overview and problem statement

FraudShield is a Python and Streamlit prototype for reviewing suspicious messages and transaction statements. People often need a clear explanation of an unusual request or payment before deciding what to do. The application combines local language-model inference, explicit message checks and transaction anomaly detection to support that investigation.

Its three workspaces are **Message scanner**, **Transactions** and **Reports**. Findings are review indicators, not proof of fraud or a guarantee of safety. The application does not connect to a bank, block payments, verify a sender or visit submitted links.

## Objectives

- Explain warning signs in suspicious messages with understandable reasons and suggested next steps.
- Inspect CSV statements for possible duplicate debits, repeated activity and unusual payment patterns.
- Run message inference locally without a paid API key after software and model setup.
- Validate inputs, disclose limited checks and preserve useful exports and session summaries.
- Study testing, interface design and the limitations of an exploratory fraud-review prototype.

## Implemented features

- **Message review:** up to 6,000 characters, structured local-model output and exact supporting excerpts checked against the input.
- **Complementary message rules:** credential requests, receiving-money PIN/QR tricks, urgent account threats, upfront fees and remote-access requests. Critical rule findings cannot be downgraded by a weaker model result.
- **Limited-check fallback:** unavailable or rejected model responses use deterministic checks. The current interface labels these results “Limited check.”
- **Statement review:** positive INR amounts, required date/description/amount columns, optional direction and transaction identifiers, common header aliases and ISO dates/timestamps.
- **Transaction indicators:** matching date/description/amount debits, four or more same-day debits sharing a description, and amounts exceeding five times the median of at least eight other debits.
- **Automatic anomaly analysis:** Isolation Forest runs when there are at least 20 debits and three distinct debit amounts. Credits are excluded from review indicators and model fitting.
- **Reports:** downloadable message and transaction results, up to 50 metadata-only session summaries, summary export and a clear-history action.
- **Interface:** custom CSS, inline SVG artwork and responsive layouts. Promotional AI-status and public-demo banners have been removed; the analysis remains available.

## Technology stack

The documented runtime is Python 3.12. Primary pinned dependencies in the project are Streamlit 1.50.0, pandas 2.2.3, NumPy 2.2.6, scikit-learn 1.6.1, PyArrow 19.0.1 and SciPy 1.15.3. Python standard-library modules provide JSON, HTTP, HTML escaping, CSV and date handling. Ollama supplies local inference through an installed supported model, normally Llama 3.2.

Llama is pretrained: the project integrates inference and does not train or fine-tune it. Isolation Forest is fitted automatically to eligible uploaded debit data. It uses 100 trees, a fixed seed of 42 and four amount/frequency features. The review cutoff of 0.60 is exploratory; fitting and scoring use the same upload. Scores are not calibrated fraud probabilities.

## Architecture and workflow

```text
Streamlit interface (app.py + ui.css)
  |
  +-- Message -> safety.py rules -> local_ai.py -> local Ollama
  |                            -> validated findings / limited check
  |
  +-- CSV -> validation + header/date normalisation
  |       -> debit rules + eligible Isolation Forest
  |       -> per-row findings, totals and download
  |
  +-- Reports -> session metadata -> summary download / clear
```

The model transport uses fixed loopback endpoints. Transaction processing runs in the Python application. Current results remain in session memory; report history excludes original messages and transaction rows. Downloaded files remain wherever the user saves them.

## Diary structure and reading order

```text
Student-Project-Training-Diary/
├── README.md
├── WEEKLY-SUMMARY.md
├── GITHUB-GUIDE.md
├── Week-1/  Day-1.md  ... Day-5.md
├── Week-2/  Day-6.md  ... Day-10.md
├── Week-3/  Day-11.md ... Day-15.md
├── Week-4/  Day-16.md ... Day-20.md
├── Week-5/  Day-21.md ... Day-25.md
└── Week-6/  Day-26.md ... Day-30.md
```

- [Week 1 — 22–26 June](Week-1/Day-1.md): scope, attribution, requirements, environment and architecture.
- [Week 2 — 29 June–3 July](Week-2/Day-6.md): CSV preparation, validation, normalisation, rules and features.
- [Week 3 — 6–10 July](Week-3/Day-11.md): anomaly detection, signal aggregation, message rules and local inference.
- [Week 4 — 13–17 July](Week-4/Day-16.md): fallback, responsive interface, input workflows and reports.
- [Week 5 — 20–24 July](Week-5/Day-21.md): validation, transaction, model-boundary and application checks.
- [Week 6 — 27–31 July](Week-6/Day-26.md): sample interpretation, walkthrough, temporary sharing and handover.

Read [WEEKLY-SUMMARY.md](WEEKLY-SUMMARY.md) for the six-week overview and [GITHUB-GUIDE.md](GITHUB-GUIDE.md) for Windows publication instructions and seven suggested documentation commits.

## Application source structure

The separately supplied application directory is named `fraud-detection`. It contains `app.py`, `ui.css`, `local_ai.py`, `safety.py`, `transaction_engine.py`, `statements.py`, `public_runtime.py`, dependency files, five test files, examples, screenshots and launchers. `archive/` preserves earlier interfaces and the inherited synthetic training laboratory. Those archived classifiers and the inherited pickle are not imported by the active application.

Evidence paths in daily entries refer to that application directory, not to files included in this diary-only repository. Obtain the source separately to inspect or run the implementation; no source repository URL was supplied.

## Installation and execution

**Reading this diary needs no Python installation.** Open the Markdown files in GitHub, a text editor or a Markdown viewer.

The following commands are for the **separate application source**, from a PowerShell window opened in the directory containing its `app.py` and `requirements.txt`. Windows execution is guidance and has not been verified in this project workspace. Python 3.12 and Ollama must be installed first.

```powershell
Get-Location
Test-Path .\app.py
Test-Path .\requirements.txt
py -3.12 -m venv .venv
& .\.venv\Scripts\python.exe -m pip install -r .\requirements.txt
```

Stop if either `Test-Path` returns `False` or a command fails. The virtual environment isolates the application's dependencies; invoking its Python directly avoids changing PowerShell execution policy.

If the model is missing, download it once, then keep Ollama running:

```powershell
ollama pull llama3.2
ollama list
& .\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1
```

Initial model and dependency downloads need internet and storage. Open the local address Streamlit prints. Message checks still return limited rule findings if local inference is unavailable. The existing Mac public-sharing shell launcher is not a Windows launcher.

To run the application's existing automated checks from that same source directory:

```powershell
& .\.venv\Scripts\python.exe -m unittest test_app test_local_ai test_safety test_transaction_engine test_statements -q
```

## Results and screenshot evidence

Current verification recorded on **1 December 2026** passed **88 automated tests**: 16 application, 25 local-inference/transport, 20 safety, 16 transaction-engine and 11 statement-helper tests. Some tests cover retained helpers rather than active pages. Automated model-service responses are mocked; these tests do not independently prove live language-model quality. Separate browser verification in the project session exercised a live message check, the transaction example and Reports.

The fictional `examples/transactions.csv` fixture has 40 rows, seven entries requiring review, one possible duplicate group, INR 36,378 in debits and INR 85,299 in credits. These are fixture outputs, not an accuracy assessment. No independent fraud labels, held-out evaluation, precision or recall measurements are available.

The separate source workspace contains the current screenshot at `artifacts/clean_message_scanner.png`. Other desktop/mobile screenshots document earlier interface states. Images are not bundled here, preserving the requested 33-file Markdown structure; there are no broken image embeds or invented online screenshot URLs.

## Limitations and future improvements

English examples and selected contextual cases are covered; multilingual performance has not been validated. Genuine messages and intended purchases can be flagged, and harmful cases can be missed. Bank exports may need conversion; universal bank-format recognition and currency conversion are absent.

Possible future work includes bank-specific import adapters, consented evaluation data with verified outcomes, multilingual testing and independently operated hosting. These remain proposals. Existing temporary public sharing depends on the host computer and tunnel session; it is not permanent hosting. Publishing this diary on GitHub does not deploy the Python application.

## Author and source acknowledgement

**Student:** Amanveer Singh  
**Programme:** B.Tech., Computer Science and Engineering  
**College:** Guru Nanak Dev Engineering College, Ludhiana  
**Training organisation:** Novem Controls Pvt. Ltd., Mohali

The existing report records a wider training period of 20 June–5 August 2026. This draft uses the 30-day diary window confirmed separately by the student. No attendance or holiday record has been supplied.

The application began with code supplied by another person; the original author's identity was not provided. Preserve original attribution and check applicable licensing before redistributing source. This package documents study and enhancement topics and does not claim sole original authorship. AI assistance was used to inspect the project and prepare this reconstructed draft. The student should review contributions, factual statements and the institution's disclosure requirements before submission.

## Package and publication status

The ZIP is generated with Python and checked for the six weekly folders, all 30 entries, required daily sections, dates, nonempty content and archive integrity. Suggested commits use the actual time of execution. No historical commit dates are fabricated, and no GitHub repository has been created or uploaded by generating this package. Online file, branch and commit-history checks must be completed during the guided upload.
