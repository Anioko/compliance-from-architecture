# Sample Annex IV traceability row — Go Chi (EU AI Act Art. 11 §2)

Generated from `compliance_flags: ["eu_ai_act"]`, credit-scoring context (Annex III).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(d) — Risk management system |
| **Implementation (Go)** | `internal/ml/inference.go` — structured audit log via `slog`; GORM `PredictionAudit` with `user_id` scope |
| **Routes** | `POST /api/v1/score` — JWT middleware + chi router |
| **Tests** | `internal/ml/inference_test.go` |
| **Artifact** | `compliance/eu_ai_act/post_market_monitoring_plan.md` |

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [Go boilerplate SEO](https://archiet.com/use-cases/go-boilerplate-generator)
