+++
title = "Creating a Deploy Token"
weight = 140
chapter = true
description = "Create a deploy token for a single repository, use it in your client instead of a password, and rotate or revoke it."
+++


### Creating a Deploy Token

A deploy token is a credential that belongs to a single repository. Use it instead of a user account password in CI
jobs and when you give an external party access to a repository: it opens that repository and nothing else, and you can
rotate or revoke it without touching any user account. See
[Keeping Repositories Apart](../understanding-public-vs-private/#keeping-repositories-apart) for when to choose a
deploy token over a user account.

Anyone can already download from a public repository without credentials, so deploy tokens matter most for private
repositories and for publishing.

### What a Deploy Token Can Do

- **One repository only.** A token works for the repository it was created in. Repsy rejects it for every other
  repository.
- **Read/Write or Read Only.** A read-only token can download packages but is rejected for publishing and for any change
  to the repository.
- **Expires within one year.** Every token has an expiry date, at most 365 days after you create it. There is no token
  that never expires.
- **Works with every package type.** Package manager clients accept the token in place of your password. See
  [Use the token in your client](#use-the-token-in-your-client) below.

{{< product "os" >}}
A token never deletes. It reads and, unless it is read-only, writes, but it can not manage, so it can not remove stored
files: `npm unpublish`, deleting a Helm chart version and deleting a Docker manifest need the right to manage the repository
and refuse every deploy token with `401`. Hiding a version, for example with `npm deprecate` or `cargo yank`, is writing and works.

You create a token in the **Create Deploy Token** dialog, which the **Create Token** button in the repository settings opens:

{{< figure src="os/getting-started/creating-a-deploy-token/create-token-dialog.png" alt="The Create Deploy Token dialog with the fields Name, Username and Description filled in, the access type Read/Write selected and an expiration date." caption="The **Create Deploy Token** dialog. Fill it in as described in the steps below and click **Create**." >}}
{{< /product >}}

{{< steps >}}
### Create the token

{{< product "cloud" >}}You need the `ADMIN` role. Only administrators can create, list, rotate or revoke deploy tokens.{{< /product >}}{{< product "os" >}}You need the `ADMIN` role, or a [team](../../administration/managing-teams/) with the `MANAGE` permission on the repository. A member of such a team opens the repository and clicks **Settings** there, because only administrators have the more options menu (⋮).{{< /product >}}

1. Go to the **Repositories** tab.
2. Open the more options menu (⋮) next to the repository.
3. Click **Settings**.
4. In the **Deploy Tokens** section, click **Create Token**.
5. Fill in the form and click **Create**.

The form has these fields:

| Field | Required | Details |
| --- | --- | --- |
| Name | Yes | 1 to 80 characters. |
| Username | No | 3 to 25 characters: lowercase letters, digits, `_` and `-`. If you leave it empty, Repsy generates one that starts with `repsy-deploy-token-`. |
| Description | No | Up to 500 characters. |
| Access Type | No | **Read/Write** (the default) or **Read Only**. |
| Expiration Date | No | From tomorrow up to 365 days from today. The form starts at 365 days from today. |

{{< product "os" >}}
The limit is not only a rule of the form: a request to the API of the web UI with a later expiration date is refused with `400` and the message id `deployTokenExpirationTooLate` ("A deploy token can expire in 365 days at most.").
{{< /product >}}

The **Deploy Tokens** table then lists each token with its name, username, creation date, expiry date and permissions
(`R/W` or `R/O`).

### Save the token

Repsy shows the token username and the token itself once, right after you create it. Copy both and store the token in
your CI system's secret store or in a password manager. Do not commit it to version control.

Repsy keeps only a hash of the token, so it cannot show you the token again. If you lose it, [rotate the token](#rotating-and-revoking)
to get a new one.

### Use the token in your client

Wherever a client configuration asks for your Repsy password, enter the deploy token instead. The token value is the
credential: Repsy matches only the token and does not check the username. The username shown in the **Username** column
of the **Deploy Tokens** table is a label that helps you tell tokens apart. Clients that require a username can send
any value, and the configure action in the **Actions** column of that table shows client snippets that already contain
the token's username. Cargo takes only the token. If the value in the password field is not a valid deploy token of that
repository, Repsy checks the pair as an account username and password instead.

{{< product "cloud" >}}
| Package type | Where the credential goes | Username | Password |
| --- | --- | --- | --- |
| [Maven](../../maven/using-private-maven-repository/) | The `<server>` entry with the id `repsy` in `~/.m2/settings.xml` | Any value | Token |
| [npm](../../npm/publishing-an-npm-package/) | The prompts of `npm login` | Any value | Token |
| [PyPI](../../pypi/publishing-a-pypi-package/) | The `[repsy]` section of `~/.pypirc` | Any value | Token |
| [Docker](../../docker/publishing-a-docker-image/) | The prompts of `docker login repo.repsy.io` | Any value | Token |
| [Cargo](../../cargo/publishing-a-cargo-crate/) | The prompt of `cargo login --registry repsy` | Not used | Token |
| [Go](../../go/installing-a-go-module/) | The `machine repo.repsy.io` entry in `~/.netrc` | Any value | Token |
| [Helm](../../helm/publishing-a-helm-chart/) | The `--password` option of `helm repo add` or `helm registry login` | Any value | Token |
| [NuGet](../../nuget/publishing-a-nuget-package/) | The `ClearTextPassword` value in your user-level `NuGet.Config` | Any value | Token |
| [Ruby](../../ruby/publishing-a-ruby-gem/) | The Base64-encoded `username:password` value in `~/.gem/credentials` | Any value | Token |
{{< /product >}}

{{< product "os" >}}
| Package type | Where the credential goes | Username | Password |
| --- | --- | --- | --- |
| [Maven](../../maven/using-private-maven-repository/) | The `<server>` entry with the id `repsy` in `~/.m2/settings.xml` | Any value | Token |
| [npm](../../npm/publishing-an-npm-package/) | The prompts of `npm login` | Any value | Token |
| [PyPI](../../pypi/publishing-a-pypi-package/) | The repository section of `~/.pypirc` | Any value | Token |
| [Docker](../../docker/publishing-a-docker-image/) | The prompts of `docker login <your-repsy-host>` | Any value | Token |
| [Cargo](../../cargo/publishing-a-cargo-crate/) | The prompt of `cargo login --registry repsy` | Not used | Token |
| [Go](../../go/using-go-modules-from-repsy/#give-the-go-command-your-credentials) | The `machine <your-repsy-host>` entry in `~/.netrc`, with the port when the address has one, for example `machine localhost:9443`; the address must use `https://` because the `go` command refuses to send credentials over plain HTTP | Any value | Token |
| [Helm](../../helm/publishing-a-helm-chart/) | The `--password` option of `helm repo add` or `helm registry login` | Any value | Token |
| [NuGet](../../nuget/publishing-a-nuget-package/) | The `ClearTextPassword` value in your user-level `NuGet.Config` | Any value | Token |
| [Ruby](../../ruby/publishing-a-ruby-gem/) | The Base64-encoded `username:password` value in `~/.gem/credentials` | Any value | Token |

`<your-repsy-host>` stands for the host and port of your repository address, for example `localhost:9090`. See
[Ports and Repository URLs](../ports-and-repository-urls/) for how the address is formed. The `--api-key` option of
[`dotnet nuget push`](../../nuget/publishing-and-restoring-nuget-packages-with-the-dotnet-cli/#push-the-package) also takes a deploy token or a personal access token, but never an account password.
{{< /product >}}

{{< product "cloud" >}}Each package type's page shows the full client configuration.{{< /product >}}{{< product "os" >}}The **Configure** dialog of the repository shows the full client configuration.{{< /product >}} In CI, pass the token through a secret environment
variable instead of writing it into a file that you commit.
{{< /steps >}}

### Rotating and Revoking

Both actions are in the **Actions** column of the **Deploy Tokens** table and need {{< product "cloud" >}}the `ADMIN` role{{< /product >}}{{< product "os" >}}the same permission as creating a token{{< /product >}}.

{{< product "os" >}}
{{< figure src="os/getting-started/creating-a-deploy-token/deploy-tokens-table.png" alt="The Deploy Tokens section of the repository settings with a Create Token button and a table of three tokens, each with its name, username, creation date, expiry date and permissions, and with three icons in the Actions column." caption="The **Deploy Tokens** section of the repository settings. The icons in the **Actions** column rotate a token, show its client configuration and delete it." >}}
{{< /product >}}

- **Rotate** issues a new token for the same entry. The old token stops working, so update every place that uses it.
  Repsy shows the new token once, like when you created the token.
- **Delete** revokes the token. It stops working immediately, and clients that still use it are refused.

Rotate a token when it may have leaked or when someone who knew it no longer needs access. Delete it when nothing should
use it any more.

Creating, rotating and revoking a token is recorded in the [audit log](../audit-log/), and so is everything a client
publishes or deletes with it, with the actor type `DEPLOY_TOKEN`. The actor is named by the token's
{{< product "cloud" >}}generated username{{< /product >}}{{< product "os" >}}name{{< /product >}}, so filter the log by
that **actor** to see what one token did.

### When a Token Expires

After its expiry date, Repsy rejects the token with a `401` response and the message "Deploy token expired." The
**Expires** column marks tokens that have expired or that expire within 7 days.

You cannot extend the expiry date of a token, and a token is never valid for more than one year. To keep a client
working, do one of these:

- **Create a new token.** It can be valid for up to 365 days from the day you create it.
- **Rotate the expired token.** Its validity starts again for the length it was created with, and it gets a new
  generated username. Because Repsy does not check the username, update only the token in your client configuration.
