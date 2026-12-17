---
title: JDE server
description: "NomaUBL Extraction → JDE server: browse the folder of NomaUBL's SFTP connection and copy a file — a JD Edwards UBE's output, or any file dropped there — to one of NomaUBL's input folders."
keywords: [NomaUBL, SFTP, FTP, extraction, JDE server, JD Edwards file transfer, UBE, download, browse, input folder, JD Edwards, SAP, NetSuite, custom ERP]
---

# JDE server

The **JDE server** page — *a UBE's output downloaded over SFTP* — browses the folder of NomaUBL's SFTP connection and copies a picked file to one of NomaUBL's input folders, where processing can take it. The connection is NomaUBL's setting **JD Edwards file transfer** (*SFTP access to the JD Edwards output folders*), under **Settings → FTP connectors** (see [FTP connectors](../configuration/ftp-connectors.md)); this page only browses and downloads.

Access: **Processing → Extraction → JDE server**. Nothing is processed here: to download a UBE's output by its report, version and job and process it in one go, use [Extract and process](../processing/extract-and-process.md).

:::info[JDE-specific]
The connection and the page are named after JD Edwards, whose UBEs write their outputs to a folder of the JD Edwards server. The browsing and the download themselves are plain SFTP: any file of the connection's folder can be copied — an export that SAP, NetSuite or a custom ERP drops on an SFTP server is fetched the same way.
:::

---

## At a glance

<svg viewBox="0 0 1200 412" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="exf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="exf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="exf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="exf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#exf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">JDE server</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">A UBE's output downloaded over SFTP</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="98" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">JDE server: /R42565</text>
  <rect x="240" y="110" width="720" height="128" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="132" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">↑ Up</text>
  <line x1="244" y1="144" x2="956" y2="144" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="162" fill="#4a9eff" fontSize="9.5" fontFamily="ui-monospace, monospace">▸ archive</text>
  <rect x="244" y="174" width="712" height="28" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="256" y="192" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">R42565_XJDE0001_FR_123456.xml</text>
  <text x="944" y="192" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">18 KB</text>
  <line x1="244" y1="204" x2="956" y2="204" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="222" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">R42565_XJDE0001_FR_123457.xml</text>
  <text x="944" y="222" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">19 KB</text>
  <text x="240" y="262" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOLDER ON NOMAUBL'S SERVER</text>
  <rect x="240" y="270" width="630" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="284.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/prod/input</text>
  <rect x="878" y="270" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="284.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Browse</text>
  <rect x="240" y="306" width="300" height="26" rx="5" fill="url(#exf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="390.0" y="322.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Download R42565_XJDE0001_FR_123456.xml</text>
  <rect x="240" y="346" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="363" fill="#4ade80" fontSize="9.5" fontFamily="ui-monospace, monospace">Downloaded: /opt/nomaubl/prod/input/R42565_XJDE0001_FR_123456.xml</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where you are</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">inside the connection's folder</text>
  <line x1="200" y1="99.0" x2="240" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Up</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">never above that folder</text>
  <line x1="200" y1="145.0" x2="256" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click on a file picks it</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">on a folder, opens it</text>
  <line x1="200" y1="213.0" x2="256" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="20" y="276" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="291" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One of NomaUBL's folders</text>
  <text x="30" y="304" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an input folder; Browse to pick</text>
  <line x1="200" y1="293.0" x2="240" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Download</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asked first: Copy … to …?</text>
  <line x1="1000" y1="317.0" x2="540" y2="319" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="1000" y="346" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="361" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The file keeps its name</text>
  <text x="1010" y="374" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's answer below</text>
  <line x1="1000" y1="363.0" x2="960" y2="359" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
</svg>

---

## Connection not set up yet

When the SFTP connection lacks its server's address or its account, the page says so — *The SFTP connection to the JD Edwards server is not set up yet. It needs: the server's address, the account.* — and offers **Set it up**, which opens NomaUBL's settings on **JD Edwards file transfer**. Nothing else is shown until then.

---

## Browsing the JD Edwards server

The line above the list says where you are — *JDE server: /…*, or *JDE server: the connector's folder* at the start.

| Element | Description |
|---|---|
| **↑ Up** | Goes back one level. Shown inside a sub-folder only: the browsing starts at the folder the connection names and never goes above it. |
| Folder | A click opens it. Folders are listed first, then files, each by name. |
| File | A click picks it (highlighted); its size is shown in KB. |

Only the folder the SFTP connection names is read, and what lies below it; a connection that names no folder shows its own listing only. See [NomaUBL's server files](../processing/document.md#server-files).

---

## Download

| Field | Description |
|---|---|
| **Folder on NomaUBL's server** | Where the file is copied. It opens on NomaUBL's input folder; **Browse** opens *NomaUBL's server* to pick another one. The folder must be one of NomaUBL's input folders — the global one or a document's own. |
| **Download** *file* | Offered once a file is picked and the folder filled. It asks first — *Copy … to …?* — then waits for NomaUBL. |

The file keeps its remote name. NomaUBL's answer is shown under the form — *Downloaded: …* with the path written, or the error. Each download is logged with the user who ran it.

---

## Access

The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the Extraction pages.

---

## Tips & best practices

- **Point the connection at the folder the outputs land in.** The browsing never goes above it, so a folder close to the UBE outputs keeps the list short.
- **The page copies one file at a time.** For new files to be taken without an operator, use the [watched folders](../management/watched-folders.md) or the [scheduled jobs](../sync/scheduled-jobs/overview.md).
- **An existing file with the same name is overwritten.** Rename it locally afterwards if two versions must be kept.
- **Download into the input folder of the document that will process the file**, so that **Processing → Process** finds it in its own folder.
