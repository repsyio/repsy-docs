+++
title = "Microsoft Entra ID"
weight = 133
description = "Connect Microsoft Entra ID (formerly Azure AD) to a Repsy organization with OpenID Connect or SAML 2.0, including the email and groups claims."
+++

# Microsoft Entra ID

Connect Microsoft Entra ID (formerly Azure Active Directory) with OpenID Connect or SAML 2.0. You need an Entra
administrator who can register applications and an Owner of the Repsy organization. The steps around this page are in
[Single Sign-On](../); every field is explained in [Any OIDC or SAML Provider](../generic-oidc-and-saml/).

The names of Entra's menus and fields change from time to time; if one differs, look for the same setting nearby.

{{% notice note %}}
Entra sends groups as their **object IDs** (GUIDs such as `5f1c2a3e-...`), not as their names, unless they are groups
synchronized from an on-premises directory with names configured. Write the object ID as the **IdP group** of an
[access rule](../#access-rules). A person in more than about 150 (SAML) or 200 (OIDC) groups gets no groups claim at
all; choose **Groups assigned to the application** to avoid that.
{{% /notice %}}

## OpenID Connect

{{< steps >}}
### Register the application

In the Microsoft Entra admin center, open **App registrations**, **New registration**. Name it `Repsy`, choose
**Accounts in this organizational directory only**, and set the **Redirect URI** to the platform **Web** and the
address:

```
https://api.repsy.io/api/auth/sso/oidc/callback
```

Register it, and note the **Application (client) ID** and the **Directory (tenant) ID** on its **Overview**.

### Create a client secret

Under **Certificates & secrets**, **Client secrets**, **New client secret**. Copy its **Value** (not the secret ID); it
is shown only once. Note when it expires: the sign-in stops working then, until you enter a new secret in Repsy.

### Add the email and groups claims

Entra does not put `email` in the ID token by default. Under **Token configuration**, **Add optional claim**, choose the
token type **ID** and the claim `email`. Then, to use access rules by group, **Add groups claim**: choose **Security
groups** or **Groups assigned to the application**, and for the **ID** token keep **Group ID**.

The `email` claim holds the user's **Email** (mail) attribute; a user without one cannot sign in to Repsy.

### Create the connection in Repsy

In the organization's **Settings**, tab **Single sign-on**, choose **OpenID Connect** and enter:

| Repsy field | Value |
| --- | --- |
| **Issuer** | `https://login.microsoftonline.com/<directory-tenant-id>/v2.0` |
| **Client ID** | The **Application (client) ID**. |
| **Client secret** | The secret's **Value**. |
| **Extra scopes** | Leave empty. |
| **Groups claim** | `groups` if you added the groups claim. |

Save, turn on **Members can sign in through this connection** and try **Test sign-in**.
{{< /steps >}}

## SAML 2.0

Repsy shows its SAML addresses once the connection is saved, but they are fixed, so you can enter them in Entra first.
`<organization>` is the name of the Repsy organization:

| Repsy field | Value |
| --- | --- |
| **Entity ID (audience)** | `https://api.repsy.io/api/auth/sso/saml/<organization>` |
| **ACS URL (reply URL)** | `https://api.repsy.io/api/auth/sso/saml/<organization>/acs` |

{{< steps >}}
### Create an enterprise application

In the Microsoft Entra admin center, open **Enterprise applications**, **New application**, **Create your own
application**. Name it `Repsy` and choose **Integrate any other application you don't find in the gallery
(Non-gallery)**.

### Set up single sign-on

In the application, open **Single sign-on** and choose **SAML**. Edit **Basic SAML Configuration**:

| Entra field | Value |
| --- | --- |
| **Identifier (Entity ID)** | The **Entity ID (audience)**. |
| **Reply URL (Assertion Consumer Service URL)** | The **ACS URL (reply URL)**. |

Leave **Sign on URL** and **Relay State** empty. Under **Attributes & Claims**, check that the
`emailaddress` claim (`http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`) is `user.mail`. To use
access rules by group, **Add a group claim** (**Security groups** or **Groups assigned to the application**, source
attribute **Group ID**); under **Customize the name of the group claim** you can name it `groups`.

Entra signs the assertion with SHA-256 by default; keep it, and leave token encryption off.

### Assign people

Under **Users and groups**, assign the people or groups who use Repsy.

### Create the connection in Repsy

Under **SAML Certificates**, copy the **App Federation Metadata Url**. In the organization's **Settings**, tab **Single
sign-on**, choose **SAML 2.0**, choose **Metadata URL** under **Identity provider** and paste it. Set **Groups
attribute** to `groups` if you renamed the group claim, or to
`http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` if you kept its default name. Save, turn on **Members
can sign in through this connection** and try **Test sign-in**.
{{< /steps >}}

Start the sign-in from Repsy. Signing in from the My Apps tile is IdP-initiated and is refused; you can hide the tile
with **Visible to users** set to **No** in the application's **Properties**.
