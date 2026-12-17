---
title: Integration Errors
description: "The failure analysis of NomaUBL's validation and integration findings — Failing rules, most frequent first with NomaUBL's description of each rule and its events, and Integration events, one line per event or gathered by invoice, each opening its invoice or its error detail. Category UBL / Integration, unmatched events, export."
keywords: [NomaUBL, integration errors, failing rules, integration events, validation, F564236, by invoice, error detail, Schematron, XSD, FATAL, ERROR, WARNING, INFO, unmatched, JD Edwards, SAP, NetSuite, custom ERP]
---

# Integration Errors

The **integration errors** are every entry the validation pipeline records in the validation table (`F564236`) — from XSD and Schematron rule failures to the processing errors (PDF, platform, database…). Two screens of [Diagnostics](./overview.md) read them:

- **Failing rules** — the rules that failed in the period, most frequent first, each with NomaUBL's description of what it checks and its events. The fastest way to spot *which rule is biting hardest right now*.
- **Integration events** — every event, newest first, one line per event or gathered **by invoice**. The right place to investigate one row, or to read every error of an invoice.

Access: **IT → Diagnostics → Failing rules** and **IT → Diagnostics → Integration events**. Both open on the last 30 days. The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP: the errors come from the validation pipeline, which works on the generated UBL.

---

## At a glance

<svg viewBox="0 0 1200 446" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="406" rx="14" fill="url(#dgr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Failing rules</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The rules that failed in the period, most frequent first, as NomaUBL describes them; a rule shows its events.</text>
  <rect x="240" y="80" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Last 30 days ▾</text>
  <rect x="348" y="79" width="165" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="349" y="80" width="38" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="368.0" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="388" y1="84" x2="388" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="408.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="428" y1="84" x2="428" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="470.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration</text>
  <rect x="799" y="79" width="161" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="800" y="80" width="55" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="827.5" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reader</text>
  <line x1="856" y1="84" x2="856" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="882.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="908" y1="84" x2="908" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="934.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="116" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="264.0" y="128.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All 18</text>
  <rect x="294" y="116" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="325.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EN16931 3</text>
  <rect x="363" y="116" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="397.0" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">CIUS-FR 14</text>
  <rect x="437" y="116" width="103" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="488.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EXTENDED-CTC-FR 1</text>
  <rect x="240" y="144" width="250" height="262" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="162" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">EN16931</text>
  <text x="478" y="162" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="170" width="234" height="38" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="256" y="181" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="192.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="306" y="186" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-61</text>
  <text x="306" y="200" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">10 · EN16931</text>
  <rect x="248" y="214" width="234" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="225" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="236.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="306" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-CO-09</text>
  <text x="306" y="244" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">8 · EN16931</text>
  <text x="252" y="274" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">CIUS-FR</text>
  <text x="478" y="274" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">14</text>
  <rect x="248" y="282" width="234" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="293" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="304.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="306" y="298" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="306" y="312" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">7 · CIUS-FR</text>
  <rect x="248" y="326" width="234" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="337" width="49" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="280.5" y="348.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Warning</text>
  <text x="315" y="342" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-FR-16</text>
  <text x="315" y="356" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">6 · CIUS-FR</text>
  <rect x="500" y="144" width="460" height="262" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="512" y="164" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">BR-61</text>
  <rect x="512" y="172" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="532.0" y="183.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <rect x="556" y="172" width="49" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="580.5" y="183.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EN16931</text>
  <rect x="512" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OCCURRENCES</text>
  <text x="520" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">10</text>
  <rect x="622.5" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="630.5" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES</text>
  <text x="630.5" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">7</text>
  <rect x="733.0" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="741.0" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FATAL</text>
  <text x="741.0" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">10</text>
  <rect x="843.5" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="851.5" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERRORS</text>
  <text x="851.5" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="512" y="254" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT THE RULE CHECKS</text>
  <text x="512" y="268" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">A payment instruction with a credit transfer carries the payee's account (BT-84).</text>
  <text x="512" y="290" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ITS EVENTS</text>
  <rect x="512" y="298" width="436" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="522" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LEVEL</text>
  <text x="592" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON</text>
  <text x="682" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="742" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTY NAME</text>
  <rect x="512" y="324" width="436" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="522" y="327.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="542.5" y="338.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="592" y="338.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="682" y="338.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="742" y="338.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="512" y="350" width="436" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="522" y="353.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="542.5" y="364.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="592" y="364.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="682" y="364.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1037</text>
  <text x="742" y="364.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period and category</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">all, UBL or integration</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A chip per source</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">narrows the list</text>
  <line x1="200" y1="157.0" x2="240" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by source</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">most frequent first</text>
  <line x1="200" y1="217.0" x2="248" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Counts per level</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">occurrences, invoices</text>
  <line x1="1000" y1="177.0" x2="948" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="1000" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">As NomaUBL describes it</text>
  <text x="1010" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the rule checks</text>
  <line x1="1000" y1="257.0" x2="948" y2="264" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its events</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">same period, each opens</text>
  <line x1="1000" y1="337.0" x2="948" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
</svg>

---

## Failing rules \{#failing-rules\}

The screen opens in the **Reader** view: the rules grouped by **source** (the validation engine — `EN16931`, `CIUS-FR`, `EXTENDED-CTC-FR`, `XSD`… or an integration source), most frequent first; chips count the rules per level and per source. Each card gives the rule, its level, its occurrences and its source. A rule picked is read on the right:

| Element | Meaning |
|---|---|
| **Rule** and **level** | The rule identifier — e.g. `BR-CL-23`, `BR-FR-12`, `UBL_CREATION` — and its highest level. |
| **Occurrences** / **Invoices** | How many events the rule recorded, on how many invoices. |
| **Fatal** / **Errors** / **Warnings** / **Information** | The events per level. |
| **What the rule checks** | NomaUBL's description of the rule — see [Where the descriptions come from](#descriptions). |
| **Its events** | The integration events of the rule over the same period; each opens as on the *Integration events* screen. |

The **Table** view shows the same rules as a grid, with their counts per level. **Category** at the top keeps **All**, **UBL** (the Schematron and XSD rules) or **Integration** (the processing errors).

### Where the descriptions come from \{#descriptions\}

Each rule code comes with the **human description** of the rule, so a code like `BR-CL-23` does not need to be cross-referenced against an external Schematron file. NomaUBL reads it from the bundled Schematron files — the text after the rule identifier inside each assert, whatever the separator (`[BR-CL-23]-…`, `[BR-FREXT-IC-08] - …`, `[BR-FR-23/BT-49] : …`) — in the interface language when available. The processing errors (`UBL_CREATION`, `DB_INSERT`, `PA_SEND`, `PDF_RENDER`, `XSL_TRANSFORM`, `EXTRACT_BIP`…) carry NomaUBL's own descriptions.

:::warning[Known gap]
The `BR-FR-CPRO` schematron's 34 asserts have no `id` attribute, so the validator records empty rule codes for them — the corresponding events appear on *Integration events* with an empty *Rule* column and are absent from *Failing rules*. The schematron itself works; only the rule labels are missing.
:::

---

## Integration events \{#events\}

A grid of every validation and integration event of the period, newest first. **Category** (*All*, *UBL*, *Integration*) and **Unmatched only** sit at the top; the grid has its search, advanced filters, group, columns and export.

| Column | Description |
|---|---|
| **Level** | *Fatal*, *Error*, *Warning* or *Information*. |
| **On** | Date and time the event was recorded. |
| **DOC** / **DCT** / **Company** | The document key, as far as it is known. |
| **Party name** | The counterparty, when the invoice exists. |
| **Source** | The validation engine, or the integration source. |
| **Rule** | The rule identifier. |
| **Message** | The message recorded with the event. |
| **Status** / **Status message** | The invoice's **current** status, read live — whether the failure has been processed again since. Empty when no invoice exists. |

### Clicking a row

- An event that names an invoice opens the [invoice window](../invoice-detail.md).
- An event that names none opens its **Error detail**: the level, the date, the rule and its source, *What the rule checks*, the document key and the party as far as they are known, **What failed** and the **Values checked** — the message split as NomaUBL's error window reads it.

The row's menu offers the rest — *Open the invoice*, *Open the error detail*, *This file's processing log*, *Only this rule*, *Ask the assistant* — see [Following an error](./overview.md#diagnostics-menu).

### Unmatched only \{#unmatched\}

**Unmatched only** keeps the events that name no invoice — typically transformation failures that prevented the invoice from ever being stored (the XSL produced something the UBL validator could not parse, or a `FATAL` stopped the pipeline before the database insert). Off by default.

### By invoice \{#detailed-view\}

The **By invoice** view gathers the events under their **invoice**: every event of each invoice the period finds — including its events older than the period, since an invoice's timeline is *all the errors it ever logged*. Its columns: invoice, level, date, party, source, rule, message, status and status message. The *Events* view filters strictly by the period.

**Export** writes every event in scope to a file — the same data the [Daily Digest](../../sync/scheduled-jobs/daily-digest.md) attaches to its scheduled e-mails.

### When to use which screen

| Goal | Screen |
|---|---|
| *Which rule is biting hardest right now?* | Failing rules. |
| *Show me every event of level X today.* | Integration events, *Events*, filtered on the level. |
| *Read every error of this one invoice in order.* | Integration events, *By invoice* — or open the invoice window. |
| *Find the errors of files that never became an invoice.* | Integration events, *Unmatched only*. |
| *Send the day's errors to another team.* | Integration events → *Export*, or a [Daily Digest](../../sync/scheduled-jobs/daily-digest.md). |

---

## How to investigate

The screens only read — the actual fix happens upstream (source data, template, XSL, connector) and a new run clears the failure. A typical investigation:

1. **Open Failing rules.** Look at the first rules — one rule with hundreds of occurrences is the obvious starting point.
2. **Scope the category.** *UBL* shows only Schematron / XSD rules; *Integration* only the processing errors.
3. **Read the rule's events** on its *Its events* tab — every invoice that hit the rule.
4. **Open an event**: the invoice window, or the error detail of an unmatched event. The validation errors, the lifecycle and the platform's answer sit in the invoice window.
5. **Read the message + the rule description.** The description gives the *what*; the message gives the *where* (which field, which line). For platform reasons, cross-reference with the [Reason Codes](../../references/reason-codes.mdx) page.
6. **Look at the source.** *This file's processing log* shows how the file was processed; the [XML Viewer](../../ubl-tools/xml-viewer.md) reads the source file. Reading the source tells whether the failure is data-side (missing field) or template-side (XSL).
7. **Process the document again once the source is fixed** — see [Process Document](../../processing/document.md). Once the invoice is stored, its *Status* moves on and the event stops being unmatched.

---

## Access

The e-invoicing reader, operator and administrator roles, and the developer role, read both screens. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Start with Failing rules.** A single rule with hundreds of occurrences points to one upstream change (a renamed field, a stale tax code, a regenerated counterparty list). Fixing it typically clears most events in one new run.
- **Use the category to triage.** *UBL* failures are usually template / XSL issues; *Integration* errors are usually environment or connector issues (platform outage, SMTP timeout, database lock).
- **Watch Fatal first.** A Fatal event means the pipeline stopped — the invoice was never stored and only the unmatched event exists. Error events mean the invoice may have gone partway, and the *E-Invoicing* list also shows it.
- **Events stay for audit.** Once the invoice is stored or processed again, the event's *Status* shows the new status and an unmatched event leaves the *Unmatched only* set; the entry itself stays in `F564236`.
- **The dashboard saves a step.** A line of the *Top failing rules* card of the [operations dashboard](../dashboard.md) opens the integration events of that rule.
