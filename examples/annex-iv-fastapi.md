# Sample Annex IV traceability row — FastAPI (EU AI Act Art. 11 §2)

Generated from a genome with `compliance_flags: ["eu_ai_act"]`, `capabilities: ["ml_inference"]`, and credit-scoring context (Annex III high-risk).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(d) — Risk management system |
| **Obligation** | Art. 9 — risk management measures throughout the AI lifecycle |
| **User story** | As a risk owner, I need model drift alerts when prediction distribution shifts |
| **Entity** | `PredictionAudit`, `DriftAlert` |
| **Implementation (FastAPI)** | `app/services/ml_inference_service.py` — async `predict()` writes audit row; `app/tasks/drift_monitor.py` Celery beat compares rolling baselines |
| **Routes** | `POST /api/v1/score` — `Depends(get_current_user)` + Pydantic `ScoreRequest` validation |
| **Observability** | OpenAPI-documented `/api/v1/health/ml` — model version + last drift check timestamp |
| **Tests** | `tests/test_ml_governance.py::test_drift_alert_on_threshold_breach` |
| **ADR** | ADR-0014-credit-scoring-risk-management |
| **Artifact** | `compliance/eu_ai_act/post_market_monitoring_plan.md` (Art. 72) |

**Key idea:** FastAPI's native OpenAPI + Pydantic types become Annex IV §2 evidence — the spec and the compliance doc cite the same route contracts.

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [FastAPI boilerplate SEO](https://archiet.com/use-cases/fastapi-boilerplate-generator)
