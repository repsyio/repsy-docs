+++
title = "Google Workspace"
weight = 180
description = "Connect Google Workspace to the instance with a custom SAML app, or with an internal OAuth client over OpenID Connect."
+++

# Google Workspace

Connect Google Workspace with SAML 2.0 (a custom SAML app, which can send group membership) or with OpenID Connect
(an internal OAuth client, which cannot). You need a Google Workspace super administrator and an `ADMIN` of the
instance. The steps around this page are in [Single Sign-On](../); every field is explained in
[Any OIDC or SAML Provider](../generic-oidc-and-saml/). `<panel-url>` is the address of the web UI of your instance,
such as `https://repsy.example.com`.

The names of Google's menus and fields change from time to time; if one differs, look for the same setting nearby.

## SAML 2.0

`SSO_SAML_SP_KEY` and `SSO_SAML_SP_CERT` must be set; see [Before You Start](../#before-you-start). Repsy's SAML
addresses are:

| Repsy address | Value |
| --- | --- |
| Entity ID (audience) | `<panel-url>/api/auth/sso/saml/metadata` |
| ACS URL (reply URL) | `<panel-url>/api/auth/sso/saml/acs` |

{{< steps >}}
### Add a custom SAML app

In the Google Admin console, open **Apps**, **Web and mobile apps**, **Add app**, **Add custom SAML app**. Name it
`Repsy` and continue. On **Google Identity Provider details**, under Option 2, copy the **SSO URL**, the **Entity ID**
and the **Certificate**.

### Enter Repsy's addresses

On **Service provider details**:

| Google field | Value |
| --- | --- |
| **ACS URL** | The ACS URL. |
| **Entity ID** | The entity ID. |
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

On the **Single sign-on** page, under **Connection**, choose **SAML 2.0** and **Enter manually** under **Identity
provider**:

| Repsy field | Value |
| --- | --- |
| **Identity provider entity ID** | Google's **Entity ID**. |
| **Sign-in URL** | Google's **SSO URL**. |
| **Signing certificates (PEM)** | Google's **Certificate**, from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`. |
| **Groups attribute** | `groups` if you mapped the groups. |

Turn on **Users can sign in through this connection** and save. Sign in with **Sign in with SSO** in a private window to
test it.
{{< /steps >}}

Google's SAML certificate is valid for five years. Before it expires, create a new one in the app and add it to
**Signing certificates (PEM)** next to the old one; remove the old one once Google signs with the new one.

Start the sign-in from Repsy; signing in from the Google apps menu is IdP-initiated and is refused.

## OpenID Connect

`SSO_ENCRYPT_KEY` must be set; see [Before You Start](../#before-you-start). Google's OpenID Connect sign-in sends no
groups, so use it only with access rules for **Every SSO user**.

{{< steps >}}
### Create an internal OAuth client

In the Google Cloud console of a project in your Workspace organization, set up the **OAuth consent screen** (Google
Auth Platform) with the user type **Internal**, so that only accounts of your Workspace can use it. Then create a
client under **Clients** (**Credentials**), **Create client**, with the application type **Web application** and the
**Authorized redirect URI**:

```
<panel-url>/api/auth/sso/oidc/callback
```

Copy its **Client ID** and **Client secret**.

### Create the connection in Repsy

On the **Single sign-on** page, under **Connection**, choose **OpenID Connect** and enter:

| Repsy field | Value |
| --- | --- |
| **Issuer** | `https://accounts.google.com` |
| **Client ID** | The client's **Client ID**. |
| **Client secret** | The client's **Client secret**. |
| **Extra scopes** | Leave empty. |
| **Groups claim** | Leave empty. |

Turn on **Users can sign in through this connection**, save, and open **Test sign-in** in a private window.
{{< /steps >}}

To be sure that only addresses of your Workspace get in, add its domains under
[Allowed E-Mail Domains](../#allowed-e-mail-domains).
