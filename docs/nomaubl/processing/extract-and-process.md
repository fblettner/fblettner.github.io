---
title: Extract and process
description: "NomaUBL Extract and process: chain an extraction (NomaUBL's archive, the JD Edwards server, BI Publisher) and a processing run through a document template in a single click, in stages (Source, Invoice, Template, Options, Result)."
keywords: [NomaUBL, processing, extract, chained, archive, FTP, BIP, XML, UBL, JD Edwards, SAP, NetSuite, custom ERP]
---

# Extract and process

The **Extract and process** page runs an **extraction** followed by a **processing** step in a single click. It is the equivalent of running one of the *Extraction* pages and then [Process](./document.md) back-to-back, with the same parameters gathered on one page.

Access: **Processing → Extract and process**.

The page follows **five stages**, shown as cards across the top: **Source** (where the file comes from), **Invoice** (which one), **Template**, **Options** and **Result**. Each card says what it holds; a stage still missing a value is flagged.

The extraction half offers three sources:

- **NomaUBL's archive** ([Extraction → Archive](../extract/extract-archive.md)) — the invoice's archived XML (an XML template) or UBL (a UBL template), from NomaUBL's own tables, by document key.
- **The JD Edwards server** ([Extraction → JDE server](../extract/extract-ftp.md)) — a UBE's XML output, downloaded from the JD Edwards server over SFTP, by report / version / language / job.
- **BI Publisher** ([Extraction → BI Publisher](../extract/extract-bip.md)) — a BI Publisher job's input or output, read in JD Edwards' tables.

The processing half is [Process](./document.md): the pipeline (XML transformation or direct UBL validation) is selected by the document's `source` property.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP — except for the BI Publisher source, which is JD Edwards-specific.

---

## At a glance

<svg viewBox="0 0 1200 358" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="extrl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="extrl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="extrl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="extrl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="328" rx="14" fill="url(#extrl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Extract and process</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">From the archive, the JDE server or BI Publisher</text>
  <rect x="240" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="270" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="250" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaUBL's archive</text>
  <line x1="346" y1="111" x2="352" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrl-flow)"/>
  <rect x="352" y="84" width="106" height="54" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="368" cy="101" r="7" fill="none" stroke="#c084fc" strokeWidth="1.4"/>
  <text x="382" y="105" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="362" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">00123 · RI · 00001</text>
  <line x1="458" y1="111" x2="464" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrl-flow)"/>
  <rect x="464" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="480" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="494" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TEMPLATE</text>
  <text x="474" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <line x1="570" y1="111" x2="576" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrl-flow)"/>
  <rect x="576" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="592" cy="101" r="7" fill="none" stroke="#4ade80" strokeWidth="1.4"/>
  <text x="606" y="105" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="586" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO</text>
  <line x1="682" y1="111" x2="688" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrl-flow)"/>
  <rect x="688" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="704" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="718" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="698" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">not run yet</text>
  <rect x="832" y="98" width="128" height="22" rx="5" fill="url(#extrl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="896.0" y="112.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Extract and process</text>
  <rect x="240" y="152" width="720" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="172" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="254" y="210" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Document</text>
  <rect x="380" y="196" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="390" y="210.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">00123</text>
  <text x="254" y="242" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Type</text>
  <rect x="380" y="228" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="390" y="242.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">RI</text>
  <text x="254" y="274" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Company</text>
  <rect x="380" y="260" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="390" y="274.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">00001</text>
  <rect x="580" y="180" width="360" height="132" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="594" y="200" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Source</text>
  <rect x="592" y="214" width="336" height="28" rx="6" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="602" y="226" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's archive</text>
  <text x="602" y="237" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">the invoice's archived XML or UBL</text>
  <rect x="592" y="246" width="336" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602" y="258" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">The JD Edwards server</text>
  <text x="602" y="269" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">a UBE's XML output, over SFTP</text>
  <rect x="592" y="278" width="336" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602" y="290" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">BI Publisher</text>
  <text x="602" y="301" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">a job's input or output</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Five stages</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it holds</text>
  <line x1="200" y1="101.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrl-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The invoice</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">document, type and company</text>
  <line x1="200" y1="227.0" x2="380" y2="210" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrl-arrow)"/>
  <rect x="20" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Or report, version, job</text>
  <text x="30" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">JD Edwards server, BI Publisher</text>
  <line x1="200" y1="287.0" x2="380" y2="272" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrl-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Extract, then process</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">into the template's input folder</text>
  <line x1="1000" y1="101.0" x2="960" y2="109" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrl-arrow)"/>
  <rect x="1000" y="214" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three sources</text>
  <text x="1010" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">archive, JDE server, BI Publisher</text>
  <line x1="1000" y1="231.0" x2="928" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrl-arrow)"/>
</svg>

---

## Pipeline at a glance

<svg viewBox="0 0 1000 760" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ep-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="ep-arrow-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#f87171"/></marker>
    <marker id="ep-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ep-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="ep-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="ep-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="ep-g-red" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#f87171" stopOpacity="0.16"/><stop offset="100%" stopColor="#f87171" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="405" y="20" width="190" height="50" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="50" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Extract &amp; Process</text>
  <rect x="410" y="100" width="180" height="50" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="124" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Source</text>
  <text x="500" y="140" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">decision</text>
  <line x1="500" y1="70" x2="500" y2="100" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ep-arrow)"/>
  <rect x="40" y="190" width="220" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="214" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📦 Extract Archive</text>
  <text x="150" y="232" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564230 / F564231</text>
  <rect x="380" y="190" width="240" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="214" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🌐 Extract FTP</text>
  <text x="500" y="232" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">SFTP server</text>
  <rect x="740" y="190" width="220" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="850" y="214" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🖨 Extract BIP</text>
  <text x="850" y="232" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">JDE Print Queue</text>
  <path d="M 410 130 L 150 130 L 150 190" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="280" y="122" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Archive</text>
  <line x1="500" y1="150" x2="500" y2="190" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#ep-arrow)"/>
  <text x="510" y="172" fontSize="9" fill="#4a9eff" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">FTP</text>
  <path d="M 590 130 L 850 130 L 850 190" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="720" y="122" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">BIP</text>
  <rect x="380" y="290" width="240" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="314" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Extracted file</text>
  <text x="500" y="332" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">in dirInput/template/</text>
  <line x1="150" y1="250" x2="380" y2="295" stroke="#4a9eff" strokeWidth="1.3" markerEnd="url(#ep-arrow)"/>
  <line x1="500" y1="250" x2="500" y2="290" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#ep-arrow)"/>
  <line x1="850" y1="250" x2="620" y2="295" stroke="#4a9eff" strokeWidth="1.3" markerEnd="url(#ep-arrow)"/>
  <rect x="410" y="380" width="180" height="50" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="402" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Extraction OK?</text>
  <text x="500" y="420" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">decision</text>
  <line x1="500" y1="350" x2="500" y2="380" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ep-arrow)"/>
  <rect x="40" y="380" width="220" height="50" rx="10" fill="url(#ep-g-red)" stroke="#f87171" strokeWidth="1.4"/>
  <text x="150" y="402" fill="#f87171" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⛔ Halt</text>
  <text x="150" y="420" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">skip processing</text>
  <line x1="410" y1="405" x2="260" y2="405" stroke="#f87171" strokeWidth="1.4" markerEnd="url(#ep-arrow-red)"/>
  <text x="335" y="397" fontSize="9" fill="#f87171" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">No</text>
  <rect x="410" y="460" width="180" height="50" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="482" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Document source</text>
  <text x="500" y="500" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">decision</text>
  <line x1="500" y1="430" x2="500" y2="460" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ep-arrow)"/>
  <text x="510" y="448" fontSize="9" fill="#4a9eff" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">Yes</text>
  <rect x="100" y="550" width="280" height="60" rx="10" fill="url(#ep-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="240" y="576" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Process Document (XML)</text>
  <text x="240" y="594" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">SINGLE / BURST / UBL / AUTO</text>
  <rect x="620" y="550" width="280" height="60" rx="10" fill="url(#ep-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="760" y="576" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Process Document (UBL)</text>
  <text x="760" y="594" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">Validate / Persist / Submit</text>
  <path d="M 410 510 L 240 510 L 240 550" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="320" y="502" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">XML</text>
  <path d="M 590 510 L 760 510 L 760 550" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="680" y="502" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">UBL</text>
  <rect x="40" y="660" width="200" height="60" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="4 3"/>
  <text x="140" y="684" fill="#4a9eff" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Post-generation</text>
  <text x="140" y="702" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">JDE job status update</text>
  <rect x="410" y="660" width="180" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="684" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Processing Result</text>
  <text x="500" y="702" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">aggregated outcome</text>
  <path d="M 100 580 L 60 580 L 60 690 L 40 690" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#ep-arrow-slate)"/>
  <line x1="240" y1="690" x2="410" y2="690" stroke="#94a3b8" strokeWidth="1.3" markerEnd="url(#ep-arrow-slate)"/>
  <path d="M 380 580 L 410 580 L 410 660" stroke="#94a3b8" strokeWidth="1.3" fill="none" markerEnd="url(#ep-arrow-slate)"/>
  <line x1="760" y1="610" x2="590" y2="690" stroke="#94a3b8" strokeWidth="1.3" markerEnd="url(#ep-arrow-slate)"/>
</svg>

The run has two phases. The extraction phase writes a file to `dirInput/<template>/`; on success, the matching processing pipeline picks it up. Any failure on the extraction step stops the chain — the processing phase is skipped and only the extraction's message is shown.

---

## Source

The **Source** stage picks one of the three extraction channels — **NomaUBL's archive**, **The JD Edwards server** or **BI Publisher** —; the **Invoice** stage then asks what that source needs.

### NomaUBL's archive

Pulls an archived document by its database key.

| Field | Description |
|---|---|
| **Document** | Document number — primary key of the archived document. |
| **Type** | Document type code (e.g. `RI`, `RN`). |
| **Company** | Company code (e.g. `00001`). |

The extracted file is written to `dirInput/<template>/` (with `%TEMPLATE%` resolved) under the name `<DOC>_<DCT>_<KCO>.xml` (or `_ubl.xml` if the source side is UBL). See [Extraction → Archive](../extract/extract-archive.md) for the full reference.

### The JD Edwards server

Downloads a UBE's output from the SFTP connection of NomaUBL's settings (see [NomaUBL's server files](./document.md#server-files)).

| Field | Description |
|---|---|
| **Report** | JDE-style report name (e.g. `R42565`). |
| **Version** | Report version (e.g. `XJDE0001`). |
| **Language** | Language code (e.g. `FR`). |
| **Job** | JDE job number. |

The extracted file is written to `dirInput/<template>/<REPORT>_<VERSION>_<LANG>_<JOB>.xml`. See [Extraction → JDE server](../extract/extract-ftp.md) for the full reference.

### BI Publisher

Extracts a job from the JDE BIP Print Queue.

| Field | Description |
|---|---|
| **Job** | JDE BIP job number (`RJJOBNBR`). |
| **Language** | Optional BIP language filter. |
| **Extract** | *input* (XML), *output* or *both*. See [Extraction → BI Publisher](../extract/extract-bip.md) for the semantics of each. |

The extracted file's base name (`<report>_<version>_<job>`) is reused as the input for the processing step.

---

## Processing

The **Template** stage picks the document to run. The pipeline follows the document's source, shown read-only under it (*XML spool* or *UBL — already-formed UBL*), and the options below change with it. The **Options** stage follows it, as on [Process](./document.md#stages): *Timings* is available in both cases.

### XML-source document

Equivalent to running [Process](./document.md) on the just-extracted file when the chosen template's `source = XML`.

| Field | Description |
|---|---|
| **Template** | Document — required. Drives the XSL pipeline and the validation rule set. |
| **Mode** | `AUTO`, `SINGLE`, `BURST` or `UBL`. See [Process — Modes (XML source)](./document.md#modes-xml-source). |
| **Replace existing** | Unticked keeps existing invoices untouched; ticked re-imports them. |
| **Send to the platform** | *as set* (default) or *no*. |

After a successful run, when the source is **BI Publisher**, NomaUBL marks the job as taken in JD Edwards, as its settings say; the result says what was done there (*In JD Edwards: …*).

### UBL-source document

Equivalent to running [Process](./document.md) on the just-extracted file when the chosen template's `source = UBL`. The extracted file must already be UBL — typical when:

- the **NomaUBL's archive** source reads a UBL template's invoice;
- the upstream system emits UBL directly;
- the **BI Publisher** source is set to extract the *output* and the JDE report emits UBL XML as its output (not PDF). In that case the UBL files retrieved from `F95631` are picked up directly by the UBL pipeline — no XSL transformation runs.

| Field | Description |
|---|---|
| **Validate only** | Unticked: the full pipeline; ticked: validation only. |
| **Replace existing** | Ticked overwrites an existing invoice; unticked skips it. |
| **Send to the platform** | *as set*, *yes* or *no*. |

The `(doc, dct, kco)` primary key is parsed from the invoice's `cbc:ID` via the document's `idPattern` regex — filenames can be anything. See [Document editor → Document key](../management/documents.md#key-extraction-from-cbcid-when-source--ubl) for the regex setup.

#### Combinations not supported

| Source | Document source | Status |
|---|---|---|
| BI Publisher, *Extract = both* | UBL | Not supported — the extracted set contains both XML and rendered output, which cannot be processed as UBL. |
| BI Publisher, *Extract = both* with multiple output rows | XML | Rejected — the extraction produces several files, the XML pipeline expects a single file per run. |

A clear error appears in the **Result** when one of these combinations is attempted.

---

## Results

**Extract and process** asks first — *Extract the invoice into …'s input folder and process it?* —, then the **Result** stage shows:

- what the extraction did (*Extracted: …*), first, while the run goes on;
- the processing's outcome and NomaUBL's log lines (Severity / Module / Message), once the extraction succeeded and the processing actually ran;
- for BI Publisher, what was done in JD Edwards (*In JD Edwards: …*).

If the extraction fails, the processing step is skipped — the chained run halts on the first failure.

---

## Access

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the Processing pages; NomaUBL applies its own rights too, each call being made as the signed-in user.

:::info[JDE-specific]
*The JD Edwards server* and *BI Publisher* read JD Edwards' outputs and tables. A BI Publisher job processed through an XML template is marked as taken in JD Edwards, as NomaUBL's settings say; the Extraction pages change nothing in JD Edwards.
:::

---

## Tips & best practices

- **Use *Extract and Process* for single ad-hoc runs.** The page combines two operations on one screen, so retrieving and processing one document needs a single click. For repeated unattended runs, prefer [Fetch Input](../sync/fetch-input.md) — it iterates the same pipeline in batch.
- **Match the document's source to the extraction output.** The combinations table above lists the unsupported pairs; cross-check the BI Publisher extract mode against the document's source before running.
- **For a BI Publisher workflow, pick an XML-source document.** On success NomaUBL marks the job as taken in JD Edwards — without it, the same job will be extracted again on the next run.
- **The extraction's message is the diagnostic.** When something goes wrong on the extraction side (missing job, file not found, SFTP credentials), the message returned by the extract API is the canonical diagnostic — read it before re-running.
- **Do not send while iterating on a template.** *Send to the platform: no* — use it during template development to avoid producing duplicate PA submissions across iterations.
- **Extracting the same job again is safe.** An invoice already sent and awaiting the platform (`9903`, `9906`), or already processed by it, is skipped by the processing step and not sent again — the processing result and the invoice say why. See [A new run of the source](../application/invoices.md#source-rerun).
