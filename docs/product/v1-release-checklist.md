# CareerOS V1 release checklist

**Status: publication blocked.** The reviewed security gate remains open. The
checklist tracks the remaining work needed before publishing `v1.0.0`.
Individual story issues track their deliveries. The publication work is tracked
in [V1-047](https://github.com/FievezRomain/careeros-workspace/issues/55).
[V1 success criteria](../product/v1-development-plan.md#v1-success-criteria) · [Security review](../quality/v1-security-review.md)

| Check | Evidence or remaining work |
| --- | --- |
| Synthetic journey, validation and authorization | The pinned `v1-journey` job exercises the service APIs, PDF and DOCX, ATS, approvals, isolation and private funnel. Rerun CI on the exact release commit. [V1-044](https://github.com/FievezRomain/careeros-workspace/pull/121) |
| Business rules and consequential actions | The canonical coverage gate reports 90 of 101 rules referenced and 11 historical gaps. Approval, replay and notification tests run in Workspace CI. [Business rules](../business-rules/catalog.md) |
| Contracts, documentation and secret scans | Verify the Workspace jobs and the checks for all pinned repository revisions on the release commit. Scan results apply to the checked source revision. [Workspace checks](../../.github/workflows) |
| Identity and tenant grants | Verify the issuer, actual browser and automation scopes, cross-tenant denial, TLS and administration restrictions on the release environment. The local Keycloak smoke exercises development grants. [Security review](../quality/v1-security-review.md#release-findings) |
| Account export and deletion | See [account privacy work](#account-privacy-work) for released building blocks and the open export and deletion work. [Security review](../quality/v1-security-review.md#release-findings) |
| Persistence failure redaction | Verify sensitive values stay out of logs, traces and responses when persistence fails. [Security review](../quality/v1-security-review.md#release-findings) |
| Backup and restore | The single-node rehearsal recovered the four volumes and verified ownership, artifact integrity, Keycloak and RabbitMQ. Rehearse on the planned release topology as part of deployment readiness. [V1-046 CI](https://github.com/FievezRomain/careeros-infrastructure/actions/runs/46278422782/job/141394860835) |
| Limits and delivery budget | Review all release PRs against the delivery policy and include the changelog and limitations in the release notes. [Delivery policy](../product/v1-development-plan.md#delivery-model) |

## Account privacy work

- [x] Expose owned Profile facts, snapshots and search history (`BR-PRO-011`).
- [x] Expose owned CV history, approvals and authenticated artifact downloads (`BR-RES-011`).
- [x] Expose retained application approval receipts alongside drafts and status history (`BR-APP-012`).
- [x] Expose owned message versions and their approval and delivery receipts (`BR-COM-019`).
- [ ] Inventory the remaining account data and complete the authenticated archive across services (`BR-ACC-003`).
- [ ] Implement account-wide deletion with explicit confirmation, documented retention and executable verification (`BR-ACC-004`).

## Publish after approval

1. Confirm the release criteria on the merged Workspace commit, verify its
   submodule pins and record the evidence for each closed security finding.
2. Finalize the date and version in [CHANGELOG.md](../../CHANGELOG.md), then
   create the annotated Workspace tag `v1.0.0` on that exact merged commit.
   The submodule pins identify the independently versioned component sources.
3. Verify the tag and its source manifest, push that tag, and publish the
   matching release notes with the changelog and limitations.

## Known limitations

- ATS results are CareerOS diagnostics based on the selected offer and CV.
  Employers may use private screening rules and additional application questions.
- A submitted application is explicitly recorded from an action taken by the
  owner. Approved follow-ups use the supported in-app channel.
- Open-web discovery may retain unresolved links. Those results need verified
  full text before generating an offer-specific resume.
- Analytics presents owned recorded events. Unavailable sources remain
  unavailable until their lifecycle evidence exists.
- The local setup uses synthetic users and provider fixtures for external
  scenarios. Deployment retention, delivery credentials and recovery are
  verified on the target environment. [Local runbook](https://github.com/FievezRomain/careeros-infrastructure/blob/main/docs/local-v1.md)
