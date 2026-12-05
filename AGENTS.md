# CareerOS agent entrypoint

Start with `README.md`, `docs/architecture/system-overview.md`, the target service document under `docs/services/`, and the target repository's own `AGENTS.md`.

## Routing

- Architecture or service boundaries: use `careeros-architecture`.
- For Dockerfiles, GHCR publishing, Compose or runtime infrastructure, use [`deployment-infrastructure`](.agents/skills/deployment-infrastructure/SKILL.md) and the [deployment convention](docs/architecture/deployment.md).
- Service implementation: use `microservice-development` plus the target service documentation.
- OpenAPI, schemas or compatibility: use `api-contracts`.
- Events, queues, retries or idempotency: use `event-driven-design`.
- Model calls, prompts or evaluation: use `ai-engineering`.
- Resume generation or ATS reports: use `ats-resume-validation`.
- Credentials, privacy, tenancy or logging: use `security-privacy`.
- Tests and release quality: use `testing-quality`.
- Code quality or pull-request review: use `code-quality-review` plus the relevant domain skill.
- Documentation maintenance: use `documentation`.
- n8n workflows: use `n8n-workflows`.

## System invariants

- Never commit secrets, real CVs, real applications or personal data.
- Services do not share databases. Integration happens through versioned APIs and events.
- Domain and application code depend only on core types and ports. Use cases receive ports through explicit constructor injection; concrete adapters are created only in a composition root.
- Persistence migrations belong inside the owning persistence/migration adapter, never at repository root. A startup use case must invoke an injected migration runner and refuse readiness until every expected migration head is applied.
- Authorization and ownership checks happen at every service boundary.
- AI output is untrusted until validated against verified profile facts and deterministic rules.
- ATS scores are internal diagnostics, not guarantees about third-party screening systems.
- External messages, calendar changes and application submissions require explicit user approval at action time.
- Update service documentation and contracts together with behavioral changes.
- Every new, changed or deprecated business behavior must update `docs/business-rules/catalog.md` with its stable `BR-...` identifier in the same delivery.
- Every new or changed business rule must add or update an executable scenario in `careeros-acceptance-tests`; documentation-only coverage does not count.
- Update the acceptance repository first, then update the workspace `acceptance-tests` submodule pointer to the tested commit. Never add a new rule to the frozen uncovered-rule baseline.
- Run `npm run coverage:no-new-gaps` in `acceptance-tests` against the canonical workspace catalog before marking a story complete.

## Code Review Rules

### Service boundaries

- Flag domain or application code that imports frameworks, persistence, transport, identity-provider or queue adapters. The safe path is an inward dependency through a port, with wiring confined to the composition root.
- Flag use cases that construct adapters, engines, clients or repositories, or obtain them from mutable globals/service locators. Dependencies must be expressed as narrow core-owned ports and constructor-injected.
- Flag root-level migration trees, migrations coupled to a use case, or applications that can serve traffic before an adapter-owned migration runner verifies all schema heads.

### Trusted data

- Flag unvalidated data crossing a service boundary or configuration loaded without Pydantic v2. Boundary DTOs, messages and settings use Pydantic; behavior-rich domain objects may remain plain classes.

### Consequential actions

- Flag any external message, calendar change or application submission that can bypass explicit approval, idempotency or audit evidence. The safe path preserves an approval-time authorization check and a retry-safe idempotency key.
