---
title: Setup editors and processing in Liberty
description: "NomaUBL in Liberty — the Setup editors (Document editor with its Rules as decision tables and its Identification as one table, XSL editor with Edit / Validate / Result, PDF to XML, UBL defaults, PDF templates, Actions, File versions, Promotion) and the Processing pages (Process, Extract and process, Validate only, Extraction): what Liberty adds to NomaUBL's own editors."
keywords: [NomaUBL, Liberty, document editor, document templates, XSL editor, mapping, AI mapping, PDF to XML, UBL defaults, PDF templates, actions, file versions, promotion, processing, validate only, extraction, JD Edwards, SAP, NetSuite, custom ERP]
---

# Setup editors and processing in Liberty

The **Setup** folder of the NomaUBL application in Liberty holds the editors that decide how a document becomes an invoice — the Document editor, the XSL editor, the UBL defaults, PDF to XML, the PDF templates, the Actions —, the tools that move a configuration (File versions, Promotion) and the Security and Settings pages ([Settings and security](./settings-and-security.md)). The **Processing** folder runs a document through all that by hand.

Each editor reads and writes through NomaUBL: what a setting means, how a stylesheet or a layout is written back, is NomaUBL's own code, so a document set up in Liberty holds exactly what NomaUBL's own page would write. NomaUBL's pages describe every field; this page describes what Liberty draws differently or adds.

Every editor of this page shares the same conventions: **Discard** and **Save** in the page header, a field changed since the last save marked, its default said under it, and a question before another file is opened or the page is left with unsaved changes.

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

## Document editor \{#document-editor\}

**Setup → Document editor** — NomaUBL's [Documents](../management/documents.md) editor — opens on the **documents as a list**, one row each: its name and description, what it **Reads** (*XML spool*, *Text PDF*, *UBL*, *Connector*), its **Direction** (*↑ Issued*, *↓ Received*), its **Mapping**, what it is **Cut by** (the burst key) and what it **Adds** (pre-transform, RTF layout, readable PDF, attachment, PDF template, rules, processing, enrichment). A few letters find a document, a mapping or a burst key; chips filter on what it reads and its direction. **+ New document** and **Import** sit above the list.

A document opens with a bar — **← Settings**, *Document templates › name*, **Export**, **Copy**, **Remove** —, its **Description** (shown under its name in the list, editable at any time) and **NomaUBL's steps** as a strip: *Source*, *Identification*, *Enrichment*, *Rules*, *UBL*, *Output*, *Advanced*, each saying what it holds (*10 of 12 set*, *3 rule(s) · 1 processing*…). Every form reads top to bottom, one field per row: its label, hint and key on the left, its control on the right. Only the keys that changed are saved.

### Identification as one table \{#identification\}

The *Identification* step shows what fills F564230 for each document in **one table**, one line per field (activity, type, document number, type and company, customer, amount, dates, routing, office, processing type):

| Column | What it holds |
|---|---|
| **Field** | The identification field |
| **Read from** | *From the document*, *Fixed value* or *None* |
| **Element or value** | The element read — picked among the PDF's rules and the elements the other fields read, or typed — or the fixed value |
| **Rule reading it from the PDF** | The PDF rule that produces the element |

**+ a value when it gives nothing** adds the value used when the element is empty, as NomaUBL reads a field. Every fixed value is edited here, including those NomaUBL's own editor does not show. Activity and type say how many rules of the *Rules* step decide them (*n rule(s) decide it ›*). A sample loaded beside the table offers its elements: click a field's line, then an element. **Set it up from a PDF** opens [PDF to XML](#pdf-to-xml) on the document.

### Rules as decision tables \{#rules\}

The *Rules* step draws NomaUBL's [rules](../management/documents.md#rules) as two **decision tables**, one line per rule in the order NomaUBL tries them — the first that matches wins, a line dragged to move it:

- **Activity and type** — what each rule sets; the last line, *otherwise*, says what applies when no rule matches (what *Identification* reads);
- **Processing** — *Treat as* another document type, or *Exclude (recorded only, never sent)*.

Each line shows its name, its conditions as chips and its result. Opened, it edits its conditions — a field (JDE document type, company, invoice amount, customer number, document number, an element of the document…), an operator (*in list*, *not in list*, `=`, `≠`, `<`, `>`, *is empty*, *matches*…) and a value — and its outcome. A rule without a condition and a result stays on the page, marked *not saved until it has a condition and a result*.

**Try on a sample** — an XML of this computer, a file of NomaUBL's server or a PDF — runs NomaUBL's own trial of the rules as edited and marks the rule that wins.

### Enrichment, UBL ID and import / export \{#enrichment\}

- **Enrichment**: the rules are a list. Where NomaUBL has a list, the editor offers it: a rule's or a connector document's **Endpoint** / **Query** among the connector's own, a connector document's parameters one line per parameter of the call picked, the rule set among NomaUBL's, the additional attachments as lines (a code, a path).
- **Dry run** runs the enrichment rules as edited on a sample spool (an XML, a server file, a PDF or a connector document) with the live connectors; the enriched XML is shown with NomaUBL's summary and warnings, and can be downloaded. Nothing is stored.
- **UBL ID pattern**: beside the field, **Sample cbc:ID**, **Suggest** (guesses the pattern from a sample number) and **Test** (runs the pattern and the defaults on the sample).
- **Export** downloads the document as saved, as a `.json` file (as NomaUBL exports it); **Import** reads one exported from NomaUBL or Liberty — created, or replacing the document of that name after a confirmation.

---

## XSL editor \{#xsl-editor\}

**Setup → XSL editor** — NomaUBL's [XSL Editor](../ubl-tools/xsl-editor.md) — edits a document's mapping. The bar holds **Mapping** (a stylesheet of NomaUBL's folder), **+ New transform** (a new mapping started from NomaUBL's template), **Sample** and, once a sample is loaded, **Processed as**. The editor works in three stages: **Edit**, **Validate**, **Result**.

### Edit \{#xsl-edit\}

- the mapping's **groups** on the left, each with how much of it is mapped;
- the picked group's **fields** in the middle: what each holds, its business term (BT), its path, and what that path reads on the sample — the first of how many when it repeats;
- the **sample's tree** on the right: a click writes its path into the field picked; outside the field's group the path goes up with `../`, an element repeated under it is taken with `//`;
- **Fields** or **Stylesheet**: the whole stylesheet in the code editor, a value changed there saved as typed.

**ƒx** beside a field opens its value **part by part**: an element, a fixed text, a sum of amounts, joined as NomaUBL joins them (two elements by a space, a text between them replacing it), each part saying what it reads, moved by dragging. A value NomaUBL would read as one piece is flagged, and written again as its parts by ƒx. Repeating values — identifiers with their scheme, attachments, item properties, classifications — are **structured values** edited as cards, with their conditions (*Only when*).

The **Rule set** picked says *Required m / n mapped* and filters the fields (*All*, *Required and conditional*, *Missing required*, *Show fields outside the set*). **Map with AI** reads the sample and proposes paths, each tagged *new*, *change*, *replaces*, *not in the sample* or *expression*; tick them, then **Accept the n ticked**, and check them before **Save**.

### Sample and Processed as \{#xsl-sample\}

**Load a sample** offers four sources: **An XML file of this computer**, **A file on NomaUBL's server**, **A PDF, read with its document's rules** (a text PDF, or a JD Edwards PDF read by NomaUBL's converter with the manifest of the folder the document watches and its invoice key) and **A connector's answer** (the source call of a document, with its parameters — nothing processed or stored).

One mapping may serve several documents, each with its own pre-transform or none. **Processed as** names the document whose processing the check reproduces: its pre-transform is applied to the sample before the mapping, and its own rules validate the UBL; *— the mapping alone —* checks without. With a pre-transform, the paths picked and the values shown come from the sample after it (*XML read*).

A sample holding **several invoices** is cut as a run cuts it — by the document's burst key, else the mapping's root element — and Validate and Result take one invoice at a time (*Invoice n of N*).

### Validate and Result \{#xsl-validate\}

**Validate** runs NomaUBL's check on the values being edited, not yet saved: first the required fields without a source, then the sample transformed and validated. Each finding carries its BT, the fields that feed it and what they read on the sample; **Open the field ›** goes back to Edit on it, outlined. The count per group of the mapping opens the group. When the values, the rule set or the sample change, the stage says so and offers **Run again**.

**Result** shows the UBL the sample gives, **as an invoice** — seller, number and dates, references, buyer, lines, VAT and payment, totals, notes — with, beside it, the business terms the UBL holds, searchable, the check's findings first and in red; a term clicked is outlined on the sheet. The XML view and **Download the UBL** are one click away.

---

## PDF to XML \{#pdf-to-xml\}

**Setup → PDF to XML** — NomaUBL's [PDF to XML](../processing/pdf-to-xml.md) — sets up how a PDF becomes the XML its mapping reads, in stages: **Source** (the PDF, its kind — *Text PDF* or *JD Edwards PDF* —, the document whose settings apply), **Invoice and key**, **Identification**, **Lines**, **VAT summary** and **Result** (each invoice's lines checked against its total).

The table of lines is set one setting at a time: a card is picked — **Table header**, **End of the lines**, **Rows to ignore**, the VAT summary's header, columns and rates — and the rows answer for it alone (a drag over the header's rows, a click on the row after the lines). Every row shows what the settings make of it, in its colour (*Header*, *Line*, *Ignored*, *End*…), and each pick is tried on the PDF at once. The PDF is read as **Rows**, **Elements**, **The PDF** or **XML**. **Save…** keeps the settings in an existing document or in a new one.

---

## UBL defaults \{#ubl-defaults\}

**Setup → UBL defaults** — NomaUBL's [UBL defaults](../ubl-tools/ubl-defaults/overview.md) — edits the values every UBL transform falls back on (`ubl-defaults.xsl`) and a document's own values. **Editing** picks the shared defaults or a document. The thirteen sections are listed on the left with what each holds — *Header*, *Scheme IDs*, *Invoice type*, *Profile ID*, *Payment*, *Units*, *Currency*, *Document type*, *VAT*, *Allowances / charges*, *Item line*, *Suppliers*, *Notes* —, the picked one beside: one field per row, the mappings as tables, the rules as a decision table in their order with what applies *otherwise*, the seller companies as cards to order (the first gives every value another lacks), the legal notes general or a company's own.

On a document, a section **Follows the shared defaults** (shown greyed) or is overridden (**Override for this file**, **Remove the override**); the shared value is said beside each field, marked when it differs.

Before the save, Liberty lists what NomaUBL would drop or refuse — a mapping or a rule left half done, a code twice, a SIREN, SIRET or IBAN that cannot be right, two notes of one type —, the sections concerned marked in red. The text written is read back before it is sent: nothing is sent when a value would not come back.

---

## PDF templates \{#pdf-templates\}

**Setup → PDF templates** — NomaUBL's [PDF templates](../management/pdf-templates.md) — edits the layouts of the readable PDF on Liberty's document designer, one template at a time, in two tabs:

- **Layout**: the whole page's settings in a strip (**Style** classic or modern, **Accent**, **Logo**, **Dates**, **Decimals** of amounts, prices and quantities, trailing zeros); the sections in print order, each saying what it shows, dragged, added, removed; **the real PDF in the middle** — the *Sample invoice*, *An invoice* or *My UBL…*, in French or English —, a section picked by a click on it, its options beside. A block is edited as it prints, with the invoice's values: parts added in plain words (a label and a value, a text with values, a list, a legal mention, an image, a line, some space) or NomaUBL's ready-made blocks (bank details, payment terms, delivery, item attributes), dragged onto a *+ add here*; *Advanced* keeps the tree of parts and paths.
- **Printed texts**: every text the PDF prints, by part, in English and French, the default shown, a change marked and reset, another template's texts copied.

NomaUBL's own templates are read only: **Copy** them to change them. **Make it the default** and **Delete** act on the installation's own.

---

## Actions \{#actions\}

**Setup → Actions** — NomaUBL's [Action Bindings](../management/actions.md) — edits the buttons an invoice offers, each a chain of calls. **Scope** picks the default (every company) or a company's own, which replaces it for that company's invoices. On the left, the **Platform actions** (NomaUBL's seven, bound or not, the statuses each is offered on) and the **Custom actions** (**+ Custom action**); nothing is picked on arrival.

The picked action is drawn **as its chain** — the user's click, then each call in order —, the picked call edited below it: **Connector** (one of NomaUBL's API or SQL connectors), **Endpoint** or **Query**, **Parameters** filled from the target's own with their defaults (the `{ }` button puts an invoice field where the cursor is; a call reads an earlier one's answer as `{call.N.field}`), **When it fails** (*Stop the chain* or *Go on with the next call*). An incomplete call is marked and refused at Save. **Unbind** removes every call of a platform action.

---

## File versions \{#file-versions\}

**Setup → File versions** — NomaUBL's [File Versions](../management/file-versions.md) — shows the files NomaUBL keeps versions of as a **folder tree**, found by a few letters, every folder folded. The picked file's history is beside it: the **live** file, the **framework** version an upgrade left (to review and merge), then each version with where it came from, who and why.

Two lines ticked are **compared** side by side; a version is **restored** (asked first, the current file kept as a version) or downloaded; a text file is edited live (**Edit the live file**, **Save as a new version**) or **Upload a new version**. The comment says who did it in Liberty. The **Package** mode ticks files or whole folders to **Export** as a ZIP, or **Import a ZIP…** after a confirmation.

---

## Promotion \{#promotion\}

**Setup → Promotion** — NomaUBL's [Promotion](../management/promotion.md) — moves templates, lists, jobs, connectors and settings to another NomaUBL instance, in three modes:

- **Build and promote**: the items by kind, found by a few letters, a kind ticked whole; what each takes along (the items it names, its files) is ticked with it and said. Beside, the selection, the **Target instance** (from [Promotion targets](./settings-and-security.md#lists-of-entries)), what to do with what the target already has (*Replace with mine*, *Keep theirs, add new only*) and a **Comment**. **Check on …** gives the target's plan first — *new*, *changed*, *identical*, *skipped*, *only there*, a changed item's differences key by key —, nothing written; **Promote** then writes, after a confirmation. **Download as a package** saves the selection.
- **Import a package**: a package exported by another instance, read first (its plan), applied after a confirmation.
- **History**: every export, import and push with its plan.

The page says what never travels: passwords, secrets, tokens, API keys, the licence, URLs, hosts, users and the environment's own settings.

---

## Processing \{#processing\}

The **Processing** folder runs NomaUBL's processing by hand, each task drawn as its stages; NomaUBL answers when the work is done.

| Entry | Stages | NomaUBL page |
|---|---|---|
| **Process** | **Template**, **File** (from this computer or NomaUBL's server) or **Parameters** of a connector's call, **Options** (mode, send to the platform, *Replace existing*, *Repair*, *Timings*, *Validate only* on a UBL template), **Result** | [Process Document](../processing/document.md) |
| **Extract and process** | **Source** (*NomaUBL's archive*, *The JD Edwards server*, *BI Publisher*), **Invoice** (document, type and company, or report, version and job), **Template**, **Options**, **Result** | [Extract and Process](../processing/extract-and-process.md) |
| **Validate only** | **What** (*A UBL*, *A source XML*, *A source PDF* — text or JD Edwards, read through its document), **File**, **Result** — nothing stored | [Validate](../ubl-tools/validate.md) |
| **Extraction → Archive**, **JDE server**, **BI Publisher** | An invoice's XML or UBL written to a folder; a UBE's output downloaded over SFTP; a BI Publisher job's input and outputs | [Extract Archive](../extract/extract-archive.md), [Extract FTP](../extract/extract-ftp.md), [Extract BIP](../extract/extract-bip.md) |

**Validate only** gives the findings **per invoice**: NomaUBL's log is cut by invoice, the invoices listed with their counts (or *valid*), the picked one's findings beside, the run's own lines apart (*The run*). The counts, **Copy** and **Export** cover the whole file.

:::info[JDE-specific]
*The JD Edwards server*, *BI Publisher* and the JD Edwards PDF read JD Edwards' outputs and tables. A BI Publisher job processed through an XML template is marked as taken in JD Edwards, as NomaUBL's settings say; the Extraction pages change nothing in JD Edwards.
:::

---

## Access

- The *E-invoicing developer* role gives the Setup editors that make a document an invoice — Document editor, XSL editor, UBL defaults, PDF to XML, PDF templates — and the Processing pages, without NomaUBL's settings.
- The *E-invoicing administrator* role gives everything, Actions, File versions, Promotion, Security and Settings included.

Every save and every run is written to Liberty's log with who made it; NomaUBL records Liberty's account.

---

## Tips & best practices

- **Load a sample first.** The Rules, the Identification table and the XSL editor all read better on a real sample: each field says what it reads.
- **Validate before saving a mapping.** The Validate stage checks the values being edited; Save afterwards.
- **Pick Processed as.** When one mapping serves several documents, check it as each of them: their pre-transforms and rule sets differ.
- **Check on the target before promoting.** The plan shows what a promotion would change, key by key, before anything is written.
