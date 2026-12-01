# Day 3: Environment and pinned dependency review

**Day number:** 3

**Date:** Wednesday, 24 June 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Understand the documented Python environment and distinguish setup guidance from an independently verified Windows installation.

## Work performed

This reconstructed session studies the dependency files and local launcher. The README recommends Python 3.12 and an isolated virtual environment. Primary dependencies have fixed versions, while the lock file also records transitive packages. The review separates installing Python libraries from installing Ollama and obtaining a supported local model.

## Technical implementation details

The active requirements include Streamlit, pandas, NumPy, scikit-learn, PyArrow and SciPy. The macOS launcher uses the existing virtual environment, can start an available Ollama service and binds Streamlit to loopback. It does not silently download a model. Windows activation and launch commands remain instructional here; this draft does not claim a completed Windows test.

## Tools and technologies used

Python environment documentation, requirements.txt, requirements-lock.txt and run.sh provide the setup references.

## Problems encountered

A copied environment or Mac-specific shell command may not work unchanged on a different operating system.

## Solutions implemented

Document platform differences, require an isolated environment and keep installation steps separate from application verification.

## Outcome of the day

The evidence supports a reproducible setup checklist, with the Windows verification limitation explicitly retained.

## Next day's plan

Trace the active modules and their responsibilities before studying individual processing contracts.

**Project evidence:** `README.md`; `requirements.txt`; `requirements-lock.txt`; `run.sh`; `.streamlit/config.toml`.
