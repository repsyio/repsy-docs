+++
title = "Okta"
weight = 132
description = "Connect Okta to a Repsy organization with OpenID Connect or SAML 2.0, and send Okta groups for the access rules."
+++

# Okta

Connect Okta with OpenID Connect (recommended) or SAML 2.0. You need an Okta administrator and an Owner of the Repsy
organization. The steps around this page are in [Single Sign-On](../); every field is explained in
[Any OIDC or SAML Provider](../generic-oidc-and-saml/).

The names of Okta's menus and fields change from time to time; if one differs, look for the same setting nearby.

## OpenID Connect

{{< steps >}}
### Create the application in Okta

In the Okta Admin Console, open **Applications**, **Applications**, **Create App Integration**. Choose
**OIDC - OpenID Connect** and **Web Application**. Give it a name such as `Repsy`, keep the grant type
**Authorization Code**, and set the **Sign-in redirect URI** to:

```
https://api.repsy.io/api/auth/sso/oidc/callback
```

Remove the sign-out redirect URI. Under **Assignments**, give the application to the people or groups who use Repsy,
and save.

### Send the groups

To use [access rules](../#access-rules) by group, open the application's **Sign On** tab and edit **OpenID Connect ID
Token**: set the **Groups claim type** to **Filter**, the claim name to `groups` and the filter to, for example,
**Matches regex** `.*` (or a narrower filter for the groups Repsy needs).

### Create the connection in Repsy

In the organization's **Settings**, tab **Single sign-on**, choose **OpenID Connect** and enter:

| Repsy field | Value |
| --- | --- |
| **Issuer** | Your Okta domain, `https://<your-okta-domain>` (for example `https://example.okta.com`). If you use a custom authorization server, its issuer, such as `https://<your-okta-domain>/oauth2/default`. |
| **Client ID** | The **Client ID** of the application (**General** tab). |
| **Client secret** | Its **Client secret**. |
| **Extra scopes** | `groups` if you set up the groups claim. |
| **Groups claim** | `groups` if you set up the groups claim. |

Save, turn on **Members can sign in through this connection** and try **Test sign-in**.
{{< /steps >}}

The access rules then name Okta groups by their name, exactly as Okta shows them.

## SAML 2.0

Repsy shows its SAML addresses once the connection is saved, but they are fixed, so you can enter them in Okta first.
`<organization>` is the name of the Repsy organization:

| Repsy field | Value |
| --- | --- |
| **Entity ID (audience)** | `https://api.repsy.io/api/auth/sso/saml/<organization>` |
| **ACS URL (reply URL)** | `https://api.repsy.io/api/auth/sso/saml/<organization>/acs` |

{{< steps >}}
### Create the application in Okta

Open **Applications**, **Applications**, **Create App Integration** and choose **SAML 2.0**. Name it `Repsy`, then under
**Configure SAML** set:

| Okta field | Value |
| --- | --- |
| **Single sign-on URL** | The **ACS URL (reply URL)**. Keep **Use this for Recipient URL and Destination URL** ticked. |
| **Audience URI (SP Entity ID)** | The **Entity ID (audience)**. |
| **Name ID format** | **EmailAddress** |
| **Application username** | **Email** |

Leave assertion encryption off. To use access rules by group, add a **Group Attribute Statement** named `groups`
with the filter **Matches regex** `.*` (or a narrower one). Finish, then assign the application to its people or
groups.

### Create the connection in Repsy

On the application's **Sign On** tab, copy the **Metadata URL**. In the organization's **Settings**, tab **Single
sign-on**, choose **SAML 2.0**, choose **Metadata URL** under **Identity provider**, paste it, set **Groups attribute** to `groups` if you added the statement, and save. Turn on **Members can
sign in through this connection** and try **Test sign-in**.
{{< /steps >}}

Start the sign-in from Repsy. Signing in from the Okta dashboard tile is IdP-initiated and is refused; you can hide the
tile in the application's settings (**Do not display application icon to users**).
