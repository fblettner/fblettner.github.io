---
title: Notifications
description: "Liberty Next notifications: rules that react to a screen write, a Nomaflow job event (failure, success, cancel, missed schedule, long run, late) or a screen action, and deliver to the in-app bell, by e-mail or through a connector query or endpoint. SMTP account, recipients, placeholders, job alerts."
keywords: [Liberty Next, Nomaflow, notifications, alerts, bell, inbox, e-mail, SMTP, notifications.toml, job failure, missed schedule, long run, send_notification, webhook]
---

# Notifications

A notification tells someone that something happened: a period was closed, a nightly job failed, a schedule was missed. **Rules** decide when; **channels** decide how — the bell in the application, an e-mail, or a call to a connector.

---

## At a glance

<svg viewBox="0 0 1320 620" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfnt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfnt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfnt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfnt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="580" rx="14" fill="url(#nfnt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">◔</text>
  <text x="260" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Notifications</text>
  <rect x="981" y="32" width="99" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1030.5" y="47.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Reload config</text>
  <rect x="799" y="32" width="92" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="845.0" y="47.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add source</text>
  <rect x="899" y="32" width="74" height="24" rx="5" fill="url(#nfnt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="936.0" y="47.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add rule</text>
  <line x1="220" y1="66" x2="1100" y2="66" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="80" width="230" height="500" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="90" width="214" height="44" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="260" y="107" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">◔</text>
  <text x="274" y="107" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">job_failed</text>
  <text x="274" y="123" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">job ∗ · failure, missed</text>
  <rect x="419" y="96" width="35" height="16" rx="4" fill="#4a9eff" fillOpacity="0.14" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <text x="426" y="107.5" fill="#4a9eff" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">email</text>
  <rect x="248" y="142" width="214" height="44" rx="7" fill="transparent" stroke="#1f2937" strokeWidth="1"/>
  <text x="260" y="159" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">◔</text>
  <text x="274" y="159" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">period_closed</text>
  <text x="274" y="175" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">sales.period_status · update · when</text>
  <rect x="419" y="148" width="35" height="16" rx="4" fill="#4a9eff" fillOpacity="0.14" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <text x="426" y="159.5" fill="#4a9eff" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">email</text>
  <rect x="377" y="148" width="39" height="16" rx="4" fill="#4a9eff" fillOpacity="0.14" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <text x="384" y="159.5" fill="#4a9eff" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">portal</text>
  <rect x="248" y="194" width="214" height="44" rx="7" fill="transparent" stroke="#1f2937" strokeWidth="1"/>
  <text x="260" y="211" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">◔</text>
  <text x="274" y="211" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">ask_review</text>
  <text x="274" y="227" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">fired by a screen action</text>
  <rect x="415" y="200" width="39" height="16" rx="4" fill="#4a9eff" fillOpacity="0.14" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <text x="422" y="211.5" fill="#4a9eff" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">portal</text>
  <rect x="482" y="80" width="598" height="500" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="496" y="101" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">◔</text>
  <text x="512" y="101" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">[notifications.job_failed]</text>
  <line x1="482" y1="112" x2="1080" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="496" y="128" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RULE ID</text>
  <rect x="496" y="133" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="506" y="147.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">job_failed</text>
  <text x="686" y="128" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="686" y="133" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="696" y="147.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">A job failed or was missed</text>
  <rect x="900" y="139" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M902.5,144.5 L904.8,146.8 L908.8,142" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="917" y="148" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Enabled</text>
  <text x="496" y="178" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Trigger</text>
  <rect x="496" y="184" width="261" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="541.0" y="198.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">A screen event</text>
  <rect x="587" y="185" width="74" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="624.0" y="198.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">A job event</text>
  <line x1="662" y1="189" x2="662" y2="201" stroke="#334155" strokeWidth="1"/>
  <text x="709.5" y="198.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">A screen action</text>
  <text x="496" y="224" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">JOBS (EMPTY = EVERY JOB)</text>
  <rect x="496" y="229" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="506" y="243.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Add a job…</text>
  <text x="710" y="224" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">EVENTS</text>
  <rect x="710" y="235" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M712.5,240.5 L714.8,242.8 L718.8,238" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="727" y="244" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">failure</text>
  <rect x="772.32" y="235" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="789.32" y="244" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">succeeded</text>
  <rect x="844.1600000000001" y="235" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="861.1600000000001" y="244" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">canceled</text>
  <rect x="710" y="253" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M712.5,258.5 L714.8,260.8 L718.8,256" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="727" y="262" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">missed</text>
  <rect x="767.56" y="253" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="784.56" y="262" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">long_run</text>
  <rect x="834.64" y="253" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="851.64" y="262" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">late</text>
  <text x="496" y="288" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LONG RUN THRESHOLD (MINUTES)</text>
  <rect x="496" y="293" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="506" y="307.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="496" y="338" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Delivery</text>
  <rect x="496" y="347" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="513" y="356" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">portal</text>
  <rect x="557.24" y="347" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M559.74,352.5 L562.04,354.8 L566.04,350" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="574.24" y="356" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">email</text>
  <rect x="613.44" y="347" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="630.44" y="356" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">action</text>
  <text x="496" y="380" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RECIPIENTS</text>
  <rect x="496" y="388" width="61" height="16" rx="4" fill="#4a9eff" fillOpacity="0.14" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <text x="503" y="399.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">role:ops ✕</text>
  <rect x="565" y="385" width="133" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="566" y="386" width="41" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="586.5" y="398.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">role</text>
  <line x1="608" y1="390" x2="608" y2="400" stroke="#334155" strokeWidth="1"/>
  <text x="629.5" y="398.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">user</text>
  <line x1="651" y1="390" x2="651" y2="400" stroke="#334155" strokeWidth="1"/>
  <text x="674.5" y="398.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">email</text>
  <rect x="706" y="385" width="360" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="716" y="398.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Pick or type…</text>
  <text x="496" y="426" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Message</text>
  <text x="496" y="442" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SUBJECT</text>
  <rect x="496" y="447" width="538" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="506" y="461.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;JOB&#125;: &#123;STATE&#125;</text>
  <rect x="1040" y="447" width="24" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="1052.0" y="461" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">&#123; &#125;</text>
  <text x="496" y="486" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BODY</text>
  <rect x="496" y="491" width="538" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="506" y="505.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;ERROR&#125;</text>
  <rect x="1040" y="491" width="24" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="1052.0" y="505" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">&#123; &#125;</text>
  <text x="496" y="530" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LINK (A ROUTE THE NOTIFICATION OPENS)</text>
  <rect x="496" y="535" width="538" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="506" y="549.5" fill="#475569" fontSize="9.5" fontFamily="ui-monospace, monospace">/nomaflow/runs</text>
  <line x1="482" y1="566" x2="1080" y2="566" stroke="#1f2937" strokeWidth="1"/>
  <rect x="496" y="572" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="526.0" y="585.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Delete</text>
  <rect x="562" y="572" width="83" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="603.5" y="585.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">➤ Send a test</text>
  <rect x="1022" y="572" width="44" height="20" rx="5" fill="url(#nfnt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1044.0" y="585.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="962" y="572" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="989.0" y="585.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rules</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">trigger · channels</text>
  <line x1="200" y1="107.0" x2="248" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three triggers</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">screen write, job, screen action</text>
  <line x1="200" y1="267.0" x2="496" y2="195" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
  <rect x="20" y="584" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="599" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Send a test</text>
  <text x="30" y="612" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sample values, unsaved form</text>
  <line x1="200" y1="601.0" x2="603.5" y2="593" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
  <rect x="1120" y="72" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="87" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add rule · Add source</text>
  <text x="1130" y="100" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the page header</text>
  <line x1="1120" y1="89.0" x2="961" y2="57" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
  <rect x="1120" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Job events</text>
  <text x="1130" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">failure, missed, long_run, late…</text>
  <line x1="1120" y1="247.0" x2="1066" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
  <rect x="1120" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recipients</text>
  <text x="1130" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">role, user or e-mail, then pick</text>
  <line x1="1120" y1="377.0" x2="1066" y2="395" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
  <rect x="1120" y="450" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="465" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Placeholders</text>
  <text x="1130" y="478" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">&#123;JOB&#125;, &#123;STATE&#125;, &#123;ERROR&#125;…</text>
  <line x1="1120" y1="467.0" x2="1066" y2="458" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfnt-arrow)"/>
</svg>

---

## What users see \{#inbox\}

- **The bell** in the header lists, in one list and newest first, Liberty's notifications and the notices the applications keep themselves — NomaUBL's inbox, for instance (see [below](#sources)). Each row says whose it is (*Liberty*, or the application's name), its subject, the first line of its message, when it came, its facts (an invoice's number, type and company) and what its actions did (*2 actions ran*, or *2 of 3 actions failed* in red). The badge counts the unread of all: Liberty's are updated live, each application's read again every 30 seconds, in the environment picked for that application.
- A click marks the notice read — in Liberty, or in its application — and opens its link (an invoice's tab). **Mark all read** marks Liberty's and each application's; **↻** (*Read again*) reads the list again.
- The footer leads to **View all** — the **Notifications page**, Liberty's own, with **All** / **Unread** tabs and **Mark all read** — and to each application's own inbox (*NomaUBL's inbox →*).

<svg viewBox="0 0 1200 340" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="bel-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="bel-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="bel-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="bel-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="420" y="20" width="380" height="310" rx="14" fill="url(#bel-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="434" y="48" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Notifications</text>
  <text x="766" y="48" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Mark all read</text>
  <text x="784" y="48" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <line x1="420" y1="60" x2="800" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <rect x="420" y="60" width="380" height="66" fill="rgba(74,158,255,0.08)"/>
  <circle cx="434" cy="77" r="3" fill="#4a9eff"/>
  <text x="444" y="80" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice refused by the platform</text>
  <rect x="710.6" y="70" width="45" height="14" rx="7" fill="none" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="733.1" y="80" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <text x="786" y="80" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">2 min</text>
  <text x="444" y="96" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The buyer refused the invoice: wrong order reference.</text>
  <text x="444" y="112" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">00001234 · RI · 00001</text>
  <text x="560.16" y="112" fill="#f87171" fontSize="8" fontFamily="system-ui, sans-serif">2 of 3 actions failed</text>
  <line x1="420" y1="126" x2="800" y2="126" stroke="#1f2937" strokeWidth="1"/>
  <rect x="420" y="126" width="380" height="52" fill="rgba(74,158,255,0.08)"/>
  <circle cx="434" cy="143" r="3" fill="#4a9eff"/>
  <text x="444" y="146" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Job nightly-close failed</text>
  <rect x="719.56" y="136" width="45" height="14" rx="7" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="742.06" y="146" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Liberty</text>
  <text x="786" y="146" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">1 h</text>
  <text x="444" y="162" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Step load_sales: the period 2026-11 is closed.</text>
  <line x1="420" y1="178" x2="800" y2="178" stroke="#1f2937" strokeWidth="1"/>
  <text x="444" y="198" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice to review</text>
  <rect x="719.56" y="188" width="45" height="14" rx="7" fill="none" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="742.06" y="198" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <text x="786" y="198" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">3 h</text>
  <text x="444" y="214" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Waiting for review before it is sent.</text>
  <text x="444" y="230" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">00001229 · RI · 00001</text>
  <text x="560.16" y="230" fill="#4ade80" fontSize="8" fontFamily="system-ui, sans-serif">2 actions ran</text>
  <line x1="420" y1="244" x2="800" y2="244" stroke="#1f2937" strokeWidth="1"/>
  <text x="444" y="264" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Period 2026-11 validated</text>
  <rect x="692.68" y="254" width="45" height="14" rx="7" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="715.18" y="264" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Liberty</text>
  <text x="786" y="264" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">yesterday</text>
  <text x="444" y="280" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Validated by JSMITH.</text>
  <line x1="420" y1="296" x2="800" y2="296" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="316" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">View all</text>
  <text x="490.08" y="316" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">NomaUBL's inbox →</text>
  <rect x="160" y="66" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One list, newest first</text>
  <text x="170" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty's and each application's</text>
  <line x1="380" y1="83.0" x2="420" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#bel-arrow)"/>
  <rect x="160" y="150" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click</text>
  <text x="170" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marks it read, opens its link</text>
  <line x1="380" y1="167.0" x2="444" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#bel-arrow)"/>
  <rect x="160" y="300" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The inboxes</text>
  <text x="170" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty's, each application's</text>
  <line x1="380" y1="317.0" x2="434" y2="312" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#bel-arrow)"/>
  <rect x="840" y="30" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mark all read · ↻</text>
  <text x="850" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every source · read again</text>
  <line x1="840" y1="47.0" x2="735.06" y2="38" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#bel-arrow)"/>
  <rect x="840" y="100" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Whose it is</text>
  <text x="850" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty, or the application</text>
  <line x1="840" y1="117.0" x2="740" y2="78" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#bel-arrow)"/>
  <rect x="840" y="160" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What its actions did</text>
  <text x="850" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ran, or how many failed</text>
  <line x1="840" y1="177.0" x2="588.16" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#bel-arrow)"/>
</svg>

Each user sees only their own notifications. An application whose notices cannot be read at that moment is left out; the others stay.

---

## An application's notices in the bell \{#sources\}

An application that keeps its own notices — NomaUBL's notification inbox — has them listed in the bell beside Liberty's through a **notice source**. NomaUBL ships its own; an application of your own declares one in **Liberty Next → Logic → Notifications**: **Add source**, under the rules. The sources are listed under *Notice sources*.

| Field | Effect |
|---|---|
| **Application** | The application whose notices are listed — one source per application. |
| **Label** | The name the bell tags its rows with, and the inbox's link; blank: the application's id. Its other languages in the *In the other languages* block. |
| **Enabled** | Unticked, the source is kept but not read. |
| **Keep this source as it is on upgrade** | An upgrade of the application then leaves it as saved here. |
| **Function listing the notices** | Required. An application's function, called with `limit`, `before` (the page after the one that gave `next_before`) and `lang`; it answers `{items: [{id, subject, body, at, read, link, meta, failed, ran}], unread, next_before}`. Every field may be left out; a `link` is kept only when it is a route of Liberty. |
| **Function marking one read** | Called with `id` when the user opens a notice. Empty: the notice stays unread in the application. |
| **Function marking all read** | Called by *Mark all read*. Empty: only Liberty's are marked. |
| **The application's own inbox** | A route of Liberty (`/screen/<app>/<screen>`, `/app/<app>/<page>`): the bell's footer links to it. |

The functions run as the signed-in user, in the environment picked for that application. A user sees a source only when the licence offers its application and he holds the permission of its list function (`plugin:<module>:<function>`). Sources are saved in `notifications.toml` under `[sources.<app>]`; at an upgrade, that file is merged entry by entry — each rule and each source —, an entry marked to be kept staying as saved, and a source comes and goes with its application.

---

## The e-mail account \{#smtp\}

E-mail goes through the SMTP server set in **Liberty Next → Administer → App → Notifications (email)**:

| Field | Default | Notes |
|---|---|---|
| Notifications enabled | on | Off: no rule fires. |
| SMTP host, Port | —, `587` | Without a host, only the bell works. |
| Encryption | STARTTLS | *STARTTLS (usually port 587)*, *SSL / implicit TLS (usually port 465)* or *None (plain connection)*. Changing it sets the usual port. |
| Timeout (s) | `20` | |
| User, Password | — | The password is encrypted with the install's master key. |
| From address | the user | Falls back to the user name when empty. |
| Keep read notifications (days, 0 = forever) | `90` | Read notifications older than that are purged, at startup and every six hours. Unread ones are kept. |

E-mails are plain text: the subject, then the body, then the rule's link.

---

## Rules \{#rules\}

Rules are edited in **Liberty Next → Logic → Notifications** and saved in `notifications.toml` — a change applies without a restart. **Send a test** sends the rule being edited, even unsaved, with sample values to its recipients.

The rules are listed on the left, each with its trigger and its channels; **Add rule** is in the page header, with **Add source** beside it — see [An application's notices in the bell](#sources). With no rule yet, the page reads *No rule yet: “Add rule”, at the top, creates the first one.*

### Triggers

| Trigger | Fires when | Settings |
|---|---|---|
| **A screen event** | A row is inserted, updated or deleted through a screen. | App, Screen, Events — *a record is added* (`insert`), *a record is changed* (`update`), *a record is deleted* (`delete`) —, and optionally **Only when the written row has**: field = value conditions, all required (`STATUS = closed`). |
| **A job event** | A Nomaflow run ends. | Jobs — several picked in one list, empty = every job — and Events: *it fails* (`failure`), *it succeeds* (`succeeded`), *it is cancelled* (`canceled`), *it did not start when planned* (`missed`, see [Schedules](./jobs/schedules.md#missed)), *it runs longer than allowed* (`long_run`, with a threshold in minutes), *it has not finished by the time set* (`late`: no successful run by the job's **Must have succeeded by** deadline). |
| **A screen action** | A screen action of type `send_notification` runs (a button or a step of an action chain), or the **Notification** step of a [service](../framework/build/services.md#notification). | Nothing more: the action or the step names the rule and passes the row's values, plus the values its message needs. |

`long_run` is checked when the run ends: it reports a run that lasted at least the threshold, not a run still in progress.

A screen action fires its rule only for a user who may read a screen whose actions send that rule — a button, a step of a chain, a shared action the screen calls; anyone else is refused (403, *Missing permission: a screen that sends the notification …*). A superuser may fire any rule, and a rule that no screen sends is a superuser's to fire.

### Channels \{#channels\}

In the editor, the channels are ticked by their names: **In the application** (`portal`), **Email** (`email`), **A query or an endpoint** (`action`).

| Channel | Delivers |
|---|---|
| `portal` | A notification in the bell of each recipient user. |
| `email` | An e-mail to each recipient that has an address. |
| `action` | Runs a query (SQL connector) or calls an endpoint (API connector) with the message's values — to post to Teams or a webhook, or to write a log table. Its parameters are the event's values plus `SUBJECT`, `BODY` and `RULE`. |

With **A query or an endpoint** ticked, the rule names what it runs: **Action: connector**, then **Query (SQL connector)** or **Endpoint (API connector)**, picked among that connector's own queries or endpoints. **Values passed** adds what the query or the service receives on top of the event's own values, as name / value lines; a value may hold placeholders (`{PERIOD}`). The rule is not saved while the connector or its query / endpoint is missing: *Pick the connector and the query or endpoint the action runs.*

**Keep this rule as it is on upgrade** makes an upgrade of the application leave the rule as saved here. The editor's title gives the rule's label, then its id.

A channel that fails is logged and does not stop the others. Sending runs in the background: a save or a job never waits for the mail server.

### Recipients

| Form | Means |
|---|---|
| `user:alice` | That user. |
| `role:controllers` | Every active user holding the role. |
| `email:finance@example.com` | An address — e-mail only. |

In the editor, choose **A role**, **A user** or **An email address** beside the field, then pick the role or the user from the list, or type an address; each recipient becomes a chip, removed with its ✕. An entry without a prefix is sent to as an address when it contains `@`; any other is ignored and logged.

### Placeholders

Subject, body and link take `{NAME}` placeholders, written in any case:

| Trigger | Placeholders |
|---|---|
| Screen event | Every column of the written row, plus `USER`, `APP`, `SCREEN`, `EVENT`. |
| Job event | `JOB`, `RUN_ID`, `STATE`, `ERROR`, `DURATION_MINUTES`, `ROWS`, and `EXPECTED_AT` for a missed schedule or a deadline. |
| Screen action | The values passed by the action, plus `USER`. |

An unknown placeholder is left as written. In the editor, the **{ }** button beside the subject, the body and the link lists the placeholders of the trigger and inserts the one picked where the cursor is; the same button sits beside the subject and the body of a [`notify` step](./steps.md#notify).

### In TOML

```toml title="notifications.toml"
[notifications.period_closed]
label = "Period closed"
trigger = { kind = "screen", app = "sales", screen = "period_status", events = ["update"], when = [{ field = "STATUS", value = "closed" }] }
channels = ["portal", "email"]
recipients = ["role:controllers", "email:finance@example.com"]
subject = "Period {PERIOD} closed by {USER}"
body = "Company {COMPANY}: the period is now read-only."
link = "/screen/sales/period_status"

[notifications.job_failed]
trigger = { kind = "job", events = ["failure", "missed"] }
channels = ["email"]
recipients = ["role:ops"]
subject = "{JOB}: {STATE}"
body = "{ERROR}"
```

---

## From a job step \{#notify-step\}

A job can also send a message itself, as one of its steps, with the files it produced attached — a scheduled digest. Its recipients take the same forms, plus `user:{USER}`: the person who started the run, left out when a schedule started it. The step sends to the bell and by e-mail only: the *query or endpoint* channel is a rule's — a job that must call an endpoint does it with its own *Call an address* step. See [Steps → Notify](./steps.md#notify).

---

## A job's own alerts \{#job-alerts\}

A job can also warn on failure without a rule, from the **Alerts** block of the job editor:

```toml title="jobs.toml"
[jobs.alerts]
on_failure = true
recipients = ["role:ops", "user:alice"]
```

On failure, each recipient gets a notification *Job &lt;id&gt; failed* with the error, in the bell and by e-mail. With **Warn if a run exceeds (minutes)** (`on_long_run_minutes`), a run that lasts at least that long also sends *Job &lt;id&gt; ran N min (threshold T)*, whether it failed or not. The recipients are picked as in a rule — a role, a user or an address; in `jobs.toml` they are written `user:`, `role:` or `email:`. See [Create a job → Alerts](./jobs/create.md#alerts).

---

## Tips \{#tips\}

- Start with one rule: `failure` and `missed` on every job, to the operations role.
- Prefer roles to named users: the rule follows team changes.
- Use **Send a test** after changing the SMTP account.
- Keep the bell for what needs action; send the rest by e-mail to a shared box.
