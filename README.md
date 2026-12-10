# LocalAI-Android

**A local-first AI inference app for Android, engineered around device stability.**

LocalAI-Android aims to make capable language models usable directly on an Android phone without making the rest of the phone unpleasant or unreliable to use.

The central engineering priority is:

> **Protect the responsiveness and stability of the phone first; use the largest and most capable model that can run within a measured, safe resource budget.**

A slower answer is acceptable within reason. A model that causes system-wide lag, memory pressure, app crashes, or thermal distress is not an acceptable trade-off.

## The idea

The app will run inference on the device. Once a model has been obtained and installed, ordinary inference should not require sending prompts to a remote AI service. Network access may be used for explicit model downloads and optional updates, but cloud inference is not part of the core execution path.

The app should manage the whole inference lifecycle rather than simply load a model and hope the operating system can cope:

- inspect device capabilities and current resource pressure;
- estimate model memory requirements before loading;
- select a compatible model and quantization based on measured limits, not parameter count alone;
- manage model loading, context length, KV cache, and memory-mapped files;
- monitor memory pressure, thermal state, battery impact, and responsiveness;
- reduce context or generation activity, pause, or unload the model when required to protect the device;
- make trade-offs visible so users understand why a model or setting was selected.

The goal is not to claim that a small phone can run any model quickly. The goal is to extract the best practical local capability while keeping the phone usable.

## Non-negotiable principles

1. **Device stability is the primary constraint.** Inference must yield to the health and responsiveness of the device.
2. **Measure before optimizing.** Decisions about model size, runtime, and offloading must be backed by repeatable device tests.
3. **No assumed model size.** 8B, 12B, or any other parameter count is not a target until memory, speed, and thermal tests justify it.
4. **Local inference by default.** Prompts and responses stay on-device during normal inference.
5. **Graceful degradation.** Under pressure, the app should reduce work or stop safely rather than destabilize the phone.
6. **Honest performance reporting.** Report time-to-first-token, generation speed, peak memory, thermal behavior, and failures; do not hide slow or failed runs.
7. **Small verified steps.** Establish a working baseline before adding advanced scheduling or optimization.

## Current status

This repository currently defines the product, architecture boundaries, validation strategy, and development process. It does **not** yet contain a working inference engine or Android application.

The runtime engine has intentionally not been selected. Candidate engines must be evaluated on the actual target device before that decision is made.

## Documentation

- [Product vision and requirements](docs/PRODUCT_VISION.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Resource and stability policy](docs/RESOURCE_POLICY.md)
- [Roadmap and acceptance gates](docs/ROADMAP.md)
- [Architecture decision: runtime selection](docs/decisions/0001-runtime-selection.md)
- [Contributing and engineering workflow](CONTRIBUTING.md)
- [Security and privacy](SECURITY.md)
- [Project task log](MASTER_TASKS.md)

## Planned high-level shape

```text
Android app (Kotlin / UI)
        |
Conversation and model-management domain
        |
Inference runtime interface
        |
Evaluated native inference backend
        |
CPU / supported accelerator
```

A resource governor observes the device and coordinates model loading, context/cache limits, generation, pause/resume, and safe unloading. This is a logical architecture; it does not imply that separate processes automatically save memory.

## First milestone

The first milestone is a small, measurable Android proof of concept:

- identify a compatible inference runtime;
- load one legally redistributable or user-supplied test model;
- run a repeatable prompt;
- measure memory, latency, generation speed, thermal behavior, and phone responsiveness;
- verify that the app can stop inference and release resources safely.

Only after this baseline is stable should the project add automatic model selection, advanced memory strategies, or more complex scheduling.

## Project status

Early planning / architecture definition. See [ROADMAP.md](docs/ROADMAP.md) for gates.