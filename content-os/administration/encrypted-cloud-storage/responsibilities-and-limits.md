+++
title = "Responsibilities and Limits"
weight = 188
description = "What you keep and what Repsy keeps with encrypted Repsy Cloud storage, why Repsy cannot recover your data, and the known limits of the feature."
+++

# Responsibilities and Limits

With encrypted storage, Repsy Cloud holds only ciphertext. That is the point of the feature, and it means that some
things only you can do.

## Repsy Cannot Recover Your Data

Repsy never has the master key, the recovery file or the database of your instance. **If you lose the master key, or lose
the database and every backup of it, nobody can read your stored packages again, Repsy included.** Repsy Cloud can give
back the encrypted files, but not their content, their names or the versions they belong to.

| You keep | Repsy Cloud keeps |
| --- | --- |
| The master key, in `STORAGE_ENCRYPT_KEY` or the key file, and its recovery file offline. | The encrypted files of your instance in your account's space. |
| The database of the instance, and its backups. With `repsy-cloud`, the encrypted backups can be stored in Repsy Cloud too, but they open only with your master key. | The link tokens of your account and the record of the storage keys it handed out. |
| The OS link token, as a secret of the instance. | The usage of your space, which counts toward the disk limit of your plan. |
| The machine that runs the instance, its updates and its access control. | |

To recover a lost instance, you need the recovery file **and** a database backup; follow
[Backing Up and Restoring the Database](../backing-up-and-restoring-the-database/#restoring-on-a-new-machine). Test a
restore before you rely on it.

## What Stays Your Responsibility

- **The machine of the instance.** It holds the master key in memory and serves the decrypted packages. Encryption of the
  storage does not protect against an attacker on that machine.
- **The key file.** A generated key is kept on the local disk. Whoever gets that disk and the database can read your
  files. Give the key in `STORAGE_ENCRYPT_KEY` from a secret store to keep it apart from the data.
- **Your Repsy Cloud plan.** Over the disk limit, on the Free plan or with an unpaid invoice, the instance can still
  download but no longer upload or delete.
- **One instance per account.** Run a single instance against one Repsy Cloud account. The read cache of one instance
  does not see changes made by another, and the locks of a repository rekey hold on one node only.

## Known Limits

- **Very deep paths.** Every encrypted path segment is at least 22 characters long, and a stored path may have at most
  850 characters. A path of some 35 or more very short segments, such as a Go module path `a/b/c/...`, is refused with
  `invalidStoragePath`. Names of any length are stored.
- **Sizes are visible.** The size of each stored file, and with it the approximate size of the original, is visible to
  Repsy Cloud. See [Encryption and What Repsy Can See](../encryption-and-what-repsy-can-see/).
- **No unencrypted fallback.** When Repsy Cloud cannot be reached, files that are not in the local read cache cannot be
  read or written until it can; the instance answers `503` with `Retry-After`.
- **Turning encryption on needs a migration.** Files stored before the encryption are not served by an instance that
  encrypts. Move an existing instance with
  [Migrating an Existing Installation](../migrating-an-existing-installation/).
- **Trash after a rekey.** Files of a repository that were in the trash before a rekey can no longer be read after it.
