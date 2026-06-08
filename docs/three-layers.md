# Three Layers of Compliance (2026)

**Last updated: June 2026**

Most teams conflate **compliance automation** (Vanta, Drata) with **compliance-aware engineering**. They solve adjacent problems. This model separates three layers so you pick the right tool at the right time.

## Layer 1 — Evidence & monitoring (GRC automation)

**What it does:** Connects to your running stack, collects screenshots/logs/config evidence, tracks control status over time, walks you to audit day.

**Examples:** [Vanta](https://www.vanta.com), [Drata](https://drata.com), Secureframe, Sprinto

**Best for:** Series A+ with an **existing** product; first compliance hire; continuous SOC 2 / ISO 27001 / HIPAA evidence collection.

**Does not:** Write your code, design auth patterns, or populate a DPIA from your entity model.

## Layer 2 — Architecture assessment (gap analysis)

**What it does:** Reviews requirements or architecture against a framework; produces gap report, risk findings, remediation priorities.

**Examples:** [Archiet audit-my-architecture](https://archiet.com/audit-my-architecture), manual architecture reviews, Big-4 readiness assessments

**Best for:** Pre-build diligence, investor due diligence, "are we ready for SOC 2?" before committing eng months.

**Does not:** Generate production code or continuous monitoring.

## Layer 3 — Compliance-aware codegen (controls designed in)

**What it does:** Declares compliance flags in a formal architecture spec (genome); emits **code + compliance artifacts** from the same model — control matrices, DPIAs, ADRs, traceability, EU AI Act Annex IV sections.

**Examples:** [Archiet](https://archiet.com), [archiet-microcodegen](https://github.com/Anioko/spec-driven-development) (code scaffold; full compliance pack on platform)

**Best for:** **Greenfield** regulated products (fintech, healthtech, B2B SaaS selling to enterprises) where retrofitting controls in month nine is the expensive path.

**Does not:** Replace your compliance officer, employee training tracking, or the auditor's opinion letter.

## Decision guide

| Situation | Start at |
|-----------|----------|
| App already in prod, need SOC 2 this year | Layer 1 (Vanta/Drata) |
| Evaluating a PRD before build | Layer 2 (audit) → Layer 3 if greenfield |
| New HIPAA fintech from scratch | Layer 3 first → Layer 1 after launch |
| EU AI Act Annex III, deadline Aug 2026 | Layer 2 classifier → Layer 3 Annex IV bundle |

## The combined pattern (most serious teams)

1. **Archiet (Layer 3)** — generate app + `compliance/` overlay + traceability matrix  
2. **Vanta (Layer 1)** — connect to prod; verify controls Archiet baked in  
3. **Audit day** — auditor reads Archiet docs (why) + Vanta evidence (what's running)

→ [Archiet vs Vanta / Drata](archiet-vs-vanta-drata.md)
