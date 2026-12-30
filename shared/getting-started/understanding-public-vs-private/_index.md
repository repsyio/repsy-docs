+++
title = "Understanding Public vs Private"
weight = 130
chapter = true
description = "Learn how public and private repositories differ, who can read and write in each, and how to switch a repository's visibility."
+++


### Understanding Public vs Private Repositories

Repsy repositories can be either private or public.  
Each visibility type serves different use cases depending on how you want others to access your packages.

Visibility only decides whether **anonymous** callers can read a repository. It does not restrict a repository to
specific users. See [Who Can Do What](#who-can-do-what) below.

### Private Repositories

Private is the default setting for all repositories created in Repsy.

- Requires authentication for both publishing and downloading: {{< product "cloud" >}}a signed-in user account or a deploy token{{< /product >}}{{< product "os" >}}a user account, a personal access token or a deploy token{{< /product >}}
- Ideal for internal tools, private libraries, or CI/CD workflows
- Anonymous callers have no access

"Private" means **login required**, not "restricted to specific users". Every user account on the instance can read
and modify every private repository.

### Public Repositories

Public repositories allow open access for downloading packages.

- No authentication needed to download packages
- Publishing still requires authentication
- Suitable for open-source packages or publicly shared tools

Even when a repository is public, only authenticated users can publish or modify packages.

{{< product "os" >}}
Visibility applies to package clients such as `mvn`, `npm`, `pip` or `docker`. The web UI is different: it asks
every visitor to sign in first, so an anonymous visitor cannot browse the packages of a public repository there.
{{< /product >}}

### Who Can Do What

{{< product "cloud" >}}
Repsy has no per-repository owners or access lists. What a caller may do depends only on whether they are signed in,
and on their role:

| Caller | Public repository | Private repository |
| --- | --- | --- |
| Anonymous | Read | No access |
| Signed-in `USER` | Read and write | Read and write |
| `ADMIN` | Everything a `USER` can do, plus manage | Everything a `USER` can do, plus manage |

Every user account on the instance can read and modify every repository, including private ones, and can see their
names.

Only *manage* operations need the `ADMIN` role:

- Creating a repository
- Renaming a repository, or changing its description and settings (including its visibility)
- Deleting a repository
- Deleting a repository's artifacts and versions
- Managing a repository's deploy tokens
- Managing users
{{< /product >}}

{{< product "os" >}}
Repsy has no per-repository owners. What a caller may do depends on whether they are signed in, on their role, and on the
[teams](../../administration/managing-teams/) they are in:

| Caller | Public repository | Private repository |
| --- | --- | --- |
| Anonymous | Read | No access |
| Signed-in `USER` | Read and write | Read and write |
| `USER` in a team with `MANAGE` on the repository | Read, write and manage | Read, write and manage |
| `ADMIN` | Everything a `USER` can do, plus manage | Everything a `USER` can do, plus manage |

Every user account on the instance can read and modify every repository, including private ones, and can see their
names.

Creating a repository and managing users need the `ADMIN` role. The other *manage* operations need the `ADMIN` role or a
team with the `MANAGE` permission on the repository:

- Renaming a repository, or changing its description and settings (including its visibility)
- Deleting a repository
- Deleting a repository's artifacts and versions
- Managing a repository's deploy tokens
{{< /product >}}

{{< product "os" >}}
The package clients follow the same rule as the web UI. What removes stored files is a manage operation there as well:
`npm unpublish`, deleting a Helm chart version with `DELETE /api/charts/<name>/<version>` and deleting a Docker manifest or
tag all need the right to manage the repository. A user without it and a deploy token are refused with `401`. What only changes what a
repository advertises needs write access: `npm deprecate`, `npm dist-tag`, `cargo yank`, unlisting a NuGet package and
`gem yank`. A deploy token reads and, unless it is read-only, writes, but it **never** manages, so a CI credential can
publish and cannot delete what it published.
{{< /product >}}

### Keeping Repositories Apart

If you need some repositories to stay hidden from some people, keep this model in mind:

- **Give CI jobs and external parties a deploy token, not a user account.** A deploy token is scoped to a single
  repository and can be read-only, so it gives access to that repository and nothing else. Anyone who can sign in
  can read every repository, so a user account is not a way to share just one.
  See [Creating a Deploy Token](../creating-a-deploy-token/).
- **Only create user accounts for people you trust with every repository on the instance.**
- **Run one Repsy instance per team** when repositories must be kept apart between teams.

### Switching Visibility

You can change a repository’s visibility at any time. This needs the `ADMIN` role{{< product "os" >}}, or a team with the `MANAGE` permission on the repository{{< /product >}}:

{{< product "cloud" >}}
- Go to the Repositories tab
- Open the more options menu (⋮) next to the repository
- Click Settings
- Toggle the Private setting on or off
- Save your changes
{{< /product >}}

{{< product "os" >}}
- Go to the **Repositories** page
- Open the more options menu (⋮) next to the repository, or open the repository itself
- Click **Settings**
- In the **Visibility** section, switch the toggle between **Private** and **Public**. There is nothing to save: the
  change takes effect as soon as you flip the switch.

See [Configuring Repository Settings](../../repositories/configuring-repository-settings/#visibility) for the details.
{{< /product >}}

Changes apply immediately, and you can switch back anytime.
