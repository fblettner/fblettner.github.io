---
title: Server log
description: "The Server log screen shows the end of the NomaUBL server log file, newest lines first, one line per entry with its severity, module and sub-module, read again every 15 seconds — no shell access needed."
keywords: [NomaUBL, server log, log file, tail, troubleshooting, severity, module, stack trace, serverLogFile, JD Edwards, SAP, NetSuite, custom ERP]
---

# Server log

The **Server log** screen shows the **end of NomaUBL's server log file**, newest lines first, so an administrator can follow what the server does — a batch, a Peppol lookup, a failed transformation — without opening a shell on the host. Access: **IT → Server log**.

---

## At a glance

<svg viewBox="0 0 1200 326" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="266" rx="14" fill="url(#dgs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Server log</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The end of NomaUBL's server log, by severity and module.</text>
  <rect x="240" y="80" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Read the last  512 KB ▾</text>
  <rect x="857" y="83" width="103" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="908.5" y="95.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Live (every 15 s)</text>
  <text x="240" y="124" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/logs/nomaubl-prod.log · 0.2 MB · 2012 lines kept of 2012 read in the last 512 KB</text>
  <rect x="240" y="136" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">#</text>
  <text x="300" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEVERITY</text>
  <text x="380" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODULE</text>
  <text x="480" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUB-MODULE</text>
  <text x="590" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="164" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2012</text>
  <rect x="300" y="168.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="318.5" y="179.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="380" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">SCHEDULER</text>
  <text x="480" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">BACKGROUND</text>
  <text x="590" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Status retrieval: 12 events, 12 matched</text>
  <rect x="240" y="192" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2011</text>
  <rect x="300" y="196.0" width="37" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="318.5" y="207.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">WARN</text>
  <text x="380" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PEPPOL</text>
  <text x="480" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">LOOKUP</text>
  <text x="590" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">0225:123456789 — SMP not reachable</text>
  <rect x="240" y="220" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2010</text>
  <rect x="300" y="224.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="320.5" y="235.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERROR</text>
  <text x="380" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="480" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="590" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">R42565_8811.xml : transformation failed</text>
  <rect x="240" y="248" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2009</text>
  <rect x="300" y="252.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="318.5" y="263.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="380" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="480" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">SEND</text>
  <text x="590" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">FA-2026-00123 sent, pending at the platform</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read the last</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">64 KB to 2048 KB</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One line per entry</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">severity, module, sub-module</text>
  <line x1="200" y1="197.0" x2="240" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1000" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Read again</text>
  <text x="1010" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every 15 seconds</text>
  <line x1="1000" y1="91.0" x2="960" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What was read</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">file, size, lines kept</text>
  <line x1="1000" y1="129.0" x2="820" y2="121" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
</svg>

---

## Controls

| Control | Effect |
|---|---|
| **Read the last** | How much of the end of the file is read: `64 KB` to `2048 KB`, `512 KB` by default. When the file is larger, read further back by raising it. |
| **Live (every 15 s)** | The screen reads the end of the file again every 15 seconds. |
| **Grid tools** | Search, advanced filters (severity, module…), views, group, columns and export. |

Each line gives its number (**#**), its **Severity** (`ERROR`, `WARN`, `INFO`, `DEBUG`), its **Module** and **Sub-module** (`PROCESS`, `UBL`, `PEPPOL`, `SCHEDULER`…) and its **Message**. Stack traces stay **attached to the line that threw them**, so filtering on `ERROR` keeps the whole trace. The line above the grid gives the file read, its size and how many lines are kept out of those read in the last kilobytes.

---

## Which file is read

NomaUBL finds the file on its own: the launcher's `nomaubl-<env>.log`, or — on Linux — the file the server's output is redirected to. When the server runs under another launcher, set its path in **Server log file** in the [global settings](../../configuration/system/global.md); left blank, the automatic detection applies. If no file can be found, the screen says so and points to that setting.

---

## Access

The server log belongs to the e-invoicing administrator role. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Start from `ERROR` and `WARN`.** Filter on the severity to keep only what needs a look, then narrow with the module.
- **Follow a run live.** Launch a batch or a scan and keep the screen open: the new lines come in every 15 seconds.
- **Raise *Read the last* for an older event.** The default 512 KB covers recent activity; 1024 KB or 2048 KB go further back.
