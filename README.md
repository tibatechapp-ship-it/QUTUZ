# QUTUZ

**Secure Arabic-first communication platform**

QUTUZ is an engineering project for building a privacy-conscious communication platform with an Arabic-first, right-to-left experience.

## Project status

This repository is being established. The current scope is an architectural foundation, not a production-ready messaging service. Backend delivery, account lifecycle, real-time transport, end-to-end encryption, operational monitoring, and independent security validation must be implemented and verified before any production-readiness claim.

## Engineering principles

- Security and privacy are design constraints, not release-stage add-ons.
- No message is described as delivered unless the transport layer confirms delivery.
- Cryptographic protocols must use reviewed, established designs; do not invent primitives.
- Sensitive data collection and retention must be minimized and documented.
- Changes are reviewed through pull requests; automated checks do not replace human review.
- Tests and security evidence must be reproducible and tied to the exact commit.

## Repository layout

The repository is organized around the Android client, backend services, security engineering, infrastructure, tests, and architecture documentation. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/ROADMAP.md](docs/ROADMAP.md).

## Development

The Android application source is under `android/`. Backend services are under `backend/`. Build and test instructions will be added alongside each component as executable implementations are introduced.

## Security

Please do not report vulnerabilities in public issues. Follow [SECURITY.md](SECURITY.md).

## License

No license has been granted yet. All rights are reserved unless and until a license file is added.