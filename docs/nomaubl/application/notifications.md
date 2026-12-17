---
title: Notifications
description: "NomaUBL's notifications: each user's inbox read as a mailbox (grouped by day, chips per status, unread and failed actions, marked read when opened, what the rule's actions did, open the invoice, dismiss, up to 2 000), the notifications addressed to everyone, and NomaUBL's notices in the bell beside the platform's own — the read side of the notification rules."
keywords: [NomaUBL, notifications, inbox, bell, notification rules, mark read, dismiss, addressed to everyone, actions audit, F564253, retention, invoice, JD Edwards, SAP, NetSuite, custom ERP]
---

# Notifications

NomaUBL's [notification rules](../management/notification-rules.md) tell people when an invoice reaches a status — in the inbox, by e-mail — and can call a connector. **Daily → Notifications** is each user's **inbox**: every notification a rule addressed to the user, or to everyone, with what the rule's actions did. NomaUBL's notices also come in the **bell** of the top bar, beside the other notices of the installation.

The rules decide which status change notifies whom, and on which channels; this page is the read side. The notification is built from the invoice NomaUBL holds, so it reads the same whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP.

---

## At a glance

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nln-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nln-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nln-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nln-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="370" rx="14" fill="url(#nln-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Notifications</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">What NomaUBL's notification rules said, and what their actions did.</text>
  <rect x="240" y="80" width="152" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="81" width="52" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.0" y="94.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reader</text>
  <line x1="294" y1="85" x2="294" y2="97" stroke="#334155" strokeWidth="1"/>
  <text x="318.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="343" y1="85" x2="343" y2="97" stroke="#334155" strokeWidth="1"/>
  <text x="367.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="402" y="80" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="445.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Mark all read</text>
  <rect x="820" y="82" width="140" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="890.0" y="94.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Live (every 60 s)</text>
  <rect x="240" y="112" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="264.0" y="124.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All 24</text>
  <rect x="294" y="112" width="58" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="323.0" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Unread 5</text>
  <rect x="358" y="112" width="108" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="412.0" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">An action failed 1</text>
  <rect x="472" y="112" width="83" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="513.5" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Send failed 7</text>
  <rect x="561" y="112" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="592.5" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refused 3</text>
  <rect x="240" y="140" width="300" height="230" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="158" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TODAY</text>
  <rect x="248" y="166" width="284" height="44" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="260" cy="182" r="3.5" fill="#4a9eff"/>
  <text x="270" y="185" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice 1042/RI/00001 — Send failed</text>
  <text x="270" y="200" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">09:12 · alerts-ar</text>
  <rect x="248" y="216" width="284" height="44" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="260" cy="232" r="3.5" fill="#4a9eff"/>
  <text x="270" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice 1040/RM/00001 — Refused</text>
  <text x="270" y="250" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">08:47 · alerts-ar</text>
  <text x="252" y="280" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">YESTERDAY</text>
  <rect x="248" y="288" width="284" height="44" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="307" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Invoice 1039/RI/00001 — Rejected</text>
  <text x="270" y="322" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">18:03 · alerts-ar</text>
  <rect x="552" y="140" width="408" height="230" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="566" y="162" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice 1042/RI/00001 — Send failed</text>
  <rect x="566" y="172" width="108" height="18" rx="9.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="620.0" y="184.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904 · Send failed</text>
  <rect x="680" y="172" width="78" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="719.0" y="184.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">For everyone</text>
  <text x="566" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="566" y="224" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="696" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="696" y="224" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="826" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KCO</text>
  <text x="826" y="224" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="566" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="566" y="256" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">alerts-ar</text>
  <text x="696" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOR</text>
  <text x="696" y="256" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="566" y="286" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT THE RULE'S ACTIONS DID</text>
  <text x="566" y="304" fill="#4ade80" fontSize="9" fontFamily="system-ui, sans-serif">OK · Call 1 — ticket created</text>
  <rect x="566" y="330" width="102" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="617.0" y="344.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Open the invoice</text>
  <rect x="676" y="330" width="57" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="704.5" y="344.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Dismiss</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three views</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reader, table, chart</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by day</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unread marked</text>
  <line x1="200" y1="177.0" x2="260" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Opened = read</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the line is marked read</text>
  <line x1="200" y1="317.0" x2="248" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read again</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every 60 seconds</text>
  <line x1="1000" y1="97.0" x2="960" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="1000" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chips</text>
  <text x="1010" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unread, failed, status</text>
  <line x1="1000" y1="145.0" x2="690" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row menu</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">open the invoice, dismiss</text>
  <line x1="1000" y1="317.0" x2="780" y2="341" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
</svg>

---

## The inbox \{#inbox\}

**Daily → Notifications** opens the inbox as a mailbox (the *Reader* view): the notifications grouped by day, the newest first, the unread ones marked; the one picked is read beside the list. The list reads itself again every 60 seconds (*Live*). *Table* and *Chart* show the same notifications as a grid or a chart.

| Part | What it shows |
|---|---|
| **Chips** | *All*, *Unread*, *An action failed*, and one chip per status, each with its count. |
| **A line** | The subject, the time and the rule, the status as a tag. |
| **The notification read** | The invoice (*DOC*, *DCT*, *KCO*), the *Reason*, the *Expected action*, *Notified on*, the *Rule*, *For* whom; then the *Message*, the *Status message* and **What the rule's actions did**. Tags say whether it is unread, whether an action failed, and whether it was sent to everyone. |

Opening a notification **marks it read**. Its menu offers **Mark read**, **Open the invoice** (when it names one) and **Dismiss** — deleted from the inbox, after a confirmation. **Mark all read** marks the whole inbox.

The list reads up to **2 000** notifications — the screen's row limit, or the grid's *Max rows* —, taken from NomaUBL 500 at a time; when NomaUBL holds older ones, the screen says the list is cut.

### What the rule's actions did \{#action-audit\}

A rule that calls connectors records the outcome of each call with the notification. The inbox shows one line per call:

| State | Meaning |
|---|---|
| **OK** | The call ran without error: an HTTP answer below 400 for an API call, no exception for an SQL call. |
| **FAIL** | The call returned an error; its text carries the reason — the HTTP status and body, or the database error. |
| **STOP** | A failed call whose *When it fails* says to stop: the following calls were skipped. |
| **SKIP** | A call skipped because an earlier one stopped the chain. |

The chip *An action failed* gathers the notifications with at least one **FAIL**.

---

## Whose inbox \{#whose-inbox\}

NomaUBL keeps one inbox per NomaUBL user. When the application calls NomaUBL as the signed-in user (see [Installation](../installation/overview.md)), each user reads **his own** inbox and the notifications sent to everyone. A user NomaUBL has no account for has no inbox: the screen says so — the users sync gives him one (see [Users](../configuration/security/users.md)). An administrator or a superuser, whose calls go as the application's own NomaUBL account, reads that account's inbox. Otherwise every user reads the inbox of the application's account, and the screen says so above the list.

### Notifications addressed to everyone \{#everyone\}

A rule whose portal target is **Everyone** writes one shared notification, listed in every inbox. When each user reads his own inbox, reading or dismissing such a notification — on its line, in the bell, with *Mark all read* — applies to that user only: the others still see it unread. When every user shares the application's inbox, the notification itself changes, and *Dismiss* deletes it for everyone.

---

## In the bell \{#bell\}

The bell of the top bar lists NomaUBL's notifications **beside the other notices**, the newest first, each tagged *NomaUBL*: its subject, the first line of its message, the invoice (`doc · dct · kco`) and what the rule's actions did — *1 of 2 actions failed* in red. A click marks it read in NomaUBL and opens the invoice's tab; **Mark all read** marks NomaUBL's too; the footer leads to the *Notifications* screen. Each user reads his own NomaUBL inbox, in the environment picked for NomaUBL. How the notices of the applications join the bell: [Notifications](../../liberty/nomaflow/notifications.md).

---

## Storage and retention \{#retention\}

Each notification delivered is one row of NomaUBL's table `F564253`: the recipient (or everyone), read or not, the subject and message, the audit of the actions, the invoice and the time. The daily retention job removes the notifications older than the retention set in the [global settings](../configuration/system/global.md) — 90 days by default; `0` keeps them.

---

## Access

The inbox and NomaUBL's notices in the bell — read and marked read — are given to the predefined roles *E-invoicing reader*, *E-invoicing operator* and *E-invoicing administrator*, and to *Reader, every application* — see [Roles](../configuration/security/roles.md).

---

## Tips & best practices

- **Have each user read his own inbox** before opening the screen widely: otherwise everyone shares one inbox, and a dismissal is for all.
- **Work through what is left with the chips** — *Unread*, *An action failed* — rather than scrolling the whole list; *Mark all read* clears it once the review is done.
- **Dismissing is not marking read.** *Dismiss* removes the notification from the inbox; *Mark read* keeps it, without the unread mark.
- **For a platform rejection, open the invoice.** The notification carries the reason; the invoice's history carries the platform's full answer and the expected action.
- **Adjust the retention.** Every status change matched by a rule writes a notification: 90 days suit most installations.
