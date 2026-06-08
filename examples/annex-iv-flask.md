# Sample Annex IV traceability row — Flask (EU AI Act Art. 11 §2)

Generated from a genome with `compliance_flags: ["eu_ai_act"]`, `capabilities: ["ml_inference"]`, and employment-screening context (Annex III high-risk).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(c) — Monitoring, functioning and control |
| **Obligation** | Art. 15 — accuracy, robustness, cybersecurity; human oversight hooks |
| **User story** | As a compliance officer, I need inference requests logged with model version and input hash |
| **Entity** | `InferenceLog`, `ModelVersion` |
| **Implementation (Flask)** | `app/services/ml_inference_service.py` — logs `model_version`, `input_hash`, `latency_ms` before returning prediction |
| **Routes** | `POST /api/v1/predictions` — `@jwt_required()` + workspace scoping |
| **Middleware** | `app/extensions.py` — structured JSON logging; no PII in log payload |
| **Tests** | `tests/test_ml_governance.py::test_inference_log_created_on_predict` |
| **ADR** | ADR-0012-ml-inference-audit-trail |
| **Artifact** | `compliance/eu_ai_act/article_11_technical_documentation.md` (Annex IV §2) |

**Key idea:** Annex IV describes the *system*; Flask is the implementation evidence. The genome declares ML + EU AI Act; lowering emits Flask code, compliance markdown, and this traceability row together.

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [Flask boilerplate SEO](https://archiet.com/use-cases/flask-boilerplate-generator)
