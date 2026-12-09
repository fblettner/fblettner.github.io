---
title: ERP integrations in Liberty
description: "NomaUBL in Liberty — invoices entered in the ERP: Setup → Integrations → ERP integrations (issued or received invoices, on or off per environment, test mode, the ERP Service that enters the invoice and the one that gives its number, the values sent with Insert a value), the JD Edwards receivables and payables delivered with their Services, the checks made before the ERP is called, a refused invoice sent again but never twice, the Integration log, a received invoice's Send to the ERP and the assistant's ERP tools. Liberty only."
keywords: [NomaUBL, Liberty, ERP integration, invoice to the ERP, JD Edwards, AIS, receivables, payables, voucher, P03B11, P0411, next numbers, integration log, Services, Studio, test mode, SAP, NetSuite, custom ERP]
---

# ERP integrations in Liberty

An invoice made in Liberty, or received through the platform, is also **entered in the company's ERP**: the customer invoice in the receivables, the supplier invoice as a voucher in the payables, under the same number in both systems. **Setup → Integrations → ERP integrations** says which ERP receives which invoices and what it is given; **IT → Diagnostics → Integration log** keeps every send and its answer. JD Edwards is delivered ready to set; any other ERP — SAP, NetSuite, a custom ERP — is reached through its own Services, without code.

:::info[Liberty only]
Invoicing into the ERP — the [reference data](./reference-data.md), the [invoice editor's invoicing](./invoicing.md), the invoice templates and the ERP integrations — belongs to NomaUBL's application in Liberty; NomaUBL's own screens do not have it. NomaUBL keeps what it always does with the invoice: the UBL, its validation, the platform and the statuses.
:::

How an invoice is made and what it is posted with: [Invoicing from Liberty](./invoicing.md). The customers, suppliers, business units, accounts and tax codes the ERP is sent: [Reference data](./reference-data.md).

---

## At a glance

<svg viewBox="0 0 1200 330" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erpg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erpg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erpg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erpg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="288" rx="14" fill="url(#erpg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">ERP integrations</text>
  <text x="240" y="65" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The ERPs an invoice is sent to when it is saved (issued) or on demand (received)</text>
  <rect x="240" y="80" width="72" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="276.0" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add row</text>
  <rect x="320" y="80" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="94.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="830" y="82" width="103" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.5" y="94.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Environment: prod</text>
  <rect x="240" y="116" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INTEGRATION</text>
  <text x="320" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="448" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES</text>
  <text x="560" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE THAT ENTERS THE INVOICE</text>
  <text x="748" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVE</text>
  <text x="798" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEST MODE</text>
  <text x="862" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GIVES THE NUMBER</text>
  <rect x="240" y="148" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ap</text>
  <text x="320" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards payables</text>
  <text x="448" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Received (payables)</text>
  <text x="560" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Voucher entered in JD Edwards (P0411)</text>
  <rect x="748" y="153.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="761.5" y="164.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <rect x="798" y="153.0" width="32" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="814.0" y="164.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <text x="862" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_next_number</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="320" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards receivables</text>
  <text x="448" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Issued (receivables)</text>
  <text x="560" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice entered in JD Edwards (P03B11)</text>
  <rect x="748" y="183.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="764.0" y="194.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <rect x="798" y="183.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="811.5" y="194.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <text x="862" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_next_number</text>
  <text x="240" y="230" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT HAPPENS TO AN INVOICE</text>
  <rect x="240" y="244" width="128" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="304.0" y="264.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">The invoice</text>
  <text x="304.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">saved · or Send to the ERP</text>
  <rect x="388" y="244" width="128" height="46" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="452.0" y="264.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Checks</text>
  <text x="452.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">address book, unit, accounts</text>
  <line x1="369" y1="267" x2="386" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="536" y="244" width="128" height="46" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="600.0" y="264.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERP Service</text>
  <text x="600.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">built in the Studio</text>
  <line x1="517" y1="267" x2="534" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="684" y="244" width="128" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="748.0" y="264.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">The ERP</text>
  <text x="748.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">JD Edwards, another ERP</text>
  <line x1="665" y1="267" x2="682" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="832" y="244" width="128" height="46" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="896.0" y="264.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration log</text>
  <text x="896.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">integrated · refused · test</text>
  <line x1="813" y1="267" x2="830" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Kind of invoice</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">issued · received</text>
  <line x1="200" y1="129.0" x2="430" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Delivered for JD Edwards</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">off, in test mode, until set</text>
  <line x1="200" y1="217.0" x2="250" y2="191" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sent once</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">never twice to the same ERP</text>
  <line x1="200" y1="267.0" x2="240" y2="267" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One set per environment</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">test and production apart</text>
  <line x1="1000" y1="97.0" x2="960" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">On · test mode</text>
  <text x="1010" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">test: nothing reaches the ERP</text>
  <line x1="1000" y1="159.0" x2="820" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="194" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="209" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Number from the ERP</text>
  <text x="1010" y="222" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">taken when the invoice is saved</text>
  <line x1="1000" y1="211.0" x2="900" y2="195" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every send logged</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">IT → Diagnostics</text>
  <line x1="1000" y1="267.0" x2="958" y2="267" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
</svg>

---

## An integration \{#integration\}

**Setup → Integrations → ERP integrations** lists the integrations of the NomaUBL environment picked — test and production keep their own. **Add row** creates one; a row opens its form on three tabs: **Integration**, **Sending** and **Changes** (who changed it, when).

| Field (tab *Integration*) | As a new row | What it says |
|---|---|---|
| **Integration** | — | Its code, kept once saved. |
| **Name** | — | What the editor, the invoice's page and the log call it. |
| **Invoices** | *Issued (receivables)* | *Issued (receivables)*: the customer invoices. *Received (payables)*: the supplier invoices. |
| **Service that enters the invoice** | `jde_invoice_entry` | The ERP Service that writes the invoice into the ERP: a list of the Services tagged `erp`. |
| **Active** | *No* | Whether invoices of its kind are sent to it. |
| **Test mode** | *Yes* | The checks are made, the Service is not run: the send is logged as *Test (not sent)* and nothing reaches the ERP. |

Several integrations may be active for the same kind of invoice: an invoice is sent to each one.

### When an invoice is sent \{#when-sent\}

An invoice goes to the ERP **only when a user says so**:

- **a customer invoice** made in the editor, when it is saved with **Send to the ERP when saved** ticked — the box shows when an integration of issued invoices is active, and starts ticked for an invoice started from a template of ERP invoices — see [Invoicing from Liberty](./invoicing.md#integration). The ERP's answer is shown at once;
- **a supplier invoice** entered by hand, the same way, to the integrations of received invoices — see [Supplier invoices](./invoicing.md#supplier-invoices);
- **any invoice later**, from its page: menu **Platform → Send to the ERP** (shown when an integration of its kind is active). An issued invoice is sent after a confirmation; a received one first opens [what it is posted to](#send-received);
- from the [Integration log](#log) (**Send again**) or the [assistant](#assistant).

The ERP's refusal never undoes the invoice: it stays saved in NomaUBL and is sent again once corrected.

---

## The Sending tab \{#sending\}

<svg viewBox="0 0 1200 610" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erps-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erps-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erps-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erps-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="572" rx="14" fill="url(#erps-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Edit · ERP integrations</text>
  <text x="282.5" y="74" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Integration</text>
  <text x="362.5" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sending</text>
  <line x1="331" y1="82" x2="394" y2="82" stroke="#4a9eff" strokeWidth="2"/>
  <text x="431.5" y="74" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Changes</text>
  <line x1="240" y1="83" x2="960" y2="83" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE THAT GIVES THE NUMBER</text>
  <rect x="240" y="114" width="340" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="129.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="250" y="130" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">jde_next_number</text>
  <text x="350" y="130" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Next number from JD Edwards (X0010)</text>
  <text x="570" y="130" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">▾</text>
  <text x="240" y="158" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALUES SENT</text>
  <rect x="630" y="176" width="318" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="640" y="191.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Insert a value into « Invoice number »…  ▾</text>
  <rect x="630" y="204" width="318" height="108" rx="6" fill="#0d1220" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="634" y="209" width="310" height="19" rx="4" fill="rgba(74,158,255,0.18)"/>
  <text x="642" y="222" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Invoice — its number</text>
  <text x="940" y="222" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">number</text>
  <text x="642" y="242" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Invoice — date</text>
  <text x="940" y="242" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">issue_date</text>
  <text x="642" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer — ERP number</text>
  <text x="940" y="262" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">customer.an8</text>
  <text x="642" y="282" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Totals — amount payable</text>
  <text x="940" y="282" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">totals.payable</text>
  <text x="642" y="302" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Line row — G/L account (its own, its item's…)</text>
  <text x="940" y="302" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">row.account</text>
  <text x="252.0" y="206" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="297.6496" y="206" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="211" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="226" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;customer.an8&#125;</text>
  <text x="252.0" y="245" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">The customer's address number.</text>
  <text x="252.0" y="264" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Company</text>
  <text x="292.3184" y="264" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="269" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="284" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;keys.kco&#125;</text>
  <text x="252.0" y="308" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice date</text>
  <text x="318.9744" y="308" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="313" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="328" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;issue_date&#125;</text>
  <text x="252.0" y="352" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice number</text>
  <rect x="252.0" y="357" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1"/>
  <text x="260.0" y="372" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;keys.doc&#125;</text>
  <line x1="318.9" y1="361" x2="318.9" y2="375" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252.0" y="391" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Blank: JD Edwards numbers it.</text>
  <text x="606.0" y="352" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Pay items</text>
  <text x="656.9808" y="352" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="606.0" y="357" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="614.0" y="372" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;lines&#125;</text>
  <text x="606.0" y="391" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">One per invoice line — AG, ATXA, STAM, TXA1, EXR1, RMK</text>
  <text x="252.0" y="410" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Pay items · AG</text>
  <rect x="252.0" y="415" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="430" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;row.gross&#125;</text>
  <text x="606.0" y="410" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">G/L distribution · ANI</text>
  <rect x="606.0" y="415" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="614.0" y="430" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;row.account&#125;</text>
  <text x="252.0" y="454" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Reference</text>
  <text x="302.9808" y="454" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="459" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="474" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">Invoice &#123;number&#125;</text>
  <text x="252.0" y="493" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">The invoice is read back by it.</text>
  <text x="948" y="524" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">As text</text>
  <rect x="240" y="166" width="720" height="366" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <line x1="240" y1="546" x2="960" y2="546" stroke="#1f2937" strokeWidth="1"/>
  <rect x="660" y="558" width="70" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="695.0" y="572.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="738" y="558" width="74" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="775.0" y="572.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Duplicate</text>
  <rect x="820" y="558" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="851.0" y="572.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="890" y="558" width="70" height="22" rx="5" fill="url(#erps-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="925.0" y="572.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Number from the ERP</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a Service tagged erp</text>
  <line x1="200" y1="129.0" x2="240" y2="126" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="20" y="232" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="247" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One field per input</text>
  <text x="30" y="260" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">of the Service that enters it</text>
  <line x1="200" y1="249.0" x2="252" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A list input</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one row per invoice line</text>
  <line x1="1000" y1="377.0" x2="948" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="20" y="440" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="455" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Value and text mixed</text>
  <text x="30" y="468" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Invoice &#123;number&#125;</text>
  <line x1="200" y1="457.0" x2="252" y2="470" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="166" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="181" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Insert a value</text>
  <text x="1010" y="194" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">put where the cursor is</text>
  <line x1="1000" y1="183.0" x2="950" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Said in words</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the invoice's values</text>
  <line x1="1000" y1="267.0" x2="954" y2="264" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="506" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="521" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">As text</text>
  <text x="1010" y="534" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name = value, one per line</text>
  <line x1="1000" y1="523.0" x2="952" y2="525" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
</svg>

| Field (tab *Sending*) | What it says |
|---|---|
| **Service that gives the number** | The ERP Service that numbers a new invoice, when the ERP gives the numbers (blank: NomaUBL's number). The invoice then takes the ERP's next number **when it is saved, never before** — the editor shows *Given by the ERP when saved* —, so the series has no hole; see [The number from the ERP](./invoicing.md#erp-number). The number taken is logged as *Number taken*; in test mode none is taken. |
| **Values sent** | What the Service that enters the invoice receives — [below](#values-sent). |

When several integrations of a kind are active, the first one that names a Service that gives the number numbers the new invoices.

### Values sent \{#values-sent\}

**Values sent** shows **one field per input of the Service** named on the *Integration* tab, with the input's label, a mark when it is required and the Service's own help line. Until a Service is picked, the field says to pick it first. Each field holds one of three things:

| Written | Sent |
|---|---|
| A value as typed: `PV`, `100` | That value. |
| A name in braces, alone: `{customer.an8}` | The value read in the invoice; nothing there, the input is left out (the Service's default applies). |
| A text with names in braces: `Invoice {number}` | The text, each name replaced by its value. |

**Insert a value** spares typing the names: the picker above the fields (*Click a field, then insert a value…*, then *Insert a value into « Invoice number »…*) lists every value of the invoice **in words** — *Invoice — its number*, *Customer — ERP number*, *Totals — amount payable*, *Line row — G/L account (its own, its item's, else the invoice's)*… — and puts it in braces where the cursor was, in the field last typed in.

A **list input** — an input made of rows, such as JD Edwards' pay items and G/L distribution — names its list in its own field: `{lines}` gives one row per invoice line, `{vat}` one row per VAT rate. Each field of its rows has a field of its own (*Pay items · AG*), read row by row: `{row.gross}`, `{row.account}`.

**As text** shows the whole as `name = value` lines, one per input, and **As fields** goes back. A value kept under a name the Service does not declare stays shown, flagged as such.

### What the values read \{#what-is-read\}

| Values | Names |
|---|---|
| **The invoice** | `{number}`, `{issue_date}`, `{due_date}`, `{currency}`, `{type_code}`, `{kind}`, `{buyer_reference}`, `{order}`, `{contract}`, `{project}`, `{accounting_cost}`, `{period_start}`, `{period_end}`, `{transaction}` (B2B, B2G…) |
| **Totals** | `{totals.lines}`, `{totals.excl_vat}`, `{totals.vat}`, `{totals.payable}` |
| **NomaUBL's keys** | `{keys.doc}`, `{keys.dct}`, `{keys.kco}` |
| **Customer, supplier** (address book) | `{customer.an8}` (ERP number), `{customer.account}`, `{customer.mcu}`, `{customer.tax_code}`, `{customer.tax_explanation}`; the same under `supplier.` |
| **Posting** | `{erp.mcu}`: the business unit — the invoice's, else its customer's or supplier's; `{erp.ani}`: the default account (revenue or expense) |
| **Parties of the UBL, payment** | `{buyer.name}`, `{buyer.legal_id}`, `{buyer.vat}`, `{seller.name}`…; `{payment.means}`, `{payment.iban}`, `{payment.terms}` |
| **Lines** (list `{lines}`) | `{row.number}`, `{row.description}`, `{row.item}`, `{row.quantity}`, `{row.net}`, `{row.taxable}`, `{row.tax}`, `{row.gross}`, `{row.tax_code}`, `{row.account}`, `{row.gl_amount}` |
| **VAT rates** (list `{vat}`) | `{row.rate}`, `{row.category}`, `{row.taxable}`, `{row.tax}`, `{row.gross}`, `{row.tax_area}`, `{row.exemption_code}` |
| **Who sends it** | `{user}` |

Each line carries **its share of its VAT rate's amounts** — a whole-invoice discount is spread over the lines of its rate, so the lines add up to the invoice to the cent. Its **tax code** is the one picked on the line, else its item's, else the customer's or supplier's; its **account** the one picked on the line, else its item's revenue account (a customer invoice), else the invoice's. `{row.gl_amount}` is what the ERP distributes: excluding VAT under a VAT tax explanation, including it otherwise — a credit for a customer invoice, a debit for a supplier one.

### Another ERP \{#other-erp\}

An integration names Services, never code: for another ERP, its API connector and two Services built in the Studio — **Liberty Next → Logic → Services**, tagged `erp` — are enough (see [Services](../../liberty/framework/build/services.md)). The Service that enters the invoice ends by returning `DOCUMENT`, the ERP's document (and may return `MESSAGE`); stopping with an error is a refusal, its message the reason. The Service that gives the number receives `KIND`, `DCT`, `KCO` and `ISSUE_DATE` and returns `NUMBER`.

---

## JD Edwards, delivered \{#jde\}

:::info[JDE-specific]
The job **Create nomaubl's tables** (`nomaubl-init-db`) adds, in each environment where they are missing, two integrations **switched off and in test mode**, their values sent filled in:

- **JD Edwards receivables** — *Issued (receivables)*, the Service `jde_invoice_entry`, its numbers from `jde_next_number`;
- **JD Edwards payables** — *Received (payables)*, the Service `jde_voucher_entry`, its numbers from `jde_next_number`.

An integration of an earlier version is brought up to date by the same job; one deleted comes back the next time it runs. The three Services are read and changed in **Liberty Next → Logic → Services**; their calls come with the AIS connector, available with NomaUBL too.

| Service | What it goes through in JD Edwards |
|---|---|
| **Invoice entered in JD Edwards (P03B11)** — `jde_invoice_entry` | In **one AIS session**, as a user would: *Customer Ledger Inquiry* → *Add*; the invoice header and **a pay item per invoice line**, *OK*; the **G/L distribution**, a line per invoice line, *OK*; then the invoice is **read back** in F03B11 by company, document type, customer and *Reference* (VR01: the invoice's own number). It answers JD Edwards' document number — the one JD Edwards gave when none was sent — and proves the invoice is written. |
| **Voucher entered in JD Edwards (P0411)** — `jde_voucher_entry` | *Supplier Ledger Inquiry* → *Add* → the voucher, a pay item per invoice line (its remark the line's description) → the G/L distribution, a line per invoice line, a debit → the voucher read back in F0411 by the supplier's invoice number (VINV). Document type *PV* by default. |
| **Next number from JD Edwards (X0010)** — `jde_next_number` | Reads the company's fiscal year (F0010), then calls X0010GetNextNumber: by system — 03B for an invoice, 04 for a voucher — or, for a document type set up that way, by company and fiscal year. |

A pay item carries AG (gross), ATXA (taxable), STAM (tax), TXA1 (tax area, blank: the customer's or supplier's), EXR1 (tax explanation) and RMK (remark); a G/L line ANI (*business unit.object.subsidiary*, a posting account), AA (amount) and EXR (remark). A warning that holds a form is accepted by pressing *OK* again; a form that does not go on stops the Service with what JD Edwards shows, and JD Edwards' own refusal — an unknown customer, a missing AAI — comes back as the integration's message. How a service goes through several forms: [Several forms in one session](../../liberty/nomajde/ais/services.md#flow).
:::

---

## Checked before the ERP \{#checks\}

Before any Service runs, whatever the ERP, the invoice is checked; a check that fails is a **refusal that says what is missing and where to set it**, and nothing reaches the ERP:

| Check | Refused when |
|---|---|
| **One customer or supplier** | No entry of the address book is the invoice's customer (issued) or supplier (received), or several are. The one picked on the invoice wins; else the entry whose SIREN, VAT number or name is the buyer's or seller's. |
| **The business unit's company** | The business unit — the invoice's, else the customer's or supplier's — belongs to another company than the invoice's. |
| **The Service** | The integration names no Service that exists. |
| **The required inputs** | An input the Service requires has neither a value nor a default. |
| **The lines' accounts** | When the values sent read `{row.account}`: a line has no account (on the line, its item or the invoice), or an account of another company. |
| **The tax explanation** | A tax code is sent without its tax explanation — JD Edwards' *Tax Explanation Code Invalid*: the customer or supplier is given one in the address book, or the values sent set it. |

A new invoice whose number the ERP gives goes through the same checks **before the number is taken**, with NomaUBL's activity and type: a refusal is said and no number is used — see [The number from the ERP](./invoicing.md#erp-number).

---

## Sent again, never twice \{#resend\}

A refused invoice is **sent again once the cause is fixed**: saved again from the editor, **Platform → Send to the ERP** on its page, or **Send again** in the [Integration log](#log). Each integration answers in one sentence — *JD Edwards receivables: integrated as 1044.*, *refused — …*.

An integration that **has integrated an invoice never sends it again**: it answers *already integrated as … — not sent again.*, and nothing is written to the ERP. A send in test mode does not count.

---

## Integration log \{#log\}

<svg viewBox="0 0 1200 368" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erpl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erpl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erpl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erpl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="334" rx="14" fill="url(#erpl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Integration log</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Each invoice sent to an ERP and its answer: integrated, refused (why), or a test</text>
  <text x="240" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EVERY SEND</text>
  <rect x="240" y="92" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="106.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">N</text>
  <rect x="360" y="92" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="385.0" y="106.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Run</text>
  <rect x="240" y="126" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CHANGED ON</text>
  <text x="322" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INTEGRATION</text>
  <text x="398" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="438" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="468" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="524" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="624" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERP DOC.</text>
  <text x="684" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="158" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-09</text>
  <text x="322" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1046</text>
  <text x="438" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="163.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="549.5" y="174.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refused</text>
  <text x="624" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif"></text>
  <text x="684" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Revenue account missing on line 2: set it on the line…</text>
  <rect x="240" y="188" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-09</text>
  <text x="322" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ap</text>
  <text x="398" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1045</text>
  <text x="438" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PV</text>
  <text x="468" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="193.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="549.5" y="204.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refused</text>
  <text x="624" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif"></text>
  <text x="684" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">several suppliers of the address book name this seller…</text>
  <rect x="240" y="218" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-09</text>
  <text x="322" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1044</text>
  <text x="438" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="223.0" width="65" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="556.5" y="234.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Integrated</text>
  <text x="624" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">1044</text>
  <text x="684" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">integrated</text>
  <rect x="240" y="248" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-08</text>
  <text x="322" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ap</text>
  <text x="398" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1043</text>
  <text x="438" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PV</text>
  <text x="468" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="253.0" width="65" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="556.5" y="264.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Integrated</text>
  <text x="624" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">1043</text>
  <text x="684" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">integrated</text>
  <rect x="240" y="278" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-08</text>
  <text x="322" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="438" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="283.0" width="89" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="568.5" y="294.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Test (not sent)</text>
  <text x="624" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif"></text>
  <text x="684" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">test mode: the Service was not run</text>
  <rect x="240" y="308" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-08</text>
  <text x="322" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="438" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="313.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="561.5" y="324.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Number taken</text>
  <text x="624" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">1041</text>
  <text x="684" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">number 1041 taken</text>
  <rect x="790" y="186" width="150" height="30" rx="6" fill="#0d1220" stroke="#4a9eff" strokeWidth="1"/>
  <text x="802" y="205" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">↻ Send again</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every send</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">N: each invoice's last send</text>
  <line x1="200" y1="105.0" x2="240" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refused first</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">why, in the message</text>
  <line x1="200" y1="185.0" x2="524" y2="171" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Test mode</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing reached the ERP</text>
  <line x1="200" y1="317.0" x2="524" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Send again</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a refused invoice's last send</text>
  <line x1="1000" y1="167.0" x2="940" y2="201" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="1000" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The ERP's document</text>
  <text x="1010" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its own number</text>
  <line x1="1000" y1="257.0" x2="652" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Number taken</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">logged when the ERP gives it</text>
  <line x1="1000" y1="347.0" x2="792" y2="323" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
</svg>

**IT → Diagnostics → Integration log** lists the sends to the ERPs, **refused first**, then the newest: **Changed on**, **Changed at**, **Integration**, **Invoices**, **Doc**, **Dct**, **Company**, **Result**, **ERP document**, **Message**, **Changed by**, **Last send**.

| Result | Meaning |
|---|---|
| **Integrated** | The ERP wrote it: *ERP document* holds its number. |
| **Refused** | A check or the ERP refused it: *Message* says why. |
| **Test (not sent)** | Sent by an integration in test mode: nothing reached the ERP. |
| **Number taken** | The ERP gave a new invoice its number. |

**Every send** above the grid is set to *N*: the list shows each invoice's **last send** by each integration; *Y* shows every send. The row menu of a refused last send offers **Send again** (*Send invoice … to the ERP again?*): the invoice goes again through the integrations of its kind, as its page's *Send to the ERP* does — a received invoice with the posting kept with it.

---

## Send a received invoice to the ERP \{#send-received\}

<svg viewBox="0 0 1200 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erpp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erpp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erpp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erpp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="280" rx="14" fill="url(#erpp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Send to the ERP — JD Edwards payables</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-0042 · Gamma SAS · 1 440.00 EUR — a voucher with a pay item and a G/L line per line</text>
  <text x="240.0" y="92" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Supplier (address book)</text>
  <rect x="240.0" y="98" width="232" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="113.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">1001 – Gamma SAS  ▾</text>
  <text x="240.0" y="136" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Found by SIREN 123456789 — or pick another</text>
  <text x="484.0" y="92" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Business unit</text>
  <rect x="484.0" y="98" width="232" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494.0" y="113.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Blank: the supplier's (100)  ▾</text>
  <text x="728.0" y="92" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Expense account (default)</text>
  <rect x="728.0" y="98" width="232" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="738.0" y="113.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">100.6064 – Purchases  ▾</text>
  <text x="728.0" y="136" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">A line without its own account takes it</text>
  <rect x="240" y="154" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">#</text>
  <text x="276" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="466" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NET</text>
  <text x="532" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="592" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAX CODE (ERP)</text>
  <text x="762" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCOUNT (ERP)</text>
  <rect x="240" y="186" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <text x="276" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Maintenance contract</text>
  <text x="466" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 000.00</text>
  <text x="532" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">200.00</text>
  <text x="592" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">The supplier's (FR20) ▾</text>
  <text x="762" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">The invoice's account ▾</text>
  <rect x="240" y="216" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <text x="276" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Spare parts</text>
  <text x="466" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">200.00</text>
  <text x="532" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">40.00</text>
  <text x="592" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FR20 ▾</text>
  <text x="762" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">100.6061 ▾</text>
  <line x1="240" y1="256" x2="960" y2="256" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="278" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Kept with the invoice: Send again from the integration log uses it too.</text>
  <rect x="739" y="266" width="59" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="768.5" y="280.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="806" y="266" width="48" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="830.0" y="280.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="862" y="266" width="98" height="22" rx="5" fill="url(#erpp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="911.0" y="280.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save and send</text>
  <rect x="20" y="86" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="101" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The supplier</text>
  <text x="30" y="114" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">found by SIREN, VAT number, name</text>
  <line x1="200" y1="103.0" x2="240" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Blank: the supplier's</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tax code of the line</text>
  <line x1="200" y1="217.0" x2="602" y2="205" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Kept with the invoice</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">used again by Send again</text>
  <line x1="200" y1="307.0" x2="240" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Units and accounts</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">of the invoice's company</text>
  <line x1="1000" y1="113.0" x2="960" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A line's own account</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the invoice's</text>
  <line x1="1000" y1="217.0" x2="940" y2="225" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save and send</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or Save only</text>
  <line x1="1000" y1="307.0" x2="940" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
</svg>

On a received invoice, **Platform → Send to the ERP** first opens **what it is posted to**, in a dialog named after the integrations of received invoices:

| Part | What it holds |
|---|---|
| **Supplier (address book)** | The supplier picked on the invoice, else the one whose SIREN, VAT number or name is the seller's — the line below says how it was found, or that several name the seller, or none: then it is picked here. |
| **Business unit** | One of the invoice's company; blank: the supplier's. |
| **Expense account (default)** | The account of a line that has none of its own. |
| **Lines** | Each line with its description, net and VAT, its **Tax code (ERP)** — blank: the supplier's — and its **Account (ERP)** — blank: the invoice's. |

**Save** keeps the posting with the invoice — *Send again* in the log uses it too; **Save and send** sends it at once. A refusal is shown in the dialog, which stays open with what was set.

---

## Ask the assistant \{#assistant\}

Liberty's [assistant](../../liberty/framework/ai-assistant.md) — in the chat and over [MCP](../../liberty/framework/mcp.md) — has two ERP tools:

- **`nomaubl_erp_status`** reads one invoice and the ERP: issued or received, each active integration and where the invoice stands — *already integrated* (the ERP's document), *ready*, or *refused* before the ERP and why —, what it would be posted with, and its latest sends. It sends nothing.
- **`nomaubl_erp_send`** sends it, as *Send to the ERP* does: it proposes a card saying what each integration will do, and nothing goes until the user applies it — offered when the assistant's write tools are on.

Three guides lead the assistant step by step: *An invoice and the ERP: sent, refused, sent again*, *Enter a supplier invoice by hand and send it to the ERP*, and *The address book: customers and suppliers*.

---

## Access

**Setup → Integrations → ERP integrations** belongs to the *E-invoicing administrator* role. The operator sends invoices to the ERP — from the editor, an invoice's page, *Send again* and the assistant —; the reader and the operator read the **Integration log** — see [Roles](./setup.md#roles). The tables behind them are created by **Create nomaubl's tables** — see [Invoicing tables](./setup.md#invoicing-tables).

---

## Tips & best practices

- **Leave test mode on until the log reads right.** A test runs every check on real invoices and sends nothing; switch it off, then switch the integration on.
- **Set the reference data first.** Most refusals come from the address book — a customer missing, a tax explanation blank —, the business units or the accounts: sync them from JD Edwards before the first send.
- **Correct, then send again.** A refusal says what to fix and where; the invoice stays saved and goes once corrected — never twice.
- **Use Insert a value.** The picker names every value of the invoice in words: no name to remember, no typing mistake in the braces.
