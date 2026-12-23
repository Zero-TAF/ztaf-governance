# CR-ZTAF-012 — Integrate OWASP AIVSS into Zero-TAF Assurance and Operational Governance

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-23 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate, Model, Governance |
| Depends on | ADR-ZTAF-0001, ADR-ZTAF-0004, ADR-ZTAF-0005, CR-ZTAF-002, CR-ZTAF-005, CR-ZTAF-006 |

## 1. Problem statement

Zero-TAF already maps agentic threats to framework components and controls, and it binds delegated authority, per-action enforcement, evidence, and assurance grades at the decision point. Its current threat-model and landscape treatment, however, does not yet establish a governed method for consuming the OWASP Artificial Intelligence Vulnerability Scoring System (AIVSS) as a distinct vulnerability-severity input, nor does it specify how a vulnerability assessment should remain traceable to affected components, verified mitigations, mandate constraints, and operational decisions.

OWASP AIVSS v1.0 was published on 2026-12-22. It extends the reporting of agentic-AI cybersecurity vulnerability severity while retaining the original FIRST CVSS v4.0 result. Its five categorical dimensions are Language-mediated Control (LC), Context Persistence (CP), Agentic Control Propagation (AP), Reward Hacking (RH), and Extension Binding Surface (ES). It also defines Agentic Effect Classes, lookup-based results, an informative Agentic U value, and provisional treatment where evidence is unknown. These semantics must be consumed as published; Zero-TAF must not reproduce, alter, or independently maintain the OWASP scoring method.

Zero-TAF addresses a different but complementary concern: whether an agent's decisions are authorised, bounded, enforced, and independently evidenced. A deployment can satisfy authority and conformance requirements while remaining exposed to a material vulnerability. Conversely, a high vulnerability score does not by itself establish that a particular action is unauthorised or determine the correct operational disposition. The framework needs an explicit boundary between vulnerability severity, authority assurance, and operational assurance.

## 2. Objective

Establish a formally governed integration in which:

1. OWASP AIVSS is recognised as an external, versioned agentic-vulnerability severity method, alongside (not in place of) CVSS and the OWASP Agentic Top 10.
2. A Zero-TAF Agentic Vulnerability Assessment (AVA) is defined as an evidence-bearing assessment record for a specific vulnerability or coherent exploit path affecting identified agents, models, tools, extensions, services, or infrastructure.
3. AVA records preserve source-native CVSS and AIVSS outputs, the AIVSS version and vectors, Agentic Effect Class, lookup-derived result, informative Agentic U where reported, provisional/unknown status, evidence, affected-component identity, assessor, validity, mitigations, and reassessment history.
4. AVA evidence can inform—but does not replace—the Zero-TAF mandate, decision-point, Tough-Grade, conformance, and operational-evaluation mechanisms.
5. The programme keeps vulnerability severity, authority assurance, and operational assurance as separate dimensions. No arithmetic composite trust score is introduced, and strength in one dimension cannot compensate for failure in another.
6. The public organisation README accurately explains the proposed extension and its status without presenting proposed work as implemented or normative.
7. A phased repository cascade is defined, with each repository changing only the artefacts it owns and each normative change following the programme's CR process.

## 3. Scope

### 3.1 Governance and programme framing — this CR

- ztaf-governance/change-requests/CR-ZTAF-012.md — this programme-level change request.
- ztaf-governance/change-requests/cr-register.md — register this CR as Proposed.
- .github/profile/README.md — introduce the AIVSS relationship, the Zero-TAF extension, the separation of responsibilities, and the Proposed status.
- Preserve ADR-ZTAF-0004: cite external material, never copy it. Any outbound contribution to OWASP remains owner-gated and must cite Zero-TAF records rather than duplicate them.

### 3.2 Foundation and landscape work package

- ztaf-foundations: define only the Zero-TAF concepts needed to distinguish vulnerability, exploit path, vulnerability assessment, affected-component identity, assessment currency, and residual vulnerability exposure. Definitions remain definitional; do not turn OWASP labels into Zero-TAF concepts or redefine AIVSS.
- ztaf-landscape: add AIVSS v1.0 to the landscape survey, differentiation, and standards-engagement traceability. Distinguish AIVSS from CVSS, OWASP ASI taxonomy, MITRE ATLAS, CSA MAESTRO, Zero-TAF authority controls, and Tough Grades. Cite OWASP primary sources and retain confidence/date discipline.

### 3.3 Architecture and normative work package

- ztaf-architecture: extend the threat model with vulnerability-to-component, trust-boundary, control, and evidence traceability. Describe how vulnerability intelligence enters the decision-plane assurance path without entering the model context as authority.
- ztaf-spec: after the architecture and concepts are settled, define normative requirements for AVA references, assessment currency, evidence sufficiency, unknown/provisional results, and risk-informed disposition. Preserve existing clause conventions and mint new identifiers only through the established process.
- Keep the decision record distinct from the AVA: an AVA describes a vulnerability/exploit path and its assessment; a decision record describes a specific governed decision and the authority under which it was made.

### 3.4 Evidence and realisation work package

- ztaf-evidence: define and validate the machine-readable AVA evidence artifact and its provenance/integrity requirements, aligned with the normative definition in ztaf-spec.
- ztaf-registry: define assessment identity, version, affected-component references, status, validity, and supersession/currency handling where registry semantics are required.
- ztaf-mandate and ztaf-reference-harness: define and demonstrate how current vulnerability posture can be supplied to policy evaluation as a bounded, independently sourced input. Any resulting restriction, escalation, or denial remains a deterministic decision-plane outcome under the mandate and policy—not an AIVSS score acting as an authority token.
- ztaf-conformance: add must-fail fixtures for absent, stale, misbound, unsupported, or improperly interpreted AVA evidence and for unverified mitigation claims.
- ztaf-evaluation: assess vulnerability exposure and mitigation effectiveness over time, including whether reassessment and operational controls respond to material changes.
- ztaf-examples: add at least one reproducible agentic exploit-path example showing assessment, control selection, verification, residual exposure, and subsequent decision evidence.
- ztaf-bindings: add mapping assertions to OWASP AIVSS and related OWASP taxonomy records only when each correspondence is text-verifiable. Do not imply OWASP acceptance or endorsement.

### 3.5 AIVSS handling constraints

The integration MUST:

- Treat OWASP AIVSS v1.0 as the current source version for this proposal and pin the exact source/specification version used by each assessment. Re-check the OWASP project source before implementation and whenever the upstream version changes.
- Preserve the original CVSS v4.0 result and vector independently from the AIVSS extension vector and result.
- Preserve the AIVSS categorical dimensions LC, CP, AP, RH, and ES and the Agentic Effect Class as OWASP defines them; do not invent arithmetic weights or substitute a local scoring formula.
- Treat Agentic U as informative only; never add it to CVSS or use it as an independent decision threshold.
- Preserve unknown (X) and provisional status. Missing evidence MUST NOT be silently interpreted as a low-risk value. Where the AIVSS method reports a range, preserve the range and its provisional basis.
- Use OWASP's current lookup tables and normative source, not superseded v0.5/v0.8 arithmetic or derivative implementations.
- Apply AIVSS only within its stated agentic-AI cybersecurity vulnerability scope. It is not an AI-safety, fairness, alignment, model-quality, or general compliance score.
- Never infer that an AIVSS result alone establishes mandate validity, Tough Grade, conformance, permission, or a mandatory operational disposition.

### 3.6 Risk-informed operational handling

A material vulnerability may inform policy constraints on affected decision classes, tools, data, extensions, agents, or delegation paths. The decision plane may restrict, suspend, deny, escalate, require independent approval, or permit a bounded operation where the verified exposure and applicable controls justify that outcome. Discovery MUST trigger assessment and review; it MUST NOT cause indiscriminate automatic revocation of every mandate irrespective of affected component, exploit path, action class, containment, or compensating controls.

Material changes to the affected component, exploitability, threat intelligence, assessment method, mitigation, or verification evidence trigger reassessment. A new assessment version supersedes the previous current assessment without rewriting historical AVAs or decision records. Remediation claims require verification evidence; self-attestation alone is insufficient.

### 3.7 Outbound contribution to OWASP

Subject to owner approval and the OWASP project's contribution process, Zero-TAF should prepare evidence-led contributions in these areas:

1. **Operationalisation guidance:** a non-normative pattern showing how AIVSS findings can be translated into scoped runtime controls and risk-informed operational dispositions without conflating vulnerability severity with authorisation.
2. **Assessment evidence and lifecycle:** recommendations for recording affected-component identity, assessment provenance, source/version, unknown evidence, currency, reassessment triggers, mitigation verification, and residual exposure.
3. **Conformance and misuse cases:** reproducible tests for correct interpretation of X/provisional results, preservation of CVSS, non-additivity of Agentic U, component binding, source-version pinning, and prevention of unsupported severity downgrades.
4. **Threat-to-control traceability:** examples linking AIVSS-assessed exploit paths to OWASP ASI categories, MITRE ATLAS or CSA MAESTRO where appropriate, and independently verified runtime controls.
5. **Interoperability feedback:** evidence-backed feedback on machine-readable interchange and report fields, keeping OWASP scoring semantics authoritative at OWASP.

These are recommendations for discussion, not claims of an OWASP gap or requests to make Zero-TAF a dependency of AIVSS. Do not propose adding Zero-TAF's Tough Grades, mandate model, or runtime architecture to the AIVSS scoring formula. Do not imply endorsement, partnership, or acceptance by OWASP.

## 4. Acceptance criteria

- [x] Accepted by the programme owner on 2026-12-23 and recorded in the CR register.
- [ ] The organisation profile README explains the AIVSS relationship and clearly labels the integration as Proposed until the relevant work packages are implemented.
- [ ] Foundation and landscape work packages are completed with primary-source citations, explicit scope boundaries, and no copied OWASP scoring content.
- [ ] Architecture documentation traces vulnerability/exploit path → affected component → AIVSS assessment/evidence → Zero-TAF boundary/control → verified mitigation/residual exposure → operational disposition.
- [ ] Normative requirements are approved through a subsequent CR-controlled change to ztaf-spec; no new clause identifiers are introduced outside that process.
- [ ] The AVA artifact has a versioned machine-readable schema, integrity/provenance rules, and lifecycle semantics aligned with the normative specification.
- [ ] Runtime integration is deterministic, outside model control, fail-closed on required missing/invalid evidence, and does not treat AIVSS output as authority.
- [ ] Conformance fixtures demonstrate correct handling of X/provisional results, stale or misbound assessments, CVSS/AIVSS separation, Agentic U non-additivity, and unverified mitigations.
- [ ] At least one reproducible exemplar demonstrates the complete assessment-to-control-to-evidence lifecycle.
- [ ] Any outbound OWASP contribution is separately approved, source-grounded, submitted through the project's own process, and recorded with its actual outcome. No OWASP endorsement is claimed.

## 5. Cascade audit

| Repository / surface | Required consequence |
|---|---|
| ztaf-governance | CR record, register state, implementation tracking, and outbound-contribution gate |
| .github | Public organisation README states the proposed AIVSS extension and its boundaries |
| ztaf-foundations | Zero-TAF vocabulary for vulnerability assessment and assessment currency, without redefining OWASP terms |
| ztaf-landscape | AIVSS v1.0 source record, differentiation, and standards-engagement entry |
| ztaf-architecture | Threat-model and trust-boundary traceability for assessed exploit paths |
| ztaf-spec | Normative AVA reference, evidence, currency, and risk-informed decision requirements, under a follow-on CR |
| ztaf-evidence | AVA artifact schema, integrity, and provenance |
| ztaf-registry | Assessment lifecycle and affected-component binding where needed |
| ztaf-mandate / ztaf-reference-harness | Bounded vulnerability-posture input and deterministic policy integration |
| ztaf-conformance / ztaf-evaluation | Must-fail cases, verification, and operational effectiveness evaluation |
| ztaf-examples | Reproducible end-to-end vulnerability-assurance exemplar |
| ztaf-bindings | Verifiable mapping assertions to OWASP-owned concepts and records |

The programme site remains a rendering surface and is updated only after the authoritative records change. No new repository is required.

## 6. What this CR is not

- Not a replacement for CVSS, OWASP AIVSS, OWASP ASI, MITRE ATLAS, or CSA MAESTRO.
- Not a local implementation or fork of OWASP's scoring method.
- Not a new composite trust score, a Tough-Grade dimension, or an automatic mandate-revocation rule.
- Not an assertion that Zero-TAF is endorsed by OWASP, that OWASP endorses Zero-TAF, or that any contribution has been accepted.
- Not an AI-safety, fairness, alignment, or model-quality assessment programme.
- Not an immediate change to normative clauses, schemas, runtime code, or conformance profiles; those changes follow the staged cascade and their required CR gates.


## 7. State history

| Date | State | Record |
|---|---|---|
| 2026-12-23 | Proposed | CR-ZTAF-012 opened for programme review. |
| 2026-12-23 | Accepted | Programme owner authorised the CR to proceed; implementation remains subject to the staged work packages and acceptance criteria above. |
