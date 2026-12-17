---
title: Traiter
description: "Traiter de NomaUBL : passer un fichier, ou un appel de connecteur, par un modèle de document — spool XML (XSL → UBL), PDF texte, UBL 2.1 déjà formé ou connecteur —, par étapes (Modèle, Fichier, Options, Résultat), les fichiers du serveur restant dans les dossiers propres à NomaUBL."
keywords: [NomaUBL, traitement, document, XML, UBL, source, idPattern, cbc:ID, AUTO, SINGLE, BURST, validation seule, envoi PA, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Traiter

La page **Traiter** est le point d'entrée unique du traitement dans NomaUBL. Elle exécute un document sur un fichier source — ou sur un appel de connecteur — et :

1. lit la propriété `source` du modèle (`XML` ou `UBL`) ;
2. aiguille vers le pipeline correspondant — transformation XSL pour les spools XML, validation directe pour les factures déjà au format UBL ;
3. valide avec XSD + Schematron, enregistre en base, et (selon l'option *Envoyer à la plateforme*) dépose sur la Plateforme Agréée ou s'arrête sur un statut local.

Accès : **Traitement → Traiter**. Le travail se fait par étapes — **Modèle**, **Fichier** (ou **Paramètres** de l'appel d'un connecteur), **Options**, **Résultat** —, chacune résumant son contenu ; les options suivent le modèle choisi. Une seule page, une seule route REST (`POST /api/process`), une seule commande CLI (`-process`).

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé.

---

## Choix de la source

La première décision d'un document est sa **Source**. Elle se définit dans **[l'éditeur de documents](../management/documents.md#source) → étape Source → champ Source** et elle est lue ici :

| Source | Quand la choisir | Ce qui s'exécute |
|---|---|---|
| **XML** | Spool XML provenant de tout ERP qui demande une transformation vers UBL. Sortie BIP JDE, XML dérivé d'IDoc SAP, XML issu d'une saved-search NetSuite, exports d'ERP personnalisés. | Transformation XSL → UBL 2.1 → XSD + Schematron → BDD → dépôt PA optionnel. La page propose le *Mode* (AUTO / SINGLE / BURST / UBL) et *Envoyer à la plateforme*. |
| **UBL** | Le fichier est déjà une facture UBL 2.1 (l'ERP émet de l'UBL nativement, ou le fichier provient d'une PA en aval au format UBL). | Lecture de la facture, extraction de `(doc, dct, kco)` depuis `cbc:ID`, validation, enregistrement, dépôt optionnel. La page propose *Valider seulement* et *Envoyer à la plateforme*. |
| **PDF** | Un PDF texte issu de n'importe quel système, sans export XML ni UBL disponible. | Le PDF est converti en XML à plat selon les réglages d'[extraction PDF](../management/documents.md#extraction-pdf) du modèle, puis suit le pipeline XML. La page propose le même *Mode* et *Envoyer à la plateforme* qu'en XML ; le sélecteur de fichier accepte les `.pdf`. Sur un document à source **XML**, un PDF JD Edwards balisé est aussi accepté : il est converti avec la *JDE invoice key* du document et le manifeste de son [dossier surveillé](../management/watched-folders.md) — voir [PDF vers XML](./pdf-to-xml.md#jde-pdf). |

Chaque modèle est présenté avec sa source (*XML*, *PDF*, *UBL*) ; une fois le modèle choisi, les autres étapes le suivent. Un modèle **connecteur** remplace le fichier par les **Paramètres** de son appel.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 372" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="proclf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="proclf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="proclf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="proclf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="342" rx="14" fill="url(#proclf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Traiter</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Un fichier ou un appel de connecteur par un modèle</text>
  <rect x="240" y="84" width="150" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="270" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MODÈLE</text>
  <text x="250" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <line x1="390" y1="111" x2="398" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#proclf-flow)"/>
  <rect x="398" y="84" width="150" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="414" cy="101" r="7" fill="none" stroke="#c084fc" strokeWidth="1.4"/>
  <text x="428" y="105" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FICHIER</text>
  <text x="408" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00123.xml</text>
  <line x1="548" y1="111" x2="556" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#proclf-flow)"/>
  <rect x="556" y="84" width="150" height="54" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="572" cy="101" r="7" fill="none" stroke="#4ade80" strokeWidth="1.4"/>
  <text x="586" y="105" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="566" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO · envoi : selon</text>
  <text x="566" y="133" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Remplacer l'existant</text>
  <line x1="706" y1="111" x2="714" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#proclf-flow)"/>
  <rect x="714" y="84" width="150" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="730" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="744" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="724" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">pas encore lancé</text>
  <rect x="894" y="98" width="66" height="22" rx="5" fill="url(#proclf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="927.0" y="112.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Traiter</text>
  <rect x="240" y="152" width="720" height="190" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="172" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="254" y="202" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Mode</text>
  <rect x="420" y="190" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="204.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">AUTO  ▾</text>
  <text x="254" y="236" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Envoyer à la plateforme</text>
  <rect x="420" y="224" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="238.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">selon les paramètres  ▾</text>
  <rect x="420" y="261" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M422.5,266.5 L424.8,268.8 L428.8,264" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="437" y="270" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Remplacer l'existant</text>
  <rect x="420" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="437" y="292" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Réparer</text>
  <rect x="420" y="305" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="437" y="314" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Durées</text>
  <rect x="670" y="180" width="270" height="140" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="684" y="200" fill="#c084fc" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Fichier</text>
  <text x="684" y="222" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">▢ Un fichier de cet ordinateur</text>
  <text x="684" y="250" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">▣ Un fichier du serveur de NomaUBL</text>
  <rect x="684" y="260" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="694" y="274.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">invoices/FA-2026-00123.xml</text>
  <rect x="864" y="260" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="897.0" y="274.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Parcourir</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les étapes</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="200" y1="101.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proclf-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mode et envoi</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">selon paramètres, ou forcé</text>
  <line x1="200" y1="213.0" x2="420" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proclf-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Remplacer, réparer, durées</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Valider seulement : modèle UBL</text>
  <line x1="200" y1="297.0" x2="420" y2="278" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proclf-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Traiter</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">après confirmation</text>
  <line x1="1000" y1="101.0" x2="960" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proclf-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce poste ou le serveur</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dossiers de NomaUBL seulement</text>
  <line x1="1000" y1="247.0" x2="930" y2="271" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#proclf-arrow)"/>
</svg>

---

## Vue d'ensemble du pipeline

<svg viewBox="0 0 1000 540" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="pd-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="pd-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="pd-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="380" y="20" width="240" height="56" rx="10" fill="url(#pd-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Fichier source</text>
  <text x="500" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">choisi ou téléversé</text>
  <rect x="400" y="100" width="200" height="50" rx="10" fill="url(#pd-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="124" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ template.source</text>
  <text x="500" y="140" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">décision</text>
  <line x1="500" y1="76" x2="500" y2="100" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#pd-arrow)"/>
  <rect x="60" y="200" width="280" height="60" rx="10" fill="url(#pd-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="200" y="226" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Pipeline XML</text>
  <text x="200" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">XSL → UBL · AUTO / SINGLE / BURST / UBL</text>
  <rect x="660" y="200" width="280" height="60" rx="10" fill="url(#pd-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="800" y="226" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Pipeline UBL</text>
  <text x="800" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">lire cbc:ID · valider · enregistrer</text>
  <path d="M 400 130 L 200 130 L 200 200" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="270" y="122" fontSize="10" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">XML</text>
  <path d="M 600 130 L 800 130 L 800 200" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="730" y="122" fontSize="10" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">UBL</text>
  <rect x="380" y="300" width="240" height="56" rx="10" fill="url(#pd-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="500" y="324" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">✅ Validation</text>
  <text x="500" y="340" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">XSD + Schematron</text>
  <line x1="200" y1="260" x2="380" y2="305" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#pd-arrow)"/>
  <line x1="800" y1="260" x2="620" y2="305" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#pd-arrow)"/>
  <rect x="380" y="380" width="240" height="50" rx="10" fill="url(#pd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="500" y="402" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">💾 Enregistrement en base</text>
  <text x="500" y="420" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564231 + UHTMPL = modèle</text>
  <line x1="500" y1="356" x2="500" y2="380" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#pd-arrow)"/>
  <rect x="160" y="460" width="240" height="60" rx="10" fill="url(#pd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="280" y="484" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📡 Plateforme Agréée</text>
  <text x="280" y="502" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">Use settings · Force send</text>
  <rect x="600" y="460" width="240" height="60" rx="10" fill="url(#pd-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="720" y="484" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🏠 Statut local 99XX</text>
  <text x="720" y="502" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">Skip sending</text>
  <path d="M 380 410 L 280 410 L 280 460" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="335" y="402" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">envoi</text>
  <path d="M 620 410 L 720 410 L 720 460" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#pd-arrow)"/>
  <text x="675" y="402" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">arrêt</text>
</svg>

`replaceMode = Y` purge les cinq tables UBL (`F564231` / `F564233` / `F564234` / `F564235` / `F564236`) pour le triplet `(doc, dct, kco)` correspondant avant le re-traitement — comportement identique sur les chemins XML et UBL.

---

## Les étapes \{#stages\}

| Étape | Contenu |
|---|---|
| **Modèle** | Le modèle de document, choisi parmi ceux de NomaUBL (*Filtrer les modèles…*), chacun présenté avec sa source. |
| **Fichier** | **Un fichier de cet ordinateur** (envoyé) ou **Un fichier sur le serveur de NomaUBL** (**Parcourir** — voir [Les fichiers des serveurs de NomaUBL](#server-files)). Les envois XML sont copiés dans le répertoire de travail du modèle ; les envois UBL arrivent dans `<dirInput>/ubl/`. |
| **Paramètres** | Pour un modèle connecteur, à la place du fichier : les paramètres de son appel source. |
| **Options** | **Mode** — `AUTO` (défaut), `SINGLE`, `BURST` ou `UBL`, voir [Modes (source XML)](#modes-source-xml) ; non proposé pour un modèle UBL ou connecteur. **Envoyer à la plateforme** — *selon les paramètres* (défaut), *oui* (chaque document du traitement est envoyé comme si son type de document l'indiquait) ou *non*. **Valider seulement** — modèle UBL uniquement, voir [Modes (source UBL)](#modes-source-ubl). **Remplacer l'existant** — purge les cinq tables UBL pour le même `(doc, dct, kco)` et ré-importe proprement ; décoché, les lignes existantes sont conservées. **Réparer** — hors modèle UBL, voir [Réparation](#reparation). **Durées** — la durée de chaque étape dans le journal. |
| **Résultat** | *Traité sans erreur* ou *Traité avec des erreurs*, le statut atteint et les lignes du journal de NomaUBL. |

**Traiter** demande confirmation, puis attend la réponse de NomaUBL, qui arrive une fois le travail terminé.

---

## Modes (source XML)

| Mode | Sortie | Utilisation typique |
|---|---|---|
| **AUTO** | PDF ou UBL | Résout le mode applicable par document via *UBL Defaults → Document Type / BAR Routing*. Défaut recommandé en production — pratique quand un même spool XML mélange factures (résolues en `UBL`) et documents non-factures (résolus en `SINGLE` / `BURST`). |
| **SINGLE** | PDF | Génère l'intégralité du spool XML en un **PDF unique**. Utile pour les documents non-factures qui n'ont besoin que d'une mise en forme PDF. |
| **BURST** | PDF + index XML | Découpe le spool source sur une clé (typique des spools multi-documents), produit **un PDF par valeur de clé** et un **fichier d'index XML** qui décrit l'ensemble obtenu. L'index est utilisé par les applications tierces qui doivent dispatcher chaque document séparément. |
| **UBL** | UBL 2.1 + PDF | Exécute le XSL document vers UBL 2.1, valide, enregistre et (selon *Envoyer à la plateforme*) dépose. Réglage explicite recommandé une fois le routage *AUTO* validé pour un modèle. |

`AUTO` n'est *pas* un pipeline à part — il aiguille chaque document du XML source vers `SINGLE`, `BURST` ou `UBL` selon la configuration *Document Types*. Seule la branche `UBL` enchaîne validation, enregistrement et dépôt PA ; `SINGLE` / `BURST` produisent une sortie PDF et s'arrêtent là.

---

## Modes (source UBL)

| Mode | Ce qui s'exécute |
|---|---|
| *Valider seulement* décoché *(défaut)* | Lecture de la facture UBL, extraction de `(doc, dct, kco)` depuis `cbc:ID` (regex du modèle), validation XSD + Schematron, enregistrement dans `F564231` / `F564233` / `F564234` / `F564235` / `F564236`, écriture de l'événement de cycle de vie. *Envoyer à la plateforme* s'applique. |
| *Valider seulement* coché | Exécute XSD + Schematron uniquement. Aucune écriture en base, aucun dépôt PA. Le tableau de résultats affiche chaque erreur avec sévérité / source / règle / message — mêmes colonnes que la page [Erreurs d'intégration](../application/diagnostics/integration-errors.md). À utiliser comme contrôle rapide avant d'enregistrer le fichier en base ; [Valider uniquement](../ubl-tools/validate.md) fait de même pour tout fichier, facture par facture. |

**Aucune convention de nommage.** Le traitement UBL extrait `(doc, dct, kco)` du `cbc:ID` de la facture via l'expression régulière `idPattern` du modèle — les fichiers peuvent porter n'importe quel nom.

---

## Réparation \{#reparation\}

La **réparation** reconstruit les tables facture — en-tête, lignes, récapitulatif TVA et lignes de validation — d'un document qui les a perdues alors que sa **source archivée** et son **historique de statuts** sont intacts (la trace d'un remplacement interrompu en cours de route). Le document est régénéré depuis sa source avec le modèle choisi, comme lors d'un traitement normal, à quatre différences près :

- la ligne d'archive reste intacte — identifiant de transaction PA, indicateur d'envoi et source ;
- l'historique des statuts n'est ni purgé ni complété, et aucune règle de notification ne se déclenche, puisque la facture ne change pas d'état ;
- l'en-tête reconstruit reprend le statut, le motif et l'action du **dernier événement de l'historique qui correspond à un état réel** — le marqueur de retraitement `9912` est ignoré, si bien qu'un `200` `NON_TRANSMISE` réimprimé revient comme tel ;
- rien n'est envoyé à la PA, quel que soit le réglage *Envoyer à la plateforme*.

Un document sans aucun historique est traité normalement. La même réparation est disponible en ligne de commande avec `-process … --repair`.

---

## Les fichiers des serveurs de NomaUBL \{#server-files\}

Ce que les pages de traitement lisent ou écrivent sur les serveurs de NomaUBL reste dans les **dossiers propres à NomaUBL**, pour tout utilisateur — un super-utilisateur compris : la règle protège les serveurs.

- Le navigateur du serveur — sur les pages **Traitement** et **Extraction** et dans [PDF vers XML](./pdf-to-xml.md) — et un exemple lu sur le serveur dans l'[éditeur XSL](../ubl-tools/xsl-editor.md#sample) ou l'[éditeur de documents](../management/documents.md#sample) ne voient que les dossiers de l'environnement NomaUBL : son propre dossier et chaque dossier que nomment ses paramètres, les variables résolues comme NomaUBL les résout (`%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%`). Jamais le dossier au-dessus de l'environnement, ni ceux des autres environnements.
- Ce qu'écrit un téléchargement ou une extraction va dans l'un des **dossiers d'entrée** de NomaUBL — le dossier global, ou celui d'un document. Sans dossier d'entrée dans les paramètres de NomaUBL, la page le signale.
- Les pages **Serveur JDE**, en SFTP, ne lisent que le dossier que nomme la connexion SFTP des paramètres de NomaUBL ; un chemin relatif est lu à l'intérieur de celui-ci.

Un chemin hors de ces dossiers — ou qui contient `..` — est refusé, avec le motif.

---

## API REST

```http
POST /api/process
Content-Type: application/json

{
  "template":     "invoices",
  "file":         "/chemin/vers/fichier.xml",
  "mode":         "AUTO",            // source XML
  "validateOnly": false,             // source UBL
  "sendToPA":     "",                // UBL: "" | "Y" | "N"
  "noSend":       false,             // XML: désactive le dépôt
  "replaceMode":  false,             // les deux : purge avant ré-import
  "repairMode":   false              // les deux : reconstruction autour de l'archive et de l'historique
}
```

La réponse est diffusée sous forme d'une suite d'événements de log avec un marqueur de fin — même format des deux côtés. Une seule intégration côté client couvre donc les deux pipelines.

---

## CLI

```bash
nomaubl.sh process <config.json> <modèle> <fichierOuRépertoire> [type] [drapeaux]
```

Le CLI lit la propriété `source` du modèle dans `config-documents.json` et aiguille vers le pipeline correspondant. Voir [Command Line](../management/command-line.md) pour la liste complète des options.

---

## Accès \{#access\}

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent les pages de traitement ; NomaUBL applique aussi ses propres droits (la page **Process Document** de ses [rôles](../configuration/security/roles.md)), chaque appel étant fait au nom de l'utilisateur connecté.

---

## Conseils & bonnes pratiques

- **Choisir la bonne source au niveau du modèle, pas au moment de l'exécution.** `Source` se définit sur le document ; la page *Traiter* la lit simplement. Une définition unique dans l'[éditeur de documents](../management/documents.md) garantit la cohérence de tous les points d'entrée (cette page, *Fetch Input*, le CLI, le planificateur).
- **Utiliser *Valider seulement* avant l'enregistrement.** À l'import de fichiers UBL provenant d'un nouveau système amont, lancer d'abord *Valider seulement* pour faire remonter les échecs XSD / Schematron sans polluer la base.
- **`AUTO` en production, explicite pour le débogage.** Les modèles de production utilisent en général `AUTO` pour que la table des types de document pilote l'aiguillage par ligne. Lors du débogage d'un modèle isolé, repasser au mode `UBL` explicite rend la trace sans ambiguïté.
- **Remplacer l'existant purge cinq tables.** En-tête (`F564231`), lignes (`F564233`), TVA (`F564234`), cycle de vie (`F564235`) et erreurs de validation (`F564236`) — l'historique et les erreurs de l'exécution précédente n'interfèrent pas avec la nouvelle exécution.
- **Une nouvelle exécution n'envoie jamais une facture deux fois.** Une facture traitée par la plateforme, ou envoyée et encore en attente de sa réponse (`9903`, `9906`), est ignorée quel que soit le réglage **Remplacer l'existant** ; une facture jamais parvenue à la plateforme est traitée de nouveau. Voir [Nouvelle exécution de la source](../application/invoices.md#source-rerun).
- **Pour les exécutions par lots automatisées, préférer [Synchronisation → Fetch Input](../sync/fetch-input.md).** Cette page convient aux exécutions ad hoc d'un seul document ou spool. *Fetch Input* enchaîne le même pipeline sur plusieurs fichiers d'un coup, avec la configuration par modèle déjà appliquée.
