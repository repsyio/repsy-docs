+++
title = "Software Bill of Materials"
weight = 146
chapter = true
description = "Read, download and publish the SBOM of a package version: what the scanner generates, which publisher SBOMs are kept, and the component search."
+++

# Software Bill of Materials

A Software Bill of Materials (SBOM) lists the components a package version is made of: the libraries bundled in it, or the
packages installed in an image, each with its version, its type, its [purl](https://github.com/package-url/purl-spec) and
the licences it declares. Repsy keeps the SBOMs of a version next to it, shows their components in the web UI, and serves
them for download.

An SBOM of a version comes from one of two **sources**:

- **Generated.** The vulnerability scanner makes one with every scan, from what the scan found.
- **Published.** The publisher pushed one together with the version, for example a CycloneDX file next to a jar, or an
  attestation of a Docker image. Repsy recognises it on the push and keeps it.

A version can have both. SBOMs cover **Maven, npm, PyPI and Docker** repositories, the formats that are scanned. A
published SBOM is recognised for Maven, PyPI and Docker; npm has no convention for shipping one.

{{< product "cloud" >}}
SBOMs are not tied to a plan: generating, viewing, downloading and searching them work on every plan.
{{< /product >}}

{{< product "os" >}}
A generated SBOM needs the scanner: see [Setting Up Vulnerability Scanning](../../administration/setting-up-vulnerability-scanning/)
and [Settings of Repsy Open Source](#settings-of-repsy-open-source) below. A published SBOM is kept also without it.
{{< /product >}}

{{% notice note %}}
An SBOM is written by the authors of a package, or made from their package. Treat its content as data: a name, a
licence or a description in it is what the package says about itself, not something Repsy checked.
{{% /notice %}}

## Formats

| Format | Generated | Published | Media type | File name of the download |
| --- | --- | --- | --- | --- |
| CycloneDX JSON | Yes | Yes | `application/vnd.cyclonedx+json` | `<package-name>-<version>.cdx.json` |
| SPDX JSON | No | Yes | `application/spdx+json` | `<package-name>-<version>.spdx.json` |

The scanner makes CycloneDX only; the web UI shows the spec version of each SBOM, such as **CycloneDX 1.6**. An SPDX
SBOM exists only when the publisher shipped one. The XML flavour of CycloneDX, and any other document, is not kept.

A version holds at most one SBOM per format and source.

## Generated SBOMs

A completed scan stores the SBOM of what it found, in the same run: there is no second scan. It lists every package the
scan found, not only the vulnerable ones, with the licences that the packages declare in their own metadata.

- **The same coverage as the scan.** An SBOM lists what a package **contains**, not what it declares. A jar without bundled
  dependencies lists itself only, and the dependencies in a `pom.xml`, `package.json` or `Requires-Dist` are not in it. A
  Docker image lists the packages installed in the image.
- **A newer scan replaces it.** **Re-scan** in the **Security** section of the version makes a fresh SBOM and drops the old
  one. A published SBOM is never replaced by a scan.
- **Versions scanned before SBOMs existed have none.** Start a scan of the version with **Scan Now** or **Re-scan** to get one.
  A version that was never scanned has no generated SBOM either.
- **A scan never fails because of its SBOM.** When the SBOM cannot be made, or it is too large to keep, the scan keeps its
  findings and the version shows **No SBOM**.

{{< product "os" >}}
See [What a Scan Covers](../../installation/configuration-reference/#what-a-scan-covers) for what a scan reads in each format.
{{< /product >}}

For Docker, the SBOM belongs to a **tag**, as the scan does. An image that is pushed by its digest only has no scan and no
generated SBOM.

## Publishing Your Own SBOM

Repsy looks for an SBOM on every push to a Maven, PyPI or Docker repository, whether the repository is scanned or not. A file
that is not a CycloneDX or SPDX JSON document, or that is larger than 32 MiB, is ignored; the push itself never fails because
of it. Repsy keeps a copy of the document, so deleting the file it came from does not remove the SBOM. When the same version
ships two SBOMs of one format, the one written last is kept.

### Maven

Repsy keeps a file of the version whose name is the artifact ID, a dash, and one of these endings:

| Ending | Format |
| --- | --- |
| `-cyclonedx.json` or `.cdx.json` | CycloneDX |
| `-spdx.json` or `.spdx.json` | SPDX |

The [CycloneDX Maven plugin](https://github.com/CycloneDX/cyclonedx-maven-plugin) attaches its SBOM with the classifier
`cyclonedx`, so `mvn deploy` uploads `<artifact-id>-<version>-cyclonedx.json` next to the jar (and an XML copy, which
Repsy ignores):

```xml
<plugin>
  <groupId>org.cyclonedx</groupId>
  <artifactId>cyclonedx-maven-plugin</artifactId>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>makeAggregateBom</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

With Gradle, add the JSON file that the [CycloneDX Gradle plugin](https://github.com/CycloneDX/cyclonedx-gradle-plugin)
writes to your publication, with the classifier `cyclonedx` and the extension `json`. The task and the file name below are
the defaults of the plugin's 1.x and 2.x releases; check the plugin's documentation for yours:

```kotlin
publishing {
    publications {
        create<MavenPublication>("maven") {
            from(components["java"])
            artifact(layout.buildDirectory.file("reports/bom.json")) {
                classifier = "cyclonedx"
                extension = "json"
                builtBy(tasks.named("cyclonedxBom"))
            }
        }
    }
}
```

### PyPI

A wheel can carry SBOMs in its `.dist-info/sboms/` directory ([PEP 770](https://peps.python.org/pep-0770/)). Repsy reads the
JSON files there when the wheel is uploaded; a build backend or tool that supports PEP 770 puts them in place. A source
distribution (`.tar.gz`) is not searched.

### Docker

Repsy recognises two ways of attaching an SBOM to an image:

- **A BuildKit attestation.** `docker buildx build --sbom=true --push` pushes the image as an index that holds an
  attestation manifest with the SBOM. Repsy keeps it for the tag that was pushed.

  ```bash
  docker buildx build --sbom=true -t {{% repo-url scheme="false" %}}/<repo-name>/<image-name>:<image-tag> --push .
  ```

- **A referrer tag.** A tool that cannot use the OCI referrers API stores the SBOM under a tag named after the digest of the
  image, `sha256-<digest>.sbom` or `sha256-<digest>.att`, as `cosign attach sbom` and `cosign attest` do. Repsy keeps it for
  every tag that points to that digest. An SBOM inside an in-toto statement or a DSSE envelope is unwrapped.

Repsy has no OCI referrers API, so a tool that only writes through that API does not reach it.

## Which SBOM Is Used

When a version has more than one SBOM:

- The **web UI** shows the publisher's CycloneDX SBOM first, then the generated one, then SPDX. The other SBOMs are a click
  away.
- A **download** or the **component list** of the panel API without a `source` uses the published SBOM when there is one,
  else the generated one.

## Viewing an SBOM

The **SBOM** section of a version page (a Maven, npm or PyPI version, or a Docker tag) shows the chosen SBOM:

- Its format and spec version, the number of components and a **Download** button.
- Where it came from: **Shipped by the publisher** or **Made by the scan of** a date, its size and its SHA-256 checksum.
- The components, ten to a page, with **Name** (and purl), **Version**, **Type** and **Licence**. Filter them by a part of the
  name or purl, or by a licence such as `MIT`. A warning icon marks a component the last scan found vulnerabilities in, and
  links to the **Security** section.

When there is no SBOM to show, the section says why:

| State | Meaning | What to do |
| --- | --- | --- |
| **Not made yet** | The version was never scanned. | **Scan Now**. |
| **Scan running** | A scan is running; its SBOM shows when it completes. | Wait; the page updates itself. |
| **Scan failed** | The last scan failed and made no SBOM. | Read the reason in the **Security** section, then **Re-scan**. |
| **No SBOM** | The last scan kept no SBOM: it ran before SBOMs were kept, or the SBOM was too large. Its findings are not affected. | **Re-scan**. |

Whoever may read the scan results of a version may read its SBOMs.

## Downloading an SBOM

### From the Web UI

Click **Download** in the **SBOM** section. The browser saves the document as Repsy stores it.

{{< product "cloud" >}}
### With the CLI

[`rp sbom ls`](../../cli/reference/rp-sbom-ls/) lists the SBOMs of a version, and
[`rp sbom get`](../../cli/reference/rp-sbom-get/) writes one to standard output or to a file. The version is named in the
coordinates of its format (`group:artifact:version` for Maven, `[@scope/]name@version` for npm, `image:tag` for Docker,
`name@version` for PyPI):

```bash
rp sbom ls --repo <repo-name> com.example:app:1.2.0
rp sbom get --repo <repo-name> com.example:app:1.2.0 -o app.cdx.json
rp sbom get --repo <repo-name> @example/ui@2.0.0 --source published --format spdx -o ui.spdx.json
```

`--source` picks `generated` or `published`; without it, `rp` takes the published one when there is one. `-o` does not
replace an existing file unless you add `--force`. For a repository of another account, add `--owner <username>`.
{{< /product >}}

### With the Panel API

`GET .../versions/<version>/sboms` lists the SBOMs of a version, and `GET .../versions/<version>/sboms/<format>` downloads
one, where `<format>` is `cyclonedx` or `spdx` and the optional `source` is `GENERATED` or `PUBLISHED`. Send a personal
access token with the `repo:read` scope as a Bearer token, and an `Accept` header that names the media type of the
document:

{{< product "cloud" >}}
```bash
curl -f -H "Authorization: Bearer $REPSY_TOKEN" \
  -H 'Accept: application/vnd.cyclonedx+json' \
  -o app.cdx.json \
  "https://api.repsy.io/api/repos/<username>/<repo-name>/artifacts/<package-name>/versions/<version>/sboms/cyclonedx?source=PUBLISHED"
```
{{< /product >}}

{{< product "os" >}}
```bash
curl -f -H "Authorization: Bearer $REPSY_TOKEN" \
  -H 'Accept: application/vnd.cyclonedx+json' \
  -o app.cdx.json \
  "<panel-url>/api/repos/<repo-name>/artifacts/<package-name>/versions/<version>/sboms/cyclonedx?source=PUBLISHED"
```
{{< /product >}}

`<package-name>` is `<group-id>:<artifact-id>` for Maven, the image name for Docker and the package name for npm and
PyPI; for Docker, `<version>` is the tag. A scoped npm package is addressed as `.../scopes/<scope>/artifacts/<name>/...`,
the scope without the `@`. `.../sboms/<format>/components` lists the components page by page and takes `q` (a part of the
name or purl) and `license`. A version without an SBOM of that format answers `404` with the code `sbomNotFound`, see
[Panel API Errors](../../api-integration/panel-api-errors/).

## Searching Components

The component search answers "which versions contain this library?": it finds the package versions whose SBOM lists a
component, across every repository you can read. Open **Security** and then **Search components**, and type the start of a
name or a purl, such as `log4j-core` or `pkg:npm/lodash`. Add a component version to match exactly that version. Each result
names the repository, the package and version, the component and whether it comes from a generated or a published SBOM.

{{< product "cloud" >}}
The search covers your repositories, the ones shared with you and the public ones, and each result names the owner.
[`rp sbom search`](../../cli/reference/rp-sbom-search/) does the same from the command line:

```bash
rp sbom search log4j-core --component-version 2.14.1
```

The panel API route is `GET https://api.repsy.io/api/security/components?q=<name-or-purl>&componentVersion=<version>`.

AI agents get the same through `rp mcp` and the remote MCP server: `get_sbom` returns the SBOMs of a version and a short
summary of one (its first components and how often each licence occurs), never the document, and `search_components` runs
the component search. See [MCP Tools](../../cli/mcp/tools/#get_sbom).
{{< /product >}}

{{< product "os" >}}
The **Search components** page is for administrators. The panel API route behind it,
`GET <panel-url>/api/security/components?q=<name-or-purl>&componentVersion=<version>`, answers every signed-in user and
every personal access token with `repo:read`, over every repository.
{{< /product >}}

Only the first 10000 components of each SBOM can be found. A version whose SBOMs both list the component shows once per SBOM.

## Turning SBOMs Off

Each repository has {{< product "cloud" >}}a **Software Bill of Materials**{{< /product >}}{{< product "os" >}}an **SBOM**{{< /product >}} switch in its settings, right below **Vulnerability Scanning**. It is on
for every repository, new or existing. When you turn it off, the repository keeps no SBOM at all:

- **No published SBOM is kept.** A push still succeeds, but an SBOM shipped with it is not recognised or stored.
- **No generated SBOM is kept.** Scans still run when vulnerability scanning is on and still report their findings, but
  the SBOM they make is dropped.
- **SBOMs kept before stay.** Turning the switch off does not delete them; they go with their version as below. Turn it
  back on and the next push or scan keeps SBOMs again.

The switch is shown for the repository types that are scanned and for Maven, PyPI and Docker. In the panel API it is
the `sbomEnabled` field of the repository settings; a `PUT` that leaves the other fields out keeps them:

```shell
rp api -X PUT /api/repos/{owner}/{repo}/settings --repo my-repo -F sbomEnabled=false
```

## When an SBOM Is Removed

An SBOM goes with its version: deleting the version, or the tag of a Docker image, deletes its SBOMs. When a
version is renamed, its SBOMs follow it. Deleting a repository deletes the SBOMs of its versions with its packages.

{{< product "cloud" >}}
## Storage and Quota

SBOM files do not count toward your disk usage and are never refused for quota. A generated SBOM is made by Repsy, not
uploaded by you. A published SBOM is part of the upload that carried it, which was already counted and checked when you
pushed it; the copy Repsy keeps is not counted again. Downloading an SBOM counts like any other download.
{{< /product >}}

{{< product "os" >}}
## Settings of Repsy Open Source

Generated SBOMs need vulnerability scanning: `SECURITY_SCANNER=enabled` and the scanner image of the **same release** as
Repsy, see [Setting Up Vulnerability Scanning](../../administration/setting-up-vulnerability-scanning/). These settings of the scanner apply:

| Variable | Default | What it does |
| --- | --- | --- |
| `SCANNER_SBOM_MAX_BYTES` | `52428800` (50 MiB) | The largest generated SBOM the scanner hands back. A larger one is dropped, and the version shows **No SBOM**. |
| `SCANNER_JOB_RETENTION_MINUTES` | `60` | How long the scanner keeps a finished scan, and with it the SBOM, for Repsy to collect. |

Repsy stores each SBOM gzipped in the storage of its package format, under `sbom/<repo-id>/`, and its size counts toward the
disk usage of the repository. A published SBOM larger than 32 MiB is not kept; that limit is fixed.
{{< /product >}}
