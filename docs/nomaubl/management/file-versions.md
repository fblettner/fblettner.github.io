---
title: File versions
description: "NomaUBL File versions: browse the environment's file tree, read, compare and restore previous versions, edit text files in place, review the framework version an upgrade leaves, and export / import multi-file packages between environments."
keywords: [NomaUBL, file versions, version history, restore, compare, package, export, import, environment files, JD Edwards, SAP, NetSuite]
---

# File versions

The **File versions** page browses every file NomaUBL keeps versions of in an environment (XSL, RTF, XML, configuration, scripts…), shows the **version history** of each file, and lets administrators **compare** two versions, **edit text files**, **restore a previous version**, or **package files** for transfer between environments.

Access: **Setup → Administration → File versions**. The page has two modes, **History** and **Package**.

The file repository is shared across all NomaUBL deployments — the page applies whether the source ERP is JD Edwards, SAP, NetSuite or a custom system. JDE-extracted artefacts coexist with hand-edited files; their origin is recorded in the version history (see [origins](#source-badges) below).

---

## At a glance

<svg viewBox="0 0 1200 414" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="fvl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="fvl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="fvl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="fvl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="384" rx="14" fill="url(#fvl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">File versions</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Every configuration and template file NomaUBL keeps versions of: compared, restored, edited, moved.</text>
  <rect x="820" y="34" width="126" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="821" y="35" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="851.5" y="49.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">History</text>
  <line x1="883" y1="39" x2="883" y2="53" stroke="#334155" strokeWidth="1"/>
  <text x="914.5" y="49.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Package</text>
  <rect x="240" y="84" width="200" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="92" width="184" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="106.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Find a file…</text>
  <text x="252" y="132" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ backup</text>
  <text x="428" y="132" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">185</text>
  <text x="252" y="156" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ config</text>
  <text x="428" y="156" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">24</text>
  <text x="252" y="180" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ xsl</text>
  <text x="428" y="180" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">7</text>
  <rect x="246" y="191" width="188" height="20" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="268" y="204" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="428" y="204" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">41 KB</text>
  <text x="268" y="228" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">credit_notes.xsl</text>
  <text x="428" y="228" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">38 KB</text>
  <text x="268" y="252" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ubl-defaults.xsl  •</text>
  <text x="428" y="252" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">52 KB</text>
  <text x="252" y="276" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ template</text>
  <text x="428" y="276" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <text x="252" y="300" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ validation</text>
  <text x="428" y="300" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">53</text>
  <rect x="452" y="84" width="508" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="104" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">xsl/invoices.xsl</text>
  <text x="466" y="118" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">6 version(s) · last change 2 h ago by JSMITH</text>
  <rect x="466" y="128" width="112" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="522.0" y="142.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Edit the live file</text>
  <rect x="584" y="128" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="645.0" y="142.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Upload a new version</text>
  <rect x="712" y="128" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="743.0" y="142.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Download</text>
  <rect x="466" y="162" width="480" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">⇄</text>
  <text x="502" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="576" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="654" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FROM</text>
  <text x="730" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BY</text>
  <text x="794" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMMENT</text>
  <rect x="466" y="192" width="480" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="502" y="197.0" width="37" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="520.5" y="208.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">live</text>
  <text x="576" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">17/12 09:12</text>
  <text x="654" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">UI</text>
  <text x="730" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">VAT exemption code</text>
  <rect x="466" y="222" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="502" y="227.0" width="60" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="532.0" y="238.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">framework</text>
  <text x="576" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">16/12 18:00</text>
  <text x="654" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">upgrade</text>
  <text x="730" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="794" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">to review and merge</text>
  <rect x="466" y="252" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="502" y="257.0" width="27" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="515.5" y="268.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">v5</text>
  <text x="576" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15/12 14:30</text>
  <text x="654" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">API</text>
  <text x="730" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Seller identifiers</text>
  <rect x="466" y="282" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="502" y="287.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="515.5" y="298.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">v4</text>
  <text x="576" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">10/12 11:02</text>
  <text x="654" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">promotion</text>
  <text x="730" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">from recette</text>
  <rect x="466" y="312" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="502" y="317.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="515.5" y="328.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">v3</text>
  <text x="576" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">02/12 16:45</text>
  <text x="654" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">UI</text>
  <text x="730" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Line allowances</text>
  <rect x="466" y="350" width="107" height="22" rx="5" fill="url(#fvl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="519.5" y="364.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Compare v5 ⇄ live</text>
  <rect x="579" y="350" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="640.0" y="364.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Restore this version</text>
  <rect x="20" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Folder tree</text>
  <text x="30" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">found by a few letters</text>
  <line x1="200" y1="109.0" x2="248" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvl-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Framework version waiting</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a dot on the file</text>
  <line x1="200" y1="217.0" x2="350" y2="248" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvl-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">History or Package</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">export / import a ZIP</text>
  <line x1="1000" y1="51.0" x2="960" y2="46" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvl-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Edit, upload, download</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the live file, as a version</text>
  <line x1="1000" y1="137.0" x2="940" y2="139" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvl-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Live and framework</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then each version, its origin</text>
  <line x1="1000" y1="213.0" x2="946" y2="215" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvl-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two ticked, compared</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or one restored</text>
  <line x1="1000" y1="337.0" x2="946" y2="361" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvl-arrow)"/>
</svg>

---

## Layout

| Area | Contents |
|---|---|
| **Left — the folder tree** | Every versioned file of the environment, as a tree: *Find a file…* filters it, every folder is folded at first and shows its file count, a file its size. A dot marks a file whose framework version waits to be reviewed. |
| **Right — the picked file** | Its path, how many versions it has and its last change, its actions, then its history. In **Package** mode, the files ticked and the export / import actions. |

---

## The folder tree

| Element | Description |
|---|---|
| **Find a file…** | Live filter on the file path. |
| **Folders** | One per directory, folded at first; the number on the right is the number of files it holds. |
| **Files** | The short name and the size. Click to pick; the picked file is outlined. A dot: *a new framework version waits to be reviewed*. |
| **Select all (n)** *(Package mode only)* | Ticks every file currently filtered. |

In **Package** mode, every file and every folder carries a checkbox; ticking a folder ticks every file under it.

---

## History mode (default)

Picking a file in the tree opens its **version history** beside it: its path, *n version(s) · last change … by …*, and three actions:

| Action | Effect |
|---|---|
| **Edit the live file** | Opens a text file in the code editor — see [Edit mode](#edit-mode-text-files). |
| **Upload a new version** | Writes a file of the computer as the new live file, after a confirmation: *the current file is kept as a version*. |
| **Download** | Downloads the live file. |

### Version history table

| Column | Description |
|---|---|
| **⇄** | Ticks a line to compare it — see [Compare mode](#compare-mode). |
| **Version** | **live** for the file NomaUBL runs, **framework** for the framework's new version an upgrade left (to review and merge), `v1`, `v2`… for the versions kept. |
| **When** | When the version was created. |
| **From** | How the version was produced — see [origins](#source-badges) below. |
| **By** | Who produced the version: the signed-in user for a change made from the application, `system` for a change made by a job, the command line or an upgrade. |
| **Comment** | The comment captured with the version; a change made from the page names the user. |
| **Size** | Stored size of the version. |

### Origins \{#source-badges\}

| Origin | Meaning |
|---|---|
| `upload` | Uploaded as a new version, or saved from the editor. |
| `restore` | The live file kept when an older version was restored. |
| `upstream` | The shipped version of a file preserved by a framework upgrade — shown as the **framework** line, to compare against a customised live file (see [Compare a customised file with its framework version](#upstream) below). |
| `jde_bip` | Extracted from JD Edwards BIP — JDE-specific source. |
| `promotion` | Kept by a [Promotion](./promotion.md) before the file is overwritten; the comment is the one entered with the promotion. |
| *(other)* | Any other origin recognised by NomaUBL. |

### Row actions

A line of the history offers **Compare with v…** (the line just below it), **Restore this version** and **Download** (a version kept is named `<filename>.v<n>`). **Restore this version** asks first — *Make vN the live file again? The current file is kept as a version.* — and says *vN restored: it is the live file again.*

---

## Edit mode (text files) \{#edit-mode-text-files\}

**Edit the live file** opens a text file in the code editor (*Editing the live file*), with syntax colouring from the file's extension.

| Aspect | Behaviour |
|---|---|
| **Recognised text extensions** | `xml`, `xsl`, `xslt`, `json`, `txt`, `cfg`, `csv`, `html`, `htm`, `css`, `js`, `properties`, `md`, `log`. |
| **Save as a new version** | Writes the text as the new live file; the previous live file is kept as a version (*Saved as version n.*). |
| **Cancel** | Closes the editor without saving. |
| **Another file** | Picking another file in the tree with unsaved changes asks first — *The changes to … are not saved. Open the other file and lose them?* |

---

## Compare mode \{#compare-mode\}

For any **text** file (XSL, XML, JSON, SQL, properties, MD, CSS, JS, HTML, TXT, CSV, CFG, LOG…), two versions can be opened side-by-side — useful when reviewing what a template or configuration file picked up over time. The live file is one of the lines, so any version can be compared with today's state.

### Opening the comparison

Two ways to enter the comparison:

- **One-click — compare with previous.** **⇄** on a line compares it with the one below — the common case to see what that version introduced.
- **Compare two versions.** Tick two lines in the **⇄** column (*Tick two lines in the ⇄ column to compare them (n/2)*), then **Compare vA ⇄ vB**. **Untick** clears the pair.

### The side-by-side view

<div style={{border: '1px solid rgba(255,255,255,0.1)', borderRadius: '10px', overflow: 'hidden', margin: '20px 0', background: 'rgba(255,255,255,0.02)', fontSize: '12px'}}>
  <div style={{display: 'flex', alignItems: 'center', justifyContent: 'space-between', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.08)', background: 'rgba(255,255,255,0.02)'}}>
    <div style={{fontWeight: 700, fontSize: '13px'}}>invoices/invoices.xsl — v3 ↔ v4</div>
    <div style={{display: 'flex', gap: '12px', alignItems: 'center', fontSize: '12px'}}>
      <span style={{padding: '3px 9px', borderRadius: '999px', background: 'rgba(255,159,10,0.10)', border: '1px solid rgba(255,159,10,0.40)', color: '#fb923c', fontWeight: 600}}>3 changes</span>
      <span style={{opacity: 0.6}}>✕ Close</span>
    </div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '1fr 1fr', borderBottom: '1px solid rgba(255,255,255,0.08)'}}>
    <div style={{padding: '8px 14px', fontWeight: 600, fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.06em', opacity: 0.7, borderRight: '1px solid rgba(255,255,255,0.08)', background: 'rgba(255,255,255,0.03)'}}>v3 — 2026-04-12</div>
    <div style={{padding: '8px 14px', fontWeight: 600, fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.06em', opacity: 0.7, background: 'rgba(255,255,255,0.03)'}}>v4 — 2026-05-02 <span style={{marginLeft: 8, opacity: 0.55, fontStyle: 'italic', textTransform: 'none', letterSpacing: 0}}>live</span></div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '1fr 1fr', fontFamily: 'ui-monospace, monospace', fontSize: '11px', lineHeight: '1.7'}}>
    <div style={{padding: '10px 14px', borderRight: '1px solid rgba(255,255,255,0.08)'}}>
      <div><span style={{opacity: 0.4, marginRight: 10}}>17</span>&lt;xsl:variable name="<span style={{color: '#60a5fa'}}>currency</span>"&gt;</div>
      <div style={{background: 'rgba(255,69,58,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>18</span>  <span style={{color: '#f87171'}}>EUR</span></div>
      <div><span style={{opacity: 0.4, marginRight: 10}}>19</span>&lt;/xsl:variable&gt;</div>
      <div style={{opacity: 0.5}}>…</div>
      <div style={{background: 'rgba(255,69,58,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>42</span>&lt;xsl:value-of select="<span style={{color: '#f87171'}}>$amount</span>"/&gt;</div>
    </div>
    <div style={{padding: '10px 14px'}}>
      <div><span style={{opacity: 0.4, marginRight: 10}}>17</span>&lt;xsl:variable name="<span style={{color: '#60a5fa'}}>currency</span>"&gt;</div>
      <div style={{background: 'rgba(50,215,75,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>18</span>  <span style={{color: '#4ade80'}}>$header/cbc:DocumentCurrencyCode</span></div>
      <div><span style={{opacity: 0.4, marginRight: 10}}>19</span>&lt;/xsl:variable&gt;</div>
      <div style={{opacity: 0.5}}>…</div>
      <div style={{background: 'rgba(50,215,75,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>42</span>&lt;xsl:value-of select="<span style={{color: '#4ade80'}}>format-number($amount, '0.00')</span>"/&gt;</div>
    </div>
  </div>
</div>

| Aspect | Behaviour |
|---|---|
| **Layout** | Older version on the left, newer on the right. The header shows the two versions compared (*the two are the same* when nothing differs). |
| **Highlighting** | Each row coloured by change — green for added, red for removed, both shades for modified. Unchanged regions can be folded. |
| **Syntax colouring** | As in [Edit mode](#edit-mode-text-files), from the file extension. |
| **Scroll** | Synchronised between both panes — scrolling either side moves the other in lockstep. |
| **Close** | **Back to the versions** returns to the history. |

Binary files (PDF, ZIP, images…) cannot be compared — comparison is only available on the text extensions listed under [Edit mode](#edit-mode-text-files).

### Compare a customised file with its framework version \{#upstream\}

When a framework upgrade **preserves** a customised file (for example a forked `ubl-defaults.xsl` you edited by hand), the upgrade saves the newly-shipped vendor version alongside it as `<name>.upstream`. It surfaces in the version history as the **framework** line — *the framework's new version, to review and merge* —, and the file is marked by a dot in the tree.

The intended workflow:

1. Open the customised file's version history.
2. Tick the **live** line and the **framework** line in the **⇄** column.
3. **Compare** them.
4. Read precisely what the new framework version changed, and merge those changes into the customised file by hand.

The **framework** line is refreshed on every upgrade that keeps preserving the file — so `<name>.upstream` always tracks the current vendor baseline, not the one from a past release. When the upgrade eventually stops preserving the file (because the operator's changes have been merged back, or the file has been reset to the shipped default), the **framework** line stops being refreshed.

---

## Package mode

**Package** switches the page from single-file actions to **multi-file selection** for transfer between environments (*Tick files in the tree to export them as a ZIP, or import a ZIP package*).

| Action | Description |
|---|---|
| **Export** | Downloads every ticked file as a ZIP package. The caption shows the number of files selected and their total size. |
| **Import a ZIP…** | Writes the files of a package exported by another environment, after a confirmation: each file is kept as a version before it is replaced. The page says how many files were imported. |

Selection helpers: a checkbox per file, a checkbox per folder (every file under it), and **Select all (n)** for every file of the current filter. Going back to **History** clears the selection.

---

## Status messages

The page confirms each action in a line above the history: *Saved as version n.*, *vN restored: it is the live file again.*, *n file(s) imported.*, or NomaUBL's error message on failure.

---

## Access

- The predefined role *E-invoicing administrator* gives the page; *Reader, every application* opens it, downloads and compares versions and exports a package, and changes nothing.
- NomaUBL applies its own rights too: the page follows the **File Versions** page of [Roles](../configuration/security/roles.md); uploading a new version (or saving from the editor), restoring a version, and importing a package need that page or the *Settings access* feature, checked by the server ([Rights checked by the server](../configuration/security/roles.md#server-checks)).

Upload, restore and package import handle only the files of the environment's `config`, `template`, `ubl` and `xslt` folders. Hidden files, such as the master key, are never exported; a package entry outside these folders, or a hidden one, is skipped on import.

---

## Tips & best practices

- **Use the editor for in-place tweaks**, the upload for bulk replacements. Each saves a new version with its comment, easy to spot in the history.
- **Restore is non-destructive.** It keeps the current live file as a version before restoring the older one, so an accidental restore can itself be rolled back.
- **Package mode is the supported way to ship XSL / RTF templates between dev → recette → production.** Avoid hand-copying files across environments — packaging preserves the version metadata.
- **Skip JDE-extracted files (`jde_bip` source) when packaging** unless the receiving environment also runs against the same JDE — they are typically environment-specific outputs, not portable assets.
- **Keep an eye on the file count per folder** when working on large XSL trees — it's the quickest way to spot a mis-packaged subset.
- **Review the framework line after an upgrade.** A dot in the tree marks a customised file whose shipped version changed: compare the two and merge.
- **Download a historic version before restoring** if you want to keep a local copy of both the current and the historic file outside NomaUBL.
