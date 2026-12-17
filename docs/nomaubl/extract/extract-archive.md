---
title: Archive
description: "NomaUBL Extraction → Archive: write an archived invoice back to a folder of NomaUBL's server — its source XML (F564230) or the UBL 2.1 NomaUBL generated (F564231) — by its document number, type and company."
keywords: [NomaUBL, extraction, archive, invoice, XML, UBL, F564230, F564231, document number, document type, company, input folder, JD Edwards, SAP, NetSuite, custom ERP, source XML, generated UBL]
---

# Archive

The **Archive** page — *an invoice's XML or UBL written to a folder* — reads an invoice archived in NomaUBL's database and writes its file to a folder of NomaUBL's server. Two files can be taken:

- **The source XML** — the XML received when the invoice entered NomaUBL, stored in table `F564230`.
- **The generated UBL** — the EN 16931 UBL document NomaUBL produced from it, stored in table `F564231`.

Access: **Processing → Extraction → Archive**. The page works whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP — since the archive is NomaUBL's own. Nothing is processed here: to extract an invoice and process it again in one go, use [Extract and process](../processing/extract-and-process.md).

---

## At a glance

<svg viewBox="0 0 1200 310" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="exa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="exa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="exa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="exa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="270" rx="14" fill="url(#exa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Archive</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">An invoice's XML or UBL written to a folder</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOCUMENT</text>
  <rect x="240" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">42803</text>
  <text x="420" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <rect x="420" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">RI</text>
  <text x="600" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <rect x="600" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="610" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">00001</text>
  <text x="780" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT</text>
  <rect x="780" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="790" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The source XML ▾</text>
  <text x="240" y="160" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOLDER ON NOMAUBL'S SERVER</text>
  <rect x="240" y="168" width="630" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="182.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/prod/input</text>
  <rect x="878" y="168" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="182.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Browse</text>
  <rect x="240" y="204" width="90" height="26" rx="5" fill="url(#exa-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="285.0" y="220.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Extract</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="261" fill="#4ade80" fontSize="9.5" fontFamily="ui-monospace, monospace">XML extracted: /opt/nomaubl/prod/input/42803_RI_00001.xml (18 KB)</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The invoice's key</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">number in digits, type, company</text>
  <line x1="200" y1="117.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One of NomaUBL's folders</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an input folder; Browse to pick</text>
  <line x1="200" y1="185.0" x2="240" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Extract</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asked first: Write the file to …?</text>
  <line x1="200" y1="245.0" x2="240" y2="217" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">source XML or generated UBL</text>
  <line x1="1000" y1="117.0" x2="940" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's answer</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the file written, or the error</text>
  <line x1="1000" y1="247.0" x2="960" y2="257" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
</svg>

---

## Fields

| Field | Description |
|---|---|
| **Document** | The document number, in digits. |
| **Type** | The document type (e.g. `RI`, `RN`). |
| **Company** | The company code (e.g. `00001`). |
| **What** | **The source XML** (default) or **The generated UBL**. |
| **Folder on NomaUBL's server** | Where the file is written. It opens on NomaUBL's input folder; **Browse** opens *NomaUBL's server* to pick another one (**Pick this folder**). The folder must be one of NomaUBL's input folders — see [NomaUBL's server files](../processing/document.md#server-files). |

**Extract** is offered once the document, the type, the company and the folder are filled. It asks first — *Write the file to …?* — then waits for NomaUBL. An invoice is named by its document number (digits), its type and its company: a key that does not follow this is refused before NomaUBL is called.

---

## Output file naming

The file name derives from the invoice's key and from **What**:

| What | Output file |
|---|---|
| **The source XML** | `<document>_<type>_<company>.xml` |
| **The generated UBL** | `<document>_<type>_<company>_ubl.xml` |

The `_ubl` suffix lets both files sit in the same folder without overwriting each other.

---

## Result

NomaUBL's answer is shown under the form: the file written with its size (*XML extracted: …*, *UBL XML extracted: …*), or the error — for instance *No record found* when no invoice has that key. Each extraction is logged with the user who ran it.

---

## Access

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the Extraction pages.

---

## Tips & best practices

- **Take the generated UBL to recover the document NomaUBL emitted** — for a direct comparison with the platform's answer, or to validate an archived UBL again without generating it again.
- **Take the source XML to look at what was received**, without going back to the upstream system.
- **An existing file with the same name is overwritten.** Pick a dedicated folder when comparing several versions of the same invoice.
- **The folder field accepts NomaUBL's placeholders** (`%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%`): they are resolved before the folder is checked.
