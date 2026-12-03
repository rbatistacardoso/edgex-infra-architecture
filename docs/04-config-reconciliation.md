# 04 — Config & Metadata Reconciliation

Managing EdgeX device profiles and device definitions in production requires accounting for how EdgeX v4 persists state.

---

## The EdgeX v4 Persistence Constraint

In EdgeX v4:
1. **`core-metadata` stores profiles and devices in the gateway's local PostgreSQL instance.** Static YAML files (`profiles/` and `devices.yaml`) are only read as initial seed data when the database is empty. Subsequent edits to YAML files on disk are ignored on container restart.
2. **Wiping local PostgreSQL is strictly forbidden in production.** In EdgeX v4, `core-keeper` configuration state and the **Store-and-Forward retry queues** for outbound exporters (`app-mqtt-export` and the external TimescaleDB exporter) live in local PostgreSQL. Running a DB reset (`make reset` style) on a plant gateway destroys unsent buffered telemetry. (Note: this local PostgreSQL is strictly for EdgeX internal state/buffering and is separate from the external central PostgreSQL / TimescaleDB database.)

Therefore, **local PostgreSQL is the runtime source of truth**, and every deployment must idempotently reconcile Git state into `core-metadata` via its REST API.

---

## The `edgex-config-sync` Pattern

Instead of maintaining fragile host-side shell scripts or forking upstream device services:

- **`edgex-config-sync`** is a tiny, one-shot container built and versioned in `edgex-platform` (alongside the services and profiles it describes).
- **Profiles are baked into the image:** `edgex-config-sync:<ver>` contains the immutable `profiles/*.yaml` catalog for that platform release.
- **Devices are bind-mounted:** `edgex-fleet-config` mounts the IPC's `sites/<plant>/<area>/<ipc>/devices.yaml` read-only into `edgex-config-sync`.
- **Upstream `device-modbus` stays untouched:** File-based provisioning is explicitly disabled via environment variables (`DEVICE_PROFILESDIR=""`, `DEVICE_DEVICESDIR=""`) so `device-modbus` never competes with the reconciler.

---

## Startup Order & Reconciliation Sequence

Because `core-metadata` rejects any device registration whose `serviceName` (e.g., `device-modbus`) is not yet registered, startup order matters:

```mermaid
sequenceDiagram
    participant Compose as Docker Compose
    participant Meta as core-metadata
    participant Modbus as device-modbus (upstream)
    participant Sync as edgex-config-sync (one-shot)

    Compose->>Meta: Start (wait until healthy)
    Compose->>Modbus: Start (DEVICE_PROFILESDIR="", DEVICE_DEVICESDIR="")
    Modbus->>Meta: Register device service "device-modbus"
    Compose->>Sync: Start (depends_on Meta & Modbus healthy)
    Sync->>Meta: 1. PUT /api/v3/deviceprofile/uploadfile (fallback POST on 404)
    Sync->>Meta: 2. Wait/verify target device services are registered
    Sync->>Meta: 3. GET devices labeled managed-by=fleet
    Sync->>Meta: 4. POST / PATCH / DELETE diff against devices.yaml
    Meta-->>Modbus: System events on message bus (add/update/delete)
    Note over Modbus: Picks up new/updated devices dynamically without restart
    Sync-->>Compose: Exit 0 on full sync (non-zero on unresolvable drift)
```

### Step-by-Step Reconciliation Rules

1. **Upload Profiles First:** Only requires `core-metadata` to be healthy. For each YAML in the baked `/profiles` directory, call `PUT /api/v3/deviceprofile/uploadfile`, falling back to `POST` if the profile does not yet exist (`404`).
2. **Wait for Device Services:** Use `depends_on: condition: service_healthy` plus a short API retry loop confirming `device-modbus` (and any custom `device-*` services) appear in `core-metadata`.
3. **Reconcile Devices:** Compare devices in `devices.yaml` against devices in `core-metadata` filtered by the label `managed-by=fleet`, issuing `POST` (new), `PATCH` (modified IPs, UnitIDs, `autoEvents`), or `DELETE` (removed from Git).
4. **Dynamic Pickup:** Since EdgeX v3+, `core-metadata` publishes system events onto the EdgeX message bus when profiles/devices change. `device-modbus` subscribes to these events and starts/updates `AutoEvents` immediately without needing a container restart.

---

## Edge Cases & Operational Invariants

- **Safe Deletes via Labels:** Always attach `managed-by=fleet` to devices created by `edgex-config-sync`. The reconciler must **never** delete devices lacking this label, protecting any manually registered diagnostic or temporary devices.
- **Device Renames Break History:** In EdgeX, renaming a device in `devices.yaml` resolves as a `DELETE` of the old name plus a `POST` of the new name, which disconnects historical readings under the old device name. Treat device names as stable identifiers.
- **`StrictDeviceProfileChanges`:** EdgeX `core-metadata` may reject destructive profile modifications (e.g., removing a `deviceResource`) if active devices still reference that profile. `edgex-config-sync` must surface this error clearly.
- **Fail Loudly for Ansible's Health Gate:** If any profile upload or device reconciliation call fails (or unresolvable drift remains), `edgex-config-sync` **must exit non-zero**. Ansible checks this exit code so a broken metadata sync immediately halts the rollout ring.
