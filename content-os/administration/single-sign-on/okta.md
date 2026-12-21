+++
title = "Okta"
weight = 174
description = "Connect Okta to the instance with OpenID Connect or SAML 2.0, and send Okta groups for the access rules."
+++

# Okta

Connect Okta with OpenID Connect (recommended) or SAML 2.0. You need an Okta administrator and an `ADMIN` of the
instance. The steps around this page are in [Single Sign-On](../); every field is explained in
[Any OIDC or SAML Provider](../generic-oidc-and-saml/). `<panel-url>` is the address of the web UI of your instance,
such as `https://repsy.example.com`.

The names of Okta's menus and fields change from time to time; if one differs, look for the same setting nearby.

## OpenID Connect

`SSO_ENCRYPT_KEY` must be set; see [Before You Start](../#before-you-start).

{{< steps >}}
### Create the application in Okta

In the Okta Admin Console, open **Applications**, **Applications**, **Create App Integration**. Choose
**OIDC - OpenID Connect** and **Web Application**. Give it a name such as `Repsy`, keep the grant type
**Authorization Code**, and set the **Sign-in redirect URI** to:

```
<panel-url>/api/auth/sso/oidc/callback
```

Remove the sign-out redirect URI. Under **Assignments**, give the application to the people or groups who use Repsy,
and save.

### Send the groups

To use [access rules](../#access-rules) by group, open the application's **Sign On** tab and edit **OpenID Connect ID
Token**: set the **Groups claim type** to **Filter**, the claim name to `groups` and the filter to, for example,
**Matches regex** `.*` (or a narrower filter for the groups Repsy needs).

In an Okta Integrator org, put the groups claim on the `default` authorization server instead: open **Security**,
**API**, **Authorization Servers**, `default`, **Claims**, and add a claim named `groups`, included in the **ID Token**
(**Always**), with the value type **Groups** and the filter **Matches regex** `.*`. Then use that server's issuer,
`https://<your-okta-domain>/oauth2/default`, as the **Issuer** below.

### Create the connection in Repsy

On the **Single sign-on** page, under **Connection**, choose **OpenID Connect** and enter:

| Repsy field | Value |
| --- | --- |
| **Issuer** | Your Okta domain, `https://<your-okta-domain>` (for example `https://example.okta.com`). If you use a custom authorization server, such as `default`, its issuer, `https://<your-okta-domain>/oauth2/default`. |
| **Client ID** | The **Client ID** of the application (**General** tab). |
| **Client secret** | Its **Client secret**. |
| **Extra scopes** | `groups` if you set up the groups claim. |
| **Groups claim** | `groups` if you set up the groups claim. |

Turn on **Users can sign in through this connection**, save, and open **Test sign-in** in a private window.
{{< /steps >}}

The access rules then name Okta groups by their name, exactly as Okta shows them.

## SAML 2.0

`SSO_SAML_SP_KEY` and `SSO_SAML_SP_CERT` must be set; see [Before You Start](../#before-you-start). Repsy's SAML
addresses are:

| Repsy address | Value |
| --- | --- |
| Entity ID (audience) | `<panel-url>/api/auth/sso/saml/metadata` |
| ACS URL (reply URL) | `<panel-url>/api/auth/sso/saml/acs` |

{{< steps >}}
### Create the application in Okta

Open **Applications**, **Applications**, **Create App Integration** and choose **SAML 2.0**. Name it `Repsy`, then under
**Configure SAML** set:

| Okta field | Value |
| --- | --- |
| **Single sign-on URL** | The ACS URL. Keep **Use this for Recipient URL and Destination URL** ticked. |
| **Audience URI (SP Entity ID)** | The entity ID. |
| **Name ID format** | **EmailAddress** |
| **Application username** | **Email** |

Leave assertion encryption off. To use access rules by group, add a **Group Attribute Statement** named `groups`
with the filter **Matches regex** `.*` (or a narrower one). Finish, then assign the application to its people or
groups.

### Create the connection in Repsy

On the application's **Sign On** tab, copy the **Metadata URL**. On the **Single sign-on** page, under **Connection**,
choose **SAML 2.0**, choose **Metadata URL** under **Identity provider** and paste it. Set **Groups attribute** to
`groups` if you added the statement. Turn on **Users can sign in through this connection** and save. Sign in with
**Sign in with SSO** in a private window to test it.
{{< /steps >}}

Start the sign-in from Repsy. Signing in from the Okta dashboard tile is IdP-initiated and is refused; you can hide the
tile in the application's settings (**Do not display application icon to users**).
