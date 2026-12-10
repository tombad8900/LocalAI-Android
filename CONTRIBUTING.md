# Contributing

## Engineering rules
- Read relevant documentation before changing architecture or resource policy.
- Keep changes small, focused, and reviewable.
- Explain why every new dependency is needed.
- Do not select a model/runtime from online benchmark claims alone.
- Do not add cloud inference, telemetry, or prompt upload to the core path.
- Never commit API keys, access tokens, signing keys, personal data, or private model files.
- Preserve cancellation, unload, and error handling in runtime changes.
- Document platform assumptions and test them on a real Android device.

## Change workflow
1. State the problem and expected behavior.
2. Inspect the implementation and related decision records.
3. Propose the smallest change that solves the problem.
4. Implement with tests where practical.
5. Run relevant builds/tests and report exact results.
6. Update documentation and MASTER_TASKS.md when status changes.
7. Do not mark a task complete until acceptance criteria are verified.

## Benchmark discipline
Record device, Android version, runtime version, model, quantization, context, conditions, and measurement method. Include failed runs. Do not cherry-pick the fastest sample.

## Pull requests
One logical change per PR. Explain reason, implementation, verification, and limitations. Keep generated binaries and model weights out of Git unless there is a reviewed, explicit reason.
