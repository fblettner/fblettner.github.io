---
title: Statuts transmis
description: "NomaUBL Au quotidien → Statuts transmis : chaque statut de cycle de vie que NomaUBL transmet à la Plateforme Agréée sous forme de CDAR — 212 Encaissée par règlement reçu, 211 Paiement transmis par règlement fournisseur, les statuts de l'acheteur sur les factures reçues — avec son état, le montant par taux de TVA, les contrôles AFNOR, l'envoi, la reconstruction, la vérification auprès de la plateforme et la tâche des accusés de réception ; les règlements lus dans JD Edwards ou tout ERP par la tâche Paiements encaissés (212)."
keywords: [NomaUBL, statuts transmis, CDAR, statut de cycle de vie, 212 Encaissée, règlement reçu, 211 Paiement transmis, règlement fournisseur, statut acheteur, 204, 205, 206, 207, 208, 210, accusé de réception, cdar-import, cdar-status, Paiements encaissés (212), accusés de réception des statuts, AFNOR, F564263, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Statuts transmis

**Au quotidien → Statuts transmis** liste chaque **statut de cycle de vie que NomaUBL transmet à la plateforme** sous forme de message de statut (CDAR) : **212 Encaissée** pour chaque règlement reçu sur une facture émise, **211 Paiement transmis** pour chaque règlement fait à un fournisseur, et les **statuts de l'acheteur** posés sur les factures reçues (204 à 211). Chaque ligne est un message, avec sa facture, son règlement, son état et le dernier mot des contrôles ou de la plateforme ; depuis la liste, un message s'envoie, se reconstruit après correction, se vérifie auprès de la plateforme ou se télécharge.

Transmettre un statut ne change jamais le statut de la facture dans NomaUBL : la facture évolue quand la plateforme renvoie son propre statut, par la [récupération des statuts](./retrieve-statuses.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="sst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="sst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="sst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="sst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="346" rx="14" fill="url(#sst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Statuts transmis</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les statuts de cycle de vie transmis à la plateforme sous forme de CDAR : 212 Encaissée pour chaque règlement reçu, les statuts de l'acheteur…</text>
  <rect x="240" y="82" width="212" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="346.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ Vérifier auprès de la plateforme</text>
  <rect x="460" y="82" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="529.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ Lire les règlements</text>
  <rect x="607" y="82" width="206" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="710.0" y="96.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyer · Vérifier · Reconstruire</text>
  <rect x="944" y="82" width="137" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="945" y="83" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="975.5" y="97.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="1007" y1="87" x2="1007" y2="101" stroke="#334155" strokeWidth="1"/>
  <text x="1044.0" y="97.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="118" width="840" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <text x="422" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NUMÉRO DE FACTURE</text>
  <text x="548" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIERS</text>
  <text x="632" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉFÉRENCE</text>
  <text x="738" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENCAISSÉ LE</text>
  <text x="820" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MONTANT</text>
  <text x="892" y="135.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <rect x="240" y="150" width="840" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="272" y="155.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="302.0" y="166.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Encaissée</text>
  <text x="422" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="548" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="632" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0042</text>
  <text x="738" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-22</text>
  <text x="820" y="166.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 479.64</text>
  <rect x="892" y="155.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="910.5" y="166.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Prêt</text>
  <rect x="240" y="180" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="272" y="185.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="302.0" y="196.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Encaissée</text>
  <text x="422" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00118</text>
  <text x="548" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="632" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0041</text>
  <text x="738" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-21</text>
  <text x="820" y="196.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">715.00</text>
  <rect x="892" y="185.0" width="79" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="931.5" y="196.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Échec d’envoi</text>
  <rect x="240" y="210" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="272" y="215.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="302.0" y="226.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Encaissée</text>
  <text x="422" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00109</text>
  <text x="548" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="632" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0040</text>
  <text x="738" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-20</text>
  <text x="820" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 695.99</text>
  <rect x="892" y="215.0" width="46" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="915.0" y="226.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyé</text>
  <rect x="240" y="240" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <rect x="272" y="245.0" width="98" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="321.0" y="256.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paiement transmis</text>
  <text x="422" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">GS-7781</text>
  <text x="548" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="632" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0039</text>
  <text x="738" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-18</text>
  <text x="820" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">506.39</text>
  <rect x="892" y="245.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="917.5" y="256.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Accepté</text>
  <rect x="240" y="270" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <rect x="272" y="275.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="302.0" y="286.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Encaissée</text>
  <text x="422" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00131</text>
  <text x="548" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="632" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">PAY-2026-0038</text>
  <text x="738" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2026-10-18</text>
  <text x="820" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">71.98</text>
  <rect x="892" y="275.0" width="65" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="924.5" y="286.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En attente</text>
  <rect x="240" y="300" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <rect x="272" y="305.0" width="60" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="302.0" y="316.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En litige</text>
  <text x="422" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">GS-7790</text>
  <text x="548" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="632" y="316.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="738" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="820" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="892" y="305.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="915.0" y="316.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refusé</text>
  <text x="240" y="346" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Une ligne ouvre sa Synthèse et son onglet CDAR · menu : Ouvrir la facture, Envoyer, Vérifier, Reconstruire, Télécharger le CDAR</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier auprès de la plateforme</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tout statut pas encore acquitté</text>
  <line x1="200" y1="93.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lire les règlements</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la tâche des règlements, aussitôt</text>
  <line x1="200" y1="167.0" x2="410" y2="105" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Statut transmis</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">212 · 211 · statuts acheteur</text>
  <line x1="200" y1="257.0" x2="272" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="1120" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une sélection</text>
  <text x="1130" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">envoyer, vérifier, reconstruire</text>
  <line x1="1120" y1="93.0" x2="793" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="1120" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État</text>
  <text x="1130" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Prêt · Envoyé · Accepté · Refusé…</text>
  <line x1="1120" y1="187.0" x2="1040" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="1120" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Règlement</text>
  <text x="1130" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">référence, date, montant TTC</text>
  <line x1="1120" y1="297.0" x2="780" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
</svg>

---

## D'où viennent les statuts \{#sources\}

| Source | Statuts | Comment |
|---|---|---|
| **Règlements reçus** | 212 *Encaissée* | Lus dans l'ERP par la tâche [Paiements encaissés (212)](#payments), un message par règlement d'une facture B2B émise. |
| **Règlements fournisseurs** | 211 *Paiement transmis* | Lus par la même tâche quand une *Supplier payments query* est réglée : un message sur la facture reçue que le règlement solde, retrouvée par le numéro de facture du fournisseur et son SIREN. |
| **Un règlement saisi à la main** | 212 *Encaissée* | **Paiement encaissé** (menu *Plateforme* de la facture) sur une facture B2B émise déjà présente à la plateforme (date, montant TTC, référence facultative) — voir [Actions sur une facture](../application/invoice-actions.md). Envoyé aussitôt. |
| **Un statut posé sur une facture reçue** | 204 *Prise en charge*, 205 *Approuvée*, 206 *Approuvée partiellement*, 207 *En litige*, 208 *Suspendue*, 210 *Refusée*, 211 *Paiement transmis* | **Positionner un statut** (menu *Plateforme*) avec la plateforme pour cible : un motif de la liste AFNOR du statut (obligatoire pour 206, 207, 208 et 210), l'action attendue du fournisseur, un commentaire, et pour 211 la date et le montant payé — voir [Actions sur une facture](../application/invoice-actions.md). Envoyé aussitôt. |
| **Une autre application** | Les mêmes statuts acheteur | Une application de validation ou de comptabilité fournisseurs transmet un statut acheteur par l'API, en désignant la facture reçue par son numéro et le SIREN, le SIRET ou le numéro de TVA de son fournisseur — voir la [référence de l'API](/nomaubl/api-reference) (`POST /api/cdar/buyer-status`). |

Chaque message est construit en CDAR — le montant réparti par taux de TVA de la facture — et **contrôlé par le XSD et les règles AFNOR** avant l'envoi ; la page [Schematrons](../references/schematrons.md) présente ces règles avec les autres. Un règlement n'est jamais transmis deux fois.

### La tâche des règlements \{#payments\}

La tâche planifiée **Paiements encaissés (212)** (`cdar-payments`) lit les règlements, construit et contrôle leurs messages, puis envoie ceux qui sont prêts. Son intervalle se règle dans son éditeur, dans les [Tâches planifiées](./scheduled-jobs/overview.md#polls) (`0` = arrêtée) ; **Lire les règlements**, sur cette page, la lance aussitôt et attend sa fin.

Ce qu'elle lit se règle dans les paramètres e-invoicing, onglet *Status* — voir [E-Invoicing](../configuration/system/einvoicing.md) ; ces champs sont libellés en anglais :

| Paramètre | Rôle |
|---|---|
| **Payments source** | Le connecteur SQL qui renvoie les règlements, par ex. `jde-sql`. Aucun : aucun règlement n'est lu. |
| **Payments query** | La requête de ce connecteur, choisie parmi ses requêtes ; `getPayments` par défaut. Elle renvoie les colonnes `DOC`, `DCT`, `KCO`, `PAYMENT_ID`, `PAYMENT_DATE`, `AMOUNT` (TTC, dans la devise de la facture), `CURRENCY`. |
| **Invoices** | **Every B2B invoice** (toutes les factures B2B) ou **VAT due on payment only** (TVA exigible à l'encaissement, où le 212 est obligatoire). |
| **Days read back** | Les règlements des N derniers jours (`30` par défaut) ; un règlement déjà transmis ne l'est jamais une seconde fois. |
| **Supplier payments query** | Facultatif : la requête des règlements faits aux fournisseurs, par ex. `getSupplierPayments`, transmis en 211 *Paiement transmis*. |

Un règlement dont NomaUBL ne détient pas la facture, une facture reçue, une facture qui n'est pas B2B ou — avec *VAT due on payment only* — une facture dont la TVA n'est pas exigible à l'encaissement est écarté. Un règlement dont la facture n'est pas encore à la plateforme reste **En attente** et est reconstruit à l'exécution suivante. Les encaissements annulés ne sont pas lus.

:::info[Spécifique à JDE]
Le connecteur `jde-sql` est livré avec les requêtes *Payments received* (`getPayments` : les encaissements de F03B14, datés par la date d'encaissement de F03B13) et *Supplier payments* (`getSupplierPayments` : F0414 par règlement et facture fournisseur). Un autre ERP — SAP, NetSuite, un ERP spécifique — se lit par son propre connecteur SQL et une requête qui renvoie les mêmes colonnes.
:::

---

## La liste \{#list\}

Les messages les plus récents viennent en tête, jusqu'à 2 000 — l'écran le signale quand NomaUBL en détient davantage. Les mêmes lignes s'affichent en **Tableau** (trié, filtré, groupé, exporté) ou en **Graphique**.

| Colonne | Contenu |
|---|---|
| **Statut** | Le statut transmis : *Encaissée*, *Paiement transmis*, un statut acheteur. |
| **Numéro de facture**, **Tiers**, **Société** | La facture concernée par le statut. |
| **Référence**, **Encaissé le**, **Montant**, **Devise** | Le règlement (un statut acheteur autre que 211 n'en a pas). |
| **État** | L'avancement du message — voir [États](#states). |
| **Message du statut** | Les anomalies des contrôles, le motif d'un refus ou la réponse de la plateforme. |
| **Mis à jour** | La dernière modification du message. |

### États \{#states\}

| État | Signification |
|---|---|
| **En attente** | La facture n'est pas encore à la plateforme : le message est reconstruit à l'exécution suivante de la tâche. |
| **Invalide** | Le message a échoué aux contrôles (XSD ou règles AFNOR) : les anomalies en donnent la raison. Corriger la facture, puis **Reconstruire**. |
| **Prêt** | Contrôlé, pas encore envoyé. Sans point d'accès `cdar-import` sur le connecteur de la plateforme, les messages restent à cet état. |
| **Envoyé** | Déposé à la plateforme ; son accusé de réception est attendu. |
| **Accepté** | La plateforme l'a accepté. |
| **Refusé** | La plateforme l'a refusé, avec son motif. Corriger, puis **Reconstruire** : le message part sous un nouvel identifiant. |
| **Échec d'envoi** | L'envoi a échoué ; il est retenté à l'exécution suivante, ou par **Envoyer**. |

### Un message \{#message\}

Un clic sur une ligne ouvre le message : l'onglet **Synthèse** (état, mise à jour, facture, tiers, société, statut, référence, date d'encaissement, montant, devise, identifiant du message, identifiant du flux sur la plateforme, message du statut) et l'onglet **CDAR** — le montant **Par taux de TVA**, les **Anomalies** une par ligne, et le **CDAR** tel que construit.

---

## Actions \{#actions\}

| Action | Où | Effet |
|---|---|---|
| **Vérifier auprès de la plateforme** | Barre d'outils | Demande à la plateforme ce que sont devenus tous les messages envoyés et pas encore acquittés. Un utilisateur limité à certaines sociétés choisit plutôt les messages. |
| **Lire les règlements** | Barre d'outils | Lance aussitôt la tâche *Paiements encaissés (212)* et attend sa fin ; la réponse en donne le bilan. |
| **Envoyer** | Ligne ou sélection | Envoie les messages **Prêt** ou en **Échec d'envoi** — après confirmation pour une sélection (*Envoyer N statut(s) à la plateforme maintenant ?*). |
| **Vérifier auprès de la plateforme** | Ligne ou sélection | Demande l'accusé de réception des messages **Envoyé**. |
| **Reconstruire** | Ligne ou sélection | Reconstruit et contrôle de nouveau un message non envoyé ou refusé — après correction de la facture, ou une fois la facture arrivée à la plateforme. |
| **Télécharger le CDAR** | Ligne | Télécharge le message tel que construit, nommé d'après son identifiant. |
| **Ouvrir la facture** | Ligne | Ouvre la facture. |

Chaque réponse tient en une ligne : combien de messages ont été envoyés, vérifiés, acceptés, refusés, ou ce qui les a arrêtés.

---

## L'accusé de réception de la plateforme \{#acknowledgement\}

Un message envoyé attend l'accusé de réception de la plateforme. La tâche planifiée **Accusés de réception des statuts (CDAR)** (`cdar-status`) demande à la plateforme, par le point d'accès `cdar-status` du connecteur e-invoicing de la société, ce que sont devenus les messages **Envoyé** — son intervalle se règle dans son éditeur, dans les [Tâches planifiées](./scheduled-jobs/overview.md#polls), `0` = arrêtée. Un message accepté passe à **Accepté** ; un message refusé à **Refusé**, avec le motif de la plateforme ; un message en cours de traitement reste **Envoyé**.

Un statut transmis ajoute aussi la ligne *Statut transmis à la plateforme* (`9918`) à l'historique de la facture, avec le règlement et l'identifiant du flux.

---

## Mise en place \{#setup\}

1. Ajouter au connecteur de la plateforme le point d'accès `cdar-import` (dépôt d'un message de statut) et le point d'accès `cdar-status` (la même consultation de flux que `report-status`) — voir [Connecteurs API](../configuration/api-connectors.md).
2. Choisir la **Payments source** et ses requêtes dans les paramètres e-invoicing, onglet *Status*.
3. Donner un intervalle aux tâches *Paiements encaissés (212)* et *Accusés de réception des statuts (CDAR)* dans les [Tâches planifiées](./scheduled-jobs/overview.md). Depuis un cron, les mêmes exécutions s'écrivent `nomaubl.sh cdar-payments <env>` et `nomaubl.sh cdar-status <env>` — voir [Ligne de commande](../management/command-line.md#cdar).

---

## Accès

**Au quotidien → Statuts transmis** se consulte avec les rôles *Lecteur de la facturation électronique*, *Opérateur de la facturation électronique* et *Administrateur de la facturation électronique*. Chaque appel est fait au nom de l'utilisateur connecté : NomaUBL ne lui montre que les factures qu'il peut voir, et **Envoyer**, **Vérifier auprès de la plateforme**, **Reconstruire** et **Lire les règlements** demandent l'action **integration-run** dans son [rôle](../configuration/security/roles.md) NomaUBL. Un statut acheteur posé sur une facture demande le droit de transmettre un statut à la plateforme. Chaque modification est journalisée avec son auteur.

---

## Conseils & bonnes pratiques

- **Commencer sans envoyer.** Avant d'ajouter le point d'accès `cdar-import`, laisser la tâche construire les messages : ils restent **Prêt** et montrent ce qui serait transmis, avec leurs anomalies.
- **Traiter d'abord les messages Invalide.** Leurs anomalies désignent le champ de la facture à corriger ; **Reconstruire** contrôle ensuite le message de nouveau.
- **Laisser les messages En attente.** Un règlement dont la facture n'est pas encore à la plateforme est repris à chaque exécution jusqu'à l'arrivée de la facture.
- **Vérifier avant de relancer.** *Vérifier auprès de la plateforme* indique si un message a été accepté, avant que le 212 de la plateforme ne revienne par la récupération des statuts.
