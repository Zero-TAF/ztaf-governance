# CR-ZTAF-009 — Publish the Certification-Scheme Plan

| Field | Value |
|---|---|
| Status | Implemented |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Governance |
| Depends on | ADR-ZTAF-0005, CR-ZTAF-005, CR-ZTAF-008 |

## 1. Problem statement

The owner directed (2026-11-29, Phase 3) that the certification scheme be *planned*: the outline stages in `ztaf-conformance/docs/certification-process.md` name the stages but not the objects, governance, phased roadmap, or the decisions the owner must take to begin.

## 2. Objective

A complete scheme plan published in the governance repository's plans directory: the four certification objects (fixture sets, deployments, auditors, anchoring services), the scheme-governance model (an independent body; the programme certifies no one), the per-deployment process, a four-phase roadmap with owner gates, and the open decisions (D-1..D-4) with recommendations.

## 3. Scope

- `ztaf-governance/plans/certification-scheme-plan.md` (new) and this CR + register row.
- `ztaf-conformance/docs/certification-process.md` gains a pointer to the plan (the outline stays, the plan supersedes it for execution).

## 4. Acceptance criteria

- [x] The plan covers all four objects, governance, process, phases, and open decisions.
- [x] The ASM-7 boundary (grades are architectural assurance, never legal conformity) and the independence posture are structural, not aspirational.
- [x] Every phase gate is an explicit owner approval; no certificate is promised by any date.

## 5. Cascade audit

- ADR-ZTAF-0005 — Tough Grades gain their certification pathway; the grades themselves unchanged.
- CR-ZTAF-005 — the fixture runner becomes object 1 of the scheme once Phase 0 starts.
- ztaf-adoption — the maturity model (CR-ZTAF-008) is deliberately separate: maturity grades organisations, certification grades deployments and fixtures.

## 6. What this CR is not

- Not the scheme in operation — Phase 0 begins only on owner approval of the charter draft (D-1).
- Not an ADR — the plan is a plans-directory artefact; the charter itself will be an ADR when chartered.
