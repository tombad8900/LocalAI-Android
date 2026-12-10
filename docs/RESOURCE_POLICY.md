# Resource and stability policy

## Priority order
1. Keep Android and the app responsive.
2. Avoid memory pressure, process death, and thermal distress.
3. Preserve user data and reliable cancellation.
4. Deliver useful inference.
5. Optimize speed only within the limits above.

The model is expendable; the phone's usability is not.

## Memory accounting
Do not equate model file size with runtime RAM. Account for:
- model weights and how the runtime maps or loads them;
- runtime metadata and compute buffers;
- KV cache, which depends on architecture, context length, batch size, and cache representation;
- temporary allocations and tokenizer/runtime overhead;
- Android, the app UI, and other running applications;
- allocator fragmentation and estimation uncertainty.

Memory mapping can avoid eager loading and unnecessary copies, but pages actually accessed still create memory pressure. It does not make model weights consume zero RAM.

Layer offload or streaming may reduce resident memory in some designs, but moving weights can severely reduce generation speed. Measure it. Swap/zRAM may help the OS manage pressure, but is not guaranteed fast inference memory.

## Safe budget policy
No fixed percentage or gigabyte threshold is declared here. Establish a safe budget empirically on the target device because available memory changes with system state and workload.

The implementation should query current memory signals before loading, reserve headroom for Android and ordinary apps, use conservative estimates, refuse or defer unsafe loads, re-check during long sessions, and explain decisions.

Thresholds belong in versioned configuration and benchmark evidence, not scattered magic numbers.

## Thermal and battery policy
Use supported Android thermal APIs where available. Device reporting differs. When thermal status worsens, reduce work or pause according to tested policy, avoid starting a large load, stop safely if needed, and explain the event.

Battery saver, low battery, and charging state may influence policy but are not precise battery-health measurements.

## Context and KV cache
Context length is a major memory/performance control. Estimate cache cost before creating a session, set a bounded context, avoid silent expansion, offer smaller context as a recovery option, and distinguish model context capacity from what the device can safely afford.

Quantized KV cache is usable only when supported by the selected model/runtime combination and validated.

## Responsiveness
Native inference must not block the main thread. Streamed UI updates should be buffered or throttled. Test cancellation during generation and unload after cancellation.

## Degradation ladder
1. Stop accepting additional work.
2. Reduce optional work and future context/output limits.
3. Pause or cancel generation if supported and safe.
4. Unload the model and release the session.
5. If recovery fails, report clearly and allow retry when conditions improve.

Never silently discard a conversation or model file to save resources.

## Required measurements
Record device/API/runtime versions; model architecture, parameter count, file size, quantization, and source; context and generation settings; baseline/peak memory and measurement method; load time; time-to-first-token; sustained tokens/second; cancellation latency; unload result; thermal and battery conditions; UI responsiveness; crashes, ANRs, process kills, and failed runs.

Record uncertainty and missing measurements. Do not compare materially different conditions as equivalent.
