# Contributing

## Workflow

1. Open an issue or discussion describing the problem and intended scope.
2. Create a focused branch from `develop` using `feat/`, `fix/`, `docs/`, or `security/`.
3. Keep changes small and include tests or explain why tests are not applicable.
4. Update relevant architecture, security, and operational documentation.
5. Open a pull request against `develop`. Keep it open for human review; do not self-merge merely because checks pass.

## Required pull request evidence

- Problem statement and scope.
- Design and security impact.
- Tests executed, exact command, and result.
- Known limitations and follow-up work.
- Screenshots or recordings for user-interface changes, where useful.

## Engineering rules

- Never commit credentials, signing keys, production data, or private user content.
- Do not introduce custom cryptographic primitives.
- Do not claim delivery, encryption, or security properties without implementation and verification evidence.
- Preserve Arabic localization and right-to-left behavior in user-facing features.
