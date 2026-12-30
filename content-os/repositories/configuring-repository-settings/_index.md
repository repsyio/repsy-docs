+++
title = "Configuring Repository Settings"
weight = 176
description = "Go through every section of the repository settings page: visibility, version policy, proxies, deploy tokens and deleting a repository."
+++

# Configuring Repository Settings

Every repository has a settings page in the web UI. This page goes through its sections in the order the page shows them,
says what each one changes for the people and tools that use the repository, and lists which sections exist for which
package format.

Only administrators, and the members of a [team](../../administration/managing-teams/) with the `MANAGE` permission on
the repository, can open the settings page. Any other user with the `USER` role does not see the **Settings** button,
and is sent back to the repository list when they open the address of a settings page. See
[Roles and access](../../administration/managing-users/#roles-and-access).

To open the settings of a repository, use either of these:

- On the **Repositories** page, open the menu (⋮) of the repository's row and click **Settings**. Only administrators
  have this menu.
- In a repository, click **Settings** next to **Configure**.

The address of the page is `/<repo-name>/settings`.

## Which Settings Apply Immediately

Most sections apply the moment you use them, and a message confirms the change. There is no
**Save** button for **Visibility**, **Package Override**, **Version Policy**, **Vulnerability Scanning**, **SBOM**,
**Version Allowance**, **Pull by Digest Only** and the switches of **PGP Signature Key Stores** and **Proxies**: flipping
the switch or choosing another option saves it. The exceptions are the **Description**, the advanced settings of an
upstream and the rules of a retention or cleanup policy, which have a save button, and **Rename**, **Delete Repository**,
**Clear Cache** and the Docker cleanup actions, which ask for a confirmation first.

{{< figure src="os/repositories/repository-settings/settings-overview.png" alt="The repository settings page showing the visibility and package override options." caption="The top of the settings page of a Maven repository: **Visibility**, **Package Override** and **Version Allowance**." >}}

## Visibility

The **Visibility** switch makes the repository **Public** or **Private**.

| Setting | What clients see |
| --- | --- |
| **Public** | Anyone who can reach the package port can download from the repository, without credentials. |
| **Private** (the default of a new repository) | Every request needs credentials: the user name and password of a user account, a personal access token, or a deploy token. Without them the repository answers `401`. |

- Publishing needs credentials in both cases. A public repository is never open for anonymous uploads.
- The change is immediate. Switching a repository to **Private** stops every client that reads it without credentials, for
  example a build job that used to download from it anonymously, on its next request.
- "Private" means "sign-in required", not "limited to certain users": every user account of the instance can read and
  write every repository. See [Understanding Public vs Private](../../getting-started/understanding-public-vs-private/).
- The web UI always asks for a sign-in, also for a public repository. Visibility is about the package clients on the
  package port.

## Package Override

The **Package Override** switch decides what happens when a client uploads something that already exists. It is labelled
**Allow** (the default of a new repository) and **Deny**.

- **Allow:** the upload replaces what was stored.
- **Deny:** the upload is refused and nothing changes.

What counts as "the same" depends on the package format:

| Format | What an upload of the same thing is |
| --- | --- |
| Maven | A file of a release version that is already stored. A SNAPSHOT deploy is never an override: Maven, Gradle and sbt 2 write new timestamped files with every deploy, and sbt 1 and Apache Ivy replace the literal `-SNAPSHOT` files. See [Maven Upload Rules](../../maven/maven-upload-rules/#package-override). |
| npm | A version of a package that already exists. |
| PyPI | A file with a name that already exists. See [Publishing a Python Package with Twine](../../pypi/publishing-a-python-package-with-twine/#uploading-a-version-again). |
| NuGet | A version of a package that already exists. With **Allow**, the new package replaces the stored one. |
| Ruby | A version of a gem that already exists. |
| Helm | A chart version that already exists, pushed the classic way or as an OCI artifact. |
| Docker | A tag that already exists and points at another image. With **Allow** the tag moves to the new image and the old image stays pullable by its digest. See [Managing Docker Tags and Manifests](../../docker/managing-docker-tags-and-manifests/). |

The error message and the HTTP status that a client gets on a refused upload differ between formats, so each format's
publishing page lists the one for that format.

**Cargo and Go repositories have no Package Override section.** Both formats are immutable: a version that exists is
never replaced, whatever the settings say. The settings API does not list `allowOverride` for them either, and a request that
sets it is answered as usual (`200`) and changes nothing.

Turning **Deny** on does not change what is already stored. Deleting a version removes it, and after that you can publish
the same version again, also with **Deny**.

## Version Policy

**Version Policy** restricts the names of new versions. It exists for every package format. Existing versions are never
checked.

| Choice | What can be uploaded |
| --- | --- |
| **Any** (the default) | Any version name. |
| **SemVer** | [Semantic Versioning](https://semver.org) versions, such as `1.2.3` or `2.0.0-rc.1`. `1.0` and `v1.2.3` are refused. |
| **CalVer** | Versions in the [CalVer](https://calver.org) format that you enter, such as `YYYY.0M.MICRO`. The parts are `YYYY`, `YY`, `0Y`, `MM`, `0M`, `WW`, `0W`, `DD`, `0D`, `MAJOR`, `MINOR`, `MICRO` and `MODIFIER`, separated by `.`, `-`, `_` or `+`. A month, week or day has to be in its range. |
| **Regex** | Versions that the regular expression you enter matches in full. It uses the RE2 syntax and has up to 255 characters. |

**Any** and **SemVer** apply at once. A format or an expression is saved when you press Enter or leave the field.

- A refused upload is answered with `403` and `versionPolicyViolated`: `The version does not follow the version policy of
  this repository.`
- Only new versions are checked. A new upload of an existing version, a yank and content from an [upstream](#proxies) are not.
- A Go version is judged without its leading `v`.
- In a Docker repository the tag is the version. You can list up to 20 tags, such as `latest`, that the policy never
  checks. A push by digest is not checked either.

## Vulnerability Scanning

This section only appears when the instance has a scanner service that supports the package format of the repository.
Scanning requires the scanner service. Without it, the section is not shown.

When the section is there, the switch decides whether newly pushed versions are scanned automatically. With it on, every
push starts a scan. With it off, a push does not start a scan, and a version can still be scanned by hand. The switch is
labelled **On** and **Off**. Only **Package Override** is labelled **Allow** and **Deny**.

A scan covers what a package contains, not the dependencies it declares, see [What a Scan Covers](../../installation/configuration-reference/#what-a-scan-covers).
[Setting Up Vulnerability Scanning](../../administration/setting-up-vulnerability-scanning/) shows how to run the scanner
service, and [Reviewing Scan Results](../reviewing-scan-results/) how to read the results and start a scan by hand.

## SBOM

The **SBOM** switch decides whether the repository keeps the software bills of materials of its versions, the ones shipped
with a package and the ones that scans produce. It is **On** by default, and it is shown only for the formats that have
SBOMs. See [Software Bill of Materials](../../getting-started/software-bill-of-materials/#turning-sboms-off).

## Version Allowance

**Version Allowance** exists for Maven and NuGet repositories only. It restricts a repository to one kind of version, and
it is a drop-down with three choices:

| Format | Choices | What the repository accepts |
| --- | --- | --- |
| Maven | **All packages** (the default of a new repository) | Release versions and SNAPSHOT versions. |
| Maven | **Snapshots** | SNAPSHOT versions only. |
| Maven | **Releases** | Release versions only. |
| NuGet | **All packages** (the default of a new repository) | Every version. |
| NuGet | **Pre-release** | Only versions with a pre-release label, for example `1.0.0-alpha.1`. |
| NuGet | **Stable** | Only versions without a pre-release label, for example `1.0.0`. |

An upload of a kind that is not allowed is refused, and nothing is stored. What was stored earlier stays listed and
downloadable. For the exact errors of a Maven repository see [Maven Upload Rules](../../maven/maven-upload-rules/#version-allowance).

## PGP Signature Key Stores

This section exists for Maven repositories only. It controls how Repsy verifies the OpenPGP signatures (`.asc` files) that
Maven and Gradle upload next to the artifacts.

- **Verify every signature.** Off by default: only the signature of the POM is verified. On: every signature is verified
  before it is stored, and a version is shown as signed only when every file of it has a verified signature.
- **Look up keys on key servers.** On by default. Off means air-gapped: only the public keys registered on the repository
  are used, and no key server is contacted.
- **Key servers.** The two built-in key servers are listed. You can add more from the list your instance offers, and
  remove the ones you added.

Both switches save at once. For what Repsy checks, how to register a public key and how to sign with Maven and Gradle, see
[Signing Maven Artifacts](../../maven/signing-maven-artifacts/).

{{< figure src="os/repositories/repository-settings/settings-maven-signing.png" alt="The PGP signature key store settings of a Maven repository." caption="The two switches and the key server list of a Maven repository." >}}

## Proxies

With **Proxies**, a repository also serves packages of other registries, its *upstreams*, such as Maven Central, npmjs.org
or Docker Hub. It exists for every package format and is **Disabled** by default.

1. Switch the section to **Enabled**.
2. Enter the URL of the upstream and click the **+** button. The field shows the usual address for the format.
3. Drag the upstreams into the order in which Repsy asks them. The first one is asked first.
4. Optionally switch **Cache** to **Enabled**, so that Repsy keeps the files it read from the upstreams.

| Format | Usual upstream |
| --- | --- |
| Maven | `https://repo.maven.apache.org/maven2` |
| npm | `https://registry.npmjs.org` |
| PyPI | `https://pypi.org` |
| Docker | `https://registry-1.docker.io` |
| Cargo | `https://index.crates.io` |
| Go | `https://proxy.golang.org` |
| Helm | A repository with an `index.yaml`, for example `https://prometheus-community.github.io/helm-charts` |
| NuGet | `https://api.nuget.org/v3/index.json` |
| Ruby | `https://rubygems.org` |

Repsy looks in the repository first, then in the cache, then in the active upstreams. What you published is never replaced
by an upstream. When an upstream cannot be reached and the cache has no copy, the client gets `502`, not `404`.

- **Lists and search.** The lists of the web UI and the search of the package clients show only what was published to the
  repository.
- **npm.** `npm search` and `npm audit` never ask an upstream.
- **Helm.** Upstreams work for the classic protocol only. The OCI address of the repository never asks one.

Each upstream has a button that switches it on or off, a delete button, and advanced settings: **Private Proxy** with
**Username** and **Password**, **Connection Timeout** (1000 to 60000 ms, 25000 by default) and **Disable SSL Validation**.
Click **Save** to store them.

With **Cache** on, the section shows the **Storage** and the number of **Files** of the cache, and **Clear Cache** empties
it. A Maven repository also has **Browse Cache**. The cache is not part of the disk usage of the repository. Disabling the
proxy disables the cache too.

These environment variables apply to every repository of the instance:

| Variable | Default | What it does |
| --- | --- | --- |
| `PROXY_ENCRYPT_KEY` | empty | Encrypts the passwords of private upstreams: base64 of at least 16 random bytes, for example from `openssl rand -base64 32`. Without it, an upstream with a password is refused with `proxyEncryptKeyNotConfigured`. |
| `PROXY_ALLOWED_HOSTS` | empty | The hosts, separated by commas, that an upstream may have on a private or loopback address. Any other private address is refused with `outboundUrlNotAllowed`. |
| `PROXY_METADATA_TTL` | `PT15M` | How long cached metadata, such as a `maven-metadata.xml`, a version list or a Docker tag, is served before the upstream is asked again. |

## Deploy Tokens

Here you create, rotate and revoke the deploy tokens of the repository. It exists for every package format.
A deploy token belongs to one repository. It is deleted with the repository. A token expires after 365 days at most. See
[Creating a Deploy Token](../../getting-started/creating-a-deploy-token/).

## Repository Storage

Shows the disk space that the repository uses. It exists for every package format.

## Users

Lists every user of the instance with their permission on the repository and its source: **Direct (user)** or
**Direct (admin)** when it comes from the user's role, or **Team** with a link to the team whose `MANAGE` permission
lets a `USER` manage the repository. See [Managing Teams](../../administration/managing-teams/#who-can-use-a-repository).

## Audit Log

Shows every change to this repository, under any of its names, with filters and an export. See
[Audit Log](../../getting-started/audit-log/).

## Repository Info

This section renames the repository and edits its description. It exists for every package format.

{{< figure src="os/repositories/repository-settings/settings-rename-and-description.png" alt="The section of the settings page for renaming a repository and editing its description." caption="The **Repository Info** section." >}}

### Renaming

Type the new name and click **Rename**, then confirm in the dialog. The button stays disabled while the field holds the
current name or an invalid name. A new name follows the same rules as when you create a repository:

- up to 25 characters, only letters, digits, `-` and `_`, and it does not start with `-`;
- it is not one of the reserved names, and no other repository, of any package format, has it.

What changes for clients: **the address of the repository contains its name**, so every client configuration that points
at the old address stops working. The old address stops working and the new address works at once. Update:

- the repository address in your build files and client configuration, for every package format, and the repository
  reference of container images (`<your-repsy-host>/<repo-name>/<image-name>`);
- files that record the address that something was downloaded from, such as lock files;
- the scripts and CI settings that use the address. The **Configure** dialog of the renamed repository shows the
  configuration with the new name.

What stays: everything the repository contains, its settings and its deploy tokens. Nothing is copied or moved when you
rename: the files are stored under an internal id, not under the name.

{{% notice note %}}
The panel warns that changing the name changes the repository URL, and to update the repository URL in the configuration
of your clients and build tools. This applies to every package format: change whatever holds the address of the repository.
{{% /notice %}}

### Description

The description is free text of up to 500 characters, and the counter under the field shows how many you have used. Click
**Save** to store it, or **Reset** to throw away an edit. Saving needs no confirmation.

## Pull by Digest Only

This section exists for Docker repositories only, and it is **Off** by default. When it is **On**, a pull by tag is refused
with `403` and `This repository serves images by digest only: pull image@sha256:... instead of a tag.` Pushing by tag still
works.

## Retention Policy

Every format except Docker has a **Retention Policy** section, which deletes old package versions on a schedule. It is
disabled until you enable it, and its rules, preview and run history are described in
[Retention Policies](../../getting-started/retention-policies/). Docker repositories have the **Container Registry
Cleanup Policy** instead, which deletes old tags.

## Untagged Manifests and Orphan Layers

These two sections exist for Docker repositories only. They are the manual clean-up of a repository:

- **Untagged Manifests**, with the button **Delete Untagged Manifests**, deletes every manifest that no tag points to.
  Those manifests stop being pullable by their digest, and then the layers only they used are deleted.
- **Orphan Layers**, with the button **Delete Orphan Layers**, deletes the layers that no manifest uses. It does not touch
  manifests.

Both ask for a confirmation and cannot be undone. Do not run **Delete Untagged Manifests** while an image is being pushed
by its digest. The page [Managing Docker Tags and Manifests](../../docker/managing-docker-tags-and-manifests/#clean-up-actions)
describes when to use which.

{{< figure src="os/repositories/repository-settings/settings-docker-maintenance.png" alt="The Docker repository settings for cleaning up untagged manifests and orphan layers." caption="The two clean-up sections of a Docker repository." >}}

## Delete Repository

The last section deletes the repository, after a confirmation. It exists for every package format, and it is irreversible.

- The repository disappears from the list, and every client that uses its address gets an error from then on.
- The repository, its packages and versions and its deploy tokens are removed from the database.
- The files of the repository are **moved to the trash**, not deleted at once: the whole folder of the repository goes to
  the `trash` folder of its package format, and Repsy removes it for good once it is older than `TRASH_RETENTION`, seven
  days by default. Until then the files keep using disk space.
- The trash is not an undelete function. Repsy has no way to bring the repository back. To recover a repository that you
  deleted by mistake, restore a backup. See [Managing Storage and Cleanup](../../administration/managing-storage-and-cleanup/#the-trash)
  and [Persisting Data and Backups](../../administration/persisting-data-and-backups/).
- The name is free again, so you can create a new repository with it.

## Settings per Package Format

| Package format | Package Override | Version Allowance | PGP Signature Key Stores | Retention Policy | Docker cleanup actions |
| --- | --- | --- | --- | --- | --- |
| Maven | Yes | Yes: all packages, snapshots or releases | Yes | Yes | No |
| npm | Yes | No | No | Yes | No |
| PyPI | Yes | No | No | Yes | No |
| Docker | Yes | No | No | No, see the cleanup policy | Yes |
| Cargo | No, versions are immutable | No | No | Yes | No |
| Go | No, versions are immutable | No | No | Yes | No |
| Helm | Yes | No | No | Yes | No |
| NuGet | Yes | Yes: all packages, pre-release or stable | No | Yes | No |
| Ruby | Yes | No | No | Yes | No |

Every format has **Visibility**, **Version Policy**, **Proxies**, **Deploy Tokens**, **Repository Storage**, **Users**,
**Audit log**, **Repository Info** and **Delete Repository**. Only Docker repositories have **Pull by Digest Only**.
**Vulnerability Scanning** appears for the formats that the instance's scanner service supports, and only when there is
one.
