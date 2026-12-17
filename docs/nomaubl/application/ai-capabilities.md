---
title: AI assistant
description: "The assistant in NomaUBL: questions to start from by theme and per screen, the invoice and the page it is told about, Ask the assistant on the Diagnostics rows, NomaUBL's own tools (an invoice's whole story, the period's figures, the VAT declaration, a buyer in the e-directory, an invoice and the ERP), the procedures it follows step by step, what it reads and what it never does."
keywords: [NomaUBL, AI assistant, assistant, Claude, starter questions, playbooks, procedures, invoice story, period figures, VAT declaration, buyer lookup, e-directory, ERP integration, diagnostics, ask the assistant, JD Edwards, SAP, NetSuite, custom ERP]
---

# AI assistant

The **assistant** knows e-invoicing and the application. It answers three kinds of questions:

- *What should I do?* — it follows the application's **procedures** step by step, naming its menus and buttons: an invoice in error to fix and send again, a refusal to answer, an invoice stuck in a status, the VAT declaration, the e-reporting cycle…
- *What is the state of my data?* — NomaUBL's **own figures**, read as the signed-in user: one invoice whole, the period's figures, the VAT of a month, a buyer in the e-directory, an invoice and the ERP.
- *How is this set up?* — the installation's configuration and the screens' data, as the assistant reads any application.

It knows **the page the user is on and the invoice open**, so *"why is this invoice refused?"* needs no number. It answers in the user's language. The panel itself — where it opens, the conversations kept, the attached files, the model — is described on Liberty Next's [AI assistant](../../liberty/framework/ai-assistant.md) page.

Access: the **Assistant** button at the right of the top bar.

---

## At a glance

<svg viewBox="0 0 1200 390" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nais-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nais-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nais-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nais-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="350" rx="14" fill="url(#nais-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-Invoicing</text>
  <rect x="240" y="64" width="380" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="79.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="340" y="79.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="450" y="79.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <rect x="240" y="92" width="380" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="107.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="340" y="107.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="450" y="96.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="475.5" y="107.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refused</text>
  <rect x="240" y="120" width="380" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="135.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00124</text>
  <text x="340" y="135.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="450" y="124.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="478.0" y="135.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Approved</text>
  <rect x="240" y="148" width="380" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00125</text>
  <text x="340" y="163.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <rect x="450" y="152.0" width="56" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="478.0" y="163.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejected</text>
  <rect x="640" y="30" width="320" height="330" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="652" y="50" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Assistant</text>
  <text x="948" y="50" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="system-ui, sans-serif">+    ✕</text>
  <text x="652" y="68" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Page: invoices · the clicked row  ×</text>
  <line x1="640" y1="76" x2="960" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="84" width="49" height="17" rx="8.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="676.5" y="95.7" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Backlog</text>
  <rect x="706" y="84" width="44" height="17" rx="8.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="728.0" y="95.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Period</text>
  <rect x="755" y="84" width="103" height="17" rx="8.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="806.5" y="95.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">VAT and e-reporting</text>
  <rect x="652" y="110" width="296" height="21" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="124.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Why is the invoice I clicked in this status?</text>
  <rect x="652" y="136" width="296" height="21" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="150.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Which invoices in this list await an action?</text>
  <line x1="640" y1="168" x2="960" y2="168" stroke="#1f2937" strokeWidth="1"/>
  <text x="948" y="186" fill="#e2e8f0" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Why is it refused?</text>
  <text x="652" y="206" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">▸ 2 tool call(s)</text>
  <text x="652" y="224" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00123 was refused by the buyer (210),</text>
  <text x="652" y="238" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">reason: order number missing. A refusal is</text>
  <text x="652" y="252" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">settled by a credit note, then a new invoice.</text>
  <text x="652" y="274" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">💡 3 suggestion(s) ▸</text>
  <rect x="652" y="326" width="296" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="662" y="341.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Type a message…</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The clicked row</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sent with the question</text>
  <line x1="200" y1="117.0" x2="240" y2="121" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where it opens</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">beside, window, full page</text>
  <line x1="1000" y1="51.0" x2="948" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Questions by theme</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">and per screen</text>
  <line x1="1000" y1="113.0" x2="890" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's tools</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read as the signed-in user</text>
  <line x1="1000" y1="207.0" x2="760" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="266" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="281" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Follow-ups</text>
  <text x="1010" y="294" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the next question in one click</text>
  <line x1="1000" y1="283.0" x2="770" y2="271" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
</svg>

---

## What the page tells it \{#context\}

With every question, the page tells the assistant what the user is looking at; a line under its header shows it, and its **×** stops sending it.

| Where | What the assistant is told |
|---|---|
| **A list** (E-Invoicing, E-Documents, e-reporting, the diagnostics, the scheduled jobs…) | The screen, its filters, the rows loaded and the row last clicked. |
| **The invoice open** | Its number and JD Edwards keys, its status and why, the expected action, the customer, the dates, the amounts and the findings — a question about *this invoice* needs no number. |
| **VAT declaration** | The period, the company and the totals shown. |
| **E-directory** | The search and the companies found. |
| **A settings page** | The setting open. |
| **Data Explorer** | The model and the analysis on the canvas — see [Data Explorer](./explorer.md#assistant). |

---

## Questions to start from \{#context-and-starter-questions\}

On an empty conversation, the assistant offers questions suited to where the user is. Everywhere in the application, they are grouped by theme:

| Theme | Questions |
|---|---|
| **Backlog** | *Which invoices await an action, and what should I do first?* · *Which refused or disputed invoices still await an answer?* · *Which invoices are pending at the platform for more than 2 days?* · *Which invoices are deposited but not transmitted?* |
| **Period** | *Give me this month's invoice summary, compared with last month* · *How many invoices reached the platform this month, and how many failed?* · *Net amounts invoiced this month, per company* · *How long have the open invoices been waiting?* |
| **Statuses and errors** | *What does status 9906 mean?* · *What to do with an invoice rejected by the platform?* · *What to do with an invoice refused by the customer?* · *Which rules failed most this week?* |
| **VAT and e-reporting** | *What is last month's VAT, collected and deductible?* · *How do I prepare this month's VAT declaration?* · *Which e-reports failed, and why?* · *How does the e-reporting cycle work?* |
| **Technical** | *Did all of NomaUBL's scheduled jobs run?* · *Which documents failed to convert this week?* · *An invoice never reached NomaUBL: where do I look?* · *Are the platform's statuses up to date?* |
| **Setup** | *How do I give a colleague access to NomaUBL?* · *How do I add a NomaUBL environment?* · *A document does not convert: how do I fix its mapping?* |

The main screens have their own: **E-Invoicing** (*Why is the invoice I clicked in this status, and what should I do?*), **E-Documents**, **E-reporting**, **Scheduled jobs**, the four **Diagnostics** screens, **Server log**, **Status integrity**, **VAT declaration**, **E-directory** and **Documents to process**. Once the conversation has begun, the follow-ups of the last answer take their place.

### Ask the assistant from a row \{#ask\}

The row menu of the four Diagnostics screens — *Failing rules*, *Integration events*, *Failures*, *Processing log* — ends with **Ask the assistant**: the question names the row's values (the rule, the message, the invoice…), in the user's language, and opens a new conversation.

---

## NomaUBL's tools \{#tools\}

Four questions an e-invoicing operator asks all day take several calls and some arithmetic; NomaUBL's tools answer each one in a single call, cut to what the model needs — never the UBL, never thousands of invoice lines.

| Tool | What it answers |
|---|---|
| **An invoice's whole story** (`nomaubl_invoice_story`) | Its line of the invoice list (status, reason, expected action, amounts, customer, template), its stage, why it is in its status and what is expected next, its latest lifecycle events, its validation findings, the seller and the buyer, totals and payment, VAT breakdown, notes, the first lines — and what NomaUBL would accept to do with it now: resend, review, reprocess, fix the buyer, the seller actions of its status. |
| **The period's figures** (`nomaubl_period_figures`) | Where the invoices of a period stand, as [Statistics](./statistics.md) counts them: the key figures against the previous period, the count per stage, the waiting times, the statuses, the most frequent reasons, per transaction type and per activity — sales or purchases, on the issue, update or archive date. |
| **The VAT declaration** (`nomaubl_vat_declaration`) | The VAT of a month or a quarter in the CA3 layout, as the [VAT declaration](./vat-declaration.md) reads it: collected, deductible and net against the previous period, then per direction, zone, rate and transaction type. A preparation, not the filed declaration. |
| **A buyer in the e-directory** (`nomaubl_buyer_lookup`) | The companies INSEE finds for a name, a SIREN or a SIRET, and their electronic addresses in the PPF directory, as the [E-directory](./edirectory.md) shows them. |
| **An invoice and the ERP** (`nomaubl_erp_status`) | Each [ERP integration](../management/erp-integrations.md) switched on for the invoice and where it stands — integrated, ready, or refused and why —, what it would be posted with, its latest sends. |
| **Send an invoice to the ERP** (`nomaubl_erp_send`) | **Proposes** a card saying what each integration will do; nothing is sent until the user applies it. |

Every tool calls NomaUBL as the signed-in user, in the environment picked, under the right of the page it comes from: an invoice outside the user's companies is not found, and a user without the VAT declaration does not get its figures. Apart from *Send an invoice to the ERP*, the tools only read.

---

## Procedures it follows \{#playbooks\}

For a diagnosis or a task, the assistant first loads the matching procedure, then follows its steps, naming the application's menus, buttons and fields:

| Procedure | For |
|---|---|
| **Fix an invoice in error and send it again** | Validation failed (9905), send failed (9904), PA import failed (9907), rejected by the platform (213): find why, correct, resubmit. |
| **Answer an invoice the buyer refused, disputed or suspended** | 210, 207, 208, 206: what the seller does next. |
| **An invoice stays in a status** | An old status although the platform moved on, or pending at the platform (9906) for days. |
| **A buyer not found: routing error or rejected address** | 221, or 213 for the recipient's address: check the buyer in the e-directory and fix it. |
| **What awaits an action** | The invoices someone must handle, for one company or all, and what to do first. |
| **Prepare the VAT declaration** | The VAT of a month or a quarter in the CA3 layout. |
| **Run the e-reporting cycle, or fix a failed e-report** | Generate the e-reports of a period, follow them, resend or regenerate one. |
| **Send the payments received to the platform (status 212 Encaissée)** | The payments job (212 received, 211 paid to a supplier), a payment entered by hand, the statuses sent and their acknowledgements. |
| **Answer a supplier invoice on the platform (buyer statuses 204 to 211)** | The status sent to the seller for a received invoice. |
| **A document does not convert, or its invoices fail the same rule** | The step that fails, then the mapping, the defaults or the document's setup. |
| **An invoice never reached NomaUBL** | A JD Edwards print, a file or a received invoice found nowhere: the step where it stopped. |
| **An invoice and the ERP: sent, refused, sent again** | Whether it reached JD Edwards (or another ERP), why it was refused, how to send it again. |
| **Enter a supplier invoice by hand and send it to the ERP** | A paper or e-mailed invoice entered, kept as received, entered as a voucher. |
| **The address book: customers and suppliers** | The [reference data](./reference-data.md) synced from JD Edwards. |
| **NomaUBL's scheduled jobs** | Did they run, run one, plan one. |
| **Give a user access to NomaUBL** | The user's role, NomaUBL account and NomaUBL role. |
| **Add a NomaUBL environment** | Another NomaUBL instance users pick. |

---

## Examples \{#examples\}

> **User** — *(invoice FA-2026-00123 open)* Why is this invoice in this status?
>
> **Assistant** — FA-2026-00123 was **refused by the buyer** (210) on 22/10/2026, reason *order number missing*. A refusal is settled by a credit note, then a corrected invoice carrying the order number.
>
> *Follow-ups:* Show its lifecycle · Other refusals this month?

> **User** — Give me this month's invoice summary, compared with last month
>
> **Assistant** — 1 240 invoices (+6 % on last month), 95 % reached the platform. 38 to handle: 22 to correct, 16 awaiting a decision; 9 open for more than 7 days, most of them pending at the platform.

---

## What it does not do \{#limits\}

- **Act in the user's place.** It reads; the one tool that would send something — an invoice to the ERP — proposes a card the user applies. Asked to resend, reprocess or change a setting, it says where in the application to do it.
- **Go beyond the user's rights.** NomaUBL answers each tool as the signed-in user, with the companies and the pages of the user's NomaUBL role.
- **Replace the lists.** For an exhaustive list, the [E-Invoicing](./invoices.md) list, the [Diagnostics](./diagnostics/overview.md) and the [Reports](./reports/overview.md) give the full picture.

What the assistant sends to the model, and what it never sends: [Data sent to Anthropic](./ai-data-sent.md).

---

## Access \{#access\}

The assistant is offered to the users whose role allows the chat: the predefined roles *E-invoicing reader*, *E-invoicing operator*, *E-invoicing administrator* and *E-invoicing developer* allow it — see [Roles](../configuration/security/roles.md). The model, the key and the operator's own questions are set in Liberty Next — see [Settings](../../liberty/framework/ai-assistant.md#settings).

---

## Tips & best practices

- **Open the invoice, then ask.** The page tells the assistant the invoice; there is nothing to type. The **×** of the context line asks a general question without leaving the window.
- **Start from a theme's questions.** *Backlog* and *Period* answer the morning check in one click.
- **Ask from the Diagnostics row.** **Ask the assistant** puts the rule, the message and the invoice into the question.
- **Start a new conversation for a new subject.** A long thread on another topic weighs on the answers.
- **For exhaustive lists, use the screens.** The assistant characterises a problem; the lists give every row.
