---
title: Demo corpus
description: "Fill a NomaUBL demonstration instance with fictitious but realistic data — issued invoices and credit notes from UBL files, JDE-like spools and text PDFs, supplier invoices, lifecycles, e-reporting envelopes and notifications — through the real pipelines, from Setup → Administration → Demo corpus or the command line, and reset it in one step."
keywords: [NomaUBL, demo, demonstration, sample data, corpus, fictitious invoices, demo instance, -demo, reset, training, test, JD Edwards, SAP, NetSuite, custom ERP]
---

# Demo corpus

The **demo corpus** fills a demonstration instance with fictitious but realistic data, so every page of NomaUBL can be shown or tested without a customer file: issued invoices and credit notes of every kind, supplier invoices, lifecycles with platform statuses, e-reporting envelopes and notifications. Everything goes through the **real pipelines** — UBL generation, validation, archive, processing log — but nothing is sent to a platform. The same seed gives the same corpus, and a reset removes everything the demo created.

:::warning[Demonstration instances only]
The corpus can only be created on an instance marked **Demo instance = Y**. Never set it on a customer instance.
:::

---

## At a glance

<svg viewBox="0 0 1200 390" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dco-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dco-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dco-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dco-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="356" rx="14" fill="url(#dco-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Demo corpus</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Setup → Administration → Demo corpus · the job NomaUBL demo corpus</text>
  <rect x="240" y="80" width="720" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="98" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Fill the demo corpus, or reset it…</text>
  <rect x="252" y="104" width="224.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="119.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">fill  ▾</text>
  <text x="488.0" y="98" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoices (fill)</text>
  <rect x="488.0" y="104" width="224.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="498.0" y="119.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">300</text>
  <text x="724.0" y="98" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Months, ending this month (fill)</text>
  <rect x="724.0" y="104" width="224.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="734.0" y="119.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">6</text>
  <text x="252" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Seed: the same seed, the same corpus (fill)</text>
  <rect x="252" y="156" width="194.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="171.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">2026</text>
  <text x="458.0" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Sources: any of ubl, jde, pdf, recv (fill)</text>
  <rect x="458.0" y="156" width="194.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="468.0" y="171.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ubl,jde,pdf,recv</text>
  <text x="664.0" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Environment (blank: the main one)</text>
  <rect x="664.0" y="156" width="194.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="674.0" y="171.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">—  ▾</text>
  <rect x="870.0" y="156" width="74" height="24" rx="5" fill="url(#dco-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="907.0" y="171.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Run</text>
  <rect x="240" y="220" width="720" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="238" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LOG</text>
  <text x="252" y="257" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">the progress of NomaUBL's background job, then its result</text>
  <rect x="240" y="280" width="720" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="298" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PREVIOUS RUNS</text>
  <text x="252" y="317" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">each run with its log</text>
  <rect x="240" y="346" width="113" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="296.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_ubl · UBL files</text>
  <rect x="361" y="346" width="141" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="431.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_jde · JDE-like spools</text>
  <rect x="510" y="346" width="113" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="566.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_pdf · text PDFs</text>
  <rect x="631" y="346" width="175" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="718.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_received · supplier invoices</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">fill or reset</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a reset cannot be undone</text>
  <line x1="200" y1="101.0" x2="252" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Same seed, same corpus</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reproducible demonstrations</text>
  <line x1="200" y1="177.0" x2="252" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Four demo documents</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">through the real pipelines</text>
  <line x1="200" y1="307.0" x2="240" y2="355" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environment</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the main one</text>
  <line x1="1000" y1="101.0" x2="761.0" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Run</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">refused unless a demo instance</text>
  <line x1="1000" y1="167.0" x2="944.0" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Log</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">followed to its end</text>
  <line x1="1000" y1="247.0" x2="960" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Previous runs</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">result of each run</text>
  <line x1="1000" y1="307.0" x2="960" y2="305" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
</svg>

---

## Prerequisites

| Setting | Where | Value |
|---|---|---|
| **Demo instance** | **Setup → Administration → Settings**, *Platform* › [Directories & environment](../configuration/system/global.md) | `Y` |
| **Update DB** | *Platform* › **Processing** | `Y` — the spool and PDF pipelines and the processing log must write to the database. |

The environment's stylesheets must be installed (they are, after a standard [install](./install-and-layout.md)).

---

## What the corpus contains

| Document | Source | Content |
|---|---|---|
| `demo_ubl` | UBL files | Issued invoices and credit notes covering the invoice types (380, 381, 384, 389, 261, 262), EN 16931 and the French extended profile, the transaction types (B2B, B2G, B2C, B2BINT, out of scope), every VAT category, document and line allowances and charges, prepayments, payees, tax representatives, deliveries, payment means, attachments and references. Configured with the UBL to CII [post-transform](../ubl-tools/post-transform.md). |
| `demo_jde` | JDE-like XML spools | Several invoices per file, through the XML pipeline; the mapping, generated from the shipped framework template, shows nested paths, a constant, a summed VAT total, a field found anywhere in the block and a line break. |
| `demo_pdf` | Text PDFs | Read back by the PDF-to-XML conversion: two address blocks, labelled rows, one table and regex fields for the document key. |
| `demo_received` | UBL supplier invoices | Received invoices from six fictitious French suppliers, driven through the buyer path: made available, under processing, approved, disputed, refused, paid. |

Around them:

- **Companies and customers** — five issuing companies and thirty buyers, fictitious, with valid identifiers (SIREN, VAT number, IBAN).
- **Lifecycles** — the invoices meant for the platform are driven through realistic dated paths: sent, pending, deposited, not transmitted, refused, rejected, disputed, suspended, approved, paid, with send and import failures and resends; some are marked reviewed. Nothing reaches a real platform.
- **Errors** — every invoice passes the French rule packs except a few deliberately invalid ones, to show the validation errors.
- **E-reporting** — envelopes for every completed month, generated by the real e-reporting handler, then driven to deposited, import failed or rejected.
- **Notifications** — a portal-only notification rule for refusals, rejections and failures.

---

## From the menu \{#from-the-menu\}

**Setup → Administration → Demo corpus** runs the job **NomaUBL demo corpus**. **Run** asks:

| Parameter | As delivered | What it does |
|---|---|---|
| **Fill the demo corpus, or reset it (removes what the demo made)** | `fill` | `fill` makes fictitious invoices through NomaUBL's real processing; `reset` removes every invoice, envelope, notification, file and document the demo made on the instance — it cannot be undone. |
| **Invoices (fill)** | 300 | How many invoices. |
| **Months, ending this month (fill)** | 6 | Over how many months. |
| **Seed: the same seed, the same corpus (fill)** | 2026 | The same seed gives the same invoices. |
| **Sources: any of ubl, jde, pdf, recv (fill)** | `ubl,jde,pdf,recv` | The kinds of source the invoices come from. |
| **Environment (blank: the main one)** | — | The NomaUBL environment filled or reset. |

The run refuses, nothing started, when the instance is not a demonstration instance or does not write to its database (*Update DB*). Otherwise it follows NomaUBL's background job to its end, writes its progress and result in the run log, and fails when NomaUBL's job fails. It always acts as the application's account — see [Install the application](./application.md#as-liberty) —, and is reserved to the *E-invoicing administrator* role.

---

## From the command line

```bash
java -jar nomaubl.jar -demo /opt/nomaubl/demo/config/config.json [--seed N] [--invoices 300] [--companies 5] [--customers 30] [--from yyyy-MM] [--months 6] [--sources ubl,jde,pdf,recv] [--out <dir>] [--reset] [--no-process] [--no-lifecycle]
```

| Flag | Effect |
|---|---|
| **`--seed`**, **`--invoices`**, **`--months`**, **`--sources`** | As the job's parameters. |
| **`--companies`** / **`--customers`** | Number of issuing companies (5) and buyers (30). |
| **`--from <yyyy-MM>`** | First month of the period, in place of *Months* back from today. |
| **`--out <dir>`** | Folder for the generated files. |
| **`--no-process`** | Generate the files without processing them. |
| **`--no-lifecycle`** | Process the invoices without driving their lifecycle. |
| **`--reset`** | Remove everything the demo created. |

See [Command line](../management/command-line.md#demo).

---

## Tips & best practices

- **Keep a dedicated demo environment** next to test and production, installed like the others; set *Demo instance* only there.
- **Fix the seed** for a training session or a recorded demonstration: the same invoices come back after a reset.
- **Reset before refilling.** A fill adds to what is there; a reset gives a clean base.
- **Use the corpus to try a setting** — a rule set, a post-transform, a notification rule — on hundreds of varied invoices before touching a customer instance.
