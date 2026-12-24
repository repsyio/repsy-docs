+++
title = "Setting Up Encrypted Storage"
weight = 183
description = "Start an instance on encrypted Repsy Cloud storage: create the link token, run the repsy-s3 image with Docker or Helm, and set up the master key."
+++

# Setting Up Encrypted Storage

This page starts a **new** instance on encrypted Repsy Cloud storage. To move an instance that already stores packages,
follow [Migrating an Existing Installation](../migrating-an-existing-installation/) instead: an instance that switches to
encrypted storage without migrating sees none of its old files.

{{< steps >}}
### Create an OS link token in Repsy Cloud

Sign in to the Repsy Cloud panel and open **Settings**, **Encrypted storage** (for an organization: the organization's
settings, **Encrypted storage**; you must be an Owner). Give the token a name, such as the host name of the instance,
and choose **Create token**. The token starts with `rsl-` and is shown once: copy it now.

### Keep the secrets out of your files

The instance needs the link token, and preferably the master key, from its environment. Put both into a secret store of
your platform rather than a file you share. Generate a master key with:

```bash
openssl rand -base64 32
```

You can skip this and generate the master key in the web UI in the last step instead; see
[Managing the Master Key](../managing-the-master-key/) for the difference.

### Start the `repsy-s3` image

Run the `repsy-s3` image with `STORAGE_BACKEND=repsy-cloud` and the link token, as shown below for Docker and for Helm.
Encryption is always on with this backend: `STORAGE_ENCRYPTION_ENABLED` does not need to be set.

### Set up the master key

Sign in as an `ADMIN` and open **Storage encryption** in the sidebar. With `STORAGE_ENCRYPT_KEY` set, the page shows the
key as **Active**. Without it, choose **Generate master key**, download the recovery file and type back the checksum it
states. Until the key is active, every read and write of a package file answers `503` with the error
`storageEncryptionSetupRequired`.

### Push a package

Create a repository and push a package as usual. The file is stored encrypted in Repsy Cloud. Its usage shows on the billing page
of the Repsy Cloud panel, as part of the disk usage, once Repsy Cloud has measured it; it measures once a day.
{{< /steps >}}

## With Docker

```bash
docker run -d --name repsy \
  -p 8080:8080 -p 9090:9090 \
  -v repsy-data:/app/data \
  -e STORAGE_BACKEND=repsy-cloud \
  -e REPSY_CLOUD_STORAGE_TOKEN="$REPSY_CLOUD_STORAGE_TOKEN" \
  -e STORAGE_ENCRYPT_KEY="$STORAGE_ENCRYPT_KEY" \
  -e OS_APP_JWT_SECRET="$OS_APP_JWT_SECRET" \
  repo.repsy.io/repsy/os/repsy-s3:<image-tag>
```

`<image-tag>` is the Repsy Open Source release, such as the tag you would use for the `repsy` image. Keep the volume on
`/app/data`: it still holds the embedded H2 database (if you use it), the key file of a generated master key and the
password-reset directory. Only the package files move to Repsy Cloud.

The same settings work in Docker Compose under `environment:` of the `repsy` service, with the image replaced as above.

## With Helm

The chart has no dedicated values for the encrypted storage. Use the `repsy-s3` image and pass the settings with
`extraEnv`, taking the secrets from a Kubernetes Secret:

```bash
kubectl create secret generic repsy-cloud-storage \
  --from-literal=REPSY_CLOUD_STORAGE_TOKEN="$REPSY_CLOUD_STORAGE_TOKEN" \
  --from-literal=STORAGE_ENCRYPT_KEY="$STORAGE_ENCRYPT_KEY"
```

```yaml
image:
  repository: repo.repsy.io/repsy/os/repsy-s3

extraEnv:
  - name: STORAGE_BACKEND
    value: repsy-cloud

extraEnvFrom:
  - secretRef:
      name: repsy-cloud-storage
```

The image tag defaults to the chart's application release, which is also the tag of the `repsy-s3` image. Keep
`persistence` enabled for the database and the other files of `/app/data`.

On Kubernetes, give the master key in `STORAGE_ENCRYPT_KEY` as above rather than generating it in the web UI. A generated
key is kept in a key file on the volume, and Repsy refuses to start when the group or others may read that file. The
chart mounts the volume with an `fsGroup` (`podSecurityContext`), and Kubernetes can give the group access to the files
of such a volume when it mounts it again.

## Settings

| Variable | Default | Description |
| --- | --- | --- |
| `STORAGE_BACKEND` | `file-system` | `repsy-cloud` stores the package files in Repsy Cloud, encrypted. Needs the `repsy-s3` image. |
| `REPSY_CLOUD_STORAGE_TOKEN` | Empty | The OS link token (`rsl-...`) of the Repsy Cloud account. Without it, Repsy does not start with `repsy-cloud`. Never logged. |
| `REPSY_CLOUD_URL` | `https://api.repsy.io` | The Repsy Cloud API the instance asks for its storage keys. Leave it as it is. |
| `STORAGE_ENCRYPT_KEY` | Empty | The master key: base64 of at least 16 random bytes. Wins over the key file. See [Managing the Master Key](../managing-the-master-key/). |
| `STORAGE_ENCRYPT_KEY_FILE` | `${STORAGE_BASE_PATH}/keys/storage-master-key.txt` | Where a master key generated in the web UI is kept, on the local disk only. |
| `REPSY_STORAGE_CACHE_MAX_SIZE` | `1GB` | The local read cache: files read from Repsy Cloud are kept on the local disk, encrypted again with a key held in memory only, so a repeated download does not go to Repsy Cloud. `0` turns it off. The cache is empty after every restart. |

The timing of the key refresh (`os.app.storage.repsy-cloud.*`) needs no change.

## When Repsy Cloud Refuses or Is Unreachable

| Situation | What the instance does |
| --- | --- |
| The Repsy Cloud account is over its disk limit, on the Free plan, or has an unpaid invoice | Repsy Cloud hands out a **read-only** storage key. Downloads go on; every upload and delete answers `403` with the error `diskUsageExceeded`. Because a key lives up to 24 hours, the change can take that long to show in either direction. |
| Repsy Cloud cannot be reached, or refuses the link token (revoked, unknown) | Files in the read cache are still served. Every other read and write answers `503` with `Retry-After`, and the log says why. The instance never falls back to storing anything unencrypted. |
| The master key is not set up yet | Every read and write answers `503` with `storageEncryptionSetupRequired`. |

The web UI, the users and the metadata of packages stay available in all these cases, because they are served from the
local database.
