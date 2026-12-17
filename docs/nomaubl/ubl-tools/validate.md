---
title: Validate only
description: "NomaUBL Validate only: check a UBL, a source XML or a source PDF against the XSD schema and the Schematron business rules — the source read through its document, as a run reads it —, with the findings per invoice and nothing stored."
keywords: [NomaUBL, UBL, validation, XSD, Schematron, EN 16931, BR-FR, business rules, XSL, transform, JD Edwards, SAP, NetSuite, custom ERP]
---

# Validate only

The **Validate only** page runs **XSD schema** and **Schematron business rules** checks on a document. Three kinds are supported:

- **A UBL** — an invoice already in UBL 2.1, checked as it is.
- **A source XML** — read through its document, as a run reads it: transformed to UBL 2.1 by the document's XSL pipeline, then validated.
- **A source PDF** — a text PDF or a JD Edwards PDF, read through its document, then transformed and validated as an XML.

Access: **Processing → Validate only**.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. Validation never writes to the database, never sends to a Plateforme Agréée, and never triggers any other side effect — it is a read-only check.

---

## At a glance

<svg viewBox="0 0 1200 382" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="valol-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="valol-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="valol-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="valol-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="352" rx="14" fill="url(#valol-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Validate only</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">A UBL, a source XML or PDF checked, nothing stored</text>
  <rect x="240" y="84" width="200" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="270" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WHAT</text>
  <text x="250" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">A source XML</text>
  <line x1="440" y1="111" x2="450" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#valol-flow)"/>
  <rect x="452" y="84" width="200" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="468" cy="101" r="7" fill="none" stroke="#c084fc" strokeWidth="1.4"/>
  <text x="482" y="105" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FILE</text>
  <text x="462" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">spool-0412.xml · invoices</text>
  <line x1="652" y1="111" x2="662" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#valol-flow)"/>
  <rect x="664" y="84" width="200" height="54" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="680" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="694" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="674" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">12 invoices · 2 with errors</text>
  <rect x="890" y="98" width="70" height="22" rx="5" fill="url(#valol-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="925.0" y="112.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Validate</text>
  <rect x="240" y="152" width="230" height="200" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="160" width="214" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="174.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Find an invoice…</text>
  <text x="254" y="206" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">All 12</text>
  <rect x="246" y="221" width="218" height="22" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="254" y="235" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">FA-2026-00123</text>
  <rect x="416" y="223" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="436.0" y="234.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 · 1</text>
  <text x="254" y="264" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">FA-2026-00124</text>
  <rect x="416" y="252" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="436.0" y="263.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">valid</text>
  <text x="254" y="293" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">FA-2026-00125</text>
  <rect x="416" y="281" width="40" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="436.0" y="292.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">0 · 3</text>
  <text x="254" y="322" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">The run</text>
  <rect x="434" y="310" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="445.0" y="321.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="482" y="152" width="478" height="200" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="496" y="172" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice FA-2026-00123</text>
  <rect x="894" y="160" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="920.0" y="174.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="846" y="160" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="867.0" y="174.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="496" y="188" width="450" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="506" y="203.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LEVEL</text>
  <text x="572" y="203.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="662" y="203.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="496" y="216" width="450" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="506" y="221.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="526.5" y="232.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">FATAL</text>
  <text x="572" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BR-FR-12</text>
  <text x="662" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">The buyer's electronic address (BT-49) is missing</text>
  <rect x="496" y="246" width="450" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="506" y="251.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="526.5" y="262.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">FATAL</text>
  <text x="572" y="262.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BR-CO-15</text>
  <text x="662" y="262.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Total with VAT ≠ total without VAT + VAT</text>
  <rect x="496" y="276" width="450" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="506" y="281.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="531.5" y="292.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">WARNING</text>
  <text x="572" y="292.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BR-FR-05</text>
  <text x="662" y="292.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Legal note PMD missing</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A UBL, an XML, a PDF</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read through its document</text>
  <line x1="200" y1="101.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valol-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings per invoice</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">counts, or valid</text>
  <line x1="200" y1="213.0" x2="254" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valol-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The run's own lines</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">not linked to an invoice</text>
  <line x1="200" y1="317.0" x2="254" y2="319" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valol-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nothing stored</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Validate runs the check</text>
  <line x1="1000" y1="101.0" x2="960" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valol-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Copy and Export</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the whole file</text>
  <line x1="1000" y1="177.0" x2="946" y2="171" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valol-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The picked invoice</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its findings, by level</text>
  <line x1="1000" y1="277.0" x2="782" y2="254" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valol-arrow)"/>
</svg>

---

## Input Configuration

The page follows three stages — **What**, **File**, **Result** —, then **Validate** runs the check.

| Stage | Description |
|---|---|
| **What** | *A UBL*, *A source XML* or *A source PDF*. |
| **File** | The file — from this computer, or from NomaUBL's server (see [NomaUBL's server files](../processing/document.md#server-files)) — and, for a source XML or PDF, the **document** it is read through: it selects the XSL pipeline and the Schematron packs that apply. A UBL may be checked *Without a template (default rules)*. |
| **Result** | The findings, per invoice — see below. Nothing is stored. |

---

## Validation Results

The result gives the findings **per invoice**: NomaUBL's log is cut by invoice, the invoices are listed with their counts — or *valid* —, the picked one's findings beside, and the run's own lines apart (*The run*, not linked to an invoice). *n invoices · k with errors* sums the file up; *Find an invoice…* narrows the list. **Copy** and **Export** cover the whole file.

Each finding carries:

| Column | Description |
|---|---|
| **Level** | `FATAL`, `ERROR`, `WARNING` or `INFO`. `FATAL` and `ERROR` block submission to the PA; `WARNING` and `INFO` are informational. |
| **Rule** | Rule identifier or XPath that triggered the entry (e.g. `BR-FR-12`, `cbc:CustomizationID`). |
| **Module** | Validation engine that produced the entry — typically `XSD` (schema check) or `Schematron` (business rules). |
| **Message** | Human-readable explanation of the failure or warning. |

XSD failures indicate a structural problem (missing required element, wrong type). Schematron entries map to business rules (EN 16931 core rules, French `BR-FR-*` extensions, etc.); their severity comes from the rule's own `flag` / `role` attribute in the Schematron file.

---

## Validation profile sequence

NomaUBL runs validation in **four layered steps** following the AFNOR **XP Z12-012 V1.4.0** publication (30 June 2026 — the FNFE reference pack, mandatory on issuance from 1 September 2026). The profile is auto-selected from the document's `CustomizationID` — the user picks a template, the engine does the rest.

| Step | Pack | Applied to | Source `.sch` |
|---|---|---|---|
| **1** | **XSD 2.1** | Every UBL document — structural check. | `UBL-2.1.xsd` (W3C XML Schema). |
| **2a** | **EN 16931** | Documents declaring the EN 16931 customization (the European core profile). | `EN16931-UBL-validation.sch`. |
| **2b** | **Extended-CTC-FR** *(alternative to 2a)* | Documents declaring the French Extended CTC profile (most B2B / B2G invoices for the French reform). | `CIUS-FR-validation.sch` + `EXTENDED-CTC-FR-validation.sch`. |
| **3** | **BR-FR-Flux 2** *(always runs)* | Every French-profile document, **including Extended-CTC-FR** — surfaces the reform-specific `BR-FR-*` / `EXT-FR-FE-*` rules the PA enforces server-side. | `BR-FR-Flux-2-UBL.sch`. |
| **4a** | **CPRO-B2B** | French B2B documents — `BR-FR-CPRO` profile. | `BR-FR-CPRO-Schematron-UBL.sch` *(locally authored, precompiled at build)*. |
| **4b** | **NomaUBL house rules** | Every document — a placeholder pack that ships empty today. Kept as a hook for future AIFE-side rules not yet in the public packs. | `BR-NOMAUBL-rules.sch` *(locally authored, precompiled at build)*. |

Step 2 is **exclusive** (one profile per document); Steps 3 and 4 stack on top. A document that fails any rule with `flag="fatal"` blocks submission to the PA; warnings and informational entries are logged but never block the pipeline.

The French profile packs (`CIUS-FR-validation.sch`, `EXTENDED-CTC-FR-validation.sch`) enforce their checks as **FATAL** — blocking submission — from **1 October 2026**. Before that date the same checks surface as warnings, so a document that will be rejected under the reform can be spotted and corrected ahead of the cutover.

### Filtered warnings

Some rules in the public packs report a warning on shapes NomaUBL emits **by design** — surfacing them as-is would train operators to ignore the warning list. The engine drops these entries at collection time and the underlying schematron file is left untouched, so a future FNFE refresh won't reintroduce them.

| Rule | Why it's filtered |
|---|---|
| **`UBL-CR-001`** | *"A UBL invoice should not include extensions."* The `ext:UBLExtensions` block is where the [Custom Extension Fields](./xsl-editor.md#custom-extension-fields) go — data a trading partner needs that has no EN 16931 home. Emitting the extension is the whole point, so the standard warning is filtered out. |

### NomaUBL house rules

The `BR-NOMAUBL-rules.sch` pack carries the rules that no shipped Schematron pack encodes yet, surfaced locally so the failure lands in `F564236` before the PA round-trip. It holds a single rule today:

- **`BR-NOMAUBL-02`** *(warning)* — compares each line's net amount (BT-131) with the AFNOR formula (price ÷ base quantity × quantity, minus line allowances, plus line charges) and warns beyond `0.011`. EN 16931 doesn't check this formula today; the typical case it catches is a net price left in BT-146 with the discount repeated as a line allowance. A warning never blocks the send.

The requirement that a credit note reference a preceding invoice is **not** a house rule — the **standard** Flux 2 pack enforces it through **`BR-FR-CO-05`**. The house rules are relaxed as the upstream AFNOR / FNFE-MPE packs catch up, so the pack stays a ready-made hook for whatever they don't cover yet.

### Customer rules per template

Rules specific to one customer — a mandatory classification, a buyer-reference pattern — don't go into any of the packs above. A document lists its own precompiled stylesheets in **Custom Schematron** (see [Document editor → UBL](../management/documents.md#ubl-settings)); they run **after** the standard packs on that template only, and their findings appear under a short source derived from the file name.

The pack version is exposed at `GET /api/build-info` under `schematron.nomaubl` — the dashboard footer reads it for the per-pack version stamp.

---

## Access

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the Processing pages; NomaUBL applies its own rights too, each call being made as the signed-in user.

---

## Tips & best practices

- **Use A UBL when the document is already UBL** — typically when re-validating an archived document or a file produced by another tool.
- **Use A source XML or A source PDF to validate the upstream payload and the XSL transformation in one pass** — useful when iterating on a new template before going live: the whole file is checked, invoice by invoice.
- **The document is also the rule-set selector.** Different templates may pin different Schematron versions (e.g. EN 16931 vs French `extended-ctc-fr`). Pick the document that matches the regulatory profile to validate against.
- **Validation is read-only.** To actually persist and submit, use [Process](../processing/document.md) for a single document or [Fetch Input](../sync/fetch-input.md) for batch.
