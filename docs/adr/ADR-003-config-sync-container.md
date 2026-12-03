# ADR-003: Metadata Reconciliation via `edgex-config-sync`

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

In EdgeX v4, `core-metadata` persists device profiles and devices in the gateway's **local PostgreSQL** instance, and outbound exporters (`app-mqtt-export` and the external TimescaleDB exporter) store their Store-and-Forward retry queues in the same local PostgreSQL database. Static YAML files are only used to seed an empty database, and wiping local PostgreSQL in production destroys unsent buffered telemetry.

## Decision

Introduce **`edgex-config-sync`**, a versioned one-shot container built in `edgex-platform`:

- Reusable `profiles/` are baked into the `edgex-config-sync:<ver>` image.
- Per-IPC `devices.yaml` is bind-mounted from `edgex-fleet-config`.
- Official upstream `edgexfoundry/device-modbus` runs completely unmodified with file provisioning disabled (`DEVICE_PROFILESDIR=""`, `DEVICE_DEVICESDIR=""`).
- On deploy, `edgex-config-sync` waits for `core-metadata` and target device services (`device-modbus`) to be healthy and registered, uploads profiles (`PUT`/`POST /api/v3/deviceprofile/uploadfile`), reconciles `devices.yaml` against devices labeled `managed-by=fleet` (`POST`/`PATCH`/`DELETE`), and exits non-zero on any unresolvable error.

## Alternatives Considered

1. **Wiping PostgreSQL on config changes:** Rejected—destroys buffered Store-and-Forward telemetry and `core-keeper` state.
2. **Forking/rebuilding `device-modbus` to embed profiles:** Rejected—turns every upstream EdgeX release into a merge and rebuild burden, and still does not solve updating existing devices in PostgreSQL.
3. **Host-side shell scripts + Ansible copying `profiles/` across repos:** Rejected—creates fragile cross-repo file coupling and environment drift on IPC hosts.

## Consequences

- **Positive:** Upstream EdgeX images remain untouched; a single image tag pins sync code and profile catalog; `device-modbus` picks up API changes dynamically via Core Metadata message bus events without restarts; failures abort Ansible rollouts cleanly.
- **Negative / Mitigations:** Requires maintaining the small reconciler tool and respecting EdgeX constraints (device renames break history; `StrictDeviceProfileChanges` can reject destructive profile edits while devices are attached).
