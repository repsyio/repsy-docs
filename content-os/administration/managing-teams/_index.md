+++
title = "Managing Teams"
weight = 165
description = "Group users into teams and give a team the Manage permission on a repository, so that its members manage it without the ADMIN role."
+++

# Managing Teams

A team is a named group of users of the instance with a permission on some repositories. Its members get that
permission on top of their own. Administrators create and change teams; every signed-in user can see them.

## What a Team Changes

What a user may do on a repository is the highest of their own permission and the permissions of their teams on it.
Every user already reads and writes every repository, and an administrator manages every repository (see
[Roles and access](../managing-users/#roles-and-access)). So of the three permissions a team can have on a repository,
only **Manage** changes anything:

| Team permission | What its members get on the repository |
| --- | --- |
| `READ` | Nothing new: every user reads every repository. |
| `WRITE` | Nothing new: every user writes every repository. |
| `MANAGE` | A member with the `USER` role manages the repository, as an administrator would. |

`READ` and `WRITE` exist so that a team means the same in Repsy Open Source and in Repsy Cloud. A team does not hide a
repository from anybody.

Managing a repository through a team means:

- opening the repository's **Settings** and using its sections, such as deploy tokens, visibility and the audit log,
- deleting packages and versions in the web UI and the panel API,
- the deletes of the package clients, such as `npm unpublish`, deleting a Helm chart version or a Docker manifest,
- a [personal access token](../../getting-started/personal-access-tokens/) with the `repo:manage` scope, which then
  manages that repository too.

Creating repositories and managing users and teams still need the `ADMIN` role. The permission follows the team at
once: when a member leaves the team, or the grant is changed, revoked or its team deleted, the next request is checked
against the new permission.

## Who Can Do What

| | Every signed-in user | `ADMIN` |
| --- | --- | --- |
| See the teams, their members and their repositories | Yes | Yes |
| Create, rename and delete a team | No | Yes |
| Add and remove members | No | Yes |
| Grant, change and revoke a team's permission on a repository | No | Yes |

A personal access token with the `repo:read` scope reads the teams over the panel API as well.

## The Teams Page

Open **Teams** in the sidebar. The page lists every team with its name, description and slug, and opens a team when you
click it. The address of the list is `/users/teams`, and the address of a team is `/users/teams/<team-slug>`.

### Create a Team

1. Click **Create team**.
2. Enter a **Name** (up to 100 characters) and, if you like, a **Description** (up to 300 characters).
3. Click **Create**.

Repsy derives the team's slug from its name: the name in lower case, with every run of other characters than `a-z` and
`0-9` turned into one `-`, and no `-` at the start or end. `Platform Team` becomes `platform-team`. The slug names the
team in its address, in the panel API and in the audit log. A name whose slug another team already has is refused with
"A team with this name exists. Please try another name."

### Add and Remove Members

On the team's page, enter a username under **Members** and click **Add**. **Remove** in a member's row takes them out of
the team. A user can be a member of several teams. When a user is deleted, they leave all their teams.

### Grant a Team a Permission on a Repository

Under **Repositories**, enter the repository name, choose the permission and click **Grant**. To change the permission,
choose another one in the repository's row; **Revoke** takes it away. A team has at most one permission on a
repository. When the repository is deleted, the grant goes with it.

To give a team the same permission on every repository, including the ones created later, use **All repositories** above
the list. A grant on a single repository then only has an effect if it is higher.

### Delete a Team

Click **Delete team** on the team's page and confirm. Its members and its permissions on repositories are removed with
it; the users and the repositories stay.

The web UI has no field to rename a team. Rename it with `PATCH /api/teams/<team-slug>` (see below); the slug follows
the new name.

## Who Can Use a Repository

The **Users** section of a repository's **Settings** lists every user of the instance with their permission on that
repository and where it comes from:

- **Direct (user)** or **Direct (admin)**: the user's role, when no team raises it.
- **Team: `<team-slug>`**: a team grants more than the role. The label links to the team.

The section is shown to everyone who manages the repository.

## Teams in the Panel API

The routes are under `/api/teams` (see [Using the Panel API](../../api-integration/using-the-panel-api/)). Reading needs
a signed-in user or a personal access token with `repo:read`; every change needs an administrator.

| Operation | Request |
| --- | --- |
| List the teams | `GET /api/teams` |
| Create a team | `POST /api/teams` with `name` and optionally `description` |
| Read, change or delete one | `GET`, `PATCH` (with `name` and/or `description`) or `DELETE /api/teams/<team-slug>` |
| List the members | `GET /api/teams/<team-slug>/members` |
| Add or remove a member | `PUT` or `DELETE /api/teams/<team-slug>/members/<username>` |
| List the team's repositories | `GET /api/teams/<team-slug>/repos` |
| Grant or change a permission | `PUT /api/teams/<team-slug>/repos/<repo-name>` with `permission` (`READ`, `WRITE` or `MANAGE`) |
| Revoke a permission | `DELETE /api/teams/<team-slug>/repos/<repo-name>` |
| Grant or change a permission on every repository | `PUT /api/teams/<team-slug>/all-repos` with `permission` (`READ`, `WRITE` or `MANAGE`) |
| Revoke the permission on every repository | `DELETE /api/teams/<team-slug>/all-repos` |
| The users of a repository and the source of their permission | `GET /api/repos/<repo-name>/users` (needs Manage on the repository) |

The error codes are `teamExists` (`409`, the slug is taken), `teamNotFound`, `teamMemberNotFound` (the user is not a
member) and `teamGrantNotFound` (the team has no permission on the repository).

## In the Audit Log

Every change to a team is recorded in the [audit log](../../getting-started/audit-log/) with the target type `team`:
`team.create`, `team.update`, `team.delete`, `team.member-add`, `team.member-remove`, `team.repo-grant` and
`team.repo-revoke`. A grant or revoke also names the repository and, when a permission changes, the previous one.
