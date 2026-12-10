# Product vision and requirements

## Product statement
LocalAI-Android is an Android application for running language models locally on phones with constrained memory, CPU throughput, thermal headroom, and battery capacity.

Its defining feature is not a particular model size. It is a resource-aware inference experience that protects normal phone use while making the best capability available within measured limits.

## User problem
A model may technically load but still be a poor mobile experience if it consumes most available RAM, makes Android unresponsive, heats the device, drains the battery, takes impractically long to answer, or cannot stop and release resources reliably.

The project measures the complete experience, not only whether a model returns text.

## Goals
- Run inference locally after model installation.
- Keep the Android interface responsive during inference.
- Prefer safe, predictable behavior over maximum raw throughput.
- Support model files and runtime configurations only when compatibility is verified.
- Explain resource use and automatic decisions in understandable language.
- Allow the user to stop generation and unload a model.
- Build a repeatable benchmark process for comparing configurations.

## Non-goals for the first milestone
- Training a foundation model on the phone.
- Guaranteeing every model architecture or file format.
- Promising 8B, 12B, 16B, or larger models before measurement.
- Treating swap, memory mapping, or layer offload as free memory.
- Continuous background inference.
- Cloud fallback or silent prompt upload.
- Multi-agent orchestration, tools, voice, image input, or RAG before core inference is stable.

## Target user experience
1. The user imports or downloads a supported model.
2. The app inspects device capabilities and estimates whether the model is a reasonable candidate.
3. The app explains trade-offs and asks before a high-impact load when appropriate.
4. The model loads with progress and a safe cancellation path.
5. The user chats while resource pressure is monitored.
6. If the device becomes constrained, the app reduces work, pauses, or unloads safely and explains why.
7. The user can stop generation and explicitly unload the model.

## Functional requirements

### Model lifecycle
- Import a local model and validate its format and metadata.
- Maintain a catalogue with file size, format, architecture, quantization, source, and license/provenance where known.
- Estimate memory requirements before load; mark estimates as estimates.
- Load, cancel loading, unload, and recover from failure.
- Never silently replace or delete a user's model.

### Inference
- Stream generated text to the UI.
- Support cancellation.
- Bound context and output lengths.
- Expose runtime errors without leaking private prompt content into logs.
- Persist conversations locally only under a clearly documented setting.

### Resource management
- Observe available memory and memory pressure where Android exposes them.
- Observe thermal status using supported Android APIs.
- Track battery state and inference duration.
- Apply safety thresholds based on device testing.
- Reduce context or stop generation when necessary.
- Unload when requested or when a documented safety policy requires it.

### Transparency
- Show selected model and runtime configuration.
- Show context use and resource indicators where reliable.
- Distinguish measured values from estimates.
- Explain why a model was rejected, downgraded, paused, or unloaded.

## Quality attributes
- Responsiveness: UI remains usable during generation.
- Reliability: cancellation and unload work under normal and pressure conditions.
- Privacy: inference data stays on-device by default.
- Portability: detect capabilities rather than assuming them.
- Maintainability: separate UI, domain policy, runtime integration, and diagnostics.
- Evidence: performance claims require reproducible benchmark records.

## Success criteria
A release candidate is not successful merely because it generated a response. It must pass the acceptance gates in ROADMAP.md, including sustained responsiveness, safe cancellation, unload behavior, and repeatable resource measurements. Numeric thresholds will be set after a baseline is collected on the target device; they must not be invented in advance.
