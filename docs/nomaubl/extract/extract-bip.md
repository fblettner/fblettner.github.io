---
title: BI Publisher
description: "NomaUBL Extraction → BI Publisher: write a JD Edwards BI Publisher job's input XML (F95630), its rendered outputs (F95631) or both to a folder of NomaUBL's server — read only, nothing changed in JD Edwards."
keywords: [NomaUBL, BIP, BI Publisher, JD Edwards, JDE, extraction, F9563110, F95630, F95631, print queue, RJJOBNBR, XDJOBNBR, XML, PDF, input folder]
---

# BI Publisher

The **BI Publisher** page — *a job's input and outputs* — writes what a JD Edwards **BI Publisher** job holds to a folder of NomaUBL's server. It reads three tables of the JD Edwards database:

- `F9563110` — Report Definition Job Control (the job index, keyed by `RJJOBNBR`).
- `F95630` — XMLP Data Output Repository (the **input XML**).
- `F95631` — XMLP Output Repository (the **rendered outputs** — typically PDF).

Access: **Processing → Extraction → BI Publisher**. Nothing is processed here: to extract a job and process it in one go, use [Extract and process](../processing/extract-and-process.md).

:::info[JDE-specific]
This page only applies when the source is JD Edwards. The connection and the table names are NomaUBL's setting **JD Edwards database** (see [JD Edwards database](../configuration/database-connectors/jdedwards.md)). The page says it at the top — *Reads JD Edwards' BI Publisher tables; nothing is changed in JD Edwards.*
:::

---

## At a glance

<svg viewBox="0 0 1200 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="exb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="exb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="exb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="exb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="310" rx="14" fill="url(#exb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">BI Publisher</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">A job's input and outputs</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="90" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="252" y="107" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">Reads JD Edwards' BI Publisher tables; nothing is changed in JD Edwards.</text>
  <text x="240" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOB (JOB OR JOB-REPORT)</text>
  <rect x="240" y="148" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="162.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">123456</text>
  <text x="480" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LANGUAGE (OUTPUTS)</text>
  <rect x="480" y="148" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="490" y="162.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">FR</text>
  <text x="720" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXTRACT</text>
  <rect x="720" y="148" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="730" y="162.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">input ▾</text>
  <text x="240" y="200" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOLDER ON NOMAUBL'S SERVER</text>
  <rect x="240" y="208" width="630" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="222.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/prod/input</text>
  <rect x="878" y="208" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="222.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Browse</text>
  <rect x="240" y="244" width="90" height="26" rx="5" fill="url(#exb-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="285.0" y="260.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Extract</text>
  <rect x="240" y="284" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="301" fill="#4ade80" fontSize="9.5" fontFamily="ui-monospace, monospace">Input extracted: /opt/nomaubl/prod/input/R42565_XJDE0001_123456.xml (18 KB)</text>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The BI Publisher job</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">job, or job-report for one entry</text>
  <line x1="200" y1="157.0" x2="240" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="20" y="208" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="223" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One of NomaUBL's folders</text>
  <text x="30" y="236" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an input folder; Browse to pick</text>
  <line x1="200" y1="225.0" x2="240" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="20" y="268" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="283" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Extract</text>
  <text x="30" y="296" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asked first</text>
  <line x1="200" y1="285.0" x2="240" y2="257" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read only</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing changed in JD Edwards</text>
  <line x1="1000" y1="107.0" x2="960" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">input, output or both</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the data XML, the rendered files</text>
  <line x1="1000" y1="167.0" x2="960" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="1000" y="276" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="291" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL's answer</text>
  <text x="1010" y="304" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the files written, or the error</text>
  <line x1="1000" y1="293.0" x2="960" y2="297" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
</svg>

---

## Fields

| Field | Description |
|---|---|
| **Job (job or job-report)** | The BI Publisher job number (`RJJOBNBR` in `F9563110`, `XDJOBNBR` in `F95630`). For a report running in subsystem, the number alone takes every entry the print queue holds under it; `<job>-<report job>` takes one entry. |
| **Language (outputs)** | Optional language code (e.g. `FR`): only the outputs in this language are extracted. It has no effect on the input XML. |
| **Extract** | **input** (default), **output** or **both** — see below. |
| **Folder on NomaUBL's server** | Where the files are written. It opens on NomaUBL's input folder; **Browse** opens *NomaUBL's server* to pick another one. The folder must be one of NomaUBL's input folders — see [NomaUBL's server files](../processing/document.md#server-files). |

**Extract** is offered once the job and the folder are filled. It asks first — *Write the file to …?* — then waits for NomaUBL.

### What is extracted

| Extract | Source table | Content |
|---|---|---|
| **input** | `F95630` | The data XML BI Publisher rendered the report from. Useful to work on an XSL mapping, or to process the job again. |
| **output** | `F95631` | The rendered outputs — typically PDF; XLS, HTML, RTF and ETEXT outputs are written as they are. |
| **both** | `F95630` + `F95631` | Both at once. |

The files are named after the job's report, version and number — `<report>_<version>_<job>` (e.g. `R42565_XJDE0001_123456.xml`), followed by `-<report job>` for one entry of a subsystem job. With **both**, the XML and the outputs share the same base name and sit next to each other.

---

## Result

NomaUBL's answer is shown under the form — *Input extracted: …* with the file written and its size, *n output file(s) extracted*, followed by the number of outputs —, or the error. Each extraction is logged with the user who ran it.

---

## Access

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the Extraction pages.

---

## Tips & best practices

- **Extract the input when working on an XSL mapping.** The data XML is exactly what BI Publisher renders from; the [XSL editor](../ubl-tools/xsl-editor.md) can take it as a sample.
- **Extract the output when the rendered PDF is what is needed** — for an archive or a check against the printed invoice.
- **The language only narrows the outputs.** With **input**, it changes nothing.
- **For the jobs to be taken without an operator**, use a batch job on the BI Publisher source in the [scheduled jobs](../sync/scheduled-jobs/overview.md#batch-jobs): it finds the new jobs and processes them.
- **Keep the folder dedicated.** An existing file with the same name is overwritten.
