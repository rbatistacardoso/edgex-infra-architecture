# ADR-004: Pragmatic `no-secty` Default with Explicit OpenBao Upgrade Triggers

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

Full EdgeX v4 secure mode introduces OpenBao (secret store), an API Gateway proxy, JWT management, and dedicated service identities (including for `edgex-config-sync`). On dedicated, single-purpose industrial IPCs where no EdgeX API is exposed externally, this adds significant operational complexity for limited incremental protection.

## Decision

Default to EdgeX **`no-secty`** mode on single-purpose OT IPCs **only under strict isolation guardrails**:

1. Every `ports:` binding in `edgex-fleet-config/compose.yaml` must bind strictly to `127.0.0.1:` (or publish no ports), enforced by an automated CI lint check (since Docker bypasses `ufw`/`firewalld`).
2. PostgreSQL and the internal EdgeX message bus stay strictly on the internal Docker network.
3. Outbound telemetry to the central MQTT broker uses TLS/mTLS with Vault-managed client certificates (`0600`).
4. `lab-canary` always runs the exact same security mode as production.

Switch to full EdgeX v4 secure mode (OpenBao + proxy + JWTs) immediately if **any** upgrade trigger applies: remote API/UI access, shared multi-user IPCs, upstream write commands to field devices (e.g., Modbus writes), or an IEC 62443 / auditor mandate.

## Alternatives Considered

1. **Full OpenBao secure mode from day one:** Rejected as default due to operational overhead (secret-store lifecycle, proxy routing, sync-job JWTs) when IPCs are single-purpose and network-isolated.

## Consequences

- **Positive:** Dramatically simpler edge stack, faster troubleshooting, and fewer failure modes while keeping external telemetry encrypted via mTLS.
- **Negative / Mitigations:** Anyone with local host `root` or `docker` group access—or network reachability to an accidentally exposed port—can call EdgeX APIs unauthenticated. The CI `ports:` lint rule and strict host access control are therefore mandatory, not optional.
