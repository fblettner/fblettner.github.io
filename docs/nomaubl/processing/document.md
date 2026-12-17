---
title: Process
description: "NomaUBL Process: run a file, or a connector call, through a document template — XML spool (XSL → UBL), text PDF, already-formed UBL 2.1 or connector —, in stages (Template, File, Options, Result), with the server files kept to NomaUBL's own folders."
keywords: [NomaUBL, processing, document, XML, UBL, source, idPattern, cbc:ID, AUTO, SINGLE, BURST, validate-only, send to PA, JD Edwards, SAP, NetSuite, custom ERP]
---

# Process

The **Process** page is the single processing entry point of NomaUBL. It runs one document against a source file — or a connector call — and:

1. resolves the template's `source` property (`XML` or `UBL`);
2. dispatches to the matching pipeline — XSL transform for XML spools, direct validation for already-formed UBL invoices;
3. validates against XSD + Schematron, persists to the database, and (depending on the *Send to PA* option) submits to the Plateforme Agréée or stops at a local-only status.

Access: **Processing → Process**. The work follows in stages — **Template**, **File** (or **Parameters** of a connector's call), **Options**, **Result** —, each saying what it holds; the options follow the template picked. One page, one REST route (`POST /api/process`), one CLI command (`-process`).

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP.

---

## Picking the source

The first decision a document makes is its **Source**. It is set on the **[Document editor](../management/documents.md#source) → Source step → Source** field and read here:

| Source | When to pick it | What runs |
|---|---|---|
| **XML** | XML spool from any ERP needing transformation to UBL. JDE BIP output, SAP IDoc-derived XML, NetSuite saved-search XML, custom ERP exports. | XSL transform → UBL 2.1 → XSD + Schematron → DB → optional PA submit. The page offers the *Mode* (AUTO / SINGLE / BURST / UBL) and *Send to the platform*. |
| **UBL** | The file is already a UBL 2.1 invoice (your ERP emits UBL natively, or the file came from an upstream PA in UBL form). | Parse the invoice, extract `(doc, dct, kco)` from `cbc:ID`, validate, persist, optionally submit. The page offers *Validate only* and *Send to the platform*. |
| **PDF** | A text PDF from any system, with no XML or UBL export available. | The PDF is converted into a flat XML with the template's [PDF extraction](../management/documents.md#pdf-extraction) settings, then follows the XML pipeline. The page offers the same *Mode* and *Send to the platform* as XML; the file is a `.pdf`. On an **XML**-source document, a JD Edwards tagged PDF is accepted too: it is converted with the document's *JDE invoice key* and the manifest of its [watched folder](../management/watched-folders.md) — see [PDF to XML](./pdf-to-xml.md#jde-pdf). |

Each template is shown with its source (*XML*, *PDF*, *UBL*); once it is picked, the other stages follow it. A **connector** template replaces the file with the **Parameters** of its call.

---

## At a glance

<svg viewBox="0 0 1200 372" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="procl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="procl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="procl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="procl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="342" rx="14" fill="url(#procl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Process</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">A file or a connector call through a template</text>
  <rect x="240" y="84" width="150" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="270" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TEMPLATE</text>
  <text x="250" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <line x1="390" y1="111" x2="398" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#procl-flow)"/>
  <rect x="398" y="84" width="150" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="414" cy="101" r="7" fill="none" stroke="#c084fc" strokeWidth="1.4"/>
  <text x="428" y="105" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FILE</text>
  <text x="408" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00123.xml</text>
  <line x1="548" y1="111" x2="556" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#procl-flow)"/>
  <rect x="556" y="84" width="150" height="54" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="572" cy="101" r="7" fill="none" stroke="#4ade80" strokeWidth="1.4"/>
  <text x="586" y="105" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="566" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO · send: as set</text>
  <text x="566" y="133" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Replace existing</text>
  <line x1="706" y1="111" x2="714" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#procl-flow)"/>
  <rect x="714" y="84" width="150" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="730" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="744" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="724" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">not run yet</text>
  <rect x="894" y="98" width="66" height="22" rx="5" fill="url(#procl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="927.0" y="112.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Process</text>
  <rect x="240" y="152" width="720" height="190" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="172" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="254" y="202" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Mode</text>
  <rect x="420" y="190" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="204.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">AUTO  ▾</text>
  <text x="254" y="236" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Send to the platform</text>
  <rect x="420" y="224" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="238.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">as set  ▾</text>
  <rect x="420" y="261" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M422.5,266.5 L424.8,268.8 L428.8,264" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="437" y="270" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Replace existing</text>
  <rect x="420" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="437" y="292" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Repair</text>
  <rect x="420" y="305" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="437" y="314" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Timings</text>
  <rect x="670" y="180" width="270" height="140" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="684" y="200" fill="#c084fc" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">File</text>
  <text x="684" y="222" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">▢ A file from this computer</text>
  <text x="684" y="250" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">▣ A file on NomaUBL's server</text>
  <rect x="684" y="260" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="694" y="274.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">invoices/FA-2026-00123.xml</text>
  <rect x="864" y="260" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="897.0" y="274.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Browse</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The stages</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it holds</text>
  <line x1="200" y1="101.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#procl-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mode and platform send</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">as set, or forced</text>
  <line x1="200" y1="213.0" x2="420" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#procl-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Replace, repair, timings</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Validate only on a UBL template</text>
  <line x1="200" y1="297.0" x2="420" y2="278" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#procl-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Process</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asked first; NomaUBL answers</text>
  <line x1="1000" y1="101.0" x2="960" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#procl-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">This computer or the server</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's own folders only</text>
  <line x1="1000" y1="247.0" x2="930" y2="271" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#procl-arrow)"/>
</svg>

---

## Pipeline at a glance

<svg viewBox="0 0 1000 540" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="pd-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="pd-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="pd-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="380" y="20" width="240" height="56" rx="10" fill="url(#pd-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Source file</text>
  <text x="500" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">picked or uploaded</text>
  <rect x="400" y="100" width="200" height="50" rx="10" fill="url(#pd-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="124" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ template.source</text>
  <text x="500" y="140" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">decision</text>
  <line x1="500" y1="76" x2="500" y2="100" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#pd-arrow)"/>
  <rect x="60" y="200" width="280" height="60" rx="10" fill="url(#pd-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="200" y="226" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ XML pipeline</text>
  <text x="200" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">XSL → UBL · AUTO / SINGLE / BURST / UBL</text>
  <rect x="660" y="200" width="280" height="60" rx="10" fill="url(#pd-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="800" y="226" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ UBL pipeline</text>
  <text x="800" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">parse cbc:ID · validate · persist</text>
  <path d="M 400 130 L 200 130 L 200 200" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="270" y="122" fontSize="10" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">XML</text>
  <path d="M 600 130 L 800 130 L 800 200" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="730" y="122" fontSize="10" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">UBL</text>
  <rect x="380" y="300" width="240" height="56" rx="10" fill="url(#pd-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="500" y="324" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">✅ Validate</text>
  <text x="500" y="340" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">XSD + Schematron</text>
  <line x1="200" y1="260" x2="380" y2="305" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#pd-arrow)"/>
  <line x1="800" y1="260" x2="620" y2="305" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#pd-arrow)"/>
  <rect x="380" y="380" width="240" height="50" rx="10" fill="url(#pd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="500" y="402" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">💾 DB persist</text>
  <text x="500" y="420" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564231 + UHTMPL = template</text>
  <line x1="500" y1="356" x2="500" y2="380" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#pd-arrow)"/>
  <rect x="160" y="460" width="240" height="60" rx="10" fill="url(#pd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="280" y="484" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📡 Plateforme Agréée</text>
  <text x="280" y="502" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">Use settings · Force send</text>
  <rect x="600" y="460" width="240" height="60" rx="10" fill="url(#pd-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="720" y="484" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🏠 Local 99XX</text>
  <text x="720" y="502" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">Skip sending</text>
  <path d="M 380 410 L 280 410 L 280 460" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="335" y="402" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">send</text>
  <path d="M 620 410 L 720 410 L 720 460" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="675" y="402" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">skip</text>
</svg>

`replaceMode = Y` purges the five UBL tables (`F564231` / `F564233` / `F564234` / `F564235` / `F564236`) for the matching `(doc, dct, kco)` triplet before reprocessing — same semantics on the XML and UBL paths.

---

## The stages \{#stages\}

| Stage | What it holds |
|---|---|
| **Template** | The document template, picked among NomaUBL's (*Filter the templates…*), each shown with its source. |
| **File** | **A file from this computer** (uploaded) or **A file on NomaUBL's server** (**Browse** — see [NomaUBL's server files](#server-files)). XML uploads are copied to the template's working directory; UBL uploads land in `<dirInput>/ubl/`. |
| **Parameters** | For a connector template, instead of the file: the parameters of its source call. |
| **Options** | **Mode** — `AUTO` (default), `SINGLE`, `BURST` or `UBL`, see [Modes (XML source)](#modes-xml-source); not offered for a UBL or connector template. **Send to the platform** — *as set* (default), *yes* (every document of the run is sent as if its document type said so) or *no*. **Validate only** — UBL template only, see [Modes (UBL source)](#modes-ubl-source). **Replace existing** — purges the five UBL tables for the same `(doc, dct, kco)` and re-imports cleanly; unticked, existing rows are kept. **Repair** — not on a UBL template, see [Repair](#repair). **Timings** — the duration of each step in the log. |
| **Result** | *Processed without error* or *Processed with errors*, the status reached and NomaUBL's log lines (*n log line(s)*). |

**Process** asks first (*Process … through …?*, or *Call … and process its answer through …?* for a connector), then waits: *Processing — NomaUBL answers when it is done…*.

---

## Modes (XML source)

| Mode | Output | Typical use |
|---|---|---|
| **AUTO** | PDF or UBL | Resolves the per-document mode from *UBL Defaults → Document Type / BAR Routing*. Recommended default in production — handy when a single XML spool mixes invoices (resolved to `UBL`) and non-invoice documents (resolved to `SINGLE` / `BURST`). |
| **SINGLE** | PDF | Renders the entire XML spool as a **single PDF**. Useful for non-invoice documents that need PDF formatting only. |
| **BURST** | PDF + XML index | Bursts the source spool on a key (typical of multi-document spools), produces **one PDF per key value** and an **XML index file** describing the resulting set. The index is consumed by downstream applications that need to dispatch each output independently. |
| **UBL** | UBL 2.1 + PDF | Runs the document XSL to UBL 2.1, validates, persists, and (per *Send to PA*) submits. Recommended explicit setting once *AUTO*'s routing has been validated for a template. |

`AUTO` is *not* its own pipeline — it dispatches each document of the source XML to `SINGLE`, `BURST` or `UBL` according to *Document Types*. Only the `UBL` branch chains validation, persistence and PA submission; `SINGLE` / `BURST` produce PDF output and stop there.

---

## Modes (UBL source)

| Mode | What runs |
|---|---|
| *Validate only* unticked *(default)* | Parse the UBL invoice, extract `(doc, dct, kco)` from `cbc:ID` (regex on the template), validate XSD + Schematron, persist to `F564231` / `F564233` / `F564234` / `F564235` / `F564236`, write the lifecycle event. *Send to PA* applies. |
| *Validate only* ticked | Run XSD + Schematron only. No DB write, no PA submission. The result shows every error with severity / source / rule / message — same columns as the [Integration Errors](../application/diagnostics/integration-errors.md) page. Use it as a quick check before committing the file to the database; [Validate only](../ubl-tools/validate.md) does the same for any file, invoice by invoice. |

**No filename convention.** UBL processing derives `(doc, dct, kco)` from the invoice's `cbc:ID` via the template's `idPattern` regex — filenames can be anything.

---

## Repair \{#repair\}

**Repair** rebuilds the invoice tables — header, lines, VAT summary and validation rows — of a document that lost them while its **archived source** and its **status history** survived (the trace of a replace interrupted midway). The document is regenerated from its source with the chosen template, exactly like a normal run, with four differences:

- the archive row is left untouched — PA transaction id, send flag and source;
- the status history is neither purged nor extended, and no notification rule fires, since the invoice does not change state;
- the rebuilt header takes the status, reason and action of the **latest history event that is a real state** — the reprocess marker `9912` is looked past, so a reprinted `200` `NON_TRANSMISE` comes back as such;
- nothing is sent to the PA, whatever *Send to PA* says.

A document with no history at all is processed normally. The same repair is available on the command line with `-process … --repair`.

---

## NomaUBL's server files \{#server-files\}

What the processing pages read or write on NomaUBL's servers stays in **NomaUBL's own folders**, for every user — a superuser too: the rule protects the servers.

- The server browser — on the **Processing** and **Extraction** pages and in [PDF to XML](./pdf-to-xml.md) — and a sample read from the server in the [XSL editor](../ubl-tools/xsl-editor.md#sample) or the [Document editor](../management/documents.md#sample) see only the folders of NomaUBL's environment: its own folder and every folder its settings name, placeholders resolved as NomaUBL resolves them (`%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%`). Never the folder above the environment, nor the other environments'.
- What a download or an extraction writes goes to one of NomaUBL's **input folders** — the global one, or a document's own. Without an input folder in NomaUBL's settings, the page says so.
- The **JD Edwards server** pages, over SFTP, read only the folder the SFTP connection of NomaUBL's settings names; a relative path is read inside it.

A path outside these folders — or holding `..` — is refused with its reason: *outside the folders of NomaUBL's environment*.

---

## REST API

```http
POST /api/process
Content-Type: application/json

{
  "template":     "invoices",
  "file":         "/path/to/file.xml",
  "mode":         "AUTO",            // XML source
  "validateOnly": false,             // UBL source
  "sendToPA":     "",                // UBL: "" | "Y" | "N"
  "noSend":       false,             // XML: skip submit
  "replaceMode":  false,             // both: purge before re-insert
  "repairMode":   false              // both: rebuild around the surviving archive + history
}
```

The response is streamed as a series of log events plus a final outcome marker — same shape on both pipelines, so a single client integration covers them.

---

## CLI

```bash
nomaubl.sh process <config.json> <template> <fileOrDir> [type] [flags]
```

The CLI reads the template's `source` from `config-documents.json` and dispatches to the matching pipeline. See [Command Line](../management/command-line.md) for the full flag set.

---

## Access \{#access\}

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the Processing pages; NomaUBL applies its own rights too (the **Process Document** page of its [Roles](../configuration/security/roles.md)), each call being made as the signed-in user.

---

## Tips & best practices

- **Pick the right source on the template, not at run time.** `Source` lives on the document — the *Process* page just reads it. Setting it once in the [Document editor](../management/documents.md) keeps every entry point (this page, *Fetch Input*, the CLI, the scheduler) consistent.
- **Use *Validate only* before persisting.** When importing UBL files from a new upstream system, run *Validate only* first to surface XSD / Schematron failures without polluting the database.
- **`AUTO` for production, explicit for debugging.** Production templates usually want `AUTO` so the document-types table drives the per-row dispatch. When debugging a single template, switch to the explicit `UBL` mode so the trace is unambiguous.
- **Replace existing purges five tables.** Header (`F564231`), lines (`F564233`), VAT (`F564234`), lifecycle (`F564235`) and validation errors (`F564236`) — the previous run's lifecycle and errors won't bleed into the new run.
- **A rerun never sends an invoice twice.** An invoice the platform has processed, or one sent and still awaiting it (`9903`, `9906`), is skipped whatever **Replace existing** says; one that never reached the platform is processed again. See [A new run of the source](../application/invoices.md#source-rerun).
- **For batch unattended runs, prefer [Sync → Fetch Input](../sync/fetch-input.md).** This page is the right tool for ad-hoc one-document or one-spool runs. *Fetch Input* iterates the same pipeline on multiple files at once with the per-template config baked in.
