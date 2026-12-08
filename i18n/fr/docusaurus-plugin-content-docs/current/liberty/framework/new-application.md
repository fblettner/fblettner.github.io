---
title: Nouvelle application
description: "Liberty Next → Construire → Nouvelle application : une page qui crée une application complète à partir de rien, en six étapes — son nom dans chaque langue, l'emplacement de ses données (une nouvelle base PostgreSQL, un pool existant, une autre base), ses tables saisies, reprises d'un fichier ou lues dans la base, un écran par table, son menu — puis Créer, étape par étape."
keywords: [Liberty Next, nouvelle application, PostgreSQL, création de base, tables, import Excel, CSV, écrans, menu, low-code, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Nouvelle application

**Nouvelle application** crée une application à partir de rien, sur une seule page : son nom, la base qui garde ses données, ses tables, un écran par table et son menu. Chaque étape ne fait que décrire ; rien n'est écrit avant **Créer**, qui exécute le travail étape par étape et affiche l'avancement de chacune. L'application s'ouvre ensuite dans le [Studio](./studio.md#studio), où tout ce qu'elle contient se modifie comme dans n'importe quelle application.

Accès : **Liberty Next → Construire → Nouvelle application**, ou **Une nouvelle application** sur la [Vue d'ensemble](./studio.md#overview). Réservé aux superutilisateurs et aux développeurs (`liberty:develop` — voir [Développeurs](build/secure/developers.md)).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 490" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nap-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nap-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nap-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nap-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="448" rx="14" fill="url(#nap-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle application</text>
  <rect x="1006" y="34" width="74" height="22" rx="5" fill="url(#nap-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1043.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Créer</text>
  <text x="996" y="49" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">2 points à corriger</text>
  <rect x="240.0" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="249.0" y="78" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="271.0" y="90" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <text x="250.0" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Commandes</text>
  <text x="250.0" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">orders</text>
  <rect x="382.3" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="391.3" y="78" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="413.3" y="90" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE</text>
  <text x="392.3" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Une nouvelle base</text>
  <text x="392.3" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">sur le serveur de default</text>
  <line x1="368.3" y1="100.0" x2="381.3" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="524.7" y="70" width="128.3" height="60" rx="9" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1.1"/>
  <rect x="533.7" y="78" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="555.7" y="90" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLES</text>
  <text x="534.7" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 tables</text>
  <text x="534.7" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">2 créée(s) · 1 lue(s)</text>
  <line x1="510.7" y1="100.0" x2="523.7" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="667.0" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="676.0" y="78" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="698.0" y="90" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉCRANS</text>
  <text x="677.0" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 écrans</text>
  <text x="677.0" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">grille + formulaire chacun</text>
  <line x1="653.0" y1="100.0" x2="666.0" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="809.3" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="818.3" y="78" width="16" height="16" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="840.3" y="90" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MENU</text>
  <text x="819.3" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">3 entrées</text>
  <text x="819.3" y="122" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">1 dossier</text>
  <line x1="795.3" y1="100.0" x2="808.3" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="951.7" y="70" width="128.3" height="60" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="960.7" y="78" width="16" height="16" rx="4" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1"/>
  <text x="982.7" y="90" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CRÉER</text>
  <text x="961.7" y="108" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Revue</text>
  <text x="961.7" y="122" fill="#fb923c" fontSize="8" fontFamily="system-ui, sans-serif">2 points à corriger</text>
  <line x1="937.7" y1="100.0" x2="950.7" y2="100.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#nap-flow)"/>
  <rect x="240" y="150" width="250" height="300" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="170" fill="#64748b" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TABLES</text>
  <text x="478" y="170" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="182" width="234" height="40" rx="6" fill="rgba(74,158,255,0.14)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="198" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">orders</text>
  <text x="258" y="213" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">nouvelle · 5 colonnes · clé id</text>
  <rect x="248" y="228" width="234" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="244" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">customers</text>
  <text x="258" y="259" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">d'un fichier · 4 colonnes · clé code</text>
  <rect x="248" y="274" width="234" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="290" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">items</text>
  <text x="258" y="305" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dans la base · 6 colonnes · clé itm_id</text>
  <rect x="250" y="328" width="102" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="301.0" y="342.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle table</text>
  <rect x="250" y="356" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="293.5" y="370.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">D'un fichier…</text>
  <rect x="343" y="356" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="381.5" y="370.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">De la base…</text>
  <rect x="502" y="150" width="578" height="300" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="514" y="170" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="ui-monospace, monospace">orders</text>
  <rect x="930" y="159" width="58" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="959.0" y="171.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nouvelle</text>
  <rect x="996" y="157" width="72" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1032.0" y="170.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <text x="514" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLE</text>
  <rect x="514" y="196" width="176" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="524" y="210.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">orders</text>
  <text x="700" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ</text>
  <rect x="700" y="196" width="176" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="710" y="210.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Commandes</text>
  <text x="886" y="190" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ EN</text>
  <rect x="886" y="196" width="176" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="896" y="210.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Orders</text>
  <rect x="514" y="232" width="554" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLONNE</text>
  <text x="616" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ</text>
  <text x="712" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="830" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAILLE</text>
  <text x="882" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLÉ</text>
  <text x="922" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OBLIG.</text>
  <text x="972" y="247.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LISTE</text>
  <rect x="514" y="260" width="554" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">id</text>
  <text x="616" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Id</text>
  <text x="712" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Nombre entier</text>
  <text x="830" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="882" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <text x="922" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="972" y="274.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <rect x="514" y="286" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">customer</text>
  <text x="616" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Client</text>
  <text x="712" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Texte</text>
  <text x="830" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">20</text>
  <text x="882" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="300.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <text x="972" y="300.5" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">customers</text>
  <rect x="514" y="312" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ordered_on</text>
  <text x="616" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Commandée le</text>
  <text x="712" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Date</text>
  <text x="830" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="882" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <text x="972" y="326.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <rect x="514" y="338" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">amount</text>
  <text x="616" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Montant</text>
  <text x="712" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Nombre décimal</text>
  <text x="830" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15,2</text>
  <text x="882" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="972" y="352.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <rect x="514" y="364" width="554" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="524" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">status</text>
  <text x="616" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Statut</text>
  <text x="712" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Texte</text>
  <text x="830" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">10</text>
  <text x="882" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="922" y="378.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="972" y="378.5" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">Valeurs…</text>
  <text x="514" y="402" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">+ une colonne</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six étapes</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre l'étape ; orange : à corriger</text>
  <line x1="200" y1="93.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les tables</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nouvelles, d'un fichier, lues</text>
  <line x1="200" y1="217.0" x2="248" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="20" y="392" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="407" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois façons d'en ajouter</text>
  <text x="30" y="420" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">saisie, fichier, base</text>
  <line x1="200" y1="409.0" x2="250" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="1120" y="30" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Créer</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">exécute chaque étape, une à une</text>
  <line x1="1120" y1="47.0" x2="1080" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="1120" y="200" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Libellés par langue</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">de la table et des colonnes</text>
  <line x1="1120" y1="217.0" x2="1060" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
  <rect x="1120" y="330" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La liste d'une colonne</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une autre table, ou des valeurs</text>
  <line x1="1120" y1="347.0" x2="1050" y2="297" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nap-arrow)"/>
</svg>

---

## Les six étapes \{#stages\}

Les étapes forment une bande de cartes ; un clic sur une carte ouvre son étape, dans n'importe quel ordre. Chaque carte résume son contenu — *3 tables · 2 créée(s) · 1 lue(s)*, *Une nouvelle base sur le serveur de default* — et passe en orange tant qu'un point y reste à corriger.

| # | Étape | Contenu |
|---|---|---|
| 1 | **Application** | Son nom, dans chaque langue, et son identifiant. |
| 2 | **Base** | L'emplacement de ses données : une nouvelle base PostgreSQL, un pool existant ou une autre base. |
| 3 | **Tables** | Ses tables : nouvelles et saisies ici, reprises d'un fichier, ou lues dans la base. |
| 4 | **Écrans** | Un écran par table, coché ou non. |
| 5 | **Menu** | Les entrées du menu, dans l'ordre choisi, en haut ou dans des dossiers. |
| 6 | **Créer** | Les points à corriger, puis ce que Créer va faire — et, une fois lancé, chaque étape au fil de son exécution. |

L'en-tête indique le nombre de points restant à corriger (*2 points à corriger*) ; **Créer** reste grisé tant qu'il en reste. Quitter la page alors que quelque chose est décrit demande une confirmation.

---

## 1 · Application \{#application\}

| Champ | Description |
|---|---|
| **Nom** | Le nom présenté aux utilisateurs dans la liste des applications — *Commandes*. |
| **Identifiant** | En minuscules : son connecteur, son menu et ses permissions portent ce nom. Il suit le nom tant qu'il n'est pas saisi, et il est refusé quand un connecteur ou un menu le porte déjà. |
| **Dans les autres langues** | Le nom dans chacune des autres langues de l'installation. Vide, le nom ci-dessus s'affiche. |

---

## 2 · Base \{#database\}

Trois cartes indiquent où se trouvent les données.

| Carte | Effet | Champs |
|---|---|---|
| **Une nouvelle base** | Créée sur le serveur PostgreSQL d'un pool d'administration : son compte, sa base et, au besoin, un compte en lecture seule. Son pool est ajouté. | **Pool d'administration** (un pool PostgreSQL autorisé à créer bases et comptes — `default` quand l'installation en dispose), **Base** et **Compte** (qui reprennent l'identifiant), **Mot de passe** (généré, modifiable), **Compte en lecture seule** (coché : son nom, `<base>_read` par défaut, et son mot de passe). |
| **Un pool existant** | L'application travaille sur un pool de l'installation. Sur un pool PostgreSQL, sa base est créée si elle manque ; sinon elle est utilisée telle quelle. | **Pool** ; sur PostgreSQL, **Sa base** — *La créer si elle manque* : la base et le compte que nomme son adresse, avec son mot de passe, sur le même serveur que le **Pool d'administration** choisi en dessous, avec un compte en lecture seule si besoin. |
| **Une autre base** | Oracle, SQL Server, Db2… : un nouveau pool sur cette base, saisi dans le formulaire de la page Pools — base de données, compte, schémas, liens de base, réglages fins — avec **Tester la connexion**. Ses tables sont lues ou créées. | **Nom du pool** (qui reprend l'identifiant), puis le formulaire du pool. |

La même création depuis **Liberty Next → Administrer → Pools** est décrite dans [Une nouvelle base](./connectors.md#new-database).

---

## 3 · Tables \{#tables\}

Les tables de l'application sont listées à gauche, chacune avec son origine (*nouvelle*, *d'un fichier*, *dans la base*), son nombre de colonnes et sa clé ; la table choisie se modifie à côté de la liste. Trois boutons sous la liste ajoutent une table.

| Bouton | La table |
|---|---|
| **Nouvelle table** | Demande son nom dans la base (en minuscules), puis démarre vide : ses colonnes se saisissent ici. |
| **D'un fichier…** | Un fichier `xlsx` ou `csv` : la première ligne nomme les colonnes, quelques lignes en déduisent le type. La première colonne devient la clé quand toutes ses valeurs sont présentes et distinctes. **Ses lignes** — *Charger les lignes de …* — charge toutes les lignes une fois la table créée (toutes ou aucune). |
| **De la base…** | Proposé avec **Un pool existant** : une table de ce pool, son schéma puis la table, lue telle que la base la décrit — **La lire**. Son nom, ses colonnes et leurs types sont repris ; elle n'est jamais créée. |

**Retirer** sort une table de l'application ; la liste d'une autre table qui la lisait disparaît avec elle.

### Les réglages d'une table \{#table\}

| Champ | Description |
|---|---|
| **Table** | Son nom dans la base. Non modifiable pour une table lue dans la base. |
| **Libellé**, **Libellé** dans chaque autre langue | Le nom donné par l'écran et le menu. |
| **Ses lignes** | Table reprise d'un fichier : chargement de ses lignes une fois la table créée. |
| **Schéma** | Table lue dans la base : le schéma où elle a été lue. |

### Ses colonnes \{#columns\}

Une ligne par colonne ; **+ une colonne** en ajoute une, la corbeille en retire une.

| Colonne | Description |
|---|---|
| **Colonne** | Son nom dans la base : lettres minuscules, chiffres et `_`. |
| **Libellé**, **Libellé** dans chaque autre langue | Le nom affiché par la grille et la fiche. Vide : le nom, rendu lisible. |
| **Type** | *Texte*, *Nombre entier*, *Grand nombre entier*, *Nombre décimal*, *Date*, *Date et heure*, *Oui / non*, *Texte long*. |
| **Taille** | La longueur d'un texte (`255`), les chiffres et décimales d'un nombre décimal (`15,2`). |
| **Clé** | Fait partie de la clé de la table. Une table sans clé reçoit une grille et un formulaire d'ajout : une ligne n'y est plus modifiée ensuite. |
| **Obligatoire** | Une valeur doit être saisie. |
| **Liste** | Les valeurs admises : une autre table de l'application (sa clé fournit la valeur), ou **Valeurs…** saisies ici (`ouverte, fermée`). |

Une table lue dans la base garde ses noms et ses types, que la base connaît déjà : seuls ses libellés, sa clé et ses listes se règlent ici.

---

## 4 · Écrans \{#screens\}

Une carte par table, cochée par défaut : *une grille et son formulaire, 5 colonnes*. Une table cochée reçoit un écran — sa grille et sa fiche, avec toutes les colonnes, les clés en premier — et une entrée de menu. Une table décochée reçoit quand même ses instructions de lecture et d'écriture et ses libellés, pour qu'une liste d'une autre table puisse la lire.

---

## 5 · Menu \{#menu\}

Le menu porte le nom de l'application. Il contient une entrée par écran, dans l'ordre fixé ici — **Monter** / **Descendre** sur chaque ligne —, chacune **En haut** ou dans un dossier. **Un dossier** en ajoute un, dont le nom se saisit dans chaque langue. Un dossier qu'aucune entrée n'utilise n'est pas créé. Sans écran coché, le menu est créé vide.

Les personnes autorisées à ouvrir l'application ne se règlent pas ici, mais dans **Liberty Next → Administrer → Accès**, où un rôle peut ouvrir plusieurs applications — voir [Rôles et permissions](./build/secure/roles-and-permissions.md).

---

## 6 · Créer \{#create\}

Avant l'exécution, l'étape présente les points à corriger — chaque ligne ouvre son étape — et ce que **Créer** va faire, une ligne par étape. **Créer**, dans l'en-tête de la page, les exécute l'une après l'autre :

| Étape | Quand |
|---|---|
| *Base orders et son compte orders* | **Une nouvelle base**. |
| *La base de …, si elle manque* | **Un pool existant** avec *La créer si elle manque*. |
| *Pool orders, connecteur et menu orders* | Toujours : le pool de l'application (s'il n'existe pas), son connecteur et son menu — chaque fichier d'abord gardé dans l'[historique de la configuration](./configuration/config-history.md) —, puis la configuration est rechargée. |
| *Table orders créée (5 colonnes)* | Chaque nouvelle table et chaque table reprise d'un fichier. |
| *Lignes de customers.xlsx chargées dans customers* | Une table reprise d'un fichier dont les lignes sont à charger. |
| *orders : sa lecture · ajout · modification · suppression, libellés, écran et entrée de menu* | Chaque table : ses instructions, ses entrées de dictionnaire (dont ses listes) et, si elle est cochée, son écran et son entrée de menu. |

<svg viewBox="0 0 1200 254" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nac-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nac-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nac-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nac-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="224" rx="14" fill="url(#nac-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUI EST FAIT, ÉTAPE PAR ÉTAPE</text>
  <text x="244" y="70" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="70" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Base orders et son compte orders</text>
  <text x="264" y="85" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">4 instruction(s) exécutée(s)</text>
  <text x="244" y="106" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="106" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Pool orders, connecteur et menu orders</text>
  <text x="244" y="129" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="129" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Table orders créée (5 colonnes)</text>
  <text x="244" y="152" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">✓</text>
  <text x="264" y="152" fill="#4ade80" fontSize="10" fontFamily="system-ui, sans-serif">Lignes de customers.xlsx chargées dans customers</text>
  <text x="264" y="167" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">212 ligne(s) chargée(s)</text>
  <text x="244" y="188" fill="#4a9eff" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">●</text>
  <text x="264" y="188" fill="#4a9eff" fontSize="10" fontFamily="system-ui, sans-serif">orders : sa lecture · ajout · modification · suppression, libellés, écran et entrée de menu</text>
  <text x="244" y="211" fill="#64748b" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">○</text>
  <text x="264" y="211" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">items : sa lecture · ajout · modification · suppression, libellés, écran et entrée de menu</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fait</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec ce que dit le serveur</text>
  <line x1="200" y1="77.0" x2="242" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nac-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En cours</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un appel à la fois</text>
  <line x1="200" y1="207.0" x2="242" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nac-arrow)"/>
  <rect x="1000" y="181" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="196" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En attente</text>
  <text x="1010" y="209" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un échec arrête la suite</text>
  <line x1="1000" y1="198.0" x2="774.0" y2="207" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nac-arrow)"/>
</svg>

Chaque ligne affiche son état pendant l'exécution — faite (avec la réponse du serveur : *4 instruction(s) exécutée(s)*, *212 ligne(s) chargée(s)*), en cours, en attente — et la bande compte les étapes faites. Pendant l'exécution, les autres étapes montrent ce qui a été demandé et ne sont plus modifiables.

Une étape en échec arrête l'exécution, avec le message du serveur. Ce qui a été fait avant est conservé et rappelé — *Arrêté. Fait avant et conservé (rien n'est défait) : …* — ; la suite n'est pas exécutée. Dès que la base de l'application (pool, connecteur et menu) est en place, **Ouvrir dans le Studio** est proposé, même après un échec, pour terminer le travail dans le Studio.

Quand toutes les étapes sont faites — *Commandes est prête.* —, **Ouvrir dans le Studio** ouvre la nouvelle application sur sa carte.

---

## Accès \{#access\}

La page est réservée aux superutilisateurs et aux développeurs, comme le reste de l'espace **Liberty Next** ; un développeur ne crée pas d'application sur l'un des pools propres à Liberty — voir [Développeurs](build/secure/developers.md). La nouvelle application apparaît ensuite dans la liste des applications des utilisateurs dont les rôles donnent accès à ses entrées de menu.

---

## Conseils & bonnes pratiques \{#tips\}

- Partir d'un tableur que l'équipe tient déjà : **D'un fichier…** donne les colonnes et leurs types, et *Charger les lignes* reprend les données dans la même exécution.
- Régler la **Liste** de chaque colonne dès cette page : elle devient la liste déroulante de la fiche et le filtre de la grille.
- Donner une clé à chaque table modifiée ; une table sans clé n'accepte que de nouvelles lignes.
- Pour un seul écran sur une table qui existe déjà, l'[Assistant de création d'écran](./build/screen-assistant.md) est plus rapide.
- Après Créer, vérifier l'application dans le [Studio](./studio.md#studio) et l'attribuer à un rôle dans **Accès**.

---

## Voir aussi

- [Vue d'ensemble et Studio](./studio.md) — l'application vue d'un bloc et modifiée sur place.
- [Connecteurs](./connectors.md#pools) — les pools et les bases qu'ils atteignent.
- [Structure d'une table](./table-structure.md) — les colonnes d'une table modifiées par la suite.
- [Applications](./apps/overview.md) — ce qui compose une application.
