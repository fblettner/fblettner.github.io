---
title: Notification rules
description: "NomaUBL notification rules: which invoice status changes tell someone (the portal's bell and inbox, an e-mail with the invoice PDF) and which connector calls follow — each rule read as one sentence, edited in four stages (When, Who, Message, Then call) and tried on a real invoice without sending anything."
keywords: [NomaUBL, notification rules, notification-rule, trigger, status, rejection reason, portal, bell, inbox, e-mail, connector call, try a rule, send for real, call.N, JD Edwards, SAP, NetSuite, custom ERP]
---

# Notification rules

The **Notification rules** page is the **write** side of the notification system. Each rule decides:

- **when** it fires — the statuses an invoice reaches, the reasons, issued or received invoices;
- **who** is told — in the portal (everyone, a user, a role) and / or by e-mail, with the invoice PDF attached;
- **what** the message says — a subject and a text, or NomaUBL's defaults;
- **which calls** follow — API or SQL connectors, in order.

A rule is checked after every status change written to the database: by processing, by a status set by hand, by the synchronisation jobs and by the command line (`-process`, `-fetch-import`, `-fetch-status`, `-fetch-single`, `-fetch-all`). A failure in dispatch never aborts the status update itself.

The **read** side — the inbox where users read their notifications and the bell — is documented on the [Notifications](../application/notifications.md) page.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. Triggers name the standard status catalogue and rejection-reason codes, never codes of the source system.

Access: **IT → Notification rules**.

---

## At a glance

<svg viewBox="0 0 1320 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nrl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nrl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nrl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nrl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="880" height="448" rx="14" fill="url(#nrl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Notification rules</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">What NomaUBL does when an invoice reaches a status: tell someone, call a connector.</text>
  <rect x="1036" y="32" width="44" height="22" rx="5" fill="url(#nrl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="967" y="32" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="997.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="904" y="32" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="931.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="852" y="32" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="874.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <line x1="220" y1="80" x2="1100" y2="80" stroke="#1f2937" strokeWidth="1"/>
  <rect x="236" y="94" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="246" y="109.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Find a rule, a status…</text>
  <rect x="236" y="128" width="200" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="246" y="145" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">alerts-ar</text>
  <text x="246" y="160" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">210, 213 · portal + e-mail · fired 12×</text>
  <rect x="406" y="134" width="22" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="417.0" y="144.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <rect x="236" y="176" width="200" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="246" y="193" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">disputes-ap</text>
  <text x="246" y="208" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">207 · portal + 1 call(s)</text>
  <rect x="343" y="182" width="85" height="15" rx="7.5" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="385.5" y="192.7" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">last call failed</text>
  <rect x="236" y="224" width="200" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="246" y="241" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ops-webhook</text>
  <text x="246" y="256" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9904 · 1 call(s)</text>
  <rect x="401" y="230" width="27" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="414.5" y="240.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Off</text>
  <rect x="236" y="272" width="200" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="336.0" y="286.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New rule</text>
  <rect x="452" y="94" width="410" height="92" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="464" y="114" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHEN</text>
  <text x="496.12" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">an</text>
  <rect x="511.0" y="102" width="42" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="517.0" y="114" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">issued</text>
  <text x="558.21" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoice becomes</text>
  <rect x="637.3100000000001" y="102" width="67" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="643.3100000000001" y="114" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">210 Refused</text>
  <text x="709.695" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">or</text>
  <rect x="724.575" y="102" width="72" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="730.575" y="114" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">213 Rejected</text>
  <text x="801.995" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">for</text>
  <rect x="464" y="124" width="62" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="470" y="136" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">any reason</text>
  <text x="527.35" y="136" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">,</text>
  <text x="537.2900000000001" y="136" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TELL</text>
  <rect x="569.4100000000001" y="124" width="52" height="17" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="575.4100000000001" y="136" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">everyone</text>
  <text x="626.69" y="136" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">in the portal</text>
  <text x="695.9100000000001" y="136" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">and</text>
  <rect x="715.7300000000001" y="124" width="82" height="17" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="721.7300000000001" y="136" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ap@company.com</text>
  <text x="464" y="158" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">by e-mail (PDF attached)</text>
  <text x="583.56" y="158" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">,</text>
  <text x="593.5" y="158" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THEN</text>
  <rect x="625.62" y="146" width="72" height="17" rx="5" fill="rgba(168,85,247,0.12)" stroke="rgba(168,85,247,0.45)" strokeWidth="1"/>
  <text x="631.62" y="158" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">crm · ticket</text>
  <rect x="452.0" y="196" width="98.0" height="38" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="461.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">When</text>
  <text x="461.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2 status(es)</text>
  <rect x="556.0" y="196" width="98.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="565.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Who</text>
  <text x="565.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">portal + e-mail</text>
  <rect x="660.0" y="196" width="98.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="669.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Message</text>
  <text x="669.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">its own text</text>
  <rect x="764.0" y="196" width="98.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="773.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Then call</text>
  <text x="773.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 call(s)</text>
  <text x="456" y="264" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Statuses</text>
  <text x="456" y="277" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">fires when an invoice reaches one</text>
  <line x1="452" y1="288" x2="862" y2="288" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="256" width="89" height="17" rx="8.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="696.5" y="267.7" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">210 – Refused ×</text>
  <rect x="747" y="256" width="94" height="17" rx="8.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="794.0" y="267.7" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">213 – Rejected ×</text>
  <text x="456" y="306" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Reasons</text>
  <text x="456" y="319" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">none picked: any reason</text>
  <line x1="452" y1="330" x2="862" y2="330" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="296" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="662" y="310.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">any reason ▾</text>
  <text x="456" y="348" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="456" y="361" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">from the document's template</text>
  <line x1="452" y1="372" x2="862" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="338" width="157" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="671.5" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">any</text>
  <rect x="692" y="339" width="52" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="718.0" y="352.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">issued</text>
  <line x1="745" y1="343" x2="745" y2="355" stroke="#334155" strokeWidth="1"/>
  <text x="777.0" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">received</text>
  <text x="456" y="390" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <line x1="452" y1="414" x2="862" y2="414" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="380" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="662" y="394.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Rejected invoices to the accounts team</text>
  <text x="456" y="432" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="652" y="422" width="73" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="653" y="423" width="32" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="669.0" y="436.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <line x1="686" y1="427" x2="686" y2="439" stroke="#334155" strokeWidth="1"/>
  <text x="705.5" y="436.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Off</text>
  <rect x="874" y="94" width="210" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="884" y="112" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRY</text>
  <text x="884" y="126" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">on a real invoice — nothing sent</text>
  <line x1="874" y1="136" x2="1084" y2="136" stroke="#1f2937" strokeWidth="1"/>
  <text x="884" y="156" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice</text>
  <rect x="884" y="164" width="88" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="894" y="178.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">123</text>
  <rect x="976" y="164" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="986" y="178.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">RI</text>
  <rect x="1020" y="164" width="54" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1030" y="178.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">00001</text>
  <text x="884" y="206" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">As if it became</text>
  <rect x="884" y="214" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="894" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">210 – Refused ▾</text>
  <rect x="884" y="248" width="132" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="950.0" y="262.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Send it for real…</text>
  <rect x="1024" y="248" width="50" height="22" rx="5" fill="url(#nrl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1049.0" y="262.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Try</text>
  <line x1="874" y1="282" x2="1084" y2="282" stroke="#1f2937" strokeWidth="1"/>
  <rect x="884" y="292" width="41" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="904.5" y="303.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">fires</text>
  <text x="884" y="326" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">To  ap@company.com</text>
  <text x="884" y="341" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Subject  Invoice 123 RI 00001 — Refused</text>
  <text x="884" y="356" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Attached  PDF</text>
  <text x="884" y="378" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Portal: everyone</text>
  <text x="884" y="400" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Call 1 · crm · ticket</text>
  <text x="884" y="413" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">invoice=&#123;doc&#125;  status=210</text>
  <rect x="20" y="94" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="109" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Find a rule</text>
  <text x="30" y="122" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name, description or status</text>
  <line x1="200" y1="111.0" x2="236" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each rule and how it fared</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statuses · channels · fired</text>
  <line x1="200" y1="167.0" x2="236" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="232" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="247" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">State</text>
  <text x="30" y="260" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">On · Off · last call failed</text>
  <line x1="200" y1="249.0" x2="396" y2="205" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ New rule</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asks a name, opens it</text>
  <line x1="200" y1="317.0" x2="276" y2="283" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The When stage</text>
  <text x="30" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statuses · reasons · invoices</text>
  <line x1="200" y1="417.0" x2="456" y2="264" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="32" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="47" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save · Discard</text>
  <text x="1130" y="60" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Copy and Delete by name</text>
  <line x1="1120" y1="49.0" x2="1080" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The rule as a sentence</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what is missing outlined in red</text>
  <line x1="1120" y1="127.0" x2="862" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Four stages</text>
  <text x="1130" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each summed up in a few words</text>
  <line x1="1120" y1="213.0" x2="862" y2="215" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Try — nothing sent</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the saved rule on a real invoice</text>
  <line x1="1120" y1="307.0" x2="1070" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it would do</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">fires or not · e-mail · portal · calls</text>
  <line x1="1120" y1="397.0" x2="1084" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
</svg>

The rules are listed on the left; the rule picked is read as one sentence, edited in four stages, and tried in the **Try** panel on the right. A fresh installation ships with no rule: nothing is sent until the first one is saved.

---

## The rule list \{#rules\}

Each rule shows its name, then what it does and how it fared: its statuses, how it tells (*portal*, *e-mail*, *n call(s)*) and how many times it fired (*fired 12×*). On the right, *On* or *Off*, or *last call failed* in red when the last call of the rule failed.

- **Find a rule, a status…** narrows the list on the name, the description or a status code.
- Nothing is picked on arrival: a click on a rule opens it; **+ New rule** asks a name, then opens a rule that is active, tells everyone in the portal and attaches the PDF when the e-mail is switched on.
- Leaving a rule that was changed and not saved asks first (*The changes of this rule are not saved. Drop them?*).

A rule's name uses letters, digits, dot, dash and underscore, 80 at most.

---

## The rule as a sentence \{#sentence\}

The picked rule is first read as **one sentence**, the values it holds framed:

> *WHEN an issued invoice becomes 210 Refused or 213 Rejected for any reason, TELL everyone in the portal and ap@company.com by e-mail (PDF attached), THEN crm · ticket*

A rule without a status reads *no status: it never fires*, outlined in red; a rule that tells nobody reads *nobody is told*; a rule switched off ends with *switched off*. Under the sentence, four stages, each summed up in a few words — *2 status(es)*, *portal + e-mail*, *its own text* or *NomaUBL's default text*, *1 call(s)* or *no call*. A click on a stage opens its fields.

---

## When \{#when\}

| Field | Description |
|---|---|
| **Statuses** | The statuses that fire the rule — the rule fires when an invoice reaches one of them. Picked from the status catalogue (`210 – Refused`), a code typed by hand is accepted. |
| **Reasons** | The rejection-reason codes; none picked: any reason. |
| **Invoices** | *any (issued or received)*, *issued* or *received* — the invoice's direction, given by its document's template (see [Invoices → Direction chip](../application/invoices.md#direction-chip)). |
| **Description** | Free text, e.g. *Rejected invoices to the accounts team*. |
| **Active** | *On* or *Off*. A rule switched off stays in the list and is skipped at dispatch time. |

When several fields are filled, they all must match for the rule to fire — so a rule *207* for *received* invoices tells the buyer's side of a dispute without colliding with the rule *207* of the issued invoices.

An active rule needs at least one status: a rule without one would send nothing, and it is not saved.

---

## Who \{#who\}

| Field | Description |
|---|---|
| **In the portal** | *Nobody*, *Everyone*, *A user* or *A role* — the bell and inbox of NomaUBL's users. *A user* and *A role* open a list of NomaUBL's accounts or roles. *Everyone* writes one notification visible in every inbox; each user reads or dismisses it for himself only (see [Notifications](../application/notifications.md)). |
| **By e-mail** | *No* / *Yes*. Then one address a line; none: the e-mail of the user or role picked above. Each address gets its own e-mail. |
| **Attach the invoice PDF** | Shown when the e-mail is on: *Yes* / *No* — the readable PDF, else the PDF received. It is rendered once per dispatch and reused for every recipient; a rendering failure is logged and never stops the e-mail. |

A rule may tell nobody and only call: its calls run whenever it fires. A rule that neither tells nor calls does nothing and is not saved; an e-mail needs addresses, or a user or a role whose e-mail NomaUBL knows.

---

## Message \{#message\}

| Field | When blank | Description |
|---|---|---|
| **Subject** | `Invoice {doc} {dct} {kco} — {statusLabel}` | Subject of the e-mail and of the portal notification. |
| **Text** | `Status: {statusLabel}`, then the reason and the action | Plain text, several lines. |

Blank, NomaUBL's default is used, and the stage says *NomaUBL's default text*. When the e-mail is off, a line recalls it: the subject and the text are kept for when it is on. In the portal, the default subject is just the status label — the inbox already shows the invoice reference beside it.

The **`{ }`** button next to each field opens the names a text may use, with their label; the name picked is put where the cursor is. They are the notification's own fields — `{doc}`, `{dct}`, `{kco}`, `{statusCode}`, `{statusLabel}`, `{statusMessage}`, `{reasonCode}`, `{reasonLabel}`, `{actionCode}`, `{actionLabel}`, `{ruleName}`, `{message}` — and every column of the [Invoices](../application/invoices.md) list — `{customerName}`, `{contractRef}`, `{totalHT}`, `{currency}`, `{logBusinessUnit}`, `{logPaUuid}`… — read with the invoice. Amounts carry two decimals, JD Edwards Julian dates are written as ISO dates, text columns are trimmed. When a column shares a name with a notification field, the notification field wins, so `{doc}` and `{status}` keep their usual meaning. The answers of earlier calls are named `{call.N.field}` (see below).

---

## Then call \{#actions-tab\}

The calls run **in order**, each one listed with its number, its description (or *connector · endpoint*) and an **API** or **SQL** tag; **Move up**, **Move down** and **Remove the call** sit on its line, and a click unfolds it. **+ call** adds one.

| Field | Description |
|---|---|
| **Description** | A short label, e.g. *Update the CRM customer status* — the call's title in the list. |
| **Connector** | One of NomaUBL's [API connectors](../configuration/api-connectors.md) or [SQL connectors](../configuration/sql-connectors.md), listed as *name · API* or *name · SQL* with its description. |
| **Endpoint** / **Query** | The endpoint of an API connector, or the query of a SQL connector. |
| **Parameters** | The target's own parameters, filled with their defaults when it is picked; **+ parameter** adds another one. A value may name the notification's fields and `{call.N.field}` — `{ }` puts a name where the cursor is. |
| **When it fails** | *Stop the following calls* or *Go on with the next call* (the default). A stop is written to the notification's audit trail with the number of calls skipped. |

Each call needs a connector and its endpoint or query before the rule is saved.

### Response chaining

Every call's outputs are folded back into the dispatch context under `call.N.*` keys, where `N` is the 1-based index of the call within the rule. Subsequent calls reference them as `{call.N.fieldName}` in their parameter values.

| Field | Source — API connector call | Source — SQL connector call |
|---|---|---|
| `call.N.success` | `true` when HTTP status &lt; 400. | `true` when the statement ran without error. |
| `call.N.statusCode` | HTTP status code returned by the endpoint. | — |
| `call.N.statementType` | — | `SELECT` / `INSERT` / `UPDATE` / `DELETE` / `MERGE`. |
| `call.N.rowCount` | — | For `SELECT` — number of rows returned. |
| `call.N.updateCount` | — | For non-`SELECT` — number of rows affected. |
| `call.N.error` | Error message when `success` is `false`. | Same. |
| `call.N.<name>` | Every `endpoint.N.response.<name>` mapping the connector defines. | Every column of the **first row** of the result, by name. |

Example: a rule that first reads the customer's email via a SQL query, then sends a follow-up HTTP webhook, would set the webhook payload's `to` parameter to `{call.1.EMAIL}` (the `EMAIL` column of the first row of call #1).

### Action calls fire before email

Action calls run **before** the email channel, so a hung SMTP `transport.close()` can never block them. The portal write goes first; emails follow once the action chain has run.

---

## Save, copy, delete \{#save\}

The page header holds the rule's buttons:

| Button | Effect |
|---|---|
| **Save** | Saves the rule — nothing is saved while a check fails, and the page says why (*Not saved: …*). The next status change uses it. |
| **Discard** | Drops the changes (a new rule is closed). *changed, not saved* shows beside it as long as the rule differs from what is saved. |
| **Copy** | Asks a new name (`<rule>-copy` proposed) and opens the copy, to be saved — handy to derive a received-invoice rule from an issued one. |
| **Delete** | *Delete the rule …? It no longer fires.* |

Only the fields changed are written: the rule's other settings are kept as they are.

---

## Try a rule \{#try\}

Beside the rule, **Try** plays the **saved** rule on a real invoice — *nothing is sent*. A changed or new rule must be saved first (*Save the rule first: the try plays the saved rule.*).

1. **Invoice**: the document number, its type (`RI`) and its company (`00001`).
2. **As if it became**: one of the rule's statuses, or *— the rule's first status —*.
3. **Try**.

The answer says whether the rule **fires** or **does not fire**, and why (*invoice not found* when the invoice is unknown); then the e-mail as it would go — **To**, **Subject**, **Attached** PDF and the text —, the portal's users it would reach (*Portal: …*) and each call (*Call 1 · connector · endpoint*) with the values it would send, or its error.

**Send it for real…** fires the rule on that invoice after a confirmation (*Fire this rule for real on that invoice? E-mails are sent and the calls are made.*): the portal notification is written, the e-mails go out and the calls are made; the answer is tagged *sent for real*.

---

## How a notification gets dispatched

When a status transition is applied (every database write that touches `F564231.UHK74RSCD`), the dispatcher walks the catalogue in three steps.

```text
StatusTransition.apply()
   ↓
NotificationDispatcher.fire(doc, dct, kco, status, reason, action, message)
   ↓ — for each rule where enabled = Y
   ↓     match trigger.status (CSV) ∋ status
   ↓     AND  match trigger.reason (CSV) ∋ reason   (or trigger.reason = '')
   ↓ → resolve recipient (portal target + email list)
   ↓ → render the invoice PDF once if attachPdf = Y
   ↓ → run the action chain (before email, so a hung SMTP can't block it)
   ↓     for each call N in declaration order:
   ↓        api-action  → HTTP call to connector.endpoint with resolved params
   ↓        sql-action  → JDBC call to connector.query with bound :params
   ↓        outputs folded into context under call.N.*
   ↓        if call failed AND stopOnFailure → STOP · skip remaining
   ↓        else continue (continue-on-error default)
   ↓     append per-call audit footer to NTK74MSG2
   ↓ → portal → INSERT into F564253 (with audit footer)
   ↓ → email  → SMTP one message per recipient (transport.close bounded 5s)
   ↓ all exceptions caught — failures never abort the status update
```

The dispatcher uses a singleton with a 2-thread asynchronous worker pool, so the calling code returns immediately. A JVM shutdown hook drains the pool with a 2-second grace before the process dies, so CLI flows that exit right after a status update still deliver their notifications.

Every dispatch emits structured `INFO` lines on stdout: `dispatch rule=X status=Y channels=… actions=N`, then `dispatching N action call(s)`, then `call #N → connector/endpoint`, then `api-action … HTTP 200` / `sql-action … ok (N row(s))`. `WARN` lines mark stop-on-failure hits and slow SMTP closes; `ERROR` lines carry the failure reason. The same audit lines feed the colour-coded chips on the [Notifications](../application/notifications.md) inbox.

---

## REST API

The rules are NomaUBL settings of the kind `notification-rule`, read and written through the configuration endpoints; three routes are the rules' own. See the [API reference](/nomaubl/api-reference/).

| Method + path | Purpose |
|---|---|
| `GET /api/config/templates` | Lists the settings; the rules are those of type `notification-rule`. |
| `GET` / `POST` / `PUT` / `PATCH` / `DELETE` `/api/config/template` | Reads, creates, replaces, changes some properties of, or deletes one rule. |
| `POST /api/config/template/copy` | Copies a rule. |
| `GET /api/notification-rules` | Every rule with its state: last fired, times fired, last error. |
| `GET /api/notification-rules/placeholders` | The names a subject, a text or a call parameter may use, with their labels. |
| `POST /api/notification-rules/{name}/test` | Plays a rule on an invoice — with `dryRun`, nothing is sent; without, it fires for real. Needs access to the Notification rules page or to the settings. |

---

## Access

**IT → Notification rules** belongs to the *E-invoicing administrator* role. Each call is made as the signed-in user, so NomaUBL applies his own rights on top: trying a rule or sending it for real needs access to NomaUBL's Notification rules page or to the settings. Reading the notifications is given to the reader, operator and administrator roles — see [Notifications](../application/notifications.md).

---

## Tips & best practices

- **Start narrow, widen later.** A trigger of `9904` with one reason is easier to check than a catch-all rule, and the noise stays low while the recipients and the text are being tuned.
- **Try a rule before switching it on.** The try plays the saved rule: save, try on a real invoice, then set *Active*. It shows a misconfigured call that the dispatcher would otherwise swallow silently.
- **Keep one rule per *purpose*, not per status code.** Group several statuses behind one rule when the text is the same (`9904, 9907`); split only when the recipients or the text differ.
- **PDFs are heavy.** The PDF is rendered once per dispatch — fine for a low-volume rule, expensive for a fleet-wide alert. Leave it off on rules that fire on `9900` (created) or `9901` (validated).
- **Prefer a role to a user.** A role survives staff changes; a user needs an edit each time the person leaves.
- **Switch off, don't delete.** While iterating, set the rule *Off*: it stays in the list, the dispatcher skips it, and *Try* still works.
- **Watch *last call failed*.** The list flags a rule whose last call failed; the inbox's *An action failed* chip shows which notifications were affected.
