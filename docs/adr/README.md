# Architecture Decision Records (ADRs)

Concise records of the key architectural decisions made for the EdgeX Foundry v4 infrastructure, the alternatives evaluated, and the trade-offs accepted.

| ID | Title | Status | Summary |
| :--- | :--- | :--- | :--- |
| [ADR-001](ADR-001-two-repo-split.md) | Two-Repository Split | Accepted | Separate `edgex-platform` (dev/images) and `edgex-fleet-config` (deploy/sites) bridged strictly by SemVer image tags. |
| [ADR-002](ADR-002-compose-and-ansible.md) | Docker Compose and Ansible for Fleet Deployment | Accepted | Deploy with Docker Compose + Ansible push (`ansible-pull` fallback), rollout rings in `group_vars`, and health gates. |
| [ADR-003](ADR-003-config-sync-container.md) | Metadata Reconciliation via `edgex-config-sync` | Accepted | One-shot container with baked profiles reconciling `core-metadata` via REST API while keeping upstream `device-modbus` untouched. |
| [ADR-004](ADR-004-pragmatic-security-default.md) | Pragmatic `no-secty` Default with OpenBao Triggers | Accepted | Default to `no-secty` with CI-enforced `127.0.0.1` port binding and outbound mTLS, with explicit triggers to enable OpenBao. |
