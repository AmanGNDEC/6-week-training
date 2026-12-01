# Day 14: Tracing local Ollama message inference

**Day number:** 14

**Date:** Thursday, 09 July 2026

> Draft reconstruction; assigned date, unverified activity history.

## Objective

Understand how the application integrates an already trained language model on the same computer without a paid hosted-model API.

## Work performed

Trace model discovery, supported-model selection, the chat request, and response handling in local_ai.py. Identify where the submitted message is passed as untrusted evidence and where the application states that sender identity and links remain unverified.

## Technical implementation details

The transport uses the fixed loopback address 127.0.0.1 and port 11434. Only the model-list and chat operations are permitted. Requests use an approved installed model, constrained generation settings, a shared deadline, and bounded response sizes. Message URLs are never opened.

## Tools and technologies used

Review Python http.client and JSON handling, the Ollama integration module, its transport tests, and the local startup instructions.

## Problems encountered

A configurable remote endpoint or proxy could undermine a local-processing claim, and an unavailable service could be mistaken for successful AI inference.

## Solutions implemented

Explain the fixed transport boundary, rejection of unsuitable model entries, and explicit separation between actual inference and a rules-only fallback.

## Outcome of the day

Expected learning outcome: describe integration of pretrained inference accurately, without claiming to have trained or fine-tuned Llama.

## Next day's plan

Study how structured model responses are checked before appearing in the interface.

**Project evidence:** `local_ai.py`; `test_local_ai.py`; `run.sh`; `README.md`.
