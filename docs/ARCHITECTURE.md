# Architecture

## Status

This document defines the intended repository boundaries. It does not assert that the components are implemented.

## Logical components

- **Android client** — presentation, local persistence, device integration, and client-side application logic.
- **Backend** — identity, conversation membership, message submission, real-time delivery, media handling, and notifications.
- **Security engineering** — threat modeling, cryptographic protocol integration, key lifecycle, privacy controls, and security verification.
- **Infrastructure** — deployment configuration, observability, backup, and operational controls.
- **Tests** — unit, integration, end-to-end, and security-focused verification.

## Boundary rules

- UI code must not own persistence or transport policy.
- Backend authorization must be enforced server-side for every protected operation.
- Message state must distinguish local creation, server acceptance, delivery, and read receipts.
- Cryptographic protocol state and key material must not be logged.
- External services must be accessed through explicit interfaces with bounded failure behavior.

## Decisions

Material architecture decisions belong in [ADR](ADR/). Each decision should record context, options, decision, consequences, and status.
