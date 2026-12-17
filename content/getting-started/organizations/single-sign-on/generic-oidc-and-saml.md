+++
title = "Any OIDC or SAML Provider"
weight = 131
description = "Connect any OpenID Connect or SAML 2.0 identity provider to a Repsy organization: addresses, claims, attributes, groups and signing rules."
+++

# Any OIDC or SAML Provider

This page lists everything Repsy sends to and expects from an identity provider (IdP). Use it for an IdP without a
guide of its own (Keycloak, Auth0, OneLogin, JumpCloud, ADFS, PingFederate and others), or to check a setting. The
steps around it are in [Single Sign-On](../).

Open the organization's **Settings**, tab **Single sign-on**, and choose the **Protocol** under **Connection**.

## OpenID Connect

Repsy signs people in with the authorization code flow and PKCE (`S256`). At your IdP, create a confidential web
application (a client with a secret).

### What Repsy Asks For

| Field | What to enter |
| --- | --- |
| **Issuer** | The issuer URL of your IdP, `https` only. Repsy reads `<issuer>/.well-known/openid-configuration`, and the `issuer` in that document must equal this value exactly, trailing slash included. |
| **Client ID** | The client id of the application. |
| **Client secret** | Its secret. It is never shown again; leave the field empty to keep the saved one. |
| **Extra scopes** | Optional scopes besides `openid`, `email` and `profile`, separated by spaces, for example `groups` if your IdP only sends groups for that scope. |
| **Groups claim** | Optional: the name of the ID token claim that lists the person's groups, for example `groups`. Leave it empty when you do not use [access rules](../#access-rules) by group. |

### What to Enter at the IdP

After you save, the page shows **Redirect URI (register it at your identity provider)**:

```
https://api.repsy.io/api/auth/sso/oidc/callback
```

Register it as the sign-in redirect URI (callback URL) of the application. It is the same for every organization.

### What the ID Token Must Hold

| Claim | Use |
| --- | --- |
| `sub` | The person's stable id at the IdP. |
| `email` | Required. Its domain finds the organization and must be a [verified domain](../#verifying-a-domain). |
| `email_verified` | If the IdP sends it, it must be `true`; a token with `false` is refused (**Your e-mail is not verified**). |
| `name` | Optional: the full name of a new account. |
| The groups claim | Optional: an array of group names, or a single string. Repsy reads it from the ID token, not from the userinfo endpoint. |

- The ID token must be signed with an asymmetric key (RS256, ES256 and the like) published in the IdP's JWKS. Tokens
  signed with a shared secret (HS256) are refused.
- Repsy authenticates to the token endpoint with `client_secret_basic`, or with `client_secret_post` if that is the only
  method the IdP advertises.
- The IdP's addresses must be public `https` addresses.

## SAML 2.0

### What to Enter at the IdP

After you save the connection once, the page shows the service provider (SP) addresses. `<organization>` is the
organization's name:

| Panel field | Value | Also called |
| --- | --- | --- |
| **Service provider metadata URL** | `https://api.repsy.io/api/auth/sso/saml/<organization>/metadata` | SP metadata |
| **Entity ID (audience)** | `https://api.repsy.io/api/auth/sso/saml/<organization>` | Audience URI, SP entity ID, Identifier |
| **ACS URL (reply URL)** | `https://api.repsy.io/api/auth/sso/saml/<organization>/acs` | Assertion consumer service, Single sign-on URL, Reply URL |

If your IdP can read SP metadata, give it the metadata URL and it fills in the rest, including Repsy's signing
certificate. The ACS URL takes the HTTP-POST binding.

Set the application up so that:

- the **Name ID** is the person's e-mail address (format `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`), or
  the assertion carries the e-mail in an attribute named `email`, `mail`, `emailaddress`,
  `urn:oid:0.9.2342.19200300.100.1.3` or `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`;
- the **response, the assertion or both are signed**, with RSA or ECDSA and SHA-256 or stronger;
- the **assertion is not encrypted**;
- optionally, an attribute lists the person's groups, one value per group, and an attribute such as `displayname`,
  `name` or `cn` holds the full name.

A persistent Name ID is the best subject. With a transient Name ID, Repsy uses the e-mail address as the person's
stable id.

Repsy signs its authentication requests (HTTP-Redirect binding, RSA-SHA256); the certificate is in the SP metadata. An
IdP that does not check request signatures ignores them.

### What Repsy Asks For

Under **Identity provider**, choose how Repsy learns about your IdP:

| Option | What to enter |
| --- | --- |
| **Metadata URL** | The `https` address of your IdP's metadata. Repsy reads it when you save and again every day, so new signing certificates are picked up. |
| **Upload metadata** | The IdP's metadata file (XML). It is read when you save; the file itself is not kept, so upload it again when the IdP's certificate changes. |
| **Enter manually** | **Identity provider entity ID**, **Sign-in URL** (the IdP's single sign-on URL for the HTTP-Redirect binding, `https`) and **Signing certificates (PEM)**: one or more certificates, so that you can add the next one before the IdP rolls over. |

After reading the metadata, the page shows the entity and sign-in URL it found.

**Groups attribute** is the name of the attribute that lists the person's groups, for example `groups`. The name is
matched without regard to case; the values are used as they are. Leave it empty when you do not use access rules by
group.

### What Repsy Checks

A SAML response is accepted only when it answers a request that Repsy sent (so IdP-initiated sign-in is refused), it
is addressed to the ACS URL and the entity ID above, it comes from the IdP's entity ID, its signature verifies with a
configured certificate, and its assertion has not been used before. Clocks may differ by up to 2 minutes.

## Troubleshooting

The sign-in page names what went wrong. The most common:

| Message | Cause |
| --- | --- |
| **SSO is not set up for this domain** | No enabled connection has the domain of this e-mail verified. Check **Members can sign in through this connection** and the domain. |
| **Your e-mail domain is not verified** | The IdP sent an e-mail whose domain the organization has not verified. |
| **Your e-mail is not verified** | The ID token had no `email`, or `email_verified` was `false`; or the SAML assertion carried no e-mail. |
| **The organization is full** | The plan has no seat left for a new member. |
| **The sign-in did not work** | The IdP refused or returned something Repsy could not accept: a wrong redirect URI or ACS URL, a wrong client secret, an issuer that does not match, an unsigned or encrypted assertion, or a sign-in started at the IdP. A failed sign-in is recorded with its reason in the organization's [audit log](../../../audit-log/). |
