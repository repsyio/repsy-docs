+++
title = "Encryption and What Repsy Can See"
weight = 185
description = "The algorithms that encrypt package files, their names, the keys and the database backups, and what Repsy Cloud can and cannot learn from what it stores."
+++

# Encryption and What Repsy Can See

The instance encrypts on its own machine, before anything is sent to Repsy Cloud, and decrypts after it has read a file
back. Repsy Cloud only stores what it receives and hands out storage keys; it never holds a key that decrypts your files.

## Algorithms

| What | How it is protected |
| --- | --- |
| **Content of a package file** | Tink `AES256_GCM_HKDF_1MB` streaming AEAD: AES-256-GCM in segments of 1 MiB, with a key per file derived (HKDF) from the repository's data key and a random salt. Every segment is authenticated and the last one is marked, so a changed, reordered or truncated file is refused. A header in front of each file (format version, algorithm, id of the data key) is authenticated too. A ranged download decrypts only the segments it covers. |
| **File and directory names** | AES-256-SIV per path segment, with a key derived (HKDF-SHA-256) from the repository's data key, and the parent directory as associated data, so the same name in two directories (`1.0.0`, `maven-metadata.xml`) is stored under two different names. Names are encoded as base64url. A name too long for its encrypted form is stored under `~` and a 44-character keyed hash (HMAC-SHA-256), with its encrypted name in a small `.name` object beside it. |
| **Repository data key** | One per repository, kept in the database, wrapped by the master key with AES-256-GCM. |
| **Master key** | At least 16 bytes (32 when generated). Never sent to Repsy Cloud and never stored in the database. Identified by a key id derived from it with HMAC-SHA-256. |
| **Database backup** | Tink `AES256_GCM_HKDF_1MB` streaming AEAD with a key derived from the master key (HKDF-SHA-256). See [Backing Up and Restoring the Database](../backing-up-and-restoring-the-database/). |
| **Temporary files** | Uploads that are spooled to the local disk while they are received, and the local read cache, are encrypted with AES-256 under a random key held in memory only, and deleted afterwards. |
| **In transit** | The instance reaches the storage and the Repsy Cloud API over HTTPS. |

The storage bucket in Repsy Cloud is also encrypted at rest by the storage provider. That is a second layer, which Repsy
does not rely on: your files are already ciphertext when they arrive.

## What Repsy Cloud Can and Cannot See

| | Repsy Cloud cannot see | Repsy Cloud can see |
| --- | --- | --- |
| **Content** | The content of any package file, any metadata file, or the database backup. | Nothing of the content. |
| **Names** | Package names, versions, file names and directory names. Repository names. | The id of each repository (a random UUID, not its name) and its package type (Maven, npm, Docker and so on), because they form the first parts of the stored path. The shape of the tree below it: how many files and directories, how deep, and which encrypted names sit in the same directory. |
| **Sizes** | Exact sizes are not hidden. | The size of each stored file. The overhead of the encryption is small and fixed (a header, a salt and 16 bytes per 1 MiB segment), so the size of the original file can be worked out closely. The total size counts toward the disk limit of your plan. |
| **Times** | | When each file was written, and when it was deleted (deleted files go to a trash path that carries the date). Until a later release encrypts it, that trash path shows the repository type and the time of deletion in plain text; the file's name stays encrypted. When the instance asked for a storage key, and from which address. Treat the times and the addresses of reads and writes as visible to the storage and to Repsy. |
| **Keys** | The master key, the repository data keys and the recovery file. | The link token's name and when it was last used. The storage keys it handed out, which reach only your space and decrypt nothing. |

The users, teams, access rules, audit log and package metadata of the instance stay in its own database and are not sent
to Repsy Cloud, except inside an encrypted database backup when it is stored there.

## What This Protects Against

- **A leak of the storage.** Whoever gets the stored files, from Repsy Cloud, from its storage provider or from a stolen
  storage key, gets ciphertext under random-looking names.
- **Changes to the stored files.** A file that was altered or cut short does not decrypt: the instance refuses it
  instead of serving it. The content of a file is not bound to its stored name, because a rename moves no bytes, so two
  files of the same repository swapped in the storage would still decrypt.

It does not protect against an attacker on the machine of the instance itself, which holds the master key in memory, nor
against a stolen disk of a machine that keeps a generated key file next to its database. See
[Responsibilities and Limits](../responsibilities-and-limits/).
