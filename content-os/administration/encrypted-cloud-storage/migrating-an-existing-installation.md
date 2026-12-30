+++
title = "Migrating an Existing Installation"
weight = 186
description = "Copy the package files of an instance that stores them on its disk or in S3 to encrypted Repsy Cloud storage, verify them and switch over."
+++

# Migrating an Existing Installation

An instance that stores its package files as they are, on the file system or in S3, moves to encrypted Repsy Cloud
storage in three steps: prepare, copy, switch. The instance keeps serving from its current storage until you switch, so
the copy can run while people use it.

{{% notice note %}}
The migration needs the `repsy-s3` image, whose storage plugin offers Repsy Cloud as a migration target. With another image,
the Storage encryption page says that no storage plugin provides `repsy-cloud`.
{{% /notice %}}

## What Is Copied

- Every file of every repository, of every package type, including its SBOM files.
- On the first run, the trash, so that a deleted package can still be restored after the switch. The trash of deleted
  repositories is skipped: their keys are deleted at the end of the trash window anyway.

Every file is encrypted on the way and read back from Repsy Cloud after it is written. Its SHA-256 and length must match
the original; a file that does not match is deleted from the target and counted as failed.

The database is not copied: the instance keeps the same database, which now also holds the repositories' data keys.

## Before You Start

- Back up the instance as described in [Persisting Data and Backups](../../persisting-data-and-backups/).
- Create an OS link token in Repsy Cloud for an account whose encrypted storage is empty. See
  [Setting Up Encrypted Storage](../setting-up/#create-an-os-link-token-in-repsy-cloud).
- Make sure the Repsy Cloud plan has room for the files: over the disk limit, Repsy Cloud hands out a read-only storage
  key and the copy fails.
- Do not rekey a repository while a migration runs.

## Migrate

{{< steps >}}
### Prepare

Move the instance to the `repsy-s3` image of the same release, keep `STORAGE_BACKEND` as it is, and add:

```bash
STORAGE_MIGRATION_TARGET=repsy-cloud
REPSY_CLOUD_STORAGE_TOKEN=<link-token>
STORAGE_ENCRYPT_KEY=<master-key>    # optional: or generate the key in the web UI
```

Restart the instance. `STORAGE_MIGRATION_TARGET` turns on the master key while the instance still serves from its
current storage. Open **Storage encryption** in the sidebar and set up the master key, as in
[Managing the Master Key](../managing-the-master-key/), including the recovery file.

### Copy

On the same page, the **Migration to encrypted storage** card shows the target and the last run. Choose **Start
migration** (**Resume** after a run was stopped). The copy runs in the background; the card shows the objects and bytes
copied, unchanged, deleted, skipped and failed, in total and per repository, and refreshes while it runs.

**Stop** stops the run, and a restart of the instance interrupts it; the next start takes it up where it was. A run that
ends with failed files is `FAILED`; start it again to copy what is still missing.

The first run that completes is a full copy. Every later run is a **sync**: it copies only what is new or changed since
the last completed run and deletes from the target what is gone from the current storage. Run a sync as often as you
like before the switch.

The API offers the same: `GET /api/storage-migration`, `POST /api/storage-migration/actions/start` and
`POST /api/storage-migration/actions/stop`, for an `ADMIN`. The audit log records `storage-migration.start`,
`storage-migration.stop` and `storage-migration.finish`.

### Switch

Stop the instance, so that nothing is written any more, and run a last sync with the `migrate-storage` command of the
image. It runs one migration in the foreground and exits with `0` once every file is copied and verified:

```bash
docker run --rm --env-file repsy.env -v repsy-data:/app/data \
  repo.repsy.io/repsy/os/repsy-s3:<image-tag> migrate-storage
```

Then set `STORAGE_BACKEND=repsy-cloud`, remove `STORAGE_MIGRATION_TARGET` and start the instance. It now reads and writes
only the encrypted storage.
{{< /steps >}}

## After the Switch

The original storage is left as it was. Keep it, and the backup you made, until the switched instance has proven itself,
then delete them: the original files are not encrypted.

Set up the [database backup](../backing-up-and-restoring-the-database/): with the files in Repsy Cloud, the database and
the master key are what you need to recover the instance.
