+++
title = "Upgrading Repsy Open Source"
weight = 170
description = "Upgrade an instance to a newer image, understand why an upgrade cannot be undone, and see what to know when you upgrade from a 26.08 release."
+++

# Upgrading Repsy Open Source

An upgrade replaces the container with one that runs a newer image. Your data stays in the database and in the storage
directory, and Repsy updates the database itself when it starts. This page gives the procedure, explains why an upgrade
cannot be undone, and lists what you need to know when you upgrade from a 26.08 release to 26.10.0 or later.

## Before you upgrade

1. **Read the notes below** for every release between yours and the one you install.
2. **Back up the database and the storage directory.** See [Persisting Data and Backups](../persisting-data-and-backups/).
   This is the only way back: the upgrade changes the database in ways an older version cannot use.
3. **Check where your package files are.** They must be in the volume, under `/app/data/storage`. If your instance runs
   without `STORAGE_BASE_PATH`, the files are in `/home/appuser/.repsy` in the container itself, and removing the
   container deletes them. Check with:

   ```bash
   docker exec repsy du -sh /app/data/storage /home/appuser/.repsy
   ```

   Your files are in the directory that has the size; the other one does not exist or is nearly empty. If your files are in `/home/appuser/.repsy`, first follow
   [Moving artifacts to the volume](../persisting-data-and-backups/#moving-artifacts-to-the-volume). An instance that
   mounted `/home/appuser/.repsy` keeps working: while `STORAGE_BASE_PATH` is still the image default, `/app/data/storage`
   is empty and `/home/appuser/.repsy` holds files, the new image keeps using `/home/appuser/.repsy` and logs a `WARN`
   at startup. Move the files, or set `STORAGE_BASE_PATH=/home/appuser/.repsy` and keep mounting it.
4. **Write down your `docker run` options** or keep your Compose file. You start the new container with the same
   options.

## The upgrade procedure

Image tags are the release versions without the leading `v`. Use a fixed version instead of `latest`, so that recreating a
container never upgrades it by accident.

```bash
docker pull repo.repsy.io/repsy/os/repsy:<new-version>

docker stop repsy
docker rm repsy

docker run -d \
  --name repsy \
  -p 8080:8080 -p 9090:9090 \
  -e STORAGE_BASE_PATH=/app/data/storage \
  -v repsy-data:/app/data \
  repo.repsy.io/repsy/os/repsy:<new-version>
```

Use the same environment variables and volumes as before. With Docker Compose, change the `image` line, then run
`docker compose pull` and `docker compose up -d`.

If you run the vulnerability scanner, upgrade it in the same step to the same release,
`repo.repsy.io/repsy/os/repsy-scanner-trivy:<new-version>`, and keep its `trivy-cache` volume. Repsy and the scanner of
different releases are not supported, see [Setting Up Vulnerability Scanning](../setting-up-vulnerability-scanning/).

When Repsy starts, it applies the database migrations that the new version needs. Then check that it is up:

```bash
docker logs repsy 2>&1 | grep "started successfully"
```

Open the web UI, sign in, and download a package to be sure.

## Rolling back

Database migrations only go forward. Repsy has no way to undo them, and an older version does not understand a database
that a newer version has migrated. Repsy does not stop you from starting the old image on it, but do not: it can
misbehave in ways that are hard to see.

To go back, restore the backup you took before the upgrade, both the database and the storage directory, and start the
old image on it. Everything written after the backup is lost. If you have to go back to an older version, this is why the
backup comes first.

## Known issue: embedded H2 stops accepting writes (up to 26.08.4)

Every release up to and including 26.08.4 (from 26.03.0) that runs on the embedded H2 database
stops accepting writes about 30 minutes after it starts. H2 was the default database of the Docker image until 26.08.0;
26.08.2 to 26.08.4 use it when `DB_URL` points to H2. An instance on PostgreSQL is not affected.

These releases ship H2 2.4.240, which has a bug (fixed in H2 2.5.250): a `CHECK (column IN (...))` constraint keeps the
database session that prepared it. The connection pool retires every connection after 30 minutes by default, and after
that every insert or update of a table with such a constraint fails with `Check constraint invalid ... The database has
been closed`. You notice it when a repository cannot be created or a login cannot be recorded, and only a restart of
the container clears it. 26.08.5 and later releases ship H2 2.5.252 and do not have the problem, so an upgrade fixes it.

If you cannot upgrade yet, set `SPRING_DATASOURCE_HIKARI_MAX_LIFETIME=2147483647` on the container, so that the pool
never retires its connections. `2147483647` milliseconds is about 24.8 days, so restart the container at least that
often. This was verified on the 26.08.4 image over a 200 second run (repository creation kept working, while with a
30 second lifetime it failed from the 20th second on); it was not run for the full 30 minutes. The reliable options are
to upgrade, or to use PostgreSQL (see [Installing with Docker and PostgreSQL](../../installation/installing-with-docker-and-postgresql/)).

## Upgrading from 26.08.x to 26.10.0 or later

These are the changes that matter to someone who runs a 26.08 release and upgrades to 26.10.0 or later. Some need an action
before the upgrade, some happen at the first start. The notes were checked against 26.08.2, 26.08.3 and 26.08.4, which
share the same database schema and the same defaults. If you run an older release, check its defaults for `DB_URL` and
`STORAGE_BASE_PATH` before you upgrade.

You can upgrade from any of these releases directly to the current release: there is no release you have to install in
between. If your instance has [NuGet versions with build metadata](#nuget-versions-with-build-metadata), do it before
release 27.03: the job that moves them is to be removed in about that release.

### Set `DB_URL` if you use PostgreSQL

Earlier releases also read `DB_HOST`, `DB_PORT` and `DB_DATABASE` to build the PostgreSQL address. They are not read any
more: set `DB_URL` instead, for example `DB_URL=jdbc:postgresql://repsy-postgres:5432/repsy`.

This matters more than it looks: the Docker image now defaults to the embedded H2 database, so a container that has no
`DB_URL` starts on a **new, empty H2 database** instead of your PostgreSQL. You would see a fresh instance with a new
admin user. Nothing is lost, but stop it, set `DB_URL` and start again. To help, Repsy logs a `WARN` at startup that names
the removed variables and suggests a `DB_URL`, whenever any of them is set, whatever `DB_URL` is. It does not refuse to
start.

### Remove `DB_CLOSE_ON_EXIT=FALSE` if you use H2

This concerns an instance on the embedded H2 database whose `DB_URL` contains `;DB_CLOSE_ON_EXIT=FALSE`. The Docker image
had it in its default address up to 26.08.0, the example of the project had it up to 26.08.5, and so did the Helm chart
in its H2 mode. With this option an ordinary `docker stop` or restart loses recent changes, such as new users and
packages that were just published. PostgreSQL is not affected.

Do both of these **before** you stop the old container:

- Remove the option from your `DB_URL`, for example
  `jdbc:h2:file:/app/data/repsy;MODE=PostgreSQL;DB_CLOSE_DELAY=-1`. This also works on the 26.08 releases.
- Give the container time to close the database. Docker kills a container after 10 seconds: use `docker stop -t 120 repsy`,
  `stop_grace_period: 120s` in Compose, or `terminationGracePeriodSeconds` in Kubernetes.

A crash can still lose changes on H2. Use PostgreSQL for data you cannot afford to lose.

### Passwords are upgraded transparently on login

A 26.08 release stores passwords as salted SHA-256 hashes. 26.10.0 and later releases store them with BCrypt. The upgrade
does not reset any password: old passwords keep working for the panel and for package clients (Maven, npm, Docker,
PyPI, Cargo, NuGet, Ruby, Go). Each account's legacy SHA-256 hash is converted to BCrypt when the account signs in
for the first time after the upgrade.

**What you need to know:**

- **No password reset.** All passwords work on the first try after the upgrade.
- **Automatic upgrade to BCrypt.** On the first successful sign-in of each account, the legacy hash is replaced with a
  BCrypt hash. The password does not change; the hash algorithm does.
- **Accounts that have not signed in yet.** They keep the legacy hash until they sign in. A later release will retire the
  legacy check and reset the password of any account that has not signed in by then. To avoid a reset later, ask each
  account holder to sign in once before that release ships.
- **Deploy tokens are unaffected.** They keep working throughout the upgrade and after.
- **Emergency access still works.** The forgotten-password recovery (creating a marker file) still works if you lose
  administrator access. See [Recovering a Lost Password](../recovering-a-lost-password/).

### Docker manifests are stored by digest

The way Repsy stores Docker manifests changed. Earlier releases stored a manifest as a child of a tag, so pushing a tag
again overwrote the manifest and the previous one could no longer be pulled by its digest. Now a manifest is stored once
per image and digest, and a tag only points to it.

- The database migration converts the records. Among other things, tags that only existed as bookkeeping for digests
  (`sha256:...` or `sha512:...` tags) are removed. Their manifests stay and can be pulled by digest.
- A background job renames the stored manifest files to `manifests/<digest>` and records the `sha512` digest of each. It
  starts ten minutes after Repsy starts and repeats daily (`DOCKER_MANIFEST_LAYOUT_REPAIR_*`). It can be interrupted and
  resumes where it stopped. Until a manifest has been renamed, Repsy serves it from its old file name, so pulls keep
  working during and after the upgrade.
- The job reports at `INFO` level, which is shown by default for this job:
  `Docker manifest layout repair: N repaired, N left as they are (no file matches their digest), N failed and will be
  retried`. A manifest whose file is missing or does not match its digest is logged at `WARN` and left untouched.
- Pushing a tag again, or deleting a tag, now keeps the old manifest and its layers on disk until you run **Delete Untagged
  Manifests** in the repository settings, so a repository can grow faster than before. See
  [Managing Docker Tags and Manifests](../../docker/managing-docker-tags-and-manifests/).
- Let the job finish before you upgrade again: the migration leaves a column that a later release may require to be filled.

**This step cannot be undone.** Once the manifest files are renamed, the previous version can no longer read them, and it
cannot push against the migrated database either. Take a backup first.

### Helm manifests are rewritten (PostgreSQL only)

On PostgreSQL, earlier releases stored the manifest of an OCI Helm chart (`helm_oci_manifest.content`) as a large object,
and kept only its number in the column. The database migration V0028 rewrites each such row to hold the manifest itself
and removes the large object of every row it converts. Large objects of rows that were deleted before the migration are
not tracked anywhere, so they stay in `pg_largeobject`. They only take space, and the PostgreSQL tool `vacuumlo` removes
them. Take a backup before you run it. The embedded H2 database needs nothing.

### Helm charts stored under another name

An OCI push whose repository name differs from the `name` in `Chart.yaml` is now refused with `400` (`chartNameMismatch`).
Manifests that an earlier release stored under such a name are moved to the name of the chart when Repsy starts. When the
chart already has another manifest under the same tag, Repsy leaves both in place and logs a `WARN`. The progress of this
job is logged at `INFO`, which is hidden by default: set `LOGGING_LEVEL_IO_REPSY=INFO` to see it.

### NuGet versions with build metadata

NuGet ignores build metadata when it compares versions: `1.0.0+a` and `1.0.0` are the same version. Repsy now stores a
pushed `1.0.0+a` as `1.0.0`, and moves the versions that an earlier release stored with build metadata when it starts. A
version that fails is tried again at the next start.

When `1.0.0` already exists next to `1.0.0+a`, Repsy cannot know which of the two is the right one. It leaves both and logs
the repository, the package and the version at `WARN` on every start. Until you decide, a request for `1.0.0+a` gets the
files of `1.0.0`. Compare the two, then:

- to keep `1.0.0`, delete the `1.0.0+a` entry in the web UI;
- to keep the other one, delete `1.0.0` in the web UI and restart Repsy, which then moves `1.0.0+a` to `1.0.0`.

If there is no `1.0.0+a` entry, deleting `1.0.0+a` deletes `1.0.0`, because they are one version.

The job is to be removed in about release 27.03. An instance that skips every release that has it keeps its versions with
build metadata, and they are not served.

### The trash is emptied for the first time

Earlier releases moved deleted files into a `trash` folder and never removed them. 26.10.0 and later releases empty it.
The first run, 15 minutes after start, permanently deletes everything in the trash that is older than `TRASH_RETENTION`
(seven days by default). If you want to keep those files, copy the `trash` folders away before you upgrade, or start
with `TRASH_CLEANUP_ENABLED=false`. See [Managing Storage and Cleanup](../managing-storage-and-cleanup/#the-trash).

### Deploy tokens are stored as hashes

Deploy tokens are now stored as SHA-256 hashes, and the migration converts the existing ones. Tokens you already hand out
keep working. Repsy shows a token only once, when you create or rotate it, and cannot show it again. If a token was lost,
rotate it. On PostgreSQL the migration runs `CREATE EXTENSION IF NOT EXISTS
pgcrypto`, so the database user must be allowed to create that extension, or an administrator of the database creates it
beforehand.

### Rules for usernames

Usernames of new accounts, and of accounts that an administrator edits or that a user renames, must be 3 to 25 lowercase
letters, digits, `_` or `-`, and the names Repsy reserves for its own use are refused. Existing accounts with other names
keep working. See [Managing Users](../managing-users/#rules-for-usernames-and-passwords).

### Go module paths keep their case

Go module paths were stored in lowercase, so `example.com/Foo` and `example.com/foo` were the same module. They are now
kept as published, and the two are different modules, as in the Go tools. Modules that were published before keep working:
a lookup that finds nothing under the exact spelling tries the lowercase spelling once. No action is needed.

### Changes that can affect clients and scripts

- **The Basic authentication realm is now `Repsy`.** It used to be `Repsy Managed Repository`. Apache Ivy and sbt look up
  credentials by realm, so their configuration must use `Repsy`.
- **Removing packages with a client needs the right to manage the repository.** `npm unpublish` and the delete request of the
  classic Helm API are refused with `401` for every deploy token, and for a user who is neither an administrator nor in
  a [team](../managing-teams/) with `MANAGE` on the repository. A CI job that does this needs the account of such a user.
  `npm deprecate`, `npm dist-tag`, `cargo yank`, `gem yank` and unlisting a NuGet package still need write access only.
- **Only administrators create repositories.** A `USER` who tries gets `403`.
- **Everybody signs in to the web UI once more** after the upgrade. A session of the web UI now ends after 24 hours at
  most, and changing a password or a username ends the `docker login`, `npm login` and `cargo login` tokens of that user.
- **The tokens of the web UI and of package clients are separate.** The package endpoints refuse a token of the web UI, and
  the panel API refuses a token of `npm login`, `docker login` or `cargo login`.
- **The scanner needs its API key.** The scanner does not start without `SCANNER_API_KEY`, and Repsy with
  `SECURITY_SCANNER=enabled` does not start without `TRIVY_SCANNER_API_KEY`. Set the same secret on both before you upgrade.
- **A bearer credential is no longer read from the `?token=` query parameter.** Only the `Authorization` header counts.
  No supported package manager sends the parameter.
- **Failed logins are limited and successful password checks are cached.** A client that sends wrong credentials is
  answered with `429` after 20 failures in a minute, and a client that keeps failing is banned for an hour. Behind a
  reverse proxy, check that Repsy trusts it, or all clients share one count. See [Authenticating from
  CI](../authenticating-from-ci/) and [Running Behind a Reverse Proxy](../running-behind-a-reverse-proxy/).
- **The web UI sends a Content-Security-Policy header, and the API allows no other origin by default.** The web UI can no
  longer be shown in a frame. Earlier releases allowed a browser page from any origin to call the API with credentials.
  With `APP_ALLOWED_ORIGINS` empty, the API is now same-origin only and sends no CORS headers. This changes nothing for
  the Docker image as it is normally run, where the web UI and the API share an origin. It breaks a web UI that is served
  from another origin than the API (for example with `API_BASE_URL` set to another host, or a web UI hosted elsewhere): set
  `APP_ALLOWED_ORIGINS` to the origin of the web UI, for example `https://panel.example.com`, before you upgrade. See
  [Security Headers and CORS](../security-headers-and-cors/).
- **The package port sends no CORS headers, and the security headers are new.** Only the port of the web UI and its API
  answers cross-origin requests. Both ports send `X-Content-Type-Options: nosniff`, and the port of the web UI and its
  API also sends `Referrer-Policy` and `X-Frame-Options`. `Strict-Transport-Security` is sent only if you set
  `APP_HSTS_MAX_AGE`. See [Security Headers and CORS](../security-headers-and-cors/#other-security-headers).
- **Uploads are checked more strictly.** Repsy refuses uploads that earlier releases accepted, for example Maven files
  outside the artifact layout and POMs whose group id does not match their path (both answered with `400`). See the pages
  of the package formats.
- **A request that loses a concurrent update gets `503` with `Retry-After`** on the package port. Package managers try again
  by themselves; a script of your own has to.
- **NuGet search leaves out versions that need SemVer 2.0.0** unless the client sends `semVerLevel=2.0.0`, as NuGet clients do.
- **The API of the web UI changed**, see [the next section](#changes-of-the-panel-api).

### Changes of the panel API

The API of the web UI is in beta, and 26.10.0 changed it in ways that break scripts written for a 26.08 release. The
current routes are in the [API reference](../../api-integration/api-reference/).

| Before | Now |
| --- | --- |
| `GET /api/repos/{type}/info` and `/count` | `GET /api/repos?type=` and `GET /api/repos/counts` |
| `POST /api/repos/{type}` | `POST /api/repos` with `type` in the body |
| `PUT /api/repos/{repo}/deploy-tokens/{id}` to rotate a token | `POST /api/repos/{repo}/deploy-tokens/{id}/actions/rotate` |
| npm routes with `package` between the repository and the name | `/api/npm/packages/{repo}/{package}/versions` and `/tags`; scoped packages under `/api/npm/scopes/{repo}/{scope}/packages/{package}` |
| `/api/docker/images/blobs/...` and `/manifests/...` to clean up | `DELETE /api/repos/{repo}/docker/orphan-layers` and `/untagged-manifests` |
| `GET /api/go/modules/{repo}/search` | `GET /api/go/modules/{repo}?q=` |
| List filters `name`, `query`, `search`, `version`, `groupName`, `artifactName` | `q`. **The old names are ignored, so the list comes back unfiltered.** |
| Deploy token fields `read_only`, `expiration_date` | `readOnly`, `expirationDate`. The old names are refused with `400`. |
| A failed sign-in or a bad token answers `403` | `401` |
| A signed-in user who is not an administrator gets `401` | `403` |
| A field left out of `PUT .../settings` is reset to `false` | It keeps its value |

Many answers of the npm, Docker and Go routes no longer have the `msgId` and `data` envelope, and their deletes answer
`204`. Lists return at most 100 rows per page.

### What later releases added

| Release | What is new |
| --- | --- |
| 26.11.0 | Clients that send probes are banned, see [The probe ban](../authenticating-from-ci/#the-probe-ban). Try it with `PROBE_THROTTLE_MODE=observe` first if unusual clients use your instance. |
| 26.12.0 | [Teams](../managing-teams/), the [audit log](../../getting-started/audit-log/) and [retention policies](../../getting-started/retention-policies/). |
| 26.12.1 | [Single sign-on](../single-sign-on/). |
| 26.12.2 | [Encrypted Repsy Cloud storage](../encrypted-cloud-storage/) and encrypted database backups. |
| 26.12.3 | [Proxy repositories](../../repositories/configuring-repository-settings/#proxies). |

### New settings

26.10.0 adds settings you may want to know about: `REPO_BASE_URL` and `API_BASE_URL`, the upload size limits,
`TRASH_RETENTION`, the cleanup jobs, `PASSWORD_RESET_MARKER_DIR`, `APP_ALLOWED_ORIGINS`, `APP_HSTS_MAX_AGE` and the `APP_CSP_*` settings, and
the `AUTH_THROTTLE_*` and `BASIC_AUTH_CACHE_*` settings. They are described in the pages of this section.

The vulnerability scanner is published as an image of its own, `repo.repsy.io/repsy/os/repsy-scanner-trivy`, with the same
tags as Repsy. [Setting Up Vulnerability Scanning](../setting-up-vulnerability-scanning/) describes it, and the new
settings of the scanner and of the `npm audit` lookup.

The remaining database migrations of the release add tables, columns and indexes for new features, and remove the `searchable` setting of repositories, which had no effect.
