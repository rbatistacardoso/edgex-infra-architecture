# 05 — Data Flow, Exports & Store-and-Forward Resilience

Each dual-homed IoT gateway operates as an autonomous edge node: it collects field telemetry over its OT interface, persists internal state and retry queues in a **local PostgreSQL** database, and pushes data over its IT interface to **two external destinations**: an external **MQTT broker** and an external **PostgreSQL / TimescaleDB** database.

---

## Dual-Homed Data Flow

```mermaid
flowchart LR
    subgraph OT["OT / Field Network"]
        PLC["PLCs & Meters<br/>(Modbus TCP / Custom)"]
    end

    subgraph GW["Dual-Homed IoT Gateway (EdgeX v4)"]
        DevSvc["device-modbus /<br/>device-myproto"]
        Bus["Local EdgeX Bus &<br/>core-data"]
        LocalPG[("Local PostgreSQL<br/>(metadata + Store-and-Forward)")]
        MqttExp["app-mqtt-export"]
        TsExp["TimescaleDB Exporter<br/>(app-service)"]
    end

    subgraph IT["IT / External Network"]
        ExtMQTT["External MQTT Broker"]
        ExtTS[("External PostgreSQL /<br/>TimescaleDB")]
    end

    PLC -->|"OT NIC"| DevSvc
    DevSvc --> Bus
    Bus --> MqttExp
    Bus --> TsExp
    MqttExp <-->|"buffer / retry"| LocalPG
    TsExp <-->|"buffer / retry"| LocalPG
    MqttExp -->|"IT NIC (TLS/mTLS)"| ExtMQTT
    TsExp -->|"IT NIC (TLS)"| ExtTS
```

### Two Distinct PostgreSQL Instances

To avoid confusion during onboarding and operations, keep the two PostgreSQL roles strictly separate:

1. **Local PostgreSQL (inside the gateway's Docker network):** Ephemeral-horizon operational store for `core-metadata`, `core-keeper`, and Store-and-Forward retry queues. Never exposed outside the gateway.
2. **External PostgreSQL / TimescaleDB (on the IT network):** Central long-term time-series database receiving telemetry pushed from all gateways.

---

## Hierarchical MQTT Topic Structure

To avoid topic collisions when 2–20+ gateways publish to a shared external MQTT broker, all `app-mqtt-export` instances namespace topics by physical hierarchy:

```text
<plant>/<area>/<ipc>/<protocol>
```

**Example:**
```text
plant-a/area-packaging/ipc-01/modbus
plant-a/area-utilities/ipc-01/modbus
lab-canary/bench-01/ipc-01/modbus
```

Each gateway's `<plant>`, `<area>`, and `<ipc>` values are defined once in its `sites/<plant>/<area>/<ipc>/host_vars.yml` and injected into export configuration during Ansible deployment.

---

## Store-and-Forward Resilience

Uplinks from the gateway's IT interface to the external MQTT broker or external TimescaleDB can experience transient dropouts. Enable Store-and-Forward on **both** outbound export paths (`app-mqtt-export` and the TimescaleDB exporter):

```yaml
Writable:
  StoreAndForward:
    Enabled: true
    RetryInterval: "5m"
    MaxRetryCount: 10
```

*(Exact key names should match the pinned EdgeX v4 Application Services SDK configuration schema.)*

### Architectural Implications

1. **Local PostgreSQL Preservation:** EdgeX v4 persists Store-and-Forward retry queues in local PostgreSQL. This is why **wiping local PostgreSQL during upgrades is forbidden** (see [04 — Config & Metadata Reconciliation](04-config-reconciliation.md)).
2. **Disk Protection Invariant (Mandatory):** Unbounded buffering during a multi-day outage of either the external MQTT broker or external TimescaleDB can fill the gateway disk and crash Docker. Always configure:
   - `MaxRetryCount` (so permanently undeliverable payloads are eventually evicted rather than retried forever), and
   - Storage/retention limits on local PostgreSQL/Store-and-Forward plus host-level disk monitoring alerts.
