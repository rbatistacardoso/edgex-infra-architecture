# 02 — Dev-to-Deploy Lifecycle

A common onboarding question is:

> *"If `edgex-platform` only contains my custom device service (and not the MQTT message bus, PostgreSQL, or `core-metadata`), how do developers test it locally, and how does it get deployed together with all the other EdgeX services?"*

The answer is that **all standard EdgeX microservices are consumed as pre-built official Docker images** in both local development and production—only the *source* of your custom images changes from a local `docker build` to a versioned registry pull.

---

## End-to-End Flow

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Plat as edgex-platform
    participant Reg as Container Registry
    actor OT as OT / Deploy Engineer
    participant Fleet as edgex-fleet-config
    participant IPC as Plant IPC (Canary / Prod)

    Dev->>Plat: Edit device-myproto + profiles/
    Dev->>Plat: docker compose -f compose.dev.yaml up --build
    Note over Plat: Runs local build alongside<br/>official EdgeX v4 images
    Dev->>Plat: Tag release v1.2.0
    Plat->>Reg: CI builds & pushes device-myproto:1.2.0<br/>and edgex-config-sync:1.2.0

    OT->>Fleet: Bump tag in group_vars/canary.yml
    OT->>Fleet: Run Ansible deploy (--limit canary)
    Fleet->>IPC: Copy compose.yaml + devices.yaml
    IPC->>Reg: Pull official EdgeX 4.0 + custom 1.2.0 images
    IPC->>IPC: docker compose up -d + edgex-config-sync
    Note over OT,Fleet: After canary verification, promote<br/>1.2.0 to wave1.yml and wave2.yml
```

---

## Stage 1: Local Development & Testing (`edgex-platform`)

In `edgex-platform`, `compose.dev.yaml` wires together:
1. **Official pre-built images** pulled from upstream (`postgres`, `eclipse-mosquitto`, `edgexfoundry/core-keeper`, `edgexfoundry/core-metadata`, `edgexfoundry/core-data`, etc.).
2. **Your custom service(s)** built directly from the local working directory (`build: ./device-services/device-myproto`).
3. **Optional simulators** (e.g., a Modbus TCP simulator) so developers can test end-to-end telemetry without physical PLC/meter hardware.

### Illustrative `compose.dev.yaml`

```yaml
services:
  postgres:
    image: postgres:16-alpine
  mqtt-broker:
    image: eclipse-mosquitto:2
  core-keeper:
    image: edgexfoundry/core-keeper:4.0.0
  core-metadata:
    image: edgexfoundry/core-metadata:4.0.0
    depends_on: [postgres, core-keeper]
  core-data:
    image: edgexfoundry/core-data:4.0.0
    depends_on: [postgres, mqtt-broker, core-keeper]

  device-myproto:
    build: ./device-services/device-myproto
    depends_on:
      - core-metadata
      - mqtt-broker

  config-sync:
    build: ./config-sync
    depends_on:
      - core-metadata
      - device-myproto
```

A developer runs a single command to spin up a complete, realistic EdgeX environment locally:

```bash
docker compose -f compose.dev.yaml up --build
```

---

## Stage 2: Release & Registry Handoff

Once the custom service and any new device profiles are tested and merged in `edgex-platform`:

1. A maintainer tags a SemVer release (e.g., `v1.2.0`).
2. CI builds **only your custom images** and pushes them to your container registry:
   - `registry.local/edgex/device-myproto:1.2.0`
   - `registry.local/edgex/edgex-config-sync:1.2.0` (which bundles the updated `profiles/` directory)
3. **Nothing is deployed.** `edgex-platform` CI never connects to any plant IPC.

---

## Stage 3: Production Assembly & Staged Promotion (`edgex-fleet-config`)

`edgex-fleet-config/compose.yaml` defines the complete production IoT gateway stack—combining all official EdgeX v4 images (local `postgres` for metadata and Store-and-Forward, `eclipse-mosquitto`, `core-keeper`, `core-metadata`, `core-data`, `device-modbus`, `app-mqtt-export`, etc.) with your custom images (such as custom device services, `edgex-config-sync`, and any TimescaleDB export service), parameterized by rollout-ring variables.

### Illustrative `group_vars/canary.yml`

```yaml
edgex_version: "4.0.0"
device_myproto_version: "1.2.0"
config_sync_version: "1.2.0"
```

### Promotion Workflow

1. **Canary:** Bump `device_myproto_version` / `config_sync_version` in `group_vars/canary.yml` and run Ansible targeting `lab-canary` (which runs the **exact same** `compose.yaml` and security mode as production).
2. **Verify:** Confirm `edgex-config-sync` exits `0`, devices register in `core-metadata`, and readings reach both the external MQTT broker and the external PostgreSQL / TimescaleDB database.
3. **Wave Rollout:** Open a PR promoting the exact same verified tags to `group_vars/wave1.yml`, deploy with health gates, and finally promote to `group_vars/wave2.yml`.

---

## Handling Upstream EdgeX Upgrades

Because `compose.dev.yaml` (in `edgex-platform`) and `compose.yaml` (in `edgex-fleet-config`) are maintained separately, upstream EdgeX version bumps (e.g., `4.0.0` → `4.1.0`) may rename environment variables or configuration keys. To prevent surprises:

- Upgrade `edgex_version` first in `group_vars/canary.yml` and validate on `lab-canary` running the real production `compose.yaml`.
- Keep `compose.dev.yaml` aligned whenever `edgex_version` is bumped for the fleet.
