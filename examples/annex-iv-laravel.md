# Sample Annex IV traceability row — Laravel (EU AI Act Art. 11 §2)

Generated from `compliance_flags: ["eu_ai_act"]`, `capabilities: ["ml_inference"]`, biometric identification context (Annex III).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(c) — Monitoring, functioning and control |
| **Implementation (Laravel)** | `app/Services/MlInferenceService.php` — logs `model_version`, `input_hash` on each prediction |
| **Routes** | `POST /api/v1/verify` — `auth:sanctum` + `scopeForUser` on Eloquent queries |
| **Tests** | `tests/Feature/MlGovernanceTest.php` |
| **Artifact** | `compliance/eu_ai_act/article_11_technical_documentation.md` |

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [Laravel boilerplate SEO](https://archiet.com/use-cases/laravel-boilerplate-generator)
