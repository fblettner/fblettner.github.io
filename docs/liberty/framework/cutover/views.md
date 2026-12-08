---
title: Plan views
description: "The views of a Liberty Next cutover plan: Overview (figures, phases, teams, what needs attention, what comes next), Tasks (searched, filtered by phase, team, application, entity and status, changed beside the list), Timeline (bars, dependencies, milestones, now, the end to reach, the critical path highlighted, Narrower / Fit / Wider), Resources (the project's people and who is told), and the Excel runbook downloaded, filled in Excel and imported back."
keywords: [Liberty Next, cutover plan, timeline, Gantt, critical path, milestone, runbook, Excel, import the runbook, go-live, tasks, overview, resources, referent, contributors]
---

# Plan views

An open [cutover plan](./overview.md) shows five views, picked from the cards under its header: **Overview**, **Tasks**, **Timeline**, **Runs** and **Resources**. The page remembers the last view used. This page covers all of them but the runs — described in [Rehearsals and go-live](./runs.md) —, and the **Excel runbook**, downloaded then imported back.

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

The list groups the tasks by phase and section. Its columns: **#** (the code, with a red mark when the task is on the critical path), **Task** — with its application and entity as tags and its file under the title —, **Team** with the owner, **Kind**, **Minutes**, **After (codes)** — a long list on one line, its first codes then *+n*, all of them in the tooltip —, **Planned** — the start time in the window, else the due date, in red when overdue — and **Status**. While a task is open beside it, the list keeps the code, the title, the minutes and the status.

Above it:

- **Find a task…** searches the codes, the titles in both languages, the teams, the owners and the comments;
- **All phases**, **All teams**, **All applications**, **All entities** and **All statuses** filter the list — the application and entity filters show once a task holds one, the status filter also offers **Not done**;
- the number of tasks shown;
- **Add a task** opens an empty task in the phase filtered, or in the first window phase.

### Changing a task \{#task-panel\}

A click on a row opens the task beside the list, with its code, its phase and *critical path* when it is on it; **Remove**, **Discard**, **Save** and **Close** are in the panel's heading. The fields of [What a task holds](./overview.md#task-fields) are grouped:

| Group | Fields |
|---|---|
| **Task** | The title in the session's language and, under **In French** (or **In English**), the other one. |
| **Planning** | **Phase**, **Section** (pick one of the phase's sections or type a new one), **Kind**, **Minutes**, **Status**, **Due** outside the window, **After (codes)**; then **Planned** — the task's place in the window (`T+0:15 → T+1:15` and the times) — and **Started** / **Finished** when the task has them. |
| **People** | **Team**, **Owner**, **Referent** and **Contributors** — one chip per person, **Add a contributor…** to add one. People are picked among the plan's [resources](#resources), each with how they are told (a coloured dot, their organisation and role); a plan without resources yet offers the Liberty users. |
| **Context** | **Application** and **Entity** (picked among the values of the plan or typed), **File** — a link shows under it. |
| **Comments** | **Comments, evidence**. |

**Save** needs a title in at least one language. On a plan that has resources, a name typed that is none yet becomes a resource on **Save**. A code in **After (codes)** that is not in the plan is refused. **Remove** asks for confirmation; the tasks that waited for the removed task then wait for what it waited for, so the chain stays whole. A task with unsaved changes asks before its tab is closed.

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

## Resources \{#resources\}

*The project's people, who is told.* The **Resources** view lists the people of the project — those of the integrator, of the business, of a supplier, whether they have a Liberty account or not — and how each one is told when a task of theirs may start.

<svg viewBox="0 0 1200 460" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cor-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cor-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cor-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cor-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="420" rx="14" fill="url(#cor-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="40" width="420" height="380" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="252" y="52" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="66.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Find a person…</text>
  <rect x="428" y="52" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="438" y="66.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">All organisations  ▾</text>
  <text x="568" y="67" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">4</text>
  <rect x="252" y="82" width="88" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="296.0" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Add a resource</text>
  <rect x="346" y="82" width="198" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="445.0" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Take the names from the tasks (2 new)</text>
  <rect x="240" y="118" width="420" height="24" fill="rgba(255,255,255,0.03)"/>
  <text x="252" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="352" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBERTY USER</text>
  <text x="470" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TASKS</text>
  <text x="540" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TOLD</text>
  <text x="252" y="162" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Jane Smith</text>
  <rect x="352" y="151" width="44" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="374.0" y="162.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="470" y="162" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">6 · 2 · 1</text>
  <circle cx="544" cy="159" r="4" fill="#4ade80"/>
  <text x="552" y="162" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Liberty + e-mail</text>
  <rect x="241" y="178" width="418" height="30" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="252" y="196" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Marc Jones</text>
  <text x="352" y="196" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">not linked</text>
  <text x="470" y="196" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">3 · 0 · 2</text>
  <circle cx="544" cy="193" r="4" fill="#fb923c"/>
  <text x="552" y="196" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">e-mail only</text>
  <text x="252" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Paul Martin</text>
  <text x="352" y="230" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">not linked</text>
  <text x="470" y="230" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">0 · 4 · 0</text>
  <circle cx="544" cy="227" r="4" fill="#64748b"/>
  <text x="552" y="230" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">not told</text>
  <text x="252" y="264" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Anna Lee</text>
  <rect x="352" y="253" width="35" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="369.5" y="264.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ALEE</text>
  <text x="470" y="264" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">2 · 0 · 3</text>
  <circle cx="544" cy="261" r="4" fill="#4ade80"/>
  <text x="552" y="264" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Liberty + e-mail</text>
  <rect x="672" y="40" width="288" height="380" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="684" y="60" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Marc Jones</text>
  <rect x="684" y="68" width="36" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="702.0" y="80.5" fill="#94a3b8" fontSize="7.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="724" y="68" width="40" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="744.0" y="80.5" fill="#94a3b8" fontSize="7.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="768" y="68" width="28" height="18" rx="5" fill="url(#cor-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="782.0" y="80.5" fill="#e2e8f0" fontSize="7.2" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="800" y="68" width="32" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="816.0" y="80.5" fill="#94a3b8" fontSize="7.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Close</text>
  <rect x="684" y="96" width="264" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="694" cy="108" r="3.5" fill="#c084fc"/>
  <text x="702" y="111" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Person</text>
  <text x="694" y="126" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="694" y="130" width="244" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="142.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Marc Jones</text>
  <text x="694" y="160" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ORGANISATION</text>
  <rect x="694" y="164" width="116" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="176.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="822" y="160" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROLE</text>
  <rect x="822" y="164" width="116" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="832" y="176.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">DBA</text>
  <text x="694" y="194" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <rect x="694" y="198" width="244" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="210.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">m.jones@acme.example</text>
  <rect x="684" y="232" width="264" height="86" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="694" cy="244" r="3.5" fill="#4a9eff"/>
  <text x="702" y="247" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty user</text>
  <rect x="694" y="254" width="244" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="266.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">not linked  ▾</text>
  <text x="694" y="288" fill="#cbd5e1" fontSize="7.3" fontFamily="system-ui, sans-serif">Same person in Liberty: Marc Jones (MJONES)</text>
  <rect x="906" y="277" width="34" height="16" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="923.0" y="288.5" fill="#94a3b8" fontSize="7.8" textAnchor="middle" fontFamily="system-ui, sans-serif">Link</text>
  <circle cx="698" cy="305" r="4" fill="#fb923c"/>
  <text x="706" y="308" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">Told by e-mail to m.jones@acme.example</text>
  <rect x="684" y="326" width="264" height="80" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="694" cy="338" r="3.5" fill="#4ade80"/>
  <text x="702" y="341" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tasks</text>
  <rect x="694" y="352" width="46" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="717.0" y="364.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">2.1.06</text>
  <text x="746" y="364.5" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Backup of the databases</text>
  <rect x="874" y="353" width="68" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="908.0" y="364.2" fill="#94a3b8" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">owner</text>
  <rect x="694" y="376" width="46" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="717.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">2.1.07</text>
  <text x="746" y="388.5" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Snapshot the databases</text>
  <rect x="874" y="377" width="68" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="908.0" y="388.2" fill="#94a3b8" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">contributor</text>
  <rect x="20" y="94" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="109" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Take the names</text>
  <text x="30" y="122" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a resource per name the tasks hold</text>
  <line x1="200" y1="111.0" x2="386" y2="105" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Told</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty + e-mail · e-mail only · not told</text>
  <line x1="200" y1="217.0" x2="538" y2="227" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tasks</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">owner · referent · contributor</text>
  <line x1="200" y1="347.0" x2="466" y2="263" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rename</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reaches every task of the plan</text>
  <line x1="1000" y1="127.0" x2="938" y2="139" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="1000" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Same person in Liberty</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">linked in one click</text>
  <line x1="1000" y1="279.0" x2="940" y2="285" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its tasks</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a code opens the task</text>
  <line x1="1000" y1="337.0" x2="760" y2="337" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
</svg>

| Column | Content |
|---|---|
| **Name** | The person's name — unique in the plan, whatever its case. |
| **Organisation · role** | Where they come from and what they do. |
| **E-mail** | Their own address. |
| **Liberty user** | The account they are, or *not linked*. |
| **Tasks** | How many tasks name them as owner · referent · contributor. |
| **Told** | *Liberty + e-mail* — linked to a user, or their name is a user name: the inbox and a mail —, *e-mail only* — an address and no user —, or *not told*. |

**Find a person…** searches the list, **All organisations** filters it. **Take the names from the tasks (n new)** makes a resource of every name the tasks hold as owner, referent or contributor that is none yet, each linked to the Liberty user it is — by user name, display name or e-mail; the page says how many were made and linked.

A click on a person opens them beside the list, in three groups:

- **Person** — **Name**, **Organisation**, **Role**, **E-mail**, **Phone**. Renaming a person renames them in every task of the plan; the page says in how many.
- **Liberty user** — the account picked, or *not linked*. An unlinked person shows the user with the same e-mail or name (*Same person in Liberty: …*), linked with **Link**. Under it, how the person is told, in words.
- **Tasks** — the tasks that name them, each with its role (owner, referent, contributor); a code opens the task in the **Tasks** view.

**Add a resource** opens an empty person. **Remove** asks first; when tasks name the person, it says how many, and their texts stay as they are.

---

## Excel runbook \{#excel\}

**Excel runbook**, in the plan's header, downloads `<plan name>.runbook.xlsx`, written in the session's language with the times in the browser's time zone — for those who follow the cutover in Excel.

| Sheet | Content |
|---|---|
| **Runbook** | Every task under its phase and its section — banner rows, grouped: Excel's **1 2 3** buttons fold the plan to its phases or its sections —, with its code (in red on the critical path), kind, team, owner, contributors, referent, application, entity, what it waits for, its duration, its planned start and end — dates from T0, or `T0+h:mm` while T0 is not set; a task before or after the window shows its due date —, its **Status** picked from a list, **Started** and **Finished** to type, **Took** (a formula, in red when over the plan), its comments and its file as a link. The header and the first columns stay in view, every column has a filter, the done, in progress and failed rows are coloured; it prints on A3 landscape, one page wide. |
| **Summary** | The plan's facts — T0, the end, the window, the margin, the critical tasks, the notes — and its progress by phase, by team and by owner: formulas on the Runbook, so what is typed there counts at once. |
| **Resources** | The plan's people: organisation, role, e-mail, phone, Liberty user, and the tasks they own, validate or work on. |

A hidden **Lists** sheet holds the statuses and what the workbook is: keep it, the import reads it.

### Import the runbook \{#runbook-import\}

**Import the runbook**, in the plan's header, brings the runbook back once filled in Excel. The workbook is read first and the dialog shows what it would change — task by task, each field *before → after* — with how many tasks were read; nothing is written until **Apply**, which writes everything at once.

| What | How |
|---|---|
| **Taken** | Status (picked from the list), **Started**, **Finished**, duration, owner, contributors, referent, application, entity, comments. A blank cell clears the value; a column removed from the workbook changes nothing. |
| **Not taken** | The code, the title, the phase and section, the kind, what it waits for, the planned dates, the critical path, **Took** and the file. |
| **Matched** | Tasks by their code. The plan's tasks the workbook does not list stay as they are; a row without a code is ignored and counted; a code that is not in the plan is named and left out. |
| **Times** | Read in the time zone the runbook was written in. A duration may be `[h]:mm`, a fraction of a day, or typed — `1:30`, `1 h 30`, minutes. |

A status that is not in the list, a date or a duration that cannot be read, a task listed twice: the import is refused, each cell named by its row (*Row 12 (2.1.03): “…” is not a status of the list*), until the workbook is fixed. A header reworded or a column inserted does not lose a column. A file that is not a runbook, or a runbook of another application, is refused; a runbook downloaded from another plan of the application is matched by code and applied only once **Apply it to this plan all the same** is ticked. Workbooks up to 10 MB are read.

---

## Access

The views, the resources, the runbook download and the export need `cutover:<app>`; changing a task or a resource, importing the runbook and importing a plan need `cutover:<app>:change` — see [Access](./overview.md#access).

---

## Related

- [Cutover plans](./overview.md) — what a plan is, templates, the window from T0.
- [Rehearsals and go-live](./runs.md) — the **Runs** view.
