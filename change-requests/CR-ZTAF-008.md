# CR-ZTAF-008 — Adoption Extension: Playbook, Maturity Model, Scenarios; Maturity Placement

| Field | Value |
|---|---|
| Status | Implemented |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate |
| Depends on | CR-ZTAF-005, CR-ZTAF-006, CR-ZTAF-007 |

## 1. Problem statement

The adoption methodology launched in Wave 1 as five stages and a quick start; the Wave-6 extension (full playbook, scenarios, maturity model) was deferred. Two owner rulings from 2026-11-22 also needed disposition: the maturity-model placement (this repository vs the Assessment-Models ecosystem) and CSP-facing scenarios (to be rebuilt from first principles).

## 2. Objective

`ztaf-adoption` v0.2.0: the operating playbook, the practice maturity model, and three scenario patterns (enterprise, government, CSP) — the CSP scenario built purely from the Zero-TAF clause set and generic industry practice; the maturity-placement decision executed on the recommended split and recorded as revisitable.

## 3. Scope

- `ztaf-adoption`: `docs/playbook.md` (roles → org chart, stage procedures, federation, procurement guidance, incident runbook); `docs/maturity-model.md` (**AM-0..AM-5**, organisation-level — a distinct axis from Tough Grades; honesty rules inherited from ASM-3); `docs/scenarios/{enterprise,government,csp}.md`; README 0.2.0.
- Maturity placement (the deferred decision): **content authority in `ztaf-adoption`**; packaging into the Assessment-Models ecosystem (a conforming `maturity-model-zero-trust-agency` repo under their repository standard + registry registration) is recorded as the **next owner-gated step** — recon showed Assessment-Models is a governed ecosystem (repository standard v1.0.1, registry, three-level CI, template), so the split mirrors the estate's one-way authority pattern (packaging standardised there, intellectual content owned here). The AskUserQuestion prompt was posed with this recommendation and unanswered; the default was executed and is revisitable by CR.
- CSP scenario: rebuilt from first principles (owner ruling); cites only Zero-TAF artefacts and the framework's own canary mechanics — no external collaboration materials.

## 4. Acceptance criteria

- [x] The three new documents and scenarios are live in `ztaf-adoption` at v0.2.0.
- [x] The maturity model is explicitly distinct from Tough Grades (organisation vs mandate/decision-class) and inherits the honesty rules.
- [x] The CSP scenario contains no external-collaboration material or references (verified by content review).
- [x] The placement decision and its revisit path are recorded in the README and this CR.

## 5. Cascade audit

- CR-ZTAF-001 — the Wave-1 adoption launch gains its deferred extension; the "owns" list grows by CR.
- CR-ZTAF-006 — the exemplars are now referenced as the scenario starting points (practice ↔ demonstration closed loop).
- ztaf-conformance — procurement guidance points vendors at the audit bundle shape.
- Assessment-Models — no repo created there; the packaging step is owner-gated and recorded.

## 6. What this CR is not

- Not the Assessment-Models packaging (owner-gated follow-up; needs their ecosystem's registration step).
- Not certification — the scheme plan is a separate deliverable (CR-ZTAF-009).
- Not new normative content — scenarios and procedures cite clauses; they issue none.
