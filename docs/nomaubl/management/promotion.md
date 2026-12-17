---
title: Promotion
description: "Move NomaUBL configuration between instances item by item — document templates with their XSL, RTF and Schematron files, PDF templates, lists, notification rules, digests, auto-retries, lifecycle checks, connectors and settings templates — in a package whose instance keys never travel, with a preview, a field diff and a version snapshot before every write."
keywords: [NomaUBL, promotion, export, import, package, environments, dev, test, production, configuration transport, preview, diff, snapshot, instance keys, JD Edwards, SAP, NetSuite, custom ERP]
---

# Promotion

The **Promotion** page moves configuration from one instance to another — development to test, test to production — **item by item**, with the files each item uses. A promotion first shows what it would change on the target, key by key, then writes it after a version snapshot; a package does the same between instances that cannot reach each other. The keys that belong to an instance — passwords, URLs, hosts, the license, the environment name… — **never travel** and are never overwritten on the target.

Access: **Setup → Administration → Promotion**. The page has three modes: **Build and promote** (pick items and their files, check and promote them to another instance, or download them as a package), **Import a package** (apply a package to this instance, after its plan) and **History** (every export, import and promotion). A banner recalls what never travels.

---

## At a glance

<svg viewBox="0 0 1200 482" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="proml-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="proml-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="proml-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="proml-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="452" rx="14" fill="url(#proml-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Promotion</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Move templates, lists, jobs, connectors and settings to another NomaUBL instance, item by item.</text>
  <rect x="687" y="76" width="272" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="688" y="77" width="107" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="741.5" y="90.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Build and promote</text>
  <line x1="796" y1="81" x2="796" y2="93" stroke="#334155" strokeWidth="1"/>
  <text x="848.0" y="90.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Import a package</text>
  <line x1="900" y1="81" x2="900" y2="93" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="90.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">History</text>
  <rect x="240" y="106" width="720" height="22" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="250" y="121" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Passwords, secrets, tokens, API keys, the licence, URLs, hosts, users and the environment's own settings never travel.</text>
  <rect x="240" y="138" width="380" height="314" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="146" width="364" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="160.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Find an item, or a document that uses it…</text>
  <rect x="252" y="181" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="190" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">DOCUMENT TEMPLATES  1 of 9</text>
  <rect x="252" y="213" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,218.5 L256.8,220.8 L260.8,216" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="222" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">invoices</text>
  <text x="272" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards invoices</text>
  <rect x="272" y="242" width="85" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="314.5" y="252.7" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">ubl/invoices.xsl</text>
  <rect x="361" y="242" width="102" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="412.0" y="252.7" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">template/invoice.rtf</text>
  <rect x="252" y="271" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="280" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="280" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">credit_notes</text>
  <text x="272" y="294" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards credit notes</text>
  <rect x="272" y="300" width="102" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="323.0" y="310.7" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">ubl/credit_notes.xsl</text>
  <rect x="252" y="327" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,332.5 L256.8,334.8 L260.8,330" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="336" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">PDF TEMPLATES  1 taken along</text>
  <text x="272" y="354" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">invoices-modern</text>
  <rect x="380" y="344" width="64" height="15" rx="7.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="412.0" y="354.7" fill="#c084fc" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">taken along</text>
  <rect x="632" y="138" width="328" height="314" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="644" y="156" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SELECTION</text>
  <text x="644" y="176" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 item(s) · 1 taken along · 3 file(s)</text>
  <text x="644" y="202" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Target instance</text>
  <rect x="762" y="190" width="186" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="772" y="204.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">production  ▾</text>
  <text x="644" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">What the target already has</text>
  <rect x="644" y="242" width="247" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="645" y="243" width="102" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="696.0" y="256.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Replace with mine</text>
  <line x1="748" y1="247" x2="748" y2="259" stroke="#334155" strokeWidth="1"/>
  <text x="819.5" y="256.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Keep theirs, add new only</text>
  <text x="644" y="286" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Comment</text>
  <rect x="762" y="274" width="186" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="772" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">VAT exemption code</text>
  <text x="644" y="322" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">Checked on production — nothing written yet</text>
  <rect x="644" y="330" width="304" height="20" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="343.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ITEM OR FILE</text>
  <text x="794" y="343.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">THERE</text>
  <rect x="644" y="354" width="304" height="18" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="366.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="794" y="355.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="819.5" y="366.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <rect x="644" y="376" width="304" height="18" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="388.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ubl/invoices.xsl</text>
  <rect x="794" y="377.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="819.5" y="388.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <rect x="644" y="398" width="304" height="18" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="410.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices-modern</text>
  <rect x="794" y="399.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="810.0" y="410.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">new</text>
  <rect x="644" y="422" width="127" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="707.5" y="436.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Download as a package</text>
  <rect x="831" y="422" width="117" height="22" rx="5" fill="url(#proml-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="889.5" y="436.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Check on production</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three modes</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">build, import, history</text>
  <line x1="200" y1="93.0" x2="687" y2="87" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
  <rect x="20" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What never travels</text>
  <text x="30" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each instance keeps its own</text>
  <line x1="200" y1="159.0" x2="240" y2="117" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Items by kind</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">their files ticked with them</text>
  <line x1="200" y1="237.0" x2="252" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
  <rect x="20" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Taken along</text>
  <text x="30" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what an item names</text>
  <line x1="200" y1="417.0" x2="410" y2="359" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
  <rect x="1000" y="186" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="201" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Target and policy</text>
  <text x="1010" y="214" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Settings › Promotion targets</text>
  <line x1="1000" y1="203.0" x2="948" y2="202" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The target's plan</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">new, changed, identical…</text>
  <line x1="1000" y1="317.0" x2="948" y2="360" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
  <rect x="1000" y="416" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="431" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Check first</text>
  <text x="1010" y="444" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then Promote, confirmed</text>
  <line x1="1000" y1="433.0" x2="948" y2="433" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proml-arrow)"/>
</svg>

<svg viewBox="0 0 760 170" xmlns="http://www.w3.org/2000/svg" style={{width: '100%', maxWidth: '760px', margin: '24px 0', fontFamily: 'system-ui, sans-serif'}}>
  <defs><marker id="pr-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#4a9eff"/></marker></defs>
  <rect x="10" y="30" width="200" height="110" rx="10" fill="rgba(74,158,255,0.08)" stroke="#4a9eff"/>
  <text x="110" y="55" textAnchor="middle" fontSize="14" fontWeight="700" fill="currentColor">Source instance</text>
  <text x="110" y="80" textAnchor="middle" fontSize="12" fill="currentColor">Export: tick the items</text>
  <text x="110" y="100" textAnchor="middle" fontSize="12" fill="currentColor">what each takes along</text>
  <text x="110" y="120" textAnchor="middle" fontSize="12" fill="currentColor">Download as a package</text>
  <line x1="210" y1="85" x2="280" y2="85" stroke="#4a9eff" strokeWidth="2" markerEnd="url(#pr-arrow)"/>
  <rect x="285" y="30" width="190" height="110" rx="10" fill="rgba(148,163,184,0.08)" stroke="rgba(148,163,184,0.6)"/>
  <text x="380" y="55" textAnchor="middle" fontSize="14" fontWeight="700" fill="currentColor">Package (.zip)</text>
  <text x="380" y="80" textAnchor="middle" fontSize="12" fill="currentColor">manifest.json</text>
  <text x="380" y="100" textAnchor="middle" fontSize="12" fill="currentColor">items/ · files/</text>
  <text x="380" y="120" textAnchor="middle" fontSize="12" fill="currentColor">no instance keys</text>
  <line x1="475" y1="85" x2="545" y2="85" stroke="#4a9eff" strokeWidth="2" markerEnd="url(#pr-arrow)"/>
  <rect x="550" y="30" width="200" height="110" rx="10" fill="rgba(50,215,75,0.08)" stroke="rgb(50,215,75)"/>
  <text x="650" y="55" textAnchor="middle" fontSize="14" fontWeight="700" fill="currentColor">Target instance</text>
  <text x="650" y="80" textAnchor="middle" fontSize="12" fill="currentColor">Import: preview and diff</text>
  <text x="650" y="100" textAnchor="middle" fontSize="12" fill="currentColor">policy and comment</text>
  <text x="650" y="120" textAnchor="middle" fontSize="12" fill="currentColor">Apply, after snapshot</text>
</svg>

---

## What can be promoted

| Kind | Content of the item | Travels with it |
|---|---|---|
| **Document template** | A [document](./documents.md). | Its files — pre-processing XSL, indexation XSL, RTF, UBL XSLT and its PDF companion (`.pdf.json`), custom Schematron — and the [PDF template](./pdf-templates.md) it names. |
| **PDF template** | A PDF template. | — |
| **Entry form** | An [entry form](../configuration/entry-forms.md) of the invoice editor. | — (role grants stay with each environment's roles) |
| **List** | A [reference list](../configuration/reference-lists.md) or a [custom list](../configuration/custom-lists.md). | — |
| **Notification rule** | A [notification rule](./notification-rules.md). | — |
| **Analyses** · **Dashboards** | A saved [Explorer](../application/explorer.md) analysis or dashboard. | A dashboard brings the analyses of its tiles. |
| **Daily digests** · **Bulk retries** · **Status checks** | A [daily digest](../sync/scheduled-jobs/daily-digest.md), an [auto-retry](../sync/scheduled-jobs/auto-retry.md) or a [lifecycle check](../sync/scheduled-jobs/lifecycle-checks.md). | — |
| **Connector** | An API, SQL, database or FTP connector, without its secrets and targets. | — |
| **Settings template** | E-invoicing, e-reporting, directory lookup, watched folders, integrity checks, report queries or JDE print queue, without its instance keys. | — |
| **File** | The shared UBL defaults file (`ubl-defaults.xsl`, the operator values of the common XSL), and **each file a document uses** — transform, XSL, RTF, UBL stylesheet, customer Schematron, PDF layout — listed by its path with *used by …* the documents that use it. A file can be promoted alone, for example a stylesheet shared by several documents. | — |

The global settings, single sign-on and the column overrides of the NomaUBL database are never promoted: they describe the instance itself.

---

## Build and promote \{#export\}

1. **Pick the items** in the list, grouped by kind with their count (*1 of 9*). A kind's check box ticks every item of the kind; *Find an item, or a document that uses it…* narrows the list.
2. **Read what each takes along**, shown under each item: the files it uses and the items it names, ticked with it and marked *taken along* — a PDF template named by a selected document, for example.
3. The **Selection** panel counts the items, what they take along and the files (*1 item(s) · 1 taken along · 3 file(s)*); **Clear** starts again.
4. **Download as a package** saves the selection as a ZIP, for an instance this one cannot reach; to send it straight to another instance, see [Promote to another instance](#promote).

### Package content

| Entry | Content |
|---|---|
| `manifest.json` | The items with their kind and checksum, the source instance and release, the author and the date. |
| `items/` | One JSON fragment per item. |
| `files/` | The referenced files, with their path **relative to the environment root** — the `%APP_HOME%` and `%ENV%` placeholders of the properties stay valid on the target. |

### What never travels \{#instance-keys\}

Passwords, secrets, tokens, API keys, the license, URLs, hosts, users, the database schema, the environment name and colour, and the watermarks of the jobs (last BIP job, last scan, last retrieval) are **never exported**. On import, the target keeps its own values for these keys.

---

## Import a package \{#import\}

The **Import a package** mode reads a package exported by another instance, shows its plan, then applies it:

1. **Choose a package…** (a `.zip`). The page reads the manifest — source environment, release, author, date (*From …*) — and computes what it would change here, without writing anything (*What it would change here — nothing written yet*).
2. **Read the plan.** Each item and each file says what it is **There**: *new*, *changed*, *identical*, *skipped* or *only there*. **Differences** gives the number of keys changed; a line opens the key-by-key diff — key, change (*set*, *added*, *changed*, *removed*), the value here and the package's.
3. **Choose what to do with what this instance already has** — **Replace with mine** (the package's version is written) or **Keep theirs, add new only** —, and a **Comment**, recorded with the snapshots and in the history.
4. **Apply i item(s) and f file(s)** and confirm. The *Applied* column marks what was written (*Imported: … written*); **Choose another package** starts again.

What *Apply* writes:

- each item is **inserted or updated by name** in its own configuration file;
- each file is written **after a version snapshot**, visible and restorable in [File versions](./file-versions.md);
- the instance keys already present on the target **keep their value**;
- the import is **one entry of the history**, with its author and comment.

---

## Promote to another instance \{#promote\}

When the two instances can reach each other, the selection of **Build and promote** is sent straight to a target instance, without handling a ZIP file. The package is built as for a download, checked by the target, then imported there.

1. **Pick the items** (with what they take along).
2. In the **Selection** panel, choose the **Target instance** (from *Settings › Promotion targets*), **What the target already has** — **Replace with mine** or **Keep theirs, add new only** — and a **Comment** (kept in the target's versions and history).
3. **Check on …** asks the target for its plan — *new*, *changed*, *identical*, *skipped*, *only there*, a changed item's differences key by key —, and writes nothing (*Checked on … — nothing written yet*).
4. **Promote i item(s) and f file(s) to …** then writes, after a confirmation. The target takes a version snapshot before each write, and its instance keys keep their values. The page then reads *Promoted to …: i item(s) and f file(s) written*.

**Download as a package** stays for instances that cannot reach each other.

### Target instances \{#targets\}

The targets are defined once in **Setup → Administration → Settings**, list *Promotion targets*; while none is defined, the page says so (*No target yet: add one in Settings › Promotion targets*). Each target has:

| Field | Description |
|---|---|
| **Instance** | The target's name, shown in the *Target instance* list of the Promotion page. |
| **Address** | Root of the target instance, with its path prefix when it has one (e.g. `https://test.example/nomaubl`). |
| **Account** / **Password (blank keeps it)** | Account on the target, which must hold the *Settings access* feature there; leave blank when the target runs without sign-in. *Password stored* says whether one is kept. The password is stored encoded and decoded on the server only for the call. |
| **Check its certificate** | Ticked by default. When a promotion fails with *The target's certificate is not trusted*, the target has a self-signed or internal certificate: untick the option. |

The account is never sent to the browser and never travels in a package.

---

## History \{#history\}

The **History** mode lists every package exported, import applied and promotion made on the instance, newest first:

| Column | Description |
|---|---|
| **When** | Date and time. |
| **What** | *Exported*, *Imported* or *Promoted*. |
| **With** | The target of a promotion, the source of an import. |
| **By** | Who ran it. |
| **Items** / **Files** | Counts. |
| **Comment** | The comment entered. |

A line opens the entry with its full plan and differences; **History** returns to the list. A source instance keeps its promotions, a target its imports. Each entry is a JSON file under the environment's `promotions` folder.

---

## Access

- The predefined role *E-invoicing administrator* gives the page; *Reader, every application* opens it and changes nothing.
- NomaUBL applies its own rights too: **Promotion** in the Management group of NomaUBL's [Roles](../configuration/security/roles.md), and the settings grant.

The *Package* mode of [File versions](./file-versions.md#package-mode) remains available for raw files that belong to no item.

---

## Tips & best practices

- **Promote from the lower environment up.** Edit in development, check in test, then promote the same selection to production: the history keeps the record of what was moved.
- **Check on the target before promoting.** The plan shows what a promotion would change, key by key, before anything is written.
- **Read the differences before applying.** A *changed* item with an unexpected key often reveals an edit made directly on the target.
- **Use Keep theirs, add new only to add without overwriting** — for example to bring a new document to an instance whose existing documents have been tuned locally.
- **Write a meaningful comment.** It is the label of the snapshots to restore if the import has to be undone.
