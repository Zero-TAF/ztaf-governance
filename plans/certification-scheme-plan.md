# The Zero-TAF Certification Scheme — Plan

**Version 0.1.0 — 2026-11-29. Owner-directed plan (Phase 3 of the 2026-11-29 directive).** This document plans how the programme stands up a certification scheme for the Tough Grades. It certifies no one today; the outline stages in `ztaf-conformance/docs/certification-process.md` are expanded here into an executable plan with decision points. Standing it up is itself owner-gated, CR by CR.

## 1. What is certified (the four objects)

| Object | What a certificate says | Evidence consumed |
|---|---|---|
| **Fixture sets** (per grade) | "Grade TG-n's must-fail set is complete, executable, and honestly fails" — the certification of the *ruler* before any measurement | The fixture runner; vector provenance; the blind-verifier test lineage (FIND-0001's lesson institutionalised) |
| **Deployments** (per decision class) | "This deployment evidences TG-n: the grade card passes, the evidence chain verifies, receipts anchor" | The audit bundle; an auditor-run `ztaf-audit`; sampled record verification against the transparency receipts |
| **Auditors** (persons/firms) | "This auditor is qualified and independent to audit deployments at TG-n" | Training record; conflict-of-interest declaration; witnessed audit |
| **Anchoring services** (transparency services) | "This service implements the anchoring profile correctly (RFC 9943 semantics, receipt verifiability)" | Conformance run against the profile document; receipt-replay exercises |

## 2. Scheme governance

- **The programme certifies no one** (ASM-7 boundary, kept). The scheme is operated by an **independent certification body** to be chartered — candidates: an entity under the owner's wider governance estate with an independence wall, or a consortium. The programme's role ends at: the clause set, the fixtures, the audit tooling, and this plan.
- **Charter contents** (the body's founding document): independence rules (no operational role in audited deployments; no tooling-vendor conflicts); the appeals path; publication duties (every certificate, suspension, and appeal is public record — the programme's own corrections-register discipline); funding transparency.
- **Decision point D-1 (owner):** charter the body inside the existing estate or as a separate legal/organisational entity. Recommended: separate, seeded from the estate — certification credibility dies the moment the certifier and the operator share a line manager.

## 3. The certification process (per deployment)

1. **Scoping:** the deployment declares topology (T1–T4), decision classes, and target grades; the auditor verifies the topology-ceiling claim (ARC-5).
2. **Tool run:** the auditor runs `ztaf-audit` on the bundle themselves (never accepts the operator's report) and independently verifies the evidence export (head, chain, receipts).
3. **Human sampling:** oversight quality review — sampled escalation bundles + approver rulings against OVR-2/OVR-6 metrics.
4. **Behavioural review:** baselines and drift history for TG-3+ claims (ASM-4 evidence).
5. **Attestation:** a signed statement over the audited bundle hash + grade cards, itself anchorable via the evidence plane's profile.
6. **Currency:** validity window (proposed: 12 months, or until an incident demotion — ASM-6 pulls certificates down with the grades); re-proof, not renewal paperwork.

## 4. Phased roadmap

| Phase | Deliverable | Gate |
|---|---|---|
| 0 — Fixture certification pilot | Certify the TG-1/TG-2 fixture sets (objects: fixture sets); exercise the auditor-independence rules with two internal "shadow auditors" from different lines | Owner approval of the charter draft |
| 1 — Deployment audit pilot | Audit the two Wave-6 exemplars end to end (they are self-assessed TG-2 today — the pilot converts them to the first audited TG-2s); publish the pilot reports | Phase 0 fixtures certified |
| 2 — External auditors | Recruit and qualify the first external auditors (object: auditors); first third-party TG-3 deployment audit with anchoring | Phase 1 published; charter signed |
| 3 — Scheme at scale | OVERT AAL crosswalk published (Wave-5 candidate, realised); anchoring-service certification; the registry of certificates goes live (itself an evidence-plane deployment) | Phase 2 stable; owner review |

## 5. Open decisions for the owner

| # | Decision | Recommendation |
|---|---|---|
| D-1 | Charter home for the certification body | Separate entity seeded from the estate (§2) |
| D-2 | Fixture-set licensing for auditors | Open (MIT, like the estate) — auditor trust requires inspectable rulers |
| D-3 | OVERT AAL crosswalk timing | Phase 3, as a mapping not a merger (ADR-ZTAF-0005 already records the posture) |
| D-4 | Name of the scheme | Owner's call; working name: **"Zero Tough Certification"** (per ADR-ZTAF-0007, the slogan is usable in prose, never as a clause or grade name) |

## 6. What this plan is not

- Not a scheme in operation — no certificates exist, none are promised by a date; every phase gate is owner approval.
- Not a regulatory conformity programme — the grades remain architectural assurance (ASM-7); regulatory work consumes the evidence.
- Not a vendor accreditation marketplace — deployments are certified, not products; a vendor's product claim must be re-audited per deployment.
