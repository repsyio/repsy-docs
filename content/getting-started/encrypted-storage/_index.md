+++
title = "Encrypted Storage for Repsy Open Source"
weight = 147
chapter = true
description = "Store the packages of a self-hosted Repsy Open Source instance in Repsy Cloud, encrypted with a key that only you hold, and manage its link tokens."
+++

# Encrypted Storage for Repsy Open Source

If you run Repsy Open Source yourself, it can keep its package files in Repsy Cloud instead of on its own disk. Your
instance encrypts every file, and every file and directory name, before it sends it, with a master key that only you
hold. Repsy Cloud stores the encrypted files and never sees their content, their names or your key.

You keep the web UI, the users, the database and the package protocols on your own machine; Repsy Cloud gives you
off-site storage that it cannot read.

## What You Get

- **Encryption on your side.** Content is encrypted with AES-256-GCM (Tink `AES256_GCM_HKDF_1MB`), names with
  AES-256-SIV, under a data key per repository that your master key wraps. The master key never leaves your instance.
- **No bytes through Repsy's servers.** Your instance exchanges its link token for a storage key that is valid for 24
  hours and reaches only your account's space, then reads and writes the storage directly.
- **Encrypted database backups.** Your instance backs up its own database on a schedule, encrypted with a key derived
  from your master key, and can restore it on a new machine.
- **A record of access.** Every link token created or revoked, and every storage key handed out, is recorded in your
  [audit log](../audit-log/), without the key itself.

What Repsy can still see, such as the number and size of the stored files and when they were written, is listed in the
Repsy Open Source documentation, together with the setup, the key management and the migration of an existing
instance.

## Plans and Usage

Encrypted storage is included in every paid plan (Pro, Popular and Enterprise); it is not available on the Free plan. See
the [pricing page](https://repsy.io/pricing).

- **Usage.** The encrypted storage counts toward the **disk usage** limit of your plan. Repsy Cloud measures it once a
  day, and the **Storage** section of your billing page shows it as **Encrypted Storage**, part of the disk usage.
- **Over the limit, on the Free plan or with an unpaid invoice,** Repsy Cloud hands out read-only storage keys: your
  instance can still download everything, but uploads stop until you are back within your plan. Because a storage key
  lives up to 24 hours, the change can take that long to reach your instance.
- **Organizations.** An organization's link token stores the files in the organization's space, which counts toward
  the organization's plan, not its Owner's.

## OS Link Tokens

An OS link token (`rsl-...`) connects one Repsy Open Source instance to your account. Run one instance per account or
organization.

| Task | How |
| --- | --- |
| **Create a token** | Open **Settings**, **Encrypted storage**. Give the token a name, such as the host of the instance, and choose **Create token**. The token is shown once: copy it and set it on the instance as `REPSY_CLOUD_STORAGE_TOKEN`. |
| **Create a token for an organization** | Open the organization's settings, **Encrypted storage**. Only an Owner of the organization can create and revoke its tokens. |
| **See when a token was used** | The list shows each token's name, when it was created and when it was last used. |
| **Revoke a token** | Choose **Revoke** next to it. The instance gets no new storage key with it; a key it already has stays valid until it expires, at most 24 hours. |

Creating a token needs a paid plan. Listing and revoking work on every plan, so you can still clean up after a
downgrade. Link tokens do not expire: revoke the ones you no longer use.

## Responsibilities

Repsy never has your master key or your instance's database. **If you lose the master key, or the database and every
backup of it, nobody can read your stored packages again, Repsy included.** Keep the recovery file of the master key
offline, apart from the instance and its backups, and test a restore before you rely on it.
