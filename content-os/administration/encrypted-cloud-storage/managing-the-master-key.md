+++
title = "Managing the Master Key"
weight = 184
description = "Generate the master key or give it in STORAGE_ENCRYPT_KEY, keep the recovery file, rotate the key, rekey a repository and act on a leaked key or token."
+++

# Managing the Master Key

Every repository has its own data key, which encrypts its files and their names. The data keys are kept in the
database, wrapped (encrypted) by the **master key**. The master key itself is never stored in the database or in
Repsy Cloud. Without it, and without the database, the stored files cannot be read by anybody, Repsy included.

An `ADMIN` manages the keys on the **Storage encryption** page, which opens from the sidebar (`/security/storage-encryption`).
It shows the state of the master key, its key id (`mk-` followed by 16 hexadecimal digits), where it comes from and
when it was set up.

## Where the Master Key Comes From

| Source | How | Use it when |
| --- | --- | --- |
| `STORAGE_ENCRYPT_KEY` | You generate the key, for example with `openssl rand -base64 32`, and give it to the instance from a secret. It must decode to at least 16 bytes. It wins over the key file. | You want the key kept apart from the data, for example in a Kubernetes Secret or a secret manager. Recommended on Kubernetes. |
| Generated in the web UI | **Generate master key** on the Storage encryption page creates a 32-byte key and keeps it in the key file `STORAGE_ENCRYPT_KEY_FILE` (default `${STORAGE_BASE_PATH}/keys/storage-master-key.txt`). | You run a single machine and want Repsy to keep the key on its local disk. |

The key file is written only to the local disk, never to the storage backend, so it never reaches Repsy Cloud. Repsy
writes it with mode `0600` in a directory of mode `0700`, which holds a `.repsy-no-backup` marker for backup tools, and
**refuses to start** when the group or others may read the file.

Once the key is set up, Repsy checks it at every start: a missing or wrong key stops the start with a message that names
the expected and the found key id, never the key.

## The Recovery File

The recovery file is a small text file that holds the key id, the master key in base64, a checksum and the time it was
created. Its format is that of the key file, so you can put it back as the key file or take its `master-key` value as
`STORAGE_ENCRYPT_KEY`.

{{< steps >}}
### Download it

On the Storage encryption page, choose **Download recovery file**. A generated key is not used until its recovery file has
been downloaded and confirmed; until then the page shows **Recovery file not confirmed** and no package file can be
stored or read.

### Confirm it

Type the checksum that the file states (`xxxx-xxxx-xxxx`) and choose **Confirm**. Case, spaces and dashes do not matter.

### Keep it offline

Store the file apart from the instance, its database and its backups: in a password manager, a safe or an offline
medium, with more than one person able to reach it. Anybody who has it, together with a copy of the database, can read
your files.
{{< /steps >}}

You can download the recovery file again at any time while the key is active. For a key from `STORAGE_ENCRYPT_KEY`, the
value of the variable is your recovery copy: keep it the same way.

## Rotating the Master Key

A rotation replaces the master key. Repsy rewraps the data key of every repository under the new master key in one
transaction and retires the old key. **No package file is rewritten**: the files stay encrypted with the same data keys,
so a rotation takes seconds whatever the size of the storage.

**A generated key** is rotated on the Storage encryption page, in two steps:

1. Choose **Rotate master key**. Repsy generates the new key and keeps it pending; the current key stays in use.
2. Choose **Download the new recovery file**, type the checksum it states and choose **Rotate**. Only then does Repsy
   rewrap the keys and use the new master key. **Cancel** drops the pending key instead.

**A key from `STORAGE_ENCRYPT_KEY`** cannot be rotated in the web UI (the API answers `409` with
`storageMasterKeyFromEnvironment`), because Repsy cannot change its own environment. Rotate it at a restart instead:

1. Generate a new key.
2. Set the new key in `STORAGE_ENCRYPT_KEY` and the current one in `STORAGE_ENCRYPT_KEY_PREVIOUS`, then restart Repsy.
   It rotates before it serves anything.
3. Remove `STORAGE_ENCRYPT_KEY_PREVIOUS` and keep the new key as your recovery copy.

The audit log records `storage-key.rotation-start`, `storage-key.rotation-cancel` and `storage-key.rotate`, with the key
ids only. Database backups made under the old key stay readable with the old recovery file; see
[Backing Up and Restoring the Database](../backing-up-and-restoring-the-database/#master-key-rotation).

## Rekeying a Repository

A rekey gives one repository a new data key and re-encrypts its files, content and names, in the background. Use it when
a data key may have leaked, for example together with an old copy of the database.

1. On the Storage encryption page, under **Repository key**, type the name of the repository and choose **Show key**.
2. Choose **Rekey repository**.

The repository stays readable and writable while its files are moved; the page shows the number of files moved so far.
A restart resumes an interrupted rekey. Files of the repository that are in the trash are moved to the new key too, so
they can still be restored. At the end the old data key is deleted. A second rekey of the same repository is refused while one runs
(`storageRekeyRunning`), and so is a rekey of a repository that has stored nothing yet (`storageRepoKeyMissing`).

Run a rekey on one instance only, and not while a [migration](../migrating-an-existing-installation/) runs.

## Deleting a Repository Deletes Its Keys

When a repository is deleted, its files go to the trash for the trash window (7 days by default,
`TRASH_RETENTION`). Once the window is over, Repsy deletes the repository's data keys (crypto-shredding) and records
`storage-key.shred` in the audit log. From then on no copy of its files, in the trash, in a backup or anywhere else, can
be decrypted.

## When a Key or Token Leaks

| What leaked | Risk | What to do |
| --- | --- | --- |
| **The OS link token** | Whoever holds it can get storage keys for your Repsy Cloud space and read, overwrite or delete the encrypted files there. They cannot decrypt them. | Create a new token in the Repsy Cloud panel, set it as `REPSY_CLOUD_STORAGE_TOKEN` and restart the instance, then revoke the old token. A revoked token gets no new storage key; a key already handed out stays valid until it expires, at most 24 hours. |
| **The master key or the recovery file** | Alone, nothing: the data keys it wraps are in your database. With a copy of your database, or of an encrypted database backup, whoever holds both can decrypt your files. | Rotate the master key at once. If a copy of the database or a backup may have leaked too, rekey every repository afterwards, so that the data keys in that copy no longer open your files, and keep in mind that backups made under the old key open with the old key until they are deleted. |
| **A copy of the database** | Alone, nothing: the data keys in it are wrapped by the master key. | Check that the master key did not leak with it. If it may have, rotate it and rekey every repository. |
| **The key file and the database together** (a stolen disk of a machine that keeps a generated key) | Whoever holds both can decrypt your files. | Treat it as a leak of the master key and the database. Prefer `STORAGE_ENCRYPT_KEY` from a secret, which keeps the key off the disk. |

Every rotation and rekey is recorded in the audit log of the instance, and every link token created or revoked, and every
storage key handed out, in the audit log of your Repsy Cloud account.
