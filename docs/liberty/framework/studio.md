---
title: Overview and Studio
description: "The two pages Liberty Next opens on for whoever builds: Overview — the applications of the installation with their figures, the applications of the delivery not installed here each with its page (what it brings and needs, Install, Remove), and the eight steps an application is built in — and the Studio, the map of one application (menu, screens, data, services) where a selection lights what it is linked to, what nothing uses is shown, and every editor opens in place."
keywords: [Liberty Next, Studio, Overview, available applications, application page, install an application, application map, low-code, screens, queries, endpoints, services, dependencies, unused, integrity, edit in place]
---

# Overview and Studio

Two pages give the whole picture before any editor is opened. **Overview** lists the applications of the installation, those of the delivery that can be added — each with its own page —, and the path that builds one. The **Studio** shows one application as a **map** — its menu, its screens, the data they use, the services they call — and edits any of it without leaving the page.

Access: **Liberty Next → Overview** and **Liberty Next → Build → Studio**, for superusers and developers (`liberty:develop` — see [Developers](build/secure/developers.md)); adding or removing an application of the delivery stays a superuser's.

---

## At a glance

<svg viewBox="0 0 1400 448" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="stu-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="stu-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="stu-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="stu-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="960" height="398" rx="14" fill="url(#stu-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Studio</text>
  <rect x="240" y="62" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="76.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">crm</text>
  <text x="348" y="77" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="370" y="62" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="380" y="76.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕  Find a screen, a query, a service…</text>
  <rect x="610" y="62" width="67" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="621" y="76.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="630.04" y="76.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Screens</text>
  <rect x="683" y="62" width="52" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="694" y="76.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="703.04" y="76.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Data</text>
  <rect x="741" y="62" width="72" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="752" y="76.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="761.04" y="76.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Services</text>
  <rect x="819" y="62" width="158" height="22" rx="11" fill="rgba(255,159,10,0.12)" stroke="rgba(255,159,10,0.45)" strokeWidth="1"/>
  <text x="898.0" y="76.5" fill="#fb923c" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⚠ 1 screen(s) nothing opens</text>
  <rect x="1058" y="62" width="102" height="22" rx="11" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="1109.0" y="76.5" fill="#4ade80" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Nothing broken</text>
  <rect x="240" y="98" width="600" height="300" rx="10" fill="#0b1120" stroke="#1f2937" strokeWidth="1"/>
  <defs><pattern id="stu-dots" width="18" height="18" patternUnits="userSpaceOnUse"><circle cx="9" cy="9" r="0.8" fill="#1f2937"/></pattern></defs>
  <rect x="240" y="98" width="600" height="300" rx="10" fill="url(#stu-dots)"/>
  <path d="M250,112 h4 l1.5,1.5 h5.5 v7 h-11 Z" fill="none" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="266" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MENU</text>
  <text x="350" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <rect x="382.0" y="110" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <rect x="382.0" y="116" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <rect x="388.0" y="110" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <rect x="388.0" y="116" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <text x="398.0" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SCREENS</text>
  <text x="510.0" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <ellipse cx="547.5" cy="112" rx="5" ry="2" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <path d="M542.5,112 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <text x="558.0" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DATA</text>
  <text x="692.0" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <rect x="724.0" y="110" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <rect x="730.0" y="116" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <path d="M726.2,114.5 v3.5 h3.8" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <text x="740.0" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SERVICES</text>
  <text x="830.0" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">2</text>
  <g opacity="0.3">
  <rect x="250" y="132" width="100" height="24" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <path d="M258,140.5 h4 l1.5,1.5 h5.5 v7 h-11 Z" fill="none" stroke="#fb923c" strokeWidth="1.2"/>
  <text x="275" y="147.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Sales</text>
  </g>
  <g>
  <rect x="262" y="162" width="88" height="24" rx="6" fill="#111827" stroke="rgba(255,159,10,0.45)" strokeWidth="1"/>
  <rect x="270" y="168.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="270" y="174.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="168.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="174.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="287" y="177.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  </g>
  <g opacity="0.3">
  <rect x="262" y="192" width="88" height="24" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="270" y="198.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="270" y="204.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="198.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="204.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="287" y="207.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Deals</text>
  </g>
  <g opacity="0.3">
  <rect x="250" y="222" width="100" height="24" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="258" y="228.5" width="11" height="11" rx="2" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <line x1="263" y1="228.5" x2="263" y2="239.5" stroke="#fb923c" strokeWidth="1"/>
  <text x="275" y="237.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Pipeline</text>
  </g>
  <g opacity="0.3">
  <rect x="250" y="252" width="100" height="24" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="258" y="258.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="258" y="264.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="264" y="258.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="264" y="264.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="275" y="267.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activities</text>
  </g>
  <g>
  <rect x="382.0" y="132" width="128" height="32" rx="6" fill="#111827" stroke="#4ade80" strokeWidth="1.6"/>
  <rect x="390.0" y="142.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="390.0" y="148.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="142.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="148.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="407.0" y="145.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <text x="407.0" y="157" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">customers</text>
  <rect x="495.0" y="143.0" width="9" height="10" rx="1.5" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <line x1="497.0" y1="147.0" x2="502.0" y2="147.0" stroke="#94a3b8" strokeWidth="1"/>
  <line x1="497.0" y1="150.0" x2="502.0" y2="150.0" stroke="#94a3b8" strokeWidth="1"/>
  </g>
  <g>
  <rect x="382.0" y="172" width="128" height="32" rx="6" fill="#111827" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <rect x="390.0" y="182.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="390.0" y="188.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="182.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="188.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="407.0" y="185.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Contacts</text>
  <text x="407.0" y="197" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">contacts</text>
  </g>
  <g opacity="0.3">
  <rect x="382.0" y="212" width="128" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="390.0" y="222.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="390.0" y="228.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="222.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="228.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="407.0" y="225.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Deals</text>
  <text x="407.0" y="237" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">deals</text>
  <rect x="495.0" y="223.0" width="9" height="10" rx="1.5" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <line x1="497.0" y1="227.0" x2="502.0" y2="227.0" stroke="#94a3b8" strokeWidth="1"/>
  <line x1="497.0" y1="230.0" x2="502.0" y2="230.0" stroke="#94a3b8" strokeWidth="1"/>
  </g>
  <g opacity="0.3">
  <rect x="382.0" y="252" width="128" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="390.0" y="262.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="390.0" y="268.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="262.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="268.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="407.0" y="265.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activities</text>
  <text x="407.0" y="277" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">activities</text>
  <rect x="495.5" y="267.0" width="9" height="7" rx="1.5" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <path d="M497.5,267.0 v-2.5 a2.5,2.5 0 0 1 5,0 v2.5" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  </g>
  <g opacity="0.3">
  <rect x="382.0" y="292" width="128" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="390.0" y="302.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="390.0" y="308.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="302.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="308.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="407.0" y="305.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Old import</text>
  <text x="407.0" y="317" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">old_import</text>
  <path d="M495.0,312.0 L500.0,303.0 L505.0,312.0 Z" fill="none" stroke="#fb923c" strokeWidth="1.2"/>
  <text x="500.0" y="311.0" fill="#fb923c" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">!</text>
  </g>
  <g>
  <rect x="542.0" y="132" width="150" height="32" rx="6" fill="#111827" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <ellipse cx="555.5" cy="144.5" rx="5" ry="2" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <path d="M550.5,144.5 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="567.0" y="145.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <text x="567.0" y="157" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.customers_get</text>
  </g>
  <g>
  <rect x="542.0" y="172" width="150" height="32" rx="6" fill="#111827" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <ellipse cx="555.5" cy="184.5" rx="5" ry="2" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <path d="M550.5,184.5 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="567.0" y="185.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <text x="567.0" y="197" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.customers_put</text>
  <path d="M678.0,193.0 L678.0,190.0 L684.0,184.0 L687.0,187.0 L681.0,193.0 Z" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  </g>
  <g>
  <rect x="542.0" y="212" width="150" height="32" rx="6" fill="#111827" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <ellipse cx="555.5" cy="224.5" rx="5" ry="2" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <path d="M550.5,224.5 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="567.0" y="225.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Contacts</text>
  <text x="567.0" y="237" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.contacts_get</text>
  </g>
  <g opacity="0.3">
  <rect x="542.0" y="252" width="150" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <ellipse cx="555.5" cy="264.5" rx="5" ry="2" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <path d="M550.5,264.5 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="567.0" y="265.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Deals</text>
  <text x="567.0" y="277" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.deals_get</text>
  </g>
  <g opacity="0.3">
  <rect x="542.0" y="292" width="150" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="555.5" cy="308.0" r="5" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <ellipse cx="555.5" cy="308.0" rx="2.2" ry="5" fill="none" stroke="#4a9eff" strokeWidth="1"/>
  <line x1="550.5" y1="308.0" x2="560.5" y2="308.0" stroke="#4a9eff" strokeWidth="1"/>
  <text x="567.0" y="305.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Credit check</text>
  <text x="567.0" y="317" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">erp.credit_check</text>
  </g>
  <rect x="542.0" y="332" width="150" height="24" rx="6" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="551.0" y="347.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Show the 2 no screen uses</text>
  <g>
  <rect x="724.0" y="132" width="106" height="32" rx="6" fill="#111827" stroke="rgba(168,85,247,0.45)" strokeWidth="1"/>
  <rect x="732.0" y="142.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <rect x="738.0" y="148.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <path d="M734.2,147.0 v3.5 h3.8" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <text x="749.0" y="145.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Check credit</text>
  <text x="749.0" y="157" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">check_credit</text>
  </g>
  <g opacity="0.3">
  <rect x="724.0" y="172" width="106" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="732.0" y="182.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <rect x="738.0" y="188.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <path d="M734.2,187.0 v3.5 h3.8" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <text x="749.0" y="185.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Close deal</text>
  <text x="749.0" y="197" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">close_deal</text>
  </g>
  <rect x="724.0" y="212" width="106" height="24" rx="6" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="733.0" y="227.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">All services…</text>
  <path d="M 350 174.0 C 366.0 174.0, 366.0 148.0, 382.0 148.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 526.0 148.0, 526.0 148.0, 542.0 148.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 526.0 148.0, 526.0 188.0, 542.0 188.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 534.0 148.0, 534.0 188.0, 510.0 188.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 188.0 C 526.0 188.0, 526.0 228.0, 542.0 228.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 600.0 122.0, 634.0 122.0, 724.0 148.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <rect x="854" y="98" width="306" height="300" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="870" y="120" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SCREEN</text>
  <text x="870" y="140" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Customers</text>
  <text x="870" y="156" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">crm.customers</text>
  <rect x="870" y="166" width="62" height="22" rx="5" fill="url(#stu-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="901.0" y="180.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✎ Design</text>
  <rect x="940" y="166" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="993.5" y="180.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↗ Open the screen</text>
  <text x="870" y="206" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Data it uses</text>
  <rect x="870" y="213" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="226.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">crm.customers_get</text>
  <text x="1136" y="226.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">reads</text>
  <rect x="870" y="237" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="250.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">crm.customers_put</text>
  <text x="1136" y="250.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">saves</text>
  <text x="870" y="274" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Services it calls</text>
  <rect x="870" y="281" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="294.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">check_credit</text>
  <text x="870" y="318" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Screens inside its form</text>
  <rect x="870" y="325" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="338.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">contacts</text>
  <rect x="20" y="56" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="71" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One application</text>
  <text x="30" y="84" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its map; the search narrows all</text>
  <line x1="200" y1="73.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click selects</text>
  <text x="30" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the links light up, the rest fades</text>
  <line x1="200" y1="125.0" x2="384.0" y2="135" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu entry → screen</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">folders indent their entries</text>
  <line x1="200" y1="193.0" x2="262" y2="174" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nothing opens it</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no menu entry, no form</text>
  <line x1="200" y1="267.0" x2="500.0" y2="304" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What no screen uses</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listed on demand, at the end</text>
  <line x1="200" y1="357.0" x2="542.0" y2="344" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Integrity</text>
  <text x="1210" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens the full check</text>
  <line x1="1200" y1="47.0" x2="1160" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="98" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="113" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The selection</text>
  <text x="1210" y="126" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its kind, its name, its key</text>
  <line x1="1200" y1="115.0" x2="954" y2="136" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Edit in place</text>
  <text x="1210" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Design opens over the map</text>
  <line x1="1200" y1="177.0" x2="1047" y2="177" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="232" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="247" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it uses</text>
  <text x="1210" y="260" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reads · saves · calls — a click jumps</text>
  <line x1="1200" y1="249.0" x2="1144" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Inside its form</text>
  <text x="1210" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the screens its record form holds</text>
  <line x1="1200" y1="347.0" x2="1144" y2="335" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
</svg>

---

## Overview \{#overview\}

The page has a header and three sections.

<svg viewBox="0 0 1400 578" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ovw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ovw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ovw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ovw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="960" height="548" rx="14" fill="url(#ovw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Liberty Next builds applications from configuration: no table of metadata, no code to deploy for a screen.</text>
  <rect x="240" y="80" width="112" height="24" rx="5" fill="url(#ovw-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="296.0" y="95.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄ Open the Studio</text>
  <rect x="360" y="80" width="123" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="421.5" y="95.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ A new application</text>
  <rect x="491" y="80" width="202" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="592.0" y="95.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ A new screen, with the assistant</text>
  <text x="1160" y="96" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">v7.0.x</text>
  <rect x="901" y="81" width="209" height="22" rx="11.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="1005.5" y="95.2" fill="#4ade80" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tests: 4 passed · 0 failed · 0 changed</text>
  <rect x="795" y="81" width="98" height="22" rx="11.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="844.0" y="95.2" fill="#4ade80" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Nothing broken</text>
  <text x="240" y="128" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">The applications</text>
  <text x="350.56" y="128" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">each one opens in the Studio: its map, edited in place</text>
  <rect x="240.0" y="140" width="298.6666666666667" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">crm</text>
  <text x="526.6666666666667" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Studio →</text>
  <text x="476.58666666666676" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">About</text>
  <text x="252.0" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">6</text>
  <text x="252.0" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Screens</text>
  <text x="320.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">8</text>
  <text x="320.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">menu entries</text>
  <text x="389.33333333333337" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">9</text>
  <text x="389.33333333333337" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Data</text>
  <text x="458.0" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="458.0" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Services</text>
  <text x="252.0" y="212" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">⚠ 1 screen(s) nothing opens</text>
  <rect x="498.66666666666674" y="198" width="28" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="512.6666666666667" y="211" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">···</text>
  <rect x="550.6666666666667" y="140" width="298.6666666666667" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="562.6666666666667" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">hr</text>
  <text x="837.3333333333335" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Studio →</text>
  <text x="787.2533333333334" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">About</text>
  <text x="562.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <text x="562.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Screens</text>
  <text x="631.3333333333334" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="631.3333333333334" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">menu entries</text>
  <text x="700.0000000000001" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">7</text>
  <text x="700.0000000000001" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Data</text>
  <text x="768.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="768.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Services</text>
  <text x="562.6666666666667" y="212" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">✓ Every screen is reachable</text>
  <rect x="809.3333333333335" y="198" width="28" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="823.3333333333335" y="211" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">···</text>
  <rect x="861.3333333333334" y="140" width="298.6666666666667" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="873.3333333333334" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">sales</text>
  <text x="1148.0" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Studio →</text>
  <text x="1097.92" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">About</text>
  <text x="873.3333333333334" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">9</text>
  <text x="873.3333333333334" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Screens</text>
  <text x="942.0" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">12</text>
  <text x="942.0" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">menu entries</text>
  <text x="1010.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">14</text>
  <text x="1010.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Data</text>
  <text x="1079.3333333333335" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="1079.3333333333335" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Services</text>
  <text x="873.3333333333334" y="212" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">✓ Every screen is reachable</text>
  <rect x="1120.0" y="198" width="28" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1134.0" y="211" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">···</text>
  <text x="240" y="252" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Available applications</text>
  <text x="387.52" y="252" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">delivered with Liberty, not installed here — open one to see what it brings</text>
  <rect x="240.0" y="264" width="298.6666666666667" height="150" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="264" width="298.6666666666667" height="58" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241.0" y="265" width="296.6666666666667" height="56" rx="7" fill="rgba(50,215,75,0.14)"/>
  <line x1="240.0" y1="322" x2="538.6666666666667" y2="322" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <path d="M260.9066666666667,322 V280.76 a4,4 0 0 1 4,-4 H513.76 a4,4 0 0 1 4,4 V322" fill="#0a0e1a" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <rect x="270.9066666666667" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(50,215,75,0.45)"/>
  <rect x="332.55146666666667" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(50,215,75,0.45)"/>
  <rect x="394.1962666666667" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(50,215,75,0.45)"/>
  <rect x="270.9066666666667" y="298.76" width="165.79733333333334" height="3" rx="1.5" fill="rgba(50,215,75,0.45)" opacity="0.7"/>
  <rect x="270.9066666666667" y="305.76" width="236.85333333333335" height="3" rx="1.5" fill="rgba(50,215,75,0.45)" opacity="0.7"/>
  <rect x="270.9066666666667" y="312.76" width="201.32533333333333" height="3" rx="1.5" fill="rgba(50,215,75,0.45)" opacity="0.7"/>
  <text x="252.0" y="342" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Demo — sales analysis</text>
  <rect x="379.6" y="332" width="89" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="424.1" y="342.7" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Ready to install</text>
  <text x="252.0" y="361" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">A sales analysis built from Excel files,</text>
  <text x="252.0" y="373" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">to show what Liberty does with your data.</text>
  <rect x="252.0" y="386" width="195" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">5 screens · 15 menu entries · 1 dashboard</text>
  <rect x="550.6666666666667" y="264" width="298.6666666666667" height="150" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="550.6666666666667" y="264" width="298.6666666666667" height="58" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="551.6666666666667" y="265" width="296.6666666666667" height="56" rx="7" fill="rgba(168,85,247,0.16)"/>
  <line x1="550.6666666666667" y1="322" x2="849.3333333333335" y2="322" stroke="rgba(168,85,247,0.45)" strokeWidth="1"/>
  <path d="M571.5733333333334,322 V280.76 a4,4 0 0 1 4,-4 H824.4266666666667 a4,4 0 0 1 4,4 V322" fill="#0a0e1a" stroke="rgba(168,85,247,0.45)" strokeWidth="1"/>
  <rect x="581.5733333333334" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(168,85,247,0.45)"/>
  <rect x="643.2181333333334" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(168,85,247,0.45)"/>
  <rect x="704.8629333333333" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(168,85,247,0.45)"/>
  <rect x="581.5733333333334" y="298.76" width="165.79733333333334" height="3" rx="1.5" fill="rgba(168,85,247,0.45)" opacity="0.7"/>
  <rect x="581.5733333333334" y="305.76" width="236.85333333333335" height="3" rx="1.5" fill="rgba(168,85,247,0.45)" opacity="0.7"/>
  <rect x="581.5733333333334" y="312.76" width="201.32533333333333" height="3" rx="1.5" fill="rgba(168,85,247,0.45)" opacity="0.7"/>
  <text x="562.6666666666667" y="342" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">nomafile</text>
  <rect x="617.4666666666667" y="332" width="89" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="661.9666666666667" y="342.7" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Ready to install</text>
  <text x="562.6666666666667" y="361" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">Shared folders for your teams, inside</text>
  <text x="562.6666666666667" y="373" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">Liberty.</text>
  <rect x="562.6666666666667" y="386" width="155" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="570.6666666666667" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">1 page · 2 menu entries · 2 jobs</text>
  <rect x="861.3333333333334" y="264" width="298.6666666666667" height="150" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="861.3333333333334" y="264" width="298.6666666666667" height="58" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="862.3333333333334" y="265" width="296.6666666666667" height="56" rx="7" fill="rgba(255,159,10,0.14)"/>
  <line x1="861.3333333333334" y1="322" x2="1160.0" y2="322" stroke="rgba(255,159,10,0.45)" strokeWidth="1"/>
  <path d="M882.24,322 V280.76 a4,4 0 0 1 4,-4 H1135.0933333333332 a4,4 0 0 1 4,4 V322" fill="#0a0e1a" stroke="rgba(255,159,10,0.45)" strokeWidth="1"/>
  <rect x="892.24" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(255,159,10,0.45)"/>
  <rect x="953.8848" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(255,159,10,0.45)"/>
  <rect x="1015.5296000000001" y="284.76" width="51.37066666666667" height="7" rx="2" fill="rgba(255,159,10,0.45)"/>
  <rect x="892.24" y="298.76" width="165.79733333333334" height="3" rx="1.5" fill="rgba(255,159,10,0.45)" opacity="0.7"/>
  <rect x="892.24" y="305.76" width="236.85333333333335" height="3" rx="1.5" fill="rgba(255,159,10,0.45)" opacity="0.7"/>
  <rect x="892.24" y="312.76" width="201.32533333333333" height="3" rx="1.5" fill="rgba(255,159,10,0.45)" opacity="0.7"/>
  <text x="873.3333333333334" y="342" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">nomajde</text>
  <rect x="922.5333333333334" y="332" width="103" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="974.0333333333334" y="342.7" fill="#fb923c" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Not in your licence</text>
  <text x="873.3333333333334" y="361" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">Administer JD Edwards: security, data,</text>
  <text x="873.3333333333334" y="373" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">upgrades, cutovers and the platform.</text>
  <rect x="873.3333333333334" y="386" width="181" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="881.3333333333334" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">62 screens · 9 pages · 79 menu entries</text>
  <text x="240" y="444" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">How an application is built</text>
  <text x="418.32000000000005" y="444" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">eight steps, in this order — each one opens where it is done</text>
  <rect x="240.0" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="474" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">1</text>
  <text x="264.0" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Connect the data</text>
  <text x="250.0" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">3 connectors · 42 queries · 6 endpoints</text>
  <rect x="472.5" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482.5" y="474" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">2</text>
  <text x="496.5" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Name the fields</text>
  <text x="482.5" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">180 dictionary entries</text>
  <rect x="705.0" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="715.0" y="474" fill="#4ade80" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">3</text>
  <text x="729.0" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Build the screens</text>
  <text x="715.0" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">19 screens · 8 with a record form</text>
  <rect x="937.5" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="947.5" y="474" fill="#4ade80" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">4</text>
  <text x="961.5" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Organise the menu</text>
  <text x="947.5" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">25 menu entries</text>
  <rect x="240.0" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="528" fill="#c084fc" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">5</text>
  <text x="264.0" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Add the logic</text>
  <text x="250.0" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">5 services · 4 jobs</text>
  <rect x="472.5" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482.5" y="528" fill="#fb923c" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">6</text>
  <text x="496.5" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Show the figures</text>
  <text x="482.5" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">3 dashboards · 2 Explorer models</text>
  <rect x="705.0" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="715.0" y="528" fill="#facc15" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">7</text>
  <text x="729.0" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Give access</text>
  <text x="715.0" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">roles, permissions, data scope</text>
  <rect x="937.5" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="947.5" y="528" fill="#facc15" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">8</text>
  <text x="961.5" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Check and deliver</text>
  <text x="947.5" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">integrity · package · history</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start here</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the Studio, or the screen assistant</text>
  <line x1="200" y1="87.0" x2="240" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One card per application</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">screens · menu · data · services</text>
  <line x1="200" y1="167.0" x2="240" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What is loose</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">screens nothing opens, broken refs</text>
  <line x1="200" y1="213.0" x2="252" y2="209" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Not installed here</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">picture, name, state, what it is for</text>
  <line x1="200" y1="279.0" x2="240" y2="292" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="356" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="371" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its size</text>
  <text x="30" y="384" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">counted from the delivery</text>
  <line x1="200" y1="373.0" x2="252" y2="394" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Eight steps, in order</text>
  <text x="30" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each opens where it is done</text>
  <line x1="200" y1="487.0" x2="240" y2="480" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Integrity · tests</text>
  <text x="1210" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each pill opens its page</text>
  <line x1="1200" y1="47.0" x2="805" y2="81" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">About · Studio</text>
  <text x="1210" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its page, or its map</text>
  <line x1="1200" y1="127.0" x2="1140" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">… on the card</text>
  <text x="1210" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">About · Studio · Remove…</text>
  <line x1="1200" y1="187.0" x2="1140" y2="207" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click opens its page</text>
  <text x="1210" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what it brings, Install</text>
  <line x1="1200" y1="317.0" x2="1150" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Outside the licence</text>
  <text x="1210" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shown, not installable</text>
  <line x1="1200" y1="377.0" x2="1027.5333333333333" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
</svg>

**Header** — **Open the Studio**, **A new application** (the [New application](./new-application.md) page, in six stages), **A new screen, with the assistant** (the [Screen Assistant](./build/screen-assistant.md)), the version of the installation at the far right, and two status pills: the integrity of the configuration — *Nothing broken*, or the number of errors and warnings, which opens **Deploy → Integrity** — and, once test cases exist, the totals of the [tests](./build/tests.md), which opens **Operate → Test results**.

### The applications \{#apps\}

One card per application: its number of **screens**, **menu entries**, **data** (queries and endpoints) and **services**, and one line on its state: *Every screen is reachable*, or how many screens nothing opens and how many references are broken. A card — its **Studio →** link — opens the application in the Studio; **About**, beside it, opens [its page](#app-page). Its **…** button offers **About the application**, **Open in the Studio** and **Remove the application…** — see [Add or remove an application](#add-remove).

### Available applications \{#available\}

*Delivered with Liberty, not installed here — open one to see what it brings*: a card per application of the delivery that the installation does not have — the optional ones, and those removed here. Each card shows the application's picture (or a cover drawn in a colour of the theme when it ships none), its name, its state — *Ready to install*, or *Not in your licence* —, one line of what it is for, and its size in a few words (*5 screens · 15 menu entries · 1 dashboard*). A click opens [its page](#app-page). Without a delivery on record — a development checkout —, the section says that nothing can be added from the page.

### How an application is built \{#path\}

Eight steps, in order; each says in one sentence what it is for, shows what the installation already holds, and opens the page where it is done.

| # | Step | Opens |
|---|---|---|
| 1 | **Connect the data** — a connector reaches a database or an API; its queries and endpoints are the only place where data is read and written. | Data → Connectors |
| 2 | **Name the fields** — the dictionary gives every field its label, its format, its list of values, once for every screen. | Data → Dictionary |
| 3 | **Build the screens** — a screen is a query shown as a grid, with its filters, its record form, its actions. | Build → Studio |
| 4 | **Organise the menu** — folders and entries that open a screen, a dashboard, a page. | Screens → Menus |
| 5 | **Add the logic** — a service is steps composed into one call; a job runs steps on a schedule; a notification tells someone. | Logic → Services |
| 6 | **Show the figures** — dashboards and charts for what is watched every day; the Data Explorer for what is asked freely. | Insight → Dashboards |
| 7 | **Give access** — roles say who sees which menu, runs which query, and which rows are theirs. | Administer → Access |
| 8 | **Check and deliver** — the integrity check finds what is broken; a package carries the configuration to another environment. | Deploy → Package |

### An application's page \{#app-page\}

Every application of the delivery has a page, installed or not: a click on an available application's card, or **About** on an installed one's (its **…** → **About the application**). **Back** returns to the Overview. The page holds on one screen.

<svg viewBox="0 0 1400 466" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="apg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="apg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="apg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="apg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="960" height="436" rx="14" fill="url(#apg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="34" width="16" height="16" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="266" y="47" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Demo — sales analysis</text>
  <rect x="432.88" y="35" width="94" height="17" rx="8.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="479.88" y="46.7" fill="#4ade80" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Ready to install</text>
  <text x="266" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">delivered in liberty-apps 0.1.53 · needs Liberty 7.0.107</text>
  <rect x="1087" y="36" width="73" height="26" rx="5" fill="url(#apg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1123.5" y="52.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">↓ Install</text>
  <rect x="973" y="36" width="106" height="26" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1026.0" y="52.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⌂ Release notes</text>
  <line x1="220" y1="82" x2="1180" y2="82" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="100" width="470" height="264" rx="8" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="254" y="114" width="70" height="236" rx="4" fill="rgba(255,255,255,0.03)" stroke="#1f2937"/>
  <rect x="262" y="130" width="40" height="5" rx="2" fill="#334155"/>
  <rect x="262" y="146" width="48" height="5" rx="2" fill="#334155"/>
  <rect x="262" y="162" width="56" height="5" rx="2" fill="#334155"/>
  <rect x="262" y="178" width="40" height="5" rx="2" fill="#334155"/>
  <rect x="262" y="194" width="48" height="5" rx="2" fill="#334155"/>
  <rect x="262" y="210" width="56" height="5" rx="2" fill="#334155"/>
  <rect x="336" y="114" width="112" height="46" rx="4" fill="rgba(74,158,255,0.06)" stroke="#1f2937"/>
  <rect x="344" y="124" width="40" height="4" rx="2" fill="#475569"/>
  <rect x="344" y="136" width="56" height="10" rx="2" fill="#4a9eff" opacity="0.6"/>
  <rect x="458" y="114" width="112" height="46" rx="4" fill="rgba(74,158,255,0.06)" stroke="#1f2937"/>
  <rect x="466" y="124" width="40" height="4" rx="2" fill="#475569"/>
  <rect x="466" y="136" width="56" height="10" rx="2" fill="#4a9eff" opacity="0.6"/>
  <rect x="580" y="114" width="112" height="46" rx="4" fill="rgba(74,158,255,0.06)" stroke="#1f2937"/>
  <rect x="588" y="124" width="40" height="4" rx="2" fill="#475569"/>
  <rect x="588" y="136" width="56" height="10" rx="2" fill="#4a9eff" opacity="0.6"/>
  <rect x="336" y="170" width="356" height="180" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937"/>
  <polyline points="350,290 382,271 414,267 446,280 478,301 510,313 542,309 574,290 606,271 638,267 670,280" fill="none" stroke="#4ade80" strokeWidth="1.6"/>
  <rect x="352" y="330" width="16" height="20" fill="#4a9eff" opacity="0.45"/>
  <rect x="385" y="317" width="16" height="33" fill="#4a9eff" opacity="0.45"/>
  <rect x="418" y="304" width="16" height="46" fill="#4a9eff" opacity="0.45"/>
  <rect x="451" y="291" width="16" height="59" fill="#4a9eff" opacity="0.45"/>
  <rect x="484" y="328" width="16" height="22" fill="#4a9eff" opacity="0.45"/>
  <rect x="517" y="315" width="16" height="35" fill="#4a9eff" opacity="0.45"/>
  <rect x="550" y="302" width="16" height="48" fill="#4a9eff" opacity="0.45"/>
  <rect x="583" y="289" width="16" height="61" fill="#4a9eff" opacity="0.45"/>
  <rect x="616" y="326" width="16" height="24" fill="#4a9eff" opacity="0.45"/>
  <rect x="649" y="313" width="16" height="37" fill="#4a9eff" opacity="0.45"/>
  <circle cx="262" cy="232.0" r="13" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="237.0" fill="#cbd5e1" fontSize="15" textAnchor="middle" fontFamily="system-ui, sans-serif">‹</text>
  <circle cx="688" cy="232.0" r="13" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="688" y="237.0" fill="#cbd5e1" fontSize="15" textAnchor="middle" fontFamily="system-ui, sans-serif">›</text>
  <rect x="240" y="374" width="76" height="44" rx="5" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="2"/>
  <rect x="248" y="382" width="60" height="5" rx="2" fill="#334155"/>
  <rect x="248" y="392" width="44" height="18" rx="2" fill="#4ade80" opacity="0.35"/>
  <rect x="324" y="374" width="76" height="44" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="2"/>
  <rect x="332" y="382" width="60" height="5" rx="2" fill="#334155"/>
  <rect x="332" y="392" width="44" height="18" rx="2" fill="#4a9eff" opacity="0.35"/>
  <text x="240" y="436" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">1 / 2 — Sales overview: lines, periods, the monthly trend by business unit</text>
  <text x="734" y="112" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">A sales analysis built from Excel files, to show</text>
  <text x="734" y="127" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">what Liberty does with your data.</text>
  <text x="734" y="148" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">A demonstration application: items, companies and monthly</text>
  <text x="734" y="161" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">sales loaded from Excel files, then read on a dashboard and</text>
  <text x="734" y="174" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">in the Data Explorer. Sample files are shipped.</text>
  <circle cx="738" cy="190" r="1.8" fill="#94a3b8"/>
  <text x="746" y="193" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Load items, companies and a month of sales from Excel</text>
  <circle cx="738" cy="203" r="1.8" fill="#94a3b8"/>
  <text x="746" y="206" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Read revenue and quantities on the sales overview</text>
  <circle cx="738" cy="216" r="1.8" fill="#94a3b8"/>
  <text x="746" y="219" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Analyse the sales in the Data Explorer</text>
  <circle cx="738" cy="229" r="1.8" fill="#94a3b8"/>
  <text x="746" y="232" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Validate, close and reopen a period</text>
  <circle cx="738" cy="242" r="1.8" fill="#94a3b8"/>
  <text x="746" y="245" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Send a monthly digest by e-mail, as Excel files</text>
  <text x="734" y="268" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it needs</text>
  <circle cx="739" cy="281" r="5" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <path d="M736.6,281 l1.8,1.8 l3,-3.4" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="749" y="284" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Liberty 7.0.107 or later</text>
  <circle cx="953" cy="281" r="5" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <path d="M950.6,281 l1.8,1.8 l3,-3.4" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="963" y="284" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">In your licence</text>
  <circle cx="739" cy="296" r="5" fill="none" stroke="#64748b" strokeWidth="1.2"/>
  <circle cx="739" cy="296" r="1.6" fill="#64748b"/>
  <text x="749" y="299" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">A PostgreSQL database for its tables</text>
  <circle cx="953" cy="296" r="5" fill="none" stroke="#64748b" strokeWidth="1.2"/>
  <circle cx="953" cy="296" r="1.6" fill="#64748b"/>
  <text x="963" y="299" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Optional: an SMTP server, for the digest</text>
  <text x="734" y="322" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Installing it</text>
  <text x="734" y="337" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Creates its tables, loads the sample files and creates</text>
  <text x="734" y="350" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">three demo accounts.</text>
  <rect x="734" y="369" width="62" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="742" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="752.04" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">screens</text>
  <rect x="802" y="369" width="91" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="810" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">15</text>
  <text x="825.08" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">menu entries</text>
  <rect x="899" y="369" width="76" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="907" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="917.04" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">dashboards</text>
  <rect x="981" y="369" width="100" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="989" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="999.04" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Explorer models</text>
  <rect x="1087" y="369" width="48" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1095" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">8</text>
  <text x="1105.04" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">jobs</text>
  <rect x="734" y="393" width="124" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="742" y="406" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="752.04" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">assistant procedures</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its name and its state</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Installed · Ready · Not in your licence</text>
  <line x1="200" y1="47.0" x2="238" y2="42" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its pictures</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">← → or a thumbnail</text>
  <line x1="200" y1="227.0" x2="249" y2="232.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="20" y="414" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="429" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What each picture shows</text>
  <text x="30" y="442" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its caption, in the reader's language</text>
  <line x1="200" y1="431.0" x2="240" y2="433" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="4" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="19" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Release notes</text>
  <text x="1210" y="32" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the applications’ notes first</text>
  <line x1="1200" y1="21.0" x2="1026.0" y2="35" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The action that fits</text>
  <text x="1210" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Install · Open it · Ask Nomana</text>
  <line x1="1200" y1="87.0" x2="1160" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it is, what it brings</text>
  <text x="1210" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">from its catalogue</text>
  <line x1="1200" y1="157.0" x2="1150" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="248" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="263" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What it needs</text>
  <text x="1210" y="276" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty version and licence checked</text>
  <line x1="1200" y1="265.0" x2="1160" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="318" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="333" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What installing it does</text>
  <text x="1210" y="346" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or what removing it takes</text>
  <line x1="1200" y1="335.0" x2="1100" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="387" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="402" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Its figures</text>
  <text x="1210" y="415" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">counted from the delivery</text>
  <line x1="1200" y1="404.0" x2="1160" y2="403" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
</svg>

#### What it shows \{#app-page-parts\}

| Part | What it shows |
|---|---|
| **Header** | The application's name and its state — installed, ready to install or not in the licence —, then the version of the delivery it comes from and the oldest Liberty Next it runs on (*delivered in liberty-apps … · needs Liberty …*). |
| **Pictures** | The application's screens, one at a time, with ← → (or the keyboard's arrows) and a thumbnail per picture; under it, what the picture shows, in the reader's language. An application that ships no picture shows its drawn cover. |
| **What it is** | One line of what it is for, a paragraph, then what it brings, as a short list. An application that ships no description says so. |
| **What it needs** | The Liberty Next version it needs, checked against the one running (*Liberty … or later — this one is …*, marked in orange, when the one running is older); whether the licence covers it; then what it needs besides — its databases, its servers, what is optional. |
| **Installing it** / **Installed** | What installing it does — its connectors, screens, menu, jobs and predefined roles added, then its set-up jobs run; more when the application does more (sample files, reference data). Installed: what removing it takes and that its data stays; Liberty's own application (Nomaflow) says that it is part of Liberty and is not removed. |
| **Figures** | What it holds, counted from the delivery, never typed: screens, pages, menu entries, dashboards, Explorer models, jobs, predefined roles, assistant procedures, interfaces, connectors — those it has. |

#### Its buttons \{#app-page-buttons\}

The buttons at the top right follow the application's state:

| State | Buttons |
|---|---|
| *Ready to install* | **Install** — what it brings is asked first, then the job is followed in its window (see [below](#add-remove)). |
| *Installed* | **Open it** (the application in the Studio) and **Remove…** — the same remove flow as the card's **…**. Nomaflow, part of Liberty, has no **Remove…**. |
| *Not in your licence* | **Ask Nomana**, disabled: *Your licence does not cover this application: ask Nomana to add it.* |

**Release notes**, beside them, opens **Document → Release notes** on the applications' notes.

### Add or remove an application \{#add-remove\}

The applications of the vendor's delivery are added to an installation, or removed from it, from this page and from each application's page. Both are the work of two framework jobs, started from here and followed in a window; only a superuser runs them.

**Remove the application…**, in a card's **…** menu — or **Remove…** on the application's page —, first says what goes and what stays:

- what its configuration holds, part by part — screens, menu entries, dashboards, charts, Explorer models, connectors and pools, dictionary entries, interfaces, predefined roles, assistant, notification rules, shared actions, jobs —, each file kept in the configuration history first;
- *Its data stays*: the database of its pools and its tables are not touched;
- *The next upgrades will not bring it back*;
- the parts it shares with another application, which stay.

An application that another one uses cannot be removed: the window names the applications that use it. **Remove** then starts the job *Remove an application* (`liberty-app-remove`): it takes the application's menu, screens, models, dictionary, connectors, the pools nothing else uses, its roles and its jobs out of the configuration, reloads it, says in its log where the data is, and lists the users' roles that still name the application.

**Install**, on the page of an available application — an optional one (the sales demo, for instance) or one removed here —, asks first (*Install …?*): what comes, part by part, and that its database must exist and answer (its pools), then starts the job *Add an application* (`liberty-app-add`): the application is taken from the last delivery, what the configuration lacks is written, the configuration is reloaded, its database is checked, then its install jobs run one after the other — its tables, its first data. An application the licence key does not cover is shown *Not in your licence*, with **Ask Nomana** in place of **Install**: added, it would stay hidden.

The choice is recorded for the installation: the next upgrades keep an added application up to date, and never bring back one removed here — see [Licensed apps](../installation/deploy-prebuilt-apps.md#add-remove). When the job ends, the Overview, the application's page and the menus are read again.

---

## The Studio \{#studio\}

Pick an application at the top left. Beside it, the search box and the counts: screens, data, services, and — in orange — the screens nothing opens; at the far right, the integrity pill (*Nothing broken*, or the number of errors and warnings). Below, the map has four columns, each with its count, and the panel on the right.

| Column | Holds |
|---|---|
| **Menu** | The entries of the application's menu, in its order: a folder's entries are indented under it; the icon tells a folder, a screen or a dashboard. Its count is the number of entries, as on the overview's card — the folders are not counted. |
| **Screens** | Its screens, each with its label and its id. Icons say *Has a record form* and *Read only*. |
| **Data** | The queries (a database icon) and the endpoints (a globe) its screens use, each with its label and its key `connector.name`. A pen marks what *changes data*. |
| **Services** | The services its screens call, with their id. **All services…** opens the [Services](./build/services.md) page. |

The search box — *Find a screen, a query, a service…* — narrows every column at once (the menu is then shown flat).

### Follow the links \{#links\}

A click selects an item: **everything it is linked to lights up**, the links are drawn as curves across the columns, and the rest fades. Each column scrolls to bring a linked item into view. The selection follows the links all the way — a query lights the screens that use it and their menu entries; a menu entry lights its screen and everything that screen leads to. A screen opened inside another screen's record form is linked to it by a curve along the Screens column; an endpoint served by a service is linked to that service. A second click clears the selection, and a click on an item of the panel selects it in turn.

This answers, in one click, the questions that otherwise mean opening five editors: *what breaks if I change this query? which screens call this service? how does a user reach this screen?*

### What is loose \{#loose\}

The Studio shows what an application carries for nothing, and what is broken:

| Sign | Meaning |
|---|---|
| Warning on a screen | *No menu entry and no form opens this screen.* |
| Warning on a data item or a service | *It no longer exists: what points at it is broken.* |
| **Show the N no screen uses** (end of the Data column) | Lists the application's queries and endpoints no screen uses; **Hide the N no screen uses** folds them again. |
| Orange chip at the top | The number of screens nothing opens. |

A screen is opened when a menu entry opens it (the screen itself, or a query it reads), when another screen opens it (its row click, a tab of its record form, a `navigate` action), when an [Explorer entity](./explorer/model.md) names it, or when the menu entry of a page lists it in **Screens the page works through** (see [A page an application ships](./build/menus/item-types.md#app-page)). The rule is the one **Deploy → Integrity** applies: a screen the Studio says nothing opens is the orphan screen Integrity reports. The integrity chip beside it opens the full check.

### Edit in place \{#edit\}

The panel on the right says what the selection is, what it uses and what uses it — and carries the way to change it:

| Selection | The panel shows | Buttons |
|---|---|---|
| Nothing | The application's name, **To look at** (what is loose, or *Every screen is reachable and every query is used.*) and the application's **Dashboards**, tagged *not in the menu* when no entry opens them; a dashboard opens the dashboards editor. | — |
| A **screen** | Its key `application.screen`, *Data it uses* — each tagged *reads*, *saves* or *calls* —, *Services it calls*, *Screens inside its form*. | **Design**, **Open the screen** |
| A **query** or an **endpoint** | Its key, *Used by* (each screen with *reads*, *saves* or *calls*), *Served by the service*. | **Edit the query** / **Edit the endpoint** |
| A **service** | Its id and number of steps, *Used by*, *Exposed as* (`POST /api/http/<connector>/<endpoint>`). | **Design the flow**, **Run** |
| A **menu entry** | Its id and type, *Opens*. | **Edit the menu** |

The editors open **over the map** and come back to it, reloaded, with the selection kept:

| Button | Opens |
|---|---|
| **Design** (or a double click on a screen) | The [Screen Designer](./build/screens/overview.md), full window, on that screen: its stages *What it is*, *Data*, *Grid*, *Record form*, *Actions*, *Output*; **Cancel** comes back to the map. |
| **Edit the query** | The query editor (*Edit query*), on that query. |
| **Edit the endpoint** | The [endpoint editor](./build/api-endpoints.md). |
| **Design the flow** (or a double click on a service) | The [service designer](./build/services.md): its steps drawn top to bottom from **Start** to **Answer**, each with its checks in words and unfolded on a click; the service's label, description, tags and inputs on the right. |
| **Run** | Runs the service as it is saved, with the inputs typed, and shows its answer; its steps really run. |
| **Edit the menu**, a dashboard | The menus editor, opened on the application shown, or the dashboards editor, in a window with **Close**. |

**Open the screen** leaves the Studio for the screen itself.

A save refused in one of these editors keeps it open over the map, with what to correct listed in it — see [A refused save](./configuration/settings-ui.md#refused).

---

## Tips & best practices \{#tips\}

- Open the Studio **before** changing a shared query or service: the lit items are the test plan.
- Clear the loose items before a delivery — a screen nothing opens is either a missing menu entry or dead configuration.
- New to an application? Select its menu entries one by one: the map is its documentation.
- The Studio is one application at a time; **Find usages**, in each editor, searches the whole installation.

---

## Related

- [The Liberty Next workspace](./configuration/settings-ui.md) — the menu and how a save is applied.
- [Services](./build/services.md), [Tests](./build/tests.md), [API endpoints](./build/api-endpoints.md).
