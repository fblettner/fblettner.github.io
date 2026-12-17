---
title: Interfaces
description: "Liberty Next → Construire → Interfaces, le petit ETL du framework : lire une source — une table et ses jointures avec les colonnes cochées, une requête libre ou un point d'accès d'API —, toutes les lignes ou seulement les lignes modifiées, transformer chaque colonne par une règle ou la reprendre telle quelle, puis l'écrire dans une table d'une autre base, en ajout, en remplacement, en fusion sur des clés (les lignes disparues de la source gardées, supprimées ou marquées) ou en recréation ; aperçu sans écriture, exécution immédiate ou planifiée dans une tâche Nomaflow."
keywords: [Liberty Next, interfaces, ETL, intégration de données, source, cible, correspondance, règles, jointures, colonnes lues, jetons de schéma, "#SCHEMA#", lien de base de données, point d'accès d'API, delta, repère, chargement complet, lignes supprimées, JD Edwards, date JD Edwards, décimales implicites, fusion, ajout, remplacement, recréation, aperçu, Nomaflow, étape interface, fusion qui garde les colonnes non écrites, seulement les lignes où, marque en date julienne]
---

# Interfaces

Une **interface** fait entrer des données dans une table d'une base, depuis une autre base ou depuis une API. Elle lit une **source** — une table et ses jointures, une requête libre ou un point d'accès d'API —, toutes ses lignes ou seulement celles modifiées depuis sa dernière exécution, **transforme** chaque colonne par une règle ou la reprend telle quelle, puis écrit les lignes dans une table **cible**, sur le même pool ou sur un autre. Elle se construit sur une seule page, sous la forme de son flux ; un aperçu la vérifie sans rien écrire, elle s'exécute depuis la page ou dans une tâche Nomaflow planifiée.

Accès : **Liberty Next → Construire → Interfaces**, réservé aux superutilisateurs et aux développeurs (`liberty:develop` — voir [Développeurs](build/secure/developers.md)).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 572" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ifc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ifc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ifc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ifc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="536" rx="14" fill="url(#ifc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Interfaces</text>
  <text x="907" y="45" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">modifications non enregistrées</text>
  <rect x="917" y="30" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="953.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↶ Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#ifc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="236" y="66" width="236" height="470" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <rect x="248" y="92" width="212" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="106.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">crm ▾</text>
  <rect x="248" y="122" width="212" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="136.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Trouver une interface…</text>
  <text x="250" y="166" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">3 INTERFACES</text>
  <rect x="248" y="176" width="212" height="40" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="192" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Carnet d'adresses vers l'entrepôt</text>
  <text x="258" y="207" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">jde_prod.#SCHEMA.DTA#.F0101 → dwh…</text>
  <rect x="248" y="222" width="212" height="40" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="238" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Contacts vers l'entrepôt</text>
  <text x="258" y="253" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.CONTACTS → dwh.contacts · Ajout…</text>
  <rect x="248" y="268" width="212" height="40" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="284" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Factures lues dans l'API</text>
  <text x="258" y="299" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">erp_api.invoices → dwh.invoices…</text>
  <rect x="248" y="502" width="134" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="315.0" y="516.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle interface</text>
  <rect x="486" y="66" width="598" height="470" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="700" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="930" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <rect x="500" y="92" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="510" y="106.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Carnet d'adresses vers l'entrepôt</text>
  <rect x="700" y="92" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="710" y="106.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Noms, types de recherche, catégories…</text>
  <rect x="930" y="92" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="940" y="106.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">crm ▾</text>
  <rect x="502" y="131" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="519" y="140" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Conservée aux mises à jour</text>
  <rect x="692" y="126" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.0" y="140.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◉ Aperçu</text>
  <rect x="764" y="126" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="833.5" y="140.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter maintenant</text>
  <rect x="909" y="126" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="922.0" y="140.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="500" y="160" width="570" height="78" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1" strokeDasharray="2 4"/>
  <rect x="512" y="172" width="128" height="54" rx="9" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1"/>
  <text x="522" y="188" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="522" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">#SCHEMA.DTA#.F0101</text>
  <text x="522" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">jde_prod · delta</text>
  <line x1="643" y1="199" x2="651" y2="199" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="654" y="172" width="128" height="54" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="664" y="188" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">COLONNES</text>
  <text x="664" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 colonnes lues</text>
  <text x="664" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">+ 1 expression</text>
  <line x1="785" y1="199" x2="793" y2="199" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="796" y="172" width="128" height="54" rx="9" fill="#0a0e1a" stroke="rgba(168,85,247,0.55)" strokeWidth="1"/>
  <text x="806" y="188" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRANSFORMATION</text>
  <text x="806" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">6 colonne(s)</text>
  <text x="806" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">3 avec une règle</text>
  <line x1="927" y1="199" x2="935" y2="199" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#ifc-flow)"/>
  <rect x="938" y="172" width="128" height="54" rx="9" fill="#0a0e1a" stroke="rgba(50,215,75,0.55)" strokeWidth="1"/>
  <text x="948" y="188" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CIBLE</text>
  <text x="948" y="203" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">address_book</text>
  <text x="948" y="217" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dwh · Fusion sur des clés</text>
  <text x="500" y="262" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLONNES LUES · 5 / 95</text>
  <rect x="726" y="248" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="736" y="262.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Trouver une colonne…</text>
  <rect x="902" y="248" width="111" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="957.5" y="262.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Une expression</text>
  <rect x="500" y="280" width="279" height="244" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="300" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Dans la table, non lues · 91</text>
  <rect x="709" y="287" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="739.0" y="301.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Toutes →</text>
  <line x1="500" y1="316" x2="779" y2="316" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="334" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABALKY</text>
  <text x="576" y="334" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Long Address Number</text>
  <text x="765" y="334" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <line x1="500" y1="344" x2="779" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="362" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABTAX</text>
  <text x="576" y="362" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Tax ID</text>
  <text x="765" y="362" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <line x1="500" y1="372" x2="779" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="390" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABMCU</text>
  <text x="576" y="390" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Business Unit</text>
  <text x="765" y="390" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <line x1="500" y1="400" x2="779" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="418" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABAC01</text>
  <text x="576" y="418" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Category Code 01</text>
  <text x="765" y="418" fill="#4a9eff" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">→</text>
  <rect x="791" y="280" width="279" height="244" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="300" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Lues · 5</text>
  <rect x="1000" y="287" width="60" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1030.0" y="301.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← Aucune</text>
  <line x1="791" y1="316" x2="1070" y2="316" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="334" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABAN8</text>
  <text x="867" y="334" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Address Number</text>
  <text x="1056" y="334" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="344" x2="1070" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="362" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABALPH</text>
  <text x="867" y="362" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Alpha Name</text>
  <text x="1056" y="362" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="372" x2="1070" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="390" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABAT1</text>
  <text x="867" y="390" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Search Type</text>
  <text x="1056" y="390" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="400" x2="1070" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="418" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">ABUPMJ</text>
  <text x="867" y="418" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Date Updated</text>
  <text x="1056" y="418" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <line x1="791" y1="428" x2="1070" y2="428" stroke="#1f2937" strokeWidth="1"/>
  <text x="801" y="446" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">t.ABAN8 AS PARTY</text>
  <text x="909" y="446" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Saisies à la main</text>
  <text x="1056" y="446" fill="#64748b" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="20" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'application d'abord</text>
  <text x="30" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses seules interfaces, comme le Studio</text>
  <line x1="200" y1="109.0" x2="248" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trouver une interface</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom, source, cible</text>
  <line x1="200" y1="177.0" x2="248" y2="133" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Source → cible · mode</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que fait chaque interface</text>
  <line x1="200" y1="247.0" x2="258" y2="207" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="20" y="495" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="510" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle interface</text>
  <text x="30" y="523" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">créée dans l'application listée</text>
  <line x1="200" y1="512.0" x2="248" y2="513" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="24" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="39" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Annuler · Enregistrer</text>
  <text x="1130" y="52" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque interface vérifiée avant</text>
  <line x1="1120" y1="41.0" x2="1084" y2="41" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conservée aux mises à jour</text>
  <text x="1130" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">version de l'installation gardée</text>
  <line x1="1120" y1="167.0" x2="606" y2="145" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aperçu · Exécuter</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien d'écrit · tout ou rien</text>
  <line x1="1120" y1="113.0" x2="863" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quatre étapes</text>
  <text x="1130" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">source → colonnes → transfo. → cible</text>
  <line x1="1120" y1="257.0" x2="1048" y2="199" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Colonnes cochées</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic la fait passer</text>
  <line x1="1120" y1="347.0" x2="1054" y2="344" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
  <rect x="1120" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Libellés du dictionnaire</text>
  <text x="1130" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">JD Edwards : l'item sans son préfixe</text>
  <line x1="1120" y1="437.0" x2="924" y2="390" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifc-arrow)"/>
</svg>

---

## La liste des interfaces \{#list\}

La colonne de gauche commence par l'**Application** dont elle présente les interfaces — choisie comme dans le Studio ; *Sans application* regroupe celles qui n'en désignent aucune — et par la zone **Trouver une interface…**, qui cherche dans le nom, l'identifiant, la description, la source et la cible. Sous le décompte (*3 interfaces*), chaque ligne donne le nom de l'interface, puis ce qu'elle lit, où elle écrit et de quelle façon : `jde_prod.#SCHEMA.DTA#.F0101 → dwh.address_book · Fusion sur des clés`. Une source écrite sous forme de requête affiche `query` à la place de sa table, une source API son connecteur et son point d'accès (`erp_api.invoices`). Un clic ouvre l'interface à droite.

| Bouton | Effet |
|---|---|
| **Nouvelle interface** (sous la liste) | Demande son nom — *ce qu'elle copie, et vers où* — et ajoute, dans l'application affichée, une interface qui lit et écrit le pool `default`, à compléter. Son identifiant est tiré du nom : minuscules, lettres, chiffres et `_`. |
| **Annuler** (en-tête de la page) | Revient aux interfaces telles qu'enregistrées. |
| **Enregistrer** (en-tête de la page) | Enregistre toutes les interfaces. Une interface incomplète bloque l'enregistrement : elle est sélectionnée et la page indique *… n'est pas complète : voyez ce qui lui manque ci-dessous*. |
| 🗑 (à côté de **Exécuter maintenant**) | Supprime l'interface, après confirmation ; la suppression est enregistrée avec **Enregistrer**. Une interface exécutée par une tâche n'est pas supprimée : la page nomme les tâches — *… est exécutée par la tâche … : retirez d'abord cette étape, puis supprimez l'interface* —, et **Enregistrer** refuse sa suppression tant qu'une étape de tâche l'exécute. |

*modifications non enregistrées* s'affiche à côté des boutons tant qu'un changement reste à enregistrer ; quitter la page demande alors confirmation.

Au-dessus du flux, **Nom** et **Description** disent ce que l'interface copie, et vers où. **Application** la rattache à une application — choisie parmi les connecteurs et les applications que désignent les autres interfaces, ou saisie — ; la liste suit ce choix. **Conservée aux mises à jour** fait de l'interface une version propre à l'installation : une mise à jour de l'application qui la livre la laisse telle quelle (voir [Interfaces livrées par une application](#shipped)). Une fois le nom renseigné, **Dans les autres langues** reçoit son nom dans chaque langue de l'installation ; laissé vide, c'est le nom ci-dessus qui s'affiche.

**Aperçu** et **Exécuter maintenant** restent grisés tant qu'il manque quelque chose : un bandeau jaune sous le flux le précise — *Choisissez la base source*, *Nommez la table source, ou donnez la requête*, *Choisissez le connecteur API et son point d'accès*, *Une jointure demande sa table, son nom court et sa condition*, *Choisissez la base et la table cibles*, *Une fusion nomme ses clés*, *Une ligne de correspondance nomme sa colonne cible*, *Une colonne cible est reprise deux fois*, *Un delta nomme la colonne qui dit quand une ligne a changé (ou écrit le jeton SINCE dans sa condition)*. En *Suppression et recréation*, une table cible propre à Liberty ou à une application est refusée dès l'aperçu et l'enregistrement, comme à l'exécution — voir [Les modes d'écriture](#modes).

---

## Le flux \{#flow\}

L'interface se lit de gauche à droite : **Source**, avec en dessous un cadre par table jointe → **Colonnes** (pour une table) → **Transformation** → **Cible**. Chaque cadre résume sa partie — la table et le pool de la source, *Les lignes modifiées (delta)* quand elle se lit en delta, et sa condition ; le type, la table, le nom court et la condition d'une jointure ; le nombre de colonnes lues (*Toutes les colonnes* quand aucune n'est cochée) et d'expressions ; le nombre de colonnes et de règles (ou *Une simple copie*) ; la table, le pool et le mode d'écriture de la cible, et le sort des lignes absentes de la source. Une source API s'affiche **Source · API**, avec son connecteur et son point d'accès, précédée d'un cadre *Pour chaque ligne de* quand elle fait un appel par ligne. Un clic sur un cadre ouvre ses réglages sous le flux.

---

## La source \{#source\}

Les réglages de la source se répartissent en deux parties : **Ce qui est lu**, puis **Quelles lignes**.

| Champ | Contenu |
|---|---|
| **Lire** | *Une table et ses jointures*, *Une requête SQL saisie*, ou *Un point d'accès d'API* — voir [Un point d'accès d'API comme source](#source-api). |
| **Base (pool)** | Le pool lu (table ou requête). La liste reprend les pools de bases de données — ni les serveurs HTTP ni les annuaires —, chacun avec son type de base. |

### Une table et ses jointures \{#source-table\}

| Champ | Contenu |
|---|---|
| **Schéma**, **Table** | La table lue — voir [Choisir une table](#table-picker). Son nom court est `t`. |
| **Par un lien de base de données** | Présent quand le pool source a des liens de base (**Pools → Liens de base**), ou quand la table en désigne déjà un : la table est lue dans une autre base, par l'un des liens du pool — *Aucun — lue dans la base elle-même* par défaut. Le lien s'écrit après le nom de la table (`F0101#DBLINK.DTA#`) et suit le pool à chaque exécution, comme un jeton de schéma. |
| **Seulement les lignes où** | Une condition `WHERE` : `t.ABAT1 IN ('C','V')`. Le bouton **{ }** placé à côté insère une date de l'exécution — voir [Dates de l'exécution](#tokens). |

Les colonnes lues se choisissent dans une étape à part, [Colonnes](#columns). **Joindre une table** ajoute une jointure et l'ouvre. Une jointure comporte :

| Champ | Contenu |
|---|---|
| **Schéma**, **Table** | La table jointe — et, sur un pool doté de liens de base, **Par un lien de base de données**. |
| **Nom court** | Son nom dans les colonnes, la condition et les autres jointures — `j1`, `j2`… par défaut. |
| **Jointure** | *Lignes trouvées des deux côtés* (jointure interne) ou *Toutes les lignes de la première* (jointure externe gauche). |
| **Condition de jointure** | La condition : `j1.ALAN8 = t.ABAN8` ; plusieurs conditions s'écrivent avec `AND`. |

**Retirer la jointure** la supprime.

### Une requête SQL saisie \{#source-query\}

**La requête (un SELECT)** fournit les lignes : tout `SELECT` accepté par la base, pour une source qu'une table et ses jointures ne décrivent pas — une union, un agrégat, une sous-requête. Les noms de colonnes sont ceux que portent les lignes. Le bouton **{ }** placé à côté insère une date de l'exécution.

### Dates de l'exécution \{#tokens\}

Le bouton **{ }** d'une condition ou d'une requête propose quatre valeurs que l'exécution renseigne :

| Jeton | Valeur |
|---|---|
| `{{TODAY}}` | *Le jour de l'exécution.* |
| `{{TODAY-7}}` | *Sept jours avant* — tout nombre de jours : `{{TODAY-30}}`. |
| `{{TODAY+1}}` | *Le lendemain.* |
| `{{SINCE}}` | *Le début de la dernière exécution réussie* — le repère d'un delta, voir [Toutes les lignes, ou les lignes modifiées](#load). |

Ces valeurs partent vers la base sous forme de paramètres liés, jamais écrites dans le texte SQL : la même condition se lit de la même façon sur Oracle, SQL Server, Db2 et PostgreSQL. **Aperçu** affiche leurs valeurs sous le `SELECT` (*Passés en paramètres : …*).

### Choisir une table \{#table-picker\}

Une table se choisit dans deux listes, les mêmes pour la source, une jointure et la cible :

- **Schéma** propose d'abord les schémas du pool — chaque `#SCHEMA.<CLÉ>#` défini par le pool, avec à côté le schéma qu'il désigne —, puis les autres schémas de la base. Un pool qui n'en définit aucun part de *Celui du compte* : le schéma de la connexion. Un pool qui en définit demande d'abord le schéma.
- **Table** présente les tables et les vues de ce schéma, triées, avec ce qu'un connecteur du pool en dit — son libellé et sa description, sous *Décrite par un connecteur*. Un nom peut toujours être saisi.

Choisi sous la forme `#SCHEMA.DTA#`, le schéma est celui que le pool désigne au moment de l'exécution : une interface sur JD Edwards lit le schéma de l'environnement visé par son pool, comme une requête, et la même interface sert en production comme en test. Les jetons sont reconnus dans les noms de tables, dans la condition et dans la requête. Un jeton que le pool ne définit pas arrête l'exécution, avec son nom — voir [Jetons de schéma et de DB link](./connectors.md#schema-and-db-link-tokens).

Dès que la source est complète — sa base et sa table, sa requête, ou son connecteur et son point d'accès —, ses colonnes sont lues, sans aucune ligne, et proposées dans la correspondance.

### Un point d'accès d'API comme source \{#source-api\}

Avec *Un point d'accès d'API*, l'interface lit un point d'accès qui donne des lignes — qui indique où se trouve sa liste dans la réponse (**Lignes**, voir [Points d'accès d'API](./build/api-endpoints.md#answer)) —, ses **Colonnes** appliquées, comme le lit un écran.

| Champ | Contenu |
|---|---|
| **Connecteur API** | Les connecteurs API qui ont un tel point d'accès, chacun avec son adresse. |
| **Point d'accès (ses lignes)** | Les points d'accès de ce connecteur qui donnent des lignes, par libellé ; sa description s'affiche en dessous. |
| **Ses paramètres** | Un champ par paramètre déclaré par le point d'accès, avec son libellé et son aide. Une valeur peut contenir `{{TODAY}}` (le jour de l'exécution, `AAAA-MM-JJ`) ou `{{TODAY-7}}`. Le paramètre de page n'apparaît pas : l'exécution demande elle-même chaque page. Sur le paramètre du nombre de lignes : les lignes par page quand le serveur pagine, sinon le plus de lignes demandées — *vide : toutes, jusqu'à 100 000 par exécution*. Une valeur conservée pour un nom que le point d'accès ne déclare pas reste affichée, avec *Pas un paramètre du point d'accès : non envoyé*. |
| **Un appel pour chaque ligne d'une requête** | Cochée : une **base (pool)** et un `SELECT` (**la requête**) fournissent les lignes ; chaque ligne fait un appel, une colonne nommée comme un paramètre du point d'accès (quelle que soit sa casse) lui donnant sa valeur, et les colonnes de la ligne s'ajoutent aux lignes que renvoie l'appel — les lignes d'une facture, sa TVA et son historique portent les clés de la facture. |

Quand le serveur pagine, toutes les pages sont lues. Une exécution lit au plus 100 000 lignes : au-delà, elle s'arrête et le signale — *Arrêtée à 100 000 lignes : le reste n'a pas été lu — restreignez les paramètres ou les lignes de « Pour chaque ligne de »*. Le reste est celui de toute interface : la correspondance, les modes d'écriture, une seule transaction sur la cible, l'aperçu — les premières lignes des premiers appels — et l'étape de tâche ; le bilan compte les appels : *12 480 ligne(s) lue(s) en 250 appel(s), 12 480 écrite(s) en 41 s.* Des données qu'un système ne fournit que par son API sont ainsi copiées dans des tables, sans code.

---

## Colonnes \{#columns\}

Pour une table, les colonnes lues forment une étape à part, entre la source et la transformation. Le cadre indique *4 colonnes lues*, *+ 1 expression*, ou *Toutes les colonnes* quand rien n'est coché.

L'étape présente deux listes côte à côte, sous **Colonnes lues · 5 / 95** et une zone **Trouver une colonne…** qui cherche dans les deux :

- **Dans la table, non lues** — les colonnes de la table source, lues dans la base, chacune avec son libellé du dictionnaire ; un clic la fait passer dans l'autre liste. **Toutes** reprend toutes les colonnes de la table.
- **Lues** — les colonnes lues ; un clic en renvoie une. **Aucune** vide la liste.

Les colonnes d'une table jointe se rangent sous leur propre titre (la table et son nom court), avec leurs propres **Toutes** / **Aucune**. Le libellé d'une colonne vient du dictionnaire, dans la langue du lecteur — d'abord celui de l'application de l'interface, puis celui des connecteurs qui lisent le pool ; sur un connecteur JD Edwards, la colonne est reconnue par son item du dictionnaire, sans le préfixe de sa table (`ABALPH` → *Alpha Name*). Une colonne lue que la table n'a plus reste dans **Lues**, marquée *absente de la table*.

**Une expression** ajoute une colonne saisie à la main — `t.ABAN8 AS PARTY`, `UPPER(t.ABALPH) AS NOM` —, présentée dans **Lues** avec la mention *Saisies à la main*. Sans rien de coché, *toutes les colonnes de toutes les tables sont lues*. Les colonnes d'une table lue par un lien de base ne sont pas proposées : elles se saisissent en expressions. L'ordre est sans importance : la transformation prend les colonnes par leur nom.

---

## Toutes les lignes, ou les lignes modifiées \{#load\}

Sous **Quelles lignes**, **À chaque exécution** fixe ce que lit une exécution :

| Choix | Lignes lues |
|---|---|
| *Toutes les lignes (complet)* | Toute la source, à chaque fois. |
| *Les lignes modifiées (delta)* | Seulement les lignes modifiées depuis le début de la dernière exécution réussie de cette interface — son **repère**. |

Un delta désigne la colonne qui date la modification :

| Champ | Contenu |
|---|---|
| **Modifiée le (colonne)** | La colonne source qui date la modification — choisie parmi les colonnes de la source, ou saisie. |
| **Son type** | *Une date*, *Une date et heure*, ou *Date JD Edwards (CYYJJJ)*. |
| **Modifiée à (colonne heure)** | Pour une date ou une date JD Edwards : la colonne de l'heure (`HHMMSS` sur JD Edwards — `ABUPMJ` avec `ABUPMT`). *Aucune — toute la journée relue*. |
| **Recouvrement (minutes)** | Relire ce nombre de minutes avant le début de la dernière exécution — pour une horloge ou un fuseau horaire différent de celui du serveur (JD Edwards : l'heure de ses serveurs). `0` par défaut. |

La condition sur cette colonne est écrite par Liberty, uniquement avec des paramètres liés. Une condition ou une requête saisie peut employer `{{SINCE}}` à la place d'une colonne ; une source API se lit en delta par `{{SINCE}}` dans l'un de ses paramètres — le jour où la dernière exécution réussie a commencé (`AAAA-MM-JJ`), `1900-01-01` à la première, qui lit tout.

Sous les champs, une ligne rappelle le repère — *Dernière exécution réussie commencée le 2026-12-02 02:00:04 (Les lignes modifiées (delta)), 1 204 lignes lues.*, ou *Jamais exécutée : la première exécution lit toutes les lignes.* — à côté du bouton **Tout relire maintenant** : toutes les lignes sont lues cette fois, puis le repère est posé à nouveau ; les exécutions suivantes lisent les lignes modifiées à partir de là. Une étape de tâche fait de même à son propre rythme — un complet hebdomadaire à côté du delta de chaque nuit : voir [Étapes → Interface](../nomaflow/steps.md#interface).

Un delta fusionne ou ajoute — il ne remplace ni ne recrée jamais : choisir *Les lignes modifiées (delta)* transforme *Remplacement de ses lignes* ou *Suppression et recréation* en *Fusion sur des clés*. Sa première exécution lit tout. Le repère est l'instant où l'exécution **a commencé**, à l'heure du serveur : une ligne modifiée pendant une exécution est relue par la suivante. Il est conservé dans la base du framework et écrit une fois la transaction de la cible validée : une exécution en échec laisse le repère précédent, et la suivante lit un peu plus — une fusion reprend sans dommage les mêmes lignes —, jamais moins.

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
| *Colonnes jointes* | colonnes, séparées par des virgules ; séparateur ; sauter une partie vide (oui) | Les valeurs de ces colonnes source, chacune sans ses espaces, mises bout à bout avec le séparateur : `ABALPH, ALCTY1` avec ` - `. Avec `oui` dans la troisième case, une valeur vide est omise avec son séparateur : `GMMCU, GMOBJ, GMSUB` joints par `.` donnent `61100.5200` quand le sous-compte est vide, et non `61100.5200.` — l'écriture d'un compte dans JD Edwards. |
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
| **Schéma**, **Table** | La table écrite — voir [Choisir une table](#table-picker). **Nouvelle…** nomme une table absente de la base (lettres, chiffres et `_`, en commençant par une lettre ; le nom de la table source est proposé, ou celui du point d'accès pour une source API) : elle est créée à la première exécution. |
| **Mode d'écriture** | La façon d'écrire les lignes — voir [plus bas](#modes). |
| **Clés (fusion)** | Les colonnes qui identifient une ligne, pour *Fusion sur des clés* : à choisir parmi les colonnes cibles de la correspondance ou, pour une simple copie, parmi les colonnes communes à la source et à la cible. |
| **Lignes par lot** | Les lignes lues et écrites à la fois : de 10 à 50 000 ; 1 000 si le champ reste vide. |
| **Créer la table à partir de la correspondance quand elle n'existe pas** | Cochée : une table cible absente est créée à la première exécution. Cochée d'office au choix d'une table. |
| **Lignes absentes de la source** | En *Fusion sur des clés* — voir [Lignes absentes de la source](#missing). |

Sous les champs, une ligne rappelle les colonnes de la table — ou indique *Cette table n'est pas encore dans la base cible*.

### Les modes d'écriture \{#modes\}

| Mode d'écriture | Effet d'une exécution |
|---|---|
| *Ajout à la table* | Ajoute les lignes lues à celles déjà présentes. |
| *Remplacement de ses lignes* | Vide la table, puis la remplit. |
| *Fusion sur des clés* | Réécrit les lignes qui ont les mêmes clés qu'une ligne lue — les colonnes écrites par l'interface sont remplacées, les autres gardent leur valeur — et ajoute les autres. |
| *Suppression et recréation* | Supprime la table, la recrée à partir de la correspondance — ou des types des lignes lues —, puis la remplit. |

Une interface lue en delta ne propose que *Fusion sur des clés* et *Ajout à la table*.

Une fusion n'écrit que les colonnes de sa correspondance (ou, pour une simple copie, les colonnes communes à la source et à la cible). Une valeur saisie à la main sur une ligne synchronisée — la catégorie d'un client, à côté des colonnes fournies par la source — est conservée d'une exécution à l'autre. Une nouvelle ligne reçoit, pour les colonnes que l'interface n'écrit pas, les valeurs par défaut de la table.

L'écriture se fait en **une seule transaction** : toutes les lignes sont écrites, ou aucune. *Suppression et recréation* fait exception : la suppression vient en premier, si bien qu'une exécution qui échoue ensuite laisse la table vide — un bandeau jaune le signale à la place de la case de création. Ce mode convient à une table propre à l'interface : une table de Liberty, ou une table qu'une application déclare dans ses modèles — Nomasx-1, Nomajde —, n'est jamais supprimée : le mode est refusé, avec le nom du propriétaire, à l'enregistrement, à l'aperçu et à l'exécution.

### Lignes absentes de la source \{#missing\}

Une fusion intègre les lignes lues ; le sort des lignes de la cible que la source ne contient plus se règle dans **Lignes absentes de la source** :

<svg viewBox="0 0 1200 385" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ifm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ifm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ifm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ifm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="350" rx="14" fill="url(#ifm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#4ade80" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CIBLE</text>
  <text x="240" y="60" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">dwh.accounts</text>
  <text x="240" y="74" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">dwh · Fusion sur des clés · marquées si absentes</text>
  <line x1="220" y1="86" x2="980" y2="86" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODE D'ÉCRITURE</text>
  <rect x="240" y="116" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="131.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Fusion sur des clés  ▾</text>
  <text x="490" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLÉS (FUSION)</text>
  <rect x="490" y="116" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="500" y="131.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <rect x="496" y="119" width="68" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="530.0" y="131.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">account_id</text>
  <text x="740" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES PAR LOT</text>
  <rect x="740" y="116" width="220" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="131.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1000</text>
  <rect x="240" y="157" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="257" y="166" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Créer la table d'après la correspondance si elle manque</text>
  <text x="240" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES ABSENTES DE LA SOURCE</text>
  <rect x="240" y="198" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="213.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Les marquer supprimées  ▾</text>
  <text x="490" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LA COLONNE MARQUÉE</text>
  <rect x="490" y="198" width="230" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="500" y="213.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">gone_on  ▾</text>
  <text x="740" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QUE CONTIENT LA MARQUE</text>
  <rect x="740" y="198" width="220" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="213.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Le jour, en date julienne JD Edwards</text>
  <text x="240" y="244" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEULEMENT LES LIGNES OÙ</text>
  <rect x="240" y="252" width="710" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="267.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">origin = 'jde'</text>
  <text x="240" y="298" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Après la fusion, les lignes de la cible dont les clés n'ont pas été lues reçoivent dans cette colonne le moment où elles ont disparu.</text>
  <text x="240" y="312" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Toutes les lignes de la table sont comparées, sauf si « Seulement les lignes où » désigne celles de l'interface.</text>
  <text x="240" y="332" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">Ses colonnes : account_id, bu, object, subsidiary, description, origin, gone_on, note.</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fusion sur des clés</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colonnes non écrites gardées</text>
  <line x1="200" y1="129.0" x2="240" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes absentes</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">gardées, supprimées, marquées</text>
  <line x1="200" y1="213.0" x2="240" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Seulement les lignes où</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les lignes de l'interface</text>
  <line x1="200" y1="267.0" x2="240" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="1000" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La colonne marquée</text>
  <text x="1010" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">deleted_at si vide</text>
  <line x1="1000" y1="109.0" x2="680" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que contient la marque</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">date-heure ou date julienne</text>
  <line x1="1000" y1="247.0" x2="940" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">note : saisie à la main</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">hors correspondance, gardée</text>
  <line x1="1000" y1="337.0" x2="710" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ifm-arrow)"/>
</svg>

| Choix | Effet |
|---|---|
| *Les garder* (par défaut) | Une ligne purgée à la source reste dans la cible telle quelle ; les autres sont fusionnées. Pour une source qui purge son historique quand la cible doit le conserver. |
| *Les supprimer* | Après la fusion, les lignes de la cible dont les clés n'ont pas été lues sont supprimées — dans la même transaction. |
| *Les marquer supprimées* | Après la fusion, les lignes de la cible dont les clés n'ont pas été lues reçoivent une marque dans **La colonne marquée**. Une ligne qui revient est fusionnée, cette colonne vidée. |

La suppression et le marquage ajoutent deux champs, et le marquage un troisième :

| Champ | Contenu |
|---|---|
| **La colonne marquée** | La colonne qui reçoit la marque — `deleted_at` si elle reste vide. Elle est ajoutée à la table cible quand la table ne l'a pas et que l'interface peut la créer (case de création cochée). |
| **Ce que contient la marque** | *Le moment où elles ont disparu (une date-heure)* (par défaut), ou *Le jour, en date julienne JD Edwards* — `126342` pour le 08/12/2026 —, pour une table qui suit les règles de JD Edwards et n'a pas de colonne date-heure. Une colonne ajoutée par l'interface prend le type correspondant : date-heure ou nombre. |
| **Seulement les lignes où** | Une condition sur les colonnes de la cible qui désigne les lignes apportées par cette interface — `origin = 'jde'`. Vide : toutes les lignes de la table. |

Le cadre de la cible indique *supprimées si absentes* ou *marquées si absentes*.

Les clés lues sont comparées à **toutes les lignes** de la table cible, sauf si **Seulement les lignes où** en restreint la liste : une table qui contient aussi des lignes saisies à la main, ou venues d'une autre source ou d'un autre environnement, les conserve, quoi que lise cette interface. La condition est une seule condition sur les colonnes de la cible, ses valeurs écrites en clair : un `;`, un commentaire, un paramètre (`:nom`) ou une instruction (`SELECT`, `DELETE`…) est refusé — un bandeau jaune le signale sous le flux, et l'enregistrement est refusé. Rien n'est retiré quand la source ne donne aucune ligne. Un delta ne lit pas les lignes restées inchangées : il ne vérifie les absentes qu'à ses exécutions complètes — la première, **Tout relire maintenant**, une étape de tâche marquée complète. Le bilan les compte : *12 lignes supprimées à la source retirées.*, *3 lignes absentes de la source marquées.*

### Table créée par l'interface \{#created\}

Une table cible absente est créée à la première exécution quand la case de création est cochée — et toujours en *Suppression et recréation*. Ses colonnes sont les colonnes cibles de la correspondance, avec leur **Type (à la création)** et, pour un texte, leur taille ; pour une simple copie, les colonnes de la source. Une colonne sans type prend celui que suggèrent les lignes lues — nombre, date, date et heure, oui / non —, sinon texte. En *Fusion sur des clés*, les clés deviennent la clé de la table. Sans la case, une table absente arrête l'exécution.

---

## Aperçu et exécution \{#preview-run\}

**Aperçu** transforme les 20 premières lignes de la source — l'interface telle qu'elle est à l'écran, enregistrée ou non — sans rien écrire. Il affiche le `SELECT` envoyé à la base source, jetons de schéma remplacés, et les valeurs passées en paramètres, puis les lignes telles qu'elles seraient écrites, sous *Les 20 premières lignes, transformées — rien n'est écrit* ; pour une source API, le nombre d'appels effectués. Une interface en delta enregistrée est prévisualisée comme sa prochaine exécution : *Comme la prochaine exécution : les lignes modifiées depuis le …* (ou *toutes les lignes (pas encore de repère)*). Si la table cible n'existe pas encore, une ligne précise qu'elle sera créée à la première exécution.

**Exécuter maintenant** exécute l'interface enregistrée : une interface modifiée demande d'abord à être enregistrée. Une confirmation rappelle l'opération — *Remplacer toutes les lignes de dwh.customers par celles de la source ? Toutes ou aucune.* —, puis la page donne le bilan : *12 480 ligne(s) lue(s), 12 480 écrite(s) en 3,4 s.*, les nombres étant écrits dans la langue du lecteur, suivi pour un delta de *Delta : les lignes modifiées depuis le …* ou *Toutes les lignes lues ; le repère posé à nouveau.*, puis des lignes supprimées ou marquées. Les lignes sont lues et écrites par lots de **Lignes par lot**, dans la même transaction. **Tout relire maintenant**, à côté du repère d'un delta, l'exécute en lisant toutes les lignes.

---

## Planification \{#schedule\}

Une tâche Nomaflow exécute des interfaces avec l'étape **Exécuter une interface** : une étape par interface, dans l'ordre des étapes, selon les planifications de la tâche. L'étape relit l'interface à chaque exécution : une interface modifiée et enregistrée ici est celle que prend l'exécution suivante. Pour un delta, l'étape peut lire toutes les lignes cette fois-là (*Lire toutes les lignes cette fois (complet)*) — voir [Étapes → Interface](../nomaflow/steps.md#interface).

En arrière-plan, les interfaces sont enregistrées dans `interfaces.toml`, dans la configuration ; chaque **Enregistrer** réécrit le fichier et conserve la version précédente dans l'[historique de la configuration](./configuration/config-history.md).

### Une interface pour tous les environnements \{#environment\}

Une application peut conserver ses propres lignes pour chaque environnement d'un autre connecteur — le `:LIBERTY_POOL` de ses requêtes, voir [Liaison des paramètres](./build/queries/parameter-binding.md#liberty-pool). Une seule interface synchronise alors tous les environnements. `#ENVIRONMENT.<connecteur>#`, écrit n'importe où dans l'interface — la valeur fixe d'une règle, une condition, la requête, un paramètre de point d'accès, **Seulement les lignes où** des lignes disparues de la source —, est remplacé à chaque exécution par l'environnement de l'exécution, s'il fait partie de ceux du connecteur ; sinon par le pool propre du connecteur. L'environnement de l'exécution est :

- l'**Environnement** de l'étape, sinon celui de la tâche ;
- l'**Environnement** d'une planification, pour une exécution planifiée ;
- celui choisi dans **Exécuter avec des paramètres** ;
- pour une tâche lancée depuis la page d'une application et sans environnement propre, l'environnement choisi sous la liste des applications.

Par exemple, une colonne cible `ENV` remplie par *Une valeur fixe* `#ENVIRONMENT.erp_api#`, et **Seulement les lignes où** `env = '#ENVIRONMENT.erp_api#'` : chaque exécution n'écrit et ne contrôle que les lignes de son environnement. Une seule tâche suffit, avec une planification par environnement — *Production chaque nuit*, *Test chaque nuit*, chacune avec son **Environnement** ([Planifications](../nomaflow/jobs/schedules.md#schedule-a-job)).

Un delta conserve un repère par environnement : chacun lit les lignes modifiées depuis sa propre dernière exécution réussie. Le résultat et la ligne de journal de l'étape nomment l'environnement : *…, 1,204 written to dwh.invoices (environment erp_test)*. Un connecteur cité dans le jeton qui n'existe pas, ou qui n'a pas de pool propre, arrête l'exécution en le nommant.

### Interfaces livrées par une application \{#shipped\}

Une application peut livrer des interfaces avec leurs tâches — par exemple les copies du carnet d'adresses, des factures clients et des factures fournisseurs JD Edwards que NomaUBL alimente pour son Explorateur de données. À une mise à jour de l'application, ses interfaces sont fusionnées une à une, comme ses écrans : une nouvelle est ajoutée, une interface modifiée par l'application est mise à jour, et une interface marquée **Conservée aux mises à jour** reste telle que l'installation l'a faite.

---

## Accès \{#access\}

La page, l'aperçu et l'exécution sont réservés aux superutilisateurs et aux développeurs (`liberty:develop`). Les pools propres à Liberty — les bases qui contiennent les comptes et les rôles, les exécutions de tâches, les lots de modifications, la boîte de réception… — restent l'affaire d'un superutilisateur : un développeur ne les voit pas parmi les pools de la source et de la cible, et une interface qui lit ou écrit l'un d'eux lui est refusée (403) — son aperçu, son exécution, et son enregistrement sauf s'il l'a laissée inchangée. L'ajout d'une interface dans une tâche est ouvert à quiconque modifie les tâches (*Créer et modifier les tâches*, `nomaflow:edit`) : la liste des interfaces de l'étape passe par les accès propres aux tâches. En planification, l'interface s'exécute comme étape de cette tâche — voir [Administration](../nomaflow/administration.md#permissions) ; une étape dont l'interface atteint l'un des pools propres à Liberty attend l'[approbation](../nomaflow/jobs/create.md#approval) d'un superutilisateur.

---

## Conseils & bonnes pratiques \{#tips\}

- Lancer un aperçu avant la première exécution : le SQL envoyé et les lignes transformées révèlent une jointure ou une règle erronée avant toute écriture.
- Sur JD Edwards, choisir le schéma sous la forme d'un jeton `#SCHEMA.<CLÉ>#` : la même interface lit alors la production ou le test, selon son pool.
- Pour une table partagée entre une interface et des lignes saisies à la main : choisir *Fusion sur des clés*, donner aux lignes apportées par l'interface une marque propre (une colonne `origin` remplie par la règle *Une valeur fixe*) et les désigner dans **Seulement les lignes où**.
- Préférer *Fusion sur des clés* pour une table que d'autres alimentent aussi, *Remplacement de ses lignes* pour une copie que l'interface est seule à remplir, et réserver *Suppression et recréation* à une table de travail dont les colonnes suivent la correspondance.
- Pour une grosse table relue chaque nuit, passer en delta sur sa date de modification (`UPMJ` + `UPMT` sur JD Edwards) avec quelques minutes de recouvrement, et prévoir dans la même tâche une exécution complète hebdomadaire pour reprendre les suppressions.
- Ne cocher que les colonnes utiles à la cible : la source lit moins, et la correspondance reste courte.
- Une interface est l'outil de la plateforme pour faire entrer, sortir et circuler les données entre ses bases — pas un produit ETL : pas d'exécution en parallèle, pas de recherche dans une autre base depuis une règle. Pour copier une table entière telle quelle avec les conversions JD Edwards, l'étape [Copier une table](../nomaflow/steps.md#sql-copy) est plus simple.

---

## Voir aussi

- [Étapes → Interface](../nomaflow/steps.md#interface) · [Créer une tâche](../nomaflow/jobs/create.md)
- [Connecteurs → Jetons de schéma et de DB link](./connectors.md#schema-and-db-link-tokens) · [Points d'accès d'API](./build/api-endpoints.md) · [Vue d'ensemble et Studio](./studio.md)
