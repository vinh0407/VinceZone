# Security Policy

## Local-First Security Architecture

VinceZone Studio is designed to keep your code and credentials strictly on your own machine:

- **Zero Open Localhost Ports:** Packaged desktop builds serve the UI and APIs in-process over Electron's custom `vincezone://studio` protocol.
- **Encrypted Credential Storage:** API keys are stored using Windows DPAPI (`safeStorage`) or held only in session memory—never written to workspace files or Git repositories.
- **Workspace & Shell Safeguards:** Loopback/origin guards, symlink escape protection, and catastrophic shell command blocking run on every agent action.
- **Zero Telemetry / Zero Token Markup:** Prompts go directly to the providers or local CLIs you configure.

## Reporting a Vulnerability

If you discover a security issue in a VinceZone Studio release, please do **not** open a public issue with exploit details. Instead, report it privately via GitHub Security Advisories on this repository or contact the maintainer directly so it can be patched before disclosure.
