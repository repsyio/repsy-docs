+++
title = "Microsoft Entra ID"
weight = 179
description = "Connect Microsoft Entra ID (formerly Azure AD) to the instance with OpenID Connect or SAML 2.0, including the email and groups claims."
+++

# Microsoft Entra ID

Connect Microsoft Entra ID (formerly Azure Active Directory) with OpenID Connect or SAML 2.0. You need an Entra
administrator who can register applications and an `ADMIN` of the instance. The steps around this page are in
[Single Sign-On](../); every field is explained in [Any OIDC or SAML Provider](../generic-oidc-and-saml/).
`<panel-url>` is the address of the web UI of your instance, such as `https://repsy.example.com`.

The names of Entra's menus and fields change from time to time; if one differs, look for the same setting nearby.

{{% notice note %}}
Entra sends groups as their **object IDs** (GUIDs such as `5f1c2a3e-...`), not as their names, unless they are groups
synchronized from an on-premises directory with names configured. Write the object ID as the **Identity provider group** of an
[access rule](../#access-rules). A person in more than about 150 (SAML) or 200 (OIDC) groups gets no groups claim at
all; choose **Groups assigned to the application** to avoid that.
{{% /notice %}}

## OpenID Connect

`SSO_ENCRYPT_KEY` must be set; see [Before You Start](../#before-you-start).

{{< steps >}}
### Register the application

In the Microsoft Entra admin center, open **App registrations**, **New registration**. Name it `Repsy`, choose
**Accounts in this organizational directory only**, and set the **Redirect URI** to the platform **Web** and the
address:

```
<panel-url>/api/auth/sso/oidc/callback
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

On the **Single sign-on** page, under **Connection**, choose **OpenID Connect** and enter:

| Repsy field | Value |
| --- | --- |
| **Issuer** | `https://login.microsoftonline.com/<directory-tenant-id>/v2.0` |
| **Client ID** | The **Application (client) ID**. |
| **Client secret** | The secret's **Value**. |
| **Extra scopes** | Leave empty. |
| **Groups claim** | `groups` if you added the groups claim. |

Turn on **Users can sign in through this connection**, save, and open **Test sign-in** in a private window.
{{< /steps >}}

## SAML 2.0

`SSO_SAML_SP_KEY` and `SSO_SAML_SP_CERT` must be set; see [Before You Start](../#before-you-start). Repsy's SAML
addresses are:

| Repsy address | Value |
| --- | --- |
| Entity ID (audience) | `<panel-url>/api/auth/sso/saml/metadata` |
| ACS URL (reply URL) | `<panel-url>/api/auth/sso/saml/acs` |

{{< steps >}}
### Create an enterprise application

In the Microsoft Entra admin center, open **Enterprise applications**, **New application**, **Create your own
application**. Name it `Repsy` and choose **Integrate any other application you don't find in the gallery
(Non-gallery)**.

### Set up single sign-on

In the application, open **Single sign-on** and choose **SAML**. Edit **Basic SAML Configuration**:

| Entra field | Value |
| --- | --- |
| **Identifier (Entity ID)** | The entity ID. |
| **Reply URL (Assertion Consumer Service URL)** | The ACS URL. |

Leave **Sign on URL** and **Relay State** empty. Under **Attributes & Claims**, check that the
`emailaddress` claim (`http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`) is `user.mail`. To use
access rules by group, **Add a group claim** (**Security groups** or **Groups assigned to the application**, source
attribute **Group ID**); under **Customize the name of the group claim** you can name it `groups`.

Entra signs the assertion with SHA-256 by default; keep it, and leave token encryption off.

### Assign people

Under **Users and groups**, assign the people or groups who use Repsy.

### Create the connection in Repsy

Under **SAML Certificates**, copy the **App Federation Metadata Url**. On the **Single sign-on** page, under **Connection**,
choose **SAML 2.0**, choose **Metadata URL** under **Identity provider** and paste it. Set **Groups
attribute** to `groups` if you renamed the group claim, or to
`http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` if you kept its default name. Turn on **Users can sign in through this connection** and save. Sign in
with **Sign in with SSO** in a private window to test it.
{{< /steps >}}

Start the sign-in from Repsy. Signing in from the My Apps tile is IdP-initiated and is refused; you can hide the tile
with **Visible to users** set to **No** in the application's **Properties**.
