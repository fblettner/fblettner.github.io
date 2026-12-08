---
title: Vues du plan
description: "Les vues d'un plan de bascule de Liberty Next : Vue d'ensemble (chiffres, phases, équipes, ce qui demande attention, ce qui vient), Tâches (recherchées, filtrées par phase, équipe, application, entité et statut, modifiées à côté de la liste), Planning (barres, dépendances, jalons, maintenant, fin à tenir, chemin critique mis en évidence, Resserrer / Ajuster / Élargir), Ressources (les personnes du projet et qui est prévenu), et le runbook Excel téléchargé, rempli dans Excel puis réimporté."
keywords: [Liberty Next, plan de bascule, planning, Gantt, chemin critique, jalon, runbook, Excel, importer le runbook, bascule, tâches, vue d'ensemble, ressources, référent, contributeurs]
---

# Vues du plan

Un [plan de bascule](./overview.md) ouvert propose cinq vues, choisies dans les cartes sous son en-tête : **Vue d'ensemble**, **Tâches**, **Planning**, **Exécutions** et **Ressources**. La page mémorise la dernière vue utilisée. Cette page les décrit toutes sauf les exécutions — présentées dans [Répétitions et bascule](./runs.md) —, ainsi que le **runbook Excel**, téléchargé puis réimporté.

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

La liste regroupe les tâches par phase et par section. Ses colonnes : **#** (le code, avec une marque rouge quand la tâche est sur le chemin critique), **Tâche** — avec son application et son entité en étiquettes et son fichier sous l'intitulé —, **Équipe** avec le responsable, **Type**, **Minutes**, **Après (codes)** — une longue liste tient sur une ligne, ses premiers codes puis *+n*, la liste complète dans l'infobulle —, **Prévu** — l'heure de début dans la fenêtre, sinon l'échéance, en rouge en cas de retard — et **Statut**. Quand une tâche est ouverte à côté, la liste ne garde que le code, l'intitulé, les minutes et le statut.

Au-dessus :

- **Chercher une tâche…** porte sur les codes, les intitulés dans les deux langues, les équipes, les responsables et les commentaires ;
- **Toutes les phases**, **Toutes les équipes**, **Toutes les applications**, **Toutes les entités** et **Tous les statuts** filtrent la liste — les filtres d'application et d'entité apparaissent dès qu'une tâche en porte une, le filtre de statut propose aussi **Non faites** ;
- le nombre de tâches affichées ;
- **Ajouter une tâche** ouvre une tâche vide dans la phase filtrée, ou dans la première phase de la fenêtre.

### Modifier une tâche \{#task-panel\}

Un clic sur une ligne ouvre la tâche à côté de la liste, avec son code, sa phase et la mention *chemin critique* le cas échéant ; **Retirer**, **Annuler les changements**, **Enregistrer** et **Fermer** se trouvent dans l'en-tête du volet. Les champs décrits dans [Contenu d'une tâche](./overview.md#task-fields) sont regroupés :

| Groupe | Champs |
|---|---|
| **Tâche** | L'intitulé dans la langue de la session et, sous **En anglais** (ou **En français**), l'autre. |
| **Planification** | **Phase**, **Section** (une section de la phase, ou une nouvelle saisie), **Type**, **Minutes**, **Statut**, **Échéance** hors de la fenêtre, **Après (codes)** ; puis **Prévu** — la place de la tâche dans la fenêtre (`T+0:15 → T+1:15` et les heures) — et **Commencée** / **Terminée** quand la tâche les a. |
| **Personnes** | **Équipe**, **Responsable**, **Référent** et **Contributeurs** — une étiquette par personne, **Ajouter un contributeur…** pour en ajouter un. Les personnes se choisissent parmi les [ressources](#resources) du plan, chacune avec la façon dont elle est prévenue (une pastille de couleur, son organisation et son rôle) ; un plan encore sans ressources propose les utilisateurs de Liberty. |
| **Contexte** | **Application** et **Entité** (choisies parmi les valeurs du plan ou saisies), **Fichier** — un lien s'affiche dessous. |
| **Commentaires** | **Commentaires, preuves**. |

**Enregistrer** demande un intitulé dans au moins une langue. Sur un plan qui a des ressources, un nom saisi qui n'en est pas encore une le devient à l'enregistrement. Un code de **Après (codes)** absent du plan est refusé. **Retirer** demande une confirmation ; les tâches qui attendaient la tâche retirée attendent alors ce qu'elle attendait, et la chaîne reste continue. Une tâche aux modifications non enregistrées demande confirmation avant la fermeture de son onglet.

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

## Ressources \{#resources\}

*Les personnes du projet, qui est prévenu.* La vue **Ressources** recense les personnes du projet — celles de l'intégrateur, du métier, d'un fournisseur, avec ou sans compte Liberty — et la façon dont chacune est prévenue quand une de ses tâches peut commencer.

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
  <text x="262" y="66.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Trouver une personne…</text>
  <rect x="428" y="52" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="438" y="66.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Toutes les organisations  ▾</text>
  <text x="568" y="67" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">4</text>
  <rect x="252" y="82" width="121" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="312.5" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Ajouter une ressource</text>
  <rect x="379" y="82" width="221" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="489.5" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Reprendre les noms des tâches (2 nouveaux)</text>
  <rect x="240" y="118" width="420" height="24" fill="rgba(255,255,255,0.03)"/>
  <text x="252" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="352" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UTILISATEUR LIBERTY</text>
  <text x="470" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TÂCHES</text>
  <text x="540" y="134" fill="#cbd5e1" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRÉVENU</text>
  <text x="252" y="162" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Jane Smith</text>
  <rect x="352" y="151" width="44" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="374.0" y="162.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="470" y="162" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">6 · 2 · 1</text>
  <circle cx="544" cy="159" r="4" fill="#4ade80"/>
  <text x="552" y="162" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Liberty + e-mail</text>
  <rect x="241" y="178" width="418" height="30" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="252" y="196" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Marc Jones</text>
  <text x="352" y="196" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">non lié</text>
  <text x="470" y="196" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">3 · 0 · 2</text>
  <circle cx="544" cy="193" r="4" fill="#fb923c"/>
  <text x="552" y="196" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">e-mail seul</text>
  <text x="252" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Paul Martin</text>
  <text x="352" y="230" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">non lié</text>
  <text x="470" y="230" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">0 · 4 · 0</text>
  <circle cx="544" cy="227" r="4" fill="#64748b"/>
  <text x="552" y="230" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">non prévenu</text>
  <text x="252" y="264" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Anna Lee</text>
  <rect x="352" y="253" width="35" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="369.5" y="264.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ALEE</text>
  <text x="470" y="264" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">2 · 0 · 3</text>
  <circle cx="544" cy="261" r="4" fill="#4ade80"/>
  <text x="552" y="264" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Liberty + e-mail</text>
  <rect x="672" y="40" width="288" height="380" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="684" y="60" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Marc Jones</text>
  <rect x="684" y="68" width="40" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="704.0" y="80.5" fill="#94a3b8" fontSize="7.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="728" y="68" width="104" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="780.0" y="80.5" fill="#94a3b8" fontSize="7.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler les changements</text>
  <rect x="836" y="68" width="56" height="18" rx="5" fill="url(#cor-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="864.0" y="80.5" fill="#e2e8f0" fontSize="7.2" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="896" y="68" width="36" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="914.0" y="80.5" fill="#94a3b8" fontSize="7.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Fermer</text>
  <rect x="684" y="96" width="264" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="694" cy="108" r="3.5" fill="#c084fc"/>
  <text x="702" y="111" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Personne</text>
  <text x="694" y="126" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <rect x="694" y="130" width="244" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="142.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Marc Jones</text>
  <text x="694" y="160" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ORGANISATION</text>
  <rect x="694" y="164" width="116" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="176.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="822" y="160" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÔLE</text>
  <rect x="822" y="164" width="116" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="832" y="176.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">DBA</text>
  <text x="694" y="194" fill="#64748b" fontSize="6.8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <rect x="694" y="198" width="244" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="210.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">m.jones@acme.example</text>
  <rect x="684" y="232" width="264" height="86" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="694" cy="244" r="3.5" fill="#4a9eff"/>
  <text x="702" y="247" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Utilisateur Liberty</text>
  <rect x="694" y="254" width="244" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="266.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">non lié  ▾</text>
  <text x="694" y="288" fill="#cbd5e1" fontSize="7.3" fontFamily="system-ui, sans-serif">Même personne dans Liberty : Marc Jones (MJONES)</text>
  <rect x="906" y="277" width="34" height="16" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="923.0" y="288.5" fill="#94a3b8" fontSize="7.8" textAnchor="middle" fontFamily="system-ui, sans-serif">Lier</text>
  <circle cx="698" cy="305" r="4" fill="#fb923c"/>
  <text x="706" y="308" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">Prévenu par e-mail à m.jones@acme.example</text>
  <rect x="684" y="326" width="264" height="80" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="694" cy="338" r="3.5" fill="#4ade80"/>
  <text x="702" y="341" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches</text>
  <rect x="694" y="352" width="46" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="717.0" y="364.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">2.1.06</text>
  <text x="746" y="364.5" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Sauvegarde des bases</text>
  <rect x="874" y="353" width="68" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="908.0" y="364.2" fill="#94a3b8" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">responsable</text>
  <rect x="694" y="376" width="46" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="717.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="ui-monospace, monospace">2.1.07</text>
  <text x="746" y="388.5" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Instantané des bases</text>
  <rect x="874" y="377" width="68" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="908.0" y="388.2" fill="#94a3b8" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">contributeur</text>
  <rect x="20" y="94" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="109" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Reprendre les noms</text>
  <text x="30" y="122" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ressource par nom des tâches</text>
  <line x1="200" y1="111.0" x2="419" y2="105" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Prévenu</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty + e-mail · e-mail seul · non</text>
  <line x1="200" y1="217.0" x2="538" y2="227" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">responsable · référent · contributeur</text>
  <line x1="200" y1="347.0" x2="466" y2="263" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Renommer</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans toutes les tâches du plan</text>
  <line x1="1000" y1="127.0" x2="938" y2="139" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="1000" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Même personne dans Liberty</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liée en un clic</text>
  <line x1="1000" y1="279.0" x2="940" y2="285" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses tâches</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un code ouvre la tâche</text>
  <line x1="1000" y1="337.0" x2="760" y2="337" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cor-arrow)"/>
</svg>

| Colonne | Contenu |
|---|---|
| **Nom** | Le nom de la personne — unique dans le plan, sans tenir compte des majuscules. |
| **Organisation · rôle** | Sa provenance et sa fonction. |
| **E-mail** | Son adresse personnelle. |
| **Utilisateur Liberty** | Le compte qui lui correspond, ou *non lié*. |
| **Tâches** | Le nombre de tâches qui la citent comme responsable · référent · contributeur. |
| **Prévenu** | *Liberty + e-mail* — liée à un utilisateur, ou son nom est un identifiant : la boîte de réception et un mail —, *e-mail seul* — une adresse et pas d'utilisateur —, ou *non prévenu*. |

**Trouver une personne…** cherche dans la liste, **Toutes les organisations** la filtre. **Reprendre les noms des tâches (n nouveaux)** crée une ressource pour chaque nom porté par les tâches comme responsable, référent ou contributeur qui n'en est pas encore une, chacune liée à l'utilisateur Liberty correspondant — par identifiant, nom affiché ou e-mail ; la page indique combien ont été créées et liées.

Un clic sur une personne l'ouvre à côté de la liste, en trois groupes :

- **Personne** — **Nom**, **Organisation**, **Rôle**, **E-mail**, **Téléphone**. Renommer une personne la renomme dans toutes les tâches du plan ; la page indique dans combien.
- **Utilisateur Liberty** — le compte choisi, ou *non lié*. Une personne non liée affiche l'utilisateur de même e-mail ou de même nom (*Même personne dans Liberty : …*), à lier par **Lier**. Dessous, la façon dont la personne est prévenue, en clair.
- **Tâches** — les tâches qui la citent, chacune avec son rôle (responsable, référent, contributeur) ; un code ouvre la tâche dans la vue **Tâches**.

**Ajouter une ressource** ouvre une personne vide. **Retirer** demande confirmation ; quand des tâches citent la personne, le message en donne le nombre, et leurs textes restent tels quels.

---

## Runbook Excel \{#excel\}

**Runbook Excel**, dans l'en-tête du plan, télécharge `<nom du plan>.runbook.xlsx`, rédigé dans la langue de la session avec les heures dans le fuseau du navigateur — pour qui suit la bascule dans Excel.

| Feuille | Contenu |
|---|---|
| **Runbook** | Chaque tâche sous sa phase et sa section — lignes de titre, regroupées : les boutons **1 2 3** d'Excel replient le plan sur ses phases ou ses sections —, avec son code (en rouge sur le chemin critique), sa nature, son équipe, son responsable, ses contributeurs, son référent, son application, son entité, ce qu'elle attend, sa durée, son début et sa fin prévus — des dates à partir de T0, ou `T0+h:mm` tant que T0 n'est pas fixé ; une tâche avant ou après la fenêtre affiche son échéance —, son **Statut** choisi dans une liste, **Commencée** et **Terminée** à saisir, **A pris** (une formule, en rouge au-delà du prévu), ses commentaires et son fichier sous forme de lien. L'en-tête et les premières colonnes restent visibles, chaque colonne a un filtre, les lignes faites, en cours et en échec sont colorées ; l'impression se fait en A3 paysage, sur une page de large. |
| **Synthèse** | Les faits du plan — T0, la fin, la fenêtre, la marge, les tâches critiques, les notes — et son avancement par phase, par équipe et par responsable : des formules sur le Runbook, si bien que ce qui y est saisi compte aussitôt. |
| **Ressources** | Les personnes du plan : organisation, rôle, e-mail, téléphone, utilisateur Liberty, et les tâches dont elles sont responsables, référentes ou contributrices. |

Une feuille **Listes** masquée contient les statuts et l'identité du classeur : elle doit être conservée, l'import la lit.

### Importer le runbook \{#runbook-import\}

**Importer le runbook**, dans l'en-tête du plan, reprend le runbook une fois rempli dans Excel. Le classeur est d'abord lu et la fenêtre montre ce qu'il changerait — tâche par tâche, chaque champ *avant → après* — avec le nombre de tâches lues ; rien n'est écrit avant **Appliquer**, qui écrit tout en une seule fois.

| Règle | Détail |
|---|---|
| **Repris** | Statut (choisi dans la liste), **Commencée**, **Terminée**, durée, responsable, contributeurs, référent, application, entité, commentaires. Une cellule vide efface la valeur ; une colonne retirée du classeur ne change rien. |
| **Non repris** | Le code, l'intitulé, la phase et la section, la nature, ce que la tâche attend, les dates prévues, le chemin critique, **A pris** et le fichier. |
| **Rapprochement** | Les tâches par leur code. Celles du plan absentes du classeur restent telles quelles ; une ligne sans code est ignorée et comptée ; un code absent du plan est cité et laissé de côté. |
| **Heures** | Lues dans le fuseau horaire du runbook. Une durée peut être au format `[h]:mm`, une fraction de jour, ou saisie — `1:30`, `1 h 30`, des minutes. |

Un statut hors de la liste, une date ou une durée illisible, une tâche présente deux fois : l'import est refusé, chaque cellule étant désignée par sa ligne (*Ligne 12 (2.1.03) : « … » n'est pas un statut de la liste*), jusqu'à correction du classeur. Un en-tête reformulé ou une colonne insérée ne fait perdre aucune colonne. Un fichier qui n'est pas un runbook, ou le runbook d'une autre application, est refusé ; un runbook téléchargé depuis un autre plan de l'application est rapproché par code et appliqué seulement une fois **L'appliquer quand même à ce plan** coché. Le classeur est lu jusqu'à 10 Mo.

---

## Accès

Les vues, les ressources, le téléchargement du runbook et l'export demandent `cutover:<app>` ; modifier une tâche ou une ressource, importer le runbook et importer un plan demandent `cutover:<app>:change` — voir [Accès](./overview.md#access).

---

## Voir aussi

- [Plans de bascule](./overview.md) — ce qu'est un plan, les modèles, la fenêtre depuis T0.
- [Répétitions et bascule](./runs.md) — la vue **Exécutions**.
