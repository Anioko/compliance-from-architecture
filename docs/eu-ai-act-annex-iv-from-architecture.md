# EU AI Act Annex IV from a formal architecture spec

**Last updated: June 2026**  
**High-risk deadline:** August 2, 2026 (Annex III systems)

The EU AI Act (Regulation 2024/1689) requires **technical documentation** for high-risk AI systems (Article 11 / Annex IV). Most teams start with law-firm templates disconnected from their codebase.

## Architecture-first approach

When compliance artifacts derive from the **same formal model** as production code:

1. **Risk tier** (Art. 6 / Annex III) — classified from system purpose + data flows in the genome  
2. **Annex IV sections 1–8** — generated from architecture elements, not blank templates  
3. **Traceability** — each obligation links to routes, entities, tests, ADRs  
4. **Post-market monitoring** (Art. 72) — monitoring plan references actual logging/observability emitted in code  

## Free first step (no signup)

| Tool | URL |
|------|-----|
| EU AI Act Risk Classifier | [archiet.com/tools/eu-ai-act-risk-classifier](https://archiet.com/tools/eu-ai-act-risk-classifier) |
| Readiness checklist | [archiet.com/resources/eu-ai-act-readiness-checklist](https://archiet.com/resources/eu-ai-act-readiness-checklist) |

## What Archiet emits (Professional+)

From one blueprint with `compliance.eu_ai_act: true`:

- `compliance/eu_ai_act/risk_tier_assessment.md`
- `compliance/eu_ai_act/article_11_technical_documentation.md` (Annex IV)
- `compliance/eu_ai_act/transparency_obligations.md`
- `compliance/eu_ai_act/conformity_assessment_checklist.md`
- `compliance/eu_ai_act/post_market_monitoring_plan.md`

Same genome → same ZIP on regenerate (deterministic lowering).

## Stack-specific traceability examples

| Stack | Sample Annex IV §2 row |
|-------|------------------------|
| Flask | [examples/annex-iv-flask.md](../examples/annex-iv-flask.md) |
| FastAPI | [examples/annex-iv-fastapi.md](../examples/annex-iv-fastapi.md) |
| Django | [examples/annex-iv-django.md](../examples/annex-iv-django.md) |
| NestJS | [examples/annex-iv-nestjs.md](../examples/annex-iv-nestjs.md) |

## Not legal advice

Archiet produces **consulting-grade drafts** for engineering and product teams. Engage qualified EU AI Act counsel before notified-body filing.

→ [Full use case on archiet.com](https://archiet.com/use-cases/eu-ai-act-high-risk-ai-compliance)
