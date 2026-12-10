# System architecture

## Architectural approach
Use a modular Android application with clear interfaces. Keep the first implementation simple: one app process unless measurement demonstrates a justified need for another.

Splitting components into processes does not inherently reduce RAM use; it can add overhead. Process boundaries must be justified by lifecycle, isolation, or platform requirements.

The proposed UI is Kotlin with Jetpack Compose. Native inference remains behind an interface and undecided until a device proof of concept is measured.

## Logical components

### Presentation
Conversation screen and streaming output; model library/import; runtime status and resource indicators; settings; stop-generation and unload controls. Presentation code must not call native runtime APIs directly.

### Application and domain
Conversation and generation use cases; model catalogue and lifecycle state machine; inference session abstraction; resource policy; cancellation and error mapping. This layer defines behavior independently of a specific engine.

### Resource governor
A policy coordinator that samples available Android memory and memory pressure, observes thermal and battery state, tracks model/context estimates, and decides whether a load or generation may start, continue, reduce, pause, stop, or unload.

Android does not expose perfect system-wide memory truth. The governor must handle unavailable signals and use conservative fallbacks.

### Runtime adapter
A stable interface between app logic and the selected inference engine. Responsibilities include model inspection, capability reporting, memory estimation, load/unload, session creation/close, streamed generation, cancellation, and diagnostics.

Engine-specific types must not leak into UI code.

### Storage
Model files and metadata; optional local conversation database; benchmark results; settings. Store large models in an app-managed location or user-selected document location with explicit permissions. Avoid unnecessary copies.

### Diagnostics and benchmark
Record model identity, runtime version, device/API details, configuration, and test prompt identifier. Measure load time, time-to-first-token, tokens/second, peak memory where measurable, thermal trend, battery impact, cancellation latency, and unload outcome. Do not log raw prompts or responses by default.

## Conceptual runtime contract
- inspect model and report metadata/capabilities;
- estimate resource use for a configuration;
- load and unload a model;
- create and close an inference session;
- generate streamed tokens;
- cancel generation;
- report runtime diagnostics.

Final API signatures will be defined after the proof of concept. Every long-running operation needs cancellation and explicit state transitions.

## Model lifecycle
NOT_IMPORTED -> VALIDATING -> READY -> LOADING -> LOADED -> GENERATING -> LOADED -> UNLOADING -> READY.

Failure or cancellation must lead to a known recoverable state. Prevent duplicate loads, unsupported concurrent generations, and use-after-unload errors.

## Resource decision flow
Before load:
1. Validate format, architecture, quantization, and file access.
2. Estimate weights, runtime overhead, KV cache, and temporary buffers separately.
3. Read current device signals.
4. Compare the estimate with a conservative budget.
5. Reject or warn if uncertainty or pressure is too high.

During generation:
1. Sample supported resource and thermal signals.
2. Keep UI work responsive and generation cancellable.
3. Apply a documented action when thresholds are crossed.
4. Record the event and its reason.

Possible actions: reduce future context/output allowance when safe; pause or stop generation; close the session and unload; explain that the current configuration is unsuitable.

## Candidate runtime evaluation
Candidates include llama.cpp and MLC LLM, but neither is selected here. Evaluate Android ARM64 support, maintenance, model architectures, CPU performance on the target SoC, real accelerator support on the exact device, memory behavior, context/KV controls, cancellation/unload, licensing, and build complexity.

A benchmark spike must test CPU first and any genuinely supported accelerator. Do not design around generic GPU claims.

## Proposed source layout
The target layout is app/src/main with presentation, domain, data, resource, and runtime packages; native C++ code only if required by the chosen backend; plus docs, benchmarks, and scripts.

This is a target layout, not an assertion that implementation files exist. Package names and Gradle modules will be finalized when the Android project is initialized. Avoid placeholder source trees before the runtime spike establishes their needs.
