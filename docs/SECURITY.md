# Security Engineering Baseline

## Required controls

- Threat modeling before exposing network-facing functionality.
- Server-side authentication, authorization, and conversation membership checks.
- TLS for network transport and secure storage for device-held secrets.
- Reviewed cryptographic protocols and libraries; no home-grown cryptography.
- Secret scanning, dependency review, and vulnerability triage.
- Data minimization, retention rules, deletion workflows, and privacy review.
- Security tests for authentication, authorization, input validation, and abuse limits.

## Evidence standard

Record the exact commit, environment, command, result, and limitations for each security check. A tool alert is a lead to investigate, not automatically a confirmed vulnerability. A clean scan does not establish absence of vulnerabilities.

## Release gate

No production release until the threat model, privacy assessment, operational controls, independent security review, and release-specific test evidence are approved.
