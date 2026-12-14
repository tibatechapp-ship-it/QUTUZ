# Threat Model

**Status: initial outline — assessment not yet completed.**

## Assets to protect

- Account credentials and authentication tokens.
- Message content, attachments, and metadata.
- Identity and contact information.
- Cryptographic keys and device trust state.
- Service credentials, signing keys, and operational systems.

## Trust boundaries

- Android device to backend API.
- Client to real-time messaging transport.
- Backend services to databases, object storage, and notification providers.
- User-controlled content to parsers, previews, and moderation or automation components.
- Developer workstations and CI runners to release artifacts.

## Threat categories to assess

Authentication and session abuse, broken object-level authorization, account takeover, metadata exposure, insecure local storage, malicious attachments, replay and downgrade risks, dependency compromise, secrets leakage, denial of service, and insider or operational misuse.

## Required next step

Complete a component-by-component threat analysis with attack scenarios, mitigations, residual risk, owners, and verification tests before network-facing production features are approved.
