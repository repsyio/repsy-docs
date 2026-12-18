+++
title = "Organizations"
weight = 148
chapter = true
description = "Share repositories with a team: organizations, their roles, the base permission, teams, outside collaborators, billing and moving a repository into one."
+++


# Organizations

An organization is an account that owns repositories on behalf of a group of people. Nobody signs in as an
organization: its members sign in as themselves and work with its repositories under its name.

An organization's name is a username. People and organizations share one namespace, so its repositories have the
same addresses as a person's, with the organization's name as the owner:

```
https://repo.repsy.io/<organization>/<repository-name>
```

## Creating an Organization

Open the account switcher at the top of the panel and choose **Create organization**. Give it:

- a **name**: 3 to 25 characters of `a-z`, `0-9`, `_` and `-`, not taken by a person or another organization. The
  name cannot be changed later;
- a **billing e-mail**, where the organization's invoices go;
- an optional **display name**, shown in the panel.

You become its first **Owner**. A new organization starts on the Free plan. One person can have created at most 10
organizations, and at most 5 in an hour.

From the command line:

```bash
rp org create acme --billing-email billing@acme.example
rp org list
```

The account switcher moves the panel between your own account and the organizations you belong to. The repository
list shows the repositories of every account you can see, with the owner of each.

## Roles

| Role | What it can do |
| --- | --- |
| **Owner** | Everything: every repository of the organization, members and invitations, teams, settings, the plan and billing, the audit log, and deleting the organization. |
| **Member** | What the base permission, their teams and their collaborator grants allow on each repository. A member can leave the organization. |

An organization always has at least one Owner: the last Owner can be neither demoted nor removed, and cannot leave.

### Inviting Members

An Owner invites a person on the organization's **Members** page by username or e-mail address. An address that has no
Repsy account yet can be invited too. The invitation is mailed and stays valid for 7 days; the person accepts or
declines it from their own account. Members (besides the first Owner) and open invitations together count towards the
plan's collaborator limit.

An Owner removes a member on the same page. Removing a member also removes their collaborator grants on the
organization's repositories.

## Base Permission

The base permission is what every member may do on every repository of the organization, set by an Owner on the
**Settings** page:

| Base permission | Members can |
| --- | --- |
| **None** | Nothing by default; access comes only from teams and collaborator grants. |
| **Read** | Download from every repository of the organization, private ones included. |
| **Write** | Download and publish to every repository, and create new repositories in the organization. |

Only an Owner, or a member while the base permission is **Write**, can create a repository in the organization. In the
panel, pick the organization as the owner when you create the repository; from the command line:

```bash
rp repo create libs --format maven --owner acme
```

### Requiring MFA

An Owner can require multi-factor authentication for the organization (the Owner needs MFA of their own to switch it
on). A member without MFA then cannot use the organization's repositories or pages until they turn MFA on; the
Settings page lists them for the Owners.

### Single Sign-On

An Owner can let the members sign in through the company's identity provider with OIDC or SAML, put them into teams by
their IdP groups and require it for the organization's repositories. See [Single Sign-On](single-sign-on/).

## Teams

A team is a named group of members that is granted a permission on chosen repositories. An Owner creates teams, adds
members to them and grants each team **Read**, **Write** or **Manage** on a repository of the organization.

A member's permission on a repository is the **highest** of:

- the base permission,
- the grants of every team they are in,
- their own collaborator grant on that repository.

Taking a team's grant away, or removing a member from a team, lowers the member to the next highest of these.

```bash
rp org teams acme
rp org members acme
```

## Outside Collaborators

A repository of an organization can also be shared with a person who is not a member, the same way as any repository:
on its **Users** page, a person with Manage on the repository grants a Repsy user Read, Write or Manage on that one
repository. An outside collaborator sees only the repositories they are granted, not the organization's other
repositories, members or teams.

## Plan and Billing

An organization has its own plan, quota and invoices. Its repositories are charged to and limited by the
**organization's** plan, whoever publishes to them: the disk use and the monthly traffic count against the
organization, not against the member who uploaded.

An Owner manages the plan, the billing information, the payment cards and the invoices on the organization's
**Billing** page. The organization pays with its own cards; a card saved on an Owner's personal account is not used.

## Moving a Repository into an Organization

You can move a repository you own into an organization where you are an Owner: open the repository's **Settings**,
choose the organization under **Transfer Repository** and confirm.

- Its packages, deploy tokens, webhooks, settings and other collaborators move with it; nothing is copied or uploaded
  again.
- The repository's disk use moves from your plan to the organization's. The organization needs room for it in its
  plan's quota, and the name must be free in the organization.
- Your own collaborator grant on it is removed: you reach it as an Owner of the organization.
- The repository gets its new address, `<organization>/<repository-name>`. **The old address stops answering at once
  (there is no redirect)**, so update the URLs in your build files, client configuration and CI before or right after
  the move.

The move is recorded in the audit log of both accounts.

## Deleting an Organization

An Owner deletes the organization from its **Settings** page. Its repositories are deleted with it, like those of a
deleted personal account.

## Using the Command Line and MCP Tools

| Command | What it does |
| --- | --- |
| `rp org list` | Your organizations and your role in each. |
| `rp org create <name> --billing-email <address>` | Creates an organization. |
| `rp org members <org>` | Its members, their role and whether they use MFA. |
| `rp org teams <org>` | Its teams. |
| `rp repo create <name> --format <format> --owner <org>` | Creates a repository in the organization. |

Every repository command takes `--owner <org>` to address the organization's repositories, for example
`rp package list libs --owner acme`. Members, invitations, teams, settings and billing are managed in the panel.

For an AI assistant connected through [MCP](../../cli/mcp/), `whoami` lists your organizations, `list_repos` names the
owner of each repository, and the tools that take an `owner` reach the organization's repositories.

## Panel API

The routes are under `/api/orgs` (members, invitations, settings, teams, usage and billing of one organization at
`/api/orgs/<organization>/...`); see the [Panel API Changelog](../../api-integration/panel-api-changelog/). A
repository of an organization uses the usual repository routes with the organization as `<username>`:
`/api/repos/<organization>/<repository-name>/...`.
