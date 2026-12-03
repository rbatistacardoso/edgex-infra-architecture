# EdgeX Foundry v4 Infrastructure Architecture

Architecture documentation for deploying and operating an EdgeX Foundry v4 fleet across industrial Linux IPCs.

## Core Architectural Principles

1. **Radical Simplicity**
   - No Kubernetes (`k3s`), no extra orchestration control planes, and no unnecessary repositories.
   - Standard Linux hosts running Docker Engine + Docker Compose, orchestrated by Ansible.
   - Upstream EdgeX images run unmodified; custom code is limited to services and metadata reconciliation.
2. **Strict Separation of Development and Deployment**
   - Application/device-service code and device hardware models live in `edgex-platform`.
   - Production topology, rollout rings, and physical site/IPC configurations live in `edgex-fleet-config`.
   - **Immutable, SemVer-tagged container images** are the sole bridge between repositories. Merging code never triggers a plant deployment.

---

## High-Level Architecture: Factory vs. Assembly Line

Think of the two repositories as a **factory** and an **assembly line**:

- **`edgex-platform` (The Factory):** Builds and tests *only* your custom services and the `edgex-config-sync` image (with reusable device profiles baked inside). Standard EdgeX services (PostgreSQL, Mosquitto, `core-metadata`, `core-data`, `device-modbus`) are never stored as source code here; they are pulled as pre-built official images during local testing.
- **`edgex-fleet-config` (The Assembly Line):** Combines official EdgeX v4 images with your pinned custom images, binds each IPC's physical `devices.yaml`, and deploys to plant IPCs in controlled rollout rings via Ansible.

```mermaid
flowchart LR
    subgraph Platform["edgex-platform (Development)"]
        Code["Custom Device / App Services"]
        Profiles["Reusable Device Profiles"]
        Sync["edgex-config-sync"]
        DevCompose["compose.dev.yaml (Local Test)"]
    end

    subgraph Registry["Container Registry (OT DMZ Mirror)"]
        CustomImg["device-myproto:1.2.0<br/>edgex-config-sync:1.2.0"]
        UpstreamImg["Official EdgeX v4 Images<br/>Postgres / Mosquitto"]
    end

    subgraph Fleet["edgex-fleet-config (Deployment)"]
        ProdCompose["compose.yaml (Single Prod Topology)"]
        Rings["group_vars/ (canary, wave1, wave2)"]
        Sites["sites/<plant>/<area>/<ipc>/devices.yaml"]
        Ansible["Ansible Playbooks"]
    end

    subgraph Plant["Plant Linux IPCs (Docker Engine)"]
        Canary["lab-canary IPC"]
        ProdIPCs["Wave 1 & Wave 2 IPCs"]
    end

    Code --> CustomImg
    Profiles --> Sync
    Sync --> CustomImg
    CustomImg --> ProdCompose
    UpstreamImg --> ProdCompose
    Rings --> Ansible
    Sites --> Ansible
    ProdCompose --> Ansible
    Ansible -->|"serial: 1 + health gate"| Canary
    Ansible -->|"promoted tags"| ProdIPCs
```

---

## Documentation Map

### Architecture Guides

| Document | Focus |
| :--- | :--- |
| [01 — Repository Structure](docs/01-repository-structure.md) | The 2-repo split (`edgex-platform` vs. `edgex-fleet-config`), directory layouts, and strict ownership boundaries. |
| [02 — Dev-to-Deploy Lifecycle](docs/02-dev-to-deploy-lifecycle.md) | How developers test custom device services locally alongside official EdgeX containers and promote releases to production. |
| [03 — Fleet Deployment](docs/03-fleet-deployment.md) | Docker Compose + Ansible rollout rings, anti-snowflake rules, health gates, OT registry mirrors, and `ansible-pull` fallback. |
| [04 — Config & Metadata Reconciliation](docs/04-config-reconciliation.md) | Why PostgreSQL cannot be wiped in production and how `edgex-config-sync` idempotently reconciles profiles and devices. |
| [05 — Data Flow & MQTT Resilience](docs/05-data-flow-and-mqtt.md) | Hierarchical MQTT topic namespacing, Store-and-Forward buffering in PostgreSQL, and disk-protection limits. |
| [06 — Security Model](docs/06-security-model.md) | Pragmatic `no-secty` + CI-enforced localhost binding + outbound mTLS default, and explicit triggers for full OpenBao secure mode. |

### Architecture Decision Records (ADRs)

See the [ADR Index](docs/adr/README.md) for concise records of key decisions and rejected alternatives:

- [ADR-001: Two-Repository Split](docs/adr/ADR-001-two-repo-split.md)
- [ADR-002: Docker Compose and Ansible for Fleet Deployment](docs/adr/ADR-002-compose-and-ansible.md)
- [ADR-003: Metadata Reconciliation via `edgex-config-sync`](docs/adr/ADR-003-config-sync-container.md)
- [ADR-004: Pragmatic `no-secty` Default with Explicit OpenBao Upgrade Triggers](docs/adr/ADR-004-pragmatic-security-default.md)
