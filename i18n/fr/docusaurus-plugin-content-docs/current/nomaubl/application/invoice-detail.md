---
title: "Détail d'une facture"
description: "La fenêtre de facture de NomaUBL — chiffres clés, actions regroupées par usage (Plateforme, Corriger, Fichiers), le Résumé avec vendeur et acheteur côte à côte, les onglets Lignes, TVA, Notes, Historique et Constats, le PDF à côté de la facture ; corriger le destinataire d'un rejet d'adressage, lancer les actions vendeur, parcourir la liste."
keywords: [NomaUBL, facturation électronique, détail de facture, fenêtre de facture, résumé, vendeur, acheteur, lignes, TVA, notes, historique, cycle de vie, constats, PDF, corriger le destinataire, actions vendeur, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Détail d'une facture

Une ligne de la liste [E-Invoicing](./invoices.md) ouvre la facture dans sa propre fenêtre, par-dessus la liste : ce qu'elle est, où elle en est et pourquoi, ses chiffres clés, les actions que NomaUBL propose sur elle, et ses onglets — **Résumé**, **Lignes**, **TVA**, **Notes**, **Historique**, **Constats** — avec le **PDF** lisible à côté. Tout est lu dans NomaUBL et dans l'UBL qu'il enregistre, quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP spécifique.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="360" rx="14" fill="url(#nlw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="271.0" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← Retour</text>
  <text x="314" y="51" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Factures  ›  Facture 1042RI00001</text>
  <rect x="580" y="36" width="92" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="626.0" y="50.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">‹   3 / 50   ›</text>
  <text x="240" y="86" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1042RI00001</text>
  <rect x="348" y="74" width="113" height="18" rx="9.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="404.5" y="86.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904  Échec d'envoi</text>
  <text x="471" y="87" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="511" y="87" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE 1042 / RI</text>
  <rect x="240" y="98" width="450" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="114" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">Motif : … · Action attendue : …</text>
  <rect x="240" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="248" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="330" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="338" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">ÉMISE LE</text>
  <text x="338" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <rect x="420" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="428" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">HT</text>
  <text x="428" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 045</text>
  <rect x="510" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="518" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">TTC</text>
  <text x="518" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="600" y="130" width="84" height="40" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="608" y="145" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">À PAYER</text>
  <text x="608" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">€ 1 254</text>
  <rect x="240" y="182" width="62" height="22" rx="5" fill="url(#nlw-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="271.0" y="196.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier</text>
  <rect x="308" y="182" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="334.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="366" y="182" width="92" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="412.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Plateforme 2 ▾</text>
  <rect x="464" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Corriger 4 ▾</text>
  <rect x="552" y="182" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="593.0" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Fichiers 2 ▾</text>
  <rect x="640" y="182" width="27" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="653.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="240" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Résumé</text>
  <line x1="240" y1="242" x2="282.56" y2="242" stroke="#4a9eff" strokeWidth="2"/>
  <text x="304.56" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Lignes 3</text>
  <text x="369.12" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">TVA 1</text>
  <text x="417.72" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Notes 2</text>
  <text x="476.96000000000004" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Historique 6</text>
  <text x="562.8000000000001" y="234" fill="#f87171" fontSize="9.5" fontFamily="system-ui, sans-serif">Constats 2</text>
  <text x="638.0000000000001" y="234" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="240" y1="243" x2="690" y2="243" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VENDEUR</text>
  <text x="250" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="250" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 123456789</text>
  <rect x="468" y="256" width="222" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="478" y="274" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACHETEUR</text>
  <text x="478" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="478" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">SIREN 987654321</text>
  <rect x="710" y="74" width="250" height="290" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="82" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="773.5" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger le PDF</text>
  <rect x="864" y="82" width="88" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="908.0" y="96.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masquer le PDF</text>
  <rect x="725" y="114" width="220" height="238" rx="4" fill="#f8fafc" fillOpacity="0.9"/>
  <rect x="740" y="132" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="158" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="184" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="210" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="236" width="120" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="262" width="90" height="6" rx="2" fill="#94a3b8"/>
  <rect x="740" y="288" width="150" height="6" rx="2" fill="#94a3b8"/>
  <rect x="1000" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Parcourt les lignes</text>
  <text x="1010" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">précédente / suivante, flèches</text>
  <line x1="1000" y1="47.0" x2="698" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="124" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="139" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chiffres clés</text>
  <text x="30" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lus dans l'UBL</text>
  <line x1="200" y1="141.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier · Copier · actions</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Plateforme · Corriger · Fichiers</text>
  <line x1="200" y1="193.0" x2="240" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Onglets et leurs comptes</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">historique, constats : une ligne</text>
  <line x1="200" y1="245.0" x2="240" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le PDF à côté</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">gardé tel que laissé</text>
  <line x1="1000" y1="217.0" x2="960" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlw-arrow)"/>
</svg>

---

## Parcourir les lignes \{#stepping\}

La barre au-dessus de la facture indique sa position dans la liste (`3 / 50`, dans l'ordre de la liste avec ses filtres et son tri), avec les boutons précédente et suivante ; les touches fléchées font de même. Les factures se lisent l'une après l'autre sans revenir à la liste. **Retour** et le fil d'Ariane ramènent à la liste telle qu'elle a été laissée. Une facture ouverte depuis une autre page (un tableau de bord, un diagnostic) affiche **← Retour** vers cette page.

## En-tête et chiffres clés \{#header\}

Le numéro UBL, la pastille de statut (code et libellé), le client, le numéro et le type du document JD Edwards (`JDE 1042 / RI`), et une pastille **Revue** quand le service client l'a marquée. Un bandeau donne **le motif** de ce statut — la raison, l'action attendue, la note de statut, le message de NomaUBL. En dessous, les chiffres clés lus dans l'UBL enregistré : *Client*, *Émise le*, *Échéance*, *HT*, *TVA*, *TTC*, *À payer*, *Transaction*, *Société*.

---

## Actions regroupées par usage \{#actions\}

| Bouton | Actions |
|---|---|
| **Modifier**, **Copier** | La facture ouverte dans l'[éditeur de facture](./invoice-actions.md#create-invoice) — corrigée, ou copiée vers une nouvelle facture. *Modifier* n'est pas proposé sur un statut que la plateforme protège. |
| **Plateforme** | *Renvoyer à la plateforme*, [*Positionner un statut*](./invoice-actions.md#set-status) (sur la plateforme ou dans la base de NomaUBL), [*Paiement encaissé*](./invoice-actions.md#payment-received) sur une facture émise B2B déjà à la plateforme, les [actions vendeur et personnalisées](#seller-actions), et [*Envoyer à l'ERP*](../management/erp-integrations.md) quand une intégration ERP est active pour le sens de la facture. |
| **Corriger** | *Retraiter en totalité* (une `9905` sur un modèle qui le permet), [*Corriger le destinataire*](#fix-buyer), *Valider l'UBL* (XSD et Schematron sur l'UBL enregistré, sans rien modifier), *Marquer revue* / *Retirer la marque de revue*. |
| **Fichiers** | *Télécharger l'UBL*, [*Envoyer le PDF*](./invoice-actions.md#email). |
| **⋯** | [*Supprimer*](#delete), avec tout ce que NomaUBL garde de la facture. |

Chaque groupe ne présente que ce que NomaUBL propose sur cette facture et ce que les rôles de l'utilisateur autorisent — son rôle dans l'application et son rôle NomaUBL, action par action —, chaque entrée accompagnée d'une ligne qui dit ce qu'elle fait ; un groupe sans rien à proposer n'est pas affiché. Le sens de la facture compte aussi : une facture émise reçoit les actions du vendeur, une facture reçue les statuts de l'acheteur. Une action qui modifie la facture demande d'abord une confirmation ; chacune se termine sur la réponse de NomaUBL, et une modification relit la facture.

**Positionner un statut**, **Corriger le destinataire** et **Envoyer le PDF** attendent la réponse de NomaUBL dans leur boîte de dialogue : un refus s'y affiche, et tout ce qui a été saisi est conservé.

### Actions vendeur et personnalisées \{#seller-actions\}

Quand une facture émise est dans un statut qui demande une suite côté vendeur, le menu **Plateforme** présente les actions recommandées :

| Statut | Actions proposées |
|---|---|
| **205** Approuvée | *Paiement reçu* |
| **206** Approuvée partiellement / **207** En litige | *Avoir*, *Facture rectificative* |
| **208** Suspendue | *Envoi complété* |
| **210** Refusée | *Annuler en comptabilité* |
| **213** Rejetée | *Annuler en comptabilité*, *Nouvelle facture* |
| **9904** Échec d'envoi à la PA / **9907** Échec d'import par la PA | *Renvoyer à la plateforme (connecteur)* |

Chaque action est liée à des endpoints de *connecteur API* configurés dans la page [Actions](../management/actions.md). Une action non configurée pour ce déploiement apparaît grisée, marquée *(non configurée)*. Les **actions personnalisées** définies dans la même page suivent — celles dont le sens et les statuts correspondent à la facture —, chacune avec sa propre suite d'appels de connecteur.

Un clic ouvre une confirmation qui présente les appels de l'action, dans l'ordre, avec leurs paramètres résolus sur la facture ; les paramètres d'une action personnalisée y sont modifiables avant l'exécution. **Exécuter** enchaîne les étapes ; le résultat donne chaque appel avec son issue, et signale quand une étape en échec marquée pour arrêter a fait sauter les suivantes.

### Corriger le destinataire \{#fix-buyer\}

Les rejets de la PA les plus fréquents portent sur les **identifiants de l'acheteur** — SIREN (BT-47), SIRET (BT-46), TVA intracommunautaire (BT-48) et adresse électronique (BT-49). **Corriger → Corriger le destinataire** ouvre un formulaire prérempli à partir de l'UBL enregistré, pour corriger uniquement ces champs sans reprendre toute la facture :

- une ligne de recherche (*Raison sociale, SIREN ou SIRET…*) interroge l'INSEE et présente le siège actif de l'entreprise (une ligne SIREN) et ses établissements actifs (une ligne SIRET chacun) ; une ligne SIREN fixe l'entreprise seule, une ligne SIRET l'établissement en plus ;
- **Annuaire**, à côté du SIREN, présente les adresses électroniques que l'annuaire PPF détient pour ce SIREN, chacune avec son schéma et son état (*active* ou *non adressable*) ; en choisir une remplit l'adresse électronique, qui n'est jamais déduite du SIREN ;
- **Renvoyer à la plateforme si la validation passe** renvoie la facture une fois corrigée.

Seuls les identifiants modifiés sont remplacés dans l'UBL enregistré — le reste du document est intact — puis la facture est **revalidée immédiatement** ; la boîte de dialogue indique le statut obtenu, les erreurs de validation restantes et si le renvoi a abouti, avec chaque valeur modifiée (*avant → après*). Un événement d'audit trace les anciennes et nouvelles valeurs dans l'historique. L'action n'est proposée que tant que la facture est encore corrigeable — avant sa prise en charge par la PA, ou quand elle a été **rejetée (213) pour un motif d'adressage** : `ADR_ERR`, `REJ_ADR` (contrôle d'adressage de la plateforme) ou `DEST_INC` (destinataire inconnu de l'annuaire). Dans ces trois cas, la facture n'est jamais parvenue au client, le renvoi est donc sans risque ; tout autre statut traité par la PA reste verrouillé.

Une réparation dont la validation ne relève aucune erreur marque aussi la facture *Traité* dans la liste, et produit de nouveau son PDF lisible avec les identifiants corrigés. Une adresse électronique choisie dans l'annuaire est envoyée avec son propre schéma ; une adresse saisie à la main garde le schéma déjà présent dans le document — `0225` à défaut. La correction est tracée par une simple entrée d'historique (*Identifiants acheteur corrigés*), sans redéclencher la règle de notification du statut courant, et le résultat de la nouvelle validation (`9901` / `9902`) s'ajoute à l'historique dès qu'il diffère du dernier événement. Les clés enregistrées sur la ligne au premier traitement du document (clé alpha, numéro client, centre de coûts, code d'acheminement) sont conservées. Des garde-fous de format (longueur et cohérence SIREN/SIRET, forme de la TVA) et la règle de protection PA s'appliquent — les mêmes contrôles que l'endpoint `POST /api/invoices/{doc}/{dct}/{kco}/fix-buyer` de la [référence API](/nomaubl/api-reference).

### Supprimer \{#delete\}

**⋯ → Supprimer** retire la facture et tous les enregistrements associés — ligne de journal (XML source, référence de transaction PA, nom du fichier source), cycle de vie, lignes, TVA et validation : un nouveau traitement du même document repart de zéro, et les [dossiers surveillés](../management/watched-folders.md) peuvent reprendre son fichier source. La suppression suit la même protection que *Corriger le destinataire* : elle n'est plus proposée dès que la PA a traité la facture, sauf pour un rejet **213** au motif d'adressage.

---

## Onglet Résumé \{#summary-groups\}

<svg viewBox="0 0 1200 408" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ids-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ids-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ids-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ids-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="338" rx="14" fill="url(#ids-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="52" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Résumé</text>
  <line x1="236" y1="62" x2="279.28" y2="62" stroke="#4a9eff" strokeWidth="2"/>
  <text x="299.28" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Lignes</text>
  <rect x="340.55999999999995" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="350.55999999999995" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">3</text>
  <text x="380.55999999999995" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">TVA</text>
  <rect x="404.19999999999993" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="414.19999999999993" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <text x="444.19999999999993" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Notes</text>
  <rect x="479.5999999999999" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="489.5999999999999" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <text x="519.5999999999999" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Historique</text>
  <rect x="584.3999999999999" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="594.3999999999999" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">6</text>
  <text x="624.3999999999999" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Constats</text>
  <rect x="677.4399999999998" y="41" width="20" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="687.4399999999998" y="51.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">0</text>
  <text x="717.4399999999998" y="52" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="236" y1="63" x2="964" y2="63" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="78" width="280" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="96" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VENDEUR</text>
  <line x1="240" y1="104" x2="520" y2="104" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="124" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="252" y="140" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">4 avenue des Champs</text>
  <text x="252" y="154" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">69002 Lyon · FR</text>
  <rect x="252" y="166" width="89" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SIREN</text>
  <text x="285.8" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">123456789</text>
  <rect x="347" y="166" width="115" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="353" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SIRET</text>
  <text x="380.8" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">12345678900011</text>
  <rect x="252" y="186" width="100" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="197.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="276.28" y="197.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">FR32123456789</text>
  <rect x="358" y="186" width="125" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="364" y="197.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Adresse</text>
  <text x="401.32" y="197.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225:123456789</text>
  <rect x="680" y="78" width="280" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="692" y="96" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACHETEUR</text>
  <line x1="680" y1="104" x2="960" y2="104" stroke="#1f2937" strokeWidth="1"/>
  <text x="692" y="124" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="692" y="140" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">12 rue de la République</text>
  <text x="692" y="154" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">75001 Paris · FR</text>
  <rect x="692" y="166" width="89" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="698" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SIREN</text>
  <text x="725.8" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">987654321</text>
  <rect x="787" y="166" width="100" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="793" y="177.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="811.28" y="177.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">FR45987654321</text>
  <rect x="692" y="186" width="125" height="16" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="698" y="197.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Adresse</text>
  <text x="735.32" y="197.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225:987654321</text>
  <rect x="584.0" y="112" width="32" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="600.0" y="123.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">B2B</text>
  <line x1="532" y1="138" x2="666" y2="138" stroke="#4a9eff" strokeWidth="2" markerEnd="url(#ids-arrow)"/>
  <text x="600.0" y="156" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="ui-monospace, monospace">0225:123456789</text>
  <text x="600.0" y="169" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">vers</text>
  <text x="600.0" y="182" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="ui-monospace, monospace">0225:987654321</text>
  <rect x="240" y="218" width="354.0" height="120" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="236" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DOCUMENT</text>
  <line x1="240" y1="244" x2="594.0" y2="244" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Code type</text>
  <text x="360" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">380 – Facture commerciale</text>
  <text x="252" y="278" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Profil</text>
  <text x="360" y="278" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">S1</text>
  <text x="252" y="294" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Devise</text>
  <text x="360" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="252" y="310" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Commande</text>
  <text x="360" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">PO-2026-118</text>
  <text x="252" y="326" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Jeu de règles</text>
  <text x="360" y="326" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">en16931</text>
  <rect x="606.0" y="218" width="354.0" height="120" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="618.0" y="236" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PAIEMENT</text>
  <line x1="606.0" y1="244" x2="960.0" y2="244" stroke="#1f2937" strokeWidth="1"/>
  <text x="618.0" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Moyen</text>
  <text x="726.0" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">30 – Virement</text>
  <text x="618.0" y="278" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">IBAN</text>
  <text x="726.0" y="278" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FR76 3000 4000 0100 …</text>
  <text x="618.0" y="294" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">BIC</text>
  <text x="726.0" y="294" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BNPAFRPPXXX</text>
  <text x="618.0" y="310" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Conditions</text>
  <text x="726.0" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">30 jours fin de mois</text>
  <rect x="510.0" y="366" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="520.0" y="381" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le circuit</text>
  <text x="520.0" y="394" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">transaction · les deux adresses</text>
  <line x1="600.0" y1="366" x2="600.0" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Onglets et leur nombre</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">constats comptés en rouge</text>
  <line x1="200" y1="51.0" x2="240" y2="52" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vendeur, comme imprimé</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom, adresse, puis ses identifiants</text>
  <line x1="200" y1="167.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'est le document</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, profil, commande, règles</text>
  <line x1="200" y1="317.0" x2="240" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="1000" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque identifiant une fois</text>
  <text x="1010" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">SIREN, SIRET, TVA, adresse</text>
  <line x1="1000" y1="187.0" x2="950" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comment elle est payée</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">moyen, banque, conditions, totaux</text>
  <line x1="1000" y1="317.0" x2="960" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ids-arrow)"/>
</svg>

Le Résumé se lit comme la facture imprimée :

- **Vendeur** et **Acheteur** côte à côte, chacun avec son nom (et son nom commercial s'il diffère), son adresse et son contact, puis ses identifiants, **une seule fois chacun** — SIREN, SIRET, numéro de TVA, autre identifiant, adresse électronique avec son schéma (`0225:987654321`) ; un identifiant qui répète le SIREN ou le SIRET n'est pas affiché de nouveau.
- Entre les deux, **le circuit** : le type de transaction (B2B, B2C…) et les deux adresses électroniques d'où part la facture et où elle arrive.
- Les cartes **Livraison**, **Bénéficiaire** et **Mandataire** quand la facture en comporte.
- **Document** — code type, profil, devise, référence acheteur, commande, commande client, contrat, projet, imputation comptable, période de facturation et le **jeu de règles** selon lequel la facture a été produite (voir [Jeux de règles](../ubl-tools/rule-sets.md)).
- **Paiement** — moyen, IBAN, compte, BIC, référence de paiement, conditions, et les totaux que les chiffres clés n'affichent pas : la somme des lignes quand des remises ou des majorations la font différer, les remises, les majorations, ce qui a déjà été payé.
- **Remises et majorations** — celles du document, chacune avec son code et son motif, son montant, son pourcentage et sa base quand la facture les donne, sa catégorie et son taux de TVA.

---

## Onglet Lignes

Un tableau des lignes de la facture : **Ligne**, **Nom**, **Article**, **Désignation**, **Identifiant standard**, **Quantité**, **Unité**, **Prix unitaire**, **Remise**, **Montant**, **Catégorie TVA**, **Taux**, le **Code d'exonération** quand une ligne en porte un, **Exonération**, **Commande** et **Note**.

Une ligne s'ouvre sur ce qu'elle porte en plus de ses colonnes, le cas échéant : l'identifiant d'article de l'acheteur, chaque classification d'article (BT-158) avec son identifiant de liste et sa version, le pays d'origine, la période de la ligne, les propriétés d'article (BG-32), la référence de ligne de commande, les références de document (BT-128), les remises et majorations de ligne (BG-27 / BG-28) et la remise sur prix (BT-147) avec son prix brut.

## Onglet TVA

La ventilation de TVA portée par l'UBL : **Catégorie TVA**, **Taux**, **Base**, **TVA**, le **Code d'exonération** le cas échéant, et **Exonération**.

## Onglet Notes

Les notes de document (`BT-22`), une par ligne, chacune avec son **code d'objet** (par ex. `PMD`, `PMT`, `REG`) et le libellé tiré de la liste de référence *note-types*, puis le texte libre.

## Onglet Historique \{#history\}

Le **cycle de vie** — tous les statuts traversés par la facture, un événement par ligne : la pastille de statut (colorée selon son groupe), le libellé du statut et le message renvoyé par la plateforme, la date, et pour un refus le **motif de refus** et l'**action attendue**, avec la note de statut.

Les événements sont ajoutés par la récupération des statuts et ne sont jamais modifiés. Un administrateur peut **supprimer un événement** (la croix ✕ de sa ligne, après confirmation) : le statut de la facture suit alors le dernier événement restant — la correction manuelle propre quand la plateforme a livré un statut parasite (une *Refusée* qu'elle a ensuite dépassée, par exemple). Elle est réservée par l'action **Supprimer l'événement de cycle de vie** (`invoice.lifecycle-delete`) des [rôles](../configuration/security/roles.md).

Les trois champs de refus — **motif de refus**, **action attendue** et **note de statut** — figurent aussi dans le catalogue de colonnes : l'éditeur de [Vues de liste](../configuration/list-views.md) permet de les afficher en colonnes quand une équipe doit parcourir ou trier par motif de refus sans ouvrir chaque facture.

## Onglet Constats

Les constats de validation enregistrés pour la facture (XSD / Schematron), un par ligne, avec leur niveau, leur règle, leur source, leur date et leur message. Le nombre de l'onglet s'affiche en rouge quand il y a des constats. *Corriger → Valider l'UBL* contrôle de nouveau l'UBL enregistré sans rien modifier.

---

## Le PDF à côté de la facture \{#pdf\}

**PDF**, à la fin des onglets, affiche le PDF lisible **à côté de la facture**, chaque partie défilant séparément, avec *Télécharger le PDF* et *Masquer le PDF* ; ce choix est conservé dans le navigateur pour la facture suivante. NomaUBL produit le PDF à l'affichage. Sur un écran étroit, le PDF s'affiche sous les onglets.

### Le PDF le plus gros \{#largest-pdf\}

Le PDF arrive dans la page à l'intérieur de la réponse du serveur, dans la limite fixée sur son point d'accès : **Réponse la plus grosse (Mo)** de `invoice_pdf` — et de `vat_declaration_pdf` pour la CA3 de la déclaration de TVA —, sur le connecteur `nomaubl` dans **Liberty Next → Données → Connecteurs** : 20 Mo à la livraison, vide pour aucune limite (voir [L'appel](../../liberty/framework/build/api-endpoints.md#call)). Un PDF plus gros est refusé et la page indique sa taille.

---

## L'assistant connaît la facture \{#assistant\}

Tant qu'une facture est ouverte, l'[assistant](./ai-capabilities.md) sait ce qu'il regarde : son numéro et ses clés JD Edwards (document, type, société), son statut et son motif, l'action attendue, le client, les dates, les montants et le nombre de constats. Une question sur « cette facture » n'a donc pas besoin de numéro.

---

## Accès

La fenêtre de facture est accordée à tous les rôles de la facturation électronique qui lisent la liste, ainsi qu'à *Lecteur – toutes applications* ; un lecteur exécute aussi ce qui ne fait que lire (*Télécharger l'UBL*, *Valider l'UBL*). Les actions suivent les rôles opérateur et administrateur, chacune seulement si le rôle NomaUBL de l'utilisateur accorde sa clé — voir [E-Invoicing › Accès](./invoices.md#access).

---

## Conseils & bonnes pratiques

- **Parcourir les lignes** plutôt que revenir à la liste : les touches fléchées passent d'une facture à la suivante dans l'ordre de la liste.
- **Laisser le PDF à côté de la facture** pour contrôler une série : le choix est conservé pour la facture suivante.
- **Lire d'abord le bandeau.** Le motif, l'action attendue et le message de NomaUBL indiquent en général le menu à ouvrir : *Corriger* pour un problème de validation ou d'adressage, *Plateforme* pour ce que l'acheteur a demandé.
