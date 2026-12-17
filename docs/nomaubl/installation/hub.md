---
sidebar_label: Hub
title: Hub — several environments behind one address
description: "NomaUBL hub: nomaubl.sh hub serves an environment picker and every environment under its own path (/prod/, /test/), with an Administration screen to create, start, stop, restart and upgrade environments, set how each one starts, read its log, administer the hubs of other servers and copy the settings of a primary environment to the same environment on every server."
keywords: [NomaUBL, hub, nomaubl.sh hub, environments, environment picker, administration, upgrade, log reader, several servers, cluster, sync, primary environment, scheduled jobs, JD Edwards, SAP, NetSuite, custom ERP]
---

# Hub — several environments behind one address

The **hub** puts several NomaUBL environments behind a single address. Started with `nomaubl.sh hub start`, it serves an **environment picker** at its root and each environment under its own path — `https://server/prod/`, `https://server/test/`. Each environment stays its own Java process, with its own users, licence, master key and log, whatever the source system it processes (JD Edwards, SAP, NetSuite or a custom ERP).

The hub's **Administration** screen creates, starts, stops, restarts and upgrades the environments, sets how each one starts, reads their logs, and — when the customer runs NomaUBL on several servers — administers the hubs of the other servers and copies the settings of an environment to the same environment on each of them.

The hub is optional: an environment started with `nomaubl.sh start <env>` keeps working as described in [Service supervision](./service-and-systemd.md). The hub is driven by `nomaubl.sh` (`nomaubl.cmd` on Windows, same subcommands).

---

## At a glance

<svg viewBox="0 0 1200 500" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="hubadm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="hubadm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="hubadm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="hubadm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="456" rx="14" fill="url(#hubadm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="ui-monospace, monospace">NomaUBL</text>
  <text x="320" y="46" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Environments administration</text>
  <text x="914.68" y="46" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sign out</text>
  <text x="777.7199999999999" y="46" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Back to the environments</text>
  <rect x="665.7199999999999" y="32" width="101" height="22" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="716.2199999999999" y="46.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">New environment</text>
  <rect x="598.7199999999999" y="32" width="59" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.2199999999999" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Servers</text>
  <line x1="220" y1="62" x2="980" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="236" y="84" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THIS SERVER</text>
  <text x="322" y="84" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">srv-a · 2026.12.01.1</text>
  <rect x="236" y="94" width="352" height="92" rx="8" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="250" cy="111" r="4.5" fill="#22c55e"/>
  <text x="262" y="114" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <text x="262" y="128" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/prod/ · http://srv-a:8096/ · 4g</text>
  <rect x="525" y="103" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="550.5" y="114.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Running</text>
  <rect x="248" y="138" width="51" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="273.5" y="149.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Primary</text>
  <rect x="307" y="137" width="41" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="327.5" y="149.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Sync</text>
  <rect x="356" y="138" width="79" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="395.5" y="149.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Runs the jobs</text>
  <rect x="248" y="160" width="39" height="20" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.5" y="173.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <rect x="291" y="160" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="317.5" y="173.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart</text>
  <rect x="348" y="160" width="39" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="367.5" y="173.5" fill="#f87171" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <rect x="391" y="160" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="417.5" y="173.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Upgrade</text>
  <rect x="448" y="160" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="476.5" y="173.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="236" y="194" width="352" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <circle cx="250" cy="211" r="4.5" fill="#f59e0b"/>
  <text x="262" y="214" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <text x="262" y="228" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/test/ · port 18102 · 2g</text>
  <rect x="525" y="203" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="550.5" y="214.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Running</text>
  <rect x="248" y="238" width="39" height="20" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.5" y="251.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <rect x="291" y="238" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="317.5" y="251.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart</text>
  <rect x="348" y="238" width="39" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="367.5" y="251.5" fill="#f87171" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <rect x="391" y="238" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="417.5" y="251.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Upgrade</text>
  <rect x="448" y="238" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="476.5" y="251.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="236" y="272" width="352" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <circle cx="250" cy="289" r="4.5" fill="#64748b"/>
  <text x="262" y="292" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">demo</text>
  <text x="262" y="306" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/demo/ · started by hand</text>
  <rect x="525" y="281" width="51" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="550.5" y="292.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Stopped</text>
  <rect x="248" y="316" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="270.0" y="329.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Start</text>
  <rect x="296" y="316" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="322.5" y="329.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Upgrade</text>
  <rect x="353" y="316" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="381.5" y="329.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="236" y="360" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SRV-B</text>
  <text x="280" y="360" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.01.1</text>
  <rect x="236" y="370" width="352" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <circle cx="250" cy="387" r="4.5" fill="#22c55e"/>
  <text x="262" y="390" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <text x="262" y="404" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/prod/</text>
  <rect x="525" y="379" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="550.5" y="390.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Running</text>
  <text x="248" y="426" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">Settings from srv-a · 2026-12-01 09:12</text>
  <rect x="248" y="436" width="39" height="20" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.5" y="449.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Open</text>
  <rect x="291" y="436" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="317.5" y="449.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Restart</text>
  <rect x="348" y="436" width="39" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="367.5" y="449.5" fill="#f87171" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop</text>
  <rect x="391" y="436" width="53" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="417.5" y="449.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Upgrade</text>
  <rect x="602" y="74" width="362" height="388" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="614" y="92" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Log of prod</text>
  <text x="614" y="105" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">/opt/nomaubl/nomaubl-prod.log · 12.4 MB</text>
  <rect x="614" y="114" width="204" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="615" y="115" width="36" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="633.0" y="127.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="652" y1="119" x2="652" y2="129" stroke="#334155" strokeWidth="1"/>
  <text x="709.0" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Warnings and errors</text>
  <line x1="766" y1="119" x2="766" y2="129" stroke="#334155" strokeWidth="1"/>
  <text x="792.0" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Errors</text>
  <rect x="614" y="140" width="110" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="624" y="153.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Search…</text>
  <rect x="732" y="140" width="113" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="733" y="141" width="64" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="765.0" y="153.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">500 lines</text>
  <line x1="798" y1="145" x2="798" y2="155" stroke="#334155" strokeWidth="1"/>
  <text x="821.5" y="153.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">2 000</text>
  <rect x="855" y="145" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M857.5,150.5 L859.8,152.8 L863.8,148" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="872" y="154" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Auto-refresh</text>
  <rect x="878" y="114" width="74" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="915.0" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download</text>
  <text x="616" y="182" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">1</text>
  <rect x="632" y="171" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="181.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="182" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">SERVER</text>
  <text x="752" y="182" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">listening on port 8096</text>
  <text x="616" y="204" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">2</text>
  <rect x="632" y="193" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="203.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="204" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">SCHEDULER</text>
  <text x="752" y="204" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">fetch-status: 14 invoice(s)</text>
  <text x="616" y="226" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">3</text>
  <rect x="632" y="215" width="44" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="654.0" y="225.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">WARN</text>
  <text x="682" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">PA</text>
  <text x="752" y="226" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">retry 1/3 after HTTP 503</text>
  <text x="616" y="248" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">4</text>
  <rect x="632" y="237" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="247.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="248" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">PROCESS</text>
  <text x="752" y="248" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">invoices · ACME · 00001</text>
  <text x="616" y="270" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">5</text>
  <rect x="632" y="259" width="44" height="15" rx="7.5" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="654.0" y="269.7" fill="#f87171" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERROR</text>
  <text x="682" y="270" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">SMTP</text>
  <text x="752" y="270" fill="#f87171" fontSize="8.5" fontFamily="ui-monospace, monospace">connection refused</text>
  <text x="616" y="292" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">6</text>
  <rect x="632" y="281" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="291.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="292" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">CLUSTER</text>
  <text x="752" y="292" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">lease renewed</text>
  <text x="952" y="448" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">6 of 500 lines</text>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Servers · New environment</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">other hubs, create one</text>
  <line x1="200" y1="67.0" x2="628.2199999999999" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environment card</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">path · own address · memory</text>
  <line x1="200" y1="137.0" x2="262" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Primary · Sync</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">same settings on every server</text>
  <line x1="200" y1="187.0" x2="306" y2="147" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="222" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="237" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions</text>
  <text x="30" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">open, restart, stop, upgrade</text>
  <line x1="200" y1="239.0" x2="276" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stopped environment</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">start, upgrade, start settings</text>
  <line x1="200" y1="317.0" x2="276" y2="322" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Another server</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its environments, through its hub</text>
  <line x1="200" y1="397.0" x2="236" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="1000" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Log reader</text>
  <text x="1010" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">level, search, lines, refresh</text>
  <line x1="1000" y1="87.0" x2="844" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="1000" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Download</text>
  <text x="1010" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the lines loaded</text>
  <line x1="1000" y1="197.0" x2="942" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Level badge · module</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">errors shown in red</text>
  <line x1="1000" y1="347.0" x2="654" y2="309" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
</svg>

---

## How it works \{#how-it-works\}

| Topic | Behaviour |
|---|---|
| **Environments** | Every folder of the environments folder (`ENV_HOME` of [`nomaubl.conf`](../management/command-line.md#nomaubl-conf), the script's folder by default) that holds `config/config.json`. An environment installed with `nomaubl.sh install` appears as well as one created from Administration; it is started by hand until **Start it with the hub** is ticked in its [start settings](#start-settings). |
| **Address** | The hub listens on its own port; each environment opens under `/<environment>/`. A request to `/<environment>` is redirected to `/<environment>/`. |
| **Internal port** | Without its [own port](#start-settings), an environment started by the hub gets a free port at each start, from `18101` upward, reachable from the server only — it is reached through the hub. The port is kept in its PID file `nomaubl-<environment>.pid`. |
| **Log** | Each environment writes `nomaubl-<environment>.log` in the environments folder, as with `nomaubl.sh start`; the hub writes `nomaubl-hub.log`. |
| **Links sent by an environment** | Password reset links and [Claude's sign-in](../application/claude-mcp.md#connect) carry the environment's path without any setting. |
| **Promotion** | A [promotion target](../management/promotion.md#targets) served by a hub is given by the environment's address: `https://server/<environment>`. |
| **Names** | Lower-case letters, digits, `-` and `_`, 40 characters at most, starting with a letter or a digit; `hub`, `api`, `static` and `assets` are reserved. |

The hub itself answers in plain HTTP. For HTTPS, put a reverse proxy in front of the hub's port, as for one environment — see [Service supervision → Reverse proxy](./service-and-systemd.md#hub).

---

## Commands \{#commands\}

| Command | Effect |
|---|---|
| `nomaubl.sh hub start [port]` | Starts the hub in the background. Port: the one given, else the one of the last start, else `DEFAULT_PORT` (`8090`). The environments set to start with the hub start with it. |
| `nomaubl.sh hub stop` | Stops the hub and the environments it started. |
| `nomaubl.sh hub restart [port]` | Stops, then starts — after installing a new release. |
| `nomaubl.sh hub status` | Running or not, PID and port. |
| `nomaubl.sh hub token` | Prints a new administrator token for Administration. |
| `nomaubl.sh hub log` | Follows the hub's log (`tail -f nomaubl-hub.log`). |

```bash title="Linux / macOS"
./nomaubl.sh hub start 9000
./nomaubl.sh hub token        # prints nmh_… — keep it, it is shown once
./nomaubl.sh hub status
```

An environment started with `nomaubl.sh start` is never taken over by the hub: Administration lists it as **Outside the hub** until it is stopped with `nomaubl.sh stop <env>`.

---

## Environment picker \{#picker\}

The hub's address opens **Choose an environment**: one card per environment, with its display name and colour (the **Environment** and **Theme colour** fields of the settings' *Directories & environment* — see [Global](../configuration/system/global.md)) and its path. A stopped environment is greyed out and marked **Stopped**. A click opens the environment's own sign-in page.

Inside an environment served by the hub, **Switch environment** goes back to the picker: the grid icon of the top bar, and the link under the sign-in form.

Sign-ins and preferences are kept **per environment** in the browser: signing in to `prod` does not sign in to `test`, and the two can stay open side by side in two tabs, each with its own session, assistant history and preferences.

---

## Administration \{#administration\}

The **Administration** link under the picker asks for an **Administrator token** — one printed by `nomaubl.sh hub token`. Only the hash of a token is kept on the server; each call of the command adds a new token. As long as no token exists, Administration refuses every call. The token is kept for the browser tab; **Sign out** forgets it.

The page shows the environments on the left, grouped by server, and the log of the selected one on the right. The top bar holds **Servers**, **New environment**, **Back to the environments** and **Sign out**.

Each environment card shows:

| Element | Content |
|---|---|
| **Name and path** | Display name, `/<environment>/`, then its own address when it has an own port (a link while it runs), or its internal port, then its memory and *started by hand* when it does not start with the hub. |
| **State** | **Running**, **Stopped**, or **Outside the hub** for an environment started with `nomaubl.sh start` (*Started with nomaubl.sh start: stop it there to manage it here.*). |
| **Jobs** | With [scheduled jobs on one server](#one-server): **Runs the jobs**, or *Jobs on* the server that runs them with **Run the jobs here**. |
| **Primary** | **Primary** and **Sync** on the [primary environment](#sync); *Settings from* the primary server and the date on the others. |
| **Buttons** | **Open** (running), **Restart** and **Stop** (running) or **Start** (stopped), **Upgrade**, **Settings**. |

A click anywhere else on the card selects the environment and shows its log. **Open** opens the running environment in a new tab, through this hub or through the hub of its server.

### Create an environment \{#create\}

**New environment** opens the creation window:

| Field | Description |
|---|---|
| **Server** | Shown when [other servers](#servers) are administered: where the environment is created. |
| **Name (its path: /name/)** | Name of the environment and of its folder, e.g. `prod`. |
| **Database** | PostgreSQL or Oracle. |
| **JDBC address** | Address of the NomaUBL database. Blank: set it later in the settings' *NomaUBL database* — see [NomaUBL database](../configuration/database-connectors/nomaubl.md). |
| **User**, **Password**, **Schema** | Database account and schema (`public` by default for PostgreSQL). |
| **Licence key (optional)** | The environment's licence. |
| **Memory** | Java heap, e.g. `2g`, `512m`; blank: the JVM's default. |
| **Its own port** | Blank: through the hub only. See [Start settings](#start-settings). |
| **Start it once created** / **Start it with the hub** | Both ticked by default. |

**Create** installs the environment (as `nomaubl.sh install`), writes its database connection and licence — the password encrypted with the environment's own master key —, prepares its database (tables, default roles, a first `admin` account) and starts it. The steps are shown in the window; the preparation can take a few minutes. Sign in with `admin` / `admin`: a new password is asked at the first sign-in. Without a JDBC address, the database is not prepared: set the connection in the settings' *NomaUBL database*, then run [Initialize](../configuration/database-connectors/nomaubl.md#initialize).

### Start, stop, restart, upgrade \{#upgrade\}

**Start**, **Stop** and **Restart** act at once; a line above the list gives the outcome.

**Upgrade** asks for a confirmation: *the environment is stopped, upgraded to the release installed on its server (backup, database, settings, files), then started again if it was running. Its users are disconnected meanwhile.* The upgrade is the one of [`nomaubl.sh upgrade <env>`](./upgrade.md); its report replaces the log on the right (**Show the log** goes back). A failure says so and names the backup folder, `<environment>/backup/`. An environment started with `nomaubl.sh start` is upgraded with `nomaubl.sh upgrade`.

### Start settings \{#start-settings\}

**Settings** opens the start settings of the environment, applied at its next start or restart:

| Field | Description |
|---|---|
| **Start it with the hub** | Started by `nomaubl.sh hub start`; otherwise it is started by hand from Administration (*started by hand* on its card). |
| **Primary of its cluster** | Its settings are copied to the environment of the same name on the other servers — see [Same settings on every server](#sync). |
| **Memory** | Java heap, e.g. `2g`, `512m`; blank: the JVM's default. |
| **Its own port** | Blank: through the hub only. With a port, the environment also listens there, open to the network as with `nomaubl.sh start` — an address used before the hub keeps working, and the environment stays reachable and managed through the hub. Between `1024` and `65535`, neither the hub's port nor another environment's; a port taken by another program fails the start. Both addresses show on its card. |
| **Extra Java options** | Added after the `JAVA_OPTS` of `nomaubl.conf`, e.g. `-Duser.timezone=Europe/Paris`. |

### Log reader \{#log\}

The right-hand pane reads the end of the selected environment's log, with the file's path and size:

| Control | Effect |
|---|---|
| **All** / **Warnings and errors** / **Errors** | Level filter. Plain lines that read as a failure count as errors. |
| **Search…** | Keeps the lines that contain the text. |
| **200 / 500 / 2 000 / 10 000 lines** | Number of lines read from the end of the file (500 by default). |
| **Auto-refresh**, **Refresh** | Reloads the lines; the view stays at the end while new lines come. |
| **Download** | Saves the lines loaded as `<environment>.log`. |

Lines with a level show it as a badge, with their module apart; the headings of an upgrade report show as sections. The counter gives the lines shown out of the lines loaded.

---

## Several servers \{#servers\}

When the customer runs NomaUBL on several servers, each with its hub, one hub can administer the others. **Servers** opens:

| Section | Content |
|---|---|
| **This server** | The name shown to the other servers (blank: the host name). |
| **Other servers** | Each server added, with its address, release, *certificate not checked* when so, and its state: **Connected**, **Token refused**, **Unreachable** (with the reason). **Edit** changes it; **Remove** stops administering it — nothing changes on that server. |
| **Add a server** | **Name**, **Address of its hub** (e.g. `https://srv-b:9000`), **Its administrator token** — printed by `nomaubl.sh hub token` on that server —, **Check its certificate** (untick for a self-signed or internal certificate). On a change, a blank token keeps the stored one. |

The server must answer as a hub with that token to be added; its token is kept encrypted. In Administration, the environments then appear under each server's name with its release — *other release* when it differs from this server's — and are started, stopped, upgraded, opened and read through that server's hub; **New environment** offers the choice of the server. A server that does not answer is shown with the reason. Each server stays administrable from its own hub, and a server's own servers are administered from that server.

---

## Same settings on every server \{#sync\}

The same environment — same name, same database — can run on several servers. One of them is marked **Primary of its cluster** in its [start settings](#start-settings): its card shows **Primary** and, while it runs, **Sync**.

<svg viewBox="0 0 1200 434" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="hubsync-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="hubsync-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="hubsync-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="hubsync-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="392" rx="14" fill="url(#hubsync-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Sync of prod to the other servers</text>
  <rect x="240" y="62" width="100" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="63" width="48" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="265.0" y="76.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">srv-b</text>
  <line x1="290" y1="67" x2="290" y2="79" stroke="#334155" strokeWidth="1"/>
  <text x="315.0" y="76.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">srv-c</text>
  <text x="352" y="77" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">3 changed, 2 new, 42 identical, 2 only there · files: 2 changed, 0 new</text>
  <text x="240" y="102" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Secrets, paths, the licence and which jobs run on each server never travel; items found only on a server stay there.</text>
  <rect x="240" y="114" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KIND</text>
  <text x="400" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ITEM</text>
  <text x="600" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATE</text>
  <text x="700" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CHANGES</text>
  <text x="800" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DETAIL</text>
  <text x="900" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLIED</text>
  <rect x="240" y="142" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Document template</text>
  <text x="400" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">invoices</text>
  <rect x="600" y="145.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="625.5" y="156.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <text x="700" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <text x="800" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="168" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Connector</text>
  <text x="400" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">pa-default</text>
  <rect x="600" y="171.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="625.5" y="182.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <text x="700" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <text x="800" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="194" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Daily digest</text>
  <text x="400" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ops-digest</text>
  <rect x="600" y="197.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="616.0" y="208.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">new</text>
  <text x="700" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="800" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="220" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">File</text>
  <text x="400" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">template/invoices/invoices.xsl</text>
  <rect x="600" y="223.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="625.5" y="234.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <text x="700" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="800" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="246" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Lifecycle check</text>
  <text x="400" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">local-check</text>
  <rect x="600" y="249.0" width="41" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="620.5" y="260.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">extra</text>
  <text x="700" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="800" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="278" width="720" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="296" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">invoices</text>
  <rect x="312" y="285" width="49" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="336.5" y="295.7" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <text x="252" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KEY</text>
  <text x="452" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CHANGE</text>
  <text x="542" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ON SRV-B</text>
  <text x="752" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRIMARY</text>
  <text x="252" y="333" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sendToPA</text>
  <rect x="452" y="322" width="47" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="475.5" y="332.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <text x="542" y="333" fill="#f87171" fontSize="8.5" fontFamily="ui-monospace, monospace">N</text>
  <text x="752" y="333" fill="#4ade80" fontSize="8.5" fontFamily="ui-monospace, monospace">Y</text>
  <text x="252" y="349" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">pdfTemplate</text>
  <rect x="452" y="338" width="47" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="475.5" y="348.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed</text>
  <text x="542" y="349" fill="#f87171" fontSize="8.5" fontFamily="ui-monospace, monospace">standard</text>
  <text x="752" y="349" fill="#4ade80" fontSize="8.5" fontFamily="ui-monospace, monospace">standard-logo</text>
  <rect x="810" y="374" width="150" height="24" rx="5" fill="url(#hubsync-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="885.0" y="389.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Apply on 2 server(s)</text>
  <rect x="740" y="374" width="62" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="771.0" y="389.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Close</text>
  <rect x="20" y="58" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="73" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One server at a time</text>
  <text x="30" y="86" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what it would receive</text>
  <line x1="200" y1="75.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Item state</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">changed · new · identical · extra</text>
  <line x1="200" y1="177.0" x2="580" y2="153" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Field by field</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">click a row to compare</text>
  <line x1="200" y1="307.0" x2="242" y2="328" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Only on that server</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listed, never removed</text>
  <line x1="1000" y1="167.0" x2="640" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Primary value</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">replaces the other server's</text>
  <line x1="1000" y1="307.0" x2="820" y2="333" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="1000" y="344" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="359" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Apply</text>
  <text x="1010" y="372" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a version of each file kept first</text>
  <line x1="1000" y1="361.0" x2="960" y2="386" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
</svg>

**Sync** asks each other server what the environment of the same name would receive, then shows a preview server by server:

| Element | Content |
|---|---|
| **Summary** | Items changed, new, identical and *only there*, files changed and new. |
| **Item list** | Kind, item, state — **changed**, **new**, **identical**, **extra** (found only on that server), **skipped** —, number of changes. |
| **Differences** | A click on an item compares it field by field: key, change, value on that server, value of the primary. |
| **Apply on n server(s)** | After a confirmation, the primary's settings replace those of the other servers; a version of each file is kept first, and the jobs there re-read their settings at once. |

A sync carries the documents and their files, the connectors, the settings templates — Global and single sign-on included —, the PDF templates, entry forms, lists, digests, auto-retries, lifecycle checks, notification rules, the UBL defaults and the Explorer analyses and dashboards.

Each server **keeps**:

- its passwords, tokens and keys, its licence key, its environment name and colours;
- its paths (the directories of Global, Ghostscript, XDO, logo) and its public address, the single sign-on return address;
- the progress marks of its jobs;
- which jobs run on it and how often — unless [the jobs run on one server only](#one-server), in which case these travel too.

An item new on a server arrives **switched off** there; **nothing is removed** — an item found only on a server stays there. A server whose environment of that name uses **another database** refuses the sync: it is not the same environment, and nothing changes. A server without an environment of that name is listed as such, and there is one primary per cluster: an environment marked primary on the receiving server refuses the sync too. The sync works between environments started by their hub; on each receiving environment the card then shows *Settings from* the primary server and the date.

---

## Scheduled jobs on one server \{#one-server\}

When several servers share the same database, **Setup → Administration → Settings**, *Job defaults* › **Several servers › Run the jobs on one server only** runs the scheduled jobs and the polling command lines on one server only; another server takes over within two minutes if it stops, from where the jobs had got to — see [Global → Several servers](../configuration/system/global.md#several-servers).

In Administration, the running environments show **Runs the jobs**, or *Jobs on* the server holding them with **Run the jobs here**: after a confirmation, the jobs move to this environment's server, the other one stops running them at its next check, and a run in progress there finishes. The [Scheduled jobs](../sync/scheduled-jobs/overview.md#several-servers) page of the environment says which server runs them.

---

## Access

Administration only takes the hub's administrator token; no NomaUBL account is involved. Inside each environment, the users and [roles](../configuration/security/roles.md) are those of that environment.

---

## Tips & best practices

- **Keep the administrator token in the team's password vault.** It is shown once; a new one is printed by `nomaubl.sh hub token` at any time.
- **Give an own port to an environment already in use** when moving it behind the hub: the bookmarks and links to its former address keep working.
- **Upgrade in order.** Install the new JAR and `nomaubl.sh` next to the hub, run `nomaubl.sh hub restart`, then **Upgrade** `test` before `prod`, reading each report.
- **Preview before applying a sync**, server by server, and open the changed items to check their fields.
- **Keep the servers' clocks in sync** (NTP) when the jobs run on one server only: the servers compare times to know who runs the jobs.
