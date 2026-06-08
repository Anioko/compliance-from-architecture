# Sample traceability row — SOC 2 CC6.1 (logical access)

Generated from an architecture genome flag `compliance.soc2: true` + `auth.httpOnlyCookies: true`.

| Field | Value |
|-------|-------|
| **Requirement** | SOC 2 CC6.1 — logical access security |
| **User story** | As a user, I want secure login so only I can access my workspace data |
| **Entity** | `User`, `Workspace` |
| **Implementation** | JWT in httpOnly cookies; `get_current_user` on protected routes |
| **Routes** | `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` |
| **Tests** | `tests/test_auth.py::test_login_sets_httponly_cookie` |
| **ADR** | ADR-0004-auth-jwt-httponly-cookies |
| **Evidence type** | Code review + integration test + Vanta monitor (post-deploy) |

**Key idea:** the genome declares the control intent; lowering emits code + docs + matrix row together. Vanta (Layer 1) collects runtime evidence after deploy — it does not replace Layer 3.
