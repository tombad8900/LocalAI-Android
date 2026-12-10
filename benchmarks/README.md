# Benchmark records

Store benchmark summaries here as Markdown or machine-readable CSV/JSON files. Do not commit model weights, private prompts, or raw conversation logs.

Each run should record:
- date/time and test procedure;
- device class, Android version, runtime/backend versions;
- model source, revision/hash, architecture, parameter count, quantization, and file size;
- context length, output limit, and runtime settings;
- baseline/peak memory observations and measurement method;
- load time, time-to-first-token, sustained tokens/second;
- cancellation and unload results;
- thermal/battery conditions and observed UI responsiveness;
- failures, retries, and deviations from procedure.

Use repeatable, non-sensitive test prompts. Keep failed and interrupted runs so results are not biased toward successful samples.
