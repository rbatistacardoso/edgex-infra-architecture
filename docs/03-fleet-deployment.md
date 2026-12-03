# 03 — Fleet Deployment

Fleet deployment prioritizes **predictable OT operations** and **minimal infrastructure dependencies**: every IPC runs Linux + Docker Engine + Docker Compose, orchestrated by **Ansible**.

---

## Runtime Stack on Each IPC

Each industrial PC runs a single self-contained Docker Compose project under `/opt/edgex/`:

- Linux OS + Docker Engine + Docker Compose v2
- `compose.yaml` (rendered from `edgex-fleet-config/compose.yaml`)
- `devices.yaml` (bind-mounted from `edgex-fleet-config/sites/<plant>/<area>/<ipc>/devices.yaml`)
- `.env` / rendered config files (MQTT topic prefix, site/area/IPC labels, mTLS certs)

Kubernetes (`k3s`), Portainer, and Komodo are deliberately excluded: for 2–20 IPCs, they add cluster/agent control planes and upgrade overhead without solving an operational bottleneck.

---

## Rollout Rings (Anti-Snowflake Design)

Instead of giving every IPC its own `versions.env` and `compose.override.yaml` (which allows 20 IPCs to drift to 20 different software combinations), image versions are pinned at the **rollout ring** level using Ansible `group_vars`:

```text
canary  ──(verify)──▶  wave1  ──(verify)──▶  wave2
```

| Ring | Purpose | Version Source |
| :--- | :--- | :--- |
| **`canary`** | Non-production `lab-canary` IPC matching prod topology & security | `group_vars/canary.yml` |
| **`wave1`** | First production area / low-risk subset of IPCs | `group_vars/wave1.yml` |
| **`wave2`** | Remaining production plant areas | `group_vars/wave2.yml` |

### Rules for Per-IPC Configuration
- A site folder (`sites/<plant>/<area>/<ipc>/`) contains **only physical identity**: `devices.yaml` (IPs, UnitIDs, `autoEvents`) and minimal `host_vars.yml` (plant/area/IPC names for MQTT topics).
- Per-IPC version pins or `compose.override.yaml` files are **forbidden by default**. If a specific IPC temporarily requires a hardware workaround or pin, it must be tracked as a documented exception and removed after rollout.

---

## Deployment Mechanics & Health Gates

Ansible runs from an **OT DMZ jump host** using `community.docker.docker_compose_v2`:

1. **Controlled Concurrency:** Deploy with `serial: 1` (or small per-area batches via `--limit area-packaging`) during approved OT maintenance windows.
2. **Stage Files:** Copy the single `compose.yaml`, `devices.yaml`, rendered environment config, and Vault-decrypted mTLS certificates (`0600`) to `/opt/edgex/`.
3. **Apply Stack:** Run `docker compose up -d --remove-orphans`.
4. **Mandatory Health Gate:** Before Ansible advances to the next IPC, verify:
   - Core EdgeX containers report `healthy`.
   - The one-shot `edgex-config-sync` container completed with **exit code `0`** (proving profiles and devices reconciled cleanly).
   - `app-mqtt-export` is healthy and connected.

If any health gate fails, Ansible aborts immediately so faulty configurations or broken releases cannot propagate across the fleet.

---

## OT Network & Registry Realities

### 1. Container Image Distribution
Plant IPCs on OT VLANs often cannot reach public Docker Hub or GHCR directly:
- **Standard OT DMZ Setup:** Run a lightweight registry mirror/proxy in the OT DMZ so IPCs pull both official EdgeX images and custom `edgex-platform` images over an approved internal endpoint.
- **Air-Gapped Sites:** For sites with zero registry connectivity, add an Ansible pre-step that transfers compressed `docker save` tarballs and runs `docker load` on the IPC before `docker compose up -d`.

### 2. Firewall Transport Fallback (`ansible-pull`)
Push-based Ansible requires inbound SSH from the OT DMZ jump host into the OT VLAN. If plant network policy strictly forbids inbound SSH into OT VLANs:

- Switch transport to **`ansible-pull`** triggered by a `systemd` timer on each IPC, tracking explicit ring Git tags (`ring/canary`, `ring/wave1`, `ring/wave2`).
- **Why this is a transport swap, not a new architecture:** You keep the exact same Ansible playbooks, `group_vars` rings, `compose.yaml`, and health gates—only the execution direction changes (still gated by ring tag promotion, never un-gated `main` branch auto-deploys).
