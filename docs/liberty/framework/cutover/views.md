---
title: Plan views
description: "The four views of a Liberty Next cutover plan: Overview (figures, phases, teams, what needs attention, what comes next), Tasks (searched, filtered, changed beside the list), Timeline (bars, dependencies, milestones, now, the end to reach, the critical path highlighted, Narrower / Fit / Wider) and the Excel runbook."
keywords: [Liberty Next, cutover plan, timeline, Gantt, critical path, milestone, runbook, Excel, go-live, tasks, overview]
---

# Plan views

An open [cutover plan](./overview.md) shows four views, picked from the cards under its header: **Overview**, **Tasks**, **Timeline** and **Runs**. The page remembers the last view used. This page covers the first three and the **Excel runbook**; the runs are described in [Rehearsals and go-live](./runs.md).

---

## At a glance

<svg viewBox="0 0 1200 516" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cog-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cog-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cog-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cog-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="480" rx="14" fill="url(#cog-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <defs><marker id="cog-dep" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#94a3b8"/></marker></defs>
  <rect x="650" y="41" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="667" y="50" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Highlight the critical path</text>
  <rect x="840" y="36" width="120" height="22" rx="5" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="854" y="51" fill="#94a3b8" fontSize="12" textAnchor="middle" fontFamily="system-ui, sans-serif">−</text>
  <text x="900" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⤢ Fit</text>
  <text x="946" y="51" fill="#94a3b8" fontSize="12" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <line x1="868" y1="40" x2="868" y2="54" stroke="#334155"/><line x1="932" y1="40" x2="932" y2="54" stroke="#334155"/>
  <rect x="240" y="68" width="720" height="396" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="616.0" y="104" width="294.0" height="360" fill="rgba(255,255,255,0.025)"/>
  <rect x="868.0" y="104" width="28.0" height="360" fill="rgba(255,69,58,0.12)"/>
  <line x1="490.0" y1="74" x2="490.0" y2="464" stroke="#475569" strokeWidth="1"/>
  <text x="494.0" y="83" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Dec 12</text>
  <text x="494.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">21:00</text>
  <line x1="574.0" y1="74" x2="574.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="578.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">23:00</text>
  <line x1="616.0" y1="74" x2="616.0" y2="464" stroke="#475569" strokeWidth="1"/>
  <text x="620.0" y="83" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Dec 13</text>
  <text x="620.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">00:00</text>
  <line x1="658.0" y1="74" x2="658.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="662.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">01:00</text>
  <line x1="742.0" y1="74" x2="742.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="746.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">03:00</text>
  <line x1="826.0" y1="74" x2="826.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="830.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">05:00</text>
  <line x1="549.5" y1="98" x2="549.5" y2="464" stroke="#f87171" strokeWidth="1.6" strokeDasharray="4 3"/>
  <text x="549.5" y="102" fill="#f87171" fontSize="7" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NOW</text>
  <line x1="868.0" y1="98" x2="868.0" y2="464" stroke="#f87171" strokeWidth="1.8"/>
  <text x="865.0" y="102" fill="#f87171" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">MUST END · DEC 13, 06:00</text>
  <line x1="240" y1="104" x2="960" y2="104" stroke="#1f2937" strokeWidth="1"/>
  <line x1="490" y1="68" x2="490" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="119.5" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.1em" fontFamily="system-ui, sans-serif">FREEZE</text>
  <text x="480" y="119.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">2/5</text>
  <path d="M490.0,113.0 H598.5 V122.0 L593.5,118.0 H495.0 L490.0,122.0 Z" fill="#e2e8f0"/>
  <line x1="240" y1="128" x2="960" y2="128" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="143.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.01</text>
  <text x="306" y="143.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Banner to the users</text>
  <text x="456" y="143.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 15</text>
  <circle cx="474" cy="140.0" r="8" fill="#4a9eff"/>
  <text x="474" y="143.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="490.0" y="134.0" width="10.5" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <rect x="490.0" y="134.0" width="10.5" height="12" rx="4" fill="#4ade80"/>
  <line x1="240" y1="152" x2="960" y2="152" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="167.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.02</text>
  <text x="306" y="167.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Wait for the end of the b…</text>
  <text x="456" y="167.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="164.0" r="8" fill="#fb923c"/>
  <text x="474" y="167.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">OP</text>
  <rect x="500.5" y="158.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <rect x="500.5" y="158.0" width="42.0" height="12" rx="4" fill="#4ade80"/>
  <line x1="240" y1="176" x2="960" y2="176" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="191.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.03</text>
  <text x="306" y="191.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Stop the servers</text>
  <text x="456" y="191.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 20</text>
  <circle cx="474" cy="188.0" r="8" fill="#4ade80"/>
  <text x="474" y="191.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JS</text>
  <rect x="542.5" y="182.0" width="14.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <rect x="542.5" y="182.0" width="7.0" height="12" rx="4" fill="#a78bfa"/>
  <line x1="240" y1="200" x2="960" y2="200" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="215.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.04</text>
  <text x="306" y="215.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Backup of the databases</text>
  <text x="456" y="215.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="212.0" r="8" fill="#c084fc"/>
  <text x="474" y="215.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">DB</text>
  <rect x="556.5" y="206.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="224" x2="960" y2="224" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="239.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.05</text>
  <text x="306" y="239.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Snapshot the databases (r…</text>
  <text x="456" y="239.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 30</text>
  <circle cx="474" cy="236.0" r="8" fill="#c084fc"/>
  <text x="474" y="239.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">DB</text>
  <rect x="556.5" y="230.0" width="21.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="248" x2="960" y2="248" stroke="#151d2e" strokeWidth="1"/>
  <text x="252" y="263.5" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.1em" fontFamily="system-ui, sans-serif">SERVERS</text>
  <text x="480" y="263.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">0/2</text>
  <path d="M598.5,257.0 H703.5 V266.0 L698.5,262.0 H603.5 L598.5,266.0 Z" fill="#e2e8f0"/>
  <line x1="240" y1="272" x2="960" y2="272" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="287.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.1.01</text>
  <text x="306" y="287.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Update the system tables</text>
  <text x="456" y="287.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="284.0" r="8" fill="#f87171"/>
  <text x="474" y="287.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">MJ</text>
  <rect x="598.5" y="278.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="296" x2="960" y2="296" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="311.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.1.02</text>
  <text x="306" y="311.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Install the release on th…</text>
  <text x="456" y="311.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 30</text>
  <circle cx="474" cy="308.0" r="8" fill="#f87171"/>
  <text x="474" y="311.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">MJ</text>
  <rect x="640.5" y="302.0" width="63.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="320" x2="960" y2="320" stroke="#151d2e" strokeWidth="1"/>
  <text x="252" y="335.5" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.1em" fontFamily="system-ui, sans-serif">PACKAGES</text>
  <text x="480" y="335.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">0/2</text>
  <path d="M703.5,329.0 H854.0 V338.0 L849.0,334.0 H708.5 L703.5,338.0 Z" fill="#e2e8f0"/>
  <line x1="240" y1="344" x2="960" y2="344" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="359.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.2.01</text>
  <text x="306" y="359.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Build and deploy the pack…</text>
  <text x="456" y="359.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">3 h 15</text>
  <circle cx="474" cy="356.0" r="8" fill="#f87171"/>
  <text x="474" y="359.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">MJ</text>
  <rect x="703.5" y="350.0" width="136.5" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="368" x2="960" y2="368" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="383.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.2.02</text>
  <text x="306" y="383.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Start the servers</text>
  <text x="456" y="383.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 20</text>
  <circle cx="474" cy="380.0" r="8" fill="#4ade80"/>
  <text x="474" y="383.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JS</text>
  <rect x="840.0" y="374.0" width="14.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="392" x2="960" y2="392" stroke="#151d2e" strokeWidth="1"/>
  <text x="252" y="407.5" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.1em" fontFamily="system-ui, sans-serif">TESTS</text>
  <text x="480" y="407.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">0/2</text>
  <path d="M854.0,401.0 H896.0 V410.0 L891.0,406.0 H859.0 L854.0,410.0 Z" fill="#e2e8f0"/>
  <line x1="240" y1="416" x2="960" y2="416" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="431.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">4.1.01</text>
  <text x="306" y="431.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Smoke test of the key pro…</text>
  <text x="456" y="431.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="428.0" r="8" fill="#facc15"/>
  <text x="474" y="431.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BU</text>
  <rect x="854.0" y="422.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="440" x2="960" y2="440" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="455.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">4.1.02</text>
  <text x="306" y="455.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Go / no-go: open to the u…</text>
  <text x="456" y="455.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 00</text>
  <circle cx="474" cy="452.0" r="8" fill="#22d3ee"/>
  <text x="474" y="455.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PR</text>
  <rect x="890.0" y="446.0" width="12" height="12" rx="2" fill="#f87171" transform="rotate(45 896.0 452.0)"/>
  <text x="908.0" y="455.5" fill="#f87171" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Dec 13, 06:40</text>
  <line x1="240" y1="464" x2="960" y2="464" stroke="#151d2e" strokeWidth="1"/>
  <path d="M500.5,140.0 H505.5 V152.0 H493.5 V164.0 H499.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M542.5,164.0 H547.5 V176.0 H535.5 V188.0 H541.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M556.5,188.0 H561.5 V200.0 H549.5 V212.0 H555.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M556.5,188.0 H561.5 V224.0 H549.5 V236.0 H555.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M598.5,212.0 H603.5 V272.0 H591.5 V284.0 H597.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M640.5,284.0 H645.5 V296.0 H633.5 V308.0 H639.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M703.5,308.0 H708.5 V344.0 H696.5 V356.0 H702.5" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M840.0,356.0 H845.0 V368.0 H833.0 V380.0 H839.0" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M854.0,380.0 H859.0 V416.0 H847.0 V428.0 H853.0" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <path d="M896.0,428.0 H901.0 V440.0 H889.0 V452.0 H895.0" fill="none" stroke="#94a3b8" strokeWidth="1" opacity="0.8" markerEnd="url(#cog-dep)"/>
  <rect x="240" y="479" width="20" height="8" rx="2" fill="#4ade80"/>
  <text x="265" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Done</text>
  <rect x="298.04" y="479" width="20" height="8" rx="2" fill="#a78bfa"/>
  <text x="323.04" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">In progress</text>
  <rect x="389.40000000000003" y="479" width="20" height="8" rx="2" fill="rgba(167,139,250,0.28)"/>
  <text x="414.40000000000003" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Still to do</text>
  <rect x="480.76000000000005" y="479" width="20" height="8" rx="2" fill="#fb923c"/>
  <text x="505.76000000000005" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Review</text>
  <rect x="548.32" y="479" width="20" height="8" rx="2" fill="#f87171"/>
  <text x="573.32" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Failed</text>
  <path d="M615.8800000000001,483 H631.8800000000001" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-dep)"/>
  <text x="637.8800000000001" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Waits for</text>
  <rect x="694.7200000000001" y="480" width="20" height="5" fill="#e2e8f0"/>
  <text x="719.7200000000001" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Section</text>
  <rect x="769.0400000000002" y="478" width="8" height="8" rx="1" fill="#f87171" transform="rotate(45 773.0400000000002 482)"/>
  <text x="783.0400000000002" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Milestone</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Critical path</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the rest dimmed</text>
  <line x1="200" y1="47.0" x2="648" y2="46" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Section</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its span, tasks done / tasks</text>
  <line x1="200" y1="107.0" x2="252" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Task row</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">code · duration · initials</text>
  <line x1="200" y1="187.0" x2="264" y2="164" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="20" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Legend</text>
  <text x="30" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colours of the bars</text>
  <line x1="200" y1="437.0" x2="240" y2="482" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Narrower / Fit / Wider</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the scale, remembered</text>
  <line x1="1000" y1="57.0" x2="960" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Now</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dashed line in the window</text>
  <line x1="1000" y1="137.0" x2="551.5" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The end to reach</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what runs past it shaded</text>
  <line x1="1000" y1="217.0" x2="876.0" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A bar opens its task</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the Tasks view</text>
  <line x1="1000" y1="307.0" x2="770.0" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="390" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="405" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Milestone</text>
  <text x="1010" y="418" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a task of 0 min, its moment</text>
  <line x1="1000" y1="407.0" x2="904.0" y2="452" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Waits for</text>
  <text x="1010" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">right-angle arrows</text>
  <line x1="1000" y1="487.0" x2="858.0" y2="408" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
</svg>

---

## Overview \{#overview\}

*Where the plan stands, what needs attention.*

### The figures

| Figure | Meaning |
|---|---|
| **tasks done** | Done or skipped, out of all the tasks of the plan. |
| **to review or failed** | Tasks in *Review* or *Failed* — orange when there is one. |
| **overdue** | Tasks not done whose due date, or planned end in the window, has passed — red when there is one. |
| **the window takes** | The length of the window computed from the tasks. |
| **the window allows** | The time between T0 and **Must end by** — shown when both are set. |
| **margin** / **over the window** | What is left, in green, or how far the window runs past the end, in red. |
| **on the critical path** | How many tasks set the end of the window. |

Durations read `2 h 05`, and in days from two days (`3.5 d`); moments in the window read `T+5:30` from T0.

### Phases and teams

**Phases** gives one row per phase: its place (before the go-live, in the window, after it), **When** — from the first to the last due date, or `T+…` from T0 for a window phase —, its tasks, those done, those to review or failed, and a progress bar.

**Teams** gives the same counts per team, and **Window time**: the minutes the team's window tasks add up to — who is busy during the night.

### Needs attention and comes next

**Needs attention** lists the tasks to review, failed or overdue (twelve at most); **Comes next**, the next ten tasks not done, in the order they are due or planned. A click on a row opens the task in the **Tasks** view.

---

## Tasks \{#tasks\}

*Every task, filtered, changed beside.*

### The list

The list groups the tasks by phase and section. Its columns: **#** (the code, with a red mark when the task is on the critical path), **Task**, **Team** with the owner, **Kind**, **Minutes**, **After (codes)**, **Planned** — the start time in the window, else the due date, in red when overdue — and **Status**.

Above it:

- **Find a task…** searches the codes, the titles in both languages, the teams, the owners and the comments;
- **All phases**, **All teams** and **All statuses** filter the list — the status filter also offers **Not done**;
- the number of tasks shown;
- **Add a task** opens an empty task in the phase filtered, or in the first window phase.

### Changing a task \{#task-panel\}

A click on a row opens the task beside the list, with its code, its phase and *critical path* when it is on it. The fields are those of [What a task holds](./overview.md#task-fields): the title in the session's language and, under **In French** (or **In English**), the other one; **Phase**, **Section** (pick one of the phase's sections or type a new one), **Status**, **Kind**, **Team**, **Owner**, **Minutes**, then **After (codes)** for a window task or **Due** for the others. Under them, **Planned** gives the task's place in the window (`T+0:15 → T+1:15` and the times), and **Started** / **Finished** when the task has them.

**Save** needs a title in at least one language. A code in **After (codes)** that is not in the plan is refused. **Remove** asks for confirmation; the tasks that waited for the removed task then wait for what it waited for, so the chain stays whole.

---

## Timeline \{#timeline\}

*The window from T0, its critical path.* The timeline draws the window tasks where the plan puts them; the tasks before and after the window are in the **Tasks** view.

### Rows and bars

- **A section** is a heading — its name, how many of its tasks are done out of its tasks — with its span drawn as a capped bar.
- **A task** is a row: its code, its title, its duration, and the **initials** of its owner — or of its team when it has none — on a colour of their own.
- **Its bar** sits from its planned start to its planned end, coloured by what is done: the whole bar when done, the part up to *now* when in progress, the rest *still to do*. A task in *Review* or *Failed* takes that colour; a skipped task is faded.
- **A milestone** — a task of 0 minutes, a go / no-go for example — is a diamond, with its moment beside it.
- **The links** to what a task waits for are drawn as right-angle arrows, from the end of one bar to the start of the next.

Hovering a bar shows the task: code and title, `T+` start and end with the duration, the times, team and owner, what it waits for, its status and whether it is on the critical path. **A click on a bar opens the task** in the **Tasks** view.

### Time, now and the end

The axis gives the times in the browser's time zone, with the day at each change of day; the days alternate as bands under the rows. **now** is a dashed red line while it falls inside the window. With **Must end by**, a line marks **must end** with its moment — green when the plan fits, red otherwise — and what runs past it is shaded. A legend under the chart names the colours, the link, the section bar and the milestone.

### Critical path and scale

**Highlight the critical path** dims every task, link and section that is not on it. **Narrower** (−), **Fit** and **Wider** (+) change the scale; the scale chosen is remembered for the next plans, and **Fit** shows the whole window in the width of the screen. The first time, the timeline opens wide enough for a 15-minute task to stay readable.

When no task is in the window yet, the view says so. Tasks left out because they wait for each other are named in the banner of the plan.

---

## Excel runbook \{#excel\}

**Excel runbook**, in the plan's header, downloads `cutover-<plan>.xlsx`: one sheet, one row per task, in the session's language — **#**, **Phase**, **Section**, **Task**, **Team**, **Owner**, **Kind**, **Minutes**, **After (codes)**, **Planned** (times when T0 is set, else `T+…`), **Due**, **Status**, **Started**, **Finished** and **Comments, evidence**. It is the document to print or send to the teams before the go-live.

---

## Access

The views and the runbook need `cutover:<app>`; changing a task needs `cutover:<app>:change` — see [Access](./overview.md#access).

---

## Related

- [Cutover plans](./overview.md) — what a plan is, templates, the window from T0.
- [Rehearsals and go-live](./runs.md) — the **Runs** view.
