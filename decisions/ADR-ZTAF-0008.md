# ADR-ZTAF-0008 — The Estate Licence Is MIT

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Governance |
| Supersedes | — |
| Cross-references | CR-ZTAF-010 (the exhaustive verification) · CR-ZTAF-001 (whose "matches AOP" claim this corrects; corrections register #14) · AOP ADR-0013 / CR-046 (the sibling estate's Apache-2.0 unification) · owner directive 2026-11-29 ("MIT consistently all through, exhaustively") |

## Context

Zero-TAF launched MIT in Wave 1 with the rationale "matching AOP, the direct sibling programme" (CR-ZTAF-001). On 2026-11-29 the AOP estate deliberately unified on **Apache-2.0** (their CR-046, ADR-0013), breaking that rationale. The owner directed the resolution the same day: **MIT consistently, all through, exhaustively** — MIT is the programme's chosen licence, not a vestige of a match that no longer exists.

## Decision

1. Every repository in the Zero-TAF estate is **MIT**: all fifteen carry identical MIT `LICENSE` files ("Copyright (c) 2026 Emmanuel A. Otchere"), and GitHub's licence detection reports MIT for each (verified exhaustively by CR-ZTAF-010 — 15/15 via the API, and locally).
2. MIT is recorded as the programme's **deliberate, standing choice** — simple, permissive, and the licence every downstream consumer of an open trust framework can accept without review. Package metadata declares it (the `pyproject.toml` files carry `license = {text = "MIT"}`).
3. The divergence from the sibling AOP estate (Apache-2.0 under their ADR-0013) is **deliberate and recorded on both sides**: their ADR governs their estate, this ADR governs ours, and neither estate copies the other — licence included. The estate's one-way authority pattern is unaffected: consuming an Apache-2.0 sibling's published work by citation needs no licence action at all.
4. Any new repository in the estate inherits MIT from this ADR; a licence change is an ADR supersession, never a silent edit.

## Consequences

- The claims "matches AOP" (CR-ZTAF-001; programme plan) are retired: CR-ZTAF-001's text is preserved and corrected via corrections-register row #14; the living plan documents now state the divergence.
- Future licences across the wider estate remain each programme's own decision; this ADR claims nothing beyond Zero-TAF's fifteen repositories.
- The certification-scheme plan's D-2 (fixture licensing for auditors) is resolved as a consequence: fixtures ship MIT, open and inspectable.

## What this decision is not

- Not a relicence of any sibling estate — AOP's Apache-2.0 (ADR-0013) stands; a change there is their supersession to make.
- Not an assertion about ingested external code — third-party components keep their own licences (none are vendored in the estate today).
- Not a claim that MIT and Apache-2.0 estates are incompatible — citation-level consumption crosses licences cleanly.
