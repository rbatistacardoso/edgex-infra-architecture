# 06 — Security Model

Consistent with the core principle of **simplicity**, the fleet defaults to a pragmatic host-and-network isolation model rather than full EdgeX v4 internal security (`OpenBao` + API gateway + JWTs)—with explicit, non-negotiable guardrails and clear triggers for when to upgrade.

---

## Pragmatic Default: `no-secty` + Strict Localhost Binding

On a dedicated, single-purpose industrial IPC where no EdgeX API or UI is exposed over the network, running full EdgeX v4 secure mode adds substantial operational complexity (OpenBao unsealing/tokens, Nginx/API proxy, JWT rotation, and dedicated OpenBao credentials for `edgex-config-sync`) while protecting an interface nothing external can reach. (Anyone with root or `docker` group access on the IPC host could read local OpenBao token files anyway.)

Therefore, the default production profile uses EdgeX `no-secty` **strictly conditioned on the following guardrails**.

### Mandatory Guardrails (Non-Negotiable)

1. **Zero External Host Ports (CI-Enforced):**
   - Docker `ports:` bindings modify `iptables` directly and **bypass `ufw` / `firewalld`**. Host firewalls alone do *not* protect published container ports.
   - Every `ports:` entry in `edgex-fleet-config/compose.yaml` must bind strictly to `127.0.0.1:` (e.g., `127.0.0.1:59881:59881`), or publish **no host ports at all**.
   - Enforce this with an **automated CI lint check** on every PR to `edgex-fleet-config`. This lint rule is the primary network security boundary.
2. **Internal Docker Network Isolation:**
   - PostgreSQL and the internal EdgeX MQTT message bus stay strictly on the internal Docker bridge network—**never** publish their ports to the host.
3. **Hardened IPC Host:**
   - Restrict SSH and `docker` group membership to authorized deploy/admin accounts only.
4. **Encrypted Outbound Telemetry (mTLS):**
   - Outbound connections from `app-mqtt-export` to the central MQTT broker must use **TLS / mTLS** with per-IPC client certificates.
   - Store client private keys encrypted in Ansible Vault (or SOPS) and deploy them with mode `0600`.
5. **Canary Parity:**
   - `lab-canary` must always run the **exact same** security mode as production IPCs. Never run `no-secty` in `lab-canary` and secure mode only in production (or vice versa).

---

## Explicit Triggers to Enable Full EdgeX v4 Secure Mode

Switch the fleet from `no-secty` to full EdgeX v4 secure mode (OpenBao secret store + API Gateway + JWT authentication) if **any** of the following become true:

| Trigger | Why `no-secty` Is No Longer Enough |
| :--- | :--- |
| **Remote API or UI access** | Engineering laptops or external apps calling EdgeX REST APIs or EdgeX UI over the network require authenticated, TLS-terminated endpoints. |
| **Shared or multi-user IPCs** | Non-admin users logging into the IPC host could hit `127.0.0.1` EdgeX ports unauthenticated under `no-secty`. |
| **Upstream write commands to field devices** | Under `no-secty`, anything able to reach `core-command` or `device-modbus` can **write Modbus registers** on physical equipment. |
| **Compliance / IEC 62443 SL mandate** | An auditor or security standard explicitly requires service-to-service authentication and an internal secret store on the edge node. |

### Secret Delivery Pattern When Secure Mode Is Enabled

If full secure mode is activated:
- Do **not** have Ansible connect directly to OpenBao APIs on each IPC.
- Have Ansible decrypt secrets from Ansible Vault/SOPS and render a `SecretsFile` (`0600`) that EdgeX services import into OpenBao at startup.
- Provision a dedicated OpenBao service identity / JWT for `edgex-config-sync` so it can authenticate against `core-metadata` (`PUT`/`POST`/`PATCH`/`DELETE`).
