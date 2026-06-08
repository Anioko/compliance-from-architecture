# Sample Annex IV traceability row — Django (EU AI Act Art. 11 §2)

Generated from a genome with `compliance_flags: ["eu_ai_act"]`, `capabilities: ["ml_inference"]`, and education-assessment context (Annex III high-risk).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(b) — Detailed description of monitoring, functioning and control |
| **Obligation** | Art. 14 — human oversight for high-risk AI in education |
| **User story** | As an educator, I can override an automated assessment score with a documented reason |
| **Entity** | `Assessment`, `HumanOverride` |
| **Implementation (Django)** | `apps/ml/views.py` — `AssessmentViewSet` exposes `POST .../override/`; `HumanOverride` model stores `reviewer_id`, `reason`, `original_score` |
| **Permissions** | `IsAuthenticated` + custom `IsEducator` on override action |
| **Admin** | Django admin registers `HumanOverride` with read-only `original_score` |
| **Tests** | `apps/ml/tests/test_oversight.py::test_override_requires_educator_role` |
| **ADR** | ADR-0009-human-oversight-education-ml |
| **Artifact** | `compliance/eu_ai_act/article_11_technical_documentation.md` (Annex IV §2(b)) |

**Key idea:** Django admin + DRF viewsets give auditors a familiar surface for human-oversight evidence — linked from Annex IV, not a separate spreadsheet.

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [Django boilerplate SEO](https://archiet.com/use-cases/django-boilerplate-generator)
