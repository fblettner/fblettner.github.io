---
title: Vues du plan
description: "Les quatre vues d'un plan de bascule de Liberty Next : Vue d'ensemble (chiffres, phases, équipes, ce qui demande attention, ce qui vient), Tâches (recherchées, filtrées, modifiées à côté de la liste), Planning (barres, dépendances, jalons, maintenant, fin à tenir, chemin critique mis en évidence, Resserrer / Ajuster / Élargir) et le runbook Excel."
keywords: [Liberty Next, plan de bascule, planning, Gantt, chemin critique, jalon, runbook, Excel, bascule, tâches, vue d'ensemble]
---

# Vues du plan

Un [plan de bascule](./overview.md) ouvert propose quatre vues, choisies dans les cartes sous son en-tête : **Vue d'ensemble**, **Tâches**, **Planning** et **Exécutions**. La page mémorise la dernière vue utilisée. Cette page décrit les trois premières et le **runbook Excel** ; les exécutions sont décrites dans [Répétitions et bascule](./runs.md).

---

## Vue d'ensemble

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
  <text x="667" y="50" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Mettre en évidence le chemin critique</text>
  <rect x="840" y="36" width="120" height="22" rx="5" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="854" y="51" fill="#94a3b8" fontSize="12" textAnchor="middle" fontFamily="system-ui, sans-serif">−</text>
  <text x="900" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⤢ Ajuster</text>
  <text x="946" y="51" fill="#94a3b8" fontSize="12" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <line x1="868" y1="40" x2="868" y2="54" stroke="#334155"/><line x1="932" y1="40" x2="932" y2="54" stroke="#334155"/>
  <rect x="240" y="68" width="720" height="396" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="616.0" y="104" width="294.0" height="360" fill="rgba(255,255,255,0.025)"/>
  <rect x="868.0" y="104" width="28.0" height="360" fill="rgba(255,69,58,0.12)"/>
  <line x1="490.0" y1="74" x2="490.0" y2="464" stroke="#475569" strokeWidth="1"/>
  <text x="494.0" y="83" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">12 déc.</text>
  <text x="494.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">21:00</text>
  <line x1="574.0" y1="74" x2="574.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="578.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">23:00</text>
  <line x1="616.0" y1="74" x2="616.0" y2="464" stroke="#475569" strokeWidth="1"/>
  <text x="620.0" y="83" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">13 déc.</text>
  <text x="620.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">00:00</text>
  <line x1="658.0" y1="74" x2="658.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="662.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">01:00</text>
  <line x1="742.0" y1="74" x2="742.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="746.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">03:00</text>
  <line x1="826.0" y1="74" x2="826.0" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="830.0" y="95" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">05:00</text>
  <line x1="549.5" y1="98" x2="549.5" y2="464" stroke="#f87171" strokeWidth="1.6" strokeDasharray="4 3"/>
  <text x="549.5" y="102" fill="#f87171" fontSize="7" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">MAINTENANT</text>
  <line x1="868.0" y1="98" x2="868.0" y2="464" stroke="#f87171" strokeWidth="1.8"/>
  <text x="865.0" y="102" fill="#f87171" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">DOIT FINIR · 13 DÉC., 06:00</text>
  <line x1="240" y1="104" x2="960" y2="104" stroke="#1f2937" strokeWidth="1"/>
  <line x1="490" y1="68" x2="490" y2="464" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="119.5" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.1em" fontFamily="system-ui, sans-serif">GEL</text>
  <text x="480" y="119.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">2/5</text>
  <path d="M490.0,113.0 H598.5 V122.0 L593.5,118.0 H495.0 L490.0,122.0 Z" fill="#e2e8f0"/>
  <line x1="240" y1="128" x2="960" y2="128" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="143.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.01</text>
  <text x="306" y="143.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Bandeau aux utilisateurs</text>
  <text x="456" y="143.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 15</text>
  <circle cx="474" cy="140.0" r="8" fill="#4a9eff"/>
  <text x="474" y="143.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="490.0" y="134.0" width="10.5" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <rect x="490.0" y="134.0" width="10.5" height="12" rx="4" fill="#4ade80"/>
  <line x1="240" y1="152" x2="960" y2="152" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="167.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.02</text>
  <text x="306" y="167.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Attendre la fin de la cha…</text>
  <text x="456" y="167.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="164.0" r="8" fill="#fb923c"/>
  <text x="474" y="167.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">OP</text>
  <rect x="500.5" y="158.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <rect x="500.5" y="158.0" width="42.0" height="12" rx="4" fill="#4ade80"/>
  <line x1="240" y1="176" x2="960" y2="176" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="191.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.03</text>
  <text x="306" y="191.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Arrêter les serveurs</text>
  <text x="456" y="191.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 20</text>
  <circle cx="474" cy="188.0" r="8" fill="#4ade80"/>
  <text x="474" y="191.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JS</text>
  <rect x="542.5" y="182.0" width="14.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <rect x="542.5" y="182.0" width="7.0" height="12" rx="4" fill="#a78bfa"/>
  <line x1="240" y1="200" x2="960" y2="200" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="215.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.04</text>
  <text x="306" y="215.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Sauvegarde des bases</text>
  <text x="456" y="215.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="212.0" r="8" fill="#c084fc"/>
  <text x="474" y="215.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">DB</text>
  <rect x="556.5" y="206.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="224" x2="960" y2="224" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="239.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">2.1.05</text>
  <text x="306" y="239.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Instantané des bases (ret…</text>
  <text x="456" y="239.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 30</text>
  <circle cx="474" cy="236.0" r="8" fill="#c084fc"/>
  <text x="474" y="239.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">DB</text>
  <rect x="556.5" y="230.0" width="21.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="248" x2="960" y2="248" stroke="#151d2e" strokeWidth="1"/>
  <text x="252" y="263.5" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.1em" fontFamily="system-ui, sans-serif">SERVEURS</text>
  <text x="480" y="263.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">0/2</text>
  <path d="M598.5,257.0 H703.5 V266.0 L698.5,262.0 H603.5 L598.5,266.0 Z" fill="#e2e8f0"/>
  <line x1="240" y1="272" x2="960" y2="272" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="287.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.1.01</text>
  <text x="306" y="287.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Mettre à jour les tables …</text>
  <text x="456" y="287.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="284.0" r="8" fill="#f87171"/>
  <text x="474" y="287.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">MJ</text>
  <rect x="598.5" y="278.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="296" x2="960" y2="296" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="311.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.1.02</text>
  <text x="306" y="311.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Installer la version sur …</text>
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
  <text x="306" y="359.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Construire et déployer le…</text>
  <text x="456" y="359.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">3 h 15</text>
  <circle cx="474" cy="356.0" r="8" fill="#f87171"/>
  <text x="474" y="359.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">MJ</text>
  <rect x="703.5" y="350.0" width="136.5" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="368" x2="960" y2="368" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="383.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">3.2.02</text>
  <text x="306" y="383.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Démarrer les serveurs</text>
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
  <text x="306" y="431.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Test rapide des processus…</text>
  <text x="456" y="431.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 h 00</text>
  <circle cx="474" cy="428.0" r="8" fill="#facc15"/>
  <text x="474" y="431.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BU</text>
  <rect x="854.0" y="422.0" width="42.0" height="12" rx="4" fill="rgba(167,139,250,0.28)"/>
  <line x1="240" y1="440" x2="960" y2="440" stroke="#151d2e" strokeWidth="1"/>
  <text x="264" y="455.5" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">4.1.02</text>
  <text x="306" y="455.5" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Go / no-go : ouvrir aux u…</text>
  <text x="456" y="455.5" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 h 00</text>
  <circle cx="474" cy="452.0" r="8" fill="#22d3ee"/>
  <text x="474" y="455.0" fill="#0f172a" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PR</text>
  <rect x="890.0" y="446.0" width="12" height="12" rx="2" fill="#f87171" transform="rotate(45 896.0 452.0)"/>
  <text x="908.0" y="455.5" fill="#f87171" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">13 déc., 06:40</text>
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
  <text x="265" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Faite</text>
  <rect x="298.04" y="479" width="20" height="8" rx="2" fill="#a78bfa"/>
  <text x="323.04" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">En cours</text>
  <rect x="375.12" y="479" width="20" height="8" rx="2" fill="rgba(167,139,250,0.28)"/>
  <text x="400.12" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Reste à faire</text>
  <rect x="476.0" y="479" width="20" height="8" rx="2" fill="#fb923c"/>
  <text x="501.0" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">À revoir</text>
  <rect x="553.08" y="479" width="20" height="8" rx="2" fill="#f87171"/>
  <text x="578.08" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">En échec</text>
  <path d="M629.88,483 H645.88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-dep)"/>
  <text x="651.88" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Attend</text>
  <rect x="694.44" y="480" width="20" height="5" fill="#e2e8f0"/>
  <text x="719.44" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Section</text>
  <rect x="768.76" y="478" width="8" height="8" rx="1" fill="#f87171" transform="rotate(45 772.76 482)"/>
  <text x="782.76" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Jalon</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chemin critique</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le reste estompé</text>
  <line x1="200" y1="47.0" x2="648" y2="46" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Section</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son étendue, faites / tâches</text>
  <line x1="200" y1="107.0" x2="252" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ligne de tâche</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">code · durée · initiales</text>
  <line x1="200" y1="187.0" x2="264" y2="164" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="20" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Légende</text>
  <text x="30" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">couleurs des barres</text>
  <line x1="200" y1="437.0" x2="240" y2="482" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Resserrer / Ajuster / Élargir</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'échelle, mémorisée</text>
  <line x1="1000" y1="57.0" x2="960" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Maintenant</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">trait pointillé</text>
  <line x1="1000" y1="137.0" x2="551.5" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La fin à tenir</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qui la dépasse grisé</text>
  <line x1="1000" y1="217.0" x2="876.0" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une barre ouvre sa tâche</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans la vue Tâches</text>
  <line x1="1000" y1="307.0" x2="770.0" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="390" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="405" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Jalon</text>
  <text x="1010" y="418" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tâche de 0 min, son moment</text>
  <line x1="1000" y1="407.0" x2="904.0" y2="452" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
  <rect x="1000" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Attend</text>
  <text x="1010" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">flèches à angle droit</text>
  <line x1="1000" y1="487.0" x2="858.0" y2="408" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cog-arrow)"/>
</svg>

---

## Vue d'ensemble du plan \{#overview\}

*Où en est le plan, ce qui demande attention.*

### Les chiffres

| Chiffre | Signification |
|---|---|
| **tâches faites** | Faites ou sautées, sur l'ensemble des tâches du plan. |
| **à revoir ou en échec** | Tâches *À revoir* ou *En échec* — en orange dès qu'il y en a une. |
| **en retard** | Tâches non faites dont l'échéance, ou la fin prévue dans la fenêtre, est dépassée — en rouge dès qu'il y en a une. |
| **la fenêtre prend** | La longueur de la fenêtre calculée à partir des tâches. |
| **la fenêtre permet** | Le temps entre T0 et **Doit finir avant** — affiché quand les deux sont renseignés. |
| **marge** / **au-delà de la fenêtre** | Le temps restant, en vert, ou le dépassement de la fin, en rouge. |
| **sur le chemin critique** | Le nombre de tâches qui fixent la fin de la fenêtre. |

Les durées s'écrivent `2 h 05`, puis en jours à partir de deux jours (`3,5 j`) ; dans la fenêtre, les moments s'écrivent `T+5:30` depuis T0.

### Phases et équipes

**Phases** donne une ligne par phase : son moment (avant la bascule, dans la fenêtre, après), **Quand** — de la première à la dernière échéance, ou `T+…` depuis T0 pour une phase de la fenêtre —, ses tâches, celles qui sont faites, celles à revoir ou en échec, et une barre d'avancement.

**Équipes** donne les mêmes chiffres par équipe, plus le **Temps dans la fenêtre** : la somme des durées des tâches de l'équipe dans la fenêtre — qui est mobilisé pendant la nuit.

### Demande attention, à venir

**Demande attention** recense les tâches à revoir, en échec ou en retard (douze au plus) ; **À venir**, les dix prochaines tâches non faites, dans l'ordre de leur échéance ou de leur début prévu. Un clic sur une ligne ouvre la tâche dans la vue **Tâches**.

---

## Tâches \{#tasks\}

*Chaque tâche, filtrée, modifiée à côté.*

### La liste

La liste regroupe les tâches par phase et par section. Ses colonnes : **#** (le code, avec une marque rouge quand la tâche est sur le chemin critique), **Tâche**, **Équipe** avec le responsable, **Type**, **Minutes**, **Après (codes)**, **Prévu** — l'heure de début dans la fenêtre, sinon l'échéance, en rouge en cas de retard — et **Statut**.

Au-dessus :

- **Chercher une tâche…** porte sur les codes, les intitulés dans les deux langues, les équipes, les responsables et les commentaires ;
- **Toutes les phases**, **Toutes les équipes** et **Tous les statuts** filtrent la liste — le filtre de statut propose aussi **Non faites** ;
- le nombre de tâches affichées ;
- **Ajouter une tâche** ouvre une tâche vide dans la phase filtrée, ou dans la première phase de la fenêtre.

### Modifier une tâche \{#task-panel\}

Un clic sur une ligne ouvre la tâche à côté de la liste, avec son code, sa phase et la mention *chemin critique* le cas échéant. Les champs sont ceux décrits dans [Contenu d'une tâche](./overview.md#task-fields) : l'intitulé dans la langue de la session et, sous **En anglais** (ou **En français**), l'autre ; **Phase**, **Section** (une section de la phase, ou une nouvelle saisie), **Statut**, **Type**, **Équipe**, **Responsable**, **Minutes**, puis **Après (codes)** pour une tâche de la fenêtre ou **Échéance** pour les autres. En dessous, **Prévu** situe la tâche dans la fenêtre (`T+0:15 → T+1:15` et les heures), et **Commencée** / **Terminée** s'affichent quand la tâche les a.

**Enregistrer** demande un intitulé dans au moins une langue. Un code de **Après (codes)** absent du plan est refusé. **Retirer** demande une confirmation ; les tâches qui attendaient la tâche retirée attendent alors ce qu'elle attendait, et la chaîne reste continue.

---

## Planning \{#timeline\}

*La fenêtre depuis T0, son chemin critique.* Le planning place les tâches de la fenêtre là où le plan les situe ; les tâches avant et après la fenêtre sont dans la vue **Tâches**.

### Lignes et barres

- **Une section** est un titre — son nom, le nombre de ses tâches faites sur son total — avec son étendue dessinée en barre à crochets.
- **Une tâche** occupe une ligne : son code, son intitulé, sa durée et les **initiales** de son responsable — ou de son équipe à défaut — sur une couleur qui lui est propre.
- **Sa barre** va du début à la fin prévus, colorée selon l'avancement : entière quand elle est faite, jusqu'à *maintenant* quand elle est en cours, le *reste à faire* au-delà. Une tâche *À revoir* ou en *Échec* prend la couleur correspondante ; une tâche sautée est estompée.
- **Un jalon** — une tâche de 0 minute, un go / no-go par exemple — est un losange, avec son moment à côté.
- **Les liens** vers ce qu'une tâche attend sont des flèches à angle droit, de la fin d'une barre au début de la suivante.

Le survol d'une barre affiche la tâche : code et intitulé, début et fin en `T+` avec la durée, les heures, l'équipe et le responsable, ce qu'elle attend, son statut et sa présence sur le chemin critique. **Un clic sur une barre ouvre la tâche** dans la vue **Tâches**.

### Le temps, maintenant et la fin

L'axe donne les heures dans le fuseau du navigateur, avec le jour à chaque changement de jour ; les jours alternent en bandes sous les lignes. **maintenant** est un trait rouge pointillé tant qu'il tombe dans la fenêtre. Avec **Doit finir avant**, un trait marque **doit finir** et son heure — vert si le plan tient, rouge sinon — et ce qui le dépasse est grisé. Une légende sous le planning reprend les couleurs, le lien, la barre de section et le jalon.

### Chemin critique et échelle

**Mettre en évidence le chemin critique** estompe toutes les tâches, liens et sections qui n'en font pas partie. **Resserrer** (−), **Ajuster** et **Élargir** (+) changent l'échelle ; l'échelle choisie est mémorisée pour les plans suivants, et **Ajuster** affiche toute la fenêtre dans la largeur de l'écran. À la première ouverture, le planning est assez large pour qu'une tâche de 15 minutes reste lisible.

Tant qu'aucune tâche n'est dans la fenêtre, la vue l'indique. Les tâches exclues parce qu'elles s'attendent mutuellement sont citées dans le bandeau du plan.

---

## Runbook Excel \{#excel\}

**Runbook Excel**, dans l'en-tête du plan, télécharge `cutover-<plan>.xlsx` : une feuille, une ligne par tâche, dans la langue de la session — **#**, **Phase**, **Section**, **Tâche**, **Équipe**, **Responsable**, **Type**, **Minutes**, **Après (codes)**, **Prévu** (les heures quand T0 est renseigné, sinon `T+…`), **Échéance**, **Statut**, **Commencée**, **Terminée** et **Commentaires, preuves**. C'est le document à imprimer ou à diffuser aux équipes avant la bascule.

---

## Accès

Les vues et le runbook demandent `cutover:<app>` ; modifier une tâche demande `cutover:<app>:change` — voir [Accès](./overview.md#access).

---

## Voir aussi

- [Plans de bascule](./overview.md) — ce qu'est un plan, les modèles, la fenêtre depuis T0.
- [Répétitions et bascule](./runs.md) — la vue **Exécutions**.
