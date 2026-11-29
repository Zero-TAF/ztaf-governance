# CR-ZTAF-010 — Licence Unification on MIT, Exhaustive

| Field | Value |
|---|---|
| Status | Implemented |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Governance |
| Depends on | ADR-ZTAF-0008 |

## 1. Problem statement

The owner directed (2026-11-29) the licence unification: MIT consistently, all through, exhaustively. The licence files were already MIT everywhere, but three stale artefacts remained: the published programme plan and CR-ZTAF-001 recorded MIT as "matching AOP" (false since AOP's CR-046/ADR-0013 moved that estate to Apache-2.0), the organisation profile's licence section carried no record of the deliberate divergence, and package metadata did not declare the licence.

## 2. Objective

MIT is verifiable everywhere it can be: identical LICENSE files in all fifteen repositories; GitHub licence detection MIT 15/15; `license` declared in every packaging manifest; every prose claim about the licence true; the divergence from the sibling AOP estate recorded on both sides of the record (ADR here, corrections register for the old claim).

## 3. Scope

- `ztaf-governance`: ADR-ZTAF-0008 (the standing decision); this CR; the register row; corrections-register row #14 (correcting CR-ZTAF-001's "matches AOP" without editing that record); the published programme plan's licence statements updated to the recorded divergence.
- `.github`: profile README licence section — states MIT + the deliberate AOP divergence, citing ADR-ZTAF-0008.
- Six packaging manifests (`ztaf-mandate`, `ztaf-evidence`, `ztaf-reference-harness`, `ztaf-registry`, `ztaf-conformance`, `ztaf-evaluation`): `license = {text = "MIT"}` added to `pyproject.toml`.
- Workspace plan: the same two licence statements updated (mirrors the published plan).

Out of scope: any sibling estate's licence (AOP's Apache-2.0 stands under their ADR-0013; the Assessment-Models / ES / AO licences are theirs); any relicence of ingested external code (none is vendored).

## 4. Acceptance criteria

- [x] LICENSE present and MIT in 15/15 repositories (local + GitHub API detection).
- [x] Copyright line identical in 15/15 ("Copyright (c) 2026 Emmanuel A. Otchere").
- [x] `license = {text = "MIT"}` in 6/6 pyproject.toml files.
- [x] No "matches AOP" claim remains in any living document (CR-ZTAF-001's historical text preserved, corrected via register #14).
- [x] Profile README and published plan state the deliberate divergence with the ADR citation.

## 5. Cascade audit

- ADR-ZTAF-0008 — implemented by this CR; the certification plan's D-2 (fixture licensing) resolves as a consequence.
- CR-ZTAF-001 — its stale claim corrected via corrections-register #14; the record text itself unchanged.
- CR-ZTAF-007 — its "not a licence decision" clause is discharged by this CR.
- Programme plan — licence statements updated in both the workspace and published copies.

## 6. What this CR is not

- Not a relicence of any sibling estate (AOP's ADR-0013 stands; a change there is their supersession).
- Not a change to any licence file's text — the files were already uniform MIT; this CR makes the *record* exhaustive and true.
