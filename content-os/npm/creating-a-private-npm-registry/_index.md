+++
title = "Creating a Private npm Registry"
weight = 510
description = "Find the default npm registry, create more, and get the registry address and your credentials."
+++

There is no sign-up in Repsy Open Source: you use the repositories of your own instance. An npm registry is a repository of the type npm. A private registry needs a login to be read or written, and a public registry can be read without one; publishing needs credentials in both cases. This page shows how to find or create an npm registry and where to get the credentials that npm needs.

## The Default Registry

When Repsy creates the first administrator on its first start, it also creates a private npm repository named `npm` (and one private repository for every other package format). If you only need one registry, use it right away: its address is `{{% repo-url %}}/npm/`. `<your-repsy-host>` stands for the host and port of your instance; on a local instance with the default settings the address is `http://localhost:9090/npm/`.

{{< steps >}}
### Create a repository

You need the `ADMIN` role to create repositories. Other users can use every repository, but they cannot create one. They can rename, change or delete a repository only as a member of a [team](../../administration/managing-teams/) with the `MANAGE` permission on it.

1. Sign in to the web UI of your instance and go to the **Repositories** page.
2. Click **Create Repository**.
3. Select the type **npm**.
4. Enter a **Name**. It can have up to 25 characters: letters, digits, `_` and `-`, and it cannot start with `-`. Some names are reserved for the web UI and are refused, see [Creating Your First Repository](../../getting-started/creating-your-first-repository/).
5. Leave the visibility on **Private**, or switch it to **Public** if anyone should be able to download from the registry without credentials. You can change it later in the repository settings.
6. Optionally add a description and click **Create**.

### Find the registry address

The address of the registry is the repository address of your instance followed by the name of the repository and a slash:

```text
{{% repo-url %}}/<repo-name>/
```

Write the slash at the end wherever the address goes into an npm command or a configuration file. npm uses the address to find the credentials that belong to the registry, and an address without the slash can miss them, see [Authenticating with npm](../authenticating-with-npm/#scoped-registries-and-the-main-registry).

Open the repository in the web UI and click **Configure**. The dialog shows the login command and the commands that set the registry, with the address of the repository already filled in.

### Get your credentials

npm authenticates with one of these:

- **A user account.** Use the username and the password you sign in to the web UI with, in `npm login`.
- **A personal access token.** Use it in place of the password of your account. It reaches every repository you can reach, narrowed to the scopes you pick. See [Personal Access Tokens](../../getting-started/personal-access-tokens/).
- **A deploy token.** Open **Settings** of the repository (the more options menu (⋮) of the repository on the **Repositories** page), go to **Deploy Tokens**, click **Create Token**, fill in the form and copy the token when Repsy shows it. It is shown only once. A token belongs to one repository and is **Read/Write** or **Read Only**. Enter it where npm asks for the password, or put it into your `.npmrc` file. Repsy checks only the token, so the username can be any value.

Use a deploy token in CI jobs and whenever you give somebody access to one registry only. To create deploy tokens you need the `ADMIN` role, or membership in a [team](../../administration/managing-teams/) with the `MANAGE` permission on the repository. See [Creating a Deploy Token](../../getting-started/creating-a-deploy-token/).
{{< /steps >}}

{{< figure src="os/npm/publishing-an-npm-package/configure-dialog.png" alt="The NPM Configuration dialog with the npm login command and the npm config commands that set the registry." caption="The **Configure** dialog of an npm repository with the login command and the commands that set the registry. Your instance shows its own address instead of the demo address `repsy.example.com`." >}}

You can now publish to and install from your registry: see [Creating and Publishing an npm Package](../publishing-an-npm-package/) and [Installing an npm Package from Registry](../installing-an-npm-package/).
