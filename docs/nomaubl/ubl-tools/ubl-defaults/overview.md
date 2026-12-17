---
title: Overview
description: "How NomaUBL's UBL Defaults work — a base defaults file (ubl-defaults.xsl) plus optional per-template override layers, resolved field group by field group at generation time."
keywords: [NomaUBL, UBL, defaults, override, ubl-defaults, XSL, EN 16931, JD Edwards, SAP, NetSuite, custom ERP, payment, VAT, scheme IDs, suppliers, notes]
---

# UBL defaults — Overview

The **UBL defaults** page is NomaUBL's *default-and-override* system for UBL document generation. It separates concerns:

- A **base defaults file** (`ubl-defaults.xsl`) holds the values that apply to every generated UBL document — UBL version, scheme IDs, payment code mapping, VAT categories, supplier directory, French legal notes, and so on.
- An optional **override layer** lets a specific transform (e.g. `invoices.xsl`, `credit_notes.xsl`) deviate from the defaults — field group by field group — without duplicating the entire configuration.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. The defaults file is part of NomaUBL's shared XSL and applies to every transform produced via the [XSL editor](../xsl-editor.md).

Access: **Setup → Documents → UBL defaults**.

---

## At a glance

<svg viewBox="0 0 1200 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ubldl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ubldl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ubldl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ubldl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="446" rx="14" fill="url(#ubldl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">UBL defaults</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The values every UBL transform falls back on, and a document's own values.</text>
  <rect x="916" y="34" width="44" height="22" rx="5" fill="url(#ubldl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="938.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="847" y="34" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="877.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <text x="240" y="101" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Editing</text>
  <rect x="294" y="88" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304" y="102.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">invoices.xsl  ▾</text>
  <text x="506" y="101" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">its own values for the sections it overrides; the others follow the shared defaults</text>
  <rect x="240" y="122" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="137" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Header</text>
  <text x="250" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2.1 · FR · dd/MM/yyyy</text>
  <rect x="240" y="164" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="179" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Scheme IDs</text>
  <text x="250" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">0002 · 0009 · 0225</text>
  <rect x="240" y="206" width="200" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="250" y="221" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice type</text>
  <text x="250" y="234" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">386 · 2 rule(s)</text>
  <rect x="366" y="216" width="62" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="397.0" y="227.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">overridden</text>
  <rect x="240" y="248" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="263" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Profile ID</text>
  <text x="250" y="276" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">M1 · 0 rule(s)</text>
  <rect x="240" y="290" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#f87171" strokeWidth="1.1"/>
  <text x="250" y="305" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="250" y="318" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">30 · 4 mapping(s)</text>
  <rect x="240" y="332" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="347" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Units</text>
  <text x="250" y="360" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">C62 · 0 mapping(s)</text>
  <rect x="240" y="374" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="389" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">… VAT, Suppliers, Notes</text>
  <text x="250" y="402" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">13 sections</text>
  <rect x="456" y="122" width="504" height="288" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="142" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice type</text>
  <text x="470" y="156" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">BT-3 — the type code, by rules on the source</text>
  <rect x="810" y="132" width="136" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="878.0" y="146.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove the override</text>
  <rect x="470" y="166" width="476" height="24" rx="6" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="480" y="182" fill="#c084fc" fontSize="8.5" fontFamily="system-ui, sans-serif">Overridden for invoices.xsl — the shared values are said beside each field</text>
  <text x="470" y="212" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Default type</text>
  <rect x="576" y="200" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="586" y="214.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">386 – Prepayment invoice  ▾</text>
  <text x="774" y="210" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">shared: 380</text>
  <text x="774" y="221" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">differs from shared</text>
  <rect x="470" y="228" width="476" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="243.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="630" y="243.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">THEN</text>
  <text x="730" y="243.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="470" y="256" width="476" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="271.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">TypeJDE in RM, RX</text>
  <text x="630" y="271.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">381</text>
  <text x="730" y="271.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <rect x="470" y="284" width="476" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="299.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Montant &lt; 0</text>
  <text x="630" y="299.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">381</text>
  <text x="730" y="299.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <rect x="470" y="312" width="476" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="327.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="630" y="327.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">the source's value, else the default</text>
  <text x="730" y="327.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="470" y="344" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="497.5" y="358.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ rule</text>
  <rect x="240" y="422" width="720" height="26" rx="6" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="250" y="439" fill="#f87171" fontSize="9" fontFamily="system-ui, sans-serif">Not saved: 1 problem(s) to correct first — Payment: Mapping 3, give both the code and the value</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shared or a document</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ubl-defaults.xsl, or a mapping</text>
  <line x1="200" y1="105.0" x2="294" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Thirteen sections</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it holds</text>
  <line x1="200" y1="187.0" x2="240" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Marked in red</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a problem NomaUBL would refuse</text>
  <line x1="200" y1="317.0" x2="240" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
  <rect x="1000" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Override or follow</text>
  <text x="1010" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the shared values, per section</text>
  <line x1="1000" y1="149.0" x2="946" y2="144" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shared value beside</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marked when it differs</text>
  <line x1="1000" y1="213.0" x2="876" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
  <rect x="1000" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rules as a decision table</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in order, then otherwise</text>
  <line x1="1000" y1="279.0" x2="756" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
  <rect x="1000" y="418" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="433" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Checked before the save</text>
  <text x="1010" y="446" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing written until fixed</text>
  <line x1="1000" y1="435.0" x2="960" y2="435" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldl-arrow)"/>
</svg>

---

## How values resolve

<svg viewBox="0 0 1000 360" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ubd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="ubd-arrow-purple" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#c084fc"/></marker>
    <linearGradient id="ubd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="ubd-g-purple-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#c084fc" stopOpacity="0.28"/><stop offset="100%" stopColor="#a855f7" stopOpacity="0.1"/></linearGradient>
    <linearGradient id="ubd-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="220" height="60" rx="10" fill="url(#ubd-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Source XML spool</text>
  <text x="150" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">JDE / SAP / NetSuite</text>
  <rect x="40" y="120" width="280" height="80" rx="10" fill="url(#ubd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="180" y="146" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">📋 ubl-defaults.xsl</text>
  <text x="180" y="166" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">base defaults</text>
  <text x="180" y="184" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">every field group</text>
  <rect x="40" y="240" width="280" height="80" rx="10" fill="url(#ubd-g-purple-strong)" stroke="#c084fc" strokeWidth="2"/>
  <text x="180" y="266" fill="#c084fc" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">✏️ Per-template override</text>
  <text x="180" y="286" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">e.g. invoices.xsl, credit_notes.xsl</text>
  <text x="180" y="304" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.75">opt-in per field group</text>
  <path d="M 320 160 L 360 160 L 360 280 L 320 280" stroke="#c084fc" strokeWidth="1.3" strokeDasharray="3 3" fill="none" markerEnd="url(#ubd-arrow-purple)"/>
  <text x="430" y="210" fill="#c084fc" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">inherited</text>
  <rect x="500" y="120" width="240" height="100" rx="10" fill="url(#ubd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="620" y="148" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">⚙️ ubl-template.xsl</text>
  <text x="620" y="170" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">structural plumbing</text>
  <text x="620" y="188" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">EN 16931 ordering</text>
  <text x="620" y="204" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">+ namespaces</text>
  <line x1="260" y1="50" x2="500" y2="140" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#ubd-arrow)"/>
  <line x1="320" y1="160" x2="500" y2="160" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#ubd-arrow)"/>
  <line x1="320" y1="280" x2="500" y2="190" stroke="#c084fc" strokeWidth="1.4" markerEnd="url(#ubd-arrow-purple)"/>
  <rect x="800" y="130" width="170" height="80" rx="10" fill="url(#ubd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="885" y="160" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 UBL 2.1</text>
  <text x="885" y="180" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">EN 16931 / Factur-X</text>
  <text x="885" y="195" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">extended-ctc-fr</text>
  <line x1="740" y1="170" x2="800" y2="170" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ubd-arrow)"/>
</svg>

For each field group (header, payment codes, VAT categories, suppliers, notes, etc.):

- If the per-template **override is disabled**, the value from `ubl-defaults.xsl` is used.
- If the per-template **override is enabled**, the override value is used and the defaults value is ignored for that group.

Override is **all-or-nothing per field group**: a section is either fully inherited or fully overridden. There is no partial override inside a section.

---

## Page modes

**Editing**, at the top of the page, switches the editor between two modes:

| Selection | Mode | What gets edited |
|---|---|---|
| **Shared defaults — ubl-defaults.xsl** | **Defaults mode** | `ubl-defaults.xsl` itself — *the values every document falls back on*. Changes here propagate to every transform that does not override the section. |
| Any other `.xsl` file | **Document mode** | The document's own values for the sections it overrides; the others follow the shared defaults. |

In document mode, every section says where its values come from:

| State | Meaning | Action |
|---|---|---|
| **Follows the shared defaults** | The section is inherited from `ubl-defaults.xsl`; its fields show the shared values, greyed. | **Override for this file** — copies the shared values into the document file as a starting point. |
| **Overridden for** *file* | The section has its own values in the document file; edits are written there. The shared value is said beside each field (*shared: …*), marked when it differs. | **Remove the override** — deletes the override block; the document falls back to the shared defaults. |

Removing an override deletes the override block entirely — there is no "disable while keeping the values" mode. A few settings are *set in the shared defaults only: a document cannot change it*.

---

## What each section covers

Every section holds one independently-overridable field group. The thirteen sections are listed on the left, each with what it holds — the defaults it sets and how many rules, mappings, companies or notes it has (e.g. *Payment* · `30 · 4 mapping(s)`); a section a document overrides is tagged *overridden*. The picked section shows beside the list: one field per row, the mappings as tables, the rules as a decision table in their order with what applies *otherwise*, the seller companies as cards to order (the first gives every value another lacks), the legal notes general or a company's own. The pages that follow document each section in detail:

| Section | UBL area | What is configured |
|---|---|---|
| [**Header**](./ubl-header-defaults.md) | Document header | UBL version, BT-24 customization ID, default country, date input format. |
| [**Scheme IDs**](./scheme-ids.md) | Identifier schemes | SIREN / SIRET / GLN / endpoint / delivery scheme IDs; BT-49, the buyer's electronic address. |
| [**Invoice type**](./invoice-type.md) | BT-3 | Default invoice type code + rule-based selection. |
| [**Profile ID**](./business-process-type.md) | BT-23 | Default business process (goods / services / mixed nature + lifecycle stage) + rule-based selection. |
| [**Payment**](./payment-code-mapping.md) | BT-81 | Default payment means + source → UBL code mapping. |
| [**Units**](./unit-of-measure-mapping.md) | BT-130 | Default unit + source → UN/ECE Recommendation 20 code mapping. |
| [**Currency**](./currency-code-mapping.md) | BT-5 | Default currency + source → ISO 4217 code mapping. |
| [**Document type**](./document-type-bar-routing.md) | BG-25 | Routing code mapping: B2B, B2G (Chorus Pro), B2C… |
| [**VAT**](./vat-categories.md) | BT-118 / BT-151 / BT-152 / BT-121 | Default VAT category, zero rate, category code and `VATEX-*` exemption mappings. |
| [**Allowances / charges**](./allowances-charges.md) | BG-20 / 21 / 27 / 28 | Fallback reason codes per direction, and the lines carried as a document charge or allowance. |
| [**Item line**](./country-classification.md) | BT-158 / BT-159 | Source-side format for the line-level country of origin (ISO code, French label, English label) plus the fallback classification code, scheme listID and version when the per-line path is empty. |
| [**Suppliers**](./suppliers-companies.md) | BG-4 | Seller company directory — the first gives every value another lacks. |
| [**Notes**](./french-legal-notes.md) | BT-22 | French legal notes, general or a company's own (payment delay, recovery fee, general terms…). |

---

## Save behaviour

**Save**, in the page header, writes the file matching the current mode — `ubl-defaults.xsl` in defaults mode, the document's `.xsl` in document mode (only the override layer is rewritten; the rest of the file is left untouched). **Discard** drops the changes; a file *changed, not saved* is marked, and opening another file or leaving the page asks first.

Before anything is written, the page lists what NomaUBL would drop or refuse — *Not saved: n problem(s) to correct first* — in the sections marked in red:

- a mapping with a code but no value, or the reverse; a code listed twice (the second line is never used);
- a rule without its result, or with a condition without a field;
- a company without a code or a name, a company code used twice, a SIREN that is not 9 digits, a SIRET that is not 14 digits or does not start with the SIREN, an IBAN whose check digits are wrong, a default company missing from the list, an overridden *Suppliers* section without any company;
- a note without its type, or two notes of the same type;
- a rate that is not a number; a BT-49 line without its transaction type or its scheme.

The text written is then read back before it is sent: when NomaUBL would not read back what it writes for a section, or the stylesheet would not be well-formed XML, nothing is written. Any character can be typed in a value — `&`, `<`, quotes, apostrophes — and is read back as typed. Once saved, the page says so — *NomaUBL keeps the previous text in its versions* (see [File versions](../../management/file-versions.md)).

There is no auto-save.

---

## Access

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the page; *Reader, every application* opens it and changes nothing. NomaUBL applies its own rights too, each call being made as the signed-in user.

---

## Tips & best practices

- **Edit the defaults first, document overrides only when needed.** Most installations only require the defaults file. Document overrides are reserved for genuinely deviating cases — a template that uses a different default invoice type, a directory of alternate suppliers, etc.
- **An override is all-or-nothing per section.** **Override for this file** brings the entire field group into the document file. Plan accordingly: if only one row of a mapping needs to change, the whole mapping has to be carried along.
- **Reference lists drive the dropdowns.** Many sections (payment, units, countries, currencies, scheme IDs, invoice types, profile IDs, VAT categories) read their option lists from reference lists configured in **Setup → Administration → Settings → Reference data** (see [Reference lists](../../configuration/reference-lists.md)). Add a code there if it is missing in a dropdown.
- **The defaults file is shared across every transform.** Any change there is read by every `.xsl` that does not override the touched field group — including hand-written transforms outside the XSL editor.
- **Document files are listed automatically.** Every `.xsl` file in the configured XSL directory (`e-invoicing.ublXslt`) appears in **Editing**, except `ubl-common.xsl` and `ubl-template.xsl` — they hold core plumbing and are not meant to be edited as overrides.
