# High Availability

**Version:** 3.7

UCM 3.0 can run as a cluster: two or more nodes, started with `UCM_HA=1`, share one PostgreSQL database behind a load balancer. High availability is new in UCM 3.0 Phare; UCM 2.x ran as a single instance. A single instance stays the default.

This page gives the essentials. The complete reference (every deployment, failure case and limit) is [docs/HA.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HA.md) in the repository, and the scheduler and startup rules are in the [Admin Guide](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/ADMIN_GUIDE.md#ha-mode-scheduler-and-startup).

![Overview of a node in a three-node cluster: the status bar names the node, its role and the cluster](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/ha.png)

## What a cluster shares

- **One elected scheduler.** A single node, the leader, runs the scheduled tasks (CRL regeneration, renewals, expiry alerts, scheduled backups and reports...), so scheduled work runs once. When the leader's connection drops, another node takes over within about 5 seconds; when its host vanishes without closing it, about a minute later.
- **Sessions, locks and live events.** Sign-in sessions are stored in PostgreSQL (in Redis when `REDIS_URL` is set), so any node accepts a session another one opened. Events raised on one node reach the browsers connected to every node.
- **Settings.** A change made on one node (rate limits, syslog forwarding, admin allowlist, private-key encryption, the HTTPS certificate, a Kerberos keytab, the session key) reaches every node within seconds, without a restart. A service restart restarts the nodes one at a time.
- **Backups and restores** work from any node: archives are stored in the database (see [Backups](#backups-and-restores)).
- **Rolling package updates** on DEB and RPM, one node at a time.

## Requirements

| Requirement | Detail |
|---|---|
| PostgreSQL 13 or later | The same `DATABASE_URL` on every node. SQLite is refused at startup with `UCM_HA=1` |
| `UCM_HA=1` | On every node |
| Same `SECRET_KEY` | `UCM_SECRET_KEY` in the Docker image |
| Same `KEY_ENCRYPTION_KEY` | A Fernet key that decrypts every private key in the database. Do not keep a different `master.key` on a node: a local file overrides the variable |
| Same `UCM_DB_ENCRYPTION_KEY` | A Fernet key for the integration secrets (SMTP, SSO, LDAP, webhooks, DNS providers, HSM credentials...). A node with `UCM_HA=1` and no such key refuses to start |
| Distinct `UCM_NODE_ID` | Default: the host name. Two VMs cloned from one image keep the same host name: set it explicitly. A node whose identifier a live node already uses refuses to start |
| A load balancer | Probing `/health/ready`, and passing the WebSocket upgrade |
| Synchronised clocks (NTP) | Leases, heartbeats and delivery claims are compared on the PostgreSQL server's clock; session and token expiries still use each node's own clock |

Generate the keys once and copy them to every node:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(48))"                               # SECRET_KEY
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"  # KEY_ENCRYPTION_KEY
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"  # UCM_DB_ENCRYPTION_KEY
```

Back up `KEY_ENCRYPTION_KEY` and `UCM_DB_ENCRYPTION_KEY`: without them the database cannot be read.

## Deploying

### Helm

The chart is published at `oci://ghcr.io/neyslim/charts/ucm`. Set `ha.enabled=true`, `replicaCount` to 2 or more and a PostgreSQL database:

```yaml
ha:
  enabled: true
replicaCount: 2
database:
  type: postgresql
  existingSecret: ucm-database      # or databaseUrl: postgresql://ucm:...@db.example.com:5432/ucm
```

The chart sets `UCM_HA=1` and `UCM_NODE_ID` (the pod name), generates the three shared keys once into a Secret kept across upgrades and uninstalls, rolls the pods with no unavailable pod, and adds a PodDisruptionBudget and a pod anti-affinity. A render without cluster access (`helm template`, GitOps tools) refuses `ha.enabled=true` until `secrets.keyEncryptionKey` and `secrets.dbEncryptionKey` are set in the values.

### Docker Compose

`docker-compose.ha.yml`, at the root of the repository, starts PostgreSQL, two nodes and an HAProxy balancer on port 8443. Put `POSTGRES_PASSWORD`, `UCM_SECRET_KEY`, `KEY_ENCRYPTION_KEY`, `UCM_DB_ENCRYPTION_KEY`, `HA_LB_CERT` (a PEM file with the balancer's certificate and key, readable by uid 99) and `UCM_FQDN` in a `.env` file beside it, then:

```bash
docker compose -f docker-compose.ha.yml up -d --wait
```

### DEB or RPM on two hosts

1. Install the package on both hosts.
2. In `/etc/ucm/ucm.env` on each host, set the same `DATABASE_URL`, `SECRET_KEY`, `KEY_ENCRYPTION_KEY` and `UCM_DB_ENCRYPTION_KEY`, `UCM_HA=1`, and a different `UCM_NODE_ID`. The packages generate a random key per node at install: replace it on both hosts, and keep either no `/etc/ucm/master.key` or the same file on both.
3. Restart `ucm` on each host, one at a time, and check `/health/ready` through the balancer.

### From one node to a cluster

An existing installation becomes the first node:

1. **Move it to PostgreSQL while it is still alone:** **Settings → Database**, test the PostgreSQL URL, then **Migrate data and switch** (see [Database Backend](Database-Backend)). The migration is refused once `UCM_HA` is set.
2. **Keep its secrets.** Its `master.key` (or `KEY_ENCRYPTION_KEY`) and `SECRET_KEY` become the cluster's: a new key cannot decrypt the database.
3. **Give it a database key.** Set `UCM_DB_ENCRYPTION_KEY`, restart, and re-encrypt the integration secrets under it with `python -m scripts.rewrap_db_key`, run from `/opt/ucm/backend` with the service's environment (see [Re-encrypting the integration secrets](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HA.md#re-encrypting-the-integration-secrets)).
4. **Set `UCM_HA=1` and a `UCM_NODE_ID`,** restart, and check that `/health/ready` answers `200`.
5. **Add the other nodes** one at a time with the same database URL and keys.

An installation upgraded from 2.x is upgraded to 3.0 first, as a single instance, then turned into a cluster.

## Checking the cluster

![Cluster nodes dialog: every node answers](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/ha-nodes.png)

- **In the console.** The status bar names the node that answers and whether it is the leader; its cluster indicator, on the right (for example `3 nodes · all up to date`), opens **Cluster nodes**: each node with its role (**Active** for the leader, **Secondary** for the others), its last heartbeat, its state and its version.
- **`/health`** reports `ha`, `node_id`, `leader` and, in HA mode, `cluster` with `leader_node_id`, `nodes` and `stale`.
- **`/health/ready`** answers `503` until the node has registered, while another live process uses its identifier, and during a restore. Use it for the load balancer.
- **`GET /api/v2/system/service/status`** (signed in, `read:settings`) lists every node with its version, heartbeat and key fingerprint: the fingerprints must be equal.

When a node stops sending heartbeats for three scheduler passes (3 minutes), the console shows a **High availability degraded** banner saying what still works, and **See the nodes** opens the same dialog:

![A node has stopped sending heartbeats: the banner and the status bar say so](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/ha-degraded.png)

![Cluster nodes dialog with one node without a recent heartbeat](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/ha-node-late.png)

When the leader stops, another node becomes **Active** and takes over the scheduled tasks:

![The leader moved to another node after the first one stopped](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/ha-leader-moved.png)

## Behind the load balancer

- **No session affinity** is needed for the web interface or the API. Only the Kerberos endpoints of Windows enrollment (`/ADPolicyProvider_CEP_Kerberos/` and `/ADCertificateService_CES_Kerberos/`) need source-address affinity, for SPNEGO handshakes of more than one request.
- **WebSocket.** The balancer must pass the WebSocket upgrade, or the console gets no live updates.
- **Client addresses.** Set `UCM_BEHIND_PROXY=1` and `UCM_TRUSTED_PROXIES` to the balancer's address on every node, or every client appears to come from the balancer.
- **Rate limits** are counted per node: a client spread over N nodes can make up to N times the configured limit. The account lock-out after failed sign-ins is stored in the database and counts across nodes.
- **ACME challenges.** HTTP-01 and DNS-01 work behind a balancer. TLS-ALPN-01 needs port 443 of the name routed to the single node that runs the validation.

## Backups and restores

- Scheduled and manual archives are stored in PostgreSQL. Every node lists and downloads the same ones, with the node that wrote them, and retention runs once, on the leader. An archive kept in the database is lost with it: download the archives you keep out of the cluster, and back PostgreSQL up with its own tools.
- A manual backup is made by the leader, whichever node receives the request. Backups, restores and audit chain checks run as background jobs, one at a time across the cluster.
- A restore runs from any node: every node first acknowledges a cluster maintenance, during which it refuses writes with `503` and `Retry-After`, answers `503` on `/health/ready` and keeps serving reads, OCSP and CRLs. After the commit the nodes restart one at a time and serve the restored state.

See [Backup & Restore](Backup-Restore).

## Refused in HA mode

These operations answer `409` with code `ha_mode`, because they would only change the node that receives them:

- switching the database backend or migrating data (change `DATABASE_URL` by hand, then restart);
- rotating the session key while private-key encryption is off (enable encryption first: the key is then stored in the database);
- creating a SoftHSM provider, pointing a provider at SoftHSM, generating or syncing its keys, and creating a CA on a SoftHSM key or on a local smart card reader (OpenSC, YubiKey PIV). Use a network HSM or a cloud key service (see [HSM Support](HSM-Support)).

Also local to each node: the outcome of an update it installed, SoftHSM tokens already in use, and a self-signed HTTPS certificate as long as none was applied from the console.

## Upgrading a cluster

- **Helm:** `helm upgrade` rolls the pods with no unavailable pod.
- **Compose:** pull, then recreate `ucm-1`, wait until the balancer has it back, then `ucm-2`.
- **DEB/RPM:** upgrade one host at a time, or install the update from **Settings → Updates**: in HA mode this starts a rolling update, where each node downloads and verifies the package of its own family in turn. A node not back on the new version within 15 minutes stops the campaign until an administrator resumes it.

A release whose notes say that it requires every node stopped is refused by the rolling update: stop every node, upgrade each one, then start them.

### Updating a cluster to 3.12

Nodes on 3.11 and 3.12 can run side by side during a rolling update. Until every node runs 3.12:

- **ACME device attestation** cannot be turned on (`409`, the nodes to update named). If an older node runs beside the service later, the device directory answers `503`. Do not bring a 3.11 node back once device accounts exist: it would treat them as ordinary accounts, opened without external account binding.
- **Key recovery**: a 3.11 node ignores the end of an approval and hands the key out. An approval it gives stands seven days, even with a shorter setting.
- **Custom roles under a built-in role**: a 3.11 node gives fewer rights to a role created under one, never more.
- **CA tags**: a 3.11 node ignores the `ca_tag` filter and answers the whole list.
- **ACME renewals without approval**: a 3.11 node still holds them.
- **Backups**: neither back up nor restore from a node still on 3.11, which mishandles the parent of these roles. Take a new backup once every node runs 3.12.

## See also

- [Database Backend](Database-Backend): PostgreSQL setup and migration from SQLite
- [Backup & Restore](Backup-Restore)
- [Monitoring](Monitoring): health endpoints
- [docs/HA.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/HA.md): the complete reference
