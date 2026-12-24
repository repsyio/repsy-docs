+++
title = "Backing Up and Restoring the Database"
weight = 187
description = "Back up the database of the instance encrypted on a schedule, and restore it on a new machine with the recovery file of the master key."
+++

# Backing Up and Restoring the Database

The encrypted files in Repsy Cloud are useless without the database of the instance: it holds the repositories, the
versions, the users and the wrapped data keys. If the machine of the instance is lost, you need **both** a backup of the
database and the master key to get your packages back. Repsy therefore backs up its database on a schedule, encrypted,
and restores such a backup into a new installation.

## The Scheduled Backup

With `STORAGE_BACKEND=repsy-cloud` the backup is **on by default**; on other backends it is off. `REPSY_BACKUP_ENABLED`
turns it on or off explicitly. The backup needs the storage encryption, which is always on with `repsy-cloud`.

- **What.** The embedded H2 database is dumped with `SCRIPT` (SQL from one snapshot, which a later H2 version still reads);
  PostgreSQL with `pg_dump` in its custom format. The image carries the PostgreSQL 18 client, which also dumps older
  servers.
- **How it is protected.** The dump is encrypted on the machine before it is stored, with Tink `AES256_GCM_HKDF_1MB`
  (AES-256-GCM streaming) and a key derived from the master key with HKDF-SHA-256. The unencrypted dump exists only in a
  temporary directory that only the Repsy user can read, during the run.
- **Its name.** `repsy-db-<time>-<master-key-id>.<h2|postgresql>.rbk`, with the time in UTC.
- **Keeping.** After each backup, all but the newest `REPSY_BACKUP_KEEP` (7) backups are deleted.
- **In the web UI.** The **Database backup** card of the Storage encryption page lists the backups and the last runs,
  shows why a backup cannot run, and backs up on demand. The audit log records `database-backup.start`,
  `database-backup.create` (with the reason when a run failed) and `database-backup.restore`.

## Where the Backups Go

| Store | Used when |
| --- | --- |
| **Your account's space in Repsy Cloud** (`backups/`), through the storage plugin | `STORAGE_BACKEND=repsy-cloud`, once the Repsy Cloud storage plugin of your `repsy-s3` release provides it. |
| **An S3 bucket of yours** | `REPSY_BACKUP_S3_BUCKET` is set. |
| **A directory** | `REPSY_BACKUP_DIRECTORY` (default `${STORAGE_BASE_PATH}/backups`), on every backend except `repsy-cloud`. |

The first store in this order that is available is used. With `repsy-cloud`, there is no directory store: until the
plugin of your release stores the backups in Repsy Cloud, set `REPSY_BACKUP_S3_BUCKET`. Without a store the instance
still starts, and the log and the Database backup card say why no backup runs; with `REPSY_BACKUP_ENABLED=true` set
explicitly and no store, it does not start.

A directory on the same disk survives a damaged database, not a lost machine.

## Settings

| Variable | Default | Description |
| --- | --- | --- |
| `REPSY_BACKUP_ENABLED` | On with `repsy-cloud`, otherwise off | Turns the scheduled backup on or off. |
| `REPSY_BACKUP_CRON` | `0 30 2 * * *` | When it runs: a Spring cron expression, seconds first. |
| `REPSY_BACKUP_KEEP` | `7` | How many backups are kept. |
| `REPSY_BACKUP_KEY_CHECK_INTERVAL` | `PT15M` | How often Repsy checks that the newest backup was made under the current master key, and backs up at once when there is no backup yet or the key was rotated. |
| `REPSY_BACKUP_DIRECTORY` | `${STORAGE_BASE_PATH}/backups` | The directory store. |
| `REPSY_BACKUP_S3_BUCKET`, `REPSY_BACKUP_S3_PREFIX`, `REPSY_BACKUP_S3_ENDPOINT`, `REPSY_BACKUP_S3_REGION`, `REPSY_BACKUP_S3_ACCESS_KEY`, `REPSY_BACKUP_S3_SECRET_KEY`, `REPSY_BACKUP_S3_PATH_STYLE` | Prefix `backups/`, region `us-east-1` | An S3-compatible store. Without access keys, the default AWS credentials chain is used. |
| `REPSY_BACKUP_PG_DUMP`, `REPSY_BACKUP_PG_RESTORE`, `REPSY_BACKUP_PG_TIMEOUT` | `pg_dump`, `pg_restore`, `PT2H` | The PostgreSQL client tools and how long one may run. An installation from source needs tools of the server's major version or newer. |
| `REPSY_BACKUP_RESTORE` | Empty | Restores a backup at this start: `latest` or the name of a backup. See below. |

## Master Key Rotation

A rotation of the master key does not rewrite the stored backups. Within `REPSY_BACKUP_KEY_CHECK_INTERVAL` of the
rotation, Repsy backs up under the new key, so the newest backup always opens with the current recovery file. The older
backups still open with the recovery file of the old key until they are deleted by `REPSY_BACKUP_KEEP`: keep that file
until then if you may need them.

## Restoring on a New Machine

You need:

- an **empty** installation: a new data volume, and an empty PostgreSQL database if you use PostgreSQL;
- the **master key**: the recovery file, or its `master-key` value;
- the **same storage and backup settings** as before: with `repsy-cloud`, the same link token in
  `REPSY_CLOUD_STORAGE_TOKEN` (or a new token of the same Repsy Cloud account), and the same backup store.

{{< steps >}}
### Give the instance the master key

Set `STORAGE_ENCRYPT_KEY` to the `master-key` value of the recovery file. Alternatively, copy the recovery file to
`STORAGE_ENCRYPT_KEY_FILE`, readable by the Repsy user only (mode `0600`; the image runs as uid `100`).

### Start once with the restore command

```bash
docker run -d --name repsy \
  -p 8080:8080 -p 9090:9090 \
  -v repsy-data:/app/data \
  -e STORAGE_BACKEND=repsy-cloud \
  -e REPSY_CLOUD_STORAGE_TOKEN="$REPSY_CLOUD_STORAGE_TOKEN" \
  -e STORAGE_ENCRYPT_KEY="$STORAGE_ENCRYPT_KEY" \
  repo.repsy.io/repsy/os/repsy-s3:<image-tag> restore
```

Add the settings of your backup store, such as `REPSY_BACKUP_S3_BUCKET`, as before. Before the database migrations run,
Repsy picks the newest backup of its database type that the master key opens, decrypts it and loads it into the empty
database. Then the migrations newer than the backup run, and Repsy starts on the restored data and reads the packages from
the storage. `restore <name>` restores a given backup instead of the newest one; setting `REPSY_BACKUP_RESTORE` does the
same as the command.

If a newer backup exists under another master key, Repsy restores the newest one that the given key opens and logs a
warning that names both.

### Start normally from then on

Remove the `restore` command (or `REPSY_BACKUP_RESTORE`) for every later start. With it, a start on the now filled
database fails on purpose.
{{< /steps >}}

The restore refuses, and changes nothing, when the database is not empty, the master key is missing, or no backup opens
with the key.
