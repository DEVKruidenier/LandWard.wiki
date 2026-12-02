# Storage

## Migration troubleshooting (since 1.0.4.1)

LandWard 1.0.4.1 fixes warp rotation precision when reading
existing MySQL/MariaDB FLOAT columns. This prevents false target-verification
failures with ordinary in-game yaw/pitch values. Existing rows and schemas are
not rewritten; the full snapshot comparison remains exact.

If an earlier import copied all records but failed verification, the corrected
version can reuse that target only if every record still matches the active
source. A different target is rejected without overwriting it. Do not clear the
target merely because migration failed; inspect the diagnostic first.

Failures identify the phase (reading/validating the source, connecting to or
inspecting the target, writing/verifying the backup, importing, reading back,
verifying, or activating). Verification diagnostics show source/target counts
and the first differing record ID and field. Warp numeric mismatches show both
values. Text fields are summarized without dumping names. SQL failures include
SQLState/vendor codes; driver credential messages are not dumped. The log also
states whether a backup was verified and which storage remains active.

Since **1.0.3.0**, LandWard stores per-land environmental settings and precise named warps
in SQLite/MySQL and includes them in both live migration directions and version-4
backups. Older backups remain readable. Do not downgrade a data directory that
has been used with a newer schema without restoring its matching backup. See
[Protection and Warps](Protection-and-Warps).

LandWard uses SQLite by default. Use MySQL/MariaDB when you want a separate database server.

> **Before you begin:** in-game migration requires both `landward.admin` and `landward.dbadmin` (operators have both by default). Players may stay online; LandWard briefly pauses claim changes during the migration. LandWard creates and checks its own migration backup automatically.

## SQLite

SQLite is the default. It stores data locally at `plugins/LandWard/landward.db` and needs no separate database service.

```yaml
storage:
  type: sqlite
```

## MySQL

On a new server with no LandWard data, set `type` to `mysql` and fill in the
connection details below. For an existing SQLite server, use the migration steps
instead—do **not** change the storage type by hand first.

```yaml
storage:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: landward
    username: minecraft
    password: change-me
    ssl: false
    pool-size: 10
```

LandWard creates its own tables automatically. Use a separate database for
LandWard. Leave the database under the control of a single running LandWard
instance, and stop any other writers before migrating. A server keeps its own
snapshot of claims and does not reload another server's changes.

From 1.0.6.2, `ssl: true` requires a TLS connection. Use a database server
that supports TLS. This setting does not independently verify the server
certificate or hostname.

## Migration: SQLite → MySQL / MariaDB

This moves all player lands, chunks, Safe Zones, members and settings from
`landward.db` to MySQL/MariaDB.

Starting in 1.0.7.0-beta1, migration and backups also preserve each Safe Zone's
number, custom name or translated default, and public rules. LandWard can read
backups from earlier versions.

1. **Create an empty MySQL/MariaDB database and account.** Do not reuse a database that belongs to another plugin.
2. **Edit only the nested `mysql:` connection details** in `plugins/LandWard/config.yml`—host, port, database, username, password, TLS and pool size. Leave the storage type set to SQLite:

   ```yml
   storage:
     type: sqlite
   ```
3. Reload the configuration:

   ```text
   /claimadmin reload
   ```
4. Inspect the MySQL/MariaDB target:

   ```text
   /claimadmin storage status mysql
   ```

   For a fresh migration, use an empty target. Since 1.0.4.1 you can also retry
   against a previously imported copy: LandWard reuses it only after verifying
   that every record exactly matches the active source. Matching counts alone
   are not sufficient; do not clear the target merely because it contains data.
5. Run the live migration:

   ```text
   /claimadmin migrate mysql confirm
   ```
6. Wait for the completion message. LandWard creates a verified migration backup, copies and checks the data, then activates MySQL immediately. It also saves MySQL as the active storage backend in `config.yml`. No restart or player kick is needed.

## Migration: MySQL / MariaDB → SQLite

Use this when moving back to the local `plugins/LandWard/landward.db` file.

1. Leave the storage type set to MySQL; LandWard needs the current backend as its source.

   ```yml
   storage:
     type: mysql
   ```
2. Check the SQLite target:

   ```text
   /claimadmin storage status sqlite
   ```

   Use an empty target, or (since 1.0.4.1) a previously imported copy that still
   exactly matches the active source. LandWard verifies the full contents.
3. Run the live migration:

   ```text
   /claimadmin migrate sqlite confirm
   ```
4. Wait for the completion message. LandWard creates a verified migration backup, copies and checks the data, then activates SQLite immediately. It also saves SQLite as the active storage backend in `config.yml`. No restart or player kick is needed.

## If the target is not empty

LandWard refuses to overwrite different existing LandWard data. Since 1.0.4.1,
an exactly matching copy can be reused without rewriting it. Inspect the target first:

```text
/claimadmin storage status mysql
```

Only clear the inactive migration target, and only if its LandWard data is
intentionally disposable. Confirm the active backend at LandWard startup and run
the following while no other players are online:

```text
/claimadmin storage clear mysql confirm
```

LandWard first creates a backup, then clears only its own tables. It never deletes a database, database user, server file or another plugin’s tables. Replace `mysql` with `sqlite` when preparing the local target.
From 1.0.6.2, LandWard refuses to clear the active backend.

> **Safety rule:** never manually change the storage type before a migration. If a migration fails, LandWard keeps the current storage unchanged.

---

Next: [Configuration](Configuration) · [Installation](Installation) · [FAQ: Database and persistence](FAQ-and-Troubleshooting#database-and-persistence)
