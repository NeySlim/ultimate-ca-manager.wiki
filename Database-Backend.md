# Database Backend

**Version:** 3.10

UCM supports two database backends:

| Backend     | Default | Use case                                 |
|-------------|---------|------------------------------------------|
| SQLite      | ✅ yes  | Single-node, simple, zero-config         |
| PostgreSQL  | opt-in  | Managed or replicated database, larger PKIs, [high availability](High-Availability) |

The backend is selected at runtime via the `DATABASE_URL` environment variable. When unset, UCM uses the bundled SQLite database at `${DATA_DIR}/ucm.db`.

## Quick Reference

| `DATABASE_URL`                                              | Backend     |
|-------------------------------------------------------------|-------------|
| *(unset)*                                                   | SQLite (default) |
| `sqlite:////opt/ucm/data/ucm.db`                            | SQLite (explicit) |
| `postgresql://user:pass@host:5432/ucm` or `postgres://...`  | PostgreSQL (psycopg 3); **Test** and **Switch** in the interface refuse `postgres://`: use `postgresql://` |
| `postgresql+psycopg2://user:pass@host:5432/ucm`             | PostgreSQL (psycopg 3 since v2.252; the scheme of older guides keeps working unchanged) |

## Requirements

- **PostgreSQL ≥ 13** (older versions are explicitly rejected by `Test connection`)
- A pre-existing empty database and a user with `CREATE` privileges on it
- **A UTF8 database** (since 3.0): UCM refuses to start on any other encoding and names it (`SHOW server_encoding;` tells it). A cluster created under the C or POSIX locale makes its databases `SQL_ASCII` by default, so create the database with `ENCODING 'UTF8'` and `TEMPLATE template0`:
  ```sql
  CREATE USER ucm WITH PASSWORD 'strong-password';
  CREATE DATABASE ucm OWNER ucm ENCODING 'UTF8' TEMPLATE template0;
  ```
- Network reachability from UCM to the PostgreSQL server (port 5432 by default)

Since v2.252 UCM connects with **psycopg 3** only, bundled in DEB, RPM and Docker images; psycopg2 is no longer shipped, and every PostgreSQL URL above reaches psycopg 3. psycopg 3 sends values apart from the statement, so a database error that quotes the statement no longer carries them, and SQLAlchemy 2.1 is accepted.

psycopg 3 prepares a statement on the server after five executions on a connection. Behind a transaction-mode pooler without prepared statements (older PgBouncer, some managed poolers), set `UCM_PG_PREPARE_THRESHOLD=0` (see [Configuration](Configuration#database)).

### A schema other than `public` (v2.251+)

UCM can run in an existing schema other than `public`, selected by a `search_path` in the URL, for example `postgresql+psycopg2://user:pass@host:5432/ucm?options=-csearch_path%3Ducm`. The integrity check counts the tables of that schema (it reported 0 before), a data migration to it realigns that schema's sequences (it was refused at its verification before), and the reset a failed migration asks for names it.

### Errors and logs

Database errors do not quote the values bound to a statement, in the logs or in API messages, since v2.249: an unencrypted private key could otherwise land there. Since v2.251, on PostgreSQL, the quoted statement, the refused row of a NOT NULL or CHECK violation and the input a data error quotes are removed as well; the error's first line, its other DETAIL lines (a duplicate key, for instance), HINT and SQLSTATE are kept. Since v2.252 the message is rebuilt from the error's fields, so the masking no longer depends on the server's language (`lc_messages`), and a data error keeps only its SQLSTATE.

> **Admin lockout fix (v2.141).** Switching the active backend from PostgreSQL back to SQLite no longer locks out the admin account. The password hash from the SQLite source-of-truth is preserved across the swap and the in-process SQLAlchemy session pool is rebuilt before the next login attempt. Previously the swap could leave a stale connection pool pointing at the old backend, causing the next admin login to fail with `Invalid credentials`.

## SQLite in WAL mode (3.0)

Since 3.0 the SQLite database (`/opt/ucm/data/ucm.db`) runs in write-ahead logging: UCM switches it at its first start, and `ucm.db-wal` (writes not yet folded into the file) and `ucm.db-shm` sit beside it. Reads never wait for a write; a write that meets another one waits up to 5 seconds without holding the web worker, then answers `503` with `Retry-After`. Keep the database on a local filesystem: SQLite's WAL does not work over a network filesystem.

- **Copies.** The last writes can be in `ucm.db-wal` only: a copy of the database takes the `-wal` file with it (see [Backup & Restore](Backup-Restore#full-filesystem-snapshot-optional)). Never delete `ucm.db-wal` or `ucm.db-shm` while UCM may run.
- **Statistics.** **Settings → Database → Optimize Database** runs `VACUUM`, then a bounded `ANALYZE` (`PRAGMA analysis_limit = 1000`), so the write lock stays short on a large database. The scheduled task *Database statistics* (`sqlite_statistics`, **Settings → Scheduler**) refreshes them every hour. On PostgreSQL, whose autovacuum keeps its statistics, the task does not exist and **Optimize Database** runs `VACUUM ANALYZE`.

## Ids are never reused

The audit log names a deleted object by its id, so UCM never hands out the id of a deleted user, certificate (or CSR), CA, template, SSH CA, SSH certificate or SSH host again: on SQLite these tables count their ids with `AUTOINCREMENT`, and on PostgreSQL their sequences never move back. A data migration between SQLite and PostgreSQL carries each counter to the target, so a switch does not hand out a deleted id either (3.10, [#503](https://github.com/NeySlim/ultimate-ca-manager/issues/503)). Certificates and SSH tables follow this rule since 3.10; users, CAs and templates already did.

### First start of 3.10 on SQLite

The first start of 3.10 rebuilds the certificates table, then the SSH CA, SSH certificate and SSH host tables, once each (about 7 seconds for 100,000 certificates, a 490 MB table, on an SSD). Before upgrading, check that the disk holds about twice the size of those tables in free space: the database file grows by that size (`VACUUM` gives it back), and in WAL mode the `-wal` file grows as much until its next checkpoint. If the disk fills up during the copy, the step is rolled back and UCM refuses to start: free some space and start it again. PostgreSQL rebuilds nothing: its sequences are only moved above any id still named elsewhere. On both engines the same start also builds an index on the audit log, in a time that grows with its size.

## Settings → Database

The **Settings → Database** section shows the **Current database**:

- **Type**: `sqlite` or `postgresql`
- **Size**: file size (SQLite) or `pg_database_size` (PG)
- **Tables**: non-system tables
- **Version**: the database engine version (for example `SQLite 3.46.1`)

Under **Switch / migrate database**, three actions take a **Target DATABASE_URL**: **Test**, **Switch (no migration)** and **Migrate data and switch**.

### 1. Test connection

Validates a `DATABASE_URL` before applying it. For PostgreSQL, this also reads `server_version_num` and **rejects servers older than version 13** with a clear error message.

### 2. Switch backend

Persists `DATABASE_URL` to `/etc/ucm/ucm.env` (DEB/RPM only) and restarts the service. Only the sign-in tables (users, roles, SSO, MFA) are copied to the target so you can log in again; the rest of the data is not migrated: use **Migrate data and switch** for that.

Since 3.0 the switch refuses (409, `ucm.env` unchanged) a target this release could not start on: accounts from a release older than 2.254, or a 2.254 database without accounts; switching back to SQLite checks the file the same way. Retrying a switch cut short on the same target resumes it: a transient failure (lost connection, deadlock, locked database) answers 503 and can be retried as it is.

> **Docker:** the container cannot persist `/etc/ucm/ucm.env`. Set `DATABASE_URL` in your `docker-compose.yml` or `docker run -e` and restart the container.

### 3. Migrate data

Copies all data from the **current** backend to a **target** `DATABASE_URL`. The migration is bidirectional: both `SQLite to PostgreSQL` and `PostgreSQL to SQLite` are supported and verified end to end.

The migration is a fixed sequence, and every step can stop it. Nothing is switched until all of them have passed.

#### 1. The target must be empty

Every table of the target is inspected, not a sample of them. The migration is refused when the target holds:

- a single row in any UCM table,
- a table that is not part of the UCM schema (a database that belongs to another application),
- a UCM table that is missing columns (a partial or outdated schema).

The refusal names the table and the row count, and returns HTTP 409. Reset the target and retry:

- **PostgreSQL:** `psql -d ucm -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public;'`, or the schema your URL's `search_path` selects (since v2.251 a failed migration's message names it)
- **SQLite:** delete the target file

An already created but completely empty UCM schema is accepted.

#### 2. The source must satisfy its own foreign keys

SQLite enforces no foreign key unless a connection asks it to, so an installation can carry rows that point at something that no longer exists. PostgreSQL does enforce them, so those rows cannot be copied: either the target ends up contradicting its own schema, or the copy dies halfway through on one row.

The check runs on the foreign keys the models declare, not the ones the database happens to carry, because the target is built from the models. It runs before anything is written or dumped, and the refusal names the table, the parent and the number of rows:

```
Table 'certificates' holds 3 row(s) referencing a missing row of
'certificate_authorities' (caref -> refid) on the current database.
```

Remove those rows, or restore what they point at, and retry. A certificate whose issuing CA is no longer present (the "orphan" filter in the certificate list) is the most common case: it is a state SQLite tolerates and PostgreSQL does not.

#### 3. A verified snapshot of the source

The migration refuses to start without a rollback point it has read back:

- **SQLite:** an online backup taken through SQLite's own backup API, then reopened read only and checked with `PRAGMA quick_check` and a table-by-table comparison against the live database. There is no fall back to a plain file copy: on SQLite the snapshot is also what the copy reads from.
- **PostgreSQL:** a `pg_dump` in custom format, then listed back with `pg_restore --list`. Since v2.242 it keeps the service's libpq settings (`PGSSLMODE`, `PGSSLROOTCERT`, `PGGSSENCMODE`...) when the URL does not repeat them, as the live connection does.

Snapshots are named with a UUID and created exclusively, so two migrations starting in the same second cannot overwrite each other's rollback point. The API returns the snapshot's name, size, SHA-256 and how it was produced.

> **pg_dump version:** `pg_dump` refuses to dump a server newer than itself. Migrating **away from** PostgreSQL therefore needs client tools at least as new as the server. The refusal quotes the version mismatch.

#### 4. The copy

- The schema is created on the target from the models, then checked table by table and column by column.
- Every table and every column of the source is copied. A table or a column the target cannot hold refuses the migration instead of being skipped, with one documented exception below.
- The source is read through a single consistent view: the verified snapshot on SQLite, a `REPEATABLE READ` transaction on PostgreSQL. The live database is never locked by the copy.
- Rows are streamed and inserted in batches, so memory does not grow with the size of the installation.
- Foreign key enforcement is disabled for the load where the role allows it (`SET LOCAL session_replication_role` on PostgreSQL, `PRAGMA foreign_keys` on SQLite). When it does not, the copy falls back to inserting parents before children, in an order computed from the **target's** constraints; a link to a row of the same table, such as a role inheriting from a role created after it, is written once the whole table is in (v2.251+).
- The whole copy is one transaction: a failure leaves the target empty rather than half filled.

#### 5. What landed is checked

Eight checks run on the target before the switch is allowed, and any one of them stops it:

| Check | What it catches |
|---|---|
| Row counts | A table that lost rows on the way |
| Foreign keys | A child row copied without its parent (nothing was enforced during the load) |
| Unique constraints | Values a unique constraint or index would have refused |
| Local e-mail flags | An account whose SSO flag disagrees with its SSO identities, which takes it out of the unique index on local e-mails, or puts it in |
| SSH serials | An SSH CA counter behind its certificates, a serial held twice, or a certificate the KRL revokes left unrevoked |
| Sequences | A PostgreSQL sequence left behind the data, which would make the first insert collide |
| Schema | A table or column of the model that is not on the target |
| Secret decryption | Encrypted columns that no longer decrypt after the crossing (private keys, SSO secrets, SMTP credentials) |

The result is returned to the caller and recorded in the audit log, including what could **not** be verified: a partial or expression based unique index cannot be checked by a global query, so it is listed by name rather than silently counted as verified.

#### 6. Only then does the backend change

`ucm.env` is written to a temporary file in the same directory, fsynced, given the original file's mode and owner, renamed into place, and read back. Every other variable in the file keeps its text and its position. If the re-read does not match, or the restart cannot be requested, the previous content is put back and the switch is refused.

One migration runs at a time across every worker, and a switch that has been requested but not yet applied refuses the next one until the service has restarted.

### What a migration knowingly leaves behind

#### Legacy columns

A handful of columns exist in databases built by older versions and are no longer part of any model, so the target has nowhere to put them. They are the only columns allowed to be dropped, each one is listed with the reason in the source code, and the migration reports how many values it is actually dropping on **your** database:

```json
"dropped_columns": {
  "group_members": {
    "created_at": {"reason": "the membership date moved to joined_at ...", "values": 12}
  }
}
```

Three of them were replaced by a column that was added empty, with no migration copying anything across. On an installation old enough to have used the previous model, those columns are the only copy of what they hold. Read the counts before switching.

#### Rows written during the migration

The copy reads a fixed image of the source, so anything written to the running instance after the snapshot is taken stays on the old backend: a certificate issued, an audit entry, an ACME order. The migration measures this and says so:

```
Data migrated and verified. 3 row(s) reached the source after the snapshot was
taken (2 table(s) moved) and are NOT on the target: stop writing to this
instance before switching, or migrate again from a quiet source.
```

Plan the switch for a quiet period, or stop the clients that write to UCM for the duration.

### Docker

The container cannot persist `ucm.env`, so the migration copies and verifies the data and then returns the same proof the native path acts on: the snapshot, the row counts, the eight checks and anything left behind. Update `DATABASE_URL` on the container and restart it once you have read it.

## Production patterns

### Single-node, default
Leave `DATABASE_URL` unset. UCM uses `${DATA_DIR}/ucm.db`. Use the standard backup tooling.

### PostgreSQL backend
1. Provision an empty UTF8 PG database (`CREATE DATABASE ucm OWNER ucm ENCODING 'UTF8' TEMPLATE template0;`).
2. On a freshly installed UCM: set `DATABASE_URL` and start UCM; the schema is created automatically.
3. On an existing SQLite UCM: use **Settings → Database → Migrate data and switch** to copy SQLite → PG; it switches the backend at the end, no separate Switch is needed.

Never point two single instances at the same database: each one's scheduler (CRL refresh, auto-renewal, webhook delivery, scheduled backups) would run every task. To run several nodes on one PostgreSQL database, use the high-availability mode of UCM 3.0 Phare (`UCM_HA=1`), where one elected node runs the scheduled tasks: see [High Availability](High-Availability). Move the installation to PostgreSQL first, still as a single node: in HA mode the backend switch and the data migration are refused (`409`, `ha_mode`).

### Reversibility (PostgreSQL → SQLite)
Same workflow in the other direction: set `DATABASE_URL` to the SQLite URL, run `Migrate data`, then switch.

## Testing on PostgreSQL

Since v2.251 the CI also runs the application tests (ACME, backup and restore, mTLS, certificates, revocation, the scheduler) on PostgreSQL, each test process in a schema of its own, through `UCM_TEST_APP_PG_URL`: see [docs/testing/postgres-harness.md](https://github.com/NeySlim/ultimate-ca-manager/blob/main/docs/testing/postgres-harness.md).

## Backup considerations

The standard **Settings → Backup** workflow reads from the **active backend** and produces an encrypted, backend-independent export (see [Backup-Restore](Backup-Restore)); it works the same whether UCM runs on SQLite or PostgreSQL. Use platform-native tools (`pg_dump` / `pg_restore`) if you additionally want a raw database snapshot independent of UCM.

## Troubleshooting

### UCM refuses to start: the PostgreSQL database is not UTF8
The log names the database's encoding (often `SQL_ASCII`). Create a UTF8 database as shown in [Requirements](#requirements), move the data into it and point `DATABASE_URL` at it.

### A write answers 503 with `Retry-After` on SQLite
Another write held the database for more than 5 seconds (a large import, a restore, an optimization). The client may retry after the delay; frequent occurrences call for PostgreSQL.

### `Test connection` says "PostgreSQL 12 is not supported. UCM requires PostgreSQL 13 or newer."
Upgrade your PostgreSQL server. UCM does not support PG < 13 due to JSON/sequence behaviour.

### `Migrate` returns HTTP 409 "Target database is not empty"
Either the target was already used or a previous migration partially populated it. The message names the table and the number of rows it found. Reset the target as suggested in the error message and retry.

### `Migrate` says the current database breaks its own foreign keys
The source holds rows pointing at something that no longer exists. SQLite tolerates them, PostgreSQL does not, so they cannot be copied. The message names the table, the parent table and the number of rows. Delete those rows (or restore what they point at) and retry. The certificate list's "orphan" filter shows the most common case: certificates whose issuing CA is gone.

### `Migrate` says no snapshot of the source could be taken
The migration will not start without a rollback point. The message carries the reason: no free space, missing PostgreSQL client tools, or a `pg_dump` older than the server it is dumping. Install client tools at least as new as the server for the last case.

### `Migrate` returns HTTP 409 "a backend switch was requested and the service has not restarted yet"
A previous switch wrote the configuration and asked for a restart that has not happened. Restart the service to apply it; that also clears the marker.

### `Migrate` failed with FK, unique or sequence errors after the copy
The data reached the target but one of the post-copy checks refused it, so the backend was **not** switched and the source is untouched. The message names the constraint and the rows. Reset the target, fix the source, and retry.

### The migration succeeded but says rows are NOT on the target
Writes reached the instance after the snapshot was taken. They are still on the old backend. Stop the clients that write to UCM and migrate again from a quiet source.

### Docker can't persist `DATABASE_URL`
Edit your `docker-compose.yml`:
```yaml
services:
  ucm:
    environment:
      DATABASE_URL: postgresql+psycopg2://ucm:secret@db:5432/ucm
```
Then `docker compose up -d`.

## See also

- [Configuration](Configuration): full environment variable reference
- [Installation Guide](Installation-Guide): DEB / RPM / Docker setup
- [Backup-Restore](Backup-Restore): database backup workflow
- [High Availability](High-Availability): several nodes on one PostgreSQL database
