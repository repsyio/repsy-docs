+++
title = "Any OIDC or SAML Provider"
weight = 181
description = "Connect any OpenID Connect or SAML 2.0 identity provider to the instance: addresses, claims, attributes, groups and signing rules."
+++

# Any OIDC or SAML Provider

This page lists everything Repsy sends to and expects from an identity provider (IdP). Use it for an IdP without a
guide of its own (Keycloak, Auth0, OneLogin, JumpCloud, ADFS, PingFederate and others), or to check a setting. The
steps around it are in [Single Sign-On](../).

Open the **Single sign-on** page and choose the **Protocol** under **Connection**. `<panel-url>` is the address of the
web UI of your instance, such as `https://repsy.example.com`. Repsy builds its addresses from the address the browser
reached it at, so open the panel at the same address that you give the IdP.

## OpenID Connect

Repsy signs people in with the authorization code flow and PKCE (`S256`). At your IdP, create a confidential web
application (a client with a secret). `SSO_ENCRYPT_KEY` must be set; see [Before You Start](../#before-you-start).

### What Repsy Asks For

| Field | What to enter |
| --- | --- |
| **Issuer** | The issuer URL of your IdP, `https` only. Repsy reads `<issuer>/.well-known/openid-configuration`, and the `issuer` in that document must equal this value exactly, trailing slash included. |
| **Client ID** | The client id of the application. |
| **Client secret** | Its secret. It is stored encrypted and never shown again; leave the field empty to keep the saved one. |
| **Extra scopes** | Optional scopes besides `openid`, `email` and `profile`, separated by spaces, for example `groups` if your IdP only sends groups for that scope. |
| **Groups claim** | Optional: the name of the ID token claim that lists the person's groups, for example `groups`. Leave it empty when you do not use [access rules](../#access-rules) by group. |

### What to Enter at the IdP

The page shows **Redirect URI (register it at your identity provider)**:

```
<panel-url>/api/auth/sso/oidc/callback
```

Register it as the sign-in redirect URI (callback URL) of the application.

### What the ID Token Must Hold

| Claim | Use |
| --- | --- |
| `sub` | The person's stable id at the IdP. |
| `email` | Required. Its domain is checked against the [allowed e-mail domains](../#allowed-e-mail-domains). |
| `email_verified` | If the IdP sends it, it must be `true`; a token with `false` is refused (**Your e-mail is not verified**). |
| `preferred_username` | Optional: the username of a new user. Without it, Repsy takes the part of the e-mail address before the `@`. |
| The groups claim | Optional: an array of group names, or a single string. Repsy reads it from the ID token, not from the userinfo endpoint. |

- The ID token must be signed with an asymmetric key (RS256, ES256 and the like) published in the IdP's JWKS. Tokens
  signed with a shared secret (HS256) are refused.
- Repsy authenticates to the token endpoint with `client_secret_basic`, or with `client_secret_post` if that is the only
  method the IdP advertises.
- The IdP's addresses must be public `https` addresses, unless the host is listed in `SSO_HTTP_ALLOWED_HOSTS`, which is
  meant for a test IdP. Repsy follows no redirects when it calls the IdP, and waits at most 5 seconds for an answer.

## SAML 2.0

`SSO_SAML_SP_KEY` and `SSO_SAML_SP_CERT` must be set; see [Before You Start](../#before-you-start).

### What to Enter at the IdP

| Address | Value | Also called |
| --- | --- | --- |
| Service provider metadata URL | `<panel-url>/api/auth/sso/saml/metadata` | SP metadata |
| Entity ID (audience) | `<panel-url>/api/auth/sso/saml/metadata` (the same address) | Audience URI, SP entity ID, Identifier |
| ACS URL (reply URL) | `<panel-url>/api/auth/sso/saml/acs` | Assertion consumer service, Single sign-on URL, Reply URL |

The metadata URL answers once a SAML connection is saved. If your IdP can read service provider metadata, give it the
metadata URL and it fills in the rest, including Repsy's signing certificate. The ACS URL takes the HTTP-POST binding.

Set the application up so that:

- the **Name ID** is the person's e-mail address (format `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`), or
  the assertion carries the e-mail in an attribute named `email`, `mail`, `emailaddress`,
  `urn:oid:0.9.2342.19200300.100.1.3` or `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`;
- the **response, the assertion or both are signed**, with RSA or ECDSA and SHA-256 or stronger;
- the **assertion is not encrypted**;
- optionally, an attribute lists the person's groups, one value per group.

A persistent Name ID is the best subject. With a transient Name ID, Repsy uses the e-mail address as the person's
stable id. A new user's username comes from the part of the e-mail address before the `@`.

Repsy signs its authentication requests (HTTP-Redirect binding, RSA-SHA256) with `SSO_SAML_SP_KEY`; the certificate
is in the service provider metadata. An IdP that does not check request signatures ignores them.

### What Repsy Asks For

Under **Identity provider**, choose how Repsy learns about your IdP:

| Option | What to enter |
| --- | --- |
| **Metadata URL** | The `https` address of your IdP's metadata. Repsy reads it when you save, and again on the schedule of `SSO_SAML_METADATA_REFRESH_CRON` (every day by default), so new signing certificates are picked up. |
| **Enter manually** | **Identity provider entity ID**, **Sign-in URL** (the IdP's single sign-on URL for the HTTP-Redirect binding, `https`) and **Signing certificates (PEM)**: one or more certificates, so that you can add the next one before the IdP rolls over. |

**Groups attribute** is the name of the attribute that lists the person's groups, for example `groups`. The name is
matched without regard to case; the values are used as they are. Leave it empty when you do not use access rules by
group.

### What Repsy Checks

A SAML response is accepted only when it answers a request that Repsy sent (so IdP-initiated sign-in is refused), it
is addressed to the ACS URL and the entity ID above, it comes from the IdP's entity ID, its signature verifies with a
configured certificate, and its assertion has not been used before. Clocks may differ by up to 2 minutes.

## Troubleshooting

The page the browser returns to names what went wrong. The most common:

| Message | Cause |
| --- | --- |
| **Single sign-on is not set up** | The instance has no connection, or the client secret cannot be read because `SSO_ENCRYPT_KEY` changed, or SAML was chosen without `SSO_SAML_SP_KEY` and `SSO_SAML_SP_CERT`. |
| **Single sign-on is turned off** | **Users can sign in through this connection** is off, or `SSO_DISABLED` switched it off. |
| **Your e-mail domain is not allowed** | The IdP sent an e-mail whose domain is not one of the allowed e-mail domains. |
| **Your e-mail is not verified** | The ID token had no `email`, or `email_verified` was `false`; or the SAML assertion carried no e-mail. |
| **The sign-in has expired** | The sign-in took longer than 10 minutes or was finished in another browser, or a SAML sign-in was started at the IdP instead of in Repsy. |
| **The identity provider was not trusted** | The answer of the IdP could not be verified: an issuer that does not match, a wrong signing certificate, an unsigned or encrypted assertion, or a reused one. |
| **The sign-in did not work** | The IdP refused the sign-in or could not be reached, for example because of a wrong client secret or an IdP at a private address. |

Every refused sign-in is recorded with its reason as a failed `auth.login` in the
[audit log](../../../getting-started/audit-log/).
