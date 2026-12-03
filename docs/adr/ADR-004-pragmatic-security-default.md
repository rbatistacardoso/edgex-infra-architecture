# ADR-004: Pragmatic `no-secty` Default with Explicit OpenBao Upgrade Triggers

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

Full EdgeX v4 secure mode introduces OpenBao (secret store), an API Gateway proxy, JWT management, and dedicated service identities (including for `edgex-config-sync`). On dedicated, single-purpose dual-homed IoT gateways where no EdgeX API is exposed externally, this adds significant operational complexity for limited incremental protection.

## Decision

Default to EdgeX **`no-secty`** mode on single-purpose dual-homed IoT gateways **only under strict isolation guardrails**:

1. Enforce IT↔OT network isolation in the host firewall (`DOCKER-USER` / `FORWARD` drop rules between the OT and IT interfaces, since Docker bridge networking requires `ip_forward = 1`), and bind SSH strictly to the IT interface.
2. Every `ports:` entry in `edgex-fleet-config/compose.yaml` must bind strictly to `127.0.0.1:` (or publish no ports), enforced by an automated CI lint check (since Docker bypasses `ufw`/`firewalld` and a `0.0.0.0` binding would expose EdgeX to both IT and OT networks).
3. Local PostgreSQL and the internal EdgeX message bus stay strictly on the internal Docker network.
4. Outbound exports to the external MQTT broker and external PostgreSQL / TimescaleDB use TLS/mTLS with Vault-managed certificates/credentials (`0600`).
5. `lab-canary` always runs the exact same security mode as production.

Switch to full EdgeX v4 secure mode (OpenBao + proxy + JWTs) immediately if **any** upgrade trigger applies: remote API/UI access, shared multi-user gateways, upstream write commands to field devices (e.g., Modbus writes), or an IEC 62443 / auditor mandate.

## Alternatives Considered

1. **Full OpenBao secure mode from day one:** Rejected as default due to operational overhead (secret-store lifecycle, proxy routing, sync-job JWTs) when gateways are single-purpose and network-isolated.

## Consequences

- **Positive:** Dramatically simpler edge stack, faster troubleshooting, and fewer failure modes while keeping external telemetry encrypted via TLS/mTLS.
- **Negative / Mitigations:** Anyone with local host `root` or `docker` group access—or network reachability to an accidentally exposed port—can call EdgeX APIs unauthenticated. The CI `ports:` lint rule, host firewall `DOCKER-USER`/`FORWARD` isolation rules, and strict host access control are therefore mandatory, not optional.
