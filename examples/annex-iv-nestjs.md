# Sample Annex IV traceability row — NestJS (EU AI Act Art. 11 §2)

Generated from a genome with `compliance_flags: ["eu_ai_act"]`, `capabilities: ["ml_inference"]`, and recruitment-screening context (Annex III high-risk).

| Field | Value |
|-------|-------|
| **Annex IV section** | §2(a) — General description of the AI system |
| **Obligation** | Art. 13 — transparency and provision of information to deployers |
| **User story** | As a hiring manager, I see which model version scored a candidate and the confidence band |
| **Entity** | `CandidateScore`, `ModelVersion` |
| **Implementation (NestJS)** | `src/ml/ml-inference.service.ts` — returns `{ score, confidenceBand, modelVersion }`; `src/ml/dto/score-response.dto.ts` documents fields for OpenAPI |
| **Guards** | `@UseGuards(JwtAuthGuard, RolesGuard)` on `MlController` |
| **TypeORM** | `InferenceLog` entity — `userId` scoping on every query |
| **Tests** | `src/ml/ml-inference.service.spec.ts` — asserts `modelVersion` present in response |
| **ADR** | ADR-0011-recruitment-ml-transparency |
| **Artifact** | `compliance/eu_ai_act/transparency_obligations.md` (Art. 13) |

**Key idea:** NestJS DTOs + OpenAPI decorators are first-class Annex IV §2(a) evidence — the transparency report cites the same types customers see in `/api/docs`.

→ [EU AI Act methodology](../docs/eu-ai-act-annex-iv-from-architecture.md) · [NestJS boilerplate SEO](https://archiet.com/use-cases/nestjs-boilerplate-generator)
