# Day 28: Understanding temporary public access

**Day number:** 28

**Date:** Wednesday, 29 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Document the existing sharing mechanism and its operational limits.

## Work performed

The reconstructed session examines share_demo.py, its shell launchers and public_runtime.py. The sharing workflow runs a separate Streamlit instance and exposes that app through a temporary tunnel. Message inference still runs on the owner's computer. No claim is made that a permanent cloud service was deployed during the training dates.

## Technical implementation details

Public mode uses a shared bounded semaphore so one message check runs at a time. A busy request receives a retry message. The prepared launcher uses project-local runtime files and a POSIX locking module; it is specific to the existing Mac setup, unlike the Windows instructions for local app execution.

## Tools and technologies used

Python, Streamlit, SSH/tunnel utilities and shell scripts.

## Problems encountered

A temporary public URL can stop working when its session ends or the host sleeps.

## Solutions implemented

Describe sharing as host-dependent demonstration access and avoid publishing transient URLs or private runtime files.

## Outcome of the day

Draft deliverable: an operational note separating temporary access from permanent hosting and GitHub publication.

## Next day's plan

Consolidate documentation, source attribution and future improvements.

**Project evidence:** `share_demo.py`; `share_public_demo.sh`; `stop_public_demo.sh`; `public_runtime.py`; `.gitignore`.
