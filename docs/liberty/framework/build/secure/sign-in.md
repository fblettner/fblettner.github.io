---
title: Sign-in — local and OIDC
description: "Local users, optional OIDC sign-in against any compliant provider (Keycloak, Entra ID, Auth0, Okta…): one account per person, linked or created at the first sign-in, the roles the provider sends mapped onto Liberty roles, the reasons a sign-in is refused. What the user sees at sign-in."
keywords: [Liberty Framework, sign-in, login, authentication, OIDC, SSO, Keycloak, Entra ID, Azure AD, Auth0, Okta, local users, roles claim, groups, role mapping, allowed domains]
---

# Sign-in — local and OIDC

A user signs into Liberty through one of two paths:

| Path | When |
|---|---|
| **Local username + password** | The user types credentials on the sign-in screen. The framework checks them against the stored users and mints a JWT. |
| **OIDC** | The user clicks *Sign in with OIDC*, is redirected to the IdP, signs in there, and returns to Liberty with their identity. The framework finds, links or creates their account, applies the roles the provider sends, and mints a JWT. |

Both can coexist — once OIDC is enabled, the sign-in screen carries both, and users pick whichever applies.

---

## The sign-in screen

<svg viewBox="0 0 1200 344" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="login-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="login-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="login-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="login-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="440" y="20" width="320" height="304" rx="14" fill="url(#login-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="464" y="58" fill="#4a9eff" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty Next</text>
  <text x="464" y="76" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">low-code framework</text>
  <text x="464" y="102" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">USERNAME</text>
  <rect x="464" y="108" width="272" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="474" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">jdoe</text>
  <text x="464" y="152" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PASSWORD</text>
  <rect x="464" y="158" width="272" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="474" y="173.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">••••••••••</text>
  <rect x="464" y="194" width="272" height="28" rx="5" fill="url(#login-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="600.0" y="211.5" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sign in</text>
  <text x="600.0" y="238" fill="#4a9eff" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Forgot password?</text>
  <rect x="464" y="252" width="272" height="28" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="600.0" y="269.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Sign in with OIDC</text>
  <text x="464" y="294" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Single sign-on with your organisation's account, when</text>
  <text x="464" y="306" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">your administrator has set it up.</text>
  <rect x="160" y="40" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The application's name</text>
  <text x="170" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">App name, else Liberty Next</text>
  <line x1="360" y1="57.0" x2="440" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
  <rect x="160" y="160" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Local account</text>
  <text x="170" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">username and password</text>
  <line x1="360" y1="177.0" x2="464" y2="208" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
  <rect x="840" y="170" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Forgot password?</text>
  <text x="850" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only when e-mail is set up</text>
  <line x1="840" y1="187.0" x2="660.0" y2="234" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
  <rect x="840" y="260" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Single sign-on</text>
  <text x="850" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">only when OIDC is enabled</text>
  <line x1="840" y1="277.0" x2="736" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
</svg>

The screen shows the application's name (**App name**, else *Liberty Next*), the local form, then — only when OIDC is enabled — **Sign in with OIDC** and a line under it meant for the user: *Single sign-on with your organisation's account, when your administrator has set it up.* While OIDC is not enabled, the screen offers the local form alone. **Forgot password?** appears under **Sign in** only when e-mail notifications are set up — see [Users → Forgot password](./users.md#forgot).

---

## Step 1 — Local users

Local users and roles are managed in **Liberty Next → Administer → Access**. The installation chooses where they are stored (the server's configuration folder, or the framework's database for several instances sharing one user list); the screens are the same either way.

### Bootstrap the first user

On a fresh install with no users, run:

```bash
liberty-admin init-db
```

The command creates the `admin` superuser and prints a random password once (`--admin-username`, `--password-env` to choose them). The Docker installation runs it for you. Sign in once, then use *Liberty Next → Administer → Access → Users* to add others (see [Users](./users.md)).

---

## Step 2 — Configure OIDC (optional) \{#oidc\}

OIDC is layered on top of the local users. Any OIDC-compliant provider works — Liberty discovers endpoints, JWKS and supported scopes from the provider's `.well-known/openid-configuration`.

| Provider | Discovery URL pattern |
|---|---|
| **Keycloak** | `https://<host>/realms/<realm>/.well-known/openid-configuration` |
| **Azure AD** | `https://login.microsoftonline.com/<tenant>/v2.0/.well-known/openid-configuration` |
| **Auth0** | `https://<tenant>.auth0.com/.well-known/openid-configuration` |
| **Okta** | `https://<tenant>.okta.com/oauth2/default/.well-known/openid-configuration` |
| **Google** | `https://accounts.google.com/.well-known/openid-configuration` |

### Configuration

OIDC is set in **Liberty Next → Administer → App → OpenID Connect (SSO)**. The client secret is encrypted when saved, in a masked input with an eye to show it. Saving applies the change at once — **no restart**; the next sign-in uses it.

| Field | Required | Notes |
|---|---|---|
| **Enabled** | yes | Shows **Sign in with OIDC** on the sign-in screen, leading to the provider; off, the button is not shown. |
| **Discovery URL** | yes | The provider's `.well-known/openid-configuration` URL. |
| **Client ID** | yes | The client id registered at the provider. |
| **Client secret** | yes | Encrypted when saved. |
| **Scopes** | yes | At least `openid`; `email` and `profile` bring those claims (`openid email profile` by default). |
| **Username claim** | no | The claim that becomes the Liberty user name (`preferred_username` by default; then `email`, then `sub` when absent). |
| **Email claim**, **Name claim** | no | The claims that fill the e-mail address and the full name. |
| **Attributes from claims (data scope: attribute → claim)** | no | One line per user attribute and the claim that fills it at each sign-in. |
| **Redirect URL override (proxy)** | no | Only behind a reverse proxy that rewrites the host. |
| **Frontend redirect** | no | Only for a front end that handles the tokens itself. |

A claim — the username, e-mail, name and attribute claims as the roles claim — may be nested: it is then named by its dotted path (`realm_access.roles`).

### Accounts and roles \{#oidc-roles\}

The last part of the section — *Accounts and roles from the identity provider* — decides who gets an account and with which roles. **Roles are defined in Liberty**, in Access: the provider's groups or roles are mapped onto them, never created from a token.

| Field | Notes |
|---|---|
| **Create the account at the first sign-in** | On by default: a person without an account gets one, without a local password. Off: only people who already have an account sign in. |
| **Roles given to a created account** | Liberty roles every created account starts with. None (and no role from the provider): the account signs in but sees nothing until a role is given in Access. |
| **E-mail domains an account may be created for** | Empty = any. Filled (`corp.com`), an account is created only for an e-mail of these domains: a person outside them, without an e-mail, or whose e-mail the provider marks unverified gets none. |
| **Roles claim** | The claim that carries the person's groups or roles: `groups`, `roles`, `realm_access.roles`… — a list, or a text separated by spaces or commas. Empty: the roles are managed in Liberty only. |
| **A value equal to a Liberty role's id gives that role** | A value of the roles claim that is exactly a role's id gives that role. |
| **Provider value → Liberty roles** | One line per value the provider sends — a group name, an Entra ID group id — and the Liberty roles it gives (**Add a value**, **+ role…**). |

At every sign-in, before the session starts, the roles the provider gives are added to the account, those it gave before and no longer sends are taken away, and the roles given in Liberty stay. A mapped role Liberty does not define is ignored (logged once). When Entra ID leaves the groups out of a token because there are too many, the roles stay as they are — send fewer groups (a group filter on the application at the provider). In **Access → Users**, these accounts carry *SSO* and each role from the provider *role · SSO* — see [Users](./users.md#sso).

See [App settings → OpenID Connect](../settings-app.md#section-4--openid-connect-sso).

### Register the redirect URL with the provider

The redirect URL Liberty expects is:

```
https://<your-framework-host>/auth/oidc/callback
```

Add it to the OAuth2 client's *Redirect URIs* in the provider's console. Without this, the provider rejects the callback with `redirect_uri_mismatch`.

---

## Step 3 — What happens on OIDC sign-in \{#oidc-account\}

1. User clicks **Sign in with OIDC** on the sign-in screen.
2. Liberty redirects to the provider's authorization endpoint (`/auth/oidc/login`).
3. User signs in at the provider — including MFA, password resets, all the IdP's own flows.
4. The provider redirects back to `https://<host>/auth/oidc/callback?code=…&state=…`.
5. Liberty exchanges the code for an ID token, validates the signature via JWKS, extracts the claims.
6. Liberty finds the person's account — **never a second one for the same person**:
   - the account already linked to this identity;
   - else the Liberty account of the same username, else the one account whose e-mail is the provider's verified e-mail (compared without case; an e-mail the provider marks unverified is not matched). That account is **linked**: it signs in through single sign-on from then on, and a local password it had is removed;
   - else, with **Create the account at the first sign-in**, a new account: the username from the username claim, the name and e-mail from theirs, no local password, the roles given to a created account and those the provider maps.
7. At this and every sign-in, the name, the e-mail and the attributes are refreshed from the claims, and the roles from the provider are applied — see [Accounts and roles](#oidc-roles).
8. Liberty mints its own JWT pair (access + refresh) and the user is signed in.

The provider's tokens are **not propagated** — Liberty issues fresh tokens with its own signing key. The provider's session ends; Liberty's begins.

### A refused sign-in \{#oidc-refused\}

A sign-in that gets no account says why on the page it comes back to, in the user's language — never guessed:

| Message | Cause |
|---|---|
| *You have no account in Liberty. Ask an administrator to create one.* | No account matches and **Create the account at the first sign-in** is off. |
| *Accounts are not created for your e-mail domain. Ask an administrator.* | The person's e-mail is outside the allowed domains, missing or unverified. |
| *The Liberty account with your username or e-mail is linked to another identity. Ask an administrator.* | The account found is already linked to another identity of the provider. |
| *Several Liberty accounts have your e-mail address. Ask an administrator to keep only one.* | Two accounts carry the e-mail: an administrator keeps one. |
| *Your account is disabled. Ask an administrator.* | The account is disabled in Access. |

---

## OIDC users in the Access page

An account that signs in through OIDC appears in *Liberty Next → Administer → Access → Users* at its first sign-in — or before, when an administrator prepares it with **Signs in through the SSO only (no password)** and its roles. The list marks it *SSO*, and each role from the provider *role · SSO*. See [Users → Single sign-on accounts](./users.md#sso).

A user signed in through OIDC has no local password: their **Profile** window has no Security tab.

---

## Tokens — the JWT pair

When sign-in succeeds (local or OIDC), Liberty mints two tokens:

| Token | Default lifetime | What it carries |
|---|---|---|
| **Access token** | 1 hour | The user's `username`, roles, permissions, attributes and resolved data scope. Sent on every API call as `Authorization: Bearer <token>`. |
| **Refresh token** | 14 days | Used at `POST /auth/refresh` to mint a new access token without re-typing credentials. |

**Refresh tokens are single-use.** Each `POST /auth/refresh` returns a new refresh token and consumes the one presented. The same token presented again more than 60 seconds later (two browser tabs racing) is refused. An API client must store the refresh token of every reply. The renewal also reads the user again: a disabled user is refused, and changed roles, attributes and data scope apply from that moment.

### Silent refresh

The refresh is **silent** — the operator never sees a "session expired" prompt on an active browser session:

- A **proactive timer** runs the refresh a short window before the access token expires, so the next API call already carries a fresh token.
- Any API call that comes back **401** triggers a refresh-and-retry: Liberty asks the server for a new access token with the refresh token, replays the original request, and returns the result to the caller. The single 401 is transparent to the calling code.
- If the refresh itself is refused (refresh token expired or revoked), the sign-in screen takes over — this is the only path where the user has to re-authenticate.

The two paths are complementary. The proactive timer covers the common case where the session is quiet enough that no request would notice the expiring token; the 401-retry catches the corner case where the timer missed (a paused tab, a device coming out of sleep). Together they make an active session survive the access token's TTL without visible interruption.

---

## A token for another system \{#api-token\}

Another system — an interface, a script, a partner's server — may call Liberty's `/api` routes as a user, with a personal token instead of a sign-in.

1. A role gives the permission: **Administer → Access**, a role, **Other access**, type **API endpoint**, first line — **Call the /api routes from another system — create an API token** (`token:api`).
2. The user opens their profile — their name in the top bar —, tab **Access tokens**, **For another system (API)**: the page gives the **API address** and says how to send the token; **Valid for (days)** (90 by default), then **Create a token**. The token is shown once and not stored: copy it at once.
3. The other system sends it with each call: `Authorization: Bearer <token>`. The routes are listed in **Liberty Next → Document → API reference** — see [REST API](../../../references/rest-api.md).

```bash
curl -H "Authorization: Bearer $LIBERTY_TOKEN" \
     "https://liberty.example.com/api/sql/crm/customers_get?limit=50"
```

| Rule | Effect |
|---|---|
| Where it is taken | On the `/api/…` routes only — never the administration (`/admin`), `/auth` nor the assistant. |
| As whom | The account as it is at each call: the permissions its roles give and its data scope — **never as a superuser**, even when the account is one. |
| How long | **Valid for (days)**, capped by **Longest API token (days)** in **Liberty Next → Administer → App → Sign-in** (366 by default). |
| When it ends | At its expiry, when the account is disabled, removed or loses `token:api`, and when its password changes — the way to end a token that leaked. A token of a removed account is never taken by an account created again under the same name. |
| Apart from Claude's | The token for Claude (MCP) and the token for another system are refused where the other goes. |

---

## Too many failed sign-ins \{#throttle\}

After 10 failed sign-ins for one username within 5 minutes, `/auth/login` answers *429 — Too many failed logins — try again in N s* until the window has passed. From one client address the limit is five times higher. A successful sign-in clears the count for that user.

The counts are kept in the server's memory: a restart clears them.

---

## Sign-out

Sign-out is **client-side only** — the access token is removed from local storage and the user redirects to the sign-in screen. The token itself remains valid until its TTL expires (it just can't be re-presented without the storage).

The open tabs and the page to go back to belong to the person who opened them: someone else signing in on the same browser tab starts from their own home page, while the same person signing in again finds their tabs.

For OIDC installs that want **provider sign-out** (terminate the IdP session too), point the provider's *Post-logout redirect URI* at Liberty and configure the provider's end-session endpoint. Liberty doesn't initiate provider logout itself.

---

## Common pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| The redirect URL registered at the provider differs from Liberty's. | Sign-in returns `redirect_uri_mismatch`. | Register the exact URL Liberty sends — including the scheme and port. |
| The **Discovery URL** returns 404 or HTML. | Sign-in fails at startup with a config error. | Verify the URL — most providers add `/.well-known/openid-configuration` to a base URL; Liberty needs the full path. |
| The **Username claim** is not in the token. | First sign-in fails with "no username". | Either change the claim to one the IdP actually emits (`email` works for most) or configure the IdP to emit the expected claim. |
| OIDC user signs in but sees an empty app. | The account was created without roles: no role from the provider and no **Roles given to a created account**. | Assign roles in *Liberty Next → Administer → Access → Users*, or map the provider's groups — see [Accounts and roles](#oidc-roles). |
| A role from the provider is not given. | Its value is not in **Provider value → Liberty roles**, or the mapped role is not defined in Liberty (the server log says so once). | Add the line, or create the role in Access. |
| *The Liberty account with your username or e-mail is linked to another identity.* | The account is linked to another identity of the provider. | An administrator checks which identity owns the account. |
| OIDC configured but not enabled. | The sign-in screen shows no **Sign in with OIDC** button. | Tick **Enabled**. |

---

## What's next

- [Users](./users.md) — add local users, manage single sign-on accounts, assign roles.
- [Roles and permissions](./roles-and-permissions.md) — what to assign once a user has signed in.
- [Concepts → Authentication](./sign-in.md) — the deep reference.
