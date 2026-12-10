# ADR 0001: Select the inference runtime only after a device benchmark

- Status: Proposed; decision pending
- Date: 2026-12-10

## Context
The app must run local inference on Android ARM64 while preserving device responsiveness. Runtime selection affects model formats, memory behavior, CPU performance, accelerator availability, native build complexity, licensing, and cancellation/unload reliability.

A runtime that is fast on a desktop or another phone is not automatically suitable for the target device.

## Candidates
- llama.cpp: candidate due to its native inference focus, quantized model support, and Android/ARM64 integration options.
- MLC LLM: candidate due to its Android deployment path and accelerator-oriented execution on supported hardware.

This list is not exhaustive and does not mean either candidate is integrated or proven on the target phone.

## Decision
Do not select a production runtime yet. Build a narrow proof of concept for candidates that remain maintained and support the target device. Compare them under the same model, prompt, context, and thermal starting conditions where possible.

## Evaluation criteria
1. Build and run on the target Android version and ARM64 device.
2. Supported architectures and quantizations.
3. Real CPU generation speed.
4. GPU/NPU support on this exact device and stability.
5. Weight loading/mapping and peak memory behavior.
6. Context and KV-cache controls.
7. Prompt generation cancellation latency.
8. Model unload and native allocation release.
9. License compatibility for app and bundled assets.
10. Reproducible builds in GitHub Actions without paid infrastructure.

## Consequences
The app needs a runtime abstraction. Engine-specific APIs must not leak into UI/domain logic. Update this decision with benchmark evidence before committing to a backend. If no candidate passes stability gates, investigate alternatives rather than hiding the failure.
