# Sample Annex IV traceability row — .NET (EU AI Act Art. 11 §2)

Generated from `compliance_flags: ["eu_ai_act"]`, education-assessment context (Annex III).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(b) — Human oversight |
| **Implementation (.NET)** | `Services/MlInferenceService.cs` — `HumanOverride` entity + `POST /api/v1/assessments/{id}/override` |
| **Auth** | JWT httpOnly cookie + `[Authorize]` on controllers |
| **Tests** | `Tests/MlInferenceServiceTests.cs` |
| **Artifact** | `compliance/eu_ai_act/article_11_technical_documentation.md` |

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [.NET boilerplate SEO](https://archiet.com/use-cases/dotnet-boilerplate-generator)
