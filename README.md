# AuthCore

> A production-grade, standards-compliant **Authentication & Authorization (Identity) Server** built from first principles with **C# / .NET**, **PostgreSQL**, and **Redis**.

*Status: **Phase 0 — Foundations & Design** (active learning build)*

## Goals
1. Implement modern IAM standards from scratch (no turnkey `ASP.NET Core Identity`, `OpenIddict`, or `Duende` wrappers):
   - Hardened first-party auth (Argon2id, opaque sessions, CSRF, anti-enumeration, rate limiting)
   - Asymmetric signing (`Ed25519` / `RS256`), `JWKS`, zero-downtime key rotation
   - **OAuth 2.1** (Authorization Code + mandatory `PKCE S256`, Client Credentials, Revocation, Introspection, Refresh Token Family Reuse Detection)
   - **OpenID Connect Core 1.0** Discovery, ID Tokens, `/userinfo`, step-up auth (`max_age`, `acr_values`)
   - **MFA**: TOTP (RFC 6238) + recovery codes + WebAuthn / Passkeys (FIDO2)
   - **Multi-Tenant Authorization**: Tenant isolation (PostgreSQL RLS), RBAC + ABAC (and ReBAC stretch), scoped API keys
2. Verify defenses with **automated attack-simulation tests** mapped to RFC 9700 & OWASP ASVS.
3. Operate like a real critical-path service: immutable audit logs, OpenTelemetry, Prometheus metrics, k6 benchmarks.

## Stack
- **Runtime:** C# / ASP.NET Core (.NET)
- **Primary Store:** PostgreSQL (`Npgsql`)
- **Ephemeral / Rate-Limit Store:** Redis (`StackExchange.Redis`)
- **Testing:** xUnit + Testcontainers (real Postgres & Redis)
- **Observability:** OpenTelemetry + Prometheus + structured JSON logging (Phase 6)

## Documentation
- [Working Agreement & Instructor Mode](AGENTS.md)
- [Master Roadmap](docs/ROADMAP.md)
- [Architecture Overview](docs/ARCHITECTURE.md)
- [Threat Model & Security Checklist](docs/THREAT_MODEL.md)
- [Learning Log & Interview Q&A](docs/LEARNING.md)
- [Architecture Decision Records](docs/adr/)

## Quickstart
*(Will be populated as soon as Phase 0 scaffolding is typed in.)*
