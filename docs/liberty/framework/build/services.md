---
title: Services
description: "Logic → Services in Liberty Next: a service is a sequence of steps — queries, endpoint calls, plugin functions, conditions, loops, a stop with an error — drawn top to bottom and edited beside it; each call says what follows it (called again when, expect), inputs can be required or lists of rows, tags let an application run a service by its name; Run tries it, Expose turns it into an API endpoint, and a service whose endpoints work in a session runs on the server with one session per connector."
keywords: [Liberty Next, services, shared actions, notification step, flow designer, low-code, steps, condition, loop, stop with an error, called again when, expect, contains, warnings, required input, list input, fields of each row, tags, run by name, session, run, expose, API endpoint, composed service, orchestration]
---

# Services

A **service** composes several steps into one call: read a row, check it, call an endpoint, branch on the answer, write, answer. It is built by drawing — no code — and used three ways: a screen calls it from a button, it is **exposed as an API endpoint** that a job, the assistant or an outside system calls like any other, or an application runs it by its name — the ERP integrations of NomaUBL in Liberty run the services tagged `erp`.

Access: **Liberty Next → Logic → Services**, for superusers and developers (`liberty:develop` — see [Developers](secure/developers.md)). A screen calls a service with `call_action`; see [Actions and lifecycle](./screens/actions-and-lifecycle.md) for the actions of a screen.

---

## At a glance

<svg viewBox="0 0 1320 552" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="522" rx="14" fill="url(#svd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Service ·</text>
  <text x="300" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Enter an order</text>
  <text x="404.08000000000004" y="44" fill="#64748b" fontSize="10" fontFamily="ui-monospace, monospace">enter_order</text>
  <rect x="1036" y="30" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤡</text>
  <rect x="1062" y="30" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1073.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="220" y1="62" x2="1100" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="72" width="90" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="73" width="43" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="262.5" y="86.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Flow</text>
  <line x1="285" y1="77" x2="285" y2="89" stroke="#334155" strokeWidth="1"/>
  <text x="307.5" y="86.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <rect x="690" y="114" width="80" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="730.0" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">−   100%   +</text>
  <rect x="254" y="116" width="155" height="24" rx="7" fill="rgba(74,158,255,0.14)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="266" y="131.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">▶</text>
  <text x="282" y="131.5" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start</text>
  <text x="318.0" y="131.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">CUSTOMER, LINES</text>
  <line x1="270" y1="140" x2="270" y2="162" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="151.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="154.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="162" width="500" height="68" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="270" cy="182" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="270" y="185" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="284" y="171" width="22" height="22" rx="5" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="295" y="186" fill="#4ade80" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◎</text>
  <text x="316" y="180" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Open the entry form</text>
  <text x="316" y="193" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Endpoint · erp.entry_open</text>
  <rect x="684" y="174" width="60" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="713.9599999999999" y="185" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">› Unfold</text>
  <rect x="255" y="202" width="498" height="27" fill="rgba(255,255,255,0.03)"/>
  <line x1="254" y1="202" x2="754" y2="202" stroke="#1f2937" strokeWidth="1"/>
  <text x="298" y="219" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EXPECT</text>
  <text x="358" y="219" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="420.64320000000004" y="219" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contains</text>
  <text x="462.7232" y="219" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ENTRY</text>
  <text x="497.6632" y="219" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">— else stop</text>
  <text x="554.0232" y="219" fill="#94a3b8" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">The entry form did not open</text>
  <line x1="270" y1="230" x2="270" y2="252" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="241.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="244.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="252" width="500" height="84" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="270" cy="272" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="270" y="275" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <rect x="284" y="261" width="22" height="22" rx="5" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="295" y="276" fill="#4ade80" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◎</text>
  <text x="316" y="270" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">The order and its lines, OK</text>
  <text x="316" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Endpoint · erp.entry_ok</text>
  <rect x="684" y="264" width="60" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="713.9599999999999" y="275" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">› Unfold</text>
  <rect x="255" y="292" width="498" height="43" fill="rgba(255,255,255,0.03)"/>
  <line x1="254" y1="292" x2="754" y2="292" stroke="#1f2937" strokeWidth="1"/>
  <text x="298" y="309" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">AGAIN</text>
  <text x="358" y="309" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="420.64320000000004" y="309" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contains</text>
  <text x="462.7232" y="309" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ENTRY</text>
  <text x="497.6632" y="309" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">→ called again</text>
  <text x="568.3032000000001" y="309" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">press_ok</text>
  <text x="298" y="325" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EXPECT</text>
  <text x="358" y="325" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="420.64320000000004" y="325" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contains</text>
  <text x="462.7232" y="325" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">TOTALS</text>
  <text x="503.8512" y="325" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">— else stop</text>
  <text x="560.2112" y="325" fill="#94a3b8" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">The order was not accepted: …</text>
  <line x1="270" y1="336" x2="270" y2="358" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="347.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="350.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="358" width="500" height="68" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="270" cy="378" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="270" y="381" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">3</text>
  <rect x="284" y="367" width="22" height="22" rx="5" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="295" y="382" fill="#fb923c" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◇</text>
  <text x="316" y="376" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Numbered by the server?</text>
  <text x="316" y="389" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Condition · read.first_row.NUMBER truthy</text>
  <rect x="636" y="370" width="108" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="690.16" y="381" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">› Unfold · 2 steps</text>
  <rect x="255" y="398" width="498" height="27" fill="rgba(255,255,255,0.03)"/>
  <line x1="254" y1="398" x2="754" y2="398" stroke="#1f2937" strokeWidth="1"/>
  <text x="298" y="415" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONDITION</text>
  <text x="358" y="415" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">read.first_row.NUMBER</text>
  <text x="473.9552" y="415" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">is set</text>
  <text x="506.5152" y="415" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">— True: 1 · False: 1</text>
  <line x1="270" y1="426" x2="270" y2="448" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="437.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="440.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="448" width="113" height="24" rx="7" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="266" y="463.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">⚑</text>
  <text x="282" y="463.5" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Answer</text>
  <text x="323.6" y="463.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">NUMBER</text>
  <rect x="240" y="104" width="540" height="382" rx="8" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <rect x="796" y="72" width="284" height="414" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="810" y="92" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The service</text>
  <text x="810" y="112" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="810" y="117" width="256" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="820" y="130.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Enter an order</text>
  <text x="810" y="153" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TAGS</text>
  <rect x="810" y="158" width="256" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="820" y="171.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">erp</text>
  <text x="810" y="191" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">erp: offered to the ERP integrations</text>
  <text x="810" y="212" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Inputs</text>
  <rect x="810" y="220" width="256" height="150" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="820" y="236" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="820" y="241" width="236" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="254.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">LINES</text>
  <text x="820" y="275" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="820" y="280" width="236" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="293.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Order lines</text>
  <text x="820" y="314" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FIELDS OF EACH ROW</text>
  <rect x="820" y="319" width="236" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="332.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ITEM, QTY, PRICE</text>
  <rect x="820" y="350" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M822.5,355.5 L824.8,357.8 L828.8,353" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="837" y="359" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Required — the service refuses to run without it</text>
  <line x1="220" y1="498" x2="1100" y2="498" stroke="#1f2937" strokeWidth="1"/>
  <rect x="930" y="508" width="70" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="965.0" y="522.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="1006" y="508" width="76" height="22" rx="5" fill="url(#svd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1044.0" y="522.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the service's inputs</text>
  <line x1="200" y1="129.0" x2="260" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="178" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="193" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Numbered steps</text>
  <text x="30" y="206" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one under the other</text>
  <line x1="200" y1="195.0" x2="260" y2="190" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Checks in words</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">again / expect, under the card</text>
  <line x1="200" y1="279.0" x2="294" y2="309" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A condition, folded</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">unfolds into its lanes</text>
  <line x1="200" y1="357.0" x2="294" y2="378" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The + between two steps</text>
  <text x="30" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">adds a step at that place</text>
  <line x1="200" y1="437.0" x2="263" y2="434" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="216" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="231" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tags</text>
  <text x="1130" y="244" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">how an application finds it</text>
  <line x1="1120" y1="233.0" x2="1066" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fields of each row</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a list input</text>
  <line x1="1120" y1="317.0" x2="1066" y2="329" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="338" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="353" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Required</text>
  <text x="1130" y="366" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">refused before any step</text>
  <line x1="1120" y1="355.0" x2="1066" y2="355" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="490" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="505" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save</text>
  <text x="1130" y="518" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">writes and reloads</text>
  <line x1="1120" y1="507.0" x2="1082" y2="519" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
</svg>

---

## The list \{#list\}

<svg viewBox="0 0 1320 310" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="276" rx="14" fill="url(#svl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Services</text>
  <rect x="974" y="30" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1027.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Reload config</text>
  <rect x="240" y="62" width="94" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="287.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New service</text>
  <text x="240" y="104" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Services built from steps — queries, endpoint calls, plugin functions, conditions, loops. Click a service to design its steps.</text>
  <rect x="240" y="116" width="840" height="62" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="132" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="274" y="131" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">check_credit</text>
  <text x="274" y="143" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Check the credit limit</text>
  <text x="274" y="155" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">4 step(s) · 2 input(s)</text>
  <text x="274" y="167" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">POST /api/http/studio/check_credit</text>
  <rect x="681" y="137.0" width="30" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="696.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Run</text>
  <rect x="715" y="137.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="737.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Expose</text>
  <rect x="763" y="137.0" width="68" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="797.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find usages</text>
  <rect x="835" y="137.0" width="96" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="883.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find dependencies</text>
  <rect x="935" y="137.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="957.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rename</text>
  <rect x="983" y="137.0" width="39" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1002.5" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Clone</text>
  <rect x="1026" y="137.0" width="44" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1048.0" y="150.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="240" y="184" width="840" height="50" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="200" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="274" y="199" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">close_order</text>
  <text x="274" y="211" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Close an order</text>
  <text x="274" y="223" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">3 step(s) · 1 input(s)</text>
  <rect x="681" y="199.0" width="30" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="696.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Run</text>
  <rect x="715" y="199.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="737.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Expose</text>
  <rect x="763" y="199.0" width="68" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="797.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find usages</text>
  <rect x="835" y="199.0" width="96" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="883.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find dependencies</text>
  <rect x="935" y="199.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="957.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rename</text>
  <rect x="983" y="199.0" width="39" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1002.5" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Clone</text>
  <rect x="1026" y="199.0" width="44" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1048.0" y="212.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="240" y="240" width="840" height="40" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="256" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="274" y="255" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">reset_password</text>
  <text x="274" y="267" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">1 step(s) · 1 input(s)</text>
  <rect x="681" y="250.0" width="30" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="696.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Run</text>
  <rect x="715" y="250.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="737.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Expose</text>
  <rect x="763" y="250.0" width="68" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="797.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find usages</text>
  <rect x="835" y="250.0" width="96" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="883.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Find dependencies</text>
  <rect x="935" y="250.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="957.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rename</text>
  <rect x="983" y="250.0" width="39" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1002.5" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Clone</text>
  <rect x="1026" y="250.0" width="44" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1048.0" y="263.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="20" y="62" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="77" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">New service</text>
  <text x="30" y="90" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an id, then the designer</text>
  <line x1="200" y1="79.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
  <rect x="20" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click on the line</text>
  <text x="30" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens the designer</text>
  <line x1="200" y1="149.0" x2="240" y2="149" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Endpoints it serves</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listed once exposed</text>
  <line x1="200" y1="213.0" x2="272" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The buttons of a line</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">run, expose, usages, rename…</text>
  <line x1="1120" y1="147.0" x2="1080" y2="147" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
</svg>

Each line gives the service's identifier, its label, its number of steps and inputs and, once it is exposed, the endpoints it serves (`POST /api/http/<connector>/<endpoint>`). A click on the line opens its designer. On a line: **Run**, **Expose**, **Find usages**, **Find dependencies**, **Rename**, **Clone**, **Delete**.

- **New service** asks for its name — *Its name:*, *Close the period* —, makes its identifier from it (*Its technical id will be close_the_period.*) and opens the designer of the new, empty service.
- **Rename** and **Clone** ask for the new identifier; a rename also rewrites the screens that call the service.
- **Delete** asks for a confirmation: a screen that still calls the service then fails the integrity check — **Find usages** first.

---

## The flow \{#flow\}

The designer opens over the whole window, titled *Service ·* with the service's label, then its identifier in small, on the **Flow** view; **List** gives the same service as a form — label, description, inputs, then the steps one per line, with **Add action**. **Save** writes the service and reloads the configuration; **Cancel** with unsaved changes asks whether to save them, discard them or keep editing.

The flow reads **top to bottom**: **Start**, which shows the inputs; the service's own steps, numbered one under the other; **Answer**, which shows what the service returns. Each step is a card — its number, its label, its kind and what it calls (`Endpoint · erp.entry_ok`). Under the card, what the step checks is written in words, one line each: *Again: form on top contains ENTRY → called again press_ok*, *Expect: form on top contains TOTALS — else stop …*, or, for a condition, its test and the number of steps on each side. Nothing is unfolded at first. The layout follows the structure of the service: nothing is placed by hand, and the zoom (− / % / +) is kept on the device.

- **A click on a card** edits that step in the side panel, under the path *service › step*: its **Type**, its target — **Connector** and **Query** for a query (the pencil opens the query), the endpoint, the function or the service otherwise —, its **Id** and **Label**, **Stop on error**, **Keep the result**, its **Values passed** — see [Values passed](#values) — and, for a query, an endpoint or a function, what follows its call — see [What follows a call](#after-call). The bin of the card deletes the step.
- **Unfold**, at the right of a card, draws the step in full under it — see [A step unfolded](#unfolded); **Fold** brings back the lines in words. A condition, a loop or a group says how many steps it holds (*Unfold · 4 steps*).
- **The + between two steps**, and on each link of an unfolded flow, opens the list of step kinds — **Query**, **Endpoint**, **Function**, **Service**, **Condition**, **For each**, **Message**, **Notification**, **Answer**, **Stop with an error** — and adds the chosen one at that place.
- **With nothing picked** — a click on **Start** —, the panel edits *The service*: **Label**, **Description**, **Tags**, **Inputs** and **Questions asked first** — see [Inputs and questions](#inputs) and [Tags](#tags).

| Step | Does |
|---|---|
| **Query** | Runs a query of a connector. |
| **Endpoint** | Calls an API endpoint. When the endpoint says where its rows are, the next steps read them by column name: `<step>.first_row.<COLUMN>`, `<step>.rows`. |
| **Function** | Calls a function of an application's plugin, picked in a list grouped by application and module — the same picker as a job's [Python step](../../nomaflow/steps.md#python). |
| **Service** | Calls another service. |
| **Condition** | Forks on a test. |
| **For each** | Repeats its steps for each row. |
| **Message**, **Notification** | Tells the user, or sends a notification rule — see [below](#notification). |
| **Answer** | Says what the service returns. |
| **Stop with an error** | The run stops there and fails, with the step's message as its error — `{INPUT.x}` and `{<step>.first_row.<col>}` filled: `The form did not go on: {list.first_row.FORM}`. Placed after a condition, it is the check that refuses; an endpoint served by the service answers it as its refusal. It stops the run whatever **Stop on error** says. |

### A step unfolded \{#unfolded\}

<svg viewBox="0 0 1320 306" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svu-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svu-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svu-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svu-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="276" rx="14" fill="url(#svu-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="840" height="240" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="56" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="256" y="59" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <rect x="270" y="45" width="22" height="22" rx="5" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="281" y="60" fill="#4ade80" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◎</text>
  <text x="302" y="54" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">The order and its lines, OK</text>
  <text x="302" y="67" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Endpoint · erp.entry_ok</text>
  <rect x="1019" y="48" width="51" height="16" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1044.72" y="59" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄ Fold</text>
  <line x1="240" y1="76" x2="1080" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="87" width="150" height="38" rx="6" fill="#111827" stroke="#4ade80" strokeOpacity="0.6" strokeWidth="1"/>
  <text x="265" y="101" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CALL</text>
  <text x="265" y="115" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">The order and its lines</text>
  <line x1="406" y1="106" x2="426" y2="106" stroke="#334155" strokeWidth="1.5"/>
  <rect x="426" y="94" width="180" height="24" rx="6" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1"/>
  <rect x="435" y="102.0" width="8" height="8" fill="none" stroke="#fb923c" strokeWidth="1.6" transform="rotate(45 439 106.0)"/>
  <text x="450" y="109.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="512.6432" y="109.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contains</text>
  <text x="554.7232" y="109.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ENTRY</text>
  <text x="589.6632" y="109.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">?</text>
  <line x1="606.4232" y1="106" x2="626.4232" y2="106" stroke="#334155" strokeWidth="1.5"/>
  <line x1="626.4232" y1="82" x2="626.4232" y2="136" stroke="#334155" strokeWidth="2"/>
  <rect x="636.4232" y="73" width="31" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="651.9232" y="84.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <line x1="672.4232" y1="81" x2="686.4232" y2="81" stroke="#334155" strokeWidth="1.5"/>
  <rect x="686.4232" y="62" width="170" height="38" rx="6" fill="#111827" stroke="#fb923c" strokeOpacity="0.6" strokeWidth="1"/>
  <text x="695.4232" y="76" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CALLED AGAIN</text>
  <text x="695.4232" y="90" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">press_ok · BUTTON 4</text>
  <line x1="856.4232" y1="81" x2="870.4232" y2="81" stroke="#334155" strokeWidth="1.5"/>
  <rect x="870.4232" y="72" width="108" height="18" rx="9" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="924.2231999999999" y="84.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">then the expectation</text>
  <rect x="636.4232" y="119" width="26" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="649.4232" y="130.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <line x1="672.4232" y1="127" x2="686.4232" y2="127" stroke="#334155" strokeWidth="1.5"/>
  <rect x="686.4232" y="118" width="108" height="18" rx="9" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="740.2231999999999" y="130.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">then the expectation</text>
  <rect x="316" y="194" width="215" height="24" rx="6" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1"/>
  <rect x="325" y="202.0" width="8" height="8" fill="none" stroke="#fb923c" strokeWidth="1.6" transform="rotate(45 329 206.0)"/>
  <text x="340" y="209.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Expect:</text>
  <text x="377.32" y="209.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="439.96320000000003" y="209.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contains</text>
  <text x="482.0432" y="209.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">TOTALS</text>
  <line x1="531.1712" y1="206" x2="551.1712" y2="206" stroke="#334155" strokeWidth="1.5"/>
  <line x1="551.1712" y1="182" x2="551.1712" y2="248" stroke="#334155" strokeWidth="2"/>
  <rect x="561.1712" y="173" width="31" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="576.6712" y="184.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Yes</text>
  <line x1="597.1712" y1="181" x2="611.1712" y2="181" stroke="#334155" strokeWidth="1.5"/>
  <rect x="611.1712" y="172" width="148" height="18" rx="9" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="685.1312" y="184.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">↓ 3 · Numbered by the server?</text>
  <rect x="561.1712" y="231" width="26" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="574.1712" y="242.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">No</text>
  <line x1="597.1712" y1="239" x2="611.1712" y2="239" stroke="#334155" strokeWidth="1.5"/>
  <rect x="611.1712" y="220" width="200" height="38" rx="6" fill="#111827" stroke="#f87171" strokeOpacity="0.6" strokeWidth="1"/>
  <text x="620.1712" y="234" fill="#f87171" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">STOP</text>
  <text x="620.1712" y="248" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">The order was not accepted: …</text>
  <rect x="610.1712" y="219" width="202" height="40" rx="6" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <rect x="829.1712" y="166" width="220" height="104" rx="8" fill="#1e293b" stroke="#334155" strokeWidth="1.2"/>
  <text x="841.1712" y="184" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Else stop with</text>
  <text x="841.1712" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">The error the run stops with;</text>
  <text x="841.1712" y="208" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">&#123;this.warnings&#125; and &#123;INPUT.x&#125;</text>
  <text x="841.1712" y="218" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">are filled.</text>
  <rect x="841.1712" y="226" width="196" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="851.1712" y="239.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Not accepted: &#123;this.warnings&#125;</text>
  <text x="1037.1712" y="260" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">Done</text>
  <line x1="812.1712" y1="239" x2="829.1712" y2="236" stroke="#4a9eff" strokeWidth="1" strokeDasharray="3 3"/>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The call</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the step's endpoint</text>
  <line x1="200" y1="67.0" x2="256" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Called again when</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a test on the step's answer</text>
  <line x1="200" y1="157.0" x2="486" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Expect</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what must hold, else stop</text>
  <line x1="200" y1="227.0" x2="316" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="1120" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fold</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">back to the lines in words</text>
  <line x1="1120" y1="47.0" x2="1068" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="1120" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Called again</text>
  <text x="1130" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">once, on Yes: press_ok</text>
  <line x1="1120" y1="117.0" x2="856.4232" y2="81" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A box clicked</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a small panel with its fields</text>
  <line x1="1120" y1="217.0" x2="1049.1712" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
</svg>

An endpoint step unfolded is drawn as **what follows its call**, left to right: the **Call**; then the *called again* test, with its **Yes** lane — the call again — and its **No** lane; then the *expect* test, with the next step on **Yes** and the **Stop** on **No**. A check not set yet is a button instead — **+ Called again when…**, **+ Expect…** — that adds it.

Clicking a box opens a small panel beside it with just its fields: the **Field of the answer**, the test and the **Value** for a test; the **Endpoint called again** and its values for the call again; the words of the stop. **Remove this check** takes the check off; **Done** closes the panel.

A **condition**, a **loop** or a **group** unfolds into its flow, left to right: a condition forks into its **True** and **False** lanes, each step a card with a **+** on every link. Its test is set in the same small panel, and so is the message of a **Stop with an error** inside it.

A step that calls **another service** unfolds into that service's steps, read-only — *Service check_stock — read only* — with **Open this service**, which opens its own designer above this one.

### What follows a call \{#after-call\}

A server does not always do what was asked at the first call: a form can stop its OK on a warning and stay on screen until OK is pressed again, or go on to the next form. A step says, on itself, what follows its call — in the side panel or in the small panels of the unfolded step:

| Section | Meaning |
|---|---|
| **Called again when** | A test made once after the call: when it holds, the step is called again — **Endpoint called again** (an endpoint of the same connector, with its values: `press_ok`, a button pressed with nothing typed) or, left blank, *This one, with its values*. The answer of the call again becomes the step's answer. Blank: never. |
| **Expect** | What must hold after the call (and the call again). When it does not hold, the run stops and fails with **Else stop with** — `{this.warnings}` and `{INPUT.x}` filled; blank, the error says what did not hold. The run stops whatever **Stop on error** says. Blank: nothing is checked. |

`this.` in their source is the step's own answer: `this.first_row.<COLUMN>`, `this.rows`, `this.warnings` (*What the server warned of*), and `this.mapped.<name>` for each name the endpoint gives its answer under **Response mappings** — offered by name in the list: *form on top*.

| Step | Called again when | Expect |
|---|---|---|
| **Endpoint** | yes — this endpoint or another one of its connector | yes |
| **Function** | yes — the same function with the same values | yes |
| **Query** | — | yes (`this.rows`, `this.first_row.<COLUMN>`) |

The tests are those of a condition: **is**, **is not**, **contains** (letter case ignored — `W03B11A` is found in `P03B11_W03B11A_ZJDE0001`), **is set**, **is not set**, **has rows**, **has no rows**, **is more than**, **is less than**. They run the same way in the browser and on the server.

**Warnings.** An endpoint step keeps what the server warned of — the content of the endpoint's **Warning fields** — as `<step>.warnings`, the call standing. A condition, a later step or the words of a stop read it.

### Inputs and questions \{#inputs\}

**Inputs** — **Add input** — are what the service receives from what calls it. Each input is a card:

| Field | Meaning |
|---|---|
| **Name** | What the steps read it by (`COMPANY`, read as `INPUT.COMPANY`). |
| **Label** | The name shown where the service is called (*Company*). |
| **Default value** | Used when the caller gives none: a value, or a built-in — the signed-in user, today… (`#LOGIN_USER#`, `#SYSDATE#`, `#NOW#`, `#CURRENT_TIME#`, `#LANGUAGE#`). |
| **What it is for** | A sentence on the input (*The company whose period is closed*). |
| **Fields of each row** | For a **list input**: the fields each of its rows has, separated by commas (`ITEM, QTY, PRICE`). Empty: one value. |
| **Required — the service refuses to run without it** | A run that gives no value for it — and finds no default — is refused before any step, naming the input: *Enter an order: missing Order lines*. |

**A list input** receives rows — the lines of an order, the pay items of an invoice. A step passes it to an endpoint as it is: an endpoint parameter of type **A list of rows** writes its body once per row (see [API endpoints](./api-endpoints.md#rows)). A record form that shows the inputs of a service as labelled fields shows a list input as one field per row field: `LINES.ITEM`, `LINES.QTY`…

The required check applies wherever the server runs the service: **Run**, an endpoint the service serves, an application that runs it by its name, a screen's button that hands it to the server. An endpoint created by **Expose** declares the same inputs required.

**Questions asked first** — **add** — are the fields the user fills in before the service runs, the same list of fields as the questions of a screen's button: a **Name** the steps read the answer by, a **Dictionary item** or a **Label**, a **Format**, **Required**, a **Default value**…

### Tags and a run by name \{#tags\}

**Tags** say what the service is for, as an application looks for it: lower-case words separated by commas. `erp` offers the service to the [ERP integrations](../../../nomaubl/management/erp-integrations.md) of NomaUBL in Liberty, which pick the service that enters an invoice and the one that gives its number among the services tagged `erp`.

For application builders, an application's own code — a function of its plugin — finds and runs services without knowing them in advance:

- `services_tagged(registry, tag)` (module `liberty.screens.actions`) lists the services of a tag, sorted by label, each with its inputs — label, purpose, default, required, fields of each row — for a dropdown or a form;
- `run_service(registry, ref, inputs)` runs one by its identifier. The user's right to ask for the run is the gate, as for an endpoint the service serves: the steps are not checked one by one, the user's row-level data scope still applies; run by a job, the steps are unrestricted. A missing required input or an unknown service comes back as a failed result whose error says it.

### Values passed \{#values\}

Under **Values passed**, each parameter of the step's target — the query, the endpoint, the function, the service called — receives a value, either **Fixed** (written there) or **Taken from**, picked in a list:

- the service's inputs (*Input · Company*) and the answers to its questions (*Answer · …*);
- what an earlier query, endpoint or function step returned: *first row of "Find the customer"*, completed by a column, or *every row of "…"*; when that step reads the query of a screen, each column of its first row is offered by itself (*EMAIL — first row of "Find the customer"*);
- the record, and the built-ins: the signed-in user, today.

A value picked replaces what the field held. Picking an earlier step's result ticks **Keep the result** on that step by itself. **+ a value to use when that one is empty** gives a fallback when the source is empty at run time. In the saved service, an input reads `INPUT.<name>` and an earlier step's result `<step>.first_row.<COLUMN>` or `<step>.rows`.

### The Notification step \{#notification\}

A **Notification** step sends one of the rules of [Logic → Notifications](../../nomaflow/notifications.md) whose trigger is *A screen action*: the rule says who receives the message and through which channels, the step says when.

| Field | Content |
|---|---|
| **Notification rule** | The rules triggered *by an action*, by label. A disabled rule is listed as *(disabled)* and the step sends nothing until it is enabled; a rule that does not exist, or has another trigger, is said too — the step would send nothing. With no such rule yet, the field says to create one first. |
| **Values of the message** | The values of the current record are sent by themselves. Each line adds what the message needs besides — a **name in the message** (a `{name}` of its subject, body or link) and its value or source: what the user typed (`INPUT.<name>`), the result of an earlier step. |


---

## Run \{#run\}

**Run** tries the service as it is saved: one field per input (its default as a placeholder), then **Run** in the dialog gives the result — *Done in N ms*, the **Answer** it would give as an endpoint (what it returns, with its messages), and the **Steps that ran**. A service without input runs as it is; a failure shows the error of the step that failed.

:::warning[The steps really run]
A step that writes, writes. Run a service that changes data on a test environment, or with inputs made for it.
:::

---

## Expose as an endpoint \{#expose\}

**Expose** creates an API endpoint served by the service. A screen, an action, a job, the assistant or an outside caller then calls it like any endpoint.

| Field | Meaning |
|---|---|
| **On the connector** | An API connector of the installation, or the Studio's own — `studio`, created on first use. |
| **Endpoint name** | The service's identifier by default. |
| **It changes data** | Tick it when a step writes: the assistant then asks before calling it. |

The service's inputs become the endpoint's parameters — the dialog lists them, *Its parameters: …*; an `INPUT.<name>` the steps read counts even when the service does not declare it. The connector proposed is the Studio's own when it exists, otherwise the first API connector of the installation. The dialog answers with the address and the permission: *Exposed: POST … — permission `api:<connector>:<endpoint>`*.

**The service runs with the endpoint's permission**: who may call the endpoint runs all its steps, which are not checked again one by one — a composed service is granted as a whole. The caller's row-level data scope still applies to every query. What the service returns is the answer; its messages come with it; a step that fails is the endpoint's error.

The service's required inputs are required parameters of the endpoint: a call without them is refused before anything runs.

---

## Where a service runs \{#where\}

| Called from | Runs |
|---|---|
| **Run**, an endpoint the service serves, the assistant, an application's code | On the server, as a whole. |
| **A screen's button** | In the browser, step by step, each step checked against the user's own permissions — unless the service calls an endpoint that works in a **session** of its server (see below): the browser then hands the whole run to the server. Each step is still checked against the user's own permissions, and what the steps kept and returned goes on in the screen's chain, as if the browser had run them. |

**One session per connector for the whole run.** Some servers keep something between calls — JD Edwards' AIS keeps the form a button opened, and the next call acts on it. Such a server's API connector says how a session starts and ends (see [A session on the server](../connectors.md#api-session)). A service keeps **one** session per connector and server for its whole run: every step that calls an endpoint of that connector works in it, a service it calls shares it, and it is ended when the run ends — finished, refused or failed. What the server hands back from call to call (the place of the form stack, for AIS) is kept by the session: the steps do not pass it from one to the next.

---

## Where a service is used \{#usage\}

**Find usages** lists the screens that call the service and the endpoints it serves; renaming it follows them. In the [Studio](../studio.md), a selected service lights the screens that call it. A service is carried in a [package](./packages.md) with the screens and endpoints that need it.

---

## Tips & best practices \{#tips\}

- Give each step a name that says what it holds (`customer`, `open_orders`): the next steps read it by that name.
- Put the checks first and the writes last: a condition that stops early leaves nothing half done.
- Give every call that can go wrong an **Expect** with words a user understands: the run then stops on the step that failed, saying why, instead of going on with a wrong answer.
- Mark **Required** every input without which the service makes no sense: the refusal comes before the first call, naming the input.
- Expose a service when the same sequence is needed by a screen **and** by a job or an outside system: one definition, one permission.
- Cover an exposed service with a [test](./tests.md) case.

---

## Related

- [Overview and Studio](../studio.md) · [API endpoints](./api-endpoints.md) · [Tests](./tests.md) · [A session on the server](../connectors.md#api-session)
- [Actions and lifecycle](./screens/actions-and-lifecycle.md) — the actions of a screen.
