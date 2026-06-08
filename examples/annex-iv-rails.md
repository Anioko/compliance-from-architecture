# Sample Annex IV traceability row — Rails (EU AI Act Art. 11 §2)

Generated from `compliance_flags: ["eu_ai_act"]`, recruitment-screening context (Annex III).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(a) — General description of the AI system |
| **Implementation (Rails)** | `app/services/ml_inference_service.rb` — returns `model_version`, `confidence_band` in JSON |
| **Routes** | `POST /api/v1/candidates/:id/score` — `before_action :authenticate_user!` |
| **Tests** | `spec/services/ml_inference_service_spec.rb` |
| **Artifact** | `compliance/eu_ai_act/transparency_obligations.md` |

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [Rails boilerplate SEO](https://archiet.com/use-cases/rails-boilerplate-generator)
