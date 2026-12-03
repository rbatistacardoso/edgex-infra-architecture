# ADR-002: Docker Compose and Ansible for Fleet Deployment

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

The target fleet consists of 2–20 dual-homed Linux IoT gateways (each with an OT field NIC and an IT uplink NIC, with no separate DMZ network) distributed across plant areas. We require staged rollouts, reliable health verification, and low operational complexity without heavy orchestration stacks.

## Decision

Deploy EdgeX v4 stacks using **Docker Engine + Docker Compose** on each dual-homed IoT gateway, orchestrated by **Ansible** (`community.docker.docker_compose_v2`) connecting directly over each gateway's IT/management interface:

- Pin image versions per **rollout ring** (`canary`, `wave1`, `wave2`) in Ansible `group_vars` rather than per-gateway `versions.env` or `compose.override.yaml` files.
- Execute rollouts with `serial: 1` and a mandatory post-deploy health gate (container health + `edgex-config-sync` exit `0` + outbound exporters healthy).
- If inbound SSH on the IT interface is forbidden by policy, switch transport to `ansible-pull` on a `systemd` timer tracking ring Git tags (`ring/canary`, `ring/wave1`), retaining identical playbooks, rings, and health gates.

## Alternatives Considered

1. **Kubernetes / k3s:** Rejected as over-engineered for 2–20 single-purpose gateways running fixed Compose topologies.
2. **Portainer / Komodo:** Rejected because each introduces a central management server and per-node agent without a compelling requirement for a fleet UI.
3. **Un-gated `systemd` pull timers tracking `main`:** Rejected because OT change control requires explicit maintenance-window execution or ring-tag promotion.

## Consequences

- **Positive:** Minimal moving parts on gateways, no DMZ jump host or cluster control-plane maintenance, no snowflake per-gateway version drift, and controlled failure blast radius.
- **Negative / Mitigations:** Requires registry reachability over the gateway's IT interface (or `docker save`/`docker load` bundle distribution for air-gapped sites).
