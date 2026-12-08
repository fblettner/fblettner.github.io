---
title: OIDC sign-in
description: "Recipe — let users sign in with the company's identity provider (Microsoft Entra ID, Keycloak, Okta, Auth0…): register the application at the provider, fill Liberty Next → Administer → App → OpenID Connect (SSO), and give the users their roles from the provider's groups or in Access."
keywords: [Liberty Next, cookbook, OIDC, SSO, OpenID Connect, Entra ID, Azure AD, Keycloak, Okta, sign-in, groups, roles claim, role mapping]
---

# OIDC sign-in

## The problem

Users should sign in with their company account, not with a separate password.

## The pattern

Liberty Next signs users in through any OpenID Connect provider. The local sign-in form stays available; a **Sign in with OIDC** button is added below it.

## The recipe

### 1. Register the application at the provider

At the provider (Entra ID, Keycloak, Okta…), create a web application (confidential client) with:

- **Redirect URI**: `https://<host>/auth/oidc/callback`;
- the scopes `openid email profile`;
- a **client secret**.

Note the **client ID**, the **client secret** and the **discovery URL** (`…/.well-known/openid-configuration`).

### 2. Fill the settings

**Liberty Next → Administer → App → OpenID Connect (SSO)**:

| Field | Value |
|---|---|
| **Enabled** | On. |
| **Discovery URL** | The provider's `.well-known/openid-configuration`. |
| **Client ID**, **Client secret** | As registered — the secret is encrypted when saved. |
| **Scopes** | `openid email profile`. |
| **Username claim** | `preferred_username` by default; `email` or `upn` depending on the provider. |

Save: the change applies without a restart. See [App settings → OpenID Connect](../build/settings-app.md#section-4--openid-connect-sso).

### 3. Roles from the provider

Roles stay defined in Liberty (**Liberty Next → Administer → Access → Roles**); the provider only says which ones a person gets. In the same section, under *Accounts and roles from the identity provider*:

| Provider | **Roles claim** | Mapping |
|---|---|---|
| Entra ID, groups emitted in the token | `groups` | **Provider value → Liberty roles**: each group's id → its Liberty roles (`sales_manager`). |
| Keycloak, realm roles | `realm_access.roles` | Realm roles named like the Liberty roles: tick **A value equal to a Liberty role's id gives that role**; or one line per value. |

At each sign-in, the roles the provider gives are added and those it no longer sends are taken away; the roles given in Liberty stay. Without a roles claim, set **Roles given to a created account**, or give the roles in Access. **E-mail domains an account may be created for** keeps accounts to the company's domains. See [Accounts and roles](../build/secure/sign-in.md#oidc-roles).

### 4. First sign-in

A person who already has a Liberty account — the same username, else the same verified e-mail — is linked to it and signs in through single sign-on from then on; anyone else gets an account at their first sign-in (**Create the account at the first sign-in**, on by default). The account appears in **Liberty Next → Administer → Access → Users** marked *SSO*, its roles from the provider marked *role · SSO*. [Check a user](../build/secure/check-a-user.md) shows what the person can use. See [Users](../build/secure/users.md#sso).

## Check

| Symptom | Cause |
|---|---|
| No OIDC button | **Enabled** is off. |
| The provider refuses the redirect | The redirect URI registered at the provider is not exactly `https://<host>/auth/oidc/callback`. |
| Signed in, empty application | No role from the provider and no **Roles given to a created account**: map the groups, or assign roles in Access. |
| *Accounts are not created for your e-mail domain.* | The person's e-mail is outside **E-mail domains an account may be created for**, missing or unverified. |
| *The Liberty account with your username or e-mail is linked to another identity.* | The account found is linked to another identity of the provider. |
| Wrong user name | Change **Username claim** to the claim the provider fills. |

## What's next

- [Sign-in](../build/secure/sign-in.md) — local and OIDC sign-in in detail.
- [Roles & permissions](../build/secure/roles-and-permissions.md) — what the new users may open.
- [Users](../build/secure/users.md#sso) — single sign-on accounts in Access.
