+++
title = "Managing Users"
weight = 164
description = "Create, edit, reset the password of and delete users, and see what the ADMIN and USER roles allow in the web UI."
+++

# Managing Users

Repsy Open Source has its own user database. Every account is created by an administrator, and every account has one of
two roles: `ADMIN` or `USER`. This page explains what the roles allow and how to create, edit and delete users in the
web UI.

## Roles and access

Repsy has no per-repository access lists and no repository owners. What a caller may do depends on whether they are
signed in, on their role and on the [teams](../managing-teams/) they belong to:

| Caller | Public repository | Private repository |
| --- | --- | --- |
| Anonymous (no credentials) | Read | No access |
| `USER` | Read and write | Read and write |
| `ADMIN` | Read, write and manage | Read, write and manage |

"Private" therefore means "login required", not "restricted to certain users". **Every user account on the instance can
read and write every repository, including the private ones.** Management needs the `ADMIN` role:

- creating, renaming and deleting repositories, and changing their settings,
- deleting packages and versions,
- creating, rotating and revoking deploy tokens,
- managing users,
- opening the **Users**, **Security**, **Single sign-on**, **Storage encryption** and **Audit log** pages of the web UI.
  They are hidden from a `USER`, and a `USER` who opens their address is sent to the dashboard.

A `USER` who calls a management operation from the web UI gets `403 Access Denied` and stays signed in.

The one exception is a team: a `USER` who is a member of a team with the `MANAGE` permission on a repository manages
that repository, its settings, packages and deploy tokens included. Creating repositories and managing users and teams
stay with the `ADMIN` role. See [Managing Teams](../managing-teams/).

Only create accounts for people you trust with every repository of the instance. To give a CI job, an outside
contractor or a single team access to one repository, use a [deploy token](../authenticating-from-ci/#deploy-tokens)
instead of an account. To keep the repositories of two teams apart, run one Repsy instance per team.

## The first administrator

The first start of a new instance creates one `ADMIN` user named `admin`, together with the default repositories. Its
password is the value of `ADMIN_INITIAL_PASSWORD` if you set it, and a random password otherwise. In the second case
Repsy logs the password once, at `WARN` level:

```bash
docker logs repsy 2>&1 | grep "temporarily generated password"
```

`ADMIN_INITIAL_PASSWORD` is only used when the instance has no admin yet. Changing it later does not change the
password of an existing account. If you set it, it must follow the password rules below, or Repsy refuses to start.

## Rules for usernames and passwords

Repsy enforces the same rules when you create a user, edit one, or when a user changes their own account:

| | Rule |
| --- | --- |
| Username | 3 to 25 characters: lowercase letters `a-z`, digits, `_` and `-`. |
| Password | 6 to 50 characters, with at least one lowercase letter, one uppercase letter and one digit, and no whitespace. |

Also:

- A username that is already taken is refused with "Username is in use. Please try another one." So are the names Repsy
  reserves for its own use, such as `repsy`, `docker`, `maven`, `npm` and `anonymous`. Reserved names are compared
  without regard to case, and the message is the same as for a taken name.
- Usernames are case-sensitive at sign-in, but new usernames cannot contain capital letters.
- An account created by an earlier release may have a name that breaks the rules, for example one with capital letters.
  It keeps working: its owner signs in with the exact name they always used. When you edit such an account, you have to
  give it a name that follows the rules. The [password reset marker file](../recovering-a-lost-password/) works only for
  names that follow the rules, so use **Reset password** in the web UI for the others.

## Working with users

Sign in as an administrator and open **Users** in the sidebar. The list shows each user's name, role, creation date and
last sign-in, and you can search by username. Every change below, and every sign-in, is recorded in the
[audit log](../../getting-started/audit-log/).

{{< figure src="os/administration/managing-users/users-list.png" alt="The user management page listing the users of the instance." caption="The **Users** page with the role, the creation date and the last login of each user. Every row has **Reset password** and a ⋮ menu." >}}

### Create a user

1. Click **Create User**.
2. Enter a username, a password and the same password again under **Confirm Password**.
3. Switch **Role** to **Admin** if the user needs to manage Repsy. Leave it on **User** otherwise.
4. Click **Create User**.

Tell the person their username and password. They can change both on their own **Profile** page.

{{< figure src="os/administration/managing-users/create-user-dialog.png" alt="The dialog for creating a user, with fields for the username, the password and its confirmation, and a switch for the role." caption="The **Create User** dialog. The **Role** switch is on **User**; switch it to **Admin** for an administrator." >}}

### Edit a user

Open the menu of the user's row and choose **Edit**. You can change the username and the role. When you rename a user,
their web UI sessions end and they sign in again with the new name. Clients that use the old username and their password
need the new name too. The sessions the user's package manager holds (a Docker login, an npm login token, a Cargo
token) end as well, and the user logs in again. Deploy tokens are not affected. Changing only the role changes none of
this.

### Reset a user's password

Click **Reset password** in the user's row and confirm. Repsy generates a random password, shows it once, and signs the
user out of every web UI session. The old password stops working at once, and so does every session the user's package
manager holds (a Docker login, an npm login token, a Cargo token): the next request answers `401`, and the user logs in
again with the new password. Deploy tokens are not affected. Copy the new password and hand it to the user over a secure
channel. They should change it after signing in.

If you reset your own password, you are signed out as well. To keep your session, change your own password on your
**Profile** page instead.

### Delete a user

Open the menu of the user's row, choose **Delete** and confirm. The account and its sessions are gone, and the user
leaves their teams. Repsy stores no
owner for repositories or packages, so nothing else is deleted with the user: their repositories, packages and deploy
tokens stay as they are.

### Users of single sign-on

When the instance has a [single sign-on](../single-sign-on/) connection, the users it manages are marked **SSO**. Their
row menu offers **Suspend**, **Reactivate** and **Release**, see
[Users and Suspension](../single-sign-on/#users-and-suspension). While SSO is required, **Reset password** is not
offered for them: they sign in through the identity provider.

## The last administrator

Repsy always keeps at least one administrator. It refuses to delete the only `ADMIN` ("You cannot delete the last admin
user.") and it refuses to change its role to `USER` ("You cannot remove the admin role from the last admin user."). The
web UI shows this before you try: deleting the last admin says "Cannot delete the last admin user. Create another admin
first.", and the edit dialog says "Role cannot be changed. This is the only admin user". Create a second admin first if
you want to replace the only one.

If you lose access to the only administrator, see [Recovering a Lost Password](../recovering-a-lost-password/).
