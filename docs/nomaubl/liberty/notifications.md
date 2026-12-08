---
title: Notifications in Liberty
description: "NomaUBL's notifications in Liberty: in Liberty's bell beside Liberty's own, and each user's own inbox read as a mailbox (grouped by day, marked read when opened, what the rule's actions did, up to 2 000), and the Notification rules page — a rule read as one sentence, edited in four stages, tried on a real invoice without sending anything."
keywords: [NomaUBL, Liberty, notifications, bell, inbox, notification rules, acting user, portal, e-mail, connector calls, try a rule, JD Edwards, SAP, NetSuite, custom ERP]
---

# Notifications in Liberty

NomaUBL's notification rules tell people when an invoice reaches a status — in the portal's inbox, by e-mail — and can call a connector. In Liberty, NomaUBL's notices come in **Liberty's bell**, **Daily → Notifications** is each user's inbox, and **IT → Notification rules** is where the rules are written and tried.

What a rule does and which names a message may use is documented in NomaUBL: [Notifications](../application/notifications.md) and [Notification Rules](../management/notification-rules.md). This page says what differs in Liberty.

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
| **The notification read** | The invoice (*DOC*, *DCT*, *KCO*), the *Reason*, the *Expected action*, *Notified on*, the *Rule*, *For* whom; then the *Message*, the *Status message* and **What the rule's actions did** — each call with its outcome. Tags say whether it is unread, whether an action failed, and whether it was sent to everyone. |

Opening a notification **marks it read**. Its menu offers **Mark read**, **Open the invoice** (when it names one) and **Dismiss** — deleted in NomaUBL, after a confirmation. **Mark all read** marks the whole inbox.

The list reads up to **2 000** notifications — the screen's row limit, or the grid's *Max rows* —, taken from NomaUBL 500 at a time; when NomaUBL holds older ones, the screen says the list is cut.

### Whose inbox \{#whose-inbox\}

NomaUBL keeps one inbox per NomaUBL user. When the [acting user](./setup.md#acting-user) is set up, each Liberty user reads **his own** inbox and the notifications sent to everyone; a notification for everyone that he reads or dismisses is so for him alone. A user NomaUBL has no account for has no inbox: the screen says so — the [users sync](./setup.md#users-sync) gives him one. An administrator or a superuser, whose calls go [as Liberty's account](./setup.md#as-liberty), reads that account's inbox. Without the acting user, every user reads the inbox of Liberty's own account, and *Dismiss* deletes the notification for everyone.

### In Liberty's bell \{#bell\}

Liberty's bell lists NomaUBL's notifications **beside Liberty's own**, the newest first, each tagged *NomaUBL*: its subject, the first line of its message, the invoice (`doc · dct · kco`) and what the rule's actions did — *1 of 2 actions failed* in red. A click marks it read in NomaUBL and opens the invoice's tab; **Mark all read** marks NomaUBL's too; the footer leads to the *Notifications* screen. Each user reads his own NomaUBL inbox, in the environment picked for NomaUBL. How an application's notices join the bell: [Notifications](../../liberty/nomaflow/notifications.md).

---

## Notification rules \{#rules\}

**IT → Notification rules** lists the rules on the left, each with what it does and how it fared — its statuses, how it tells (portal, e-mail, calls), how many times it fired, *last call failed* when its last call failed, *On* or *Off*. A few letters in *Find a rule, a status…* narrow the list. Nothing is picked on arrival: **+ New rule**, or a rule picked, opens it.

### The rule as a sentence \{#sentence\}

The picked rule is first read as **one sentence** — *WHEN an invoice becomes 210 or 213 for any reason, TELL everyone in the portal and by e-mail (PDF attached), THEN call …* — with what is still missing outlined in red. Its *Description* and *Active* sit above; then four stages, each saying in a few words what it holds:

| Stage | What is set |
|---|---|
| **When** | The *Statuses* that fire the rule, the *Reasons* (none picked: any reason), the *Invoices*: issued, received or any. |
| **Who** | One card per way of telling. *In the portal*: *Nobody*, *Everyone*, *A user* or *A role* — the bell of NomaUBL's users. *By e-mail*: one address a line (none: the e-mail of the user or role above), and *Attach the invoice PDF*. |
| **Message** | The *Subject* and the *Text*; blank, NomaUBL's default is used and shown. `{ }` puts a name (`{doc}`, `{statusLabel}`…) where the cursor is. |
| **Then call** | Calls in order, each an API or SQL connector of NomaUBL with its endpoint or query, its parameters filled from the target's own defaults, and *When it fails*: *Stop the following calls* or *Go on with the next call*. A call reads an earlier one's answer as `{call.N.field}`. |

A rule may tell nobody and only call: its calls run whenever it fires. **Save** and **Discard** sit in the page header; leaving a changed rule asks first. **Copy** and **Delete** act on the rule by its name (letters, digits, dot, dash and underscore, 80 at most).

### Try a rule \{#try\}

Beside the rule, **Try** plays the **saved** rule on a real invoice — *nothing is sent*. Pick the *Invoice* and, if needed, *As if it became* a status; the answer says whether the rule **fires** or not and why, the e-mail as it would go (to, subject, attachment), the portal's users it would reach, and each call with the values it would send.

**Send it for real…** fires the rule on that invoice, after a confirmation: the e-mails are sent and the calls are made.

---

## Access

The inbox and NomaUBL's notices in the bell — read and marked read — are given to the reader, operator and administrator roles. The *Notification rules* page belongs to the administrator role — see [Roles](./setup.md#roles).

---

## Tips & best practices

- **Set up the acting user before opening the inbox to users**, so that everyone reads his own notifications.
- **Try a rule before switching it on.** The try uses the saved rule: save, try on a real invoice, then set *Active*.
- **Use the inbox chips** — *Unread*, *An action failed* — to work through what is left.
