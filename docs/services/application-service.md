# careeros-application-service

Application state machine, approvals and audit references.

Repository: https://github.com/FievezRomain/careeros-application-service

## V1 draft registry and lifecycle

The Application service creates and reads owned drafts through its versioned
API. Draft creation verifies the immutable opportunity version with the Job
API and records its opportunity group. Another active application in the same
group requires explicit confirmation. The key and draft are stored together
in the service-owned PostgreSQL database.

The domain defines guarded transitions and terminal states. The creation
endpoint accepts only a draft request. Manual history is covered by V1-036.

See the [Application API contract](../../contracts/openapi/application/v1/openapi.yaml)
and the [service configuration](https://github.com/FievezRomain/careeros-application-service/blob/main/docs/overview.md).

## V1 explicit package approval

The owner explicitly consents to the exact pinned offer and Resume PDF.
Application delegates the caller's credentials to the versioned Resume
review API and checks the PDF digest, approval and current eligibility.
The immutable receipt binds the actor, approval time, package,
profile snapshot and Resume approval time. A different PDF requires a
new receipt. Approval can advance a draft to ready for approval.
Submission requires an action-time check and confirmation.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.