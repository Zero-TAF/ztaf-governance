# CR-ZTAF-007 — Execute the Upstream Lodging Programme

| Field | Value |
|---|---|
| Status | Implemented |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate, Governance |
| Depends on | ADR-ZTAF-0004, CR-ZTAF-006, ADR-ZTAF-0006 |

## 1. Problem statement

Wave 6 published the binding assertions and held every outward-facing lodging as owner-gated. The owner approved execution on 2026-11-29 ("start with 1"), covering four targets: AOP-side acceptance of the binding map; the Agentic Operations integration; OpenDEA catalog candidates; and the WSF/ES groundings.

## 2. Objective

Every approved lodging is filed through its target's own process and recorded here with links; the binding files carry the outcomes; nothing is lodged that a target has no process to receive.

## 3. Scope and outcomes

1. **AOP — [CR-048](https://github.com/agentic-operating-procedure/aop-governance/pull/35) (merged, squash):** accepts, under the AOP estate's FND-002 evidence discipline, the fifteen binding-map rows verifiable from published text; the four interpretive rows are named as future work (intersecting AOP's CR-041/CR-044 authority-reconciliation line). Register row + repository-map §5 binding-map link. Recon note: the AOP estate advanced to CR-047 and unified on Apache-2.0 (ADR-0013) since our last contact; CR-048 was numbered and formatted accordingly.
2. **Agentic Operations — `integrations/zero-taf.md` in the three triad repos (PR #5 each, merged):** recon found AO grown from README definitions into the Spec-443/444/445 suite with normative schemas and an Extension-proposal process. The superseded reference-shape proposal became integration notes (trust realisation of each triad concept, no spec/schema changes, no external-collaboration references); normative trust fields deferred to AO's own process.
3. **OpenDEA guardrails — [CR-GRD-CAT-07](https://github.com/technehub-labs/dea-catalog-guardrails/pull/10) (merged, squash):** six trust-clause candidates (ZT-SEC-1, 3, 5, 8, 10, 13) submitted through the catalog's own intake queue — their gate **CONFORMANT (1202 files)** run locally before filing — plus source bank `zero-taf-spec-v0.1.0.yaml` and manifest entry. Admission remains the maintainer's gated step.
4. **Enterprise Semantics — [proposal issue #28](https://github.com/Enterprise-Semantics/enterprise-semantics-mappings/issues/28):** the ZT↔WSF grounding tranche with the canonical-path question (ES concept records first vs a direct `mappings/zero-taf/` tranche), since ES mappings require ES-owned source IDs.
5. **OpenDEA agent-foundry — deferred:** that catalog carries no intake or change-request process yet (verified 2026-11-29, skeleton layout); nothing was invented to force it.
6. `ztaf-bindings` — all mapping files and the README lodging table updated with the outcomes and links.

## 4. Acceptance criteria

- [x] All four approved targets addressed, each through its own process (AOP CR template; AO vibe-branch + PR; guardrails intake gate verified locally; ES issue).
- [x] No external-collaboration references introduced in any lodged content (ADR-ZTAF-0004 rule 3).
- [x] Every merged item verified at its merge commit (CR-048 `00abaf9`; guardrails squash; AO `d83754d`/`7221855`/`86b45a8`).
- [x] Binding files and this CR agree on outcomes; nothing claimed beyond merge evidence.

## 5. Cascade audit

- ADR-ZTAF-0006 — the profile relationship is now accepted on the AOP side (CR-048), completing the two-way recognition CR-038 began.
- ADR-ZTAF-0004 — rule 3's owner gate was exercised with explicit approval; rule 1 (cite, never copy) held in every lodged artefact.
- CR-ZTAF-006 — the bindings' "pending" states are resolved or honestly deferred.
- ztaf-spec — cited as the source of record in the guardrails bank; no spec changes needed.

## 6. What this CR is not

- Not acceptance by targets that have not acted: guardrails candidates are queued (admission pending), ES is a filed question, AO notes are lodged proposals — each is recorded at its true state.
- Not a licence decision: recon flagged that the AOP estate unified on Apache-2.0 (ADR-0013) while Zero-TAF remains MIT — flagged to the owner for a CR, not changed here.
- Not the adoption extension or the certification scheme (separate CR / plan).
