# EdgeX Foundry v4 Infrastructure Architecture

Architecture documentation for deploying and operating an EdgeX Foundry v4 fleet across dual-homed industrial IoT gateways.

## Repositories

| Repository | Role | GitHub |
| :--- | :--- | :--- |
| **edgex-infra-architecture** | Architecture guides & ADRs (this hub) | https://github.com/rbatistacardoso/edgex-infra-architecture |
| **edgex-platform** | Custom connectors (`device-ethernetip`, `device-ascii-stream`), `edgex-config-sync`, profiles, and simulators | https://github.com/rbatistacardoso/edgex-platform |
| **edgex-fleet-config** | Production `compose.yaml`, rollout rings, Ansible playbooks, and site device configs | https://github.com/rbatistacardoso/edgex-fleet-config |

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

    subgraph Registry["Container Registry"]
        CustomImg["device-myproto:1.2.0<br/>edgex-config-sync:1.2.0"]
        UpstreamImg["Official EdgeX v4 Images<br/>Local Postgres / Mosquitto"]
    end

    subgraph Fleet["edgex-fleet-config (Deployment)"]
        ProdCompose["compose.yaml (Single Prod Topology)"]
        Rings["group_vars/ (canary, wave1, wave2)"]
        Sites["sites/<plant>/<area>/<ipc>/devices.yaml"]
        Ansible["Ansible Playbooks"]
    end

    subgraph Plant["Dual-Homed IoT Gateways (Docker Engine)"]
        Canary["lab-canary Gateway"]
        ProdIPCs["Wave 1 & Wave 2 Gateways"]
    end

    subgraph External["External Destinations"]
        MQTT["External MQTT Broker"]
        Timescale["External PostgreSQL / TimescaleDB"]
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
    Canary --> MQTT
    Canary --> Timescale
    ProdIPCs --> MQTT
    ProdIPCs --> Timescale
```

---

## Documentation Map

### Architecture Guides

| Document | Focus |
| :--- | :--- |
| [01 — Repository Structure](docs/01-repository-structure.md) | The 2-repo split (`edgex-platform` vs. `edgex-fleet-config`), directory layouts, and strict ownership boundaries. |
| [02 — Dev-to-Deploy Lifecycle](docs/02-dev-to-deploy-lifecycle.md) | How developers test custom device services locally alongside official EdgeX containers and promote releases to production. |
| [03 — Fleet Deployment](docs/03-fleet-deployment.md) | Docker Compose + Ansible rollout rings for dual-homed IoT gateways (no DMZ), anti-snowflake rules, health gates, and fallbacks. |
| [04 — Config & Metadata Reconciliation](docs/04-config-reconciliation.md) | Why local PostgreSQL cannot be wiped in production and how `edgex-config-sync` idempotently reconciles profiles and devices. |
| [05 — Data Flow & Exports](docs/05-data-flow-and-mqtt.md) | Dual-homed data flow to external MQTT and PostgreSQL/TimescaleDB, hierarchical MQTT topics, local Store-and-Forward, and disk limits. |
| [06 — Security Model](docs/06-security-model.md) | Pragmatic `no-secty` + dual-homed host isolation + CI-enforced localhost binding + outbound TLS/mTLS, and OpenBao upgrade triggers. |

### Architecture Decision Records (ADRs)

See the [ADR Index](docs/adr/README.md) for concise records of key decisions and rejected alternatives:

- [ADR-001: Two-Repository Split](docs/adr/ADR-001-two-repo-split.md)
- [ADR-002: Docker Compose and Ansible for Fleet Deployment](docs/adr/ADR-002-compose-and-ansible.md)
- [ADR-003: Metadata Reconciliation via `edgex-config-sync`](docs/adr/ADR-003-config-sync-container.md)
- [ADR-004: Pragmatic `no-secty` Default with Explicit OpenBao Upgrade Triggers](docs/adr/ADR-004-pragmatic-security-default.md)
