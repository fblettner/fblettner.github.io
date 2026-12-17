---
title: AIS when WebLogic refuses Basic
description: "When the WebLogic of a JD Edwards AIS server refuses HTTP Basic (every call answered by WebLogic's own 401 page), Liberty's AIS connector signs in with the user and password in the body of the token request and sends AIS's token in the jde-AIS-Auth header: what to check, what to set, how to test."
keywords: [Nomajde, JD Edwards, AIS, WebLogic, HTTP Basic, 401 Unauthorized, enforce-valid-basic-auth-credentials, tokenrequest, jde-AIS-Auth, 444, OAuth2, sign-in]
---

# AIS when WebLogic refuses Basic

Liberty's AIS connector (`ais_connection`) is delivered signing in with **HTTP Basic**: the user and password in a header on every call. AIS supports it, but the WebLogic server in front of it may refuse it. Then every call fails — the connector's **Test** tab shows a `401` whose body is WebLogic's own HTML page (*Error 401--Unauthorized*), answered in a few milliseconds.

The connector can sign in the other way AIS documents instead: the user and password **in the body** of the token request, then AIS's token **in the `jde-AIS-Auth` header** of every call. Nothing changes on the AIS or WebLogic side. It needs Liberty Next 7.0.121 and liberty-apps 0.1.62 or later.

---

## Why WebLogic refuses it

By default WebLogic checks every `Authorization: Basic` header against its **own** users (`enforce-valid-basic-auth-credentials = true` in the domain's `config.xml`). A JD Edwards user is not one of them, so WebLogic answers `401` before AIS sees the call. Setting it to `false` and restarting the domain is the other fix — on the customer's side, and not always accepted.

## Check that it is the cause

From the Liberty server, with an AIS user (the password is typed without being shown or kept):

```bash
read -p "JDE user: " U; read -s -p "Password: " P; echo
URL=https://<ais-server>/jderest/v2/tokenrequest

# the credentials in the body: WebLogic does not look at them
curl -s -o /dev/null -w "body:  %{http_code}\n" -X POST -H "Content-Type: application/json" \
     -d "{\"deviceName\":\"test\",\"username\":\"$U\",\"password\":\"$P\"}" $URL

# the credentials as Basic, the way the delivered connector sends them
curl -s -o /dev/null -w "basic: %{http_code}\n" -X POST -H "Content-Type: application/json" \
     -u "$U:$P" -d '{"deviceName":"test"}' $URL
unset P
```

| Result | Meaning |
|---|---|
| `body: 200`, `basic: 401` | WebLogic refuses Basic: set the connector as below. |
| Both `401` with WebLogic's HTML page | Something in front of AIS (a load balancer, a proxy) refuses the call. |
| Both refused with a JSON message | The user, the password or the environment is wrong. |

The *username and password* login type must be allowed in Server Manager (AIS server → *Security settings*); `body: 200` shows that it is.

## Set the connector

*Liberty → Connectors → `ais_connection` → Authentication*:

| Field | Value |
|---|---|
| **Method** | *OAuth2 / JWT* |
| **Endpoint path** | `/tokenrequest` |
| **Body Content-Type** | `application/json` |
| **Body template** | `{"deviceName":"liberty","username":"{{username}}","password":"{{password}}"}` |
| **Token field** | `userInfo.token` |
| **Token sent in** | `jde-AIS-Auth` |
| **Sign in again on** | `444` |

In **Default headers**, add `jde-AIS-Auth-Device:liberty` beside `Accept-Encoding:identity`: AIS expects a token asked with a device name to be used with it.

The account and the address do not change: they are still those of the AIS server pool (`jde_ais`), and `/tokenrequest` is read under its `…/jderest/v2` address. The endpoints do not change either: every call carries the token in its header.

In TOML, the same settings:

```toml
[connectors.ais_connection]
server = "jde_ais"
auth_type = "oauth2"
auth_token_endpoint = "/tokenrequest"
auth_token_body = '{"deviceName":"liberty","username":"{{username}}","password":"{{password}}"}'
auth_token_field = "userInfo.token"
auth_token_header = "jde-AIS-Auth"
auth_token_refresh_on = [444]

[connectors.ais_connection.default_headers]
Accept-Encoding = "identity"
jde-AIS-Auth-Device = "liberty"
```

An upgrade of the licensed apps keeps these settings: they are the installation's.

## How it then works

- **One AIS session for the connector.** The first call signs in; the others use the same token, several at once included. AIS ends a session at the timeout set in Server Manager (`rest.ini`) and then answers `444` *Invalid Token*: the connector signs in again and makes the call once more.
- **A Service with form steps keeps its own session** — the invoice and voucher entries, see [An entry through several forms, one session](./services.md#service-session). It is opened by `ais_session_start` and closed by `ais_session_end` **without** the connector's token: AIS gives the session of a token it is sent back, and the Service's sign-out would have ended the connector's. `ais_session_start` signs in with the user and password in its body (it works with Basic too). Nomajde's form flows and the question of the account's date format open their session the same way.
- **A sign-in AIS refuses** stops the call before it is sent; the error says what AIS answered.

An endpoint that signs in by itself — a call to `/tokenrequest` — needs the user and password in its body, as `get_token_for_ais` and `ais_session_start` have them. The others need nothing: the token goes in the header. An endpoint written by hand that calls `/tokenrequest` with only `{"deviceName": …}` is refused by AIS with *The list of Environments and Roles was returned unexpectedly*: add `"username": "{{username}}", "password": "{{password}}"` to its body.

## Test

1. *Liberty → Connectors → `ais_connection` → Test*, endpoint `get_token_for_ais`: `200` and a token. The Test signs in first; a refused sign-in shows AIS's status and message.
2. Any read endpoint (a table, a form): rows come back.
3. A Service with form steps — the [ERP integrations](../../../nomaubl/management/erp-integrations.md) in test mode, for example.

The Test tab sends the connector **as the editor holds it**: after a change of the file (an upgrade, a reload), close the connector and open it again before testing.
