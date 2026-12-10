# Security and privacy

## Data handling
- Inference is local by default.
- Prompts and responses must not be sent to a remote inference provider by the core app.
- Do not log raw prompts or responses by default.
- Model downloads are explicit user actions and identify their source.
- Conversation persistence is local and governed by a clear setting.
- Do not add analytics or telemetry without a separate privacy review and explicit documentation.

## Model files
Model files are untrusted input. Validate file type, metadata, size, and supported architecture before passing a file to native code. Do not trust file extensions alone.

Download only from sources whose identity and licensing can be checked. Record model name, source URL, revision/hash where available, and license. Do not bundle or redistribute model weights without verifying their license.

## Repository hygiene
Never commit GitHub tokens, API keys, Android signing keys, local secret files, private conversations, diagnostic dumps, or model weights without permission.

Use GitHub Actions secrets only when a workflow genuinely requires them. Public workflows must treat pull-request content as untrusted.

## Vulnerability reports
Do not publish exploit details or private user data in public issues. Use GitHub private vulnerability reporting if enabled; otherwise contact maintainers privately.
