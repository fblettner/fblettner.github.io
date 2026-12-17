---
title: Document editor
description: "NomaUBL Document editor: configure, step by step in run order (Source, Identification, Enrichment, Rules, UBL, Output, Advanced), how each document type is read from an XML spool, a text PDF, a UBL invoice or a SQL / REST connector, given its activity and type, transformed to UBL and rendered as PDF."
keywords: [NomaUBL, documents, XPath, bursting, source, idPattern, cbc:ID, UHTMPL, UBL, XSL, PDF template, activity, type, rules, processing rules, ERP, JD Edwards, SAP, NetSuite, custom ERP, SQL connector, API connector]
---

# Document editor

The **Documents** editor defines how NomaUBL turns a raw **source XML spool**, a **text PDF** or an **already-formed UBL invoice** into the record on which the rest of the platform operates. NomaUBL is **source-agnostic**: the same configuration model works whether the spool comes from **JD Edwards**, SAP, NetSuite, a custom ERP, or any other system that can emit XML, PDF or UBL. (Only the *Extract* and *BIP sync* features are JD Edwards-specific.)

Open it from **Setup → Documents → Document editor**. The page opens on the [documents as a list](#steps); a document is edited through **NomaUBL's steps, in the order of a run**:

1. **Source** — where the data comes from: an XML spool, a text PDF, a UBL 2.1 invoice, or a **SQL or REST connector** that returns the data live without any file.
2. **Identification** — which document it is: activity, type, key, dates, amount, customer.
3. **Enrichment** — data missing from the spool, fetched from a connector.
4. **Rules** — activity and type by rule, and the processing rules (treat as another type, exclude).
5. **UBL** — the XSL chain to UBL 2.1, validation rule set, post-transform.
6. **Output** — attachments, readable PDF and its layout, reprocessing.
7. **Advanced** — threads.

---

## At a glance

<svg viewBox="0 0 1200 392" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nldoc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nldoc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nldoc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nldoc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="342" rx="14" fill="url(#nldoc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Document editor</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How each kind of document is read and turned into a UBL.</text>
  <rect x="849" y="34" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="879.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="916" y="34" width="44" height="22" rx="5" fill="url(#nldoc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="938.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="82" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="97" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Document templates  ›  invoices</text>
  <rect x="794" y="82" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="821.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="855" y="82" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="877.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="905" y="82" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="240" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="134" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="248" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">XML spool</text>
  <rect x="344" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="352" y="134" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="352" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">10 of 12 set</text>
  <rect x="448" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="134" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHMENT</text>
  <text x="456" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2 enrichment ru…</text>
  <rect x="552" y="118" width="98" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="560" y="134" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULES</text>
  <text x="560" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">3 rule(s) · 1 p…</text>
  <rect x="656" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="664" y="134" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="664" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <rect x="760" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="768" y="134" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="768" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">readable PDF</text>
  <rect x="864" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="872" y="134" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADVANCED</text>
  <text x="872" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="240" y="176" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACTIVITY AND TYPE</text>
  <text x="240" y="190" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">set by the first rule that matches; otherwise what Identification reads</text>
  <rect x="240" y="200" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="217.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="400" y="217.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHEN (ALL HOLD)</text>
  <text x="730" y="217.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">THEN</text>
  <rect x="240" y="232" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores credit notes</text>
  <text x="400" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE type in list RM, RC</text>
  <text x="730" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores · credit note</text>
  <rect x="240" y="262" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Central</text>
  <text x="400" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">Company = 00001</text>
  <text x="730" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Central · invoice</text>
  <rect x="240" y="292" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="308.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="400" y="308.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">no rule matches</text>
  <text x="730" y="308.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">what Identification reads</text>
  <rect x="240" y="326" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="340.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a rule</text>
  <rect x="337" y="326" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="390.0" y="340.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Try on a sample</text>
  <rect x="840" y="237" width="98" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="889.0" y="248.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">wins on the sample</text>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Discard / Save</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the page header</text>
  <line x1="200" y1="51.0" x2="850" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Back to the list</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the documents as rows</text>
  <line x1="200" y1="99.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's steps</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it holds</text>
  <line x1="200" y1="167.0" x2="240" y2="139" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="20" y="256" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="271" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Decision table</text>
  <text x="30" y="284" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">first match wins; drag to reorder</text>
  <line x1="200" y1="273.0" x2="250" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Export · Copy · Remove</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a document as .json</text>
  <line x1="1000" y1="99.0" x2="860" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="1000" y="206" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="221" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Try on a sample</text>
  <text x="1010" y="234" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marks the rule that wins</text>
  <line x1="1000" y1="223.0" x2="920" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="1000" y="312" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="327" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Otherwise</text>
  <text x="1010" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the value Identification reads</text>
  <line x1="1000" y1="329.0" x2="780" y2="306" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
</svg>

---

## The list and the steps \{#steps\}

The page opens on the **documents as a list**, one row each:

| Column | What it shows |
|---|---|
| **Document** | Its name and its description. |
| **Reads** | *XML spool*, *Text PDF*, *UBL* or *Connector*. |
| **Direction** | *↑ Issued* or *↓ Received*. |
| **Mapping** | The UBL stylesheet. |
| **Cut by** | The burst key. |
| **Adds** | What the document adds to the UBL: pre-transform, RTF layout, readable PDF, attachment, PDF template, rules, processing, enrichment. |

A few letters find a document, a mapping or a burst key (*Find a document, a mapping, a burst key…*); chips filter on what a document reads and on its direction. **+ New document** and **Import** sit above the list — Import reads a document exported as `.json`, from this page or from NomaUBL, and creates it, or replaces the document of that name once confirmed.

A document opens with a bar — **← Settings** (back to the list), *Document templates › name*, **Export**, **Copy**, **Remove** —, its **Description** (shown under its name in the list, editable at any time) and NomaUBL's **steps as a strip**. Each step says what it holds in a few words; a value still missing is flagged. Steps that do not apply to the document's source are hidden.

| Step | What its card says | Shown for |
|---|---|---|
| **Source** | The source, e.g. *XML spool*. | Every source. |
| **Identification** | How many of the twelve identification fields are set (*10 of 12 set*); flagged when the document number has neither an element nor a value. | Every source. |
| **Enrichment** | The number of enrichment rules. | XML, PDF and connector sources; a UBL source shows it only when rules were set on it. |
| **Rules** | The activity and type rules and the processing rules (*3 rule(s) · 1 processing*). | Every source. |
| **UBL** | The UBL stylesheet. | Every source. |
| **Output** | The first output setting, e.g. the readable PDF. | Every source. |
| **Advanced** | The number of threads, or *—*. | Every source. |

Each form reads top to bottom, one field per row: its label, hint and key on the left, its control on the right, its default under it. A field changed since the last save is marked. **Discard** and **Save** sit in the page header; only the keys that changed are written, whatever step is open. Leaving the page, or opening another document, with unsaved changes asks first.

**Export** downloads the document as saved, as a `.json` file (as NomaUBL exports it): save or discard the changes first. **Copy** creates a copy of the document under a new name.

---

## Load a sample \{#sample\}

A sample — a real spool of the source system — makes every step easier to read: each field says what it reads on it. The *Identification* table, *Try on a sample* in the *Rules* step and the *Dry run* of the *Enrichment* step each take one, from the same four sources (**Load a sample**):

| Source | What is loaded |
|---|---|
| **An XML file of this computer** | Uploaded, read in the browser. |
| **A file on NomaUBL's server** | An XML picked in NomaUBL's own folders (see [NomaUBL's server files](../processing/document.md#server-files)). |
| **A PDF, read with its document's rules** | A text PDF, or a JD Edwards PDF read by NomaUBL's converter with the manifest of the folder the document watches and its invoice key — the XML a run would read. |
| **A connector's answer** | The source call of a connector document, with its parameters: NomaUBL calls the connector as a run would and gives its answer as XML; nothing is processed or stored. |

A document can be set up without a sample, but the sample avoids mistyped element names.

---

## Source \{#source\}

The first step tells NomaUBL **where the data comes from**.

### Source and direction

| Field | Values | Description |
|---|---|---|
| **Source** | `XML` (default) / `UBL` / `Connector` / `PDF` | Picks the input pipeline. **`PDF`** — a text PDF from any system, converted into a flat XML and then processed exactly like an XML spool — see [PDF extraction](#pdf-extraction). **`XML`** — an XML spool from any source system, transformed to UBL 2.1 by the XSL pipeline. **`UBL`** — files that are already UBL 2.1 invoices (your ERP emits UBL natively, or the file came from an upstream system in UBL form); no XSL transform runs. **`Connector`** — no file at all: NomaUBL calls a SQL query or a REST endpoint that returns the document, then runs the same XSL pipeline against the result. |
| **Direction** | `Issued` (default) / `Received` | What side of the transaction this template handles. **`Issued`** — invoices the operator emits to a customer. **`Received`** — invoices the operator gets from a supplier; the row's counterparty is the supplier party, the emit-only seller actions (Resend to PA, Send completed, Credit note…) are hidden in the detail modal, and the Invoices list shows the row under the *Received* filter chip. Set on the `received-ubl` bundled template by default. |

The Source choice changes the fields of this step and of the *Identification* step, and hides the steps that do not apply. The Direction field is independent: any combination of Source × Direction is valid, although *Received* is most often paired with *UBL* (PA-pushed supplier invoices).

:::info[Direction is stored on the row]
The Direction value is written once on the row at insert time (column `UHDRIN` on F564231 — `'1'` for received, `'2'` for issued). Changing the template's *Direction* afterwards does **not** re-classify the rows that already exist — the Invoices list filter, notification rules and e-Reporting envelopes read the frozen value, not the live template setting. Pick the right Direction before processing the first invoice on a new template; flip it later only if you accept that historical rows stay on the previous side.
:::

### Bursting (Document Root) *(when Source = XML or PDF)*

| Field | Description |
|---|---|
| **Burst Key** | XML tag name used to split the spool into individual documents. This element marks the **root of one document** — every occurrence in the spool produces one output document. |
| **JDE invoice key** | XML source only. JD Edwards PDF whose sections differ from the standard invoice print: `section:field` of the invoice number (e.g. `11:3`). Gives one `<Invoice>` per value, with the burst key `Invoice`. Set it from the [PDF to XML](../processing/pdf-to-xml.md) page. |

### PDF extraction *(when Source = PDF)* \{#pdf-extraction\}

With **Source = PDF**, the template takes a **text PDF** from any system — not only JD Edwards — and converts it into a flat XML that the [XSL editor](../ubl-tools/xsl-editor.md) maps like a spool. The conversion rebuilds the page layout and writes what it reads; it knows nothing about invoices. Scanned PDFs (images without text) are refused with an explicit error.

The **PDF extraction** group opens with an **Open in PDF to XML** button: it opens the [PDF to XML](../processing/pdf-to-xml.md) page on this document, where the table, the VAT summary, the invoice number and the company are set by clicking the rows of a sample PDF. The button is available once the document has a name.

<svg viewBox="0 0 1000 230" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pdfx-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
  </defs>
  <rect x="20" y="40" width="190" height="150" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="115" y="70" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Text PDF</text>
  <text x="115" y="94" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">any generator</text>
  <text x="115" y="114" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">invoice, credit note…</text>
  <text x="115" y="150" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">scans refused</text>
  <line x1="212" y1="115" x2="270" y2="115" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#pdfx-arrow)"/>
  <rect x="274" y="20" width="300" height="190" rx="12" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="424" y="46" fill="#4a9eff" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Flat XML</text>
  <text x="294" y="74" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Montant_TTC&gt;1189.55&lt;/Montant_TTC&gt;</text>
  <text x="294" y="94" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;TVA&gt; + &lt;TVA_taux&gt;</text>
  <text x="294" y="114" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Lignes&gt;&lt;Ligne&gt;…</text>
  <text x="294" y="134" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Adresse_1&gt; Nom · Rue · Ville</text>
  <text x="294" y="154" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Textes&gt;&lt;Texte&gt;…</text>
  <text x="294" y="174" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;FichierPDF&gt;</text>
  <text x="294" y="196" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">+ regex fields of the template</text>
  <line x1="576" y1="115" x2="634" y2="115" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#pdfx-arrow)"/>
  <rect x="638" y="60" width="150" height="110" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="713" y="98" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">XSL</text>
  <text x="713" y="122" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">mapping like a spool</text>
  <line x1="790" y1="115" x2="830" y2="115" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#pdfx-arrow)"/>
  <rect x="834" y="60" width="146" height="110" rx="12" fill="rgba(50,215,75,0.06)" stroke="rgba(50,215,75,0.45)" strokeWidth="1.2"/>
  <text x="907" y="98" fill="#4ade80" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL 2.1</text>
  <text x="907" y="122" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">validate · store · send</text>
</svg>

#### What the XML holds

| What the PDF holds | What the XML gets |
|---|---|
| A row read as *Label : value* (or label and value in two columns) | One element named after the label — `Montant TTC 1 189,55 €` → `<Montant_TTC>1189.55</Montant_TTC>`. Amounts and percents use a dot decimal, `dd/MM/yyyy` dates become ISO, identifiers printed with spaces (VAT number, SIREN, postal code) are compacted. |
| A rate inside a label (`TVA 20,00%`) | A sibling element, so the name stays stable: `<TVA>198.26</TVA><TVA_taux>20.00</TVA_taux>`. |
| A value made of segments separated by ` / `, some carrying their own label (`VIREMENT / IBAN : FR76 … / BIC : CCBPFRPPBDX / Titulaire : ACME SA`) | The unlabelled part stays in the element and each labelled segment becomes a sibling — `Paiement`, `Paiement_IBAN`, `Paiement_BIC`, `Paiement_Titulaire` — each mappable on its own; grouping spaces inside the IBAN are removed. |
| A period (`01/09/2026 – 30/09/2026`) | Its two bounds as `<…_debut>` and `<…_fin>`, each mappable to its own UBL field. |
| A label printed with its business-term code (`Date d'échéance (BT-9)`) | One element named after the label, the code removed; the next cell is its value even when it is text, and a trailing code in parentheses (`Facture (380)`) also gives `<…_code>` — see [Invoices printed with their business-term codes](../processing/pdf-to-xml.md#business-term-codes). |
| The table between the start and end anchors | `<Lignes>/<Ligne>`, columns named after the header row (inferred from the first row when the header is a single cell); wrapped labels are merged, a ruled line closes the table. A table going on over a page break leaves out the page footer and the next page header — see [Line tables](../processing/pdf-to-xml.md#line-tables). |
| The party boxes | `<Adresse_N>` blocks — `Titre` (a heading such as *Vendeur* or *Client*), `Nom`, `Rue` lines, `Code_postal`, `Ville`, `Pays` (also read from `CITY, FR`), plus the labelled lines printed in the box (supplier code, SIRET, VAT, phone, e-mail). |
| Every printed row | `<Textes>/<Texte n="…" page="…">`, cells separated by ` \| `, so anything the rules above missed stays reachable by XPath. |
| The file itself | `<FichierPDF>` with its path — use `{FichierPDF}` as an [additional attachment](#additional-attachments) to embed the original PDF in the UBL. |

#### PDF extraction fields

The **PDF extraction** group sets the conversion:

| Field | Description |
|---|---|
| **Table start** | Regex matched on a row: that row's cells name the table columns (e.g. `PRESTATION \| Qté \| P.U. HT \| Montant HT`). |
| **Header rows** | Number of rows of a table header printed on several rows, the *Table start* row being the first (default `1`). The header is merged per column and cells stacked on a line are placed in their own column. With more than one row, the table stops at the first end anchor. |
| **Table end** | Regex matched on the first row after the table — the row itself is not part of it. |
| **Rows ignored** | Regex matched on the rows inside the table that are not lines, such as the subtotal closing a section (e.g. `^Sous total`): the table goes on after them, and their labelled values stay fields of the document. Case is ignored. With it, **Table end** is the row after the last section. Empty = no row ignored. |
| **Invoice split** | Regex whose first group is the invoice number, for a PDF holding several invoices (e.g. `N° de facture :\s*(\S+)`): one `<Document>` per number, each with its own pages. Empty = one invoice per PDF. |
| **VAT table start** | Regex on the header row of the VAT summary: its rows become `<Recap_TVA>/<Ligne_TVA>`, one per rate. Empty = no VAT summary read. |
| **VAT columns** | Header cells kept from the left, when another block is printed beside the summary. Empty = all. |
| **VAT table end** | Regex on the first row after the rates; empty = the first row without a value. |
| **Layout match** | Optional regex the page text must contain; a file that does not match is refused — useful when a folder mixes several layouts. |
| **Page match** | Optional regex: only the pages whose text matches are converted — a print holding a statement and the invoice keeps the invoice pages only. |
| **Field 1** … **Field 5** | `Name\|regex` run on the page text; the first group (else the whole match) becomes `<Name>`. Add `=>text` to rewrite the match, `$1` allowed — `Type_JDE\|^FACTURE=>F9`. Two fields may share a name when only one of them can match. |

The table, VAT summary, invoice number and company settings are easiest to set on the [PDF to XML](../processing/pdf-to-xml.md) page, by clicking the rows of a sample PDF.

#### A converted sample

```xml
<Document fichier="invoice-2026-0412.pdf" pages="1">
  <Numero>F2026-0412</Numero>
  <Date_document>2026-10-05</Date_document>
  <Période>01/09/2026 – 30/09/2026</Période>
  <Période_debut>2026-09-01</Période_debut>
  <Période_fin>2026-09-30</Période_fin>
  <TVA>198.26</TVA>
  <TVA_taux>20.00</TVA_taux>
  <Montant_TTC>1189.55</Montant_TTC>
  <Adresse_1>
    <Nom>ACME SERVICES</Nom>
    <Rue>12 rue des Lilas</Rue>
    <Code_postal>75011</Code_postal>
    <Ville>PARIS</Ville>
    <SIRET>80320631700015</SIRET>
  </Adresse_1>
  <Lignes>
    <Ligne><PRESTATION>Maintenance</PRESTATION><Qté>1</Qté><P_U_HT>991.29</P_U_HT><Montant_HT>991.29</Montant_HT></Ligne>
  </Lignes>
  <Textes>
    <Texte n="1" page="1">FACTURE | N° : F2026-0412</Texte>
  </Textes>
  <FichierPDF>/data/input/invoices/invoice-2026-0412.pdf</FichierPDF>
</Document>
```

The document editor and the XSL editor both **load a sample straight from a PDF** — the PDF is converted server-side with the template's saved settings (save the template first after changing the anchors). The [Process Document](../processing/document.md) page, the [watched folders](./watched-folders.md) and the command line process PDF-source templates like XML ones; `-pdf2xml <in.pdf> <out.xml> --text` converts a single file on its own (see [Command line](./command-line.md)).

### Connector source *(when Source = Connector)*

When *Source* is `Connector`, NomaUBL fetches the document data live from a [SQL connector](../configuration/sql-connectors.md) or an [API connector](../configuration/api-connectors.md) instead of reading a file. The same XSLT pipeline then turns the result into UBL — no spool, no file watcher, no transient directory.

Two patterns are supported:

| Mode | When to use it |
|---|---|
| **Single call** | One query / endpoint returns the header **and** the nested line array in one shot. Best when the source can join the header with its lines server-side (typical for a SQL view or a REST endpoint built for invoicing). |
| **Two calls** | One call returns the header, a second one returns the lines. Useful when the line endpoint accepts the header keys as parameters (`{customer}`, `{docNumber}`…) — line parameters can reuse any value returned by the header call via `{header.field}` placeholders. |

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '12px', margin: '20px 0'}}>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.05)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '6px'}}>Header source</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.55'}}>Pick a SQL or API connector, then its query or endpoint. Optional parameters become the form fields shown on <em>Process Document</em>.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(34,197,94,0.35)', background: 'rgba(34,197,94,0.05)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#22c55e', fontWeight: 700, marginBottom: '6px'}}>Lines source <em>(optional)</em></div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.55'}}>Leave empty for single-call mode. Otherwise pick a second connector — its parameters can read every value the header call returned, including the keys themselves.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(192,132,252,0.35)', background: 'rgba(192,132,252,0.05)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#c084fc', fontWeight: 700, marginBottom: '6px'}}>Output shape</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.55'}}>The connector response is materialised as an XML document with the same shape an XML spool would have, so the existing XSLT chain runs without change. Every XPath you already use still applies.</div>
  </div>
</div>

For a connector source, the *Identification* step reads the connector's XML: a field of the header call (e.g. `DocNumber`), or a path for a nested one (`Header/customer/id`) — see [Document Identification](#document-identification). Load *A connector's answer* as the sample — here or in the [XSL editor](../ubl-tools/xsl-editor.md#sample) — to pick the paths on a real response.

Running a connector-sourced document is described on [Processing → Process](../processing/document.md): the page replaces the file with the parameter form derived from the header connector. The same parameters are passed from the CLI via repeatable `--param key=value` arguments (see [Command Line](./command-line.md)).

### UBL source: input folder and routing *(when Source = UBL)*

A UBL-source template reads its **own** input folder `<input>/<template>` — the same per-template convention as an XML template — so several UBL templates can run on schedule against different folders. A UBL file that processes successfully is removed from the folder; a file that fails, and validation-only runs, keep it.

Each UBL invoice is validated and routed by **its own** transaction type — B2B, B2G, B2C or B2B international — read from the invoice's routing note, so a batch mixing types is handled file by file. A file that carries no routing note uses the template's default document type.

---

## Identification \{#identification\}

This step tells NomaUBL **which document it is**: its activity and type, its key, and the functional data read from the spool. Its fields depend on the source: one set for an XML, PDF or connector source, another for a UBL source.

### Identification as one table \{#identification-table\}

For an XML, PDF or connector source, the step shows what fills F564230 for each document in **one table**, one line per field — activity, type, document number, document type and company, customer, amount, dates, routing, office, processing type (each described below):

<svg viewBox="0 0 1320 624" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldi-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldi-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldi-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldi-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="590" rx="14" fill="url(#ldi-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="176" width="840" height="418" rx="10" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Document editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How each kind of document is read and turned into a UBL.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#ldi-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="76" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="278.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="328" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Document templates  ›  </text>
  <text x="456.8" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="914" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="941.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="975" y="80" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="997.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="1025" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1052.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">XML spool → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 fields</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.3"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 of 12 set</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichment rule(s)</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 rule(s) · 1 proce…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 fields</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">readable PDF</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 fields</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADVANCED</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="198" fill="#e2e8f0" fontSize="10.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370" y="198" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">pick an element in a field's list, or click the field's line then an element of the sample</text>
  <rect x="936" y="186" width="130" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="200.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄ Set it up from a PDF</text>
  <text x="254" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FIELD</text>
  <text x="366" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">READ FROM</text>
  <text x="554" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ELEMENT OR VALUE</text>
  <text x="712" y="235" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RULE READING IT</text>
  <text x="712" y="245" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FROM THE PDF</text>
  <line x1="248" y1="252" x2="846" y2="252" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="271" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="254" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">activite</text>
  <rect x="366" y="262" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410.0" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <rect x="455" y="263" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="484.5" y="275.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="266" x2="515" y2="278" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="262" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="275.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="554" y="292" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 rule(s) decide it ›</text>
  <line x1="248" y1="296" x2="846" y2="296" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="311" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Type</text>
  <text x="254" y="323" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typePiece</text>
  <rect x="366" y="302" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410.0" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <rect x="455" y="303" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="484.5" y="315.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="306" x2="515" y2="318" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="302" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="315.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">INV</text>
  <text x="554" y="332" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 rule(s) decide it ›</text>
  <line x1="248" y1="336" x2="846" y2="336" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="351" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Document ID</text>
  <text x="254" y="363" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">docID</text>
  <rect x="366" y="342" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="343" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="355.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="346" x2="454" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="346" x2="515" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="342" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="355.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Number — 10452</text>
  <text x="690" y="355.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="373" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 10452</text>
  <rect x="554" y="377" width="152" height="16" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">+ a value when it gives nothing</text>
  <text x="712" y="355.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">rule: Invoice N° (\d+)</text>
  <line x1="248" y1="396" x2="846" y2="396" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="411" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Document Type (JDE)</text>
  <text x="254" y="423" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typeJDE</text>
  <rect x="366" y="402" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="403" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="415.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="406" x2="454" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="406" x2="515" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="402" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="415.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">DocType — RI</text>
  <text x="690" y="415.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="433" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= RI</text>
  <text x="712" y="415.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">rule: Type ([A-Z]+)</text>
  <line x1="248" y1="440" x2="846" y2="440" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="455" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Company (JDE)</text>
  <text x="254" y="467" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">societeJDE</text>
  <rect x="366" y="446" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="447" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="459.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="450" x2="454" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="450" x2="515" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="446" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="459.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Company — 00001</text>
  <text x="690" y="459.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="477" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 00001</text>
  <text x="712" y="459.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">rule: Company (\d+)</text>
  <line x1="248" y1="484" x2="846" y2="484" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="484" width="598" height="44" rx="4" fill="rgba(74,158,255,0.10)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <rect x="248" y="484" width="3" height="44" fill="#4a9eff"/>
  <text x="254" y="499" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customer Number</text>
  <text x="254" y="511" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">numClient</text>
  <rect x="366" y="490" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="491" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="503.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="494" x2="454" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="494" x2="515" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="490" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="503.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Customer — ACME</text>
  <text x="690" y="503.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="521" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= ACME</text>
  <line x1="248" y1="528" x2="846" y2="528" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="543" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Amount</text>
  <text x="254" y="555" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">montant</text>
  <rect x="366" y="534" width="178" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="535" width="86" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="410.0" y="547.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">From the document</text>
  <line x1="454" y1="538" x2="454" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="484.5" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Fixed value</text>
  <line x1="515" y1="538" x2="515" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">None</text>
  <rect x="554" y="534" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="547.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Total — 1,440.00</text>
  <text x="690" y="547.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="565" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 1,440.00</text>
  <line x1="248" y1="572" x2="846" y2="572" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="588" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Document Date · Due Date · Routing Code · Office · Processing Type…</text>
  <rect x="858" y="216" width="208" height="310" rx="8" fill="#0d1220" stroke="#334155" strokeWidth="1"/>
  <text x="868" y="234" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SAMPLE</text>
  <rect x="949" y="224" width="85" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="991.5" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="1038" y="224" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="868" y="256" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <rect x="866" y="264" width="192" height="22" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="874" y="278.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">A click writes into Customer Number</text>
  <rect x="866" y="292" width="192" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="876" y="305.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Find an element…</text>
  <text x="870" y="330" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Document</text>
  <text x="880" y="344" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Number</text>
  <text x="917.62" y="344" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">10452</text>
  <text x="880" y="358" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DocType</text>
  <text x="922.89" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="880" y="372" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Company</text>
  <text x="922.89" y="372" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="864" y="375" width="196" height="15" rx="3" fill="rgba(74,158,255,0.16)" stroke="rgba(74,158,255,0.0)" strokeWidth="0"/>
  <text x="880" y="386" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Customer</text>
  <text x="928.16" y="386" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="880" y="400" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Total</text>
  <text x="912.35" y="400" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1,440.00</text>
  <text x="880" y="414" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">InvoiceDate</text>
  <text x="943.97" y="414" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="880" y="428" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DueDate</text>
  <text x="922.89" y="428" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="880" y="442" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Routing</text>
  <text x="922.89" y="442" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="880" y="456" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Lines</text>
  <text x="890" y="470" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Line</text>
  <text x="917.08" y="470" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">× 2</text>
  <text x="900" y="484" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Item</text>
  <text x="927.08" y="484" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="900" y="498" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Amount</text>
  <text x="937.62" y="498" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">600.00</text>
  <rect x="16" y="121" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="136" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's steps as a strip</text>
  <text x="26" y="149" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each one says what it holds</text>
  <line x1="206" y1="137.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="16" y="210" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per field</text>
  <text x="26" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read from the document, fixed,</text>
  <text x="26" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or nothing</text>
  <line x1="206" y1="232.0" x2="368" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="16" y="267" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="282" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rules decide it</text>
  <text x="26" y="295" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the Rules step overrides the value;</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens it</text>
  <line x1="206" y1="289.0" x2="551" y2="289" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="16" y="348" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="363" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the element gives</text>
  <text x="26" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the sample's value, read as</text>
  <text x="26" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL reads the field</text>
  <line x1="206" y1="370.0" x2="551" y2="370" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Set it up from a PDF</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens PDF to XML on this document;</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each line names the PDF rule</text>
  <line x1="1114" y1="192.0" x2="1066" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
  <rect x="1114" y="360" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A sample beside the table</text>
  <text x="1124" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">click a field's line, then an</text>
  <text x="1124" y="400" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">element: its name is written</text>
  <line x1="1114" y1="382.0" x2="1066" y2="382" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldi-arrow)"/>
</svg>

| Column | What it holds |
|---|---|
| **Field** | The identification field. |
| **Read from** | *From the document*, *Fixed value* or *None*. |
| **Element or value** | The element read — picked among the PDF's rules and the elements the other fields read, or typed — or the fixed value. |
| **Rule reading it from the PDF** | The PDF rule that produces the element (PDF source). |

**+ a value when it gives nothing** adds the value used when the element is empty — the field's default. Every fixed value is edited here. Activity and type say how many rules of the *Rules* step decide them (*n rule(s) decide it ›*). A [sample](#sample) loaded beside the table lists its elements with their values: click a field's line, then an element, and each line says what the sample gives for it. **Set it up from a PDF** opens [PDF to XML](../processing/pdf-to-xml.md) on the document. The company lookup and the date format close the step.

### Document Identification *(when Source = XML, PDF or connector)* \{#document-identification\}

NomaUBL uses these five fields to know **which document it is**, who owns it, and what business type it belongs to. Each field takes an XML tag (*From the document*) and a value for cases where the tag is absent, or a *Fixed value* only.

A tag is an element name — the first element of that name in the document — or a **path** such as `Header/customer/id` when several elements share a name (a connector's nested answer, a spool with the same tag in several blocks). A path that finds nothing gives nothing: the default applies.

| Field | Maps to source-system concept |
|---|---|
| **Activity** | Business activity / module the document belongs to. |
| **Type** | Document type code as known in NomaUBL. |
| **Document ID** | Invoice number / document number. |
| **Document Type (JDE)** | Document type as defined in the source system (named after JD Edwards' RI/RM codes, but works with any source value). |
| **Company (JDE)** | Company / business unit owning the document in the source system (legacy field name, applies to any ERP). |

The activity and type found here can be replaced, document by document, by the [activity and type rules](#activity-and-type-rules) of the *Rules* step.

### Document Data (XPath) *(when Source = XML or PDF)*

Functional data NomaUBL reads from the spool to populate the UBL invoice and to drive routing.

| Field | Description |
|---|---|
| **Find company by** | *Company (JDE) above* (default) / *VAT number* / *SIRET* / *SIREN*. Searches the [supplier companies](../ubl-tools/ubl-defaults/suppliers-companies.md) with the identifier read from **Identifier element**, and adds the company found as `<CompanyCode>` (map `TAG_COMPANY_CODE` to `CompanyCode`). A SIRET without a match falls back to its SIREN. **No match stops the invoice**, with the reason in the processing log (*… not found in the supplier companies*, *… is on several supplier companies*). |
| **Identifier element** | Element holding the identifier searched (e.g. `TaxId2_ID7`). Shown once *Find company by* is set. |
| **Customer Number** | Customer / address book number. |
| **Amount** | Document gross amount. |
| **Document Date** | Issue date of the document. |
| **Due Date** | Payment due date. |
| **Routing Code** | Code used to route the document to the correct **delivery channel**: archive, email, postal mail, dispatch to a Plateforme Agréée, etc. |
| **Office** | XML tag in the spool that contains the **office / business unit** code. |
| **Processing Type** | XML tag carrying the processing-type code (B2B, B2BINT…). Leave empty to fall back to the **default defined in Document Types**. |

> 💡 Each Document Data field has its own **default value**. Defaults are used when the XML tag is missing or empty, which is useful when a value is constant for a given template.

### Date format *(when Source = XML or PDF)*

| Field | Default | Description |
|---|---|---|
| **Input format** | `yyyy-MM-dd` *(ISO)* | Pattern used to parse the **document and due dates** extracted from the source XML before they are written to `F564230` / `F564231`. UBL sources are always ISO (the XSL emits ISO); on XML sources the spool format is locale-dependent (`dd/MM/yyyy` for many French ERPs, `MM/dd/yyyy` for North-American spools, etc.). |

Pick the pattern that matches the source dates literally. The list offers:

| Source date sample | Pattern |
|---|---|
| `2024-12-31` | `yyyy-MM-dd` *(default — ISO)* |
| `31/12/2024` | `dd/MM/yyyy` |
| `31/12/24` | `dd/MM/yy` |
| `12/31/2024` | `MM/dd/yyyy` |
| `31-12-2024` | `dd-MM-yyyy` |
| `20241231` | `yyyyMMdd` |

UBL sources keep emitting ISO through the XSL, so the field does not apply to them.

### Document Identification *(when Source = UBL)* \{#document-identification-ubl\}

A UBL file carries no spool to extract from, so the **Activity** and **Type** that the XML source pulls by XPath are entered here as plain text. Both fields are **mandatory** — they are written to the `F564230` tracking row that the PA send and fetch-import rely on.

| Field | Description |
|---|---|
| **Activity** | The activity code stamped on the row (e.g. `UBL`). Stored in `F564230.FEAA10`. |
| **Type** | The document type (e.g. `FACTURE`). Stored in `F564230.FEAA20`. |

These two values can be replaced per invoice by the [activity and type rules](#activity-and-type-rules), which read the UBL itself (seller, buyer, type code, currency…).

:::info[Why the row matters]
The UBL-source pipeline inserts the same `F564230` tracking row the XML pipeline produces, reading the rest of its values straight from the UBL: BT-47 buyer SIREN → `FEALKY`, BT-115 PayableAmount → `FEAEXP`, BT-2 IssueDate → `FEIVD`, BT-9 DueDate → `FEARDU`. Without it the PA send would have no row to stamp with its transaction id, `FEUKIDSZ` would stay empty and fetch-import would have nothing to poll. Replace mode updates the existing row instead of duplicating it; non-replace mode skips an already-processed invoice with the usual warning.
:::

### Document key *(when Source = UBL)* \{#key-extraction-from-cbcid-when-source--ubl\}

The **Document key (doc / dct / kco)** group decides how a UBL document gets its `(doc, dct, kco)` primary key — the same triplet that identifies the document everywhere else in NomaUBL. The **Key mode** selector offers two ways:

| Key mode | Behaviour |
|---|---|
| **From cbc:ID (regex pattern)** *(default)* | The key is parsed from the invoice's `cbc:ID` with a regex — see below. |
| **Sequence (NomaUBL numbers the document)** | NomaUBL hands out the document number itself, under a fixed document type and company. |

**Find company by** — *As configured below* (default) / *VAT number* / *SIRET* / *SIREN* / *VAT, then SIREN, then SIRET*: searches the [supplier companies](../ubl-tools/ubl-defaults/suppliers-companies.md) with the seller's identifier in the UBL (the buyer's when the direction is `R`) to set the company. No match stops the document.

#### Sequence mode

Meant for **received invoices**, whose `cbc:ID` follows each supplier's own format, and usable for emitted UBL when the numbering format is not known.

| Field | Description |
|---|---|
| **Document type (dct)** | Fixed JDE document type of the sequence — `II` (incoming invoice) when empty. Pick a type JD Edwards does not use for the same company. |
| **Company (kco)** | Fixed company code. Required. |
| **Sequence start** | First number handed out; afterwards, one above the highest number stored for this document type and company. |

The supplier's invoice number stays stored as the **UBL number** (BT-1). Each processing hands out a new number: a document received twice gets two numbers.

#### From cbc:ID (regex pattern)

The key is parsed from the invoice's `cbc:ID` via a regex with **named groups**. There is no filename convention to follow; the file can be named anything.

| Field | Description |
|---|---|
| **ID Pattern** | Regex applied to `cbc:ID`. Allowed groups: `doc`, `dct`, `kco`. Any subset is allowed; missing groups fall back to the defaults below. |
| **doc default** | Used when the regex does not match or the `doc` group is missing. |
| **dct default** | Used when the `dct` group is missing. |
| **kco default** | Used when the `kco` group is missing — common when the `cbc:ID` does not include a company code. |

#### Sample cbc:ID + Suggest + Test helper

To avoid writing the regex by hand, the section includes a small inline assistant:

| Action | Effect |
|---|---|
| **Sample cbc:ID** | Paste a real ID from one of your invoices (e.g. `38706889RI00001` or `F202600025`). |
| **Suggest** | Generates an `idPattern` by splitting the sample on letter / digit transitions, fills in the matching defaults, and runs *Test* on the result. |
| **Test** | Runs the current `idPattern` + defaults against the sample and shows the extracted `(doc, dct, kco)` live — green when it matches, red on a regex error. |

Worked examples:

| Sample | Suggested `idPattern` | Defaults | Extracted |
|---|---|---|---|
| `F202600025` | `^(?<dct>[A-Z]+)(?<doc>\d+)$` | `kcoDefault = 00001` | `doc=202600025`, `dct=F`, `kco=00001` |
| `38706889RI00001` | `^(?<doc>\d+)(?<dct>[A-Z]+)(?<kco>\d+)$` | (none) | `doc=38706889`, `dct=RI`, `kco=00001` |

### Document number lookup *(when Source = UBL)*

On a **Received** template, the UBL's `cbc:ID` is the *supplier's* invoice number — not the operator's internal key. The regex on `cbc:ID` then no longer makes sense: the operator needs to look the internal `(doc, dct, kco)` triplet up from supplier-side fields (UBL number, supplier name, supplier VAT, etc.).

The **Document number lookup (received invoices)** group, at the end of the *Document key* group, wires the lookup against a [SQL connector](../configuration/sql-connectors.md) or an [API connector](../configuration/api-connectors.md).

| Field | Description |
|---|---|
| **Connector** | Name of the SQL or API connector that holds the lookup query / endpoint. |
| **Endpoint / query** | The named query (SQL) or endpoint (API) on that connector. It must return the `doc`, `dct` and `kco` fields (names set below). |
| **Parameters** | Semicolon-separated `key=value` pairs, e.g. `ublNumber={ublNumber};supplierVat={supplierVat}`. Placeholders read from the UBL: `{ublNumber}`, `{issueDate}`, `{supplierName}`, `{supplierVat}`, `{supplierEndpoint}`, `{currency}`. |
| **doc field** / **dct field** / **kco field** | Response fields that hold the resolved `doc`, `dct` and `kco` (default `doc`, `dct`, `kco`). |

When the group is filled in, the regex on `cbc:ID` is bypassed and the connector's answer gives the key. Leave the group empty to keep the regex assistant and the `(doc, dct, kco)` defaults above.

The bundled `received-ubl` template ships with this group **present but empty**: pick the connector and the endpoint, fill in the parameters, and the receive-side flow is wired end-to-end.

---

## Enrichment \{#enrichment\}

When the source spool is missing data the invoice needs — a customer's VAT number, a label from a reference table — the **Enrichment** step fetches it from a [SQL](../configuration/sql-connectors.md) or [API connector](../configuration/api-connectors.md) and injects it into the spool **before** the XSL transform runs. The fetched values then map in the [XSL editor](../ubl-tools/xsl-editor.md) like any other spool field, and are archived with the source. A UBL source is not enriched: the step is hidden for it unless lookups were set on it.

The rules are a list; each **rule** describes one lookup. Where NomaUBL has a list, the editor offers it — the connector's own endpoints or queries, the rule set among NomaUBL's:

| Setting | What it does |
|---|---|
| **Scope** | An XPath that picks where the rule applies — the whole document, or a repeating node such as each invoice line. Fields from that scope feed the lookup, and the results are written back inside it. |
| **Connector + query / endpoint** | The SQL query or REST endpoint to call. |
| **Parameters** | Fields taken from the scope, sent as query / endpoint parameters. |
| **Output** | Each returned column / field → the name of the new element written into the spool. |
| **Target** | Where the new elements land — on the scope node itself, in a new group, or in an existing group. |
| **Result** | A single flat set of fields, or a repeating group (one child per returned row). |

Rules run in order, so a later rule can use what an earlier one added; identical lookups are cached, so the connector is called once per distinct key. The enriched spool is stored with the archived source (`F564230`), so a reprint doesn't call the connector again. A full reprocess queries it again, and the enrichment then **replaces** the rows of the previous run instead of adding to them (single-row rules already overwrote their fields). Nothing runs unless a rule is configured.

**Dry run** — with a [sample](#sample) spool loaded beside the button, *Dry run* runs the rules as edited, saved or not, against it: it calls the live connectors and shows NomaUBL's summary, any warnings and the enriched XML, without storing anything. **Download XML** saves the result (named after the sample, e.g. `26000001CG00005_enrich.xml`) to build the XSL mapping straight away.

---

## Rules \{#rules\}

The **Rules** step holds two lists, read in this order when a document is processed:

1. **Activity and type** — gives the document an activity, a type or both, from what it contains.
2. **Processing: treat as another type, or exclude** — routes the document to another document type, or only records it.

Both are drawn as **decision tables**, one line per rule in the order NomaUBL tries them: its name, its conditions as chips (*When (all hold)*) and its result (*Then*). The last line, *otherwise*, says what applies when no rule matches — for the activity and type, what *Identification* reads. A line is dragged to move it; opened, it edits its name, its conditions — a field, an operator, a value — and its outcome. **+ Add a rule** adds a line; a rule without a condition and a result stays on the page, marked *not saved until it has a condition and a result*.

<svg viewBox="0 0 1320 686" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="592" rx="14" fill="url(#ldr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Document editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How each kind of document is read and turned into a UBL.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#ldr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="76" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="278.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="328" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Document templates  ›  </text>
  <text x="456.8" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="914" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="941.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Export</text>
  <rect x="975" y="80" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="997.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="1025" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1052.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">XML spool → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 fields</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 of 12 set</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichment rule(s)</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 rule(s) · 1 proce…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 fields</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">readable PDF</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 fields</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADVANCED</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="197" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACTIVITY AND TYPE</text>
  <text x="387.0" y="197" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">set by the first rule that matches; otherwise what Identification reads</text>
  <rect x="988" y="185" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="199.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a rule</text>
  <text x="254" y="226" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Try on a sample</text>
  <rect x="339.6" y="214" width="94" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="386.6" y="227.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="441.6" y="216" width="103" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="493.1" y="227.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <text x="254" y="252" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">gives</text>
  <rect x="289.2" y="241" width="197" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="387.7" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Activity STORES · rule “Stores invoices”</text>
  <rect x="492.2" y="241" width="165" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="574.7" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Type INV · rule “Stores invoices”</text>
  <rect x="240" y="266" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="450" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WHEN (ALL HOLD)</text>
  <text x="796" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">THEN</text>
  <text x="252" y="304" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="304" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="304" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Stores credit notes</text>
  <rect x="450" y="294" width="126.48000000000002" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE type</text>
  <text x="501.4" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">in list</text>
  <text x="536.76" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RM, RC</text>
  <rect x="580.48" y="294" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="588.48" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Company</text>
  <text x="627.08" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="636.08" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="304" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="304" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="796" y="316" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">CN</text>
  <text x="1030" y="304" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="304" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="328" x2="1080" y2="328" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="328" width="840" height="40" rx="0" fill="rgba(50,215,75,0.09)" stroke="rgba(50,215,75,0.0)" strokeWidth="0"/>
  <rect x="240" y="328" width="3" height="40" fill="#4ade80"/>
  <text x="252" y="344" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="344" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="292" y="344" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Stores invoices</text>
  <rect x="292" y="351" width="96" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="340.0" y="361.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">wins on the sample</text>
  <rect x="450" y="334" width="106.0" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE type</text>
  <text x="501.4" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">in list</text>
  <text x="536.76" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RI</text>
  <rect x="560.0" y="334" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="568.0" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Company</text>
  <text x="606.6" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="615.6" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="344" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="344" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="796" y="356" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="356" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">INV</text>
  <text x="1030" y="344" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="368" x2="1080" y2="368" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="384" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="384" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="292" y="384" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Central</text>
  <rect x="450" y="374" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="386" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Company</text>
  <text x="496.6" y="386" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="505.6" y="386" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00002</text>
  <text x="796" y="384" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="384" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">CENTRAL</text>
  <text x="796" y="396" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="396" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">INV</text>
  <text x="1030" y="384" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="384" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="408" x2="1080" y2="408" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="450" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">no rule matches</text>
  <text x="796" y="424" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activity</text>
  <text x="837.84" y="424" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">STORES (fixed)</text>
  <text x="796" y="436" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="436" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">INV (fixed)</text>
  <rect x="240" y="176" width="840" height="268" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="479" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PROCESSING</text>
  <text x="338.0" y="479" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">treat as another document type, or exclude — the first rule that matches</text>
  <rect x="988" y="467" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="481.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a rule</text>
  <rect x="240" y="492" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RULE</text>
  <text x="450" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WHEN (ALL HOLD)</text>
  <text x="796" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">THEN</text>
  <text x="252" y="530" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="530" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="530" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Internal customers</text>
  <rect x="450" y="520" width="121.36000000000001" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="532" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="501.4" y="532" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">in list</text>
  <text x="536.76" y="532" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">99999</text>
  <text x="796" y="530" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">Exclude (recorded only,</text>
  <text x="796" y="542" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">never sent)</text>
  <text x="1030" y="530" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="530" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="554" x2="1080" y2="554" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">otherwise</text>
  <text x="450" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">no rule matches</text>
  <text x="796" y="570" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">→ Treat as the processing type</text>
  <text x="796" y="582" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">read (Routing)</text>
  <rect x="240" y="458" width="840" height="132" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <rect x="16" y="279" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="294" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Decision table</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">first match wins; a line is</text>
  <text x="26" y="319" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dragged to change the order</text>
  <line x1="206" y1="301.0" x2="249" y2="301" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="16" y="342.5" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="357.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The winning rule marked</text>
  <text x="26" y="370.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the one that wins on the sample</text>
  <line x1="206" y1="358.5" x2="289" y2="358.5" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="16" y="454" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Processing</text>
  <text x="26" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">treat as another type, or exclude</text>
  <text x="26" y="494" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">(recorded only, never sent)</text>
  <line x1="206" y1="476.0" x2="240" y2="476" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="1114" y="214" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Try on a sample</text>
  <text x="1124" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an XML, a server file or a PDF;</text>
  <text x="1124" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL tries the rules as edited</text>
  <line x1="1114" y1="236.0" x2="546.6" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="1114" y="399" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="414" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Otherwise</text>
  <text x="1124" y="427" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no rule matches: what</text>
  <text x="1124" y="439" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Identification reads</text>
  <line x1="1114" y1="421.0" x2="946" y2="421" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
  <rect x="640" y="624" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="650" y="639" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions as chips</text>
  <text x="650" y="652" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a field, an operator, a value —</text>
  <text x="650" y="664" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">all must hold</text>
  <line x1="750.0" y1="624" x2="557.36" y2="537" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldr-arrow)"/>
</svg>

### Activity and type by rule \{#activity-and-type-rules\}

A single document template often receives documents that do not all belong to the same activity. The canonical case is a spool that **mixes B2B and B2C** invoices: the store sales should land under the activity *Stores* with the type `B2C`, the central billing under *Central* with the type `B2B`. Instead of one template per case, the rules read each document and set its activity and type.

Each rule has a name (shown in the processing log), one or more conditions (*if … and …*, all must hold) and a result:

| Result | Description |
|---|---|
| **activity** | An activity code from the [`list-activite`](../configuration/custom-lists.md) list, or a code typed by hand (10 characters max). `— unchanged —` leaves the activity as it is. |
| **type** | The document type, typed by hand (20 characters max). Empty = unchanged. |

A rule needs at least one condition and an activity or a type: a rule without result is not saved (the editor says so in red).

#### How the rules are read

- Rules are read **from top to bottom**; a line is dragged to reorder them. The first rule that matches **and gives an activity** sets the activity; the first one that matches **and gives a type** sets the type — so one rule can set the activity and a later one the type.
- With **no match**, the document keeps the activity and type of its [Identification](#identification) step (the tag read in the spool, or the default).
- The rules run **when the document is processed**, in both pipelines: spool (XML, PDF, connector) and UBL. The values they give are written to the document's tracking row (`F564230`).
- A **save by hand** — from the invoice window or the document window — never runs them: the stored activity and type stay as they are.
- The [processing rules](#processing-rules) below are evaluated afterwards, so they can test the activity set by a rule.

#### Conditions

The fields offered depend on the source:

| Source | Fields |
|---|---|
| **XML, PDF, connector** | JDE document type (typeJDE), Company (societeJDE), Invoice amount (montant), Customer number (numClient), Document number, **Element of the document…** — any element of the spool, as an element name or a path. |
| **UBL** | Seller legal registration identifier, Seller VAT identifier, Buyer legal registration identifier, Buyer country code, Invoice type code, Credit note type code, Invoice currency code, Buyer reference, **Other element of the UBL…** — any element, as a path of element names (prefixes ignored, e.g. `AccountingCustomerParty/Party/PartyName/Name`). |

The operators are those of the processing rules: in list / not in list (`A, B`), `=`, `≠`, is zero / empty, is not zero, `<`, `>`, is empty, is not empty, matches regex. An element of the document is typed as its name or its path.

#### Try on a sample \{#try-on-a-sample\}

**Try on a sample** — an XML of this computer, a file of NomaUBL's server or a PDF — runs NomaUBL's own trial of the rules being edited, saved or not, again at each change: for a spool, on the first element of the document's *Burst Key*; for a UBL, on the invoice itself. The line of the rule that applies is marked *wins on the sample*, and the table says what the sample gives — the activity and the type, each with the rule that sets it (`Stores · rule “Store sales”`), or *no rule sets it*. Nothing is written.

:::info[Type of the document and transaction type]
The type given by a rule is the **Type** of the *Identification* step. The transaction type that drives validation and sending (B2B, B2C, B2BINT… — see [Document Types](../configuration/system/document-types.md)) is read from the *Processing Type* tag, or set by a *Treat as document type* processing rule below.
:::

### Processing rules \{#processing-rules\}

The **Processing: treat as another type, or exclude** list routes the documents of the XML pipeline **before anything is generated**. Each rule combines one or more conditions on the document with one outcome. Rules are evaluated per document once its document type is resolved, **in order — the first match wins**; no matching rule means normal processing. They apply to every XML ingestion path: scheduler, [watched folders](./watched-folders.md), *process*, *fetch-single* and *Fetch Input*. The list is not shown for a UBL source — the transaction type of a UBL document is already written in it.

| Outcome | Effect |
|---|---|
| **Treat as document type** | The document continues as the chosen [document type](../configuration/system/document-types.md), with that type's send / validate / mode / keep settings — e.g. a zero-amount gratuity routed to `ARCHIVEONLY`. The document also carries that type as its transaction type in the UBL (the `#BAR#` / `#ADN#` routing note): the **Doc. Type** column of the lists, the statistics, the type and the archive-only flag given to the platform, the public-sector checks and [e-reporting](../application/ereporting.md) follow the rule. A rule that moves B2C or international B2B invoices to another type takes them out of the e-reporting declaration. |
| **Exclude (record only)** | The document is only recorded: its source is archived and its header stored, with the status **Excluded by rule** (`9914`, the message being the rule name) and a lifecycle event. It is visible in the invoice list and counted by the integrity checks, but never validated, output nor sent. |

**Conditions** — every condition of a rule must match (*if … and …*). Fields: JDE document type, resolved document type, processing type (raw spool value), invoice amount, company, activity code, type piece, customer number, document number, or **XPath on the document…**. Operators: in list / not in list (`RM, RX`), `=`, `≠`, is zero / empty, is not zero, `<`, `>`, is empty, is not empty, matches regex. A line is dragged to reorder the rules; the rule name shows in the log and in the status message.

**XPath on the document…** takes an element name or a path, read from the document's root element (the *Burst Key* element):

- a bare name (`Code_Nature_ID12`) is the first element of that name anywhere in the document;
- a path (`Invoice_Header/Document_Type`), a predicate or an attribute is evaluated as an XPath from the document's root; a path that starts with the root's own name is read from it too;
- a path that finds nothing falls back on its **last element name**, searched anywhere in the document.

---

## UBL \{#ubl\}

This step sets the XSL chain that produces the UBL 2.1 and how it is validated. Several fields (XSL, RTF) are only meaningful on the XML pipeline.

### XSL Transformation

| Field | Values | Description |
|---|---|---|
| **Transform** | `Y` / `N` | Whether to apply an XSL transformation pipeline before generating UBL. |
| **XSL Pre-processing** | path | Optional XSL applied before indexation, e.g. to normalise the raw source XML (JD Edwards, SAP, NetSuite, custom ERP…). It must be **safe to run twice**: a reprocess replays the archived source, which already went through it — guard every element the XSL adds with `not(...)` so a second pass adds nothing. |
| **XSL Indexation** | path | XSL used to generate the indexation / metadata applied to the document. Produces an XML file paired with the generated PDF for indexing purposes. |
| **RTF Template** | path | RTF template used by BI Publisher to render the human-readable PDF. A document without an RTF template, run with no processing mode set anywhere, produces its UBL only. |

### UBL settings \{#ubl-settings\}

| Field | Values | Description |
|---|---|---|
| **UBL XSLT** | path | XSL transform from the source XML to **UBL 2.1**. The placeholder `%APP_HOME%` is expanded to the NomaUBL install root. Its file name is the state shown on the *UBL* card. |
| **Invert sign** | `N – No` (default) / `Credit notes only` / `All documents` | Flips the sign of the amounts read from the source: line net amounts, document totals, prepaid and rounding amounts, total VAT and every VAT breakdown row. The unit price is always emitted as a positive value, allowance and charge amounts are read as absolute values, and the quantity takes the sign of its line amount. *Credit notes only* applies to documents resolved as `381`, `396`, `261`, `262`, `502` or `503`. A spool that prints a credit note with negative amounts thus yields the positive CreditNote the standard expects, with no change to the document XSL. |
| **Custom Schematron** | path(s) | One or more **precompiled** Schematron stylesheets (`.xsl`, comma-separated, `%APP_HOME%` / `%ENV%` accepted) holding this customer's own rules — a mandatory classification, a buyer-reference pattern… They run **after** the standard packs, on this template only, so customer rules never touch the shipped packs the upgrade refreshes. A stylesheet is loaded once per file stamp: an edited file is picked up on the next validation without a restart. Findings land in the validation errors under a short source derived from the file name (`BR-ACME-rules.xsl` → `ACME`); a missing or broken file is reported as an error on the invoice. Batch and single processing, the *Validate* button and the validate API all honour it. |
| **Rule set** | *(blank = derived)* / `EN 16931 basic` / `EN 16931` / `France extended (CTC)` | The standard the document is produced under: the validation packs and the required fields shown in the XSL editor's mapping tab come from this set. Blank keeps the choice derived from the customization id of the UBL defaults. See [Rule sets](../ubl-tools/rule-sets.md). |
| **Post-transform** | path | Stylesheet run on the validated UBL to write another syntax next to it — for example the shipped `ubl-to-cii.xsl` (UBL to CII D16B). Blank = none. See [Post-transform](../ubl-tools/post-transform.md). |
| **Post-transform output** | suffix, default `-cii.xml` | Replaces the `.xml` of the UBL file name; the download of the invoice and document windows uses the same name. |
| **Post-transform name** | text | Short name of the converted syntax on the download buttons (`CII` → *Download CII*). The platform connector can send the converted file with `{{derivedContent}}` / `{{derivedFilePath}}`. |

---

## Output \{#output\}

This step sets what goes with the UBL — the main PDF, the readable copy, extra attachments — and whether an invoice can be reprocessed.

### Attachments and reprocessing

| Field | Values | Description |
|---|---|---|
| **Attachment** | `— None` / `create` / `attach` / `generate` | How the main PDF is associated with the UBL. `create` = render via RTF / BI Publisher and embed it. `attach` = reuse a PDF already in the input directory. `generate` = render the PDF with the [PDF-template designer](./pdf-templates.md) and attach it as a **PJA** (`cac:AdditionalDocumentReference`) — use it when the designed PDF isn't a compliant French readable copy. Empty = no PDF. Independent of **LISIBLE** below. For a PDF source, `source` attaches the input PDF itself as a **PJA** — with *Invoice split*, only that invoice's pages. |
| **LISIBLE** | `Y` / `N` / `source` | When `Y`, render a readable PDF from the UBL through the resolved PDF template and embed it as the LISIBLE copy (`cbc:ID="LISIBLE"`). Independent of *Attachment* — both can be on. For a PDF source, `source` embeds the input PDF as the LISIBLE copy instead of a rendered one — with *Invoice split*, only that invoice's pages. The input PDF is not kept after processing, so a full reprocess cannot embed it again. |
| **Allow reprocess** | `Y` / `N` (default `N`) | When `Y`, invoices produced from this template can be **reprocessed** — rebuilt from the source archived at first processing (source XML, or the XML produced from a PDF source) — when they were **deposited but not transmitted** (status 200, reason `NON_TRANSMISE`). Reprocessing regenerates the e-invoice, PDF and XML, keeps the invoice's current status, records a *Retraitement* entry in its history and never re-sends to the platform; each invoice is reprocessed once. XML and PDF sources. Triggered from the [Invoices list](../application/invoices.md#reprocess), the [IT dashboard](../application/tech-dashboard.md#to-reprocess) or the CLI; the full set of conditions is in the [reprocess rules](../application/invoices.md#resend-reprocess-rules). |
| **Allow full reprocess** | `Y` / `N` (default `N`) | When `Y`, an invoice in *Validation failed* (`9905`) can be **reprocessed in full** from its archived source once the data was corrected at the source: the enrichment is queried again, the UBL regenerated, validated and sent to the PA when the template and document type say so. The status history is kept and a reprocess marker opens a new cycle. XML and PDF sources. Triggered from the invoice window (*Reprocess* button on a `9905`), the [Invoices list](../application/invoices.md#reprocess), the [IT dashboard](../application/tech-dashboard.md#to-reprocess-full), the API (`kind: "full"`) or `-reprocess --full`. |

### PDF Template

The **PDF Template** group picks the **PDF layout** applied when this document is rendered. Layouts are shareable resources edited on the dedicated [PDF Templates](./pdf-templates.md) page — this field simply references one of them **by name** via the template's `pdfTemplate` property.

| Field | Description |
|---|---|
| **Template** | Dropdown listing every saved layout (the `pdf-template` resources from *PDF Templates*), plus the two factory layouts `built-in` (classic) and `built-in-modern` (modern style). Leave empty to fall back to the global default (`global.defaultPdfTemplate`); empty + no global default falls back to `built-in`. |

The resolution chain at render time is therefore: this field → `global.defaultPdfTemplate` → `built-in`. Every stored invoice carries the document name in `F564231.UHTMPL`, so the PDF generator re-renders on demand against the layout that was active for that document.

:::tip[Editing the layout itself]
The visual editor — the sections in print order, the real PDF in the middle, the blocks — lives on [Setup → Documents → PDF templates](./pdf-templates.md). Open it once to author or tune a layout, then come back here to point the document at it. A single layout can serve many documents.
:::

### Additional Attachments \{#additional-attachments\}

Beyond the main human-readable PDF, a document type can embed **extra files into the UBL** — a delivery note, a purchase order, bank details, an annex. Add one row per file:

| Field | Description |
|---|---|
| **Code** | The attachment's business code, picked from a dropdown (delivery note, purchase order, RIB, annex…). It tags the embedded file inside the UBL so the recipient knows what each attachment is. |
| **Path** | Where to read the file from. Supports the path placeholders `%APP_HOME%`, `%ENV%`, `%DOCNAME%`, `%KCO%`, `%DOC%`, `%DCT%` and any `{{token}}` from the invoice catalogue, so the path resolves per invoice — e.g. `%APP_HOME%/cgv/CGV_{{kco}}.pdf`. A single-brace `{…}` reads a value from the source spool, e.g. `%APP_HOME%/pj/{Attachment_ID}.pdf`. |

A single-brace placeholder reads the spool the same way as the *XPath on the document…* field of a [processing rule](#processing-rules): an element name, or a path such as `{Invoice_Header/Attachment_ID}` read from the document's root, falling back on its last element name when the path finds nothing.

The path field offers a searchable token list and inserts the chosen token at the cursor — the invoice catalogue tokens (`{{kco}}`, `{{fedoc}}`, …) and the path constants `%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%` — so the exact spelling need not be remembered. **Add attachment** adds another row.

:::info[UBL-source templates embed attachments too]
A template with *Source = UBL* embeds the same PDFs as the XML flow — after validation and before the database insert, so the stored UBL matches what is sent to the PA:

- **Attachment `attach`** embeds a sibling PDF from the input directory under `cbc:ID="PJA"`.
- **The readable PDF (`lisible`)** is rendered straight from the parsed UBL by the PDF engine and embedded under `cbc:ID="LISIBLE"` (DocumentTypeCode 916).
- **Additional Attachments** loop exactly as above; the path tokens resolve per invoice.

`attachment=create` is not supported for a UBL source — it needs BI Publisher rendering from a source XML, which a UBL file doesn't have. Use `attach` or `lisible` instead.
:::

### No-data key and locale

| Field | Description |
|---|---|
| **No-Data Key** | Name of an XML element that **must exist** in the spool. If absent, NomaUBL considers the document empty and skips it. Useful to filter out spool sections that aren't real invoices. |
| **Set Locale** | Locale used to render the PDF (e.g. `en_US`, `fr_FR`). Affects date and number formatting in the PDF only. |

---

## Advanced \{#advanced\}

| Field | Description |
|---|---|
| **Number of CPUs** | Number of parallel threads used by the processing pipeline for this document type. Increase to speed up large spools, decrease if the host is under memory pressure. Default: `4`. |

---

## Tips & best practices

- **Follow the steps from left to right.** They are in the order of a run; a flagged step points at the value still missing.
- **Always set defaults** on Document Identification fields — they save you from spool variations that omit a tag occasionally.
- **One template for a mixed spool.** When a spool mixes B2B and B2C documents, or several activities, set the activity and type with [rules](#activity-and-type-rules) rather than duplicating the template, and check them with *Try on a sample*.
- **For UBL sources, use *Suggest*** to bootstrap the regex — it handles the common patterns (digits-only, letters + digits, digits + letters + digits). Tweak by hand only when the format is unusual.
- **Leave Processing Type empty** unless this template needs to override the per-document-type default; this keeps the configuration in one place.
- For new document types, **start by loading a sample**, set *Source* and *Identification* by picking its elements, then test on a few documents before tuning the XSL chain in *UBL*.
- The **Burst Key is the most critical XML field** — getting it wrong produces either one giant document or no documents at all.
- **Edit the PDF layout on its own page.** [PDF templates](./pdf-templates.md) hosts the visual editor with the real PDF; the *Output* step just picks the right one. Sharing one layout across several documents avoids editing N copies when a legal mention or a column set changes.
