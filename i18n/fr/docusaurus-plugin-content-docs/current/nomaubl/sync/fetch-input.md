---
title: Documents à traiter
description: "La page Documents à traiter de NomaUBL — traiter par étapes ce qui attend NomaUBL : le dossier d'entrée d'un modèle, les tâches BI Publisher de JD Edwards pas encore prises, les dossiers surveillés (un dossier, une période, un fichier, remplacement ou non, essai à blanc) et les factures reçues sur la plateforme, avec les options de traitement et une ligne de résultat par document."
keywords: [NomaUBL, synchronisation, documents à traiter, récupération des entrées, lot, BI Publisher, BIP, dossier d'entrée, dossiers surveillés, rattrapage, factures reçues, essai à blanc, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Documents à traiter

**Synchronisation → Documents à traiter** traite ce qui attend NomaUBL : les fichiers du dossier d'entrée d'un modèle, les tâches BI Publisher de JD Edwards pas encore prises, ce qui est nouveau dans les [dossiers surveillés](../management/watched-folders.md) et les factures reçues sur la plateforme. Chaque document retenu suit la même chaîne que [Traitement → Extraire et traiter](../processing/extract-and-process.md) — mode, validation, archivage, envoi à la plateforme ; cette page décrit ce qui est propre à un traitement de plusieurs documents.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé —, sauf la source BI Publisher, qui lit JD Edwards.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 380" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="fin-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="fin-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="fin-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="fin-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="330" rx="14" fill="url(#fin-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Documents à traiter</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Fichiers, tâches BI Publisher, factures reçues</text>
  <rect x="240" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="97" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="269" y="100" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DEPUIS</text>
  <text x="250" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Le dossier du modèle</text>
  <rect x="382" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="398" cy="97" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="411" y="100" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MODÈLE</text>
  <text x="392" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="392" y="132" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">XML</text>
  <rect x="524" y="80" width="132" height="60" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <circle cx="540" cy="97" r="7" fill="none" stroke="#c084fc" strokeWidth="1.2"/>
  <text x="553" y="100" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DOCUMENTS</text>
  <text x="534" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">2 sur 3 choisies</text>
  <text x="534" y="132" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">/data/in/invoices</text>
  <rect x="666" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="682" cy="97" r="7" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="695" y="100" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="676" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO · envoyer à la plate…</text>
  <text x="676" y="132" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Durées</text>
  <rect x="808" y="80" width="132" height="60" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="824" cy="97" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="837" y="100" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="818" y="118" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">pas encore lancé</text>
  <line x1="372" y1="110.0" x2="382" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <line x1="514" y1="110.0" x2="524" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <line x1="656" y1="110.0" x2="666" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <line x1="798" y1="110.0" x2="808" y2="110.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fin-flow)"/>
  <rect x="952" y="98" width="128" height="26" rx="5" fill="url(#fin-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1016.0" y="114.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Traiter 2 sélectionné(s)</text>
  <rect x="240" y="160" width="840" height="170" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="254" y="174" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="281.5" y="188.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Lister</text>
  <text x="314" y="189" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/data/in/invoices</text>
  <rect x="254" y="208" width="812" height="24" rx="5" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="215" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="281" y="224" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="224" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FICHIER</text>
  <rect x="254" y="236" width="812" height="24" rx="5" fill="rgba(74,158,255,0.06)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="243" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M266.5,248.5 L268.8,250.8 L272.8,246" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="281" y="252" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="252" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV_2026_00123.xml</text>
  <rect x="254" y="264" width="812" height="24" rx="5" fill="rgba(74,158,255,0.06)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="271" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M266.5,276.5 L268.8,278.8 L272.8,274" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="281" y="280" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="280" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV_2026_00124.xml</text>
  <rect x="254" y="292" width="812" height="24" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="264" y="299" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="281" y="308" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="290" y="308" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">CN_2026_00017.xml</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Depuis</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">quatre sources, en cartes</text>
  <line x1="200" y1="97.0" x2="240" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lister</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les fichiers du dossier du modèle</text>
  <line x1="200" y1="197.0" x2="254" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cocher pour traiter</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les autres restent dans le dossier</text>
  <line x1="200" y1="277.0" x2="269" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="1110" y="40" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1120" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque étape dit où elle en est</text>
  <text x="1120" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic l'ouvre</text>
  <line x1="1110" y1="57.0" x2="732.0" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="1110" y="160" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1120" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Traiter … sélectionné(s)</text>
  <text x="1120" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmation, réponse quand tout est fait</text>
  <line x1="1110" y1="177.0" x2="1040" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
  <rect x="1110" y="240" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1120" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Résultat</text>
  <text x="1120" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">traités, en échec, une ligne par document</text>
  <line x1="1110" y1="257.0" x2="874.0" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fin-arrow)"/>
</svg>

---

## Les étapes \{#stages\}

La page se lit comme un bandeau d'étapes ; chacune résume où elle en est, et un clic sur une étape l'ouvre en dessous. Le choix d'une source mène au modèle, le choix d'un modèle aux documents.

| Étape | Contenu |
|---|---|
| **Depuis** | La source, choisie parmi quatre cartes — voir [Sources](#sources). |
| **Modèle** | Le modèle de document : une carte par modèle de type *document*, avec sa source (`XML`, `UBL`, `PDF`…) et sa description. Pour BI Publisher, la première carte est *le modèle de chaque tâche*. |
| **Documents** | **Lister** et les fichiers ou tâches trouvés, cochés pour être traités ; l'étape indique le nombre retenu sur le total et le dossier lu. |
| **Options** | La façon dont chaque document est traité — voir [Options](#options). |
| **Résultat** | *pas encore lancé*, puis *n traité(s), n en échec sur n* — voir [Résultat](#result). |

**Traiter … sélectionné(s)**, au bout du bandeau, demande *Traiter n entrée(s) avec … ? NomaUBL répond quand tout est fait.*, puis traite les documents retenus l'un après l'autre.

---

## Sources \{#sources\}

| Source | Ce qui est listé |
|---|---|
| **Le dossier du modèle** | Les fichiers `.xml` en attente dans le dossier d'entrée du modèle choisi. |
| **Tâches BI Publisher** | Les tâches BI Publisher de JD Edwards pas encore prises. |
| **Dossiers surveillés** | Les dossiers que surveille NomaUBL : ce qui y est nouveau, listé ou traité tout de suite — voir [Dossiers surveillés](#watched-folders). |
| **Reçues de la plateforme** | Les factures reçues par la plateforme pour la société, téléchargées et traitées. |

### Le dossier du modèle \{#source-folder\}

L'étape **Documents** liste les fichiers `.xml` du dossier d'entrée du modèle (`dirInput` des [paramètres globaux](../configuration/system/global.md), un dossier par modèle) dès que le modèle est choisi ; **Lister** relit le dossier, tout comme la fin d'un traitement. Chaque fichier est candidat : décocher ceux à garder pour plus tard.

### Tâches BI Publisher \{#source-bip\}

**Jours en arrière** limite la liste aux tâches des derniers jours — vide, c'est le champ *BIP Lookback (days)* des [paramètres globaux](../configuration/system/global.md#bip-print-queue) qui s'applique —, puis **Lister** affiche chaque tâche avec son fichier, son serveur, son modèle et sa date de fin. Seules les tâches postérieures au repère de chaque serveur d'exécution sont listées : une tâche déjà prise ne revient pas. Le modèle est soit un modèle de document, soit *le modèle de chaque tâche* : NomaUBL oriente alors chaque tâche selon son rapport, comme son planificateur.

:::info[Spécifique à JDE]
La source BI Publisher lit les tables BI Publisher de JD Edwards (la file d'impression). Après traitement, NomaUBL marque chaque tâche comme prise dans JD Edwards, selon ses paramètres, et avance le repère du serveur : la liste suivante commence après les tâches traitées. Ce que recouvrent *entrée*, *sortie* et *les deux* : [Extraction BIP](../extract/extract-bip.md).
:::

### Reçues de la plateforme \{#source-received\}

**Récupérer les factures reçues** demande *Télécharger les factures reçues de la plateforme et les traiter ?*, puis télécharge les factures fournisseur reçues par la plateforme depuis la dernière récupération — une facture déjà connue de NomaUBL est ignorée — et passe chacune dans le traitement UBL des factures reçues. L'étape **Résultat** affiche le journal de l'exécution. La même récupération s'exécute sur planification avec la tâche *Factures reçues* des [Tâches planifiées](./scheduled-jobs/overview.md), et en ligne de commande avec [`-fetch-received`](../management/command-line.md).

---

## Dossiers surveillés \{#watched-folders\}

Avec la source **Dossiers surveillés**, le bandeau compte deux étapes, **Depuis** et **Passage**. Le passage parcourt les dossiers tels qu'enregistrés dans [Paramètres → Dossiers surveillés](../management/watched-folders.md) ; ses champs valent pour ce seul passage et ne sont jamais enregistrés.

<svg viewBox="0 0 1200 352" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="fws-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="fws-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="fws-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="fws-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="760" height="312" rx="14" fill="url(#fws-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="30" width="200" height="56" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="47" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="269" y="50" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DEPUIS</text>
  <text x="250" y="68" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Dossiers surveillés</text>
  <rect x="460" y="30" width="240" height="56" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <circle cx="476" cy="47" r="7" fill="none" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="489" y="50" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PASSAGE</text>
  <text x="470" y="68" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">liste ce qui serait pris…</text>
  <line x1="440" y1="58.0" x2="460" y2="58.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#fws-flow)"/>
  <text x="240" y="114" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOSSIER</text>
  <rect x="240" y="120" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Tous les dossiers</text>
  <text x="484" y="114" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DEPUIS (FACULTATIF)</text>
  <rect x="484" y="120" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494" y="134.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">aaaa-MM-jj</text>
  <text x="648" y="114" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JUSQU'AU (FACULTATIF)</text>
  <rect x="648" y="120" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="658" y="134.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2026-11-25</text>
  <text x="240" y="172" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UN FICHIER (FACULTATIF)</text>
  <rect x="240" y="178" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="192.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">INV_2026_00123.pdf</text>
  <text x="484" y="172" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REMPLACEMENT</text>
  <rect x="484" y="178" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494" y="192.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Selon chaque dossier</text>
  <rect x="678" y="178" width="94" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.0" y="192.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Essai à blanc</text>
  <rect x="780" y="178" width="134" height="22" rx="5" fill="url(#fws-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="847.0" y="192.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Parcourir et traiter</text>
  <rect x="240" y="214" width="134" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="307.0" y="228.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Définir les dossiers</text>
  <rect x="240" y="250" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">#</text>
  <text x="284" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOSSIER</text>
  <text x="454" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODÈLE</text>
  <text x="544" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TROUVÉS</text>
  <text x="608" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOUVEAUX</text>
  <text x="678" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉJÀ PRIS</text>
  <text x="764" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRAITÉS</text>
  <text x="834" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EN ÉCHEC</text>
  <text x="900" y="267.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERREUR</text>
  <rect x="240" y="282" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="284" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">/data/in/invoices</text>
  <text x="454" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="544" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="608" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="678" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <text x="764" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="834" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <text x="900" y="298.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un dossier ou tous</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">#n – dossier → modèle</text>
  <line x1="200" y1="127.0" x2="240" y2="131" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rattrapage</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Jusqu'au ou Un fichier</text>
  <line x1="200" y1="207.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par dossier</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">trouvés, nouveaux, traités…</text>
  <line x1="200" y1="307.0" x2="240" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fenêtre du passage</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dates en aaaa-MM-jj</text>
  <line x1="1000" y1="117.0" x2="798" y2="131" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="1000" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Essai à blanc d'abord</text>
  <text x="1010" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">puis Parcourir et traiter</text>
  <line x1="1000" y1="189.0" x2="914" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
  <rect x="1000" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Remplacement, ce passage</text>
  <text x="1010" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jamais enregistré</text>
  <line x1="1000" y1="257.0" x2="574" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fws-arrow)"/>
</svg>

| Champ | Description |
|---|---|
| **Dossier** | *Tous les dossiers* ou l'un d'eux, présenté sous la forme `#1 – /data/in/invoices → invoices` (numéro, dossier, modèle). |
| **Depuis (facultatif)** | Une date (`aaaa-MM-jj`) qui élargit la fenêtre de chaque dossier pour ce passage ; vide, chaque dossier garde sa propre fenêtre. La date du dernier passage des dossiers avance quand même. |
| **Jusqu'au (facultatif)** | Une date (`aaaa-MM-jj`) : seuls les fichiers jusqu'à la fin de ce jour sont pris — un [rattrapage](../management/watched-folders.md#catch-up). La date du dernier passage des dossiers reste inchangée. |
| **Un fichier (facultatif)** | Un nom de fichier ou un motif (`INV_2026*.pdf`), sans chemin, conforme au masque du dossier : seul ce fichier est pris — de nouveau si le remplacement s'applique. C'est aussi un rattrapage. |
| **Remplacement** | *Selon chaque dossier* (par défaut), *Remplacer* ou *Ne pas remplacer* : les factures déjà traitées sont reprises ou non, quel que soit le réglage de chaque dossier, pour ce seul passage. |

- **Essai à blanc** liste ce qui serait pris sans rien traiter.
- **Parcourir et traiter** demande *Parcourir maintenant les dossiers surveillés et traiter ce qui y est nouveau ?*, puis lance le passage en arrière-plan dans NomaUBL ; la page le suit jusqu'à la fin.

Le résultat donne une ligne par dossier — **N°**, **Dossier**, **Modèle**, **Trouvés**, **Nouveaux**, **Déjà pris**, **Traités**, **En échec**, **Erreur** — puis le journal NomaUBL du passage ; *n traité(s), n en échec* le résume, *Essai à blanc : rien n'a été traité.* après un essai. **Définir les dossiers** ouvre le paramétrage des dossiers. La façon dont un passage prend, convertit et traite les fichiers : [Déroulement d'une exécution](../management/watched-folders.md#how-a-run-works).

---

## Options \{#options\}

Les options valent pour tous les documents du traitement. Pour traiter certains documents avec d'autres options, relancer la page une seconde fois.

| Champ | Valeurs | Description |
|---|---|---|
| **Mode** | *Auto*, *Single*, *Burst*, *UBL* | Modèle XML seulement. `AUTO` laisse NomaUBL décider ; `SINGLE` et `BURST` imposent la stratégie de sortie correspondante ; `UBL` ne produit que l'UBL. Voir [Modes (source XML)](../processing/document.md#modes-source-xml). |
| **Envoyer à la plateforme** | *selon les paramètres*, *non* ; sur un modèle UBL, aussi *oui* | *selon les paramètres* suit le [type de document](../configuration/system/document-types.md) ; *non* n'envoie jamais ; *oui* impose l'envoi d'un modèle UBL. |
| **Langue** | texte | BI Publisher seulement : la langue BIP à prendre (`FR`) ; vide, toutes les langues. |
| **Extraire** | *entrée*, *sortie*, *les deux* | BI Publisher seulement : le XML source, les fichiers de sortie, ou les deux. |
| **Valider seulement** | case à cocher | Modèle UBL seulement : l'UBL est validé, rien n'est envoyé. |
| **Remplacer l'existant** | case à cocher | Une facture déjà présente dans NomaUBL est importée de nouveau et écrasée ; décochée, elle est ignorée. |
| **Durées** | case à cocher, cochée | La durée de chaque étape est inscrite au journal de traitement. |

L'étape **Options** les résume — `AUTO · envoyer à la plateforme : selon les paramètres`, *Durées*.

---

## Résultat \{#result\}

Pendant le traitement, l'étape **Résultat** indique *Traitement — NomaUBL répond quand tout est fait…*. Elle affiche ensuite *n traité(s), n en échec sur n.* et une ligne par document :

| Colonne | Description |
|---|---|
| **Fichier** | Le fichier ou la tâche BI Publisher. |
| **Résultat** | `OK` ou `KO`. |
| **Statut** | Le statut attribué, son message, ou l'erreur. |

Une ligne se déplie sur son journal — **Niveau**, **Module**, **Message** — ou sur ses anomalies de validation. Un document est en échec quand son journal contient une ligne `ERROR` ou `FATAL` ; un avertissement ne compte pas.

---

## Accès

Le menu **Synchronisation** est réservé au rôle *Administrateur de la facturation électronique* (voir [Rôles](../configuration/security/roles.md)). Traiter des documents, parcourir les dossiers surveillés et récupérer les factures reçues demandent en plus l'action **Lancer les traitements** (`integration.run`) dans le rôle NomaUBL de l'utilisateur.

---

## Conseils & bonnes pratiques

- **Lister d'abord, traiter ensuite.** La liste révèle un mauvais modèle ou un dossier vide avant tout traitement.
- **Décocher plutôt que supprimer.** Un fichier décoché reste dans le dossier et revient à la liste suivante ; une suppression dans le dossier est définitive.
- **Un rejeu n'envoie pas deux fois.** Cocher un document déjà traité, même avec *Remplacer l'existant*, est sans risque : une facture déjà envoyée et en attente de la plateforme (`9903`, `9906`), ou déjà traitée par elle, est ignorée et son journal en donne la raison. Voir [Nouvelle exécution de la source](../application/invoices.md#source-rerun).
- **Essai à blanc sur les dossiers surveillés.** Il montre ce qu'un passage prendrait avant toute conversion.
- **Rattraper sans déplacer le repère.** *Jusqu'au* et *Un fichier* reprennent un jour manqué ou un PDF absent sans toucher à la date du dernier passage des dossiers ni à leur réglage.
- **Confier les exécutions sans surveillance au planificateur.** Les mêmes sources s'exécutent sur planification comme lots des [Tâches planifiées](./scheduled-jobs/overview.md) — *BI Publisher (JD Edwards)*, *Le dossier du modèle*, *Les dossiers surveillés*.
