# CR-ZTAF-006 — Land Wave 6: Examples and Bindings

| Field | Value |
|---|---|
| Status | Implemented |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate |
| Depends on | ADR-ZTAF-0002, CR-ZTAF-002..005, ADR-ZTAF-0006, CR-038 (AOP side) |

## 1. Problem statement

The framework had tooling but no worked demonstrations: the adoption methodology's prove-and-operate stages ended at commands, with nothing showing an organization the full path from an Agentic Operations discovery card to a graded, evidenced decision point. And the clause-level cross-programme binding map that ADR-ZTAF-0006 deferred to Wave 6 ("the binding map (clause-to-clause, ZT↔SEC↔TG) is a Wave-6 `ztaf-bindings` deliverable") did not exist.

## 2. Objective

`ztaf-examples` and `ztaf-bindings` exist: two byte-reproducible exemplars (a RAN anomaly agent in the AOP exemplar's domain; a payments agent aligned to MAS SAFR) running card → bootstrap → decisions → evidence → audit → grade card; and the cross-programme binding assertions covering AOP, Agentic Operations, WSF/ES, OpenDEA, MAMA, and Source Engineering in the estate's mapping-assertion pattern. The estate reaches its ADR-ZTAF-0002 target shape: fifteen repositories across six waves.

## 3. Scope

- New repositories: `ztaf-examples`, `ztaf-bindings` (public, MIT).
- `ztaf-examples`: `aop-ran-anomaly` (card/profile/actions, reproducer, committed artifacts — 5-record evidence chain, grade card PASS at TG-2 self-assessed, behavioural verification honestly INSUFFICIENT DATA) and `payments-safr` (5 records incl. a hard-bound deny, PASS at TG-2 self-assessed, ACTIVE; SAFR alignment table as programme reasoning). Both regenerate **byte-identically** (fixed seeds, fixed timestamp, content-derived record ids).
- `ztaf-reference-harness` engine clarifications, both normative-aligned with regression tests: (a) **hard bounds precede escalation thresholds** — a mandate-constraint violation denies (MAN-1, MAN-3); an agent cannot escalate its way past a hard prohibition; (b) record ids derive from canonical decision content + store sequence (EVD-1 uniqueness preserved), making runs reproducible. Harness suite: 11 tests green.
- `ztaf-bindings`: the mapping-assertion pattern (ES predicate vocabulary; `proposed → investigating → established` lifecycle; assertions-not-copies; gap-to-lodge rule). Files: `aop.md` (20 rows — the ADR-ZTAF-0006 deliverable), `agentic-operation.md` (7), `wsf-es.md` (6), `opendea.md` (7), `mama.md` (3), `source-engineering.md` (4). Statuses are honesty-first: `established` only where the correspondence is verifiable from both sides' published text; MAMA rows `investigating` because the framework content has not been verified.

Out of scope: **upstream lodging of any assertion or shape** (owner-gated, ADR-ZTAF-0004 rule 3 — including the AO card/profile shapes and every sibling-programme contribution); the `ztaf-adoption` Wave-6 extension (playbook, scenarios) — deferred per the owner's 2026-11-22 ruling with the maturity-model placement; CSP-facing scenarios (rebuilt from first principles when scoped).

## 4. Acceptance criteria

- [x] Both repositories live, public, MIT, owns/does-not-own READMEs.
- [x] Both exemplars regenerate byte-identically (verified by regeneration diff).
- [x] Payments exemplar demonstrates the corrected ordering: EUR 2000 denies on the hard bound despite also exceeding the escalation threshold.
- [x] Grade cards PASS at TG-2 with the ASM-5 self-assessment note; behavioural-verification honesty demonstrated on both sides (INSUFFICIENT DATA and ACTIVE).
- [x] Bindings cover all six sibling programmes; every `established` row cites published text; no identifiers minted on sibling sides.
- [x] Harness 11 tests green (`python -m unittest discover -s tests` from the repo root).

## 5. Cascade audit

- ADR-ZTAF-0006 — the binding map it deferred is delivered; the ADR itself is unchanged (its "until then" clause has landed).
- ADR-ZTAF-0002 — the estate reaches the full fifteen-repository, six-wave shape; every repository now Active.
- CR-ZTAF-004 — the harness engine clarifications are recorded here as post-landing corrections with regression tests (not silently patched).
- ztaf-adoption — Stage 4 ("must-fail runs") and Stage 5 ("grades earned continuously") now have worked references.
- Sibling programmes — nothing filed upstream; every external effect remains owner-gated.

## 6. What this CR is not

- Not upstream lodging — the AO shapes, the OpenDEA catalog candidates, the WSF/ES groundings, and the AOP-side acceptance are all pending owner-gated actions in their own programmes.
- Not the adoption extension or the maturity model — deferred per owner ruling.
- Not certification — exemplar grade cards are self-assessed demonstrations, and say so.
