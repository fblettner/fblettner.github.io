---
title: Données de référence
description: "Le menu Données de référence de NomaUBL : Articles, Carnet d'adresses (en tant que client, en tant que fournisseur, type de transaction), Centres de coûts, Comptes et Codes TVA — ce que l'éditeur de facture propose et ce sur quoi une facture est comptabilisée dans l'ERP ; saisis à la main ou synchronisés depuis JD Edwards par la tâche nomaubl-reference-sync et ses interfaces, une ligne saisie à la main conservée, une ligne disparue de l'ERP signalée ; une synchronisation par environnement ; qui peut les lire et les modifier."
keywords: [NomaUBL, données de référence, articles, carnet d'adresses, clients, fournisseurs, centres de coûts, comptes, codes TVA, type de transaction, explication fiscale, compte de produit, nomaubl-reference-sync, interfaces, F4101, F0101, F03012, F0401, F0006, F0901, F4008, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Données de référence

Le menu **Données de référence** contient ce que propose l'[éditeur de facture](./invoicing.md) et ce sur quoi une facture est comptabilisée dans l'ERP : **Articles**, **Carnet d'adresses**, **Centres de coûts**, **Comptes** et **Codes TVA**. Chaque environnement a ses propres lignes — test et production restent séparés. Les lignes sont saisies à la main, ou copiées depuis JD Edwards par la tâche `nomaubl-reference-sync`.

Les données de référence sont stockées à côté des tables de NomaUBL, dans sa base. Elles servent à la [facturation](./invoicing.md) et aux [intégrations ERP](../management/erp-integrations.md) ; le traitement des documents source ne les lit pas.

Chaque écran est une grille — filtres, vues, colonnes, export ; une ligne ouvre sa fiche, dont les champs sont répartis en onglets. Les fiches se terminent par l'onglet **Origine et modifications** : *Origine* (`jde` pour une ligne synchronisée, `manual` pour une ligne saisie ici), *Disparu de l'ERP* (le jour où l'ERP a cessé de la fournir), et l'auteur, la date, le programme et le poste de la dernière modification.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlrd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlrd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlrd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlrd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="376" rx="14" fill="url(#nlrd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Carnet d'adresses</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les clients à qui s'adresse une facture et les fournisseurs d'où vient une facture reçue — carnet d'adresses JD Edwards, synchronisé.</text>
  <rect x="240" y="80" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="293.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Ajouter une ligne</text>
  <rect x="353" y="80" width="97" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="401.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <rect x="456" y="80" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="477.0" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues</text>
  <rect x="504" y="80" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="532.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="567" y="80" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="598.0" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="635" y="80" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="666.0" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <text x="1080" y="95" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4 lignes</text>
  <rect x="240" y="114" width="520" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPTE</text>
  <text x="310" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RAISON SOCIALE</text>
  <text x="420" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIREN</text>
  <text x="504" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VILLE</text>
  <text x="564" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="622" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FOURNISSEUR</text>
  <text x="694" y="131.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ORIGINE</text>
  <rect x="240" y="146" width="520" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1001</text>
  <text x="310" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="420" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="504" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Lyon</text>
  <rect x="564" y="151.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="580.0" y="162.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <rect x="622" y="151.0" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="638.0" y="162.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <text x="694" y="162.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">jde</text>
  <rect x="240" y="176" width="520" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1002</text>
  <text x="310" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="420" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">987654321</text>
  <text x="504" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Paris</text>
  <rect x="564" y="181.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="580.0" y="192.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <rect x="622" y="181.0" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="638.0" y="192.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <text x="694" y="192.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">jde</text>
  <rect x="240" y="206" width="520" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2001</text>
  <text x="310" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="420" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">456789123</text>
  <text x="504" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Nantes</text>
  <rect x="564" y="211.0" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="580.0" y="222.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <rect x="622" y="211.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="638.0" y="222.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <text x="694" y="222.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">jde</text>
  <rect x="240" y="236" width="520" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME-2</text>
  <text x="310" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME Services</text>
  <text x="420" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="504" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Lyon</text>
  <rect x="564" y="241.0" width="32" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="580.0" y="252.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <rect x="622" y="241.0" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="638.0" y="252.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <text x="694" y="252.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">manual</text>
  <rect x="776" y="114" width="304" height="262" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="788" y="134" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ACME — fiche</text>
  <rect x="788" y="146" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="158.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Adresse</text>
  <rect x="788" y="167" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="179.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Adresse et contact</text>
  <rect x="788" y="188" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="200.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Conditions habituelles</text>
  <rect x="788" y="209" width="280" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.0" y="221.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En tant que client</text>
  <rect x="788" y="230" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="242.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">En tant que fournisseur</text>
  <rect x="788" y="251" width="280" height="18" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="928.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Origine et modifications</text>
  <text x="788" y="288" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE TRANSACTION</text>
  <rect x="788" y="294" width="180" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="798" y="309.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="954" y="310" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="788" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE TVA</text>
  <rect x="788" y="340" width="100" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="798" y="355.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">FR20</text>
  <text x="902" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXPLICATION FISCALE</text>
  <rect x="902" y="340" width="150" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="912" y="355.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">V</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Saisie manuelle</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Ajouter une ligne — administrateurs</text>
  <line x1="200" y1="99.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le n° d'adresse JD Edwards</text>
  <line x1="200" y1="187.0" x2="250" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="360" y="412" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="370" y="427" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Client / Fournisseur</text>
  <text x="370" y="440" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une adresse peut être les deux</text>
  <line x1="540" y1="429.0" x2="580" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="580" y="412" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="590" y="427" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Origine</text>
  <text x="590" y="440" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jde (synchronisée) ou manual (saisie)</text>
  <line x1="580" y1="429.0" x2="710" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="1120" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En tant que client</text>
  <text x="1130" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, code et explication fiscale</text>
  <line x1="1120" y1="227.0" x2="1068" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
  <rect x="1120" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Code + explication fiscale</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'utilise JD Edwards</text>
  <line x1="1120" y1="347.0" x2="1052" y2="352" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrd-arrow)"/>
</svg>

---

## Articles \{#items\}

**Données de référence → Articles** : ce dont part une ligne de facture. Une ligne créée à partir d'un article en reprend la désignation, l'unité, le prix, la TVA et les identifiants — voir [Une ligne part de l'article](./invoicing.md#items).

| Onglet | Champs |
|---|---|
| **Article** | *Article* (le code, la clé), *Désignation*, *Famille*, *Actif*, *Description détaillée*. |
| **Prix et TVA** | *Prix unitaire*, *Devise*, *Unité*, *Code TVA*, *Taux de TVA (%)*, *Motif d'exonération*, **Compte de produit (ERP)** — le compte général que prend d'abord la ligne d'une facture ERP. |
| **Identifiants** | *GTIN*, *Classification*, *Liste de classification*. |
| **Origine et modifications** | *Origine*, *N° d'article JD Edwards*, *Disparu de l'ERP*, les champs de suivi. |

Le **Code TVA** se choisit parmi les codes fiscaux de l'ERP en vigueur ([Codes TVA](#tax-codes)) — ou, sans ERP, parmi les catégories de TVA AFNOR de NomaUBL. Un article doté de son propre code TVA le garde sur ses lignes (taux réduit, article exonéré) ; un article sans code prend celui du client. JD Edwards ne porte pas de code TVA sur l'article : la synchronisation n'en écrit jamais, pas plus que le compte de produit, et conserve ce qui est défini ici.

---

## Carnet d'adresses \{#address-book\}

**Données de référence → Carnet d'adresses** : les clients à qui s'adresse une facture et les fournisseurs d'où vient une facture reçue. Une adresse par numéro d'adresse JD Edwards (*Compte*), marquée **Client**, **Fournisseur** ou les deux. L'éditeur de facture propose les clients actifs sur une facture client et les fournisseurs actifs sur une [facture fournisseur](./invoicing.md#supplier-invoices) ; une facture reçue envoyée à l'ERP y retrouve son fournisseur.

| Onglet | Champs |
|---|---|
| **Adresse** | *Compte*, *Raison sociale*, *Nom commercial*, *Actif*, *Client*, *Fournisseur*, *SIREN*, *SIRET*, *N° de TVA*, *Adresse électronique*, *Son schéma*. |
| **Adresse et contact** | *Rue*, *Complément d'adresse*, *Code postal*, *Ville*, *Pays*, *Contact*, *E-mail*, *Téléphone*. |
| **Conditions habituelles** | *Devise*, *Moyen de paiement*, *Délai de paiement (jours)* (l'échéance, en jours après la date d'émission), *Référence acheteur*, *Centre de coûts*, *Conditions de paiement*. |
| **En tant que client** | *Type de transaction*, *Code TVA*, *Explication fiscale*. |
| **En tant que fournisseur** | *Code TVA*, *Explication fiscale*. |

### En tant que client, en tant que fournisseur \{#as-customer\}

- **Type de transaction** — B2B, B2G, B2C, B2BINT…, les types de document de NomaUBL tels que l'installation les décrit : la façon dont NomaUBL considère les factures de ce client, sauf si le modèle ou la facture en indique une autre — voir [La section Intégration](./invoicing.md#integration). La synchronisation ne l'écrit jamais : il se définit ici.
- **Code TVA** et **Explication fiscale** — ce avec quoi JD Edwards comptabilise la facture : ceux du client (issus de son paramétrage clients) sur une facture émise, ceux du fournisseur (issus de son paramétrage fournisseurs) sur une facture reçue, sauf si une ligne a son propre code. Un code fiscal sans explication est refusé avant tout appel à l'ERP — voir [Contrôles avant tout service](../management/erp-integrations.md#checks).
- **Centre de coûts** (*Conditions habituelles*) — où l'ERP enregistre la facture quand celle-ci n'en indique pas.

---

## Centres de coûts \{#business-units\}

**Données de référence → Centres de coûts** : les centres de coûts sous lesquels une facture est comptabilisée — établissement, centre de coûts. Champs : *Centre de coûts* (la clé), *Nom*, *Société*, *Type de centre de coûts*, *Actif*. L'éditeur de facture propose ceux de la société de la facture — voir [Les comptes de la société de la facture](./invoicing.md#company-accounts).

---

## Comptes \{#accounts\}

**Données de référence → Comptes** : les comptes généraux où se répartit le montant d'une facture — les comptes mouvementables seulement. Champs : *Compte* (*centre de coûts.objet.sous-compte*, la clé), *Nom*, *Société*, *Centre de coûts*, *Compte objet*, *Détail*, *Code de comptabilisation*, *Actif*. L'éditeur de facture ne lit que les comptes de la société de la facture ; l'écran affiche au plus 10 000 lignes — filtrer sur *Société* pour voir les comptes d'une société.

---

## Codes TVA \{#tax-codes\}

**Données de référence → Codes TVA** : les codes fiscaux de l'ERP, en lecture seule — seule la synchronisation les alimente. Champs : *Code fiscal*, *Description*, *Taux de TVA (%)*, *En vigueur du*, *En vigueur jusqu'au*, *Actif*, *Disparu de l'ERP*, *Modifié le*. Une ligne par taux daté : l'éditeur propose, pour chaque code, la ligne en vigueur ce jour.

C'est parmi eux que se choisissent le *Code TVA* d'un article et le code des [lignes d'une facture ERP](./invoicing.md#erp-lines). Un code devient la catégorie et le taux de TVA de l'UBL par les valeurs UBL par défaut ([Taux de TVA par code source](../ubl-tools/ubl-defaults/vat-categories.md#vat-rate-by-source)), comme NomaUBL convertit les factures de JD Edwards.

---

## Alimentation depuis JD Edwards \{#sync\}

La tâche **`nomaubl-reference-sync`** — *Articles et carnet d'adresses depuis JD Edwards* dans **Synchronisation → Tâches planifiées** ([Tâches planifiées](../sync/scheduled-jobs/overview.md)) — alimente les cinq écrans depuis JD Edwards, une étape par écran : *items*, *address-book*, *business-units*, *accounts*, *tax-codes*. Sa planification *Every night* (02:30) est livrée désactivée. Exécuter d'abord `nomaubl-init-db` une fois : cette tâche crée les tables — voir [Les tables de facturation](../installation/application.md#invoicing-tables).

Chaque étape est une interface de **Liberty Next → Construire → Interfaces** — voir [Interfaces](../../liberty/framework/interfaces.md) :

| Étape | Interface |
|---|---|
| items | `nomaubl_items_jde` |
| address-book | `nomaubl_address_book_jde` |
| business-units | `nomaubl_business_units_jde` |
| accounts | `nomaubl_accounts_jde` |
| tax-codes | `nomaubl_tax_codes_jde` |

Fonctionnement de la synchronisation :

- **Fusion** sur l'environnement et la clé JD Edwards : une ligne apportée est ajoutée ou mise à jour (*Origine* `jde`).
- **Une ligne saisie à la main** (*Origine* `manual`) n'est jamais modifiée.
- **Une ligne que JD Edwards ne fournit plus** n'est jamais supprimée — un modèle peut encore la citer : *Disparu de l'ERP* prend la date de sa disparition, et la ligne sort des listes de l'éditeur.
- **Ce que la synchronisation n'écrit pas est conservé** : le code TVA et le compte de produit d'un article, le type de transaction d'un client.
- **L'environnement de l'exécution** : les lignes sont écrites pour l'environnement NomaUBL sur lequel la tâche s'exécute — l'*Environnement* de la tâche, ou celui de sa planification (une planification par environnement) ; à défaut, l'environnement principal. Lancée à la main, la tâche alimente l'environnement choisi dans *Exécuter avec des paramètres*. Les articles, le carnet d'adresses, les centres de coûts, les comptes et les codes TVA de chaque environnement viennent ainsi de JD Edwards, chaque environnement gardant ses propres lignes.

:::info[Spécifique à JDE]
Les sources : les articles (F4101) avec leur prix de base (F4106 — sans établissement, client ni groupe, en EUR, le prix qui expire le plus tard) ; le carnet d'adresses (les adresses F0101 marquées A/R ou A/P) avec le fichier clients (F03012) ou le fichier fournisseurs (F0401), l'adresse (F0116), les conditions de paiement (F0014) et l'e-mail (F01151) ; les centres de coûts (F0006) ; les comptes mouvementables (F0901) ; les taux et zones fiscales (F4008). Les codes de JD Edwards ne sont pas ceux de l'UBL : les interfaces traduisent l'unité (UOM → UN/ECE rec. 20) et le moyen de paiement (→ UNCL 4461), et lisent le prix en EUR — à adapter à l'installation.
:::

Avec un autre ERP, les lignes sont saisies à la main, ou apportées dans les mêmes écrans par une interface propre à l'installation.

---

## Qui peut lire et modifier \{#rights\}

| Rôle | Données de référence |
|---|---|
| Lecteur de la facturation électronique | Lit tous les écrans. |
| Opérateur de la facturation électronique | Lit tous les écrans ; crée des factures à partir d'eux. |
| Administrateur de la facturation électronique | Ajoute, modifie et supprime des lignes — sauf dans *Codes TVA*, en lecture seule pour tous. |

*Lecteur – toutes applications* lit aussi tous les écrans. Voir [Rôles](../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Lancer la synchronisation avant la première facture**, puis activer sa planification nocturne : les listes de l'éditeur suivent JD Edwards sans saisie.
- **Définir ici ce que JD Edwards ne porte pas** — le type de transaction d'un client, le code TVA ou le compte de produit propre à un article : la synchronisation le conserve.
- **Saisir à la main une adresse manquante** plutôt qu'attendre la prochaine synchronisation : elle est conservée, et la synchronisation ne l'écrase jamais.
- **Un refus signale une explication fiscale manquante ?** Compléter l'onglet du client ou du fournisseur ici, ou le fichier clients ou fournisseurs de JD Edwards avant la prochaine synchronisation.
