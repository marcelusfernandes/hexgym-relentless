# ADR 0001 — Self-hosting guide support levels

- **Status:** proposed
- **Date:** 2026-11-24 (America/Sao_Paulo)
- **Issue:** #33
- **Human gate:** required (`human:pending` → `/decide`)
- **Decider:** _(filled when the human answers)_

## Context
The default Docker Compose, HTTPS, Kubernetes, Mac and Nix guides do not state their maintenance commitments. Official support establishes a public expectation, so the maintainer must choose its scope and meaning.

## Options

### 1. Support the default guide; other guides are best-effort (recommended)
Officially supported means maintainers intend to keep the default guide aligned with releases and address reported documentation problems as capacity permits, with no response-time guarantee. Best-effort means maintainers may not regularly test or update the other guides, and fixes depend on available contributors.

- Pros: A clear primary path with a limited commitment.
- Cons and risks: Alternative paths may become stale; the default path creates a maintenance expectation.
- Reversal: A policy update can change the levels, but users may already rely on the published promise.

### 2. Officially support all five guides
Apply the official definition above to all five; no guide is best-effort initially.

- Pros: Equal maintenance expectations across the guides.
- Cons and risks: Validating multiple environments requires capacity; the broader commitment may be hard to meet.
- Reversal: Reclassifying a guide may disappoint users who relied on official support.

### 3. Custom classifications and definitions
The maintainer specifies each guide's level and any different definitions.

- Pros: Can match actual maintainer capacity.
- Cons and risks: Requires more detail; overly broad commitments may be hard to sustain.
- Reversal: A policy update can change levels, but may change users' expectations.

## Decision
_(filled when accepted)_

## Consequences
To be determined after the decision.

## Evidence
The guides are `docs/SELF_HOSTING.md`, `docs/SELF_HOSTING_HTTPS.md`, `docs/SELF_HOSTING_KUBERNETES.md`, `docs/SELF_HOSTING_MAC.md`, and `docs/NIX.md`.
