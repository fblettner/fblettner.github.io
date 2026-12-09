---
title: Diagnostics, reports and references in Liberty
description: "NomaUBL's diagnostics in Liberty (failing rules, integration events by event or by invoice with their error detail, failures, processing log by run or flat, each row's menu to follow the error and ask the assistant, NomaUBL's paging, the integration log of the ERP sends, server log), the reports (integrity checks, audit, implementation, technical), the documentation screens, e-reporting, the VAT declaration and the e-directory — what differs from NomaUBL's own pages."
keywords: [NomaUBL, Liberty, diagnostics, integration events, integration log, ERP, failing rules, failures, processing log, server log, integrity checks, audit report, e-reporting, VAT declaration, CA3, accountant's Excel, e-directory, PPF directory, ask the assistant, status reference, JD Edwards, SAP, NetSuite, custom ERP]
---

# Diagnostics, reports and references in Liberty

This page gathers the NomaUBL functions that Liberty shows as lists to read and reports to make: the **diagnostics** and the **server log** (menu *IT*), the **reports** (menu *Reports*), the **documentation** (menu *Documentation*), and three pages of *Daily* — **E-reporting**, **VAT declaration** and **E-directory**. NomaUBL produces every figure, report and answer; Liberty draws them and links each line to where it leads.

---

## At a glance

<svg viewBox="0 0 1200 462" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="416" rx="14" fill="url(#nlg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Integration events</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Validation and integration findings of the period; an event opens its invoice, or its detail.</text>
  <rect x="240" y="80" width="92" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Last 30 days ▾</text>
  <rect x="340" y="79" width="157" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="341" y="80" width="37" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="359.5" y="94.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="379" y1="84" x2="379" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="398.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="418" y1="84" x2="418" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration</text>
  <rect x="513" y="86" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="530" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Unmatched only</text>
  <rect x="240" y="111" width="128" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="112" width="52" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.0" y="126.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Events</text>
  <line x1="294" y1="116" x2="294" y2="130" stroke="#334155" strokeWidth="1"/>
  <text x="331.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">By invoice</text>
  <rect x="376" y="112" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="386" y="126.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="514" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="542.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="577" y="112" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="600.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="630" y="112" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="661.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export ▾</text>
  <rect x="240" y="146" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LEVEL</text>
  <text x="330" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON</text>
  <text x="440" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="500" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="570" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="680" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="183.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="194.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error</text>
  <text x="330" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="440" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="500" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="680" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Buyer electronic address missing</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="213.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="275.5" y="224.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Warning</text>
  <text x="330" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 08:47</text>
  <text x="440" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="500" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-CO-15</text>
  <text x="680" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">VAT total differs from the breakdown</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="243.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error</text>
  <text x="330" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="440" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="500" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="570" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE-LOOKUP</text>
  <text x="680" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Party not found in the address book</text>
  <rect x="520" y="196" width="250" height="126" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="218" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Open the invoice</text>
  <text x="534" y="240" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Open the error detail</text>
  <text x="534" y="262" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">This file's processing log</text>
  <text x="534" y="284" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Only this rule</text>
  <line x1="528" y1="291" x2="762" y2="291" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="306" fill="#a78bfa" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <rect x="600" y="332" width="340" height="66" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="612" y="350" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ERROR DETAIL</text>
  <text x="612" y="368" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Level · rule and what it checks · where and when</text>
  <text x="612" y="384" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">What failed · values checked</text>
  <text x="240" y="422" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Rows per page 50 · 1–50 of 12 480 — read page by page and sorted by NomaUBL</text>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two views</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each event, or by invoice</text>
  <line x1="200" y1="147.0" x2="238" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row menu</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">follow the error</text>
  <line x1="200" y1="257.0" x2="520" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="402" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="417" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paging</text>
  <text x="30" y="430" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's own, no ceiling</text>
  <line x1="200" y1="419.0" x2="236" y2="418" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="20" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="35" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Category</text>
  <text x="1010" y="48" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">all, UBL or integration</text>
  <line x1="1000" y1="37.0" x2="497" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Unmatched only</text>
  <text x="1010" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">events of no invoice</text>
  <line x1="1000" y1="83.0" x2="609" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grid tools</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filter, group, export</text>
  <line x1="1000" y1="129.0" x2="694" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the question names the row</text>
  <line x1="1000" y1="267.0" x2="770" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="342" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="357" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Error detail</text>
  <text x="1010" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">as NomaUBL's window</text>
  <line x1="1000" y1="359.0" x2="940" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
</svg>

---

## Diagnostics \{#diagnostics\}

**IT → Diagnostics** holds four screens that follow an error as NomaUBL does, and the **Integration log** of the invoices sent to the ERP. Each opens on its own period (the last 30 days, the last 7 days for the processing log) and has the grid's tools — search, filters, group, columns, export. Documented in NomaUBL: [Diagnostics](../application/diagnostics/overview.md).

| Screen | In Liberty |
|---|---|
| **Failing rules** | The rules that failed in the period, most frequent first, read as a list grouped by source — each with its occurrences, invoices, counts per level and *What the rule checks*. The tab *Its events* lists the rule's events. See [Integration Errors](../application/diagnostics/integration-errors.md). |
| **Integration events** | The validation and integration findings, newest first; *Unmatched only* keeps the events of no invoice. Two views: **Events**, one line per event, and **By invoice** — NomaUBL's detailed view: every event of the invoices the period finds, gathered under their invoice. A click opens the event's [invoice window](./invoices.md#invoice), or its **Error detail** when it names none. |
| **Failures** | Every failure in one list, whatever its source — *Validation*, *Rejection*, *Failure*, *Processing*, *Job* — read as a list grouped by day; *Unresolved only* leaves out the resolved ones. A click opens its **Error detail**. See [Failures](../application/diagnostics/failures.md). |
| **Processing log** | Two views: **Steps** — every run with its file, mode, template, flow, duration, status and number of steps — and **Flat**, each event on its own line with its step. *Runs* shows the *Processing*, the *Scheduled jobs* or *All*. See [Processing Log](../application/diagnostics/processing-log.md). |
| **Integration log** | Liberty only: each invoice sent to an ERP and its answer — *Integrated*, *Refused* with why, *Test (not sent)*, *Number taken* —, the refused first, each invoice's last send unless **Every send** is set to *Y*; **Send again** on a refused one. See [Integration log](./erp-integrations.md#log). |

On *Failing rules* and *Integration events*, NomaUBL's category sits at the top: **All**, **UBL** (the validation rules) or **Integration** (the processing errors).

### Following an error \{#diagnostics-menu\}

A row's menu offers what follows from it, each entry only when the row names what it needs:

| Entry | On | Opens |
|---|---|---|
| **Open the invoice** | Integration events, Failures | The [invoice window](./invoices.md#invoice). |
| **Open the error detail** | Integration events | The event's own form — the level, the rule and what it checks, where and when, the document as far as it is known, what failed and the values checked —, whether it names an invoice or not. |
| **This file's processing log** | Integration events, Failures | The processing log narrowed to the file. |
| **Its run in Scheduled jobs** | Failures | For a job's failure, the lines its run wrote, as in [Scheduled jobs](./sync-and-jobs.md#runs). |
| **Only this rule** / **This rule's events** | Integration events / Failures | The integration events of the rule over the same period. |
| **Ask the assistant** | The four screens | Liberty's [assistant](./overview.md#assistant), with a question naming the row's values — level, source, rule, message, invoice, file —, in the user's language. |

### Paged by NomaUBL \{#diagnostics-paging\}

The lists have no ceiling: they are read a page at a time with NomaUBL's own paging (*1–50 of 12 480*), and a sort on a column is made by NomaUBL on the whole period — the integration events and the flat log. The failures stay newest first, the only order NomaUBL gives them; the runs are paired over the whole period, then sorted and paged.

### Server log \{#server-log\}

**IT → Server log** reads the end of NomaUBL's server log — *Read the last* 64 KB to 2048 KB — one line per entry with its severity, module and sub-module. It reads itself again every 15 seconds. See [Server Log](../application/diagnostics/server-log.md).

---

## Reports \{#reports\}

**Reports** opens one page per report, made by NomaUBL. Documented in NomaUBL: [Reports](../application/reports/overview.md).

- **Integrity checks** — the checks NomaUBL is set up with, each with **Run**, **Show the SQL**, its connector, key columns, target and what is compared. A run says the anomalies found and the rows in the source and the target, each row an anomaly in the grid. A check that can integrate takes the rows ticked: **Integrate n picked** extracts and processes those BI Publisher jobs as a normal processing, after a confirmation.
- **Audit report** — the *Language*, *Format*, *Period*, *Date* (issue date or last update), *Direction* and *Company*, the sections ticked as cards, and *Also run the integrity checks against JD Edwards*. **Make the report** starts it in NomaUBL and follows it step by step; the file is downloaded, and NomaUBL keeps a copy in its reports folder. A Markdown report is also read in the page.
- **Implementation report** and **Technical report** — made at once, with their options (date on the cover, technical keys, API detail, code snippets).

---

## Documentation \{#documentation\}

The **Documentation** menu shows what NomaUBL says of itself.

- **Documentation site** — opens this section of docs.nomana-it.fr in a new tab.
- **Releases → Release notes** — what each NomaUBL release brought. **Upgrades** — each install and upgrade with its report: warnings, what to fix by hand, database changes, settings added, files refreshed or installed, XSL merged, backup. See [Release Notes](../release-notes.md) and [Upgrade](../installation/upgrade.md).
- **E-invoicing** — *Status reference*, *Reason codes*, *UBL reference*, *Business rules*, *Business rules guidance*, *Rule sets*, *Schematrons*: each a list read as a reader — grouped by phase, category or family, a few chips to narrow it, the picked entry read beside. *Rule sets* opens on the UBL fields a set requires, *Schematrons* on the checks of a pack.
- **Developer** — *Tables* (with their columns), *Configuration keys* (narrowed by setting and by state), *Flows* (how NomaUBL's processing runs) and *API* (NomaUBL's routes, narrowed by group and method, with the right each one needs).

The NomaUBL pages behind them: [Status Reference](../references/status-reference.mdx), [Reason Codes](../references/reason-codes.mdx), [UBL Reference](../references/ubl-reference.mdx), [Business Rules](../references/business-rules.mdx), [Rule Sets](../ubl-tools/rule-sets.md), [Schematrons](../references/schematrons.md), [Database Tables](../references/database-tables.md), [Developer Reference](../references/developer.md).

---

## E-reporting \{#e-reporting\}

**Daily → E-reporting** lists the e-reports declared to the platform (flows 10.1 and 10.3), read as a list grouped by company, with chips on the status, the direction and the document type. A report opens on its tabs: *Report*, *History*, *Sums per transaction type* and *Invoices* — an invoice opens the [invoice window](./invoices.md#invoice). Documented in NomaUBL: [E-Reporting](../application/ereporting.md).

| Action | What it does |
|---|---|
| **Generate…** | The company, the flows, the document type and the period. A blank company: every company NomaUBL is set up for; a blank period: each company's next one. Validated and sent to the platform as NomaUBL is set. |
| **Next period of a company** | The period NomaUBL would generate next. |
| **Download XML** | The report's XML. |
| **Resend to the platform** | Sends the report again, after a confirmation. |
| **Regenerate** | Cancels the report — its invoices can be taken again — and generates its period as a new report. Not possible once the report was sent. |

---

## VAT declaration \{#vat-declaration\}

**Daily → VAT declaration** shows NomaUBL's VAT figures of a **month** or a **quarter** in the CA3 layout, for one company or all, compared with the previous month or quarter. Documented in NomaUBL: [VAT Declaration](../application/vat-declaration.md).

- The key figures: *VAT collected*, *VAT deductible*, then *VAT due* or *VAT credit* (collected − deductible).
- *Sales (VAT collected)* and *Purchases (VAT deductible)*, each by zone — *France*, *Intra-EU*, *Outside the EU* — and by rate; **a rate unfolds into its transaction types, a type into its invoices**, each invoice opening the invoice window.
- *Exclude refused and rejected* and *Exclude invoices not at the platform* narrow the figures; under each box, NomaUBL's wording says what it leaves out.
- The key figures are small cards, in a strip at their natural height.

| Button | What it gives |
|---|---|
| **Excel** | The accountant's file, as NomaUBL's: on the first sheet, one line per zone, rate and transaction type, a subtotal per zone, a total per direction (sales, purchases), then the net VAT, signed — a credit note lowers its line, a VAT credit is negative —; rates as percentages, amounts as numbers. The second sheet lists the invoices, sorted by direction, zone, rate, type and number. |
| **PDF** | The same declaration in the same layout, made by Liberty with the installation's PDF branding. |
| **CA3** | NomaUBL's own PDF: the declaration on the lines of the CA3 form. |

The CA3 PDF NomaUBL sends is taken up to the endpoint's *Largest answer (MB)* (20 MB as delivered); beyond, the page says to open it in NomaUBL — see [The largest PDF](./invoices.md#largest-pdf).

---

## E-directory \{#e-directory\}

**Daily → E-directory** looks a company up by name, SIREN or SIRET: the companies INSEE knows, with their establishments, and the electronic addresses the PPF directory holds for each SIREN. A company opened also shows its Peppol participants. Opened from an invoice's buyer, the page searches at once. Reading only. Documented in NomaUBL: [E-Directory](../application/edirectory.md).

---

## Access

The reader, operator and administrator roles see the diagnostics, the audit report, e-reporting, the VAT declaration, the e-directory, the release notes and the e-invoicing documentation. Generating, resending or regenerating an e-report, the integrity checks, the other reports, the server log, the upgrades and the developer documentation belong to the administrator. The developer role sees the diagnostics and the documentation — see [Roles](./setup.md#roles). *Send again* in the integration log belongs to the operator and the administrator. *Ask the assistant* is offered to the users whose role allows the chat.

---

## Tips & best practices

- **Start from the failing rules.** The most frequent rule first, then *Its events*, then the invoice.
- **Ask the assistant from the row.** The question already names the rule, the message and the invoice: the answer starts from the error itself.
- **Look at an unmatched event's error detail** before searching NomaUBL's logs: it says what failed and the values checked.
- **Run an integrity check on a short period first**: its anomalies come back faster, and the rows to integrate are easier to check.
