# ADR-001: Two-Repository Split (`edgex-platform` vs. `edgex-fleet-config`)

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

We need to separate software/hardware-model development (custom device services, custom app services, reusable device profiles) from physical OT fleet deployment (per-plant/area/IPC IP addresses, UnitIDs, rollout rings, and production topology) without introducing excessive repository sprawl.

## Decision

Adopt a **2-repository split**:

1. **`edgex-platform`**: Holds custom services, `edgex-config-sync` (with reusable `profiles/` baked into its image), optional simulators, and `compose.dev.yaml` for local testing. Publishes immutable SemVer-tagged container images.
2. **`edgex-fleet-config`**: Holds the single production `compose.yaml`, Ansible playbooks and inventory, rollout-ring `group_vars/` (`canary`, `wave1`, `wave2`), and per-IPC `devices.yaml` + `host_vars.yml`. References `edgex-platform` outputs solely by pinned image tags.

## Alternatives Considered

1. **Single Monorepo (`platform/` + `fleet/`):** Simpler for 1–3 person teams doing both dev and OT operations, because a new profile and site rollout land in one PR. Rejected in favor of the 2-repo split to provide hard Git RBAC between dev and OT engineers, a clean production-only Git audit history, and multi-plant isolation.
2. **3+ Repositories (e.g., separate repos for each service, profiles, and Ansible):** Rejected because it creates unnecessary cross-repo dependency matrices and violates the simplicity constraint.

## Consequences

- **Positive:** Clear permission boundary (OT engineers can PR `devices.yaml` without access to service code), clean production change log, and zero accidental coupling if `edgex-fleet-config` only consumes pinned image tags.
- **Negative / Mitigations:** Adding a new device profile requires releasing a new `edgex-config-sync` tag in `edgex-platform` before referencing it in `edgex-fleet-config`. Keeping `compose.yaml` exclusively in `edgex-fleet-config` prevents duplicate `base/` template drift.
