---
title: Reports
description: "NomaUBL's reports — the integrity checks against a source system (Integrity → Integrity checks), and the audit, implementation and technical reports made as PDF or Markdown (Reports menu). Status statistics are on the Statistics dashboard, free analyses in the Data Explorer."
keywords: [NomaUBL, reports, reporting, audit report, implementation report, technical report, integrity checks, statistics, Excel export, Data Explorer, JD Edwards, SAP, NetSuite, custom ERP]
---

# Reports

NomaUBL turns the invoice, archive, lifecycle and validation data into figures and documents a team can read, without writing SQL. The **Reports** menu opens one page per report, each made by NomaUBL on demand: the [Audit report](./audit-report.md), the [Implementation report](./implementation-report.md) and the [Technical report](./technical-report.md). The **Integrity checks** — SQL checks that list what is missing or wrong compared with a source system — sit in the **Integrity** menu. The status statistics are on the [Statistics](../statistics.md) dashboard; free analyses — any field, grouping, chart or dashboard — are built in the [Data Explorer](../explorer.md).

---

## At a glance

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#rpg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Integrity checks</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">What is missing or wrong in NomaUBL compared with JD Edwards: each row a check returns is an anomaly.</text>
  <rect x="240" y="80" width="220" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CHECKS</text>
  <rect x="248" y="110" width="204" height="44" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="128" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">missing-bip</text>
  <text x="258" y="144" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">BIP print jobs not integrated</text>
  <rect x="368" y="118" width="76" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="406.0" y="128.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">can integrate</text>
  <rect x="248" y="160" width="204" height="44" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="178" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">missing-invoices</text>
  <text x="258" y="194" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoices absent from NomaUBL</text>
  <rect x="248" y="210" width="204" height="44" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="228" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">amount-differences</text>
  <text x="258" y="244" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">differences</text>
  <rect x="470" y="80" width="490" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482" y="100" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">missing-bip</text>
  <rect x="866" y="88" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="907.0" y="102.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Show the SQL</text>
  <text x="482" y="118" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">BIP print jobs of the fetch-invoices reports not integrated</text>
  <rect x="482" y="132" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="492" y="146.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Last 30 days ▾</text>
  <rect x="620" y="132" width="70" height="22" rx="5" fill="url(#rpg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="655.0" y="146.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Run</text>
  <rect x="470" y="182" width="490" height="40" rx="8" fill="rgba(255,69,58,0.06)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="482" y="207" fill="#f87171" fontSize="17" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="504" y="200" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 anomalies</text>
  <text x="504" y="214" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 248 in the source · 1 245 in the target · 640 ms</text>
  <rect x="848" y="232" width="112" height="22" rx="5" fill="url(#rpg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="904.0" y="246.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Integrate 2 picked</text>
  <rect x="470" y="262" width="490" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="506" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="576" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="646" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="696" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOB</text>
  <text x="786" y="277.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REPORT</text>
  <rect x="470" y="290" width="490" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="506" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="576" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10871</text>
  <text x="646" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="696" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">482211</text>
  <text x="786" y="305.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565</text>
  <rect x="470" y="318" width="490" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="506" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="576" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10872</text>
  <text x="646" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="696" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">482211</text>
  <text x="786" y="333.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565</text>
  <rect x="470" y="346" width="490" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="506" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="576" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">20114</text>
  <text x="646" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="696" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">482260</text>
  <text x="786" y="361.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The checks</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from the settings · can integrate</text>
  <line x1="200" y1="127.0" x2="248" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">SQL and its target</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connector, keys, compared</text>
  <line x1="1000" y1="107.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period + Run</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each row an anomaly</text>
  <line x1="1000" y1="157.0" x2="692" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The outcome</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">count, source / target, time</text>
  <line x1="1000" y1="213.0" x2="960" y2="202" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Integrate the rows ticked</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">after a confirmation</text>
  <line x1="1000" y1="267.0" x2="960" y2="243" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpg-arrow)"/>
</svg>

---

## Integrity checks \{#integrity\}

Access: **Integrity → Integrity checks**. The page lists on the left the SQL checks defined under [Integrity reports](../../configuration/system/integrity-reports.md) — each with its name, its description (or its mode: *missing in the target*, *extra in the target*, *differences*, *direct query*) and **can integrate** when it carries an action. Pick a check, a period (the last 30 days by default) and **Run**:

- A banner gives the outcome — **No anomaly**, or the number of anomalies, with the rows in the source and in the target and the duration (*cut at the row cap* when the result was truncated).
- **Show the SQL** unfolds the check: its connector, its key columns, its mode, its target and what is compared, then the queries.
- Every row of the result is one anomaly, in the grid (search, filters, columns, export).

A check that can integrate lets you tick rows and **Integrate n picked**: after a confirmation, the BI Publisher jobs ticked are extracted and processed as a normal processing — validated, stored and sent as the template is set — and the page says how many were integrated or failed, then runs the check again. See [Integrity reports](../../configuration/system/integrity-reports.md#reports-integrity) for the setup.

---

## Audit, implementation and technical reports

These three pages make a document, in PDF or Markdown, rather than a grid:

| Page | Document | Documented in |
|---|---|---|
| **Audit report** | The activity of a period — volumes, situation, backlog, lifecycle, errors, operations and consistency checks — for an internal review or an auditor. | [Audit report](./audit-report.md) |
| **Implementation report** | The documentation of the instance as it runs — architecture, built-in rules, documents and UBL mappings, platform settings, operations, security — for a hand-over file or an upgrade snapshot. | [Implementation report](./implementation-report.md) |
| **Technical report** | The developer documentation of the release — data model, flows, configuration reference, status model, API — identical on every instance. | [Technical report](./technical-report.md) |

All three are also available from the [command line](../../management/command-line.md#report), to schedule them or keep them with a release.

---

## Access \{#access\}

The e-invoicing reader, operator and administrator roles make the audit report. The integrity checks, the implementation report and the technical report belong to the administrator. Running an integrity check only reads; integrating its rows is a change. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Run the integrity checks after each night batch.** A clean result means NomaUBL holds everything the source system invoiced. Start with a short period: the anomalies come back faster, and the rows to integrate are easier to check.
- **Read the status statistics on the [Statistics](../statistics.md) dashboard.** It holds the detail table by activity, status and reason, compared with the previous period.
- **Build the recurring extractions in the [Data Explorer](../explorer.md).** A saved analysis keeps its fields, filters and view, and can go into a dashboard.
- **Keep the reports with the release.** The implementation and technical reports describe the instance and the release as they are; make them after an upgrade and file them with the hand-over documents.
