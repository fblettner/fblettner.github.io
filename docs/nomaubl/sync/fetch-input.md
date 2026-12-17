---
title: Documents to process
description: "NomaUBL's Documents to process page — process what waits for NomaUBL in stages: a template's input folder, the JD Edwards BI Publisher jobs not taken yet, the watched folders (one folder, a date window, one file, replace or not, dry run) and the invoices received on the platform, with the processing options and one result line per document."
keywords: [NomaUBL, sync, documents to process, fetch input, batch, BI Publisher, BIP, input folder, watched folders, catch-up, received invoices, dry run, JD Edwards, SAP, NetSuite, custom ERP]
---

# Documents to process

**Sync → Documents to process** processes what waits for NomaUBL: the files of a template's input folder, the JD Edwards BI Publisher jobs not taken yet, what is new in the [watched folders](../management/watched-folders.md) and the invoices received on the platform. Each document picked goes through the same pipeline as [Processing → Extract and process](../processing/extract-and-process.md) — mode, validation, archiving, sending to the platform; this page covers what is specific to a run over several documents.

The page applies whatever the source system — JD Edwards, SAP, NetSuite or a custom ERP —, except the BI Publisher source, which reads JD Edwards.

---

## At a glance

<svg viewBox="0 0 1320 380" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="fin-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="fin-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="fin-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="fin-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="330" rx="14" fill="url(#fin-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Documents to process</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Files, BI Publisher jobs, received invoices</text>
  <rect x="240" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="97" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="269" y="100" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FROM</text>
  <text x="250" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">The template's folder</text>
  <rect x="382" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="398" cy="97" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="411" y="100" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TEMPLATE</text>
  <text x="392" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="392" y="132" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">XML</text>
  <rect x="524" y="80" width="132" height="60" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <circle cx="540" cy="97" r="7" fill="none" stroke="#c084fc" strokeWidth="1.2"/>
  <text x="553" y="100" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DOCUMENTS</text>
  <text x="534" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">2 of 3 picked</text>
  <text x="534" y="132" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">/data/in/invoices</text>
  <rect x="666" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="682" cy="97" r="7" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="695" y="100" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="676" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO · send to the platfo…</text>
  <text x="676" y="132" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Timings</text>
  <rect x="808" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="824" cy="97" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="837" y="100" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="818" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">not run yet</text>
  <line x1="372" y1="110.0" x2="382" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <line x1="514" y1="110.0" x2="524" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <line x1="656" y1="110.0" x2="666" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <line x1="798" y1="110.0" x2="808" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <rect x="952" y="98" width="128" height="26" rx="5" fill="url(#fin-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1016.0" y="114.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Process 2 selected</text>
  <rect x="240" y="160" width="840" height="170" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="254" y="174" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.0" y="188.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <text x="314" y="189" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/data/in/invoices</text>
  <rect x="254" y="208" width="812" height="24" rx="5" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="215" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="281" y="224" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="224" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILE</text>
  <rect x="254" y="236" width="812" height="24" rx="5" fill="rgba(74,158,255,0.06)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="243" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M266.5,248.5 L268.8,250.8 L272.8,246" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="281" y="252" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="252" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV_2026_00123.xml</text>
  <rect x="254" y="264" width="812" height="24" rx="5" fill="rgba(74,158,255,0.06)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="271" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M266.5,276.5 L268.8,278.8 L272.8,274" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="281" y="280" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="280" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV_2026_00124.xml</text>
  <rect x="254" y="292" width="812" height="24" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="299" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="281" y="308" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="308" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">CN_2026_00017.xml</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">From</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">four sources, picked as cards</text>
  <line x1="200" y1="97.0" x2="240" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">List</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the files of the template's folder</text>
  <line x1="200" y1="197.0" x2="254" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tick to process</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unticked files stay in the folder</text>
  <line x1="200" y1="277.0" x2="269" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="1110" y="40" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1120" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each stage says where it stands</text>
  <text x="1120" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens it</text>
  <line x1="1110" y1="57.0" x2="732.0" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="1110" y="160" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1120" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Process … selected</text>
  <text x="1120" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asks first, answers when all are done</text>
  <line x1="1110" y1="177.0" x2="1040" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="1110" y="240" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1120" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Result</text>
  <text x="1120" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">n processed, n failed, one line each</text>
  <line x1="1110" y1="257.0" x2="874.0" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
</svg>

---

## The stages \{#stages\}

The page reads as a strip of stages; each says in a few words where it stands, and a click on a stage opens it below. Picking a source moves to the template, picking a template to the documents.

| Stage | What it holds |
|---|---|
| **From** | The source, picked among four cards — see [Sources](#sources). |
| **Template** | The document template, one card per template of type *document* with its source (`XML`, `UBL`, `PDF`…) and its description. For BI Publisher, the first card is *each job's own template*. |
| **Documents** | **List** and the files or jobs found, ticked to be processed; the stage says *n of n picked* and the folder read. |
| **Options** | How each document is processed — see [Options](#options). |
| **Result** | *not run yet*, then *n processed, n failed of n* — see [Result](#result). |

**Process … selected**, at the end of the strip, asks *Process n input(s) through … ? NomaUBL answers when all are done.*, then runs the documents picked one after the other.

---

## Sources \{#sources\}

| Source | What is listed |
|---|---|
| **The template's folder** | The `.xml` files waiting in the input folder of the template picked. |
| **BI Publisher jobs** | The JD Edwards BI Publisher jobs not taken yet. |
| **Watched folders** | The folders NomaUBL watches: what is new in them, listed or processed now — see [Watched folders](#watched-folders). |
| **Received from the platform** | The invoices the platform received for the company, downloaded and processed. |

### The template's folder \{#source-folder\}

The **Documents** stage lists the `.xml` files of the template's input folder (`dirInput` of the [global settings](../configuration/system/global.md), one folder per template) as soon as the template is picked; **List** reads the folder again, and so does the end of a run. Every file is a candidate: untick those to leave for later.

### BI Publisher jobs \{#source-bip\}

**Days back** limits the list to the jobs of the last days — blank takes the *BIP Lookback (days)* of the [global settings](../configuration/system/global.md#bip-print-queue) —, then **List** shows each job with its file, its host, its template and its completion date. Only the jobs after each execution host's high-water mark are listed, so a job already taken does not come back. The template may be one document template, or *each job's own template*: NomaUBL then routes each job by its report, as its scheduler does.

:::info[JDE-specific]
The BI Publisher source reads JD Edwards' BI Publisher tables (the print queue). After processing, NomaUBL marks each job as taken in JD Edwards, as its settings say, and moves the host's high-water mark, so the next list starts after the jobs processed. See [Extract BIP](../extract/extract-bip.md) for what *input*, *output* and *both* extract.
:::

### Received from the platform \{#source-received\}

**Fetch the received invoices** asks *Download the invoices received from the platform and process them?*, then downloads the supplier invoices the platform received since the last fetch — an invoice already in NomaUBL is skipped — and runs each through the received invoices' UBL processing. The **Result** stage shows the run's log. The same fetch runs on a schedule as the *Received invoices* job of [Scheduled jobs](./scheduled-jobs/overview.md), and from the command line as [`-fetch-received`](../management/command-line.md).

---

## Watched folders \{#watched-folders\}

With **Watched folders** as source, the strip holds two stages, **From** and **Scan**. The scan reads the folders as saved in [Settings → Watched folders](../management/watched-folders.md); its fields apply to this run only and are never saved.

<svg viewBox="0 0 1200 352" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="fws-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="fws-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="fws-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="fws-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="760" height="312" rx="14" fill="url(#fws-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="30" width="200" height="56" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="47" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="269" y="50" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FROM</text>
  <text x="250" y="68" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Watched folders</text>
  <rect x="460" y="30" width="240" height="56" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <circle cx="476" cy="47" r="7" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="489" y="50" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SCAN</text>
  <text x="470" y="68" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">lists what would be taken…</text>
  <line x1="440" y1="58.0" x2="460" y2="58.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fws-flow)"/>
  <text x="240" y="114" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOLDER</text>
  <rect x="240" y="120" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Every folder</text>
  <text x="484" y="114" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SINCE (OPTIONAL)</text>
  <rect x="484" y="120" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494" y="134.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">yyyy-MM-dd</text>
  <text x="648" y="114" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UNTIL (OPTIONAL)</text>
  <rect x="648" y="120" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="658" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2026-11-25</text>
  <text x="240" y="172" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ONE FILE (OPTIONAL)</text>
  <rect x="240" y="178" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="192.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">INV_2026_00123.pdf</text>
  <text x="484" y="172" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REPLACE</text>
  <rect x="484" y="178" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494" y="192.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">As each folder is set</text>
  <rect x="678" y="178" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="708.5" y="192.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Dry run</text>
  <rect x="747" y="178" width="111" height="22" rx="5" fill="url(#fws-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="802.5" y="192.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Scan and process</text>
  <rect x="240" y="214" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="301.0" y="228.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Set up the folders</text>
  <rect x="240" y="250" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">#</text>
  <text x="284" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOLDER</text>
  <text x="454" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEMPLATE</text>
  <text x="544" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOUND</text>
  <text x="608" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NEW</text>
  <text x="678" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ALREADY TAKEN</text>
  <text x="764" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROCESSED</text>
  <text x="834" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FAILED</text>
  <text x="900" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERROR</text>
  <rect x="240" y="282" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="284" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">/data/in/invoices</text>
  <text x="454" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="544" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="608" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="678" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <text x="764" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="834" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <text x="900" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One folder or all</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">#n – directory → template</text>
  <line x1="200" y1="127.0" x2="240" y2="131" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Catch-up</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Until or One file: last scan kept</text>
  <line x1="200" y1="207.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per folder</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">found, new, taken, processed…</text>
  <line x1="200" y1="307.0" x2="240" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Window of this run</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dates as yyyy-MM-dd</text>
  <line x1="1000" y1="117.0" x2="798" y2="131" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="1000" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dry run first</text>
  <text x="1010" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then Scan and process</text>
  <line x1="1000" y1="189.0" x2="858" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="1000" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Replace, this run only</text>
  <text x="1010" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">never saved</text>
  <line x1="1000" y1="257.0" x2="574" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
</svg>

| Field | Description |
|---|---|
| **Folder** | *Every folder* or one of them, listed as `#1 – /data/in/invoices → invoices` (number, directory, template). |
| **Since (optional)** | A date (`yyyy-MM-dd`) that widens every folder's window for this run; blank keeps each folder's own window. The folders' last-scan date still moves forward. |
| **Until (optional)** | A date (`yyyy-MM-dd`): only the files up to that day, through its end — a [catch-up run](../management/watched-folders.md#catch-up). The folders' last-scan date is left as it was. |
| **One file (optional)** | A file name or a pattern (`INV_2026*.pdf`) matching the folder's own pattern, without a path: only that file is taken — again, when replace applies. Also a catch-up run. |
| **Replace** | *As each folder is set* (default), *Replace* or *No replace*: the invoices already processed are taken again, or not, whatever each folder's setting, for this run only. |

- **Dry run** lists what would be taken and processes nothing.
- **Scan and process** asks *Scan the watched folders now and process what is new in them?*, then runs the scan in NomaUBL's background; the page follows it to its end.

The result gives one line per folder — **#**, **Folder**, **Template**, **Found**, **New**, **Already taken**, **Processed**, **Failed**, **Error** — then NomaUBL's log of the run; *n processed, n failed* sums it up, *Dry run: nothing was processed.* after a dry run. **Set up the folders** opens the folders' settings. How a scan takes, converts and processes the files: [How a run works](../management/watched-folders.md#how-a-run-works).

---

## Options \{#options\}

The options apply to every document of the run. To process some documents with other options, run the page twice.

| Field | Values | Description |
|---|---|---|
| **Mode** | *Auto*, *Single*, *Burst*, *UBL* | XML template only. `AUTO` lets NomaUBL decide; `SINGLE` and `BURST` force the corresponding output strategy; `UBL` produces the UBL only. See [Modes (XML source)](../processing/document.md#modes-xml-source). |
| **Send to the platform** | *as set*, *no*; on a UBL template also *yes* | *as set* follows the [document type](../configuration/system/document-types.md); *no* never sends; *yes* forces the send of a UBL template. |
| **Language** | text | BI Publisher only: the BIP language to take (`FR`); blank takes every language. |
| **Extract** | *input*, *output*, *both* | BI Publisher only: the source XML, the output files, or both. |
| **Validate only** | box | UBL template only: the UBL is validated, nothing is sent. |
| **Replace existing** | box | An invoice already in NomaUBL is imported again and overwritten; unticked, it is skipped. |
| **Timings** | box, ticked | Each step's duration is written to the processing log. |

The **Options** stage sums them up — `AUTO · send to the platform: as set`, *Timings*.

---

## Result \{#result\}

While the documents are processed, the **Result** stage says *Processing — NomaUBL answers when all are done…*. It then shows *n processed, n failed of n.* and one line per document:

| Column | Description |
|---|---|
| **File** | The file or the BI Publisher job. |
| **Result** | `OK` or `KO`. |
| **Status** | The status given, its message, or the error. |

A line unfolds to its log — **Level**, **Module**, **Message** — or to its validation findings. A document counts as failed when its log holds an `ERROR` or a `FATAL` line; a warning does not.

---

## Access

The **Sync** menu belongs to the *E-invoicing administrator* role (see [Roles](../configuration/security/roles.md)). Processing documents, a scan of the watched folders and fetching the received invoices also need the **Run batch jobs** action (`integration.run`) in the user's NomaUBL role.

---

## Tips & best practices

- **List first, process second.** The list shows a wrong template or an empty folder before anything happens.
- **Untick rather than delete.** A file unticked stays in the folder and comes back at the next list; deleting it from the folder cannot be undone.
- **A replay does not send twice.** Ticking a document processed before, even with *Replace existing*, is safe: an invoice already sent and awaiting the platform (`9903`, `9906`), or already processed by it, is skipped and its log says why. See [A new run of the source](../application/invoices.md#source-rerun).
- **Dry run on the watched folders.** It shows what a scan would take before anything is converted.
- **Catch up without moving the mark.** *Until* and *One file* take a missed day or a missing PDF back without changing the folders' last-scan date or their settings.
- **Unattended runs belong to the scheduler.** The same sources run on a schedule as batch jobs of [Scheduled jobs](./scheduled-jobs/overview.md) — *BI Publisher (JD Edwards)*, *The template's folder*, *The watched folders*.
