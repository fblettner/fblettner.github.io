---
title: Vue d'ensemble et Studio
description: "Les deux pages sur lesquelles Liberty Next accueille ceux qui construisent : Vue d'ensemble — les applications de l'installation avec leurs chiffres, les applications de la livraison non installées ici, chacune avec sa page (ce qu'elle apporte et ce qu'il lui faut, Installer, Retirer), et les huit étapes de construction d'une application — et le Studio, la carte d'une application (menu, écrans, données, services) où une sélection met en évidence ce qui lui est lié, où ce que rien n'utilise est signalé et où chaque éditeur s'ouvre sur place."
keywords: [Liberty Next, Studio, Vue d'ensemble, applications disponibles, page d'une application, installer une application, carte d'application, low-code, écrans, requêtes, points d'accès, services, dépendances, inutilisé, intégrité, modification sur place]
---

# Vue d'ensemble et Studio

Deux pages donnent la vision complète avant d'ouvrir le moindre éditeur. **Vue d'ensemble** présente les applications de l'installation, celles de la livraison qui peuvent être ajoutées — chacune avec sa page —, et le chemin qui en construit une. Le **Studio** présente une application sous forme de **carte** — son menu, ses écrans, les données qu'ils utilisent, les services qu'ils appellent — et permet de tout modifier sans quitter la page.

Accès : **Liberty Next → Vue d'ensemble** et **Liberty Next → Construire → Studio**, pour les superutilisateurs et les développeurs (`liberty:develop` — voir [Développeurs](build/secure/developers.md)) ; ajouter ou retirer une application de la livraison reste réservé au superutilisateur.

---

## Vue d'ensemble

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
  <text x="380" y="76.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕  Chercher un écran, une requête, un service…</text>
  <rect x="610" y="62" width="62" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="621" y="76.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="630.04" y="76.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Écrans</text>
  <rect x="678" y="62" width="67" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="689" y="76.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="698.04" y="76.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Données</text>
  <rect x="751" y="62" width="72" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="762" y="76.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="771.04" y="76.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Services</text>
  <rect x="829" y="62" width="168" height="22" rx="11" fill="rgba(255,159,10,0.12)" stroke="rgba(255,159,10,0.45)" strokeWidth="1"/>
  <text x="913.0" y="76.5" fill="#fb923c" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⚠ 1 écran(s) que rien n'ouvre</text>
  <rect x="1063" y="62" width="97" height="22" rx="11" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="1111.5" y="76.5" fill="#4ade80" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Rien de cassé</text>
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
  <text x="398.0" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉCRANS</text>
  <text x="510.0" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <ellipse cx="547.5" cy="112" rx="5" ry="2" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <path d="M542.5,112 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <text x="558.0" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DONNÉES</text>
  <text x="692.0" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <rect x="724.0" y="110" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <rect x="730.0" y="116" width="4.5" height="4.5" rx="1" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <path d="M726.2,114.5 v3.5 h3.8" fill="none" stroke="#94a3b8" strokeWidth="1.1"/>
  <text x="740.0" y="119" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SERVICES</text>
  <text x="830.0" y="119" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">2</text>
  <g opacity="0.3">
  <rect x="250" y="132" width="100" height="24" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <path d="M258,140.5 h4 l1.5,1.5 h5.5 v7 h-11 Z" fill="none" stroke="#fb923c" strokeWidth="1.2"/>
  <text x="275" y="147.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Ventes</text>
  </g>
  <g>
  <rect x="262" y="162" width="88" height="24" rx="6" fill="#111827" stroke="rgba(255,159,10,0.45)" strokeWidth="1"/>
  <rect x="270" y="168.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="270" y="174.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="168.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="174.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="287" y="177.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
  </g>
  <g opacity="0.3">
  <rect x="262" y="192" width="88" height="24" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="270" y="198.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="270" y="204.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="198.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <rect x="276" y="204.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="287" y="207.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Affaires</text>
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
  <text x="275" y="267.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activités</text>
  </g>
  <g>
  <rect x="382.0" y="132" width="128" height="32" rx="6" fill="#111827" stroke="#4ade80" strokeWidth="1.6"/>
  <rect x="390.0" y="142.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="390.0" y="148.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="142.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="396.0" y="148.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="407.0" y="145.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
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
  <text x="407.0" y="225.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Affaires</text>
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
  <text x="407.0" y="265.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activités</text>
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
  <text x="407.0" y="305.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Ancien import</text>
  <text x="407.0" y="317" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">old_import</text>
  <path d="M495.0,312.0 L500.0,303.0 L505.0,312.0 Z" fill="none" stroke="#fb923c" strokeWidth="1.2"/>
  <text x="500.0" y="311.0" fill="#fb923c" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">!</text>
  </g>
  <g>
  <rect x="542.0" y="132" width="150" height="32" rx="6" fill="#111827" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <ellipse cx="555.5" cy="144.5" rx="5" ry="2" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <path d="M550.5,144.5 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="567.0" y="145.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
  <text x="567.0" y="157" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.customers_get</text>
  </g>
  <g>
  <rect x="542.0" y="172" width="150" height="32" rx="6" fill="#111827" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <ellipse cx="555.5" cy="184.5" rx="5" ry="2" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <path d="M550.5,184.5 v7 a5,2 0 0 0 10,0 v-7" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="567.0" y="185.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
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
  <text x="567.0" y="265.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Affaires</text>
  <text x="567.0" y="277" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.deals_get</text>
  </g>
  <g opacity="0.3">
  <rect x="542.0" y="292" width="150" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="555.5" cy="308.0" r="5" fill="none" stroke="#4a9eff" strokeWidth="1.1"/>
  <ellipse cx="555.5" cy="308.0" rx="2.2" ry="5" fill="none" stroke="#4a9eff" strokeWidth="1"/>
  <line x1="550.5" y1="308.0" x2="560.5" y2="308.0" stroke="#4a9eff" strokeWidth="1"/>
  <text x="567.0" y="305.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Encours client</text>
  <text x="567.0" y="317" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">erp.credit_check</text>
  </g>
  <rect x="542.0" y="332" width="150" height="24" rx="6" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="551.0" y="347.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Afficher les 2 qu'aucun écran…</text>
  <g>
  <rect x="724.0" y="132" width="106" height="32" rx="6" fill="#111827" stroke="rgba(168,85,247,0.45)" strokeWidth="1"/>
  <rect x="732.0" y="142.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <rect x="738.0" y="148.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <path d="M734.2,147.0 v3.5 h3.8" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <text x="749.0" y="145.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôle crédit</text>
  <text x="749.0" y="157" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">check_credit</text>
  </g>
  <g opacity="0.3">
  <rect x="724.0" y="172" width="106" height="32" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="732.0" y="182.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <rect x="738.0" y="188.5" width="4.5" height="4.5" rx="1" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <path d="M734.2,187.0 v3.5 h3.8" fill="none" stroke="#c084fc" strokeWidth="1.1"/>
  <text x="749.0" y="185.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Clôturer</text>
  <text x="749.0" y="197" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">close_deal</text>
  </g>
  <rect x="724.0" y="212" width="106" height="24" rx="6" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="733.0" y="227.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Tous les services…</text>
  <path d="M 350 174.0 C 366.0 174.0, 366.0 148.0, 382.0 148.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 526.0 148.0, 526.0 148.0, 542.0 148.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 526.0 148.0, 526.0 188.0, 542.0 188.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 534.0 148.0, 534.0 188.0, 510.0 188.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 188.0 C 526.0 188.0, 526.0 228.0, 542.0 228.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <path d="M 510.0 148.0 C 600.0 122.0, 634.0 122.0, 724.0 148.0" fill="none" stroke="#4a9eff" strokeWidth="1.5" strokeOpacity="0.8"/>
  <rect x="854" y="98" width="306" height="300" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="870" y="120" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉCRAN</text>
  <text x="870" y="140" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
  <text x="870" y="156" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">crm.customers</text>
  <rect x="870" y="166" width="77" height="22" rx="5" fill="url(#stu-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="908.5" y="180.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✎ Concevoir</text>
  <rect x="955" y="166" width="102" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1006.0" y="180.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">↗ Ouvrir l'écran</text>
  <text x="870" y="206" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Données qu'il utilise</text>
  <rect x="870" y="213" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="226.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">crm.customers_get</text>
  <text x="1136" y="226.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">lit</text>
  <rect x="870" y="237" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="250.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">crm.customers_put</text>
  <text x="1136" y="250.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">enregistre</text>
  <text x="870" y="274" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Services qu'il appelle</text>
  <rect x="870" y="281" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="294.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">check_credit</text>
  <text x="870" y="318" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Écrans dans sa fiche</text>
  <rect x="870" y="325" width="274" height="20" rx="4" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="878" y="338.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">contacts</text>
  <rect x="20" y="56" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="71" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une application</text>
  <text x="30" y="84" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sa carte ; la recherche filtre tout</text>
  <line x1="200" y1="73.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un clic sélectionne</text>
  <text x="30" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les liens s'éclairent, le reste s'estompe</text>
  <line x1="200" y1="125.0" x2="384.0" y2="135" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Entrée de menu → écran</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les dossiers décalent leurs entrées</text>
  <line x1="200" y1="193.0" x2="262" y2="174" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rien ne l'ouvre</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ni entrée de menu, ni fiche</text>
  <line x1="200" y1="267.0" x2="500.0" y2="304" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'aucun écran n'utilise</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affiché à la demande, en fin de liste</text>
  <line x1="200" y1="357.0" x2="542.0" y2="344" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Intégrité</text>
  <text x="1210" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre le contrôle complet</text>
  <line x1="1200" y1="47.0" x2="1160" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="98" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="113" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La sélection</text>
  <text x="1210" y="126" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son type, son nom, sa clé</text>
  <line x1="1200" y1="115.0" x2="954" y2="136" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier sur place</text>
  <text x="1210" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Concevoir s'ouvre sur la carte</text>
  <line x1="1200" y1="177.0" x2="1057" y2="177" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="232" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="247" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'il utilise</text>
  <text x="1210" y="260" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lit · enregistre · appelle</text>
  <line x1="1200" y1="249.0" x2="1144" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
  <rect x="1200" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dans sa fiche</text>
  <text x="1210" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les écrans que porte sa fiche</text>
  <line x1="1200" y1="347.0" x2="1144" y2="335" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#stu-arrow)"/>
</svg>

---

## La page Vue d'ensemble \{#overview\}

La page comporte un en-tête et trois sections.

<svg viewBox="0 0 1400 578" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ovw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ovw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ovw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ovw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="960" height="548" rx="14" fill="url(#ovw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Liberty Next construit des applications par configuration : aucune table de métadonnées, aucun code à déployer pour un écran.</text>
  <rect x="240" y="80" width="117" height="24" rx="5" fill="url(#ovw-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="298.5" y="95.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄ Ouvrir le Studio</text>
  <rect x="365" y="80" width="160" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="445.0" y="95.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Une nouvelle application</text>
  <rect x="533" y="80" width="208" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="637.0" y="95.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Un nouvel écran, avec l'assistant</text>
  <text x="1160" y="96" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">v7.0.x</text>
  <rect x="856" y="81" width="254" height="22" rx="11.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="983.0" y="95.2" fill="#4ade80" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tests : 4 réussi(s) · 0 en échec · 0 modifié(s)</text>
  <rect x="755" y="81" width="93" height="22" rx="11.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="801.5" y="95.2" fill="#4ade80" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Rien de cassé</text>
  <text x="240" y="128" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Les applications</text>
  <text x="350.56" y="128" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">chacune s'ouvre dans le Studio : sa carte, modifiée sur place</text>
  <rect x="240.0" y="140" width="298.6666666666667" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">crm</text>
  <text x="526.6666666666667" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Studio →</text>
  <text x="476.58666666666676" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">À propos</text>
  <text x="252.0" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">6</text>
  <text x="252.0" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Écrans</text>
  <text x="320.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">8</text>
  <text x="320.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">entrées de menu</text>
  <text x="389.33333333333337" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">9</text>
  <text x="389.33333333333337" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Données</text>
  <text x="458.0" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="458.0" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Services</text>
  <text x="252.0" y="212" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">⚠ 1 écran(s) que rien n'ouvre</text>
  <rect x="498.66666666666674" y="198" width="28" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="512.6666666666667" y="211" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">···</text>
  <rect x="550.6666666666667" y="140" width="298.6666666666667" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="562.6666666666667" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">hr</text>
  <text x="837.3333333333335" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Studio →</text>
  <text x="787.2533333333334" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">À propos</text>
  <text x="562.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <text x="562.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Écrans</text>
  <text x="631.3333333333334" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="631.3333333333334" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">entrées de menu</text>
  <text x="700.0000000000001" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">7</text>
  <text x="700.0000000000001" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Données</text>
  <text x="768.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="768.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Services</text>
  <text x="562.6666666666667" y="212" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">✓ Tous les écrans sont accessibles</text>
  <rect x="809.3333333333335" y="198" width="28" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="823.3333333333335" y="211" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">···</text>
  <rect x="861.3333333333334" y="140" width="298.6666666666667" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="873.3333333333334" y="160" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">sales</text>
  <text x="1148.0" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Studio →</text>
  <text x="1097.92" y="160" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">À propos</text>
  <text x="873.3333333333334" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">9</text>
  <text x="873.3333333333334" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Écrans</text>
  <text x="942.0" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">12</text>
  <text x="942.0" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">entrées de menu</text>
  <text x="1010.6666666666667" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">14</text>
  <text x="1010.6666666666667" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Données</text>
  <text x="1079.3333333333335" y="182" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="1079.3333333333335" y="194" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Services</text>
  <text x="873.3333333333334" y="212" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">✓ Tous les écrans sont accessibles</text>
  <rect x="1120.0" y="198" width="28" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1134.0" y="211" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">···</text>
  <text x="240" y="252" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Applications disponibles</text>
  <text x="399.84000000000003" y="252" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">livrées avec Liberty, non installées ici — ouvrez-en une pour voir ce qu'elle apporte</text>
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
  <text x="252.0" y="342" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Démo — analyse des ventes</text>
  <rect x="402.0" y="332" width="94" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="449.0" y="342.7" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Prête à installer</text>
  <text x="252.0" y="361" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">Une analyse des ventes construite à partir</text>
  <text x="252.0" y="373" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">de fichiers Excel, pour montrer Liberty.</text>
  <rect x="252.0" y="386" width="230" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">5 écrans · 15 entrées de menu · 1 tableau de bord</text>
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
  <rect x="617.4666666666667" y="332" width="94" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="664.4666666666667" y="342.7" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Prête à installer</text>
  <text x="562.6666666666667" y="361" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">Des dossiers partagés pour vos équipes,</text>
  <text x="562.6666666666667" y="373" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">dans Liberty.</text>
  <rect x="562.6666666666667" y="386" width="177" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="570.6666666666667" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">1 page · 2 entrées de menu · 2 tâches</text>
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
  <rect x="922.5333333333334" y="332" width="112" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="978.5333333333334" y="342.7" fill="#fb923c" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Hors de votre licence</text>
  <text x="873.3333333333334" y="361" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">Administrer JD Edwards : sécurité, données,</text>
  <text x="873.3333333333334" y="373" fill="#94a3b8" fontSize="8.3" fontFamily="system-ui, sans-serif">montées de version, bascules et plateforme.</text>
  <rect x="873.3333333333334" y="386" width="190" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="881.3333333333334" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">62 écrans · 9 pages · 79 entrées de menu</text>
  <text x="240" y="444" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Comment une application se construit</text>
  <text x="473.76" y="444" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">huit étapes, dans cet ordre — chacune s'ouvre là où elle se fait</text>
  <rect x="240.0" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="474" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">1</text>
  <text x="264.0" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Connecter les données</text>
  <text x="250.0" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">3 connecteurs · 42 requêtes · 6 points d'accès</text>
  <rect x="472.5" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482.5" y="474" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">2</text>
  <text x="496.5" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Nommer les champs</text>
  <text x="482.5" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">180 entrées du dictionnaire</text>
  <rect x="705.0" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="715.0" y="474" fill="#4ade80" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">3</text>
  <text x="729.0" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Construire les écrans</text>
  <text x="715.0" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">19 écrans · 8 avec une fiche</text>
  <rect x="937.5" y="456" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="947.5" y="474" fill="#4ade80" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">4</text>
  <text x="961.5" y="474" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Organiser le menu</text>
  <text x="947.5" y="492" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">25 entrées de menu</text>
  <rect x="240.0" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="528" fill="#c084fc" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">5</text>
  <text x="264.0" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter la logique</text>
  <text x="250.0" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">5 services · 4 tâches</text>
  <rect x="472.5" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482.5" y="528" fill="#fb923c" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">6</text>
  <text x="496.5" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Montrer les chiffres</text>
  <text x="482.5" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">3 tableaux de bord · 2 modèles de l'Explorateur</text>
  <rect x="705.0" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="715.0" y="528" fill="#facc15" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">7</text>
  <text x="729.0" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Donner l'accès</text>
  <text x="715.0" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">rôles, permissions, périmètre</text>
  <rect x="937.5" y="510" width="222.5" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="947.5" y="528" fill="#facc15" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">8</text>
  <text x="961.5" y="528" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier et livrer</text>
  <text x="947.5" y="546" fill="#cbd5e1" fontSize="7.8" fontFamily="system-ui, sans-serif">intégrité · paquet · historique</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Point de départ</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le Studio, ou l'assistant d'écran</text>
  <line x1="200" y1="87.0" x2="240" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une carte par application</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">écrans · menu · données · services</text>
  <line x1="200" y1="167.0" x2="240" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qui est isolé</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">écrans que rien n'ouvre, références</text>
  <line x1="200" y1="213.0" x2="252" y2="209" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Non installées ici</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">image, nom, état, à quoi elle sert</text>
  <line x1="200" y1="279.0" x2="240" y2="292" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="356" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="371" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sa taille</text>
  <text x="30" y="384" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comptée dans la livraison</text>
  <line x1="200" y1="373.0" x2="252" y2="394" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="20" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Huit étapes, dans l’ordre</text>
  <text x="30" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune ouvre l'endroit où elle se fait</text>
  <line x1="200" y1="487.0" x2="240" y2="480" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Intégrité · tests</text>
  <text x="1210" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque pastille ouvre sa page</text>
  <line x1="1200" y1="47.0" x2="765" y2="81" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À propos · Studio</text>
  <text x="1210" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sa page, ou sa carte</text>
  <line x1="1200" y1="127.0" x2="1140" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">… sur la carte</text>
  <text x="1210" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">À propos · Studio · Retirer…</text>
  <line x1="1200" y1="187.0" x2="1140" y2="207" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un clic ouvre sa page</text>
  <text x="1210" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'elle apporte, Installer</text>
  <line x1="1200" y1="317.0" x2="1150" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
  <rect x="1200" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Hors licence</text>
  <text x="1210" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">présentée, non installable</text>
  <line x1="1200" y1="377.0" x2="1036.5333333333333" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ovw-arrow)"/>
</svg>

**En-tête** — **Ouvrir le Studio**, **Une nouvelle application** (la page [Nouvelle application](./new-application.md), en six étapes), **Un nouvel écran, avec l'assistant** (l'[Assistant de création d'écran](./build/screen-assistant.md)), la version de l'installation tout à droite, et deux pastilles d'état : l'intégrité de la configuration — *Rien de cassé*, ou le nombre d'erreurs et d'avertissements, qui ouvre **Déployer → Intégrité** — et, dès qu'il existe des cas de test, les totaux des [tests](./build/tests.md), qui ouvrent **Exploiter → Résultats des tests**.

### Les applications \{#apps\}

Une carte par application : son nombre d'**écrans**, d'**entrées de menu**, de **données** (requêtes et points d'accès) et de **services**, et une ligne d'état : *Tous les écrans sont accessibles*, ou le nombre d'écrans que rien n'ouvre et de références cassées. Une carte — son lien **Studio →** — ouvre l'application dans le Studio ; **À propos**, à côté, ouvre [sa page](#app-page). Son bouton **…** propose **À propos de l'application**, **Ouvrir dans le Studio** et **Retirer l'application…** — voir [Ajouter ou retirer une application](#add-remove).

### Applications disponibles \{#available\}

*Livrées avec Liberty, non installées ici — ouvrez-en une pour voir ce qu'elle apporte* : une carte par application de la livraison absente de l'installation — les facultatives, et celles retirées ici. Chaque carte montre l'image de l'application (ou, faute d'image livrée, une couverture dessinée dans une couleur du thème), son nom, son état — *Prête à installer* ou *Hors de votre licence* —, une ligne sur son usage et sa taille en quelques mots (*5 écrans · 15 entrées de menu · 1 tableau de bord*). Un clic ouvre [sa page](#app-page). Sans livraison enregistrée — une copie de développement —, la section indique que rien ne peut être ajouté depuis la page.

### Comment une application se construit \{#path\}

Huit étapes, dans l'ordre ; chacune dit en une phrase à quoi elle sert, montre ce que l'installation contient déjà et ouvre la page où elle se réalise.

| # | Étape | Ouvre |
|---|---|---|
| 1 | **Connecter les données** — un connecteur atteint une base ou une API ; ses requêtes et ses points d'accès sont le seul endroit où les données sont lues et écrites. | Données → Connecteurs |
| 2 | **Nommer les champs** — le dictionnaire donne à chaque champ son libellé, son format, sa liste de valeurs, une fois pour tous les écrans. | Données → Dictionnaire |
| 3 | **Construire les écrans** — un écran est une requête affichée en grille, avec ses filtres, sa fiche, ses actions. | Construire → Studio |
| 4 | **Organiser le menu** — des dossiers et des entrées qui ouvrent un écran, un tableau de bord, une page. | Écrans → Menus |
| 5 | **Ajouter la logique** — un service compose des étapes en un seul appel ; une tâche exécute des étapes selon une planification ; une notification prévient quelqu'un. | Logique → Services |
| 6 | **Montrer les chiffres** — des tableaux de bord et des graphiques pour ce qui se suit chaque jour ; l'explorateur de données pour les questions libres. | Analyse → Tableaux de bord |
| 7 | **Donner l'accès** — les rôles disent qui voit quel menu, exécute quelle requête, et quelles lignes lui reviennent. | Administrer → Accès |
| 8 | **Vérifier et livrer** — le contrôle d'intégrité trouve ce qui est cassé ; un paquet porte la configuration vers un autre environnement. | Déployer → Paquet |

### La page d'une application \{#app-page\}

Chaque application de la livraison a sa page, installée ou non : un clic sur la carte d'une application disponible, ou **À propos** sur celle d'une application installée (son **…** → **À propos de l'application**). **Retour** ramène à la Vue d'ensemble. La page tient sur un seul écran.

<svg viewBox="0 0 1400 466" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="apg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="apg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="apg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="apg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="960" height="436" rx="14" fill="url(#apg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="34" width="16" height="16" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="266" y="47" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Démo — analyse des ventes</text>
  <rect x="462.0" y="35" width="98" height="17" rx="8.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="511.0" y="46.7" fill="#4ade80" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Prête à installer</text>
  <text x="266" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">livrée dans liberty-apps 0.1.53 · demande Liberty 7.0.107</text>
  <rect x="1076" y="36" width="84" height="26" rx="5" fill="url(#apg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1118.0" y="52.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">↓ Installer</text>
  <rect x="945" y="36" width="123" height="26" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1006.5" y="52.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⌂ Notes de version</text>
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
  <text x="240" y="436" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">1 / 2 — Vue des ventes : lignes, périodes, la tendance mensuelle par business unit</text>
  <text x="734" y="112" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Une analyse des ventes construite à partir de fichiers</text>
  <text x="734" y="127" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Excel, pour montrer ce que Liberty fait de vos données.</text>
  <text x="734" y="148" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Une application de démonstration : articles, sociétés et</text>
  <text x="734" y="161" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">ventes mensuelles chargés depuis des fichiers Excel, puis lus</text>
  <text x="734" y="174" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">sur un tableau de bord et dans l'explorateur de données.</text>
  <circle cx="738" cy="190" r="1.8" fill="#94a3b8"/>
  <text x="746" y="193" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Articles, sociétés et ventes chargés depuis Excel</text>
  <circle cx="738" cy="203" r="1.8" fill="#94a3b8"/>
  <text x="746" y="206" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Chiffre d’affaires et quantités, période par période</text>
  <circle cx="738" cy="216" r="1.8" fill="#94a3b8"/>
  <text x="746" y="219" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ventes analysées dans l’explorateur de données</text>
  <circle cx="738" cy="229" r="1.8" fill="#94a3b8"/>
  <text x="746" y="232" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Une période validée, close ou rouverte</text>
  <circle cx="738" cy="242" r="1.8" fill="#94a3b8"/>
  <text x="746" y="245" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Un récapitulatif mensuel envoyé par e-mail</text>
  <text x="734" y="268" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'il lui faut</text>
  <circle cx="739" cy="281" r="5" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <path d="M736.6,281 l1.8,1.8 l3,-3.4" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="749" y="284" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Liberty 7.0.107 ou plus récent</text>
  <circle cx="953" cy="281" r="5" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <path d="M950.6,281 l1.8,1.8 l3,-3.4" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="963" y="284" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Dans votre licence</text>
  <circle cx="739" cy="296" r="5" fill="none" stroke="#64748b" strokeWidth="1.2"/>
  <circle cx="739" cy="296" r="1.6" fill="#64748b"/>
  <text x="749" y="299" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Une base PostgreSQL pour ses tables</text>
  <circle cx="953" cy="296" r="5" fill="none" stroke="#64748b" strokeWidth="1.2"/>
  <circle cx="953" cy="296" r="1.6" fill="#64748b"/>
  <text x="963" y="299" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Facultatif : un serveur SMTP</text>
  <text x="734" y="322" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'installer</text>
  <text x="734" y="337" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Crée ses tables, charge les fichiers d'exemple et crée</text>
  <text x="734" y="350" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">trois comptes de démonstration.</text>
  <rect x="734" y="369" width="57" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="742" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">5</text>
  <text x="752.04" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">écrans</text>
  <rect x="797" y="369" width="105" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="805" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">15</text>
  <text x="820.08" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">entrées de menu</text>
  <rect x="908" y="369" width="105" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="916" y="382" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="926.04" y="382" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">tableaux de bord</text>
  <rect x="734" y="393" width="143" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="742" y="406" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="752.04" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">modèles de l'Explorateur</text>
  <rect x="883" y="393" width="57" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="891" y="406" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">8</text>
  <text x="901.04" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">tâches</text>
  <rect x="946" y="393" width="148" height="19" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="954" y="406" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="964.04" y="406" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">procédures de l'assistant</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Son nom et son état</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Installée · Prête · Hors licence</text>
  <line x1="200" y1="47.0" x2="238" y2="42" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses images</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">← → ou une vignette</text>
  <line x1="200" y1="227.0" x2="249" y2="232.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="20" y="414" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="429" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que montre l’image</text>
  <text x="30" y="442" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sa légende, dans la langue du lecteur</text>
  <line x1="200" y1="431.0" x2="240" y2="433" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="4" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="19" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Notes de version</text>
  <text x="1210" y="32" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">celles des applications d’abord</text>
  <line x1="1200" y1="21.0" x2="1006.5" y2="35" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L’action qui convient</text>
  <text x="1210" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">selon l'état de l'application</text>
  <line x1="1200" y1="87.0" x2="1160" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'elle apporte</text>
  <text x="1210" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tiré de son catalogue</text>
  <line x1="1200" y1="157.0" x2="1150" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="248" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="263" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'il lui faut</text>
  <text x="1210" y="276" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">version de Liberty et licence vérifiées</text>
  <line x1="1200" y1="265.0" x2="1160" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="318" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="333" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que fait l'installation</text>
  <text x="1210" y="346" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou ce que le retrait enlève</text>
  <line x1="1200" y1="335.0" x2="1100" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
  <rect x="1200" y="387" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1210" y="402" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses chiffres</text>
  <text x="1210" y="415" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comptés dans la livraison</text>
  <line x1="1200" y1="404.0" x2="1160" y2="403" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#apg-arrow)"/>
</svg>

#### Son contenu \{#app-page-parts\}

| Partie | Contenu |
|---|---|
| **En-tête** | Le nom de l'application et son état — installée, prête à installer ou hors licence —, puis la version de la livraison d'où elle vient et la plus ancienne version de Liberty Next sur laquelle elle fonctionne (*livrée dans liberty-apps … · demande Liberty …*). |
| **Images** | Les écrans de l'application, un à la fois, avec ← → (ou les flèches du clavier) et une vignette par image ; dessous, ce que montre l'image, dans la langue du lecteur. Une application qui ne livre pas d'image affiche sa couverture dessinée. |
| **Présentation** | Une ligne sur son usage, un paragraphe, puis ce qu'elle apporte, en une courte liste. Une application qui ne livre pas de description l'indique. |
| **Ce qu'il lui faut** | La version de Liberty Next qu'elle demande, comparée à celle en service (*Liberty … ou plus récent — celui-ci est en …*, en orange, quand celle en service est plus ancienne) ; si la licence la couvre ; puis ce qu'il lui faut par ailleurs — ses bases, ses serveurs, ce qui est facultatif. |
| **L'installer** / **Installée** | Ce que fait l'installation — ses connecteurs, écrans, menu, tâches et rôles prédéfinis ajoutés, puis ses tâches d'installation exécutées ; davantage quand l'application en fait plus (fichiers d'exemple, données de référence). Installée : ce que le retrait enlève, et le fait que ses données restent ; l'application propre à Liberty (Nomaflow) indique qu'elle fait partie de Liberty et ne se retire pas. |
| **Chiffres** | Son contenu, compté dans la livraison et jamais saisi : écrans, pages, entrées de menu, tableaux de bord, modèles de l'Explorateur, tâches, rôles prédéfinis, procédures de l'assistant, interfaces, connecteurs — ceux qu'elle possède. |

#### Ses boutons \{#app-page-buttons\}

Les boutons en haut à droite dépendent de l'état de l'application :

| État | Boutons |
|---|---|
| *Prête à installer* | **Installer** — ce qu'elle apporte est d'abord annoncé, puis la tâche est suivie dans sa fenêtre (voir [plus bas](#add-remove)). |
| *Installée* | **L'ouvrir** (l'application dans le Studio) et **Retirer…** — le même retrait que depuis le **…** de la carte. Nomaflow, qui fait partie de Liberty, n'a pas de **Retirer…**. |
| *Hors de votre licence* | **Demander à Nomana**, désactivé : *Votre licence ne couvre pas cette application : demandez à Nomana de l'y ajouter.* |

**Notes de version**, à côté, ouvre **Documenter → Notes de version** sur les notes des applications.

### Ajouter ou retirer une application \{#add-remove\}

Les applications de la livraison de l'éditeur s'ajoutent à une installation, ou s'en retirent, depuis cette page et depuis la page de chaque application. Les deux opérations sont assurées par deux tâches du framework, lancées d'ici et suivies dans une fenêtre ; seul un superutilisateur peut les exécuter.

**Retirer l'application…**, dans le menu **…** d'une carte — ou **Retirer…** sur la page de l'application —, annonce d'abord ce qui part et ce qui reste :

- le contenu de sa configuration, élément par élément — écrans, entrées de menu, tableaux de bord, graphiques, modèles de l'Explorateur, connecteurs et pools, entrées du dictionnaire, interfaces, rôles prédéfinis, assistant, règles de notification, actions partagées, tâches —, chaque fichier étant d'abord gardé dans l'historique de la configuration ;
- *Ses données restent* : la base de ses pools et ses tables ne sont pas touchées ;
- *Les prochaines mises à jour ne la ramèneront pas* ;
- les éléments partagés avec une autre application, qui restent en place.

Une application utilisée par une autre ne peut pas être retirée : la fenêtre cite les applications qui s'en servent. **Retirer** lance ensuite la tâche *Retirer une application* (`liberty-app-remove`) : elle sort de la configuration le menu, les écrans, les modèles, le dictionnaire, les connecteurs de l'application, les pools que rien d'autre n'utilise, ses rôles et ses tâches, recharge la configuration, indique dans son journal où se trouvent les données et cite les rôles d'utilisateurs qui nomment encore l'application.

**Installer**, sur la page d'une application disponible — une application facultative (la démo des ventes, par exemple) ou retirée ici —, demande d'abord confirmation (*Installer … ?*) : ce qui arrive, élément par élément, et le rappel que sa base doit exister et répondre (ses pools), puis lance la tâche *Ajouter une application* (`liberty-app-add`) : l'application est reprise de la dernière livraison, ce qui manque à la configuration est écrit, la configuration est rechargée, sa base est vérifiée, puis ses tâches d'installation s'exécutent l'une après l'autre — ses tables, ses premières données. Une application que la clé de licence ne couvre pas est signalée hors licence, avec **Demander à Nomana** à la place d'**Installer** : ajoutée, elle resterait cachée.

Le choix est enregistré pour l'installation : les mises à jour suivantes tiennent à jour une application ajoutée et ne ramènent jamais une application retirée ici — voir [Applications sous licence](../installation/deploy-prebuilt-apps.md#add-remove). À la fin de la tâche, la Vue d'ensemble, la page de l'application et les menus sont relus.

---

## Le Studio \{#studio\}

L'application se choisit en haut à gauche. À côté se trouvent la zone de recherche et les compteurs : écrans, données, services et, en orange, les écrans que rien n'ouvre ; tout à droite, la pastille d'intégrité (*Rien de cassé*, ou le nombre d'erreurs et d'avertissements). En dessous, la carte comporte quatre colonnes, chacune avec son compteur, et le panneau de droite.

| Colonne | Contenu |
|---|---|
| **Menu** | Les entrées du menu de l'application, dans son ordre : les entrées d'un dossier sont décalées sous lui ; l'icône distingue un dossier, un écran et un tableau de bord. Son compteur donne le nombre d'entrées, comme la carte de la vue d'ensemble — les dossiers n'y figurent pas. |
| **Écrans** | Ses écrans, chacun avec son libellé et son identifiant. Des icônes signalent *A une fiche* et *Lecture seule*. |
| **Données** | Les requêtes (icône de base de données) et les points d'accès (icône de globe) utilisés par ses écrans, chacun avec son libellé et sa clé `connecteur.nom`. Un crayon marque ce qui *modifie des données*. |
| **Services** | Les services appelés par ses écrans, avec leur identifiant. **Tous les services…** ouvre la page [Services](./build/services.md). |

La zone de recherche — *Chercher un écran, une requête, un service…* — réduit toutes les colonnes à la fois (le menu s'affiche alors à plat).

### Suivre les liens \{#links\}

Un clic sélectionne un élément : **tout ce qui lui est lié s'éclaire**, les liens se dessinent en courbes d'une colonne à l'autre, et le reste s'estompe. Chaque colonne défile pour amener un élément lié à l'écran. La sélection suit les liens jusqu'au bout — une requête éclaire les écrans qui l'utilisent et leurs entrées de menu ; une entrée de menu éclaire son écran et tout ce à quoi cet écran mène. Un écran ouvert dans la fiche d'un autre écran lui est relié par une courbe le long de la colonne Écrans ; un point d'accès servi par un service est relié à ce service. Un second clic annule la sélection, et un clic sur un élément du panneau le sélectionne à son tour.

Un clic suffit ainsi pour répondre aux questions qui, autrement, obligent à ouvrir cinq éditeurs : *que casse la modification de cette requête ? quels écrans appellent ce service ? par où un utilisateur arrive-t-il à cet écran ?*

### Ce qui est isolé \{#loose\}

Le Studio signale ce qu'une application porte pour rien, et ce qui est cassé :

| Signe | Signification |
|---|---|
| Avertissement sur un écran | *Aucune entrée de menu ni aucune fiche n'ouvre cet écran.* |
| Avertissement sur une donnée ou un service | *N'existe plus : ce qui pointe dessus est cassé.* |
| **Afficher les N qu'aucun écran n'utilise** (en bas de la colonne Données) | Liste les requêtes et les points d'accès de l'application qu'aucun écran n'utilise ; **Masquer les N qu'aucun écran n'utilise** les replie. |
| Pastille orange en haut | Le nombre d'écrans que rien n'ouvre. |

Un écran est ouvert par une entrée de menu (l'écran lui-même, ou une requête qu'il lit), par un autre écran (son clic sur une ligne, un onglet de sa fiche, une action `navigate`) par une [entité de l'Explorateur](./explorer/model.md) qui le désigne, ou par l'entrée de menu d'une page qui l'indique dans **Écrans utilisés par la page** (voir [Une page livrée par une application](./build/menus/item-types.md#app-page)). La règle est celle de **Déployer → Intégrité** : un écran que le Studio dit n'être ouvert par rien est l'écran orphelin que signale l'Intégrité. La pastille d'intégrité, à côté, ouvre le contrôle complet.

### Modifier sur place \{#edit\}

Le panneau de droite dit ce qu'est la sélection, ce qu'elle utilise et ce qui l'utilise — et donne le moyen de la modifier :

| Sélection | Le panneau affiche | Boutons |
|---|---|---|
| Rien | Le nom de l'application, **À regarder** (ce qui est isolé, ou *Tous les écrans sont accessibles et toutes les requêtes servent.*) et les **Tableaux de bord** de l'application, marqués *hors du menu* quand aucune entrée ne les ouvre ; un tableau de bord ouvre l'éditeur des tableaux de bord. | — |
| Un **écran** | Sa clé `application.écran`, *Données qu'il utilise* — chacune marquée *lit*, *enregistre* ou *appelle* —, *Services qu'il appelle*, *Écrans dans sa fiche*. | **Concevoir**, **Ouvrir l'écran** |
| Une **requête** ou un **point d'accès** | Sa clé, *Utilisé par* (chaque écran avec *lit*, *enregistre* ou *appelle*), *Servi par le service*. | **Modifier la requête** / **Modifier le point d'accès** |
| Un **service** | Son identifiant et son nombre d'étapes, *Utilisé par*, *Exposé comme* (`POST /api/http/<connecteur>/<point d'accès>`). | **Concevoir le flux**, **Exécuter** |
| Une **entrée de menu** | Son identifiant et son type, *Ouvre*. | **Modifier le menu** |

Les éditeurs s'ouvrent **par-dessus la carte** et y reviennent ; la carte est alors relue et la sélection conservée :

| Bouton | Ouvre |
|---|---|
| **Concevoir** (ou un double-clic sur un écran) | Le [Concepteur d'écran](./build/screens/overview.md), en pleine fenêtre, sur cet écran : ses étapes *Ce qu'il est*, *Données*, *Grille*, *Fiche*, *Actions*, *Sortie* ; **Annuler** ramène à la carte. |
| **Modifier la requête** | L'éditeur de requête (*Modifier la requête*), sur cette requête. |
| **Modifier le point d'accès** | L'[éditeur de point d'accès](./build/api-endpoints.md). |
| **Concevoir le flux** (ou un double-clic sur un service) | Le [concepteur de service](./build/services.md) : ses étapes dessinées de haut en bas, de **Début** à **Réponse**, chacune avec ses contrôles en clair et dépliée d'un clic ; à droite, le libellé, la description, les étiquettes et les entrées du service. |
| **Exécuter** | Exécute le service tel qu'il est enregistré, avec les entrées saisies, et affiche sa réponse ; ses étapes s'exécutent réellement. |
| **Modifier le menu**, un tableau de bord | L'éditeur des menus, ouvert sur l'application affichée, ou celui des tableaux de bord, dans une fenêtre fermée par **Fermer**. |

**Ouvrir l'écran** quitte le Studio pour l'écran lui-même.

Un enregistrement refusé dans l'un de ces éditeurs le laisse ouvert au-dessus de la carte, avec la liste des points à corriger — voir [Un enregistrement refusé](./configuration/settings-ui.md#refused).

---

## Conseils & bonnes pratiques \{#tips\}

- Ouvrir le Studio **avant** de modifier une requête ou un service partagé : les éléments éclairés forment le plan de test.
- Traiter les éléments isolés avant une livraison — un écran que rien n'ouvre est soit une entrée de menu manquante, soit de la configuration morte.
- Pour découvrir une application, sélectionner ses entrées de menu une à une : la carte lui sert de documentation.
- Le Studio traite une application à la fois ; **Rechercher les usages**, dans chaque éditeur, parcourt toute l'installation.

---

## Voir aussi

- [L'espace de travail Liberty Next](./configuration/settings-ui.md) — le menu et l'application d'un enregistrement.
- [Services](./build/services.md), [Tests](./build/tests.md), [Points d'accès d'API](./build/api-endpoints.md).
