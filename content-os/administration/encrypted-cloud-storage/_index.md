+++
title = "Encrypted Repsy Cloud Storage"
chapter = true
weight = 182
description = "Keep the package files of the instance in Repsy Cloud, encrypted by the instance with a key that only you hold: how it works and what you need."
+++

# Encrypted Repsy Cloud Storage

Repsy Open Source can keep its package files in Repsy Cloud instead of on its own disk. The instance encrypts every
file, and every file and directory name, before it leaves the machine, with a master key that only you hold. Repsy Cloud
stores the encrypted files and never sees their content, their names or the key.

You keep running the instance yourself: its web UI, its database, its users and its package protocols stay on your
machine. Only the storage of the package files moves to Repsy Cloud.

## How It Works

| Part | Where it is | What it does |
| --- | --- | --- |
| **Repsy Open Source** | Your machine | Serves the web UI and the package protocols, encrypts on write and decrypts on read. It runs as the `repsy-s3` image, which carries the Repsy Cloud storage plugin, with `STORAGE_BACKEND=repsy-cloud`. |
| **Master key** | Your machine, or a secret of yours | Wraps the data key of every repository. It is generated in the web UI or given in `STORAGE_ENCRYPT_KEY`, and it never leaves the instance. |
| **Recovery file** | Offline, with you | Holds a copy of the master key. A new installation reads the old files with it. |
| **Database** | Your machine | Holds the repositories, versions, users and the wrapped data keys. |
| **OS link token** | Created in Repsy Cloud, set on the instance | Identifies your Repsy Cloud account (`rsl-...`). The instance exchanges it for a short-lived storage key. |
| **Encrypted storage** | Repsy Cloud | Stores the encrypted files under your account's own space. Its usage counts toward the disk limit of your Repsy Cloud plan. |

When the instance needs to read or write a file, it asks Repsy Cloud for a storage key with its link token. Repsy Cloud
answers with a key that is valid for 24 hours and reaches only your account's space, and the instance then talks to the
storage directly: the files never pass through a Repsy Cloud server. The instance asks for a new key 30 minutes before
the old one expires, so a key change fails no request.

## What You Need

- **A paid Repsy Cloud plan.** The link token is created on the **Encrypted storage** page of the Repsy Cloud panel,
  for your own account or for an organization you own. See
  [Encrypted Storage for Repsy Open Source](https://docs.repsy.io/getting-started/encrypted-storage/) in the Repsy Cloud
  documentation.
- **The `repsy-s3` image** of a Repsy Open Source release that contains the storage encryption, instead of the `repsy`
  image. The plugin is built for each release and carries the same tag.
- **A place for the recovery file** apart from the instance, its database and its backups.
- **One instance per Repsy Cloud account.** The instance keeps a local cache of what it read and does not see changes
  that another instance makes in the same space.

## In This Section

- [Setting Up Encrypted Storage](setting-up/) starts a new instance on encrypted Repsy Cloud storage, with Docker or
  with Helm.
- [Managing the Master Key](managing-the-master-key/) covers the generated key and its recovery file,
  `STORAGE_ENCRYPT_KEY`, rotation, rekeying a repository, and what to do when a key or token leaks.
- [Encryption and What Repsy Can See](encryption-and-what-repsy-can-see/) lists the algorithms and what Repsy Cloud can
  and cannot learn from what it stores.
- [Migrating an Existing Installation](migrating-an-existing-installation/) copies the files of an instance that stores
  them on its disk or in S3 to encrypted storage.
- [Backing Up and Restoring the Database](backing-up-and-restoring-the-database/) keeps an encrypted copy of the
  database, which you need together with the master key to recover the instance.
- [Responsibilities and Limits](responsibilities-and-limits/) states what Repsy can and cannot do for you, and the
  limits of the encrypted storage.
