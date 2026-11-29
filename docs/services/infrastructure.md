# careeros-infrastructure

Local development and deployment configuration without secrets.

Repository: https://github.com/FievezRomain/careeros-infrastructure

Infrastructure provides the Docker Compose stacks, local networks, ingress and
health checks. V1 recovery uses a coordinated cold snapshot of the
service-owned PostgreSQL data, the Keycloak database, the artifact store and
the message broker. The Infrastructure CI rehearses recovery into fresh
projects and verifies database ownership, artifact integrity, identity and
durable broker state. [V1 backup and restore runbook](https://github.com/FievezRomain/careeros-infrastructure/blob/main/docs/backup-restore.md)

The [local Compose setup](https://github.com/FievezRomain/careeros-infrastructure/blob/main/docs/local-v1.md) builds the services and Web app from their pinned Workspace sources and starts n8n alongside the existing development stacks.

## Shared rules

- Version all public contracts.
- Validate authorization and ownership at the boundary.
- Use fictitious examples only.
- Propagate correlation IDs while redacting sensitive payloads.
- Require explicit user approval for consequential external actions.
