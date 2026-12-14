# Roadmap

This roadmap is a planning baseline. Items are not complete unless supported by implementation and verification evidence.

## Phase 0 — Repository foundation

- [x] Establish repository and engineering documentation baseline.
- [x] Define initial component boundaries and security principles.
- [ ] Add executable CI checks and branch protection policy.
- [ ] Add architecture decision records for major technology choices.

## Phase 1 — Android foundation

- [ ] Establish Gradle wrapper and reproducible Android build.
- [ ] Add modular application structure and design system.
- [ ] Implement local data model and repository boundaries.
- [ ] Add unit and UI tests; verify RTL and accessibility.

## Phase 2 — Identity and backend

- [ ] Define API contracts and threat model.
- [ ] Implement identity, sessions, authorization, and rate limits.
- [ ] Add persistence migrations, audit events, and integration tests.

## Phase 3 — Messaging and privacy

- [ ] Define message lifecycle and delivery semantics.
- [ ] Integrate a reviewed end-to-end encryption protocol.
- [ ] Implement key lifecycle, device management, and recovery decisions.
- [ ] Verify attachment handling, abuse controls, and metadata minimization.

## Phase 4 — Operational readiness

- [ ] Add observability, alerting, backups, incident response, and recovery drills.
- [ ] Complete privacy and security reviews.
- [ ] Run release-candidate verification and independent assessment.

## Release rule

A roadmap checkbox is not a release claim. Each completed item must link to code, tests, documentation, and review evidence.
