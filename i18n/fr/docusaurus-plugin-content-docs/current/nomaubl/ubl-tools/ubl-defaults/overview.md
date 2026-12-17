---
title: Vue d'ensemble
description: "Fonctionnement des valeurs UBL par défaut de NomaUBL — un fichier de valeurs par défaut (ubl-defaults.xsl) et une couche de surcharge optionnelle par template, résolus groupe par groupe à la génération."
keywords: [NomaUBL, UBL, defaults, surcharge, ubl-defaults, XSL, EN 16931, JD Edwards, SAP, NetSuite, ERP personnalisé, paiement, TVA, scheme IDs, fournisseurs, notes]
---

# Valeurs UBL par défaut — Vue d'ensemble

La page **Valeurs UBL par défaut** est le système *défaut + surcharge* de NomaUBL pour la génération des documents UBL. Elle sépare deux niveaux :

- Un **fichier de valeurs par défaut** (`ubl-defaults.xsl`) contient les valeurs appliquées à tout document UBL généré — version UBL, identifiants de schéma, mapping des codes de paiement, catégories TVA, annuaire des fournisseurs, mentions légales françaises, etc.
- Une **couche de surcharge** optionnelle permet à une transformation donnée (par ex. `invoices.xsl`, `credit_notes.xsl`) de dévier des valeurs par défaut — groupe par groupe — sans dupliquer toute la configuration.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé. Le fichier des valeurs par défaut appartient au socle XSL partagé de NomaUBL et s'applique à toute transformation produite par l'[éditeur XSL](../xsl-editor.md).

Accès : **Paramétrage → Documents → Valeurs UBL par défaut**.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ubldlf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ubldlf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ubldlf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ubldlf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="446" rx="14" fill="url(#ubldlf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Valeurs UBL par défaut</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les valeurs sur lesquelles toute transformation UBL se replie, et les valeurs propres d'un document.</text>
  <rect x="877" y="34" width="83" height="22" rx="5" fill="url(#ubldlf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="918.5" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="808" y="34" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="838.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <text x="240" y="101" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Édition</text>
  <rect x="294" y="88" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304" y="102.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">invoices.xsl  ▾</text>
  <text x="506" y="101" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">ses valeurs pour les sections qu'il surcharge ; les autres suivent les valeurs partagées</text>
  <rect x="240" y="122" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="137" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête</text>
  <text x="250" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2.1 · FR · dd/MM/yyyy</text>
  <rect x="240" y="164" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="179" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Schémas d'identifiants</text>
  <text x="250" y="192" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">0002 · 0009 · 0225</text>
  <rect x="240" y="206" width="200" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.1"/>
  <text x="250" y="221" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Type de facture</text>
  <text x="250" y="234" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">386 · 2 règle(s)</text>
  <rect x="366" y="216" width="58" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="395.0" y="227.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">surchargé</text>
  <rect x="240" y="248" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="263" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Profil</text>
  <text x="250" y="276" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">M1 · 0 règle(s)</text>
  <rect x="240" y="290" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#f87171" strokeWidth="1.1"/>
  <text x="250" y="305" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Paiement</text>
  <text x="250" y="318" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">30 · 4 correspondance(s)</text>
  <rect x="240" y="332" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="347" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Unités</text>
  <text x="250" y="360" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">C62 · 0 correspondance(s)</text>
  <rect x="240" y="374" width="200" height="36" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="250" y="389" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">… TVA, Fournisseurs, Mentions</text>
  <text x="250" y="402" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">13 sections</text>
  <rect x="456" y="122" width="504" height="288" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="142" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Type de facture</text>
  <text x="470" y="156" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">BT-3 — le code de type, par règles sur la source</text>
  <rect x="810" y="132" width="136" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="878.0" y="146.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer la surcharge</text>
  <rect x="470" y="166" width="476" height="24" rx="6" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="480" y="182" fill="#c084fc" fontSize="8.5" fontFamily="system-ui, sans-serif">Surchargé pour invoices.xsl — les valeurs partagées sont rappelées à côté de chaque champ</text>
  <text x="470" y="212" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Type par défaut</text>
  <rect x="576" y="200" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="586" y="214.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">386 – Facture d'acompte  ▾</text>
  <text x="774" y="210" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">partagé : 380</text>
  <text x="774" y="221" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">diffère du partagé</text>
  <rect x="470" y="228" width="476" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="243.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SI</text>
  <text x="630" y="243.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ALORS</text>
  <text x="730" y="243.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="470" y="256" width="476" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="271.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">TypeJDE in RM, RX</text>
  <text x="630" y="271.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">381</text>
  <text x="730" y="271.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <rect x="470" y="284" width="476" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="299.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Montant &lt; 0</text>
  <text x="630" y="299.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">381</text>
  <text x="730" y="299.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <rect x="470" y="312" width="476" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="327.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="630" y="327.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">la source, sinon le défaut</text>
  <text x="730" y="327.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="470" y="344" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="500.5" y="358.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ règle</text>
  <rect x="240" y="422" width="720" height="26" rx="6" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="250" y="439" fill="#f87171" fontSize="9" fontFamily="system-ui, sans-serif">Non enregistré : 1 problème(s) à corriger d'abord — Paiement : correspondance 3, renseignez le code et la valeur</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Partagé ou un document</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ubl-defaults.xsl, ou un mapping</text>
  <line x1="200" y1="105.0" x2="294" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Treize sections</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="200" y1="187.0" x2="240" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Marquée en rouge</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un problème que NomaUBL refuserait</text>
  <line x1="200" y1="317.0" x2="240" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
  <rect x="1000" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Surcharger ou suivre</text>
  <text x="1010" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les valeurs partagées, par section</text>
  <line x1="1000" y1="149.0" x2="946" y2="144" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Valeur partagée à côté</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">signalée quand elle diffère</text>
  <line x1="1000" y1="213.0" x2="876" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
  <rect x="1000" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Règles en table de décision</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'ordre, puis sinon</text>
  <line x1="1000" y1="279.0" x2="756" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
  <rect x="1000" y="418" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="433" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôlé avant l'enregistrement</text>
  <text x="1010" y="446" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien d'écrit avant correction</text>
  <line x1="1000" y1="435.0" x2="960" y2="435" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ubldlf-arrow)"/>
</svg>

---

## Résolution des valeurs

<svg viewBox="0 0 1000 360" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ubd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="ubd-arrow-purple" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#c084fc"/></marker>
    <linearGradient id="ubd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="ubd-g-purple-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#c084fc" stopOpacity="0.28"/><stop offset="100%" stopColor="#a855f7" stopOpacity="0.1"/></linearGradient>
    <linearGradient id="ubd-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="220" height="60" rx="10" fill="url(#ubd-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Spool XML source</text>
  <text x="150" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">JDE / SAP / NetSuite</text>
  <rect x="40" y="120" width="280" height="80" rx="10" fill="url(#ubd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="180" y="146" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">📋 ubl-defaults.xsl</text>
  <text x="180" y="166" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">valeurs par défaut</text>
  <text x="180" y="184" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">tous les groupes</text>
  <rect x="40" y="240" width="280" height="80" rx="10" fill="url(#ubd-g-purple-strong)" stroke="#c084fc" strokeWidth="2"/>
  <text x="180" y="266" fill="#c084fc" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">✏️ Surcharge par template</text>
  <text x="180" y="286" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">par ex. invoices.xsl, credit_notes.xsl</text>
  <text x="180" y="304" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.75">opt-in par groupe</text>
  <path d="M 320 160 L 360 160 L 360 280 L 320 280" stroke="#c084fc" strokeWidth="1.3" strokeDasharray="3 3" fill="none" markerEnd="url(#ubd-arrow-purple)"/>
  <text x="430" y="210" fill="#c084fc" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">hérité</text>
  <rect x="500" y="120" width="240" height="100" rx="10" fill="url(#ubd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="620" y="148" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">⚙️ ubl-template.xsl</text>
  <text x="620" y="170" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">structure UBL</text>
  <text x="620" y="188" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">ordre EN 16931</text>
  <text x="620" y="204" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">+ espaces de noms</text>
  <line x1="260" y1="50" x2="500" y2="140" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#ubd-arrow)"/>
  <line x1="320" y1="160" x2="500" y2="160" stroke="#4a9eff" strokeWidth="1.4" markerEnd="url(#ubd-arrow)"/>
  <line x1="320" y1="280" x2="500" y2="190" stroke="#c084fc" strokeWidth="1.4" markerEnd="url(#ubd-arrow-purple)"/>
  <rect x="800" y="130" width="170" height="80" rx="10" fill="url(#ubd-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="885" y="160" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 UBL 2.1</text>
  <text x="885" y="180" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">EN 16931 / Factur-X</text>
  <text x="885" y="195" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">extended-ctc-fr</text>
  <line x1="740" y1="170" x2="800" y2="170" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#ubd-arrow)"/>
</svg>

Pour chaque groupe (en-tête, codes de paiement, catégories TVA, fournisseurs, notes, etc.) :

- Si la **surcharge est désactivée** sur la transformation, la valeur de `ubl-defaults.xsl` est utilisée.
- Si la **surcharge est activée**, la valeur de la surcharge est utilisée et la valeur par défaut est ignorée pour ce groupe.

La surcharge est **tout ou rien par groupe** : une section est soit entièrement héritée, soit entièrement surchargée. Aucune surcharge partielle n'est possible à l'intérieur d'une section.

---

## Modes de la page

**Édition**, en haut de la page, fait passer l'éditeur d'un mode à l'autre :

| Choix | Mode | Ce qui est modifié |
|---|---|---|
| **Valeurs partagées — ubl-defaults.xsl** | **Mode valeurs partagées** | `ubl-defaults.xsl` lui-même — *les valeurs sur lesquelles tout document se replie*. Les modifications s'appliquent à toute transformation qui ne surcharge pas la section. |
| Tout autre fichier `.xsl` | **Mode document** | Les valeurs propres au document pour les sections qu'il surcharge ; les autres suivent les valeurs partagées. |

En mode document, chaque section indique d'où viennent ses valeurs :

| État | Signification | Action |
|---|---|---|
| **Suit les valeurs partagées** | La section est héritée de `ubl-defaults.xsl` ; ses champs affichent les valeurs partagées, en grisé. | **Surcharger pour ce fichier** — copie les valeurs partagées dans le fichier du document comme point de départ. |
| **Surchargé pour** *fichier* | La section a ses propres valeurs dans le fichier du document ; les modifications y sont écrites. La valeur partagée est rappelée à côté de chaque champ (*partagé : …*), signalée quand elle diffère. | **Retirer la surcharge** — supprime le bloc de surcharge ; le document revient aux valeurs partagées. |

Retirer une surcharge supprime le bloc en entier — pas de mode « désactivée mais conservée ». Quelques réglages sont *réglés dans les valeurs partagées seulement : un document ne peut pas les changer*.

---

## Contenu des sections

Chaque section correspond à un groupe surchargeable de manière indépendante. Les treize sections sont listées à gauche, chacune avec son contenu — les valeurs par défaut qu'elle fixe et le nombre de ses règles, correspondances, sociétés ou mentions (par ex. *Paiement* · `30 · 4 correspondance(s)`) ; une section qu'un document surcharge porte la mention *surchargé*. La section choisie s'affiche à côté de la liste : un champ par ligne, les correspondances en tableaux, les règles en table de décision dans leur ordre avec ce qui vaut *sinon*, les sociétés vendeuses en cartes à ordonner (la première fournit toute valeur absente chez une autre), les mentions légales générales ou propres à une société. Les pages suivantes détaillent chaque section :

| Section | Zone UBL | Contenu configuré |
|---|---|---|
| [**En-tête**](./ubl-header-defaults.md) | En-tête du document | Version UBL, identifiant de personnalisation BT-24, pays par défaut, format des dates en entrée. |
| [**Schémas d'identifiants**](./scheme-ids.md) | Schémas d'identifiants | Schémas SIREN / SIRET / GLN / adresse électronique / livraison ; BT-49, l'adresse électronique de l'acheteur. |
| [**Type de facture**](./invoice-type.md) | BT-3 | Type de facture par défaut + sélection par règles. |
| [**Profil**](./business-process-type.md) | BT-23 | Cadre de facturation par défaut (nature biens / services / mixte + cycle de vie) + sélection par règles. |
| [**Paiement**](./payment-code-mapping.md) | BT-81 | Moyen de paiement par défaut + correspondance source → code UBL. |
| [**Unités**](./unit-of-measure-mapping.md) | BT-130 | Unité par défaut + correspondance source → code UN/ECE Recommendation 20. |
| [**Devise**](./currency-code-mapping.md) | BT-5 | Devise par défaut + correspondance source → code ISO 4217. |
| [**Type de document**](./document-type-bar-routing.md) | BG-25 | Correspondance des codes d'aiguillage : B2B, B2G (Chorus Pro), B2C… |
| [**TVA**](./vat-categories.md) | BT-118 / BT-151 / BT-152 / BT-121 | Catégorie TVA par défaut, taux zéro, correspondances des codes de catégorie et des codes d'exonération `VATEX-*`. |
| [**Remises / frais**](./allowances-charges.md) | BG-20 / 21 / 27 / 28 | Codes motif par défaut, par sens, et lignes portées en frais ou remise au niveau du document. |
| [**Ligne d'article**](./country-classification.md) | BT-158 / BT-159 | Format côté source du pays d'origine par ligne (code ISO, libellé français, libellé anglais) et repli sur le code de classification, le listID du schéma et sa version quand le chemin par ligne renvoie vide. |
| [**Fournisseurs**](./suppliers-companies.md) | BG-4 | Annuaire des sociétés émettrices — la première fournit toute valeur qui manque à une autre. |
| [**Mentions**](./french-legal-notes.md) | BT-22 | Mentions légales françaises, générales ou propres à une société (délai de paiement, indemnité de recouvrement, conditions générales…). |

---

## Comportement de l'enregistrement

**Enregistrer**, dans l'en-tête de la page, écrit le fichier du mode courant — `ubl-defaults.xsl` en mode valeurs partagées, le `.xsl` du document en mode document (seule la couche de surcharge est réécrite ; le reste du fichier est laissé intact). **Annuler** abandonne les modifications ; un fichier *modifié, non enregistré* est signalé, et ouvrir un autre fichier ou quitter la page demande confirmation.

Avant toute écriture, la page liste ce que NomaUBL ignorerait ou refuserait — *Non enregistré : n problème(s) à corriger d'abord* — dans les sections marquées en rouge :

- une correspondance avec un code mais sans valeur, ou l'inverse ; un code en double (la seconde ligne n'est jamais utilisée) ;
- une règle sans résultat, ou dont une condition n'a pas de champ ;
- une société sans code ou sans nom, un code société utilisé deux fois, un SIREN qui n'a pas 9 chiffres, un SIRET qui n'a pas 14 chiffres ou ne commence pas par le SIREN, un IBAN dont la clé est fausse, une société par défaut absente de la liste, une section *Fournisseurs* surchargée sans aucune société ;
- une mention sans type, ou deux mentions du même type ;
- un taux qui n'est pas un nombre ; une ligne BT-49 sans type de transaction ou sans schéma.

Le texte produit est ensuite relu avant l'envoi : quand NomaUBL ne relirait pas ce qu'il écrit pour une section, ou que la feuille de style ne serait pas un XML bien formé, rien n'est écrit. Tout caractère peut être saisi dans une valeur — `&`, `<`, guillemets, apostrophes — et se relit tel qu'il a été saisi. Une fois l'enregistrement fait, la page le confirme — *NomaUBL garde le texte précédent dans ses versions* (voir [Versions des fichiers](../../management/file-versions.md)).

Aucun enregistrement automatique.

---

## Accès

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent la page ; *Lecteur – toutes applications* l'ouvre sans rien modifier. NomaUBL applique aussi ses propres droits, chaque appel étant fait au nom de l'utilisateur connecté.

---

## Conseils & bonnes pratiques

- **Travailler les valeurs partagées d'abord, les surcharges ensuite.** La plupart des installations n'ont besoin que du fichier des valeurs partagées. Les surcharges document sont réservées aux cas réellement divergents — un template avec un type de facture par défaut différent, un annuaire de fournisseurs alternatif, etc.
- **Une surcharge est tout ou rien par section.** **Surcharger pour ce fichier** copie tout le groupe dans le fichier du document. À anticiper : si une seule ligne d'un mapping doit changer, tout le mapping est embarqué.
- **Les listes de référence alimentent les listes déroulantes.** De nombreuses sections (paiement, unités, pays, devises, identifiants de schéma, types de facture, profils, catégories TVA) lisent leurs options dans les listes définies dans **Paramétrage → Administration → Paramètres → Données de référence** (voir [Listes de référence](../../configuration/reference-lists.md)). Ajouter un code à la liste correspondante si la déroulante en manque.
- **Le fichier des valeurs partagées sert à toutes les transformations.** Toute modification y est lue par chaque `.xsl` qui ne surcharge pas le groupe touché — y compris les transformations rédigées à la main hors de l'éditeur XSL.
- **Les fichiers des documents sont listés automatiquement.** Tout `.xsl` du répertoire XSL configuré (`e-invoicing.ublXslt`) apparaît dans **Édition**, sauf `ubl-common.xsl` et `ubl-template.xsl` — ils portent la mécanique du socle et ne se modifient pas en surcharge.
