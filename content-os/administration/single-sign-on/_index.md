+++
title = "Single Sign-On"
chapter = true
weight = 173
description = "Let the users of the instance sign in through your identity provider with OIDC or SAML: connection, domains, access rules, require SSO and recovery."
+++

# Single Sign-On

Single sign-on (SSO) lets the users of the instance sign in to Repsy through your company's identity provider (IdP),
such as Okta, Microsoft Entra ID, Google Workspace or Keycloak, with OpenID Connect (OIDC) or SAML 2.0. Your IdP decides
who may sign in; Repsy creates their users, puts them into [teams](../managing-teams/) and can refuse their passwords.

## Concepts

| Term | What it is |
| --- | --- |
| **Connection** | The link between the instance and one IdP, over OIDC or SAML. An instance has at most one connection. |
| **Allowed e-mail domain** | An e-mail domain, such as `example.com`, whose people may sign in through the connection. Without any, everyone the IdP lets through may sign in. |
| **Managed user** | A user that the connection manages: one that SSO created, or an existing user that was linked to the connection. The panel marks it **SSO**. An `ADMIN` with a password is never managed. |
| **Access rule** | A mapping from an IdP group, or from every SSO user, to a team or to the `ADMIN` role, applied at each SSO sign-in. |
| **Require SSO** | A setting that refuses the password of every managed user, so that they sign in only through the IdP. |

## Before You Start

The connection is kept in the database, but Repsy needs keys from its environment to use it. Set them before you open
the panel, and restart Repsy:

| Protocol | Needs | Without it |
| --- | --- | --- |
| OpenID Connect | `SSO_ENCRYPT_KEY`, the key that encrypts the client secret in the database: base64 of at least 16 random bytes, for example from `openssl rand -base64 32`. | An OIDC connection cannot be saved: **OpenID Connect needs SSO_ENCRYPT_KEY in the environment of the server, to store the client secret encrypted**. |
| SAML 2.0 | `SSO_SAML_SP_KEY` and `SSO_SAML_SP_CERT`, the key pair of Repsy as the SAML service provider: an RSA private key in PEM (PKCS#8, `BEGIN PRIVATE KEY`) and its X.509 certificate in PEM. | SAML cannot be chosen: **SAML needs SSO_SAML_SP_KEY and SSO_SAML_SP_CERT in the environment of the server**. A key that cannot be read stops Repsy at startup. |

Generate the keys, for example:

```bash
openssl rand -base64 32
# A self-signed SAML key pair; openssl writes the key in PKCS#8.
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=repsy-saml-sp" \
  -keyout sp.key -out sp.crt
```

**Back up `SSO_ENCRYPT_KEY`.** Without it the stored client secret cannot be read, and the sign-in fails until an
`ADMIN` enters the client secret again. Every variable is listed under
[Environment Variables and Helm Values](#environment-variables-and-helm-values).

Repsy must also be reachable by your people's browsers at the address you give the IdP, and must reach the IdP itself
over `https` at a public address. Behind a reverse proxy, forward the `X-Forwarded-*` headers as described in
[Running Behind a Reverse Proxy](../running-behind-a-reverse-proxy/): Repsy builds its SSO addresses from the address the
browser used.

## Setting Up Single Sign-On

An `ADMIN` sets up SSO on the **Single sign-on** page: open it from the sidebar, or go to `/users/sso`. The page has
the sections **Connection**, **Require single sign-on**, **Access rules** and **Danger zone**; the last three appear once
the connection is saved.

{{< steps >}}
### Register Repsy at your IdP

Create an application at your IdP with Repsy's addresses. In the examples, `<panel-url>` is the address of the web UI
of your instance, such as `https://repsy.example.com`; the web UI and its API share it.

| Protocol | Address | Value |
| --- | --- | --- |
| OpenID Connect | Redirect URI | `<panel-url>/api/auth/sso/oidc/callback` |
| SAML 2.0 | Entity ID (audience) and service provider metadata URL | `<panel-url>/api/auth/sso/saml/metadata` |
| SAML 2.0 | ACS URL (reply URL), HTTP-POST binding | `<panel-url>/api/auth/sso/saml/acs` |

For OIDC, the panel shows the exact **Redirect URI (register it at your identity provider)** with a copy button. The
guides below go through each IdP field by field.

### Create the connection

Under **Connection**, choose the **Protocol**, **OpenID Connect** or **SAML 2.0**, and fill in what your IdP gives you.
Turn on **Users can sign in through this connection** and click **Save**.

### Choose the allowed e-mail domains

Optionally, under **Allowed e-mail domains**, enter a domain and click **Add domain**, then save. See
[Allowed E-Mail Domains](#allowed-e-mail-domains).

### Test the sign-in

For an enabled OIDC connection, the page shows **Test sign-in: open this link in a private window**, the address
`<panel-url>/api/auth/sso/start`. Open it in a private window: in your own window the sign-in would replace your
session. For SAML, sign out, or use a private window, and click **Sign in with SSO** on the sign-in page.

### Map groups to teams and ADMIN

Optionally, under **Access rules**, put the people of IdP groups into teams or make them `ADMIN`s. See
[Access Rules](#access-rules).

### Require SSO

When the sign-in works, click **Require SSO**. See [Requiring SSO](#requiring-sso).
{{< /steps >}}

### Guides for Identity Providers

- [Okta](okta/) (OIDC and SAML)
- [Microsoft Entra ID](microsoft-entra-id/) (OIDC and SAML)
- [Google Workspace](google-workspace/) (OIDC and SAML)
- [Any OIDC or SAML Provider](generic-oidc-and-saml/): every field, claim and attribute Repsy uses, for Keycloak,
  Auth0, OneLogin, JumpCloud, ADFS and the others

## Allowed E-Mail Domains

When the list holds domains, only people whose e-mail address is on one of them may sign in through the connection;
anyone else is refused with **Your e-mail domain is not allowed**. When it is empty, everyone your IdP lets through may
sign in, and the application assignment at your IdP decides who gets in.

- **Exact domains only.** `example.com` covers `jane@example.com`, not `jane@eu.example.com`. Add each subdomain that
  people's addresses use.
- A connection has at most 50 domains.
- The panel warns about a public mail service such as `gmail.com`: anyone can get an address there, so with such a
  domain the IdP alone decides who signs in.

The domains need no DNS verification. A self-hosted instance has one connection, set up by its own `ADMIN`s, who
already decide who may sign in to it; there is no other organization on the instance that a domain would have to be
protected from. The list only narrows down whom the IdP may sign in.

## Signing In

While the connection is on, the sign-in page of the web UI shows **Sign in with SSO**. It takes the person to the IdP
and back to the web UI, signed in. Repsy does not ask for a second factor after an SSO sign-in: the IdP is responsible
for it.

A sign-in must be finished within 10 minutes and in the browser that started it. When a sign-in is refused, the page
names the reason, for example **Your e-mail domain is not allowed** or **Single sign-on is turned off**, and the refusal
is recorded in the [audit log](#audit-log).

### First Sign-In

The first time a person signs in, Repsy picks a username from the IdP's `preferred_username` claim (OIDC) or, without
one, from the part of the e-mail address before the `@`. It is written in lower case, every character other than
`a-z`, `0-9`, `_` and `-` becomes `-`, and it is cut to 22 characters.

- **A new person.** When no user holds that username, Repsy creates one: with the `USER` role, without a password and
  managed by the connection. If the name is reserved, or its user is already linked to another person of the IdP,
  Repsy adds a suffix: `jane-2`, `jane-3` and so on.
- **An existing user.** When a user that is not linked to the connection already holds the username, Repsy never takes
  it over by the name alone. The person is asked to sign in to that user once with its password (**Sign in to link**,
  then **Link my account**) within 10 minutes. From then on the user signs in through SSO and is managed by the
  connection, unless it is an `ADMIN`.

From then on the person signs in to the same user, found by the IdP's stable id for them: the `sub` claim (OIDC) or
the Name ID (SAML; with a transient Name ID, the e-mail address).

## Access Rules

An access rule puts the people of an **Identity provider group** into a team, or gives them the `ADMIN` role (**Gives**
**ADMIN role** or **Team** `<name>`). Leave the group empty for a rule that applies to **Every SSO user**. Repository
permissions then come from the team's grants, as described in [Managing Teams](../managing-teams/).

- Rules are applied at each SSO sign-in. Repsy adds the user to the teams of the rules that match their groups, and
  takes them out of the teams that a rule had added them to and that no rule matches any more. The same goes for the
  `ADMIN` role.
- Someone who leaves a group in the IdP, or whose rule is changed or deleted, loses what the rule gave at their **next
  SSO sign-in**, not at once. [Suspend](#users-and-suspension) a user to cut their access at once.
- Group names are matched exactly, case included, against the **Groups claim** (OIDC) or the **Groups attribute** (SAML)
  of the connection. Without one, no groups are read and only **Every SSO user** rules apply.
- What an `ADMIN` gave by hand, a team membership or the `ADMIN` role, is never changed by a rule.
- A rule never takes the `ADMIN` role from the last `ADMIN`, nor from the last `ADMIN` with a password.
- A connection has at most 100 access rules. Create the teams first: a rule names an existing team, and goes away with
  its team.

## Requiring SSO

**Require SSO**, in the section **Require single sign-on**, needs a connection that is on. While SSO is required, the
users the connection manages sign in only through the IdP:

| What | While SSO is required |
| --- | --- |
| **Sign in with SSO** | Works. |
| The password on the sign-in page | Refused with **Single sign-on is required** (`ssoRequired`). |
| The password in Maven, npm, Docker or another package client | Refused (`ssoRequired`). |
| Changing the password, and an `ADMIN` resetting it | Refused (`ssoRequired`). |
| Personal access tokens, the `rp auth login` token and deploy tokens | Work. See [Tokens for Managed Users](#tokens-for-managed-users). |

Users that the connection does not manage keep signing in with their password. **Stop requiring SSO** switches it off.
While the connection is off, nobody is held to SSO, even when it stays required.

### The Local ADMIN and Getting Back In

An `ADMIN` with a password is never managed and never held to SSO, even when it was linked to the connection: that is
the break-glass. When the IdP is down or misconfigured, such an `ADMIN` signs in with the password, then fixes the
connection, switches it off or stops requiring SSO. Keep at least one `ADMIN` with a password. Repsy helps: it refuses to
require SSO when no `ADMIN` has a password, and an access rule never demotes the last one.

If no `ADMIN` can sign in, set `SSO_DISABLED=true` in the environment of the server and restart it. At startup Repsy
then switches the connection off and stops requiring SSO, which is recorded in the audit log as
`sso.connection.disable`. While the variable is set, the connection cannot be switched on. Remove it once the connection
is fixed: the connection stays off until an `ADMIN` switches it on again. To get into a lost password of an `ADMIN`, see
[Recovering a Lost Password](../recovering-a-lost-password/).

## Users and Suspension

On the **Users** page, managed users are marked **SSO**, and suspended users **Suspended**. Repsy only learns of a
change in the IdP at the next sign-in, so when someone leaves the company, suspend their user. An `ADMIN` can:

- **Suspend** a managed user. It loses its sessions and **every personal access token**, the `rp auth login` token
  included, and is refused at its next sign-in, through SSO or with a password, with **Your account is suspended**
  (`ssoAccountSuspended`). It also loses the team memberships and the `ADMIN` role that access rules gave it; what an
  `ADMIN` gave by hand is kept.
- **Reactivate** a suspended user. Revoked tokens stay revoked; the user creates new ones.
- **Release** a managed user: it becomes a local user again, no longer held to SSO and without the 90-day limit on its
  tokens. It can still sign in through SSO. A user that SSO created has no password until an `ADMIN` resets it.

## Tokens for Managed Users

A managed user signs in through the IdP, so package clients and `rp` need tokens:

- **Personal access tokens** of a managed user last at most **90 days**. A token created without an expiry date gets 90
  days; a later date is refused. See [Personal Access Tokens](../../getting-started/personal-access-tokens/).
- **`rp auth login`** opens the web UI in the browser; choose **Sign in with SSO** there. `rp` then stores a token as
  usual.
- **Deploy tokens** belong to a repository, not to a person, and are not affected by SSO. See
  [Creating a Deploy Token](../../getting-started/creating-a-deploy-token/).

## Removing the Connection

**Remove connection** under **Danger zone** removes the connection, its allowed domains and its access rules; nobody
signs in through it any more. Managed users are no longer managed and keep their users, teams and role. A user that SSO
created has no password until an `ADMIN` resets it. A new connection links nobody to the old IdP identities: a person
who signs in again is linked like an existing user.

## Environment Variables and Helm Values

| Variable | Default | Description |
| --- | --- | --- |
| `SSO_ENCRYPT_KEY` | empty | Encrypts the OIDC client secret in the database: base64 of at least 16 random bytes. Needed for OIDC. Back it up. |
| `SSO_SAML_SP_KEY` | empty | The SAML service provider's RSA private key in PEM (PKCS#8). It signs Repsy's SAML requests. Needed for SAML, with `SSO_SAML_SP_CERT`. |
| `SSO_SAML_SP_CERT` | empty | The X.509 certificate of `SSO_SAML_SP_KEY` in PEM, published in the service provider metadata. |
| `SSO_SAML_SP_KEY_NEXT`, `SSO_SAML_SP_CERT_NEXT` | empty | During a rotation, the next key pair. Its certificate is published next to the current one, so the IdP can trust it before it signs. |
| `SSO_DISABLED` | `false` | The recovery switch, read at startup: `true` switches the connection off and stops requiring SSO. See [The Local ADMIN and Getting Back In](#the-local-admin-and-getting-back-in). |
| `SSO_HTTP_ALLOWED_HOSTS` | empty | Comma-separated hosts of a test IdP that Repsy may call over plain `http` and at a private or loopback address. Leave it empty in production: every call to the IdP is then `https` to a public address. |
| `SSO_SAML_METADATA_REFRESH_CRON` | `0 17 3 * * *` | When the IdP of a SAML connection is read from a **Metadata URL**, the schedule on which the URL is read again (Spring cron, six fields), so that a new IdP certificate is taken without an `ADMIN`. |

To rotate the SAML key pair, set the new pair as `SSO_SAML_SP_KEY_NEXT` and `SSO_SAML_SP_CERT_NEXT`, let the IdP read the
service provider metadata again, then make the new pair the current one and remove the `_NEXT` variables.

### With the Helm Chart

The `sso` values of the [Helm chart](../../installation/installing-on-kubernetes-with-helm/) take the keys from existing
Secrets; the chart generates none, because a key that changes makes the stored connection unusable:

```bash
kubectl --namespace repsy create secret generic repsy-sso \
  --from-literal=sso-encrypt-key="$(openssl rand -base64 32)"
kubectl --namespace repsy create secret tls repsy-sso-saml --cert sp.crt --key sp.key
```

```yaml
sso:
  encryptKey:
    existingSecret: repsy-sso          # key sso-encrypt-key: SSO_ENCRYPT_KEY
  saml:
    existingSecret: repsy-sso-saml     # keys tls.key and tls.crt: SSO_SAML_SP_KEY, SSO_SAML_SP_CERT
```

| Value | Variable |
| --- | --- |
| `sso.encryptKey.existingSecret`, `sso.encryptKey.existingSecretKey` (`sso-encrypt-key`) | `SSO_ENCRYPT_KEY` |
| `sso.saml.existingSecret`, `sso.saml.keyKey` (`tls.key`), `sso.saml.certKey` (`tls.crt`) | `SSO_SAML_SP_KEY`, `SSO_SAML_SP_CERT` |
| `sso.saml.next.existingSecret`, `keyKey`, `certKey` | `SSO_SAML_SP_KEY_NEXT`, `SSO_SAML_SP_CERT_NEXT`; needs `sso.saml.existingSecret` |
| `sso.disabled` (`false`) | `SSO_DISABLED` |

A cert-manager Certificate can write the SAML pair too, with `privateKey.encoding: PKCS8`. To use `SSO_DISABLED`, set
`sso.disabled=true` and upgrade the release, then set it back to `false` once the connection is fixed. The `sso` values
come with chart 26.12.1; an older chart takes these variables in `extraEnv`, with `valueFrom.secretKeyRef`. Every chart
takes `SSO_HTTP_ALLOWED_HOSTS` and `SSO_SAML_METADATA_REFRESH_CRON` in `extraEnv`. See
[Set Other Repsy Settings](../../installation/installing-on-kubernetes-with-helm/#set-other-repsy-settings).

## Audit Log

The changes to single sign-on are recorded in the [audit log](../../getting-started/audit-log/):

| Action code | What it records |
| --- | --- |
| `sso.connection.create`, `sso.connection.update`, `sso.connection.delete` | Setting up, changing and removing the connection. The details name the `method` (`oidc` or `saml`) and whether it is enabled. A metadata refresh that changed the IdP is an update by the system with `changes` `idpMetadata`. |
| `sso.connection.disable` | The connection was switched off by `SSO_DISABLED` (`reason` `environment`). |
| `sso.identity.link` | An existing user was linked to the connection. |
| `sso.access-rule.create`, `sso.access-rule.update`, `sso.access-rule.delete` | Changes to the access rules (`rule`, `group`, and `team` or `role`). The changes the rules make at a sign-in are `team.member-add`, `team.member-remove` and `user.update` events of the system, with the `rule` in the details. |
| `sso.enforcement.change` | Switching **Require SSO** on or off (`from`, `to`). |
| `sso.member.suspend`, `sso.member.reactivate`, `sso.member.release` | Suspending (with the number of tokens revoked), reactivating and releasing a user. |

An SSO sign-in is an `auth.login` event whose `method` is `oidc` or `saml`, and a user that SSO created is a
`user.create` event with the same `method`. A refused SSO sign-in is recorded as a failed `auth.login` with the reason.

## What Is Not Supported

- **SCIM provisioning.** Users are created at the first sign-in, and group changes apply at the next sign-in. Suspend
  people who leave.
- **IdP-initiated SAML sign-in.** Start the sign-in from Repsy with **Sign in with SSO**; a SAML response that Repsy did
  not ask for is refused. Hide the app tile in your IdP's dashboard.
- **Single logout (SLO).** Signing out of Repsy does not sign you out of the IdP, and the other way round.
- **Encrypted SAML assertions.** Turn assertion encryption off at the IdP.
- **More than one connection** per instance.

## Panel API

The routes are `/api/sso/connection` (`GET`, `PUT`, `DELETE`) and `/api/sso/connection/access-rules`, for an `ADMIN`
signed in to the web UI; a personal access token is refused. Suspending, reactivating and releasing a user are
`POST /api/users/<user-id>/actions/suspend`, `reactivate` and `release`. See
[Using the Panel API](../../api-integration/using-the-panel-api/).
