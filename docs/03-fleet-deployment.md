# 03 — Fleet Deployment

Fleet deployment prioritizes **predictable OT operations** and **minimal infrastructure dependencies**: every dual-homed IoT gateway (IPC) runs Linux + Docker Engine + Docker Compose, orchestrated by **Ansible**. There is **no separate DMZ network, jump host, or DMZ registry mirror**—the dual-homed host itself sits at the boundary between OT and IT.

---

## Dual-Homed IoT Gateway Topology

Each IoT gateway has two dedicated network interfaces:

| Interface | Connected Network | Traffic Permitted |
| :--- | :--- | :--- |
| **OT / Field NIC** | Plant / Machine VLAN | Modbus TCP and industrial field protocols to PLCs and meters only |
| **IT / Uplink NIC** | Corporate / Management Network | Ansible SSH, container registry pulls, outbound MQTT broker, outbound PostgreSQL / TimescaleDB |

On each gateway, EdgeX runs as a single self-contained Docker Compose project under `/opt/edgex/`:

- Linux OS + Docker Engine + Docker Compose v2
- `compose.yaml` (rendered from `edgex-fleet-config/compose.yaml`)
- `devices.yaml` (bind-mounted from `edgex-fleet-config/sites/<plant>/<area>/<ipc>/devices.yaml`)
- `.env` / rendered config files (MQTT topic prefix, external TimescaleDB connection settings, site/area/IPC labels, TLS/mTLS certs)

Kubernetes (`k3s`), Portainer, and Komodo are deliberately excluded: for 2–20 gateways, they add cluster/agent control planes and upgrade overhead without solving an operational bottleneck.

---

## Rollout Rings (Anti-Snowflake Design)

Instead of giving every gateway its own `versions.env` and `compose.override.yaml` (which allows 20 gateways to drift to 20 different software combinations), image versions are pinned at the **rollout ring** level using Ansible `group_vars`:

```text
canary  ──(verify)──▶  wave1  ──(verify)──▶  wave2
```

| Ring | Purpose | Version Source |
| :--- | :--- | :--- |
| **`canary`** | Non-production `lab-canary` gateway matching prod topology & security | `group_vars/canary.yml` |
| **`wave1`** | First production area / low-risk subset of gateways | `group_vars/wave1.yml` |
| **`wave2`** | Remaining production plant areas | `group_vars/wave2.yml` |

### Rules for Per-Gateway Configuration
- A site folder (`sites/<plant>/<area>/<ipc>/`) contains **only physical identity**: `devices.yaml` (IPs, UnitIDs, `autoEvents`) and minimal `host_vars.yml` (plant/area/IPC names for MQTT topics).
- Per-gateway version pins or `compose.override.yaml` files are **forbidden by default**. If a specific gateway temporarily requires a hardware workaround or pin, it must be tracked as a documented exception and removed after rollout.

---

## Deployment Mechanics & Health Gates

Ansible connects directly over each gateway's **IT/management interface** using `community.docker.docker_compose_v2`:

1. **Controlled Concurrency:** Deploy with `serial: 1` (or small per-area batches via `--limit area-packaging`) during approved OT maintenance windows.
2. **Stage Files:** Copy the single `compose.yaml`, `devices.yaml`, rendered environment config, and Vault-decrypted TLS/mTLS certificates and database credentials (`0600`) to `/opt/edgex/`.
3. **Apply Stack:** Run `docker compose up -d --remove-orphans`.
4. **Mandatory Health Gate:** Before Ansible advances to the next gateway, verify:
   - Core EdgeX containers and local PostgreSQL report `healthy`.
   - The one-shot `edgex-config-sync` container completed with **exit code `0`** (proving profiles and devices reconciled cleanly).
   - Outbound exporters (`app-mqtt-export` and the TimescaleDB exporter) are healthy.

If any health gate fails, Ansible aborts immediately so faulty configurations or broken releases cannot propagate across the fleet.

---

## Network & Registry Fallbacks

### 1. Container Image Distribution
- **Standard Dual-Homed Setup:** Gateways pull official EdgeX images and custom `edgex-platform` images directly from the container registry over their IT interface.
- **Air-Gapped / Restricted Sites (Fallback):** If a site has zero registry reachability on its IT interface, add an Ansible pre-step that transfers compressed `docker save` tarballs and runs `docker load` on the gateway before `docker compose up -d`.

### 2. SSH Transport Fallback (`ansible-pull`)
Push-based Ansible connects via SSH over the gateway's IT/management NIC. If security policy forbids inbound SSH to the IT interface:

- Switch transport to **`ansible-pull`** triggered by a `systemd` timer on each gateway, tracking explicit ring Git tags (`ring/canary`, `ring/wave1`, `ring/wave2`).
- **Why this is a transport swap, not a new architecture:** You keep the exact same Ansible playbooks, `group_vars` rings, `compose.yaml`, and health gates—only the execution direction changes (still gated by ring tag promotion, never un-gated `main` branch auto-deploys).
