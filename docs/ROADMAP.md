# Roadmap and acceptance gates

A phase advances only when its exit criteria are met.

## Phase 0 — Product and architecture definition
**Status: in progress**

Deliverables: product vision, architecture boundaries, resource policy, runtime evaluation criteria, and task log.

Exit criteria: requirements are clear enough for a narrow proof of concept; unsupported performance promises are not requirements; target device class and measurement method are documented.

## Phase 1 — Runtime feasibility spike
**Status: not started**

- Evaluate current Android support and licenses for candidate runtimes.
- Build a minimal ARM64 runtime test.
- Choose one compatible test model with clear license/provenance.
- Test CPU inference first; test acceleration only if supported on the actual phone.
- Measure load, generation, memory, thermal behavior, cancellation, and unload.

Exit criteria: repeatable inference; no main-thread blocking; cancellation works; unload is verified; phone remains usable during a sustained test; results and limitations are recorded.

## Phase 2 — Minimal Android application
**Status: not started**

Deliverables: app shell; model import/validation; one runtime adapter; simple streaming conversation UI and stop control; explicit load/unload; local diagnostics.

Exit criteria: installable debug APK builds in CI; end-to-end inference works on target device; cancellation/errors/unload are handled; prompts are not sent to remote inference.

## Phase 3 — Resource governor
**Status: not started**

Deliverables: device capability inspection; model/KV-cache estimates; dynamic safety checks; thermal/memory degradation policy; decision explanations.

Exit criteria: resource actions are deterministic and testable; pressure scenarios trigger safe degradation; no unverified threshold is presented as universal.

## Phase 4 — Model choice and tuning
**Status: not started**

Deliverables: repeatable benchmark harness; comparison of supported model sizes/quantizations; context and KV-cache tuning; CPU/accelerator comparison where supported.

Exit criteria: recommendations are based on target-device measurements; trade-offs are visible; no model is recommended solely by parameter count.

## Phase 5 — Reliability and release preparation
**Status: not started**

Deliverables: lifecycle/interruption testing; storage and model integrity checks; privacy review; licenses; reproducible release pipeline.

Exit criteria: no known critical data-loss or device-stability issue; supported configurations documented; release artifacts reproducible.

## Scope discipline
Do not begin multi-agent features, tools, voice, image input, retrieval, or complex background execution until minimal local text inference passes Phase 2 and the resource governor has a validated baseline.
