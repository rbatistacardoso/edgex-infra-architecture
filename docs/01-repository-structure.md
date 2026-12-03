# 01 — Repository Structure

The infrastructure uses a **2-repository split** separating software/hardware-model development from physical fleet deployment.

---

## Overview of the Two Repositories

| Repository | Purpose | Primary Owners | Outputs / Effects |
| :--- | :--- | :--- | :--- |
| **`edgex-platform`** | Software & reusable hardware catalog | Software / Platform Engineers | SemVer-tagged container images (`device-*`, `app-*`, `edgex-config-sync`) |
| **`edgex-fleet-config`** | Declarative fleet topology & site config | OT / Deployment Engineers | Rolled-out Docker Compose stacks on plant Linux IPCs |

> **Critical Rule:** Neither repository contains the source code of standard EdgeX microservices (`core-metadata`, `core-data`, `core-keeper`, `device-modbus`, `app-mqtt-export`, PostgreSQL, or Mosquitto). Standard EdgeX components are always consumed as **pre-built official container images**.

---

## Repository 1: `edgex-platform` (Development & Catalog)

Contains **only** code and definitions authored by your team, plus a local development compose file for testing.

```text
edgex-platform/
├── device-services/
│   └── device-myproto/              # Custom device service source + Dockerfile
├── app-services/                    # Custom app/export services (e.g., TimescaleDB exporter)
├── config-sync/
│   ├── Dockerfile                   # Packages sync script + reusable profiles/
│   ├── sync.py (or Go binary)       # Idempotent core-metadata reconciler
│   └── profiles/                    # Reusable device models (e.g., siemens-pac3200.yaml)
├── simulators/                      # (Optional) protocol simulators for local dev/CI
└── compose.dev.yaml                 # Local dev stack pulling official EdgeX v4 images
```

### Key Design Decisions in `edgex-platform`

1. **Profiles live with code and ship inside an image:** Reusable device profiles (`profiles/*.yaml`) are hardware model definitions, not per-site configuration. Baking `profiles/` into the versioned `edgex-config-sync:<ver>` container image ensures a single immutable tag pins both the reconciliation logic and the exact profile catalog.
2. **Untouched upstream `device-modbus`:** Rather than forking or rebuilding `edgexfoundry/device-modbus` to embed profiles, the upstream image runs unmodified and profiles are delivered via `edgex-config-sync` over the `core-metadata` REST API.
3. **Dev-only compose file:** `compose.dev.yaml` exists solely for local development and simulator testing. It does not define production topology.

---

## Repository 2: `edgex-fleet-config` (Deployment & Site State)

Contains **no application code**—only the single production topology, Ansible automation, rollout-ring version pins, and per-IPC physical identity.

```text
edgex-fleet-config/
├── compose.yaml                     # Single production EdgeX v4 stack template
├── ansible/
│   ├── inventory.ini                # Hosts grouped into rollout rings (canary, wave1, wave2)
│   └── playbooks/
│       └── deploy.yml               # Renders config, deploys compose, runs health gates
├── group_vars/
│   ├── all.yml                      # Shared defaults (MQTT broker, external TimescaleDB, retention limits)
│   ├── canary.yml                   # Pinned image tags for lab-canary
│   ├── wave1.yml                    # Pinned image tags for wave 1 IPCs
│   └── wave2.yml                    # Pinned image tags for wave 2 IPCs
└── sites/
    ├── lab-canary/
    │   ├── host_vars.yml            # Site/area/IPC identifiers & MQTT topic prefix
    │   └── devices.yaml             # Lab device IPs, UnitIDs, autoEvents
    └── plant-a/
        ├── area-packaging/
        │   ├── ipc-01/
        │   │   ├── host_vars.yml
        │   │   └── devices.yaml
        │   └── ipc-02/
        │       ├── host_vars.yml
        │       └── devices.yaml
        └── area-utilities/
            └── ipc-01/
                ├── host_vars.yml
                └── devices.yaml
```

---

## Ownership & Boundary Rules

To prevent drift and hidden coupling between the two repositories, enforce these four architectural boundaries:

1. **Single Production `compose.yaml`:** Production topology lives *only* in `edgex-fleet-config/compose.yaml`. Never maintain a second `base/` compose template inside `edgex-platform`—two base templates inevitably drift.
2. **Tag-Only References:** `edgex-fleet-config` may only reference **versioned container image tags** (e.g., `edgex-config-sync:1.2.0`), never file paths or Git submodules pointing into `edgex-platform`.
3. **No Cross-Repo Raw File Copying:** Ansible never copies `profiles/` directly out of `edgex-platform`. Profiles travel strictly inside the versioned `edgex-config-sync` image.
4. **No Per-IPC Version Drift:** Image versions are pinned per rollout ring in `group_vars/<ring>.yml`, not in per-IPC `versions.env` or `compose.override.yaml` files. Per-IPC overrides are disallowed except as explicitly documented temporary exceptions.

---

## Why 2 Repositories (Instead of 1 or 3+)

- **Over a 1-repo monorepo:** A 2-repo split provides native Git RBAC (OT/field engineers can update `devices.yaml` via PR without write access to Go/Python service code), keeps `edgex-fleet-config`'s `git log` as a clean audit trail of production changes, and scales cleanly if one platform supports multiple plants or customers.
- **Over 3+ repositories:** Splitting `device-services`, `profiles`, `app-services`, and `ansible` into separate repositories introduces unnecessary cross-repo version matrices and release coordination overhead without meaningful safety gains.
