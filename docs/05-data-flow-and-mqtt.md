# 05 — Data Flow & MQTT Resilience

Every IPC operates as an autonomous edge node capable of buffering telemetry locally during network disruptions and forwarding it cleanly into a shared central MQTT broker.

---

## Hierarchical MQTT Topic Structure

To avoid topic collisions when 2–20+ IPCs publish to a single central MQTT broker, all `app-mqtt-export` instances namespace topics by physical hierarchy:

```text
<plant>/<area>/<ipc>/<protocol>
```

**Example:**
```text
plant-a/area-packaging/ipc-01/modbus
plant-a/area-utilities/ipc-01/modbus
lab-canary/bench-01/ipc-01/modbus
```

Each IPC's `<plant>`, `<area>`, and `<ipc>` values are defined once in its `sites/<plant>/<area>/<ipc>/host_vars.yml` and injected into `app-mqtt-export` configuration during Ansible deployment.

---

## Store-and-Forward Resilience

OT-to-IT uplinks (plant VLANs to central broker) experience transient dropouts. Every production IPC must enable Store-and-Forward in `app-mqtt-export`:

```yaml
Writable:
  StoreAndForward:
    Enabled: true
    RetryInterval: "5m"
    MaxRetryCount: 10
```

*(Exact key names should match the pinned EdgeX v4 `app-mqtt-export` configuration schema.)*

### Architectural Implications

1. **PostgreSQL Dependency:** EdgeX v4 persists Store-and-Forward retry queues in PostgreSQL. This is why **wiping PostgreSQL during upgrades is forbidden** (see [04 — Config & Metadata Reconciliation](04-config-reconciliation.md)).
2. **Disk Protection Invariant (Mandatory):** Unbounded buffering during a multi-day broker outage or misconfigured export endpoint can fill the IPC root/data disk and crash Docker. Always configure both:
   - `MaxRetryCount` (so permanently undeliverable payloads are eventually evicted rather than retried forever), and
   - Storage/retention limits on PostgreSQL/Store-and-Forward plus host-level disk monitoring alerts.
