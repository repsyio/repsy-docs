+++
title = "Single Sign-On"
chapter = true
weight = 149
description = "Let the members of an organization sign in through your identity provider with OIDC or SAML: connection, domains, access rules, require SSO and tokens."
+++

# Single Sign-On

Single sign-on (SSO) lets the members of an [organization](../) sign in to Repsy through your company's identity
provider (IdP), such as Okta, Microsoft Entra ID, Google Workspace or Keycloak, with OpenID Connect (OIDC) or SAML 2.0.
Your IdP decides who may sign in; Repsy creates their accounts, puts them into teams and can refuse every other way into
the organization's repositories.

Single sign-on is included in every paid plan (Pro, Popular and Enterprise); it is not available on the Free plan. See
the [pricing page](https://repsy.io/pricing).

## Concepts

| Term | What it is |
| --- | --- |
| **Connection** | The link between one organization and one IdP, over OIDC or SAML. An organization has at most one connection; a personal account has none. |
| **Verified domain** | An e-mail domain, such as `example.com`, that the organization proved it owns with a DNS TXT record. People whose e-mail is on a verified domain find the connection from **Sign in with SSO**. |
| **Managed account** | A Repsy account that the connection manages: it signs in through the IdP, and an Owner can suspend it. An account becomes managed at its first SSO sign-in with an e-mail of a verified domain. Owners are never managed. |
| **Access rule** | A mapping from an IdP group to a team of the organization, applied at each SSO sign-in. |
| **Require SSO** | A setting that lets members other than the Owners reach the organization's repositories only with a credential of an SSO sign-in. |

## Setting Up Single Sign-On

An Owner sets up SSO on the organization's **Settings** page, tab **Single sign-on**. The page has the sections
**Connection**, **Domains**, **Access rules**, **Require SSO** and **Danger zone**, which you go through in that order:

{{< steps >}}
### Create the connection

Under **Connection**, choose the **Protocol**, **OpenID Connect** or **SAML 2.0**, fill in what your IdP gives you and
click **Save**. After the first save the page shows what to enter at the IdP: the **Redirect URI** for OIDC, or the
**Service provider metadata URL**, **Entity ID (audience)** and **ACS URL (reply URL)** for SAML. Then finish the
application at your IdP. The guides below go through each IdP field by field.

### Add and verify your domains

Under **Domains**, enter a domain and click **Add domain**. Publish the TXT record that the page shows at your DNS
provider, then click **Verify**. See [Verifying a Domain](#verifying-a-domain).

### Test the sign-in

Turn on **Members can sign in through this connection** and save. **Test sign-in** opens the organization's sign-in
link in a new tab; use a private window to test another person's account. An Owner can sign in through the connection
before any domain is verified, so you can test the IdP side first.

### Map groups to teams

Optionally, under **Access rules**, put the people of IdP groups into teams. See [Access Rules](#access-rules).

### Require SSO

When the sign-in works, click **Require SSO**. See [Requiring SSO](#requiring-sso).
{{< /steps >}}

### Guides for Identity Providers

- [Okta](okta/) (OIDC and SAML)
- [Microsoft Entra ID](microsoft-entra-id/) (OIDC and SAML)
- [Google Workspace](google-workspace/) (OIDC and SAML)
- [Any OIDC or SAML Provider](generic-oidc-and-saml/): every field, claim and attribute Repsy uses, for Keycloak,
  Auth0, OneLogin, JumpCloud, ADFS and the others

## Verifying a Domain

A domain proves the organization owns it with a TXT record:

| Name | Value |
| --- | --- |
| `_repsy-sso.<domain>` | `repsy-sso-verification=<token>` |

The panel shows the exact name and value, with copy buttons, next to the domain. After you publish the record, click
**Verify**. If Repsy does not find the record yet, the panel says so; DNS changes can take a while, so try again
later.

- **Exact domains only.** `example.com` covers `jane@example.com`, not `jane@eu.example.com`. Add and verify each
  subdomain that people's e-mail addresses use.
- **Keep the record.** Repsy checks every verified domain once a day. A domain whose record has been missing for 3
  days loses its verification.
- **One organization per domain.** A domain that another organization's connection holds cannot be added
  (`ssoDomainTaken`), and public mail domains such as `gmail.com` or `outlook.com` cannot be added at all
  (`ssoDomainNotAllowed`).

**Remove** a domain to stop its people from finding the connection.

## Signing In

A member signs in on the Repsy sign-in page with **Sign in with SSO**: they enter their **Work e-mail** and click
**Continue with SSO**. Repsy finds the connection from the domain of the e-mail and sends them to the IdP. Only an
enabled connection with that domain verified is found.

Each organization also has a direct sign-in link, shown on the **Single sign-on** page as **Sign-in link for your
members**:

```
https://repsy.io/sso/<organization>
```

Repsy does not ask for its own two-factor code after an SSO sign-in: the IdP is responsible for it.

### First Sign-In

- **A new person.** Someone whose e-mail has no Repsy account yet gets one at the first sign-in, without a password and
  with a generated username such as `user12345678`. They become a member of the organization, and the account is
  managed. A new member needs a free seat in the organization's plan.
- **An existing account.** If a Repsy account with that e-mail already exists, Repsy never takes it over by the e-mail
  alone: the person is asked to sign in to that account once to link it (**Sign in to link**, then **Link my
  account**). From then on, the organization manages the account and they sign in through SSO.

## Access Rules

An access rule puts the people of an **IdP group** into a **Team** of the organization. Leave the group empty for a
rule that applies to **every member**. Repository permissions then come from the team's grants, as described under
[Teams](../#teams).

- Rules are applied at each SSO sign-in of a managed member. Repsy adds the member to the teams of the rules that match
  their groups and takes them out of the teams that SSO had added them to and that no rule matches any more.
- Someone who leaves a group in the IdP, or whose rule is removed, leaves the team at their **next SSO sign-in**, not at
  once. Suspend a member to cut their access at once.
- Group names are matched exactly, case included, against the groups claim (OIDC) or the groups attribute (SAML)
  that you set on the connection. Without one, no groups are read and only **Every member** rules apply.
- Members an Owner added to a team by hand are never changed by a rule.
- A connection has at most 100 access rules. Create the teams first: a rule names an existing team.

## Requiring SSO

**Require SSO** needs at least one verified domain. While it is on, members other than the Owners reach the
organization's repositories and pages only with a credential that an SSO sign-in to the organization authorized:

| Credential | While SSO is required |
| --- | --- |
| A panel session opened with **Sign in with SSO** | Works. |
| A panel session opened with a password | Signs in, but the organization's repositories and pages answer `403` with the code `ssoRequired`. Personal repositories still work. |
| A personal access token, a `rp auth login` token or a connected MCP application | Works when it was created in an SSO session, or authorized from one; otherwise `403` with the code `ssoAuthorizationRequired`. See [Tokens for Managed Accounts](#tokens-for-managed-accounts). |
| The account password in Maven, npm, Docker or another package client | Refused for the organization's repositories (`ssoRequired`), because a password never comes from an SSO sign-in. |

The rule applies to every member who is not an Owner, managed or not: a member who was invited and signs in with a
password has to sign in through SSO too. **Stop requiring SSO** switches it off.

While the organization requires SSO, the panel hides the password change and the linked Google, GitHub and GitLab
sign-ins of its managed accounts.

### Owners and Getting Back In

Owners are never managed and never limited by **Require SSO**: they keep signing in with their password. That is the
way back in when the IdP is down or misconfigured: an Owner signs in with the password, then fixes the connection,
switches it off or stops requiring SSO. Keep at least one Owner who can sign in with a password and MFA.

If no Owner can get in, contact Repsy support. Support can switch the organization's connection off and stop requiring
SSO; that is recorded in the organization's audit log.

## Members and Suspension

On the organization's **Members** page, SSO members are marked **SSO** with their last SSO sign-in. An Owner can:

- **Suspend** a member who is not an Owner. None of their access to the organization works while they are suspended,
  and their SSO authorizations end. An account that the connection manages also loses its sessions and **every personal
  access token**, its connected applications included, and cannot sign in through SSO until it is reactivated (its
  sign-in shows **Your account is suspended**). Their teams and permissions are kept. Use it when someone leaves the
  company, because Repsy only learns of a change in the IdP at the next sign-in.
- **Reactivate** a suspended member. Revoked tokens stay revoked; the member creates new ones.
- **Release** an SSO member: the membership becomes an ordinary one and the account is no longer managed. They keep
  their access as a member.

## Tokens for Managed Accounts

A managed account has no password that package clients or `rp` could use. Use tokens instead:

- **Personal access tokens** of a managed account last at most **90 days**. A token created without an expiry date
  gets 90 days; a later date is refused. See [Personal Access Tokens](../../personal-access-tokens/).
- **A token created while you are signed in with SSO** is authorized for the organization at once. A token created
  otherwise is authorized from an SSO session: in **Settings**, **Access tokens**, choose the organization under
  **Authorize for SSO** next to the token.
- **`rp auth login`**: choose **Sign in with SSO** on the page that opens in the browser. The token that `rp` stores
  is authorized. See [CLI Authentication](../../../cli/authentication/).
- **Connected applications** (MCP clients such as claude.ai): one you approve while you are signed in with SSO is
  authorized for the organization. See [Connecting claude.ai and ChatGPT](../../../cli/mcp/remote/).
- **Deploy tokens** belong to a repository, not to a person, and are not limited by **Require SSO**.

When a credential is refused, the message names what to do: `rp` and the MCP tools answer `ssoRequired` or
`ssoAuthorizationRequired` with a hint to run `rp auth login` and choose **Sign in with SSO**.

## Plans and Downgrades

Setting up, saving the connection, adding and verifying domains and every SSO sign-in need a plan that includes
single sign-on. On the Free plan the **Single sign-on** page shows an upgrade notice; you can still read and remove the
connection.

When an organization moves to the Free plan, its connection is switched off and SSO is no longer required: members
sign in with their passwords again. Domains, access rules and the links of managed accounts are kept. After an upgrade the connection stays off until an Owner switches it
on again.

## Removing the Connection

**Remove connection** under **Danger zone** removes the connection and its domains; nobody signs in through it any
more. Managed accounts are no longer managed and keep their access as members.

## Audit Log

The changes to single sign-on are recorded in the organization's [audit log](../../audit-log/):

| Action code | What it records |
| --- | --- |
| `sso.connection.create`, `sso.connection.update`, `sso.connection.delete` | Setting up, changing and removing the connection. The details name the `method` (`oidc` or `saml`), whether it is enabled and whether the client secret changed. A daily refresh of SAML metadata that changed something is an update with `changes` `idpMetadata`. |
| `sso.connection.disable` | The connection was switched off by a downgrade (`reason` `plan`) or by Repsy support (`reason` `operator`). |
| `sso.domain.add`, `sso.domain.verify`, `sso.domain.unverify`, `sso.domain.remove` | Adding, verifying and removing a domain, and a domain that lost its verification because its TXT record was gone. |
| `sso.identity.link` | An existing account was linked to the connection. |
| `sso.access-rule.create`, `sso.access-rule.update`, `sso.access-rule.delete` | Changes to the access rules (`rule`, `group`, `team`). The team changes the rules make are `org.team.member-add` and `org.team.member-remove` events of the actor `SYSTEM`. |
| `sso.enforcement.change` | Switching **Require SSO** on or off (`from`, `to`). |
| `sso.member.suspend`, `sso.member.reactivate`, `sso.member.release` | Suspending (with the number of tokens revoked), reactivating and releasing a member. |
| `sso.token.authorize` | A personal access token was authorized for the organization. |

An SSO sign-in is an `auth.login` event whose `method` is `oidc` or `saml`. A refused SSO sign-in is recorded as a
failed `auth.login` in the organization's log, with the reason.

## What Is Not Supported

- **SCIM provisioning.** Accounts are created at the first sign-in, and group changes apply at the next sign-in.
  Suspend people who leave.
- **IdP-initiated SAML sign-in.** Start the sign-in from Repsy (**Sign in with SSO** or the sign-in link); a SAML
  response that Repsy did not ask for is refused. Hide the app tile in your IdP's dashboard, or point it at the
  sign-in link.
- **Single logout (SLO).** Signing out of Repsy does not sign you out of the IdP, and the other way round.
- **Encrypted SAML assertions.** Turn assertion encryption off at the IdP.
- **Several connections per organization**, and connections for personal accounts.

## Panel API

The routes are under `/api/orgs/<organization>/sso/connection` (the connection, `/domains` and `/access-rules`) and
`/api/orgs/<organization>/members/<username>/actions/suspend`, `reactivate` and `release`, for an Owner. A token is
authorized with `PUT /api/profile/access-tokens/<token-id>/sso-authorizations/<organization>` from an SSO session. See
the [Panel API Changelog](../../../api-integration/panel-api-changelog/).
