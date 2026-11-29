# V1 security review

Reviewed on 2026-11-29 for [V1-045](https://github.com/FievezRomain/careeros-workspace/issues/53). The evidence applies to workspace revision [`ff10626`](https://github.com/FievezRomain/careeros-workspace/commit/ff10626) and its 14 pinned submodules.

**Release security gate: blocked.** Before enabling V1 for real accounts, close the identity, personal-data lifecycle and failure-path redaction findings below. This decision follows the [V1 release criteria](../product/v1-development-plan.md#v1-success-criteria).

## Controls reviewed

| Area | Evidence |
| --- | --- |
| Authentication and authorization | Web uses Authorization Code with PKCE and a protected application shell. Identity tests verify signed issuer, audience and tenant claims. The journey exercises unauthenticated and insufficient-scope denials against service APIs. [Web boundary](../services/web.md) · [Identity provider decision](../decisions/0003-keycloak-identity-provider.md) |
| Tenant and account isolation | The same record is read by its owner and denied to an unrelated subject. The journey also exercises the same subject in a different tenant and verifies an empty private funnel. Focused tests additionally cover analytics event ownership, communication history and approval receipts. [V1 journey](https://github.com/FievezRomain/careeros-acceptance-tests/blob/10aae857263ac200a653e7a6820d881a223e8705/tests/v1-journey.acceptance.mjs) |
| Data minimization | Analytics accepts scoped lifecycle projections and publishes aggregate counts and conversion rates. Resume generation stays grounded in confirmed facts. The AI adapter tests cover redaction and structured output validation. Notification tests cover private linking, opt-in, revocation and minimized delivery content. [Analytics boundary](../services/analytics-service.md) · [AI gateway](../services/ai-gateway.md) · [Communication boundary](../services/communication-service.md) |
| Approval and audit | The application receipt binds the owner, exact offer and approved PDF fingerprint. Submission requires an explicit declaration. Message delivery binds the approved version and requires confirmation at action time. Focused tests verify denial, replay, stable receipts and append-only status corrections. [Applications](../services/application-service.md) · [Communication](../services/communication-service.md) · [Automation](../services/automation.md) |
| Secrets | The workspace PR and all 14 pinned submodules have a successful GitHub secret-scan result. The local realm smoke tests verify loopback bindings and empty public credential fields. Workflow definitions use runtime credential references. Production secret provisioning and rotation still require operational evidence. [Repository policy](../../SECURITY.md) · [Keycloak operations](https://github.com/FievezRomain/careeros-infrastructure/blob/1660cf2448d2bc280bb4feeba67ca2608a961c07/docs/keycloak.md) |

## Release findings

| Finding | Owning area | Evidence required to close |
| --- | --- | --- |
| P0 · Deployment identity claims and grants | Infrastructure and Identity | The committed realm is a local bootstrap. On the candidate deployment, verify that the trusted issuer supplies the tenant claim, API audience and intended scopes. Exercise a regular Web identity, distinct tenant memberships and dedicated automation identities. Confirm that Web cannot receive internal scopes, browser callbacks and administration are restricted, and the APIs reject invalid and out-of-scope tokens. [Pinned realm](https://github.com/FievezRomain/careeros-infrastructure/blob/1660cf2448d2bc280bb4feeba67ca2608a961c07/infra/keycloak/realm/careeros-realm.json) |
| P0 · Account export and deletion | Identity and data-owning services | `BR-ACC-003` and `BR-ACC-004` remain in the frozen coverage baseline. The reviewed release has no account-wide export and deletion flow across its service stores. Deliver owner-scoped requests and executable evidence with synthetic data. Document how derived records, artifacts, workflow history, backups and retained audit records are handled, including the reason and duration for retained data. [Business rules](../business-rules/catalog.md) · [Pinned coverage baseline](https://github.com/FievezRomain/careeros-acceptance-tests/blob/10aae857263ac200a653e7a6820d881a223e8705/config/coverage-baseline.json) |
| P0 · Sensitive data on persistence failure paths | Data-owning services and infrastructure | Normal request-log tests pass. Failure-path review identified incomplete persistence parameter redaction across service composition roots. Standardize redaction at the persistence and log boundaries. Use synthetic failure-path checks to show that operators still get correlation IDs and stable error classifications while sensitive values stay out of logs, traces and client responses. [Logging baseline](python-service-baseline.md) |

Before enabling deployed automation, verify effective execution-data settings for
each imported workflow, including the profile search projection, and confirm expiry
for workflow history, logs and broker dead letters. Before release approval, record the
target environment's secret rotation, storage access and audit retention evidence.
Use the private reporting channel for detailed findings. [Security policy](../../SECURITY.md) · [Pinned discovery runbook](https://github.com/FievezRomain/careeros-automation/blob/fdf8d33dcd40ad3bcfb9ae809a86363c0e8daba5/docs/v1-056-runbook.md)

## Verification

- Profile now provides a private export of its owned facts, retained snapshots and search
  criteria history. The V1 acceptance journey verifies both ownership dimensions and
  rejects callers without the required scope. The account-wide finding remains open.
  [Profile export](../services/profile-service.md#profile-data-export)
- Resume now lists owned versions across resumes, with provenance, approval receipts
  and authenticated paths for available PDF and DOCX artifacts. The V1 journey verifies
  the files' checksums and denies access across account and tenant boundaries.
  [Resume account export](../services/resume-service.md#resume-account-export)
- Application now exposes paginated approval receipts alongside its owned drafts
  and status history. The V1 journey checks the exact receipts, application-bound
  cursors and account and tenant isolation.
  [Application data export](../services/application-service.md#application-data-export)
- Communication now exports owned draft versions and their existing approval and
  delivery receipts. The V1 journey verifies exact content and rejects cursors
  from other accounts and tenants.
  [Message data export](../services/communication-service.md#message-data-export)

- Profile, Job, Matching and Resume now hide SQLAlchemy bind parameters and handle
  persistence exceptions at the HTTP and service startup boundaries. Synthetic
  failure checks cover a normal authenticated API request and a failed migration
  at startup in each service. The requests return a correlated `503` and the
  response and service logs omit SQL statements, parameters and driver details.
  Each of these services uses one persistence engine factory for requests and
  migrations. Service CI rejects direct SQLAlchemy engine construction in
  production code outside that factory. Tests verify that bound values stay
  out of SQLAlchemy logs even when engine logging is enabled.
  The persistence finding remains open pending coverage of other process
  entry points and verification in the target environment, including traces and
  collected logs.

- The full synthetic V1 journey passed locally against the pinned service APIs and in the [workspace V1 journey job](https://github.com/FievezRomain/careeros-workspace/actions/runs/46269807134/job/141367938408). It uses a local signing issuer, isolated databases and simulated providers. The deployment identity and privacy operations require separate evidence.
- The pinned workspace [business-rule traceability job](https://github.com/FievezRomain/careeros-workspace/actions/runs/46269807134/job/141367938200) passed, including n8n application follow-up and Telegram orchestration. The local canonical coverage gate passed with 86 of 97 active rules referenced and 11 historical gaps.
- Focused local Python tests passed for Identity (12), Profile (18), Matching (11) and AI Gateway (19). The Web OIDC suite passed 8 tests and the Keycloak configuration suite passed 4 tests.
- The `test:application-approvals`, `test:application-tracking`, `test:message-delivery`, `test:notification-channel`, `test:analytics-ingestion` and `test:analytics-funnel` acceptance commands passed locally.

### Secret-scan evidence

| Repository | Successful scan |
| --- | --- |
| Workspace | [V1-044 integration PR](https://github.com/FievezRomain/careeros-workspace/actions/runs/46269807147) |
| Acceptance | [Pinned revision](https://github.com/FievezRomain/careeros-acceptance-tests/actions/runs/46269772957) |
| Web | [Pinned revision](https://github.com/FievezRomain/careeros-web/actions/runs/46263594720) |
| Automation | [Pinned revision](https://github.com/FievezRomain/careeros-automation/actions/runs/46250823058) |
| Infrastructure | [Pinned revision](https://github.com/FievezRomain/careeros-infrastructure/actions/runs/45054658846) |
| Identity | [Pinned revision](https://github.com/FievezRomain/careeros-identity-service/actions/runs/45072793180) |
| Profile | [Pinned revision](https://github.com/FievezRomain/careeros-profile-service/actions/runs/45434098650) |
| Job | [Pinned revision](https://github.com/FievezRomain/careeros-job-service/actions/runs/45895542794) |
| Matching | [Pinned revision](https://github.com/FievezRomain/careeros-matching-service/actions/runs/46175187315) |
| Resume | [Pinned revision](https://github.com/FievezRomain/careeros-resume-service/actions/runs/46149890642) |
| ATS | [Pinned revision](https://github.com/FievezRomain/careeros-ats-service/actions/runs/46175219451) |
| Application | [Pinned revision](https://github.com/FievezRomain/careeros-application-service/actions/runs/46242615170) |
| Communication | [Pinned revision](https://github.com/FievezRomain/careeros-communication-service/actions/runs/46251000121) |
| Analytics | [Pinned revision](https://github.com/FievezRomain/careeros-analytics-service/actions/runs/46258026928) |
| AI Gateway | [Pinned revision](https://github.com/FievezRomain/careeros-ai-gateway/actions/runs/45895388750) |
