# CR-ZTAF-011 — Land the Programme Site at the Organisation Root

| Field | Value |
|---|---|
| Status | Implemented |
| Date | 2026-11-30 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate |
| Depends on | ADR-ZTAF-0002, CR-ZTAF-006, CR-ZTAF-010 |

## 1. Problem statement

The programme had no web presence: the organisation profile README renders on GitHub, but there was no site — no Pages configuration anywhere in the estate and no `Zero-TAF.github.io`. The sibling AOP estate set the pattern (its `agentic-operating-procedure.github.io`, landed by CR-045/047): an org-root Pages repository whose governance rule is that the site is a rendering surface that invents no normative content.

## 2. Objective

`Zero-TAF.github.io` exists and is live at **https://zero-taf.github.io/** (Pages, `main` root, no Jekyll): the documentation surface (three breaks, nine components, governance, landscape posture, estate) plus one live tool — the **Tough-Grades explorer** — rendering the normative grade definitions from `ztaf-spec`. Every on-page artefact traces to its source repository.

## 3. Scope

- New repository `Zero-TAF/Zero-TAF.github.io` (public, MIT): `index.html`, `css/site.css`, `js/grades.js`, `data/grades.json` (carries its normative source link in-band), `.nojekyll`, README, CHANGELOG, LICENSE.
- Pages enabled at the org root by the repo name; verified live (200 on `/`, `/css/site.css`, `/data/grades.json`).
- Estate tables (governance README + org profile) gain the site row; the profile gains the site link.
- ADR-ZTAF-0002's fifteen-repository target shape grows to sixteen **through this CR** — the CR mechanism the ADR itself prescribes for estate growth.

Out of scope: estate-sync automation (the AOP site's six-hour pull pattern) — candidate follow-up CR; any live engine port (the AOP site's five tools with parity gates) — a future CR when a tool earns it; any normative content on the site (the rendering-surface rule is absolute).

## 4. Acceptance criteria

- [x] Repository live; Pages serving from `main` root; `https://zero-taf.github.io/` returns 200 with content.
- [x] Every on-page artefact carries its provenance (the grades data carries its source link in-band; the README carries the full trace table).
- [x] The rendering-surface rule is stated in the repo README and honoured: no normative text is authored on the site.
- [x] Estate tables and the org profile link the site.
- [x] MIT licence (ADR-ZTAF-0008).

## 5. Cascade audit

- ADR-ZTAF-0002 — estate grows 15 → 16 by CR, exactly the ADR's prescribed mechanism.
- ADR-ZTAF-0008 — the site is MIT; the licence divergence note appears in its footer.
- CR-ZTAF-006 — the exemplars and toolchain are the site's demonstration content.
- ztaf-spec — the grades explorer's data source; divergence resolves spec-first.

## 6. What this CR is not

- Not a normative surface — nothing on the site issues clauses, grades, or claims beyond what the estate repositories publish.
- Not auto-synced — v1 content traces by hand; the sync automation is a candidate follow-up CR.
- Not an AOP-site clone — the pattern (org-root, rendering-surface rule) is adopted; the five-tool engine port is not.
