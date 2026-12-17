---
title: Extraire et traiter
description: "Extraire et traiter de NomaUBL : enchaîner une extraction (archive de NomaUBL, serveur JD Edwards, BI Publisher) et un traitement par un modèle de document en un seul clic, par étapes (Source, Facture, Modèle, Options, Résultat)."
keywords: [NomaUBL, traitement, extraction, enchaîné, archive, FTP, BIP, XML, UBL, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Extraire et traiter

La page **Extraire et traiter** exécute une **extraction** suivie d'un **traitement** en un seul clic. C'est l'équivalent de l'une des pages *Extraction* suivie de [Traiter](./document.md), avec les mêmes paramètres réunis sur une seule page.

Accès : **Traitement → Extraire et traiter**.

La page se déroule en **cinq étapes**, présentées en cartes en haut de la page : **Source** (provenance du fichier), **Facture** (laquelle), **Modèle**, **Options** et **Résultat**. Chaque carte résume son contenu ; une étape à laquelle il manque une valeur est signalée.

La partie extraction propose trois sources :

- **L'archive de NomaUBL** ([Extraction → Archive](../extract/extract-archive.md)) — le XML archivé de la facture (un modèle XML) ou son UBL (un modèle UBL), depuis les tables de NomaUBL, par clé documentaire.
- **Le serveur JD Edwards** ([Extraction → Serveur JDE](../extract/extract-ftp.md)) — la sortie XML d'un UBE, téléchargée du serveur JD Edwards en SFTP, par rapport / version / langue / travail.
- **BI Publisher** ([Extraction → BI Publisher](../extract/extract-bip.md)) — l'entrée ou la sortie d'une tâche BI Publisher, lue dans les tables de JD Edwards.

La partie traitement est [Traiter](./document.md) : le pipeline (transformation XML ou validation UBL directe) est sélectionné par la propriété `source` du document.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé — sauf pour la source BIP, qui est spécifique à JD Edwards.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 358" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="extrlf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="extrlf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="extrlf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="extrlf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="328" rx="14" fill="url(#extrlf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Extraire et traiter</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Depuis l'archive, le serveur JDE ou BI Publisher</text>
  <rect x="240" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="270" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="250" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">L'archive de NomaUBL</text>
  <line x1="346" y1="111" x2="352" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrlf-flow)"/>
  <rect x="352" y="84" width="106" height="54" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="368" cy="101" r="7" fill="none" stroke="#c084fc" strokeWidth="1.4"/>
  <text x="382" y="105" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="362" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">00123 · RI · 00001</text>
  <line x1="458" y1="111" x2="464" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrlf-flow)"/>
  <rect x="464" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="480" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="494" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MODÈLE</text>
  <text x="474" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <line x1="570" y1="111" x2="576" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrlf-flow)"/>
  <rect x="576" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="592" cy="101" r="7" fill="none" stroke="#4ade80" strokeWidth="1.4"/>
  <text x="606" y="105" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">OPTIONS</text>
  <text x="586" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO</text>
  <line x1="682" y1="111" x2="688" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#extrlf-flow)"/>
  <rect x="688" y="84" width="106" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="704" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="718" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="698" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">pas encore lancé</text>
  <rect x="832" y="98" width="128" height="22" rx="5" fill="url(#extrlf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="896.0" y="112.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Extraire et traiter</text>
  <rect x="240" y="152" width="720" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="172" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="254" y="210" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Document</text>
  <rect x="380" y="196" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="390" y="210.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">00123</text>
  <text x="254" y="242" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Type</text>
  <rect x="380" y="228" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="390" y="242.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">RI</text>
  <text x="254" y="274" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Société</text>
  <rect x="380" y="260" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="390" y="274.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">00001</text>
  <rect x="580" y="180" width="360" height="132" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="594" y="200" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Source</text>
  <rect x="592" y="214" width="336" height="28" rx="6" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="602" y="226" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">L'archive de NomaUBL</text>
  <text x="602" y="237" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">le XML ou l'UBL archivé de la facture</text>
  <rect x="592" y="246" width="336" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602" y="258" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Le serveur JD Edwards</text>
  <text x="602" y="269" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">la sortie XML d'un UBE, en SFTP</text>
  <rect x="592" y="278" width="336" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602" y="290" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">BI Publisher</text>
  <text x="602" y="301" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">l'entrée ou la sortie d'une tâche</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cinq étapes</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="200" y1="101.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrlf-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La facture</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">document, type et société</text>
  <line x1="200" y1="227.0" x2="380" y2="210" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrlf-arrow)"/>
  <rect x="20" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ou rapport, version, travail</text>
  <text x="30" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">serveur JD Edwards, BI Publisher</text>
  <line x1="200" y1="287.0" x2="380" y2="272" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrlf-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Extraire, puis traiter</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans le dossier d'entrée du modèle</text>
  <line x1="1000" y1="101.0" x2="960" y2="109" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrlf-arrow)"/>
  <rect x="1000" y="214" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois sources</text>
  <text x="1010" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">archive, serveur JDE, BI Publisher</text>
  <line x1="1000" y1="231.0" x2="928" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#extrlf-arrow)"/>
</svg>

---

## Vue d'ensemble du pipeline

<svg viewBox="0 0 1000 760" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ep-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="ep-arrow-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#f87171"/></marker>
    <marker id="ep-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ep-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="ep-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="ep-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="ep-g-red" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#f87171" stopOpacity="0.16"/><stop offset="100%" stopColor="#f87171" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="405" y="20" width="190" height="50" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="50" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Extraire &amp; Traiter</text>
  <rect x="410" y="100" width="180" height="50" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="124" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Source</text>
  <text x="500" y="140" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">décision</text>
  <line x1="500" y1="70" x2="500" y2="100" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ep-arrow)"/>
  <rect x="40" y="190" width="220" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="214" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📦 Extraction d'archive</text>
  <text x="150" y="232" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564230 / F564231</text>
  <rect x="380" y="190" width="240" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="214" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🌐 Extraction FTP</text>
  <text x="500" y="232" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">serveur SFTP</text>
  <rect x="740" y="190" width="220" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="850" y="214" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🖨 Extraction BIP</text>
  <text x="850" y="232" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">file d'impression JDE</text>
  <path d="M 410 130 L 150 130 L 150 190" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="280" y="122" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Archive</text>
  <line x1="500" y1="150" x2="500" y2="190" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#ep-arrow)"/>
  <text x="510" y="172" fontSize="9" fill="#4a9eff" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">FTP</text>
  <path d="M 590 130 L 850 130 L 850 190" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="720" y="122" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">BIP</text>
  <rect x="380" y="290" width="240" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="314" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Fichier extrait</text>
  <text x="500" y="332" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">dans dirInput/template/</text>
  <line x1="150" y1="250" x2="380" y2="295" stroke="#4a9eff" strokeWidth="1.3" markerEnd="url(#ep-arrow)"/>
  <line x1="500" y1="250" x2="500" y2="290" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#ep-arrow)"/>
  <line x1="850" y1="250" x2="620" y2="295" stroke="#4a9eff" strokeWidth="1.3" markerEnd="url(#ep-arrow)"/>
  <rect x="410" y="380" width="180" height="50" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="402" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Extraction OK ?</text>
  <text x="500" y="420" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">décision</text>
  <line x1="500" y1="350" x2="500" y2="380" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ep-arrow)"/>
  <rect x="40" y="380" width="220" height="50" rx="10" fill="url(#ep-g-red)" stroke="#f87171" strokeWidth="1.4"/>
  <text x="150" y="402" fill="#f87171" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⛔ Arrêt</text>
  <text x="150" y="420" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">traitement ignoré</text>
  <line x1="410" y1="405" x2="260" y2="405" stroke="#f87171" strokeWidth="1.4" markerEnd="url(#ep-arrow-red)"/>
  <text x="335" y="397" fontSize="9" fill="#f87171" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Non</text>
  <rect x="410" y="460" width="180" height="50" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="6 3"/>
  <text x="500" y="482" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Source du document</text>
  <text x="500" y="500" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">décision</text>
  <line x1="500" y1="430" x2="500" y2="460" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ep-arrow)"/>
  <text x="510" y="448" fontSize="9" fill="#4a9eff" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">Oui</text>
  <rect x="100" y="550" width="280" height="60" rx="10" fill="url(#ep-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="240" y="576" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Process Document (XML)</text>
  <text x="240" y="594" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">SINGLE / BURST / UBL / AUTO</text>
  <rect x="620" y="550" width="280" height="60" rx="10" fill="url(#ep-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="760" y="576" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Process Document (UBL)</text>
  <text x="760" y="594" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.85">Valider / Enregistrer / Déposer</text>
  <path d="M 410 510 L 240 510 L 240 550" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="320" y="502" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">XML</text>
  <path d="M 590 510 L 760 510 L 760 550" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#ep-arrow)"/>
  <text x="680" y="502" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">UBL</text>
  <rect x="40" y="660" width="200" height="60" rx="10" fill="url(#ep-g-blue)" stroke="#4a9eff" strokeWidth="1.5" strokeDasharray="4 3"/>
  <text x="140" y="684" fill="#4a9eff" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Post-génération</text>
  <text x="140" y="702" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">mise à jour statut JDE</text>
  <rect x="410" y="660" width="180" height="60" rx="10" fill="url(#ep-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="684" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Résultat du traitement</text>
  <text x="500" y="702" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">bilan agrégé</text>
  <path d="M 100 580 L 60 580 L 60 690 L 40 690" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#ep-arrow-slate)"/>
  <line x1="240" y1="690" x2="410" y2="690" stroke="#94a3b8" strokeWidth="1.3" markerEnd="url(#ep-arrow-slate)"/>
  <path d="M 380 580 L 410 580 L 410 660" stroke="#94a3b8" strokeWidth="1.3" fill="none" markerEnd="url(#ep-arrow-slate)"/>
  <line x1="760" y1="610" x2="590" y2="690" stroke="#94a3b8" strokeWidth="1.3" markerEnd="url(#ep-arrow-slate)"/>
</svg>

L'exécution se fait en deux temps. L'extraction écrit un fichier dans `dirInput/<template>/` ; en cas de succès, le pipeline de traitement correspondant le reprend. Tout échec à l'extraction interrompt l'enchaînement — l'étape de traitement est sautée et seul le message de l'extraction s'affiche.

---

## Source

L'étape **Source** choisit l'un des trois canaux d'extraction — **L'archive de NomaUBL**, **Le serveur JD Edwards** ou **BI Publisher** — ; l'étape **Facture** demande ensuite ce dont cette source a besoin.

### L'archive de NomaUBL

Récupère un document archivé via sa clé documentaire en base.

| Champ | Description |
|---|---|
| **Document** | Numéro de document — clé primaire de l'archive. |
| **Type** | Code du type de document (par ex. `RI`, `RN`). |
| **Société** | Code société (par ex. `00001`). |

Le fichier extrait est écrit dans `dirInput/<template>/` (avec `%TEMPLATE%` résolu) sous le nom `<DOC>_<DCT>_<KCO>.xml` (ou `_ubl.xml` si la source est UBL). Voir [Extraction → Archive](../extract/extract-archive.md) pour la référence complète.

### Le serveur JD Edwards

Télécharge la sortie d'un UBE depuis la connexion SFTP des paramètres de NomaUBL (voir [Les fichiers des serveurs de NomaUBL](./document.md#server-files)).

| Champ | Description |
|---|---|
| **Rapport** | Nom du rapport (par ex. `R42565`). |
| **Version** | Version du rapport (par ex. `XJDE0001`). |
| **Langue** | Code langue (par ex. `FR`). |
| **Travail** | Numéro du travail. |

Le fichier extrait est écrit dans `dirInput/<template>/<REPORT>_<VERSION>_<LANG>_<JOB>.xml`. Voir [Extraction → Serveur JDE](../extract/extract-ftp.md) pour la référence complète.

### BI Publisher

Extrait une tâche de la file d'impression BI Publisher de JD Edwards.

| Champ | Description |
|---|---|
| **Travail** | Numéro de travail BIP JDE (`RJJOBNBR`). |
| **Langue** | Filtre facultatif sur la langue BIP. |
| **Extraire** | *entrée* (XML), *sortie* ou *les deux*. Voir [Extraction → BI Publisher](../extract/extract-bip.md) pour la sémantique de chaque mode. |

Le nom de base du fichier extrait (`<report>_<version>_<job>`) est réutilisé comme entrée du traitement.

---

## Traitement

L'étape **Modèle** choisit le document à exécuter. Le pipeline dépend de la source du document, et l'étape **Options** suit, comme sur [Traiter](./document.md#stages) : *Durées* est proposé dans les deux cas.

### Document de source XML

Équivalent à [Traiter](./document.md) sur le fichier qui vient d'être extrait, quand le modèle choisi a `source = XML`.

| Champ | Description |
|---|---|
| **Modèle** | Le document — obligatoire. Pilote le pipeline XSL et le jeu de règles de validation. |
| **Mode** | `AUTO`, `SINGLE`, `BURST` ou `UBL`. Voir [Traiter — Modes (source XML)](./document.md#modes-source-xml). |
| **Remplacer l'existant** | Décoché, laisse intactes les factures existantes ; coché, les ré-importe. |
| **Envoyer à la plateforme** | *selon les paramètres* (défaut) ou *non*. |

Après une exécution réussie, quand la source est **BI Publisher**, NomaUBL marque la tâche comme prise dans JD Edwards, selon ses paramètres ; le résultat indique ce qui y a été fait (*Dans JD Edwards : …*).

### Document de source UBL

Équivalent à [Traiter](./document.md) sur le fichier qui vient d'être extrait, quand le modèle choisi a `source = UBL`. Le fichier extrait doit déjà être au format UBL — cas typiques :

- la source **L'archive de NomaUBL** lit la facture d'un modèle UBL ;
- le système amont émet directement de l'UBL ;
- la source **BI Publisher** est réglée pour extraire la *sortie* et le rapport JDE produit du XML UBL en sortie (et non du PDF). Les fichiers UBL extraits de `F95631` sont alors repris directement par le pipeline UBL — aucune transformation XSL ne s'exécute.

| Champ | Description |
|---|---|
| **Valider seulement** | Décoché : le pipeline complet ; coché : la validation seule. |
| **Remplacer l'existant** | Coché, écrase une facture existante ; décoché, l'ignore. |
| **Envoyer à la plateforme** | *selon les paramètres*, *oui* ou *non*. |

La clé primaire `(doc, dct, kco)` est extraite du `cbc:ID` de la facture via la regex `idPattern` du document — les fichiers peuvent avoir n'importe quel nom. Voir [Éditeur de documents → Clé du document](../management/documents.md#cle-du-document) pour la mise en place de la regex.

#### Combinaisons non prises en charge

| Source | Source du document | Statut |
|---|---|---|
| BI Publisher, *Extraire = les deux* | UBL | Non pris en charge — l'ensemble extrait contient à la fois le XML et la sortie générée, qui ne peut pas être traitée en UBL. |
| BI Publisher, *Extraire = les deux* avec plusieurs lignes de sortie | XML | Rejeté — l'extraction produit plusieurs fichiers, le pipeline XML attend un seul fichier par exécution. |

Un message d'erreur explicite apparaît dans le **Résultat** quand l'une de ces combinaisons est tentée.

---

## Résultats

**Extraire et traiter** demande confirmation — *Extraire la facture dans le dossier d'entrée de … et la traiter ?* —, puis l'étape **Résultat** présente :

- ce qu'a fait l'extraction (*Extrait : …*), en premier, pendant que l'exécution se poursuit ;
- l'issue du traitement et les lignes du journal de NomaUBL (Niveau / Module / Message), une fois l'extraction réussie et le traitement effectivement exécuté ;
- pour BI Publisher, ce qui a été fait dans JD Edwards (*Dans JD Edwards : …*).

Si l'extraction échoue, l'étape de traitement est sautée — l'enchaînement s'interrompt au premier échec.

---

## Accès

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent les pages de traitement ; NomaUBL applique aussi ses propres droits, chaque appel étant fait au nom de l'utilisateur connecté.

:::info[Spécifique à JDE]
*Le serveur JD Edwards* et *BI Publisher* lisent les sorties et les tables de JD Edwards. Une tâche BI Publisher traitée par un modèle XML est marquée comme prise dans JD Edwards, selon les paramètres de NomaUBL ; les pages Extraction ne modifient rien dans JD Edwards.
:::

---

## Conseils & bonnes pratiques

- **Utiliser *Extraire et traiter* pour des exécutions ponctuelles.** La page combine deux opérations sur un seul écran : récupérer puis traiter un document se fait en un clic. Pour des exécutions répétées et automatisées, préférer [Fetch Input](../sync/fetch-input.md) — il enchaîne le même pipeline en lot.
- **Adapter la source du document à la sortie d'extraction.** Le tableau des combinaisons ci-dessus liste les paires non prises en charge ; vérifier la cohérence entre le mode d'extraction BI Publisher et la source du document avant de lancer l'exécution.
- **Pour un flux BI Publisher, choisir un document de source XML.** En cas de succès, NomaUBL marque la tâche comme prise dans JD Edwards — sans cela, la même tâche sera de nouveau extraite au tour suivant.
- **Le message de l'extraction est le diagnostic.** Quand une erreur survient côté extraction (job manquant, fichier introuvable, identifiants SFTP), le message renvoyé par l'API d'extraction reste le diagnostic de référence — à lire avant toute relance.
- **Ne pas envoyer pendant la mise au point d'un modèle.** *Envoyer à la plateforme : non* — l'utiliser pendant le développement d'un template évite de produire des doublons de soumission PA entre les itérations.
- **Extraire de nouveau le même job reste sans risque.** Une facture déjà envoyée et en attente de la plateforme (`9903`, `9906`), ou déjà traitée par elle, est ignorée par le traitement, sans nouvel envoi — le résultat et la facture en donnent la raison. Voir [Nouvelle exécution de la source](../application/invoices.md#source-rerun).
