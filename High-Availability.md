# High Availability (preview)

`UCM_HA=1` runs several UCM nodes against one PostgreSQL database. This page covers what the preview does today; full high availability arrives in later releases.

## Requirements

- PostgreSQL in `DATABASE_URL`, the same on every node.
- `SECRET_KEY` and `KEY_ENCRYPTION_KEY` in the environment, identical on every node. A node missing one exits at startup.
- A distinct `UCM_NODE_ID` per node (default: the host name).
- Synchronised clocks (NTP): heartbeat staleness compares node clocks.

## Scheduled tasks: one leader

Only one node runs the scheduled tasks (CRL regeneration, renewals, backups, reports...). It is the node whose scheduler process holds a PostgreSQL session advisory lock on a dedicated connection.

- The lock is checked before every task. When the leader's connection drops, it starts no new task (one already running finishes) and another node takes the lock within about 5 seconds. If the leader's host vanishes without closing its connection (power loss, network partition), PostgreSQL drops that session after about a minute of silence, then another node takes over.
- A new leader does not know when the former one last ran each task: every task runs once soon after the takeover, as after a restart.

## Node registry and health

Each node's scheduler process writes a heartbeat in the `cluster_nodes` table once per pass (60 s). A node silent for three passes counts as stale.

| Endpoint | In HA mode |
|---|---|
| `/health` | `leader`: whether this node leads; `cluster`: `leader_node_id`, `nodes`, `stale` |
| `/health/ready` | 503 until this node has written its first heartbeat (check `cluster`) |

## Run now and task status

**Settings → Scheduler → Run now** works from any node. The request goes to the `scheduler_requests` table, the leader claims it within about a second, runs it once and deletes it. The page waits up to 30 seconds, then shows the task as started. Every node shows the status the leader publishes in the database. A request taken by a leader that disappears is dropped, not replayed.

## Startup and migrations

Migrations and the first schema creation run under a second advisory lock. A node that starts while another one migrates waits (up to 120 seconds, then refuses to start with an explicit error), then finds nothing left to apply.

## Discovery scans

Each scan run records the node running it. When a node becomes leader, it marks as failed the scheduled scans the former leader left running and the manual scans of nodes without a fresh heartbeat. Manual scans of live nodes are kept. The leader also fails, on every pass, the scans of nodes that have gone stale since, and a node's web process fails that node's own scans when it starts.

## Limits of the preview

- Operations that only change the local host (service restart, HTTPS certificate, updates...) are refused with `409 ha_mode`.
- Tasks writing to the local disk do so on the leader only: local backups, certificate files mirrored after renewals, session file cleanup.
