---
title: Interfaces
description: "Liberty Next → Construire → Interfaces, le petit ETL du framework : lire une source dans une base — une table et ses jointures, ou une requête libre —, transformer chaque colonne par une règle ou la reprendre telle quelle, puis l'écrire dans une table d'une autre base, en ajout, en remplacement, en fusion sur des clés ou en recréation ; aperçu sans écriture, exécution immédiate ou planifiée dans une tâche Nomaflow."
keywords: [Liberty Next, interfaces, ETL, intégration de données, source, cible, correspondance, règles, jointures, jetons de schéma, "#SCHEMA#", JD Edwards, date JD Edwards, décimales implicites, fusion, ajout, remplacement, recréation, aperçu, Nomaflow, étape interface]
---

# Interfaces

Une **interface** fait passer des données d'une base à une autre. Elle lit une **source** — une table et ses jointures, ou une requête libre — dans un pool, **transforme** chaque colonne par une règle ou la reprend telle quelle, puis écrit les lignes dans une table **cible**, sur le même pool ou sur un autre. Elle se construit sur une seule page, sous la forme de son flux ; un aperçu la vérifie sans rien écrire, elle s'exécute depuis la page ou dans une tâche Nomaflow planifiée.

Accès : **Liberty Next → Construire → Interfaces**, réservé aux superutilisateurs.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 562" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ifc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ifc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ifc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ifc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="522" rx="14" fill="url(#ifc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Interfaces</text>
  <text x="748" y="48" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">modifications non enregistrées</text>
  <rect x="758" y="33" width="134" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="825.0" y="47.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle interface</text>
  <rect x="900" y="33" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="944.5" y="47.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↶ Abandonner</text>
  <rect x="997" y="33" width="83" height="22" rx="5" fill="url(#ifc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="47.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="68" width="200" height="460" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="90" fill="#64748b" fontSize="7.5" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CRM</text>
  <rect x="248" y="96" width="184" height="38" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="112" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Contacts du CRM</text>
  <text x="258" y="126" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">crm.CONTACTS → dwh.conta…</text>
  <text x="252" y="152" fill="#64748b" fontSize="7.5" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SALES</text>
  <rect x="248" y="158" width="184" height="38" rx="6" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="174" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Clients vers l'entrepôt</text>
  <text x="258" y="188" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">jde_prod.#SCHEMA.DTA#.F01…</text>
  <rect x="248" y="202" width="184" height="38" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="218" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Articles vers l'entrepôt</text>
  <text x="258" y="232" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">jde_prod.#SCHEMA.DTA#.F41…</text>
  <rect x="248" y="246" width="184" height="38" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="262" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Commandes ouvertes</text>
  <text x="258" y="276" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">jde_prod.query → dwh.op…</text>
  <rect x="456" y="68" width="624" height="460" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="88" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <rect x="470" y="94" width="125" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="480" y="108.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Clients vers l'entre…</text>
  <text x="605" y="88" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="605" y="94" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="615" y="108.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Clients du carnet…</text>
  <text x="715" y="88" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <rect x="715" y="94" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="725" y="108.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">sales ▾</text>
  <rect x="813" y="94" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="846.0" y="108.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◉ Aperçu</text>
  <rect x="887" y="94" width="133" height="22" rx="5" fill="url(#ifc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="953.5" y="108.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter maintenant</text>
  <rect x="1028" y="94" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1040.0" y="108.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="470" y="130" width="596" height="140" rx="10" fill="#0b1120" stroke="#1f2937" strokeWidth="1"/>
  <defs><pattern id="ifc-dots" width="16" height="16" patternUnits="userSpaceOnUse"><circle cx="8" cy="8" r="0.8" fill="#1f2937"/></pattern></defs>
  <rect x="470" y="130" width="596" height="140" rx="10" fill="url(#ifc-dots)"/>
  <rect x="486" y="144" width="170" height="52" rx="9" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="496" y="159" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="496" y="174" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">#SCHEMA.DTA#.F0101</text>
  <text x="496" y="187" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">jde_prod · t.ABAT1 IN ('C','V')</text>
  <rect x="486" y="204" width="170" height="52" rx="9" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="496" y="219" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIGNES TROUVÉES DES DEUX CÔTÉS</text>
  <text x="496" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">#SCHEMA.DTA#.F0116  j1</text>
  <text x="496" y="247" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">j1.ALAN8 = t.ABAN8</text>
  <line x1="662" y1="200" x2="690" y2="200" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="696" y="174" width="150" height="52" rx="9" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.60)" strokeWidth="1.6"/>
  <text x="706" y="189" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TRANSFORMATION</text>
  <text x="706" y="204" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">6 colonne(s)</text>
  <text x="706" y="217" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">5 avec une règle</text>
  <line x1="852" y1="200" x2="880" y2="200" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="886" y="174" width="160" height="52" rx="9" fill="#0a0e1a" stroke="rgba(50,215,75,0.55)" strokeWidth="1.1"/>
  <text x="896" y="189" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CIBLE</text>
  <text x="896" y="204" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">customers</text>
  <text x="896" y="217" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">dwh · Fusion sur des clés</text>
  <text x="470" y="292" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Chaque colonne cible, la colonne source qu'elle prend et ce qui lui est fait.</text>
  <rect x="470" y="302" width="596" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLONNE CIBLE</text>
  <text x="572" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLONNE SOURCE</text>
  <text x="672" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="784" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SES RÉGLAGES</text>
  <text x="910" y="317.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE (À LA CRÉATION)</text>
  <rect x="470" y="330" width="596" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">CUSTOMER_ID</text>
  <text x="572" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABAN8</text>
  <text x="672" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Telle quelle</text>
  <text x="784" y="344.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="344.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Nombre entier</text>
  <rect x="470" y="356" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">NAME</text>
  <text x="572" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABALPH</text>
  <text x="672" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Sans les espaces</text>
  <text x="784" y="370.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="370.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Texte</text>
  <rect x="470" y="382" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">KIND</text>
  <text x="572" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABAT1</text>
  <text x="672" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Valeurs transposées</text>
  <text x="784" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">C=client; V=fournisseur</text>
  <text x="910" y="396.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Texte</text>
  <rect x="470" y="408" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">CITY</text>
  <text x="572" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ALCTY1</text>
  <text x="672" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">En majuscules</text>
  <text x="784" y="422.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="422.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Texte</text>
  <rect x="470" y="434" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">UPDATED</text>
  <text x="572" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ABUPMJ</text>
  <text x="672" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Date JD Edwards</text>
  <text x="784" y="448.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="910" y="448.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Date</text>
  <rect x="470" y="460" width="596" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">ORIGIN</text>
  <text x="572" y="474.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="672" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Une valeur fixe</text>
  <text x="784" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">JDE</text>
  <text x="910" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Texte</text>
  <rect x="1008" y="359" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="370.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="1008" y="385" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="396.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="1008" y="411" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="422.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="1008" y="463" width="50" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1014" y="474.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">4000</text>
  <rect x="470" y="492" width="178" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="559.0" y="506.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Correspondance automatique</text>
  <rect x="656" y="492" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.5" y="506.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une colonne</text>
  <rect x="803" y="492" width="178" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="892.0" y="506.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↶ Revenir à une simple copie</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupées par application</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">source → cible de chacune</text>
  <line x1="200" y1="97.0" x2="250" y2="148" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="182" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="197" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Source et jointures</text>
  <text x="30" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une table, ou sa propre requête</text>
  <line x1="200" y1="199.0" x2="486" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="389" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="404" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une règle par colonne</text>
  <text x="30" y="417" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">espaces, valeurs, date JDE…</text>
  <line x1="200" y1="406.0" x2="662" y2="406" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="488" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="503" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Correspondance automatique</text>
  <text x="30" y="516" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">apparie les colonnes de même nom</text>
  <line x1="200" y1="505.0" x2="470" y2="503" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque interface vérifiée avant</text>
  <line x1="1120" y1="47.0" x2="1080" y2="44" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aperçu · Exécuter</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien d'écrit · tout ou rien</text>
  <line x1="1120" y1="113.0" x2="947" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cible et mode</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">quatre façons d'écrire</text>
  <line x1="1120" y1="217.0" x2="1046" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Type et taille</text>
  <text x="1130" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à la création de la table</text>
  <line x1="1120" y1="337.0" x2="1066" y2="314" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
</svg>

---

## La liste des interfaces \{#list\}

La colonne de gauche présente les interfaces par nom, chacune avec ce qu'elle lit et ce qu'elle écrit — `crm.CONTACTS → dwh.contacts` ; une source écrite sous forme de requête affiche `query` à la place de sa table. Dès qu'une interface désigne une **Application**, la liste est regroupée par application, celles qui n'en ont pas sous *Sans application*. Un clic ouvre l'interface à droite.

| Bouton | Effet |
|---|---|
| **Nouvelle interface** | Demande son nom — *ce qu'elle copie, et vers où* — et ajoute une interface qui lit et écrit le pool `default`, à compléter. Son identifiant est tiré du nom : minuscules, lettres, chiffres et `_`. |
| **Abandonner** | Revient aux interfaces telles qu'enregistrées. |
| **Enregistrer** | Enregistre toutes les interfaces. Une interface incomplète bloque l'enregistrement : elle est sélectionnée et la page indique *… n'est pas complète : voyez ce qui lui manque ci-dessous*. |
| 🗑 (à côté de **Exécuter maintenant**) | Supprime l'interface, après confirmation ; la suppression est enregistrée avec **Enregistrer**. Une interface exécutée par une tâche n'est pas supprimée : la page nomme les tâches — *… est exécutée par la tâche … : retirez d'abord cette étape, puis supprimez l'interface* —, et **Enregistrer** refuse sa suppression tant qu'une étape de tâche l'exécute. |

*modifications non enregistrées* s'affiche à côté des boutons tant qu'un changement reste à enregistrer ; quitter la page demande alors confirmation.

Au-dessus du flux, **Nom** et **Description** disent ce que l'interface copie, et vers où. **Application** la rattache à une application — choisie parmi les connecteurs et les applications que désignent les autres interfaces, ou saisie ; *Sans application* l'en détache. Une fois le nom renseigné, **Dans les autres langues** reçoit son nom dans chaque langue de l'installation ; laissé vide, c'est le nom ci-dessus qui s'affiche. **Aperçu** et **Exécuter maintenant** restent grisés tant qu'il manque quelque chose : un bandeau jaune sous le flux le précise — *Choisissez la base source*, *Nommez la table source, ou donnez la requête*, *Une jointure demande sa table, son nom court et sa condition*, *Choisissez la base et la table cibles*, *Une fusion nomme ses clés*, *Une ligne de correspondance nomme sa colonne cible*, *Une colonne cible est reprise deux fois*. En *Suppression et recréation*, une table cible propre à Liberty ou à une application est refusée dès l'aperçu et l'enregistrement, comme à l'exécution — voir [Les modes d'écriture](#modes).

---

## Le flux \{#flow\}

L'interface se lit de gauche à droite : **Source**, avec en dessous un cadre par table jointe → **Transformation** → **Cible**. Chaque cadre résume sa partie — la table, le pool et le filtre de la source ; le type, la table, le nom court et la condition d'une jointure ; le nombre de colonnes et de règles (ou *Une simple copie*) ; la table, le pool et le mode d'écriture de la cible. Un clic sur un cadre ouvre ses réglages sous le flux.

---

## La source \{#source\}

| Champ | Contenu |
|---|---|
| **Base (pool)** | Le pool lu. La liste reprend les pools de bases de données — ni les serveurs HTTP ni les annuaires —, chacun avec son type de base. |
| **Lire** | *Une table et ses jointures*, ou *Une requête SQL saisie*. |

### Une table et ses jointures \{#source-table\}

| Champ | Contenu |
|---|---|
| **Schéma**, **Table** | La table lue — voir [Choisir une table](#table-picker). Son nom court est `t`. |
| **Colonnes lues** | Vide : toutes les colonnes. Sinon les colonnes, séparées par des virgules, préfixées par le nom court de leur table et renommées avec `AS` au besoin : `t.ABAN8, t.ABALPH, j1.ALCTY1 AS CITY`. |
| **Lignes lues (une condition)** | Une condition `WHERE` : `t.ABAT1 IN ('C','V')`. |

**Joindre une table** ajoute une jointure et l'ouvre. Une jointure comporte :

| Champ | Contenu |
|---|---|
| **Schéma**, **Table** | La table jointe. |
| **Nom court** | Son nom dans les colonnes, la condition et les autres jointures — `j1`, `j2`… par défaut. |
| **Jointure** | *Lignes trouvées des deux côtés* (jointure interne) ou *Toutes les lignes de la première* (jointure externe gauche). |
| **Condition de jointure** | La condition : `j1.ALAN8 = t.ABAN8` ; plusieurs conditions s'écrivent avec `AND`. |

**Retirer la jointure** la supprime.

### Une requête SQL saisie \{#source-query\}

**La requête (un SELECT)** fournit les lignes : tout `SELECT` accepté par la base, pour une source qu'une table et ses jointures ne décrivent pas — une union, un agrégat, une sous-requête. Les noms de colonnes sont ceux que portent les lignes.

### Choisir une table \{#table-picker\}

Une table se choisit dans deux listes, les mêmes pour la source, une jointure et la cible :

- **Schéma** propose d'abord les schémas du pool — chaque `#SCHEMA.<CLÉ>#` défini par le pool, avec à côté le schéma qu'il désigne —, puis les autres schémas de la base. Un pool qui n'en définit aucun part de *Celui du compte* : le schéma de la connexion. Un pool qui en définit demande d'abord le schéma.
- **Table** présente les tables et les vues de ce schéma, triées, avec ce qu'un connecteur du pool en dit — son libellé et sa description, sous *Décrite par un connecteur*. Un nom peut toujours être saisi.

Choisi sous la forme `#SCHEMA.DTA#`, le schéma est celui que le pool désigne au moment de l'exécution : une interface sur JD Edwards lit le schéma de l'environnement visé par son pool, comme une requête, et la même interface sert en production comme en test. Les jetons sont reconnus dans les noms de tables, dans **Lignes lues** et dans la requête. Un jeton que le pool ne définit pas arrête l'exécution, avec son nom — voir [Jetons de schéma et de DB link](./connectors.md#schema-and-db-link-tokens).

Dès que la source est complète — sa base et sa table, ou sa requête —, ses colonnes sont lues, sans aucune ligne, et proposées dans la correspondance.

---

## La transformation \{#transform\}

**Sans correspondance, une simple copie.** Sans aucune ligne de correspondance, les colonnes communes à la source et à la cible sont copiées telles quelles ; le cadre indique *Une simple copie*.

**Avec une correspondance.** Chaque ligne désigne une colonne cible, la colonne source qu'elle prend et ce qui lui est appliqué :

| Colonne | Contenu |
|---|---|
| **Colonne cible** | Une colonne de la table cible, choisie dans la liste ou saisie — une table créée à la première exécution reprend les noms donnés ici. |
| **Colonne source** | Une colonne de la source, telle que la portent les lignes. Vide pour une règle qui n'en a pas besoin : *Une valeur fixe*, *Colonnes jointes*. |
| **Règle** | Le traitement appliqué à la valeur — voir [plus bas](#rules). |
| **Ses réglages** | Les champs que demande la règle. |
| **Type (à la création)** | Le type de la colonne quand l'interface crée la table cible : *Texte* (par défaut), *Nombre entier*, *Grand nombre entier*, *Nombre décimal*, *Date*, *Date et heure*, *Oui / non*. Une colonne texte comporte une seconde case, *Sa taille à la création de la table (texte)* : 4000 caractères si elle reste vide. Une table existante garde ses propres types. |

Sous les lignes : **Correspondance automatique**, **Ajouter une colonne** et **Revenir à une simple copie**, qui retire toutes les lignes.

### Correspondance automatique \{#auto-map\}

**Correspondance automatique** écrit une ligne par colonne de la table cible, dans l'ordre de la table, et lui associe la colonne source de même nom, sans tenir compte de la casse. Une ligne déjà présente est conservée telle quelle — sa source complétée si elle n'en avait pas —, et les lignes qui désignent une autre colonne restent à la suite. Tant que la table cible n'existe pas, elle ajoute plutôt une ligne par colonne source. Le bouton devient actif dès que les colonnes de la source ou de la cible sont connues.

### Les règles \{#rules\}

| Règle | Ses réglages | Résultat |
|---|---|---|
| *Telle quelle* | — | La valeur lue, inchangée. |
| *Sans les espaces* | — | Le texte sans les espaces de début et de fin. |
| *En majuscules*, *En minuscules* | — | Le texte en majuscules ou en minuscules. |
| *Une valeur fixe* | valeur | La même valeur sur chaque ligne, quelle que soit la source. |
| *Une valeur si vide* | valeur | La valeur lue, ou celle-ci quand elle est vide ou blanche. |
| *Colonnes jointes* | colonnes, séparées par des virgules ; séparateur | Les valeurs de ces colonnes source, chacune sans ses espaces, mises bout à bout avec le séparateur : `ABALPH, ALCTY1` avec ` - `. |
| *Une partie du texte* | à partir du caractère (1…) ; longueur | Le texte à partir de ce caractère — `1` pour le premier —, sur cette longueur (vide : jusqu'à la fin). |
| *Remplacer un texte* | texte remplacé ; remplacé par | Chaque occurrence remplacée. |
| *Valeurs transposées* | `C=client; V=fournisseur` ; sinon | La valeur lue, sans ses espaces, recherchée dans la liste ; absente : la valeur *sinon*, ou la valeur telle quelle si *sinon* est vide. |
| *Date JD Edwards* | — | Une date julienne JD Edwards (`CYYDDD` : `126032` → 01/02/2026) convertie en date ; `0` ou vide donne une date vide. |
| *Décimales implicites / divisée* | décimales (JD Edwards) ; ou divisée par | Un montant stocké sans sa virgule : `12345` avec `2` décimales → `123,45`. Sans décimales, la valeur divisée par le nombre indiqué. |
| *Un nombre lu d'un texte* | séparateur décimal (`.`, `,` ou `auto`) | Un nombre écrit en texte. `.` ou `,` désigne le séparateur décimal, l'autre caractère servant de séparateur de milliers ; `auto` (par défaut) retient le dernier des deux quand les deux sont présents. |
| *Une date lue d'un texte* | format (`%d/%m/%Y`) | Une date écrite en texte, dans ce format — `%Y-%m-%d` par défaut ; un format avec heures, minutes ou secondes donne une date et heure. |

### Écriture des valeurs \{#values\}

Chaque valeur est écrite sous la forme qu'accepte sa colonne. Un texte destiné à une colonne texte est conservé exactement tel que lu — espaces de tête compris, comme dans les codes cadrés à droite de JD Edwards ; toute autre valeur est convertie dans le type de la colonne : un nombre destiné à une colonne texte est écrit sous forme de texte, un texte destiné à une colonne numérique sous forme de nombre. Une valeur impossible à convertir arrête l'exécution, avec la ligne source et la colonne en cause — *rien n'a été écrit*.

---

## La cible \{#target\}

| Champ | Contenu |
|---|---|
| **Base (pool)** | Le pool écrit. |
| **Schéma**, **Table** | La table écrite — voir [Choisir une table](#table-picker). **Nouvelle…** nomme une table absente de la base (lettres, chiffres et `_`, en commençant par une lettre ; le nom de la table source est proposé) : elle est créée à la première exécution. |
| **Mode d'écriture** | La façon d'écrire les lignes — voir [plus bas](#modes). |
| **Clés (fusion)** | Les colonnes qui identifient une ligne, pour *Fusion sur des clés* : à choisir parmi les colonnes cibles de la correspondance ou, pour une simple copie, parmi les colonnes communes à la source et à la cible. |
| **Créer la table à partir de la correspondance quand elle n'existe pas** | Cochée : une table cible absente est créée à la première exécution. Cochée d'office au choix d'une table. |
| **Lignes par lot** | Les lignes lues et écrites à la fois : de 10 à 50 000 ; 1 000 si le champ reste vide. |

Sous les champs, une ligne rappelle les colonnes de la table — ou indique *Cette table n'est pas encore dans la base cible*.

### Les modes d'écriture \{#modes\}

| Mode d'écriture | Effet d'une exécution |
|---|---|
| *Ajout à la table* | Ajoute les lignes lues à celles déjà présentes. |
| *Remplacement de ses lignes* | Vide la table, puis la remplit. |
| *Fusion sur des clés* | Remplace les lignes qui ont les mêmes clés qu'une ligne lue, et ajoute les autres. |
| *Suppression et recréation* | Supprime la table, la recrée à partir de la correspondance — ou des types des lignes lues —, puis la remplit. |

L'écriture se fait en **une seule transaction** : toutes les lignes sont écrites, ou aucune. *Suppression et recréation* fait exception : la suppression vient en premier, si bien qu'une exécution qui échoue ensuite laisse la table vide — un bandeau jaune le signale à la place de la case de création. Ce mode convient à une table propre à l'interface : une table de Liberty, ou une table qu'une application déclare dans ses modèles — Nomasx-1, Nomajde —, n'est jamais supprimée : le mode est refusé, avec le nom du propriétaire, à l'enregistrement, à l'aperçu et à l'exécution.

### Table créée par l'interface \{#created\}

Une table cible absente est créée à la première exécution quand la case de création est cochée — et toujours en *Suppression et recréation*. Ses colonnes sont les colonnes cibles de la correspondance, avec leur **Type (à la création)** et, pour un texte, leur taille ; pour une simple copie, les colonnes de la source. Une colonne sans type prend celui que suggèrent les lignes lues — nombre, date, date et heure, oui / non —, sinon texte. En *Fusion sur des clés*, les clés deviennent la clé de la table. Sans la case, une table absente arrête l'exécution.

---

## Aperçu et exécution \{#preview-run\}

**Aperçu** transforme les 20 premières lignes de la source — l'interface telle qu'elle est à l'écran, enregistrée ou non — sans rien écrire. Il affiche le `SELECT` envoyé à la base source, jetons de schéma remplacés, puis les lignes telles qu'elles seraient écrites, sous *Les 20 premières lignes, transformées — rien n'est écrit* ; si la table cible n'existe pas encore, une ligne précise qu'elle sera créée à la première exécution.

**Exécuter maintenant** exécute l'interface enregistrée : une interface modifiée demande d'abord à être enregistrée. Une confirmation rappelle l'opération — *Remplacer toutes les lignes de dwh.customers par celles de la source ? Toutes ou aucune.* —, puis la page donne le bilan : *12 480 ligne(s) lue(s), 12 480 écrite(s) en 3,4 s.*, les nombres étant écrits dans la langue du lecteur. Les lignes sont lues et écrites par lots de **Lignes par lot**, dans la même transaction.

---

## Planification \{#schedule\}

Une tâche Nomaflow exécute des interfaces avec l'étape **Exécuter une interface** : une étape par interface, dans l'ordre des étapes, selon les planifications de la tâche. L'étape relit l'interface à chaque exécution : une interface modifiée et enregistrée ici est celle que prend l'exécution suivante — voir [Étapes → Interface](../nomaflow/steps.md#interface).

En arrière-plan, les interfaces sont enregistrées dans `interfaces.toml`, dans la configuration ; chaque **Enregistrer** réécrit le fichier et conserve la version précédente dans l'[historique de la configuration](./configuration/config-history.md).

---

## Accès \{#access\}

La page, l'aperçu et l'exécution sont réservés aux superutilisateurs. L'ajout d'une interface dans une tâche est ouvert à quiconque modifie les tâches (*Créer et modifier les tâches*, `nomaflow:edit`) : la liste des interfaces de l'étape passe par les accès propres aux tâches. En planification, l'interface s'exécute comme étape de cette tâche — voir [Administration](../nomaflow/administration.md#permissions).

---

## Conseils & bonnes pratiques \{#tips\}

- Lancer un aperçu avant la première exécution : le SQL envoyé et les lignes transformées révèlent une jointure ou une règle erronée avant toute écriture.
- Sur JD Edwards, choisir le schéma sous la forme d'un jeton `#SCHEMA.<CLÉ>#` : la même interface lit alors la production ou le test, selon son pool.
- Préférer *Fusion sur des clés* pour une table que d'autres alimentent aussi, *Remplacement de ses lignes* pour une copie que l'interface est seule à remplir, et réserver *Suppression et recréation* à une table de travail dont les colonnes suivent la correspondance.
- Une interface est l'outil de la plateforme pour faire entrer, sortir et circuler les données entre ses bases — pas un produit ETL : pas d'exécution en parallèle, pas de recherche dans une autre base depuis une règle, pas de capture des changements. Pour copier une table entière telle quelle avec les conversions JD Edwards, l'étape [Copier une table](../nomaflow/steps.md#sql-copy) est plus simple.

---

## Voir aussi

- [Étapes → Interface](../nomaflow/steps.md#interface) · [Créer une tâche](../nomaflow/jobs/create.md)
- [Connecteurs → Jetons de schéma et de DB link](./connectors.md#schema-and-db-link-tokens) · [Vue d'ensemble et Studio](./studio.md)
