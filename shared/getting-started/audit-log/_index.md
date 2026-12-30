+++
title = "Audit Log"
weight = 148
chapter = true
description = "See who changed what, when and from where: the recorded actions, the fields of an event, who may read the log, its filters, export and retention."
+++

# Audit Log

The audit log records who did what, when, from where and how it ended: sign-ins, changes to users, tokens and
repositories, package publishes and deletes, and the runs of retention and cleanup policies. An action is recorded
whichever way it reached Repsy: the web UI, a package client, the panel API, the `rp` command line client, an AI agent
or a scheduled task.

{{< product "cloud" >}}
Every account has an audit log, and it can be read on every plan.
{{< /product >}}

{{< product "os" >}}
The instance has one audit log. Administrators read all of it, and whoever manages a repository reads the events of that
repository.
{{< /product >}}

{{% notice note %}}
Events are read-only. No API, panel page or command creates, changes or deletes one; an event is removed only when it
is older than the [retention](#retention) period.
{{% /notice %}}

## What Is Recorded

| Group | What is recorded | Action codes |
| --- | --- | --- |
| Sign-ins | Signing in and out of the web UI, a failed sign-in, a refused session refresh, and the refused credentials of package clients (see [Failed Sign-Ins](#failed-sign-ins)). | `auth.login`, `auth.logout`, `auth.token-refresh`, `auth.protocol-login` |
| Users | {{< product "os" >}}Creating, changing and deleting a user, resetting a user's password, and a user changing their own password or username.{{< /product >}}{{< product "cloud" >}}Changing your password or username. The other account changes are listed below.{{< /product >}} | {{< product "os" >}}`user.create`, `user.update`, `user.delete`, `user.password-reset`, `user.password-change`, `user.username-change`{{< /product >}}{{< product "cloud" >}}`user.password-change`, `user.username-change`{{< /product >}} |
| Tokens and applications | Creating, rotating and revoking personal access tokens and deploy tokens, and connecting or disconnecting an application such as an MCP client. | `access-token.create`, `access-token.rotate`, `access-token.revoke`, `deploy-token.create`, `deploy-token.rotate`, `deploy-token.revoke`, `connector.authorize`, `connector.revoke` |
| Repositories | Creating, renaming, changing and deleting a repository, changing its settings, and the Maven signing key stores and their public keys. | `repo.create`, `repo.rename`, `repo.update`, `repo.settings-update`, `repo.delete`, `key-store.create`, `key-store.delete`, `key-store.public-key-add`, `key-store.public-key-delete` |
| Policies and runs | Changing, enabling, disabling and starting a [retention policy](../retention-policies/) or a Docker cleanup policy, and the end of every scheduled run. | `retention-policy.update`, `retention-policy.enable`, `retention-policy.disable`, `retention-policy.run`, `retention-run.finish`, `cleanup-policy.update`, `cleanup-policy.enable`, `cleanup-policy.disable`, `cleanup-policy.run`, `cleanup-run.finish` |
| Packages | Publishing a version; deleting a version or a whole package; yanking and restoring, unlisting and relisting, and deprecating a version; adding and removing npm dist-tags; pushing and deleting Docker tags; deleting the unused Docker manifests and layers; starting a scan. | `package.version.publish`, `package.version.delete`, `package.delete`, `package.version.yank`, `package.version.unyank`, `package.version.unlist`, `package.version.relist`, `package.version.deprecate`, `npm.dist-tag.add`, `npm.dist-tag.remove`, `docker.tag.push`, `docker.tag.delete`, `docker.unused-delete`, `scan.trigger` |

A retention or cleanup run records one `retention-run.finish` or `cleanup-run.finish` event for the whole run, with the
number of versions or tags it deleted; the versions themselves are in the run history of the policy.

{{< product "os" >}}
Repsy Open Source records these as well:

| Group | What is recorded | Action codes |
| --- | --- | --- |
| Teams | Creating, changing and deleting a [team](../../administration/managing-teams/), adding and removing a member, and granting, changing and revoking a team's permission on a repository or on all repositories (the permission before is in the details). | `team.create`, `team.update`, `team.delete`, `team.member-add`, `team.member-remove`, `team.repo-grant`, `team.repo-revoke`, `team.all-repos-grant`, `team.all-repos-revoke` |
| Proxies | Adding, changing, reordering and removing an [upstream](../../repositories/configuring-repository-settings/#proxies) of a repository, and clearing its cache. | `proxy.create`, `proxy.update`, `proxy.reorder`, `proxy.delete`, `proxy-cache.clear` |
| Storage encryption | Creating and rotating the master key, exporting and confirming the recovery file, replacing the key of a repository, and destroying a key. | `storage-key.create`, `storage-key.recovery-export`, `storage-key.recovery-confirm`, `storage-key.rotation-start`, `storage-key.rotation-cancel`, `storage-key.rotate`, `storage-key.rekey-start`, `storage-key.rekey-finish`, `storage-key.shred` |
| Database backups and storage migration | Starting, finishing and restoring a database backup, and starting, stopping and finishing a storage migration. | `database-backup.start`, `database-backup.create`, `database-backup.restore`, `storage-migration.start`, `storage-migration.stop`, `storage-migration.finish` |
| Single sign-on | Setting up, changing, switching off and removing the connection and its access rules, requiring SSO, linking a user, and suspending, reactivating and releasing users. An SSO sign-in is an `auth.login` with the `method` `oidc` or `saml`. See [Single Sign-On](../../administration/single-sign-on/#audit-log). | `sso.connection.create`, `sso.connection.update`, `sso.connection.delete`, `sso.connection.disable`, `sso.identity.link`, `sso.access-rule.create`, `sso.access-rule.update`, `sso.access-rule.delete`, `sso.enforcement.change`, `sso.member.suspend`, `sso.member.reactivate`, `sso.member.release` |
{{< /product >}}

{{< product "cloud" >}}
Repsy Cloud records these as well:

| Group | What is recorded | Action codes |
| --- | --- | --- |
| Sign-ins | A refused second-factor code. `auth.login` names the sign-in method in its details: `password`, `totp`, `email-otp`, `oauth`, the OAuth provider, or `oidc` and `saml` for [single sign-on](../organizations/single-sign-on/). | `auth.mfa-challenge` |
| Account and security | Signing up, recovering a password, changing the e-mail address, linking and unlinking a Google, GitHub or GitLab sign-in, adding and removing an MFA device, turning two-factor sign-in on and off, requesting a data export and requesting the deletion of the account. | `user.create`, `user.password-reset`, `user.email-change`, `oauth-account.link`, `oauth-account.unlink`, `mfa-device.add`, `mfa-device.delete`, `mfa.enable`, `mfa.disable`, `data-export.request`, `account.delete-request` |
| Collaborators and permissions | Giving a user access to a repository, changing their permission (the permission before and after is in the details) and removing their access. | `collaborator.grant`, `collaborator.update`, `collaborator.revoke` |
| Webhooks | Creating, changing and deleting a webhook and rotating its signing secret. A webhook is named by its id, never by its URL or secret. | `webhook.create`, `webhook.update`, `webhook.delete`, `webhook.rotate` |
| Plan and domains | A change of plan, whether you made it, the payment provider did or [Repsy support](#repsy-support-entries) did, and adding and removing a custom domain. | `subscription.change`, `custom-domain.create`, `custom-domain.delete` |
| Single sign-on | Setting up, changing, switching off and removing an organization's connection, its domains and access rules, requiring SSO, linking an account, suspending, reactivating and releasing members, and authorizing a token. They go to the organization's log; see [Single Sign-On](../organizations/single-sign-on/#audit-log). | `sso.connection.create`, `sso.connection.update`, `sso.connection.delete`, `sso.connection.disable`, `sso.domain.add`, `sso.domain.verify`, `sso.domain.unverify`, `sso.domain.remove`, `sso.identity.link`, `sso.access-rule.create`, `sso.access-rule.update`, `sso.access-rule.delete`, `sso.enforcement.change`, `sso.member.suspend`, `sso.member.reactivate`, `sso.member.release`, `sso.token.authorize` |

An AI agent that works through a connected application, such as the
[remote MCP server](../../cli/mcp/remote/), is recorded with the channel `MCP` and the actor type `ACCESS_TOKEN`.
{{< /product >}}

## What Is Not Recorded

- **Downloads and reads.** Installing a package, pulling an image, browsing a repository and listing its packages are
  not recorded: there are far too many of them, and they change nothing. {{< product "cloud" >}}The traffic statistics of your account show the download volume.{{< /product >}}{{< product "os" >}}Use the access log of your reverse proxy when you need them.{{< /product >}}
- **A package client that signs in successfully.** Its sign-in is not an event of its own; what it changes, such as a
  publish, is.
- **Secrets.** No password, token secret, one-time code or webhook signing secret is ever written to the log. The
  `details` of an event only hold what changed, such as the old and new value of a setting, a permission or a count.
- **Failed attempts above the cap.** See [Failed Sign-Ins](#failed-sign-ins).

{{< product "cloud" >}}
- **A failed sign-in with a username that does not exist.** It belongs to no account, so it is only written to the
  server log.
{{< /product >}}

## The Fields of an Event

| Field | Meaning |
| --- | --- |
| `createdAt` | When the action happened (UTC). |
| `actorType` | Who acted: `USER` (a signed-in user), `ACCESS_TOKEN` (a personal access token or a connected application), `DEPLOY_TOKEN`, `SYSTEM` (a scheduled task of Repsy) or `ANONYMOUS` (nobody known, for example a failed sign-in). {{< product "cloud" >}}`OPERATOR` is [Repsy support](#repsy-support-entries).{{< /product >}} |
| `actorName` | The username (for a personal access token, its owner), the {{< product "cloud" >}}generated username{{< /product >}}{{< product "os" >}}name{{< /product >}} of a deploy token, `system` or `anonymous`. |
| `credentialName` | The name of the token the actor used. Empty for a sign-in with a password. |
| `channel` | How the action reached Repsy: `PANEL` (the web UI or the panel API, with a sign-in or a personal access token), `PROTOCOL` (a package client), `MCP` (a connected MCP client) or `SCHEDULER` (a scheduled task). |
| `sourceIp` | The address of the client. {{< product "os" >}}Behind a reverse proxy, it is the client's address only when the proxy [forwards it](../../administration/running-behind-a-reverse-proxy/#forward-the-clients-address-scheme-and-host).{{< /product >}} |
| `userAgent` | The `User-Agent` header of the client, cut to 200 characters. |
| `action` | The action code, see [What Is Recorded](#what-is-recorded). |
| `targetType`, `targetName` | What was acted on: `session`, `user`, `access-token`, `deploy-token`, `repo`, `key-store`, `public-key`, `retention-policy`, `cleanup-policy`, {{< product "cloud" >}}`package` or `package-version`{{< /product >}}{{< product "os" >}}`package`, `package-version`, `proxy`, `team`, `sso-connection`, `storage-master-key`, `storage-repo-key`, `database-backup` or `storage-migration`{{< /product >}}, and its name. |
| `repoName` | The repository the target belongs to, if any. |
| `outcome` | `SUCCESS`; `DENIED` (refused for want of a permission); or `FAILED` (a wrong or expired credential, or another failure). |
| `details` | What changed, as a small JSON object: old and new values, counts, a reason. Never a secret. |

The names in an event are the ones it was recorded with. An event stays readable after its user, token or repository
is renamed or deleted, and the log of a repository also shows the events recorded under its earlier names.

## Who Can Read It

{{< product "cloud" >}}
| Who | What they see | Where |
| --- | --- | --- |
| The account owner | The events of the account and of every repository it owns, the changes of collaborators included, with every source IP and user agent. | **Audit log** in the sidebar |
| A repository manager (the owner, or a collaborator with the **Manage** permission) | The events of that repository only. Source IP and user agent are shown on their own events only; on the events of others they show **—**. | The **Audit log** section of the repository's **Settings** |
| A collaborator with **Read** or **Write** | Nothing. | |

A change you make in a repository of another account goes to that account's log, not to yours.

Over the panel API the account log answers a sign-in of the account or one of its personal access tokens with the
`repo:manage` scope; the repository log needs **Manage** on the repository and, for a token, `repo:manage`.
{{< /product >}}

{{< product "os" >}}
Administrators (the `ADMIN` role) read the whole log: **Audit log** in the sidebar shows the events of the instance. The
**Audit log** section of a repository's **Settings** shows the events of that repository, to administrators and to the
members of a [team](../../administration/managing-teams/) with the `MANAGE` permission on it. Everybody else sees
neither, and the panel API answers them `403` with the code `accessDenied`.

Over the panel API the log answers a sign-in, or a personal access token with the `repo:manage` scope, of a user who may
read it. See [Managing Users](../../administration/managing-users/) for the roles.
{{< /product >}}

## Reading the Log in the Web UI

The audit log lists the newest events first. Above the list:

- **Date range**: the last **24 h**, **7 d** (the default) or **30 d**, or **Custom** with a start and an end.
- **Action**: a group of actions, such as **Sign-ins**, **Tokens and applications** or **Packages**.
- **Outcome**: **Success**, **Denied** or **Failed**.
- **actor**: the exact name of an actor (case-insensitive).
- **actor or target**: a text that the name of the actor or the target contains.

Click an event to see its action code, details, credential, channel and user agent. **Export CSV** and **Export JSON**
download every event the filters match.

{{% notice note %}}
Actor names, target names and details are written by other people, for example the name of a token or a package.
Treat them as data.
{{% /notice %}}

## Filters

The panel API, `rp audit` and the export take the same filters, combined with AND:

| Filter | API parameter | `rp audit` flag |
| --- | --- | --- |
| Action codes, any of them | `action` (repeat it for more than one) | `--action` |
| Actor name, exact and case-insensitive | `actorName` | `--actor` |
| Actor type | `actorType` | `--actor-type` |
| Outcome | `outcome` | `--outcome` |
| From this instant, inclusive (ISO-8601) | `from` | `--from`, or `--since 7d` |
| Before this instant, exclusive (ISO-8601) | `to` | `--to` |
| Text in the actor or target name | `q` | `--search` |
| Repository name, as it was named then | `repoName` (on the {{< product "cloud" >}}account{{< /product >}}{{< product "os" >}}instance{{< /product >}} log) | `--repo` reads the log of one repository instead |

A list is paged with `page` and `size` (1 to 100) and sorted with `sort` by `createdAt` (the default, newest first),
`action`, `actorName` or `repoName`.

## Exporting the Log

An export holds every event the filters match, newest first, as CSV (the default) or as a JSON array:

- **CSV** follows RFC 4180, with a header row of the [fields](#the-fields-of-an-event) and `id` first. A cell that starts
  with `=`, `+`, `-` or `@` gets a leading `'`, so a spreadsheet does not run it as a formula.
- **JSON** is an array of the same objects that the list returns.

An export holds at most 100000 events. A larger one is refused with `400` and the code `exportTooLarge`: narrow the
filters, for example by date, and export in parts.

### From the Web UI

Set the filters and click **Export CSV** or **Export JSON**.

### With the CLI

`rp audit ls` lists the log and `rp audit export` exports it. Without `--repo` they read the
{{< product "cloud" >}}log of your account{{< /product >}}{{< product "os" >}}log of the instance{{< /product >}}; with
`--repo` the log of that repository:

```shell
rp audit ls --since 7d
rp audit ls --repo <repo-name> --outcome failed
rp audit export --from 2026-11-01 --to 2026-12-01 -o audit.csv
rp audit export --repo <repo-name> --format json --since 30d -o <repo-name>-audit.json
```

`-o` writes through a temporary file, so a failed export leaves no partial file, and it keeps an existing file unless
you add `--force`.

{{< product "cloud" >}}
See [`rp audit ls`](../../cli/reference/rp-audit-ls/) and [`rp audit export`](../../cli/reference/rp-audit-export/) for
every flag. AI agents read the log with the `list_audit_events` tool of `rp mcp` and the remote MCP server; it needs a
token with `repo:manage` and takes the same filters. See [MCP Tools](../../cli/mcp/tools/#list_audit_events). There is
no export tool for agents.
{{< /product >}}

### With the Panel API

Send a personal access token with the `repo:manage` scope as a Bearer token. To export November 2026 as CSV:

{{< product "cloud" >}}
```bash
curl -f -H "Authorization: Bearer $REPSY_TOKEN" \
  -o audit.csv \
  "https://api.repsy.io/api/audit-events/export?format=csv&from=2026-11-01T00:00:00Z&to=2026-12-01T00:00:00Z"
```

The log of one repository is `https://api.repsy.io/api/repos/<username>/<repo-name>/audit-events/export`, with the same
parameters.
{{< /product >}}

{{< product "os" >}}
```bash
curl -f -H "Authorization: Bearer $REPSY_TOKEN" \
  -o audit.csv \
  "<panel-url>/api/audit-events/export?format=csv&from=2026-11-01T00:00:00Z&to=2026-12-01T00:00:00Z"
```

The log of one repository is `<panel-url>/api/repos/<repo-name>/audit-events/export`, with the same parameters.
{{< /product >}}

Without `/export`, the same routes return one page of events as JSON. Add more filters as query parameters, for example
`&action=repo.delete&action=deploy-token.revoke` or `&outcome=FAILED`. The answer carries `Cache-Control: no-store`.

## Failed Sign-Ins

- **Web UI and panel API.** Every failed sign-in is one `auth.login` event with the outcome `FAILED`, and so is every
  refused session refresh (`auth.token-refresh`), for example of a refresh token that was used twice. {{< product "cloud" >}}A refused second-factor code is one `auth.mfa-challenge` event. A failed sign-in to an existing account lands in that account's log.{{< /product >}} One source IP adds at most 30 such events a minute; the attempts above that are only
  written to the server log.
- **Package clients.** Refused credentials on the repository routes are counted, not recorded one by one: Repsy writes
  one `auth.protocol-login` event per repository, source IP and 10-minute window, with the actor `ANONYMOUS`, the
  channel `PROTOCOL` and the outcome `FAILED`. Its details hold the number of refusals (`count`) and the first and last
  (`firstAt`, `lastAt`). The event is written after its window ends, so it appears up to about 11 minutes after the
  first refusal.

The audit log only reports. Blocking clients that fail too often is the job of the failed-login limit and the probe
ban{{< product "os" >}}, see [Authenticating from CI](../../administration/authenticating-from-ci/#the-failed-login-limit){{< /product >}}.

## Retention

{{< product "cloud" >}}
Events are kept for 365 days on every plan and deleted after that.
{{< /product >}}

{{< product "os" >}}
Events are kept for `AUDIT_RETENTION`, 365 days by default, and an hourly purge deletes the older ones in batches. See
[Settings of Repsy Open Source](#settings-of-repsy-open-source) below. Events also go with a backup of the database: see
[Persisting Data and Backups](../../administration/persisting-data-and-backups/).
{{< /product >}}

{{< product "cloud" >}}
## Deleted Accounts

- When an account is purged after its deletion, its own audit log goes with it.
- The events that a deleted user left in the logs of other accounts, for example as a collaborator, stay there with the
  user's name, but lose their source IP and user agent.
- A deleted repository's events stay in the account's log until they expire.

## Repsy Support Entries

When Repsy support changes the data of your account, for example to correct a plan, the event is recorded in your log
with the actor type `OPERATOR` and the actor name `operator`; the web UI marks it **Repsy support**. The IP address and
user agent of support are not recorded.
{{< /product >}}

{{< product "os" >}}
## Settings of Repsy Open Source

The audit log is always on. These environment variables tune it; durations are ISO-8601.

| Variable | Default | What it does |
| --- | --- | --- |
| `AUDIT_RETENTION` | `P365D` | How long an event is kept. `P0D` keeps every event for ever. |
| `AUDIT_MAX_FAILURES_PER_MINUTE` | `30` | How many failed or refused attempts one source IP may add to the log in a minute. The rest are only written to the server log. |
| `AUDIT_PURGE_INTERVAL` | `PT1H` | How often the purge deletes the expired events. |
| `AUDIT_PURGE_INITIAL_DELAY` | `PT5M` | How long after the start the first purge runs. |
| `AUDIT_PURGE_BATCH_SIZE` | `1000` | Events deleted per transaction. |
| `AUDIT_PURGE_MAX_BATCHES_PER_RUN` | `50` | The most batches one purge run deletes; the rest waits for the next run. |

The same settings are the `repsy.audit.*` keys (`retention`, `max-failures-per-minute`, `purge.interval`,
`purge.initial-delay`, `purge.batch-size`, `purge.max-batches-per-run`) of the application configuration.

### Sizing

The log grows by roughly one row for each published version, sign-in and change, plus one row per policy run and per
10-minute window of refused package clients. Downloads add nothing. A CI that publishes 200 versions a day therefore
adds about 200 rows a day, about 73000 a year, which the default retention of 365 days keeps. A row is small: a few
short names and a `details` object of at most 4 KB, usually far less. With the default purge settings one run deletes
up to 50000 events, which is enough for most instances; raise `AUDIT_PURGE_MAX_BATCHES_PER_RUN` if a large instance
adds more than that an hour.
{{< /product >}}
