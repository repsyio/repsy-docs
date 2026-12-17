+++
title = "Google Workspace"
weight = 134
description = "Connect Google Workspace to a Repsy organization with a custom SAML app, or with an internal OAuth client over OpenID Connect."
+++

# Google Workspace

Connect Google Workspace with SAML 2.0 (a custom SAML app, which can send group membership) or with OpenID Connect
(an internal OAuth client, which cannot). You need a Google Workspace super administrator and an Owner of the Repsy
organization. The steps around this page are in [Single Sign-On](../); every field is explained in
[Any OIDC or SAML Provider](../generic-oidc-and-saml/).

The names of Google's menus and fields change from time to time; if one differs, look for the same setting nearby.

## SAML 2.0

Repsy shows its SAML addresses once the connection is saved, but they are fixed, so you can enter them in Google first.
`<organization>` is the name of the Repsy organization:

| Repsy field | Value |
| --- | --- |
| **Entity ID (audience)** | `https://api.repsy.io/api/auth/sso/saml/<organization>` |
| **ACS URL (reply URL)** | `https://api.repsy.io/api/auth/sso/saml/<organization>/acs` |

{{< steps >}}
### Add a custom SAML app

In the Google Admin console, open **Apps**, **Web and mobile apps**, **Add app**, **Add custom SAML app**. Name it
`Repsy` and continue. On **Google Identity Provider details**, choose **Download metadata** (Option 1) and keep the
file.

### Enter Repsy's addresses

On **Service provider details**:

| Google field | Value |
| --- | --- |
| **ACS URL** | The **ACS URL (reply URL)**. |
| **Entity ID** | The **Entity ID (audience)**. |
| **Name ID format** | **EMAIL** |
| **Name ID** | **Basic Information > Primary email** |

Leave **Signed response** as it is: Google signs the assertion either way.

### Send the groups

To use [access rules](../#access-rules) by group, under **Attribute mapping** add **Group membership**: choose the
groups Repsy needs and the app attribute `groups`. Write each group in the access rules exactly as Google sends it.

### Turn the app on

Open the app's **User access** and turn it **ON for everyone**, or for the organizational units and groups that use
Repsy.

### Create the connection in Repsy

In the organization's **Settings**, tab **Single sign-on**, choose **SAML 2.0**, choose **Upload metadata** under
**Identity provider** and upload the metadata file. Set **Groups attribute** to `groups` if you mapped the groups.
Save, turn on **Members can sign in through this connection** and try **Test sign-in**.
{{< /steps >}}

Google's SAML certificate is valid for five years. Before it expires, create a new one in the app, download the new
metadata and upload it in Repsy, because an uploaded file is not read again.

Start the sign-in from Repsy; signing in from the Google apps menu is IdP-initiated and is refused.

## OpenID Connect

Google's OpenID Connect sign-in sends no groups, so use it only with access rules for **Every member**.

{{< steps >}}
### Create an internal OAuth client

In the Google Cloud console of a project in your Workspace organization, set up the **OAuth consent screen** (Google
Auth Platform) with the user type **Internal**, so that only accounts of your Workspace can use it. Then create a
client under **Clients** (**Credentials**), **Create client**, with the application type **Web application** and the
**Authorized redirect URI**:

```
https://api.repsy.io/api/auth/sso/oidc/callback
```

Copy its **Client ID** and **Client secret**.

### Create the connection in Repsy

In the organization's **Settings**, tab **Single sign-on**, choose **OpenID Connect** and enter:

| Repsy field | Value |
| --- | --- |
| **Issuer** | `https://accounts.google.com` |
| **Client ID** | The client's **Client ID**. |
| **Client secret** | The client's **Client secret**. |
| **Extra scopes** | Leave empty. |
| **Groups claim** | Leave empty. |

Save, turn on **Members can sign in through this connection** and try **Test sign-in**.
{{< /steps >}}

Only the people whose e-mail is on a [verified domain](../#verifying-a-domain) of the organization get in, whichever
Google account signs in.
