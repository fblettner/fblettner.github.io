---
title: Intégrations ERP dans Liberty
description: "NomaUBL dans Liberty — les factures saisies dans l'ERP : Paramétrage → Intégrations → Intégrations ERP (factures émises ou reçues, actives ou non par environnement, mode test, le service ERP qui saisit la facture et celui qui donne son numéro, les valeurs envoyées avec Insérer une valeur), les intégrations clients et fournisseurs livrées pour JD Edwards et leurs services, les contrôles faits avant l'appel à l'ERP, une facture refusée renvoyée mais jamais en double, le journal des intégrations, l'envoi d'une facture reçue et les outils ERP de l'assistant. Propre à Liberty."
keywords: [NomaUBL, Liberty, intégration ERP, facture vers l'ERP, JD Edwards, AIS, comptabilité clients, comptabilité fournisseurs, pièce fournisseur, P03B11, P0411, numéros suivants, journal des intégrations, services, Studio, mode test, SAP, NetSuite, ERP spécifique]
---

# Intégrations ERP dans Liberty

Une facture saisie dans Liberty, ou reçue par la plateforme, est aussi **saisie dans l'ERP de l'entreprise** : la facture client en comptabilité clients, la facture fournisseur sous forme de pièce en comptabilité fournisseurs, sous le même numéro dans les deux systèmes. **Paramétrage → Intégrations → Intégrations ERP** indique quel ERP reçoit quelles factures et ce qui lui est transmis ; **IT → Diagnostic → Journal des intégrations** conserve chaque envoi et sa réponse. JD Edwards est livré, prêt à régler ; tout autre ERP — SAP, NetSuite, un ERP spécifique — est atteint par ses propres services, sans code.

:::info[Propre à Liberty]
La facturation vers l'ERP — les [données de référence](./reference-data.md), la [saisie des factures dans l'éditeur](./invoicing.md), les modèles de facture et les intégrations ERP — appartient à l'application NomaUBL de Liberty ; les écrans de NomaUBL lui-même ne la proposent pas. NomaUBL garde son rôle habituel sur la facture : l'UBL, son contrôle, la plateforme et les statuts.
:::

Saisie d'une facture et éléments de comptabilisation : [Facturer depuis Liberty](./invoicing.md). Clients, fournisseurs, centres de coûts, comptes et codes TVA transmis à l'ERP : [Données de référence](./reference-data.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 330" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erpg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erpg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erpg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erpg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="288" rx="14" fill="url(#erpg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Intégrations ERP</text>
  <text x="240" y="65" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les ERP où une facture est envoyée à son enregistrement (émise) ou à la demande (reçue)</text>
  <rect x="240" y="80" width="128" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="304.0" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="376" y="80" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="386" y="94.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="830" y="82" width="118" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="889.0" y="94.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Environnement : prod</text>
  <rect x="240" y="116" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INTÉGRATION</text>
  <text x="320" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="448" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES</text>
  <text x="560" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE QUI SAISIT LA FACTURE</text>
  <text x="748" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIF</text>
  <text x="798" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODE TEST</text>
  <text x="862" y="133.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DONNE LE NUMÉRO</text>
  <rect x="240" y="148" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ap</text>
  <text x="320" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards payables</text>
  <text x="448" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Reçues (fournisseurs)</text>
  <text x="560" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Pièce saisie dans JD Edwards (P0411)</text>
  <rect x="748" y="153.0" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="764.0" y="164.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <rect x="798" y="153.0" width="32" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="814.0" y="164.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <text x="862" y="164.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_next_number</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="320" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">JD Edwards receivables</text>
  <text x="448" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Émises (clients)</text>
  <text x="560" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Facture saisie dans JD Edwards (P03B11)</text>
  <rect x="748" y="183.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="764.0" y="194.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <rect x="798" y="183.0" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="814.0" y="194.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <text x="862" y="194.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_next_number</text>
  <text x="240" y="230" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LE PARCOURS D'UNE FACTURE</text>
  <rect x="240" y="244" width="128" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="304.0" y="264.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">La facture</text>
  <text x="304.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">enregistrée · à la demande</text>
  <rect x="388" y="244" width="128" height="46" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="452.0" y="264.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Contrôles</text>
  <text x="452.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">carnet, centre, comptes</text>
  <line x1="369" y1="267" x2="386" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="536" y="244" width="128" height="46" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="600.0" y="264.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Service ERP</text>
  <text x="600.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">construit dans le Studio</text>
  <line x1="517" y1="267" x2="534" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="684" y="244" width="128" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="748.0" y="264.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">L'ERP</text>
  <text x="748.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">JD Edwards, un autre ERP</text>
  <line x1="665" y1="267" x2="682" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="832" y="244" width="128" height="46" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="896.0" y="264.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Journal</text>
  <text x="896.0" y="279.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">intégrée · refusée · test</text>
  <line x1="813" y1="267" x2="830" y2="267" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#erpg-flow)"/>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nature des factures</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">émises · reçues</text>
  <line x1="200" y1="129.0" x2="430" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Livrées pour JD Edwards</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">inactives, en test, à régler</text>
  <line x1="200" y1="217.0" x2="250" y2="191" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Envoyée une fois</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jamais deux fois au même ERP</text>
  <line x1="200" y1="267.0" x2="240" y2="267" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un jeu par environnement</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">test et production à part</text>
  <line x1="1000" y1="97.0" x2="960" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actif · mode test</text>
  <text x="1010" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">test : rien ne part vers l'ERP</text>
  <line x1="1000" y1="159.0" x2="820" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="194" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="209" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Numéro donné par l'ERP</text>
  <text x="1010" y="222" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pris à l'enregistrement</text>
  <line x1="1000" y1="211.0" x2="900" y2="195" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque envoi journalisé</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">IT → Diagnostic</text>
  <line x1="1000" y1="267.0" x2="958" y2="267" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpg-arrow)"/>
</svg>

---

## Une intégration \{#integration\}

**Paramétrage → Intégrations → Intégrations ERP** liste les intégrations de l'environnement NomaUBL choisi — test et production ont chacun les leurs. **Ajouter une ligne** en crée une ; une ligne ouvre sa fiche en trois onglets : **Intégration**, **Envoi** et **Modifications** (auteur et date des changements).

| Champ (onglet *Intégration*) | À la création | Rôle |
|---|---|---|
| **Intégration** | — | Son code, figé une fois enregistré. |
| **Nom** | — | Le nom affiché dans l'éditeur, sur la page de la facture et dans le journal. |
| **Factures** | *Émises (clients)* | *Émises (clients)* : les factures clients. *Reçues (fournisseurs)* : les factures fournisseurs. |
| **Service qui saisit la facture** | `jde_invoice_entry` | Le service ERP qui écrit la facture dans l'ERP : une liste des services marqués `erp`. |
| **Actif** | *Non* | Indique si les factures de sa nature lui sont envoyées. |
| **Mode test** | *Oui* | Les contrôles sont faits, le service n'est pas exécuté : l'envoi est journalisé *Test (non envoyée)* et rien ne part vers l'ERP. |

Plusieurs intégrations peuvent être actives pour une même nature de facture : la facture est envoyée à chacune.

### Quand une facture est envoyée \{#when-sent\}

Une facture ne part vers l'ERP **que sur décision d'un utilisateur** :

- **une facture client** saisie dans l'éditeur, à son enregistrement si **Envoyer à l'ERP à l'enregistrement** est coché — la case s'affiche quand une intégration de factures émises est active, et arrive cochée pour une facture partie d'un modèle de factures ERP — voir [Facturer depuis Liberty](./invoicing.md#integration). La réponse de l'ERP s'affiche aussitôt ;
- **une facture fournisseur** saisie à la main, de la même façon, vers les intégrations de factures reçues — voir [Factures fournisseurs](./invoicing.md#supplier-invoices) ;
- **toute facture, plus tard**, depuis sa page : menu **Plateforme → Envoyer à l'ERP** (présent quand une intégration de sa nature est active). Une facture émise part après confirmation ; une facture reçue ouvre d'abord [sa comptabilisation](#send-received) ;
- depuis le [journal des intégrations](#log) (**Renvoyer**) ou l'[assistant](#assistant).

Un refus de l'ERP n'annule jamais la facture : elle reste enregistrée dans NomaUBL et repart une fois corrigée.

---

## L'onglet Envoi \{#sending\}

<svg viewBox="0 0 1200 610" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erps-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erps-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erps-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erps-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="572" rx="14" fill="url(#erps-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier · Intégrations ERP</text>
  <text x="282.5" y="74" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégration</text>
  <text x="357.0" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoi</text>
  <line x1="331" y1="82" x2="383" y2="82" stroke="#4a9eff" strokeWidth="2"/>
  <text x="437.0" y="74" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifications</text>
  <line x1="240" y1="83" x2="960" y2="83" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE QUI DONNE LE NUMÉRO</text>
  <rect x="240" y="114" width="340" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="129.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="250" y="130" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">jde_next_number</text>
  <text x="350" y="130" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Numéro suivant de JD Edwards (X0010)</text>
  <text x="570" y="130" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">▾</text>
  <text x="240" y="158" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALEURS ENVOYÉES</text>
  <rect x="630" y="176" width="318" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="640" y="191.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Insérer une valeur dans « Numéro de facture »…  ▾</text>
  <rect x="630" y="204" width="318" height="108" rx="6" fill="#0d1220" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="634" y="209" width="310" height="19" rx="4" fill="rgba(74,158,255,0.18)"/>
  <text x="642" y="222" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Facture — son numéro</text>
  <text x="940" y="222" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">number</text>
  <text x="642" y="242" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Facture — date</text>
  <text x="940" y="242" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">issue_date</text>
  <text x="642" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Client — numéro dans l'ERP</text>
  <text x="940" y="262" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">customer.an8</text>
  <text x="642" y="282" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Totaux — net à payer</text>
  <text x="940" y="282" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">totals.payable</text>
  <text x="642" y="302" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Ligne — compte (le sien, celui de l'article…)</text>
  <text x="940" y="302" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">row.account</text>
  <text x="252.0" y="206" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Client</text>
  <text x="286.98720000000003" y="206" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="211" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="226" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;customer.an8&#125;</text>
  <text x="252.0" y="245" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Le numéro de client dans le carnet d'adresses.</text>
  <text x="252.0" y="264" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Société</text>
  <text x="292.3184" y="264" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="269" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="284" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;keys.kco&#125;</text>
  <text x="252.0" y="308" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Date de facture</text>
  <text x="334.968" y="308" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="313" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="328" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;issue_date&#125;</text>
  <text x="252.0" y="352" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Numéro de facture</text>
  <rect x="252.0" y="357" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#4a9eff" strokeWidth="1"/>
  <text x="260.0" y="372" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;keys.doc&#125;</text>
  <line x1="318.9" y1="361" x2="318.9" y2="375" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252.0" y="391" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Vide : JD Edwards la numérote.</text>
  <text x="606.0" y="352" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Éléments de paiement</text>
  <text x="715.624" y="352" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="606.0" y="357" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="614.0" y="372" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;lines&#125;</text>
  <text x="606.0" y="391" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Un par ligne de facture — AG, ATXA, STAM, TXA1, EXR1, RMK</text>
  <text x="252.0" y="410" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Éléments de paiement · AG</text>
  <rect x="252.0" y="415" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="430" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;row.gross&#125;</text>
  <text x="606.0" y="410" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Imputation · ANI</text>
  <rect x="606.0" y="415" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="614.0" y="430" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">&#123;row.account&#125;</text>
  <text x="252.0" y="454" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Référence</text>
  <text x="302.9808" y="454" fill="#f87171" fontSize="7" fontFamily="system-ui, sans-serif">✱</text>
  <rect x="252.0" y="459" width="342.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260.0" y="474" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">Facture &#123;number&#125;</text>
  <text x="252.0" y="493" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">La facture est relue par elle.</text>
  <text x="948" y="524" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">En texte</text>
  <rect x="240" y="166" width="720" height="366" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <line x1="240" y1="546" x2="960" y2="546" stroke="#1f2937" strokeWidth="1"/>
  <rect x="660" y="558" width="70" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="695.0" y="572.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="738" y="558" width="74" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="775.0" y="572.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Dupliquer</text>
  <rect x="820" y="558" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="851.0" y="572.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="890" y="558" width="70" height="22" rx="5" fill="url(#erps-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="925.0" y="572.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Numéro donné par l'ERP</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un service marqué erp</text>
  <line x1="200" y1="129.0" x2="240" y2="126" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="20" y="232" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="247" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un champ par entrée</text>
  <text x="30" y="260" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">du service qui la saisit</text>
  <line x1="200" y1="249.0" x2="252" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une entrée liste</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ligne par ligne de facture</text>
  <line x1="1000" y1="377.0" x2="948" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="20" y="440" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="455" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Valeur et texte mêlés</text>
  <text x="30" y="468" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Facture &#123;number&#125;</text>
  <line x1="200" y1="457.0" x2="252" y2="470" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="166" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="181" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Insérer une valeur</text>
  <text x="1010" y="194" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">placée au curseur</text>
  <line x1="1000" y1="183.0" x2="950" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En toutes lettres</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les valeurs de la facture</text>
  <line x1="1000" y1="267.0" x2="954" y2="264" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
  <rect x="1000" y="506" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="521" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En texte</text>
  <text x="1010" y="534" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom = valeur, une par ligne</text>
  <line x1="1000" y1="523.0" x2="952" y2="525" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erps-arrow)"/>
</svg>

| Champ (onglet *Envoi*) | Rôle |
|---|---|
| **Service qui donne le numéro** | Le service ERP qui numérote une nouvelle facture, quand l'ERP attribue les numéros (vide : le numéro de NomaUBL). La facture prend alors le numéro suivant de l'ERP **à son enregistrement, jamais avant** — l'éditeur affiche *Donné par l'ERP à l'enregistrement* —, si bien que la série ne comporte aucun trou ; voir [Le numéro donné par l'ERP](./invoicing.md#erp-number). Le numéro pris est journalisé *Numéro pris* ; en mode test, aucun numéro n'est pris. |
| **Valeurs envoyées** | Ce que reçoit le service qui saisit la facture — [ci-dessous](#values-sent). |

Quand plusieurs intégrations d'une même nature sont actives, la première qui désigne un service de numérotation numérote les nouvelles factures.

### Valeurs envoyées \{#values-sent\}

**Valeurs envoyées** présente **un champ par entrée du service** désigné sur l'onglet *Intégration*, avec le libellé de l'entrée, une marque quand elle est obligatoire et l'aide propre au service. Tant qu'aucun service n'est choisi, le champ invite à le choisir d'abord. Chaque champ contient l'une de ces trois formes :

| Saisie | Valeur envoyée |
|---|---|
| Une valeur telle quelle : `PV`, `100` | Cette valeur. |
| Un nom entre accolades, seul : `{customer.an8}` | La valeur lue dans la facture ; si elle est absente, l'entrée n'est pas transmise (la valeur par défaut du service s'applique). |
| Un texte avec des noms entre accolades : `Facture {number}` | Le texte, chaque nom remplacé par sa valeur. |

**Insérer une valeur** évite de taper les noms : la liste placée au-dessus des champs (*Cliquez un champ, puis insérez une valeur…*, puis *Insérer une valeur dans « Numéro de facture »…*) présente chaque valeur de la facture **en toutes lettres** — *Facture — son numéro*, *Client — numéro dans l'ERP*, *Totaux — net à payer*, *Ligne — compte (le sien, celui de l'article, sinon celui de la facture)*… — et l'insère entre accolades à l'emplacement du curseur, dans le dernier champ saisi.

Une **entrée liste** — une entrée faite de lignes, comme les éléments de paiement et l'imputation de JD Edwards — désigne sa liste dans son propre champ : `{lines}` donne une ligne par ligne de facture, `{vat}` une ligne par taux de TVA. Chaque champ de ses lignes a son propre champ (*Éléments de paiement · AG*), lu ligne à ligne : `{row.gross}`, `{row.account}`.

**En texte** affiche l'ensemble sous forme de lignes `nom = valeur`, une par entrée, et **En champs** revient à la saisie par champ. Une valeur conservée sous un nom que le service ne déclare pas reste affichée, signalée comme telle.

### Ce que lisent les valeurs \{#what-is-read\}

| Valeurs | Noms |
|---|---|
| **La facture** | `{number}`, `{issue_date}`, `{due_date}`, `{currency}`, `{type_code}`, `{kind}`, `{buyer_reference}`, `{order}`, `{contract}`, `{project}`, `{accounting_cost}`, `{period_start}`, `{period_end}`, `{transaction}` (B2B, B2G…) |
| **Totaux** | `{totals.lines}`, `{totals.excl_vat}`, `{totals.vat}`, `{totals.payable}` |
| **Clés NomaUBL** | `{keys.doc}`, `{keys.dct}`, `{keys.kco}` |
| **Client, fournisseur** (carnet d'adresses) | `{customer.an8}` (numéro dans l'ERP), `{customer.account}`, `{customer.mcu}`, `{customer.tax_code}`, `{customer.tax_explanation}` ; de même sous `supplier.` |
| **Comptabilisation** | `{erp.mcu}` : le centre de coûts — celui de la facture, sinon celui du client ou du fournisseur ; `{erp.ani}` : le compte par défaut (produit ou charge) |
| **Parties de l'UBL, paiement** | `{buyer.name}`, `{buyer.legal_id}`, `{buyer.vat}`, `{seller.name}`… ; `{payment.means}`, `{payment.iban}`, `{payment.terms}` |
| **Lignes** (liste `{lines}`) | `{row.number}`, `{row.description}`, `{row.item}`, `{row.quantity}`, `{row.net}`, `{row.taxable}`, `{row.tax}`, `{row.gross}`, `{row.tax_code}`, `{row.account}`, `{row.gl_amount}` |
| **Taux de TVA** (liste `{vat}`) | `{row.rate}`, `{row.category}`, `{row.taxable}`, `{row.tax}`, `{row.gross}`, `{row.tax_area}`, `{row.exemption_code}` |
| **Auteur de l'envoi** | `{user}` |

Chaque ligne porte **sa part des montants de son taux de TVA** — une remise sur l'ensemble de la facture est répartie sur les lignes de son taux, si bien que les lignes totalisent la facture au centime près. Son **code fiscal** est celui choisi sur la ligne, sinon celui de l'article, sinon celui du client ou du fournisseur ; son **compte**, celui choisi sur la ligne, sinon le compte de produit de l'article (facture client), sinon celui de la facture. `{row.gl_amount}` est le montant imputé par l'ERP : hors TVA sous une explication fiscale de TVA, TTC sinon — au crédit pour une facture client, au débit pour une facture fournisseur.

### Un autre ERP \{#other-erp\}

Une intégration désigne des services, jamais du code : pour un autre ERP, son connecteur API et deux services construits dans le Studio — **Liberty Next → Logique → Services**, marqués `erp` — suffisent (voir [Services](../../liberty/framework/build/services.md)). Le service qui saisit la facture se termine en renvoyant `DOCUMENT`, le document de l'ERP (et éventuellement `MESSAGE`) ; un arrêt sur erreur vaut refus, son message en donne le motif. Le service qui donne le numéro reçoit `KIND`, `DCT`, `KCO` et `ISSUE_DATE` et renvoie `NUMBER`.

---

## JD Edwards, livré \{#jde\}

:::info[Spécifique à JDE]
La tâche **Créer les tables de nomaubl** (`nomaubl-init-db`) ajoute, dans chaque environnement où elles manquent, deux intégrations **inactives et en mode test**, leurs valeurs envoyées déjà renseignées :

- **JD Edwards receivables** — *Émises (clients)*, le service `jde_invoice_entry`, les numéros donnés par `jde_next_number` ;
- **JD Edwards payables** — *Reçues (fournisseurs)*, le service `jde_voucher_entry`, les numéros donnés par `jde_next_number`.

La même tâche met à niveau une intégration créée par une version antérieure ; une intégration supprimée revient à son exécution suivante. Les trois services se consultent et se modifient dans **Liberty Next → Logique → Services** ; leurs appels sont fournis avec le connecteur AIS, disponible aussi avec NomaUBL.

| Service | Parcours dans JD Edwards |
|---|---|
| `jde_invoice_entry` — facture saisie dans JD Edwards (P03B11) | Dans **une seule session AIS**, comme le ferait un utilisateur : *Customer Ledger Inquiry* → *Add* ; l'en-tête de la facture et **un élément de paiement par ligne de facture**, *OK* ; l'**imputation**, une ligne par ligne de facture, *OK* ; puis la facture est **relue** dans la F03B11 par société, type de document, client et *Référence* (VR01 : le numéro propre de la facture). Le service renvoie le numéro de document de JD Edwards — celui que JD Edwards a attribué si aucun n'était fourni — et prouve que la facture est bien écrite. |
| `jde_voucher_entry` — pièce saisie dans JD Edwards (P0411) | *Supplier Ledger Inquiry* → *Add* → la pièce, un élément de paiement par ligne de facture (sa remarque : la désignation de la ligne) → l'imputation, une ligne par ligne de facture, au débit → la pièce relue dans la F0411 par le numéro de facture du fournisseur (VINV). Type de document *PV* par défaut. |
| `jde_next_number` — numéro suivant de JD Edwards (X0010) | Lit l'exercice de la société (F0010), puis appelle X0010GetNextNumber : par système — 03B pour une facture, 04 pour une pièce — ou, pour un type de document paramétré ainsi, par société et par exercice. |

Un élément de paiement porte AG (TTC), ATXA (HT), STAM (TVA), TXA1 (code fiscal ; vide : celui du client ou du fournisseur), EXR1 (explication fiscale) et RMK (remarque) ; une ligne d'imputation porte ANI (*centre de coûts.compte objet.compte auxiliaire*, un compte imputable), AA (montant) et EXR (remarque). Un avertissement qui bloque un formulaire est validé par un nouvel *OK* ; un formulaire qui ne passe pas arrête le service avec ce qu'affiche JD Edwards, et le refus propre à JD Edwards — un client inconnu, une ICA manquante — revient comme message de l'intégration. Parcours de plusieurs formulaires par un service : [Plusieurs formulaires dans une session](../../liberty/nomajde/ais/services.md#flow).
:::

---

## Contrôles avant l'ERP \{#checks\}

Avant l'exécution de tout service, quel que soit l'ERP, la facture est contrôlée ; un contrôle en échec est un **refus qui indique ce qui manque et où le renseigner**, et rien ne part vers l'ERP :

| Contrôle | Refus quand |
|---|---|
| **Un seul client ou fournisseur** | Aucune entrée du carnet d'adresses n'est le client (facture émise) ou le fournisseur (facture reçue) de la facture, ou plusieurs le sont. Celui choisi sur la facture prime ; sinon, l'entrée dont le SIREN, le numéro de TVA ou le nom est celui de l'acheteur ou du vendeur. |
| **La société du centre de coûts** | Le centre de coûts — celui de la facture, sinon celui du client ou du fournisseur — appartient à une autre société que celle de la facture. |
| **Le service** | L'intégration désigne un service qui n'existe pas. |
| **Les entrées obligatoires** | Une entrée obligatoire du service n'a ni valeur ni valeur par défaut. |
| **Les comptes des lignes** | Quand les valeurs envoyées lisent `{row.account}` : une ligne sans compte (sur la ligne, l'article ou la facture), ou avec un compte d'une autre société. |
| **L'explication fiscale** | Un code fiscal envoyé sans son explication fiscale — le *Tax Explanation Code Invalid* de JD Edwards : le client ou le fournisseur en reçoit une dans le carnet d'adresses, ou les valeurs envoyées la fixent. |

Une nouvelle facture numérotée par l'ERP passe par les mêmes contrôles **avant que le numéro soit pris**, ainsi que l'activité et le type de NomaUBL : un refus est signalé et aucun numéro n'est consommé — voir [Le numéro donné par l'ERP](./invoicing.md#erp-number).

---

## Renvoyée, jamais en double \{#resend\}

Une facture refusée **repart une fois la cause corrigée** : enregistrée de nouveau depuis l'éditeur, **Plateforme → Envoyer à l'ERP** sur sa page, ou **Renvoyer** dans le [journal des intégrations](#log). Chaque intégration répond en une phrase — *JD Edwards receivables: integrated as 1044.*, *refused — …*.

Une intégration qui **a intégré une facture ne la renvoie jamais** : elle répond *already integrated as … — not sent again.*, et rien n'est écrit dans l'ERP. Un envoi en mode test ne compte pas.

---

## Journal des intégrations \{#log\}

<svg viewBox="0 0 1200 368" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erpl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erpl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erpl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erpl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="334" rx="14" fill="url(#erpl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Journal des intégrations</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Chaque facture envoyée à un ERP et sa réponse : intégrée, refusée (pourquoi), ou un test</text>
  <text x="240" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TOUS LES ENVOIS</text>
  <rect x="240" y="92" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="106.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">N</text>
  <rect x="360" y="92" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="399.0" y="106.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter</text>
  <rect x="240" y="126" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODIFIÉ LE</text>
  <text x="322" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INTÉGRATION</text>
  <text x="398" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="438" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="468" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="524" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="624" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC. ERP</text>
  <text x="684" y="143.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="158" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-09</text>
  <text x="322" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1046</text>
  <text x="438" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="163.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="549.5" y="174.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refusée</text>
  <text x="624" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif"></text>
  <text x="684" y="174.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Compte de produit manquant ligne 2 : le donner sur la ligne…</text>
  <rect x="240" y="188" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-09</text>
  <text x="322" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ap</text>
  <text x="398" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1045</text>
  <text x="438" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PV</text>
  <text x="468" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="193.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="549.5" y="204.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refusée</text>
  <text x="624" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif"></text>
  <text x="684" y="204.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">plusieurs fournisseurs du carnet nomment ce vendeur…</text>
  <rect x="240" y="218" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-09</text>
  <text x="322" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1044</text>
  <text x="438" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="223.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="552.0" y="234.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégrée</text>
  <text x="624" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">1044</text>
  <text x="684" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">intégrée</text>
  <rect x="240" y="248" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-08</text>
  <text x="322" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ap</text>
  <text x="398" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1043</text>
  <text x="438" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PV</text>
  <text x="468" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="253.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="552.0" y="264.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégrée</text>
  <text x="624" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">1043</text>
  <text x="684" y="264.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">intégrée</text>
  <rect x="240" y="278" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-08</text>
  <text x="322" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="438" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="283.0" width="103" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="575.5" y="294.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Test (non envoyée)</text>
  <text x="624" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif"></text>
  <text x="684" y="294.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">mode test : le service n'a pas été exécuté</text>
  <rect x="240" y="308" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-08</text>
  <text x="322" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">jde_ar</text>
  <text x="398" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="438" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="468" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="524" y="313.0" width="70" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="559.0" y="324.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Numéro pris</text>
  <text x="624" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">1041</text>
  <text x="684" y="324.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">numéro 1041 pris</text>
  <rect x="790" y="186" width="150" height="30" rx="6" fill="#0d1220" stroke="#4a9eff" strokeWidth="1"/>
  <text x="802" y="205" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">↻ Renvoyer</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tous les envois</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">N : le dernier envoi de chaque facture</text>
  <line x1="200" y1="105.0" x2="240" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les refus d'abord</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le motif dans le message</text>
  <line x1="200" y1="185.0" x2="524" y2="171" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mode test</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien n'est parti vers l'ERP</text>
  <line x1="200" y1="317.0" x2="524" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Renvoyer</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le dernier envoi refusé</text>
  <line x1="1000" y1="167.0" x2="940" y2="201" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="1000" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le document de l'ERP</text>
  <text x="1010" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son propre numéro</text>
  <line x1="1000" y1="257.0" x2="652" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Numéro pris</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">journalisé quand l'ERP le donne</text>
  <line x1="1000" y1="347.0" x2="792" y2="323" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpl-arrow)"/>
</svg>

**IT → Diagnostic → Journal des intégrations** liste les envois vers les ERP, **les refus d'abord**, puis les plus récents : **Modifié le**, **Modifié à**, **Intégration**, **Factures**, **Doc**, **Dct**, **Société**, **Résultat**, **Document ERP**, **Message**, **Modifié par**, **Dernier envoi**.

| Résultat | Signification |
|---|---|
| **Intégrée** | L'ERP l'a écrite : *Document ERP* porte son numéro. |
| **Refusée** | Un contrôle ou l'ERP l'a refusée : *Message* en donne le motif. |
| **Test (non envoyée)** | Envoi d'une intégration en mode test : rien n'est parti vers l'ERP. |
| **Numéro pris** | L'ERP a donné son numéro à une nouvelle facture. |

Le paramètre **Tous les envois**, au-dessus de la grille, vaut *N* : la liste présente le **dernier envoi** de chaque facture par chaque intégration ; *Y* présente tous les envois. Le menu de ligne d'un dernier envoi refusé propose **Renvoyer** (*Renvoyer la facture … à l'ERP ?*) : la facture repasse par les intégrations de sa nature, comme avec *Envoyer à l'ERP* sur sa page — une facture reçue avec la comptabilisation conservée avec elle.

---

## Envoyer une facture reçue à l'ERP \{#send-received\}

<svg viewBox="0 0 1200 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erpp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erpp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erpp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erpp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="280" rx="14" fill="url(#erpp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Envoyer à l'ERP — JD Edwards payables</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-0042 · Gamma SAS · 1 440,00 EUR — une pièce avec un élément de paiement et une ligne d'imputation par ligne</text>
  <text x="240.0" y="92" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Fournisseur (carnet d'adresses)</text>
  <rect x="240.0" y="98" width="232" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250.0" y="113.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">1001 – Gamma SAS  ▾</text>
  <text x="240.0" y="136" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Trouvé par le SIREN 123456789 — ou en choisir un autre</text>
  <text x="484.0" y="92" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Centre de coûts</text>
  <rect x="484.0" y="98" width="232" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="494.0" y="113.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Vide : celui du fournisseur (100)  ▾</text>
  <text x="728.0" y="92" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Compte de charge (par défaut)</text>
  <rect x="728.0" y="98" width="232" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="738.0" y="113.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">100.6064 – Achats  ▾</text>
  <text x="728.0" y="136" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Une ligne sans compte propre le prend</text>
  <rect x="240" y="154" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">#</text>
  <text x="276" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉSIGNATION</text>
  <text x="466" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HT</text>
  <text x="532" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="592" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE FISCAL (ERP)</text>
  <text x="762" y="171.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPTE (ERP)</text>
  <rect x="240" y="186" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <text x="276" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Contrat de maintenance</text>
  <text x="466" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 000,00</text>
  <text x="532" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">200,00</text>
  <text x="592" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Celui du fournisseur (FR20) ▾</text>
  <text x="762" y="202.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Le compte de la facture ▾</text>
  <rect x="240" y="216" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <text x="276" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Pièces détachées</text>
  <text x="466" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">200,00</text>
  <text x="532" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">40,00</text>
  <text x="592" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FR20 ▾</text>
  <text x="762" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">100.6061 ▾</text>
  <line x1="240" y1="256" x2="960" y2="256" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="278" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Gardé avec la facture : Renvoyer, depuis le journal des intégrations, l'utilise aussi.</text>
  <rect x="643" y="266" width="65" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="675.5" y="280.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="716" y="266" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="759.5" y="280.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="811" y="266" width="149" height="22" rx="5" fill="url(#erpp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="885.5" y="280.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer et envoyer</text>
  <rect x="20" y="86" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="101" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le fournisseur</text>
  <text x="30" y="114" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">trouvé par SIREN, TVA ou nom</text>
  <line x1="200" y1="103.0" x2="240" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vide : celui du fournisseur</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">code fiscal de la ligne</text>
  <line x1="200" y1="217.0" x2="602" y2="205" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Gardé avec la facture</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">repris par Renvoyer</text>
  <line x1="200" y1="307.0" x2="240" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Centres et comptes</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">de la société de la facture</text>
  <line x1="1000" y1="113.0" x2="960" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le compte d'une ligne</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : celui de la facture</text>
  <line x1="1000" y1="217.0" x2="940" y2="225" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer et envoyer</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou Enregistrer seulement</text>
  <line x1="1000" y1="307.0" x2="940" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erpp-arrow)"/>
</svg>

Sur une facture reçue, **Plateforme → Envoyer à l'ERP** ouvre d'abord **sa comptabilisation**, dans une fenêtre qui porte le nom des intégrations de factures reçues :

| Partie | Contenu |
|---|---|
| **Fournisseur (carnet d'adresses)** | Le fournisseur choisi sur la facture, sinon celui dont le SIREN, le numéro de TVA ou le nom est celui du vendeur — la ligne en dessous indique comment il a été trouvé, ou que plusieurs fournisseurs nomment le vendeur, ou aucun : il se choisit alors ici. |
| **Centre de coûts** | Un centre de la société de la facture ; vide : celui du fournisseur. |
| **Compte de charge (par défaut)** | Le compte d'une ligne qui n'a pas le sien. |
| **Lignes** | Chaque ligne avec sa désignation, son HT et sa TVA, son **Code fiscal (ERP)** — vide : celui du fournisseur — et son **Compte (ERP)** — vide : celui de la facture. |

**Enregistrer** conserve la comptabilisation avec la facture — *Renvoyer*, depuis le journal, l'utilise aussi ; **Enregistrer et envoyer** l'envoie aussitôt. Un refus s'affiche dans la fenêtre, qui reste ouverte avec les choix faits.

---

## Demander à l'assistant \{#assistant\}

L'[assistant](../../liberty/framework/ai-assistant.md) de Liberty — dans la conversation et par [MCP](../../liberty/framework/mcp.md) — dispose de deux outils ERP :

- **`nomaubl_erp_status`** lit une facture face à l'ERP : émise ou reçue, chaque intégration active et la situation de la facture — *déjà intégrée* (le document de l'ERP), *prête*, ou *refusée* avant l'ERP et pourquoi —, les éléments de sa comptabilisation et ses derniers envois. Il n'envoie rien.
- **`nomaubl_erp_send`** l'envoie, comme *Envoyer à l'ERP* : il propose une carte qui indique ce que fera chaque intégration, et rien ne part tant que l'utilisateur ne l'applique pas — proposé quand les outils d'écriture de l'assistant sont activés.

Trois guides conduisent l'assistant pas à pas : *Une facture et l'ERP : envoyée, refusée, renvoyée*, *Saisir une facture fournisseur à la main et l'envoyer à l'ERP*, et *Le carnet d'adresses : clients et fournisseurs*.

---

## Accès

**Paramétrage → Intégrations → Intégrations ERP** est réservé au rôle *Administrateur de la facturation électronique*. L'opérateur envoie les factures à l'ERP — depuis l'éditeur, la page d'une facture, *Renvoyer* et l'assistant — ; le lecteur et l'opérateur consultent le **journal des intégrations** — voir [Rôles](./setup.md#roles). Les tables correspondantes sont créées par **Créer les tables de nomaubl** — voir [Les tables de la facturation](./setup.md#invoicing-tables).

---

## Conseils & bonnes pratiques

- **Garder le mode test tant que le journal n'est pas satisfaisant.** Un test exécute tous les contrôles sur de vraies factures et n'envoie rien ; le désactiver, puis activer l'intégration.
- **Renseigner d'abord les données de référence.** La plupart des refus viennent du carnet d'adresses — un client absent, une explication fiscale vide —, des centres de coûts ou des comptes : les synchroniser depuis JD Edwards avant le premier envoi.
- **Corriger, puis renvoyer.** Un refus indique quoi corriger et où ; la facture reste enregistrée et repart une fois corrigée — jamais en double.
- **Utiliser Insérer une valeur.** La liste nomme chaque valeur de la facture en toutes lettres : aucun nom à retenir, aucune faute de frappe entre les accolades.
