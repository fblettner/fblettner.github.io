---
title: Facturer depuis Liberty
description: "NomaUBL dans Liberty — facturer depuis Liberty : une nouvelle facture créée vierge ou à partir d'un modèle, ses lignes à partir des articles, son client dans le carnet d'adresses, sa société et son type de document choisis dans des listes, la section Intégration (type de transaction, centre de coûts, compte de produit), les factures ERP avec le code fiscal et le compte de l'ERP sur chaque ligne, l'envoi à l'ERP à l'enregistrement, le numéro donné par l'ERP à l'enregistrement, la saisie des factures fournisseurs et les modèles de facture. Propre à Liberty."
keywords: [NomaUBL, Liberty, facturation, éditeur de facture, nouvelle facture, modèles de facture, articles, carnet d'adresses, client, facture fournisseur, pièce fournisseur, type de transaction, centre de coûts, compte de produit, code fiscal, compte général, facture ERP, envoi à l'ERP, numéro de l'ERP, numérotation, remise sur toute la facture, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Facturer depuis Liberty

L'éditeur de facture de Liberty produit les factures qui ne viennent d'aucun autre système : les **factures clients** créées dans Liberty et les **factures fournisseurs** saisies à la main. Une ligne part d'un **article**, le client ou le fournisseur vient du **carnet d'adresses**, un **modèle** reprend ce qui se répète, et une facture prise en charge par une intégration ERP est **envoyée à l'ERP à son enregistrement** — avec le code fiscal et le compte de l'ERP sur chaque ligne et, quand l'ERP numérote ses factures, le numéro de l'ERP. Point de départ : **Au quotidien → E-Invoicing → Nouvelle facture** ; modèles : **Paramétrage → Intégrations → Modèles de facture**.

:::info[Propre à Liberty]
Les articles, le carnet d'adresses, les modèles de facture et l'envoi à un ERP font partie de l'application NomaUBL de Liberty. L'éditeur de NomaUBL ([Modale de création / édition de facture](../application/invoice-actions.md#create-invoice)) n'en a aucun : NomaUBL enregistre la facture, Liberty apporte ce dont elle est faite et ce qu'elle devient ensuite.
:::

L'éditeur lui-même — ses sections, ses formulaires de saisie, le code de NomaUBL qui le fait fonctionner — est décrit dans [L'éditeur de facture](./invoices.md#editor). Le contenu des listes : [Données de référence](./reference-data.md). Le côté ERP — ce qu'envoie une intégration, ses contrôles, son journal : [Intégrations ERP](./erp-integrations.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 502" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nliv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nliv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nliv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nliv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="412" rx="14" fill="url(#nliv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle facture</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Créée depuis le modèle Maintenance mensuelle — une facture ERP pour ACME.</text>
  <rect x="240" y="84" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="99" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête de la Facture</text>
  <text x="250" y="112" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">à saisir · 2026-12-09</text>
  <rect x="240" y="125" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="140" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Fournisseur</text>
  <text x="250" y="153" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Société 00001</text>
  <rect x="240" y="166" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="181" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Client</text>
  <text x="250" y="194" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="240" y="207" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="222" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Paiement</text>
  <text x="250" y="235" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">30 – Virement</text>
  <rect x="240" y="248" width="170" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="263" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes de Facture</text>
  <text x="250" y="276" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2 ligne(s) · 1 000,00</text>
  <rect x="240" y="289" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="304" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Totaux</text>
  <text x="250" y="317" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 200,00 EUR</text>
  <rect x="240" y="330" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="345" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Intégration</text>
  <text x="250" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B · 100 · 100.7010</text>
  <rect x="420" y="84" width="660" height="164" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="430" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">#</text>
  <text x="448" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">RÉF. ARTICLE</text>
  <text x="524" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="628" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">QTÉ</text>
  <text x="658" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">UNITÉ</text>
  <text x="694" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PRIX UNIT.</text>
  <text x="752" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">CODE FISCAL (ERP)</text>
  <text x="844" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="896" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">COMPTE (ERP)</text>
  <text x="978" y="104" fill="#cbd5e1" fontSize="7.5" fontWeight="700" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">MONTANT</text>
  <line x1="430" y1="112" x2="1070" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="430" y="135" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <rect x="448" y="122" width="70" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="458" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ITEM-001</text>
  <rect x="524" y="122" width="98" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="534" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Journée de support</text>
  <rect x="628" y="122" width="24" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="638" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <rect x="658" y="122" width="30" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="668" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">C62</text>
  <rect x="694" y="122" width="52" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">400,00</text>
  <rect x="752" y="122" width="86" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="762" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">FR20</text>
  <text x="844" y="135" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">S · 20 %</text>
  <rect x="896" y="122" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="906" y="135.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">100.7010</text>
  <text x="1020" y="135" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">800,00</text>
  <text x="430" y="163" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="448" y="150" width="70" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="458" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ITEM-002</text>
  <rect x="524" y="150" width="98" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="534" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Déplacement</text>
  <rect x="628" y="150" width="24" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="638" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <rect x="658" y="150" width="30" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="668" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">C62</text>
  <rect x="694" y="150" width="52" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="704" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">200,00</text>
  <rect x="752" y="150" width="86" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="762" y="163.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">FR20</text>
  <text x="844" y="163" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">S · 20 %</text>
  <rect x="896" y="150" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="906" y="163.5" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">100.7010</text>
  <text x="1020" y="163" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">200,00</text>
  <rect x="430" y="182" width="117" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="488.5" y="196.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <text x="430" y="232" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Code fiscal (ERP) : celui de l'article, sinon celui du client · TVA : ce que donne ce code, non modifiable</text>
  <text x="430" y="246" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Compte (ERP) : le compte de produit de l'article ; vide — celui de la facture (section Intégration)</text>
  <text x="430" y="218" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Réf. article : choisie parmi les articles — elle remplit libellé, unité, prix et TVA, chacun modifiable</text>
  <line x1="240" y1="380" x2="1080" y2="380" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="407" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Total HT 1 000,00   TVA 200,00   Net à payer 1 200,00 EUR</text>
  <rect x="538.64" y="399" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M541.14,404.5 L543.4399999999999,406.8 L547.4399999999999,402" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="555.64" y="408" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Envoyer à l'ERP à l'enregistrement</text>
  <rect x="737.0" y="395" width="142" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="808.0" y="409.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer comme modèle</text>
  <rect x="885.0" y="395" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="913.5" y="409.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="948.0" y="395" width="132" height="22" rx="5" fill="url(#nliv-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1014.0" y="409.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer la facture</text>
  <rect x="20" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections</text>
  <text x="30" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="200" y1="109.0" x2="240" y2="105" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Intégration</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, centre de coûts, compte</text>
  <line x1="200" y1="357.0" x2="240" y2="351" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="1120" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Code fiscal (ERP)</text>
  <text x="1130" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les codes de l'ERP en vigueur</text>
  <line x1="1120" y1="109.0" x2="812" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="1120" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte (ERP)</text>
  <text x="1130" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les comptes de la société</text>
  <line x1="1120" y1="187.0" x2="990" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="478.64" y="454" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="488.64" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Envoyée à l'enregistrement</text>
  <text x="488.64" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cochée d'après le modèle</text>
  <line x1="478.64" y1="471.0" x2="544.64" y2="413" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
  <rect x="698.64" y="454" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="708.64" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer comme modèle</text>
  <text x="708.64" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qui se répète, pour la suite</text>
  <line x1="698.64" y1="471.0" x2="829.0" y2="417" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nliv-arrow)"/>
</svg>

---

## Une nouvelle facture \{#new-invoice\}

**Nouvelle facture**, sur **Au quotidien → E-Invoicing** — proposé quand le rôle NomaUBL de l'utilisateur accorde `invoice.create` —, demande d'abord **à partir de quoi** la facture est créée :

| Vignette | Ce qu'elle donne |
|---|---|
| **Facture vierge** | Les valeurs par défaut du formulaire seulement. |
| **Un modèle** | Les modèles de l'utilisateur et les modèles partagés, les plus utilisés en premier ; chacun indique son client (ou *Sans client*), sa description, son propriétaire (*À moi*, *À moi, partagé*, *Par JSMITH*) et *Utilisé N fois*. Les deux [modèles livrés](#delivered) portent un nom dans la langue de l'utilisateur. |

*Chercher un modèle…* filtre les vignettes ; **Gérer les modèles** ouvre [la liste des modèles](#template-list). Un clic ouvre l'éditeur. Sans aucun modèle, l'éditeur s'ouvre directement sur une facture vierge.

Créée à partir d'un modèle, la facture reprend l'en-tête, le client, les lignes, les conditions et la remise du modèle, dans le formulaire de saisie du modèle ; son numéro et ses dates lui sont propres — l'échéance tombe le nombre de jours du modèle après la date d'émission. Elle reprend aussi la société et le type de document du modèle, l'activité et le type sous lesquels NomaUBL l'enregistre, son type de transaction, son centre de coûts et son compte de produit, et l'[envoi à l'ERP](#send) ou non.

### Société et type de document \{#header\}

**Société** et **Type de document** sont des listes : les sociétés et les types de document de NomaUBL — sans liste de sociétés, celles des vendeurs définis dans les [valeurs UBL par défaut](../ubl-tools/ubl-defaults/suppliers-companies.md). Un code absent de la liste peut tout de même être saisi. Choisir la société remplit aussi le vendeur avec celui de cette société dans les valeurs UBL par défaut (sur une [facture fournisseur](#supplier-invoices) : l'acheteur). Les deux identifient la facture dans NomaUBL et ne se modifient plus après l'enregistrement.

### Une ligne part de l'article \{#items\}

La première colonne d'une ligne est l'**article**, choisi dans la liste déroulante commune — un code ou quelques mots saisis, ou *Ouvrir en tableau* — parmi tous les articles actifs de [Données de référence → Articles](./reference-data.md#items). L'article remplit la description, la description de l'article, l'unité, le prix, la TVA et son motif d'exonération, le GTIN et la classification ; chaque valeur reste modifiable. Un code qui ne désigne aucun article est conservé tel qu'il a été saisi.

La TVA d'une ligne vient, dans l'ordre :

1. du **code TVA** propre à l'article, traduit en catégorie et taux de TVA AFNOR par le [taux de TVA par code source](../ubl-tools/ubl-defaults/vat-categories.md#vat-rate-by-source) des valeurs UBL par défaut — les codes exacts avant les jokers ; un code qu'elles ne traduisent pas garde son propre taux ;
2. sinon du **code fiscal du client**, de la même façon ;
3. sinon du taux propre à l'article.

### Le client dans le carnet d'adresses \{#customer\}

La section *Client* propose d'abord **Un client du carnet d'adresses…** — les adresses actives de [Données de référence → Carnet d'adresses](./reference-data.md#address-book) marquées *Client*, présentées avec leur SIREN et leur ville. L'adresse choisie remplit l'acheteur (raison sociale, SIREN, SIRET, numéro de TVA, adresse électronique, adresse, contact) ainsi que la devise, le moyen de paiement, les conditions de paiement, la référence acheteur et l'échéance de la facture — son délai de paiement après la date d'émission. Son code fiscal s'applique aux lignes dont l'article n'a pas de code TVA propre.

La recherche d'une société par nom, SIREN ou SIRET et les adresses électroniques de l'annuaire restent disponibles en dessous. L'adresse choisie est conservée avec la facture : c'est le client que reçoit l'ERP, jamais une autre adresse de même nom.

### La remise sur toute la facture \{#discount\}

Dans *Remises / Majorations*, **Remise sur tout le document** prend un pourcentage : *Appliquer* ajoute une remise par taux de TVA, calculée sur les lignes de ce taux et qui suit leurs modifications. Chaque remise porte son motif — code `95` de l'UNCL 5189, *Remise* —, comme l'exige l'EN 16931 (BR-33) ; la plateforme l'accepte donc.

---

## La section Intégration \{#integration\}

<svg viewBox="0 0 1320 426" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlii-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlii-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlii-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlii-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="336" rx="14" fill="url(#nlii-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle facture</text>
  <rect x="240" y="62" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="77" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Client</text>
  <text x="250" y="90" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="240" y="103" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="118" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes de Facture</text>
  <text x="250" y="131" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2 ligne(s) · 1 000,00</text>
  <rect x="240" y="144" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="159" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Totaux</text>
  <text x="250" y="172" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 200,00 EUR</text>
  <rect x="240" y="185" width="170" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="200" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Intégration</text>
  <text x="250" y="213" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B · 100 · 100.7010</text>
  <rect x="420" y="62" width="660" height="236" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="84" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PRIS PAR NOMAUBL COMME</text>
  <text x="434" y="104" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE TRANSACTION</text>
  <rect x="434" y="110" width="300" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="125.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">Celui du carnet d'adresses B2B</text>
  <text x="720" y="126" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="434" y="148" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Écrit comme note d'aiguillage (BT-22) à l'enregistrement</text>
  <text x="434" y="176" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">COMPTABILISATION DANS L'ERP</text>
  <text x="434" y="196" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CENTRE DE COÛTS</text>
  <rect x="434" y="202" width="300" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="217.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100 – Magasins</text>
  <text x="720" y="218" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="434" y="240" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Ceux de la société de la facture — vide : celui du client</text>
  <text x="754" y="196" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPTE DE PRODUIT</text>
  <rect x="754" y="202" width="300" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="764" y="217.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100.7010 – Prestations de services</text>
  <text x="1040" y="218" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="754" y="240" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Centre de coûts.objet.sous-compte</text>
  <text x="434" y="284" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Repris du modèle de la facture, modifiable ici ; conservé avec la facture et envoyé chaque fois qu'elle part dans l'ERP.</text>
  <line x1="240" y1="310" x2="1080" y2="310" stroke="#1f2937" strokeWidth="1"/>
  <rect x="670" y="323" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M672.5,328.5 L674.8,330.8 L678.8,326" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="687" y="332" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Envoyer à l'ERP à l'enregistrement</text>
  <rect x="870.36" y="319" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="898.86" y="333.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="933.36" y="319" width="132" height="22" rx="5" fill="url(#nlii-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="999.36" y="333.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer la facture</text>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Résumé de la section</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type · centre · compte</text>
  <line x1="200" y1="167.0" x2="240" y2="203" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Centre de coûts</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : celui du client</text>
  <line x1="200" y1="279.0" x2="440" y2="226" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="1120" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Type de transaction</text>
  <text x="1130" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : celui du carnet d'adresses</text>
  <line x1="1120" y1="117.0" x2="734" y2="122" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="1120" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte de produit</text>
  <text x="1130" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les comptes de la société</text>
  <line x1="1120" y1="213.0" x2="1054" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
  <rect x="520" y="378" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="530" y="393" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Si une intégration</text>
  <text x="530" y="406" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">envoie ce type de facture</text>
  <line x1="520" y1="395.0" x2="676" y2="337" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlii-arrow)"/>
</svg>

La dernière section de l'éditeur indique comment NomaUBL considère la facture et où l'ERP la comptabilise. Sa ligne dans la liste des sections en donne le résumé (`B2B · 100 · 100.7010`).

| Champ | Affiché | Contenu |
|---|---|---|
| **Type de transaction** (*Pris par NomaUBL comme*) | Factures clients | B2B, B2G, B2C, B2BINT… — les types de document de NomaUBL. Écrit dans la facture comme note d'aiguillage (BT-22 : `#BAR#B2B`, `#ADN#B2G`) à l'enregistrement : NomaUBL s'en sert pour savoir ce qu'il transmet à la plateforme et quels contrôles appliquer. Vide : celui du client dans le carnet d'adresses (le champ l'indique), sinon le défaut de NomaUBL (indiqué aussi) — voir [Type de document (routage BAR)](../ubl-tools/ubl-defaults/document-type-bar-routing.md). |
| **Centre de coûts** (*Comptabilisation dans l'ERP*) | Quand une intégration envoie ce type de facture | Parmi les centres de coûts de la société de la facture. Vide : celui du client dans le carnet d'adresses (sur une facture fournisseur : celui du fournisseur). |
| **Compte de produit** — **Compte de charge** sur une facture fournisseur | Idem | Parmi les comptes de la société de la facture, sous la forme *centre de coûts.objet.sous-compte*. C'est le compte des lignes qui n'en ont pas. |

Les valeurs viennent du modèle de la facture et restent modifiables ; elles sont conservées avec la facture et envoyées chaque fois qu'elle part dans l'ERP. Une valeur absente des listes — saisie, ou pas encore synchronisée — est gardée telle quelle. La section est marquée *à saisir* quand la facture doit être envoyée sans compte de produit.

### Les comptes de la société de la facture \{#company-accounts\}

Les listes ne proposent que ce qui appartient à la société de la facture — sur un modèle sans société, la société de son centre de coûts ; sans l'une ni l'autre, le champ du compte demande d'abord la société. Quand la société change, ou qu'une valeur vient d'ailleurs (le modèle, un article) :

- un compte d'une autre société devient le même compte objet sous le centre de coûts de la facture si la société le possède (`200.7010` → `100.7010`), sinon il est vidé pour être choisi de nouveau ;
- un centre de coûts d'une autre société est vidé : celui du client s'applique.

Une facture envoyée avec un compte d'une autre société est refusée avant tout appel à l'ERP, avec le numéro de la ligne en cause — voir [Contrôles avant tout service](./erp-integrations.md#checks).

---

## Factures ERP : code fiscal et compte des lignes \{#erp-lines\}

Une **facture ERP** — créée à partir d'un modèle où *Factures ERP* est coché, une nouvelle facture où *Envoyer à l'ERP à l'enregistrement* est coché, ou une facture enregistrée avec des valeurs ERP puis rouverte — porte les valeurs de l'ERP sur chaque ligne, dès que les codes fiscaux de l'ERP sont connus ([Données de référence → Codes TVA](./reference-data.md#tax-codes)) :

| Colonne | Contenu |
|---|---|
| **Code fiscal (ERP)** | À la place de la colonne AFNOR *TVA* : l'un des codes fiscaux de l'ERP en vigueur (*Un code fiscal…*). Au départ, le code TVA propre à l'article, sinon celui du client — choisir le client l'applique aux lignes ; un autre se choisit à la main. |
| **TVA** | La catégorie et le taux que donne ce code par les valeurs UBL par défaut, en lecture seule : l'UBL et l'ERP concordent toujours. |
| **Compte (ERP)** | Le compte général de la ligne, parmi les comptes de la société de la facture. Au départ, le *Compte de produit (ERP)* de l'article ; vide : celui de la facture (affiché dans le champ vide). |

Les deux sont conservés avec la facture et envoyés avec elle : une échéance et une ligne d'imputation par ligne de facture — voir [JD Edwards](./erp-integrations.md#jde). Dans une fenêtre étroite, les lignes défilent horizontalement. Une facture destinée à NomaUBL seul garde la colonne AFNOR *TVA*.

---

## Envoi à l'ERP à l'enregistrement \{#send\}

**Envoyer à l'ERP à l'enregistrement**, à côté des boutons de l'éditeur, apparaît quand une intégration est active pour ce type de facture — émise pour une facture client, reçue pour une facture fournisseur. La case est cochée au départ quand le modèle de la facture indique *Factures ERP*, décochée sinon (facture vierge, facture modifiée ou copiée).

- **Cochée** : NomaUBL enregistre la facture, puis elle est envoyée à chaque intégration active. Un refus s'affiche aussitôt — *Enregistrée dans NomaUBL, mais l'ERP l'a refusée — … Corrigez la facture et enregistrez de nouveau : elle est renvoyée.* — et l'éditeur reste ouvert. Une intégration qui a déjà intégré la facture ne l'envoie jamais une seconde fois.
- **Décochée** : la facture est enregistrée dans NomaUBL seulement. Elle part dans l'ERP plus tard, depuis sa page — voir [Envoyer une facture](./erp-integrations.md#sending).

Chaque envoi figure dans le [Journal des intégrations](./erp-integrations.md#log) ; ce qui est contrôlé avant l'appel à l'ERP : [Contrôles avant tout service](./erp-integrations.md#checks).

---

## Le numéro donné par l'ERP \{#erp-number\}

Quand une intégration active pour ce type de facture fournit le numéro, le *Numéro de document* d'une nouvelle facture affiche **Donné par l'ERP à l'enregistrement** et ne se saisit pas. Le numéro est pris à l'enregistrement, **jamais avant** : un numéro pris puis inutilisé laisserait un trou dans la série, ce que la réglementation française interdit.

1. Les contrôles du formulaire passent d'abord (champs obligatoires, numéro d'une facture fournisseur…).
2. Puis ce qui ferait refuser la facture une fois numérotée : l'activité et le type sous lesquels NomaUBL l'enregistre — ceux du modèle, sinon les valeurs par défaut de l'e-invoicing de NomaUBL ; aucun des deux : refus — et, quand elle est envoyée à l'enregistrement, chaque contrôle des intégrations (carnet d'adresses, centre de coûts, comptes, entrées du service, code fiscal sans explication). Un refus commence par *Non enregistrée, et aucun numéro pris dans l'ERP :* et indique quoi corriger.
3. Enfin le prochain numéro de l'ERP est pris, écrit dans la facture, et la facture est enregistrée.

Si NomaUBL refuse la facture à ce stade, le numéro reste dans le formulaire et sert au prochain enregistrement ; fermer l'éditeur avertit d'abord que le numéro resterait inutilisé. En mode test, l'intégration ne prend aucun numéro : l'éditeur l'indique, les entrées figurent dans le journal des intégrations et la facture n'est pas enregistrée. La numérotation de JD Edwards (par système, ou par société et exercice) : [JD Edwards](./erp-integrations.md#jde).

---

## Saisie des factures fournisseurs \{#supplier-invoices\}

La facture d'un fournisseur qui n'est pas passée par la plateforme — sur papier, en PDF par e-mail — se saisit dans le même éditeur, à partir d'un modèle dont la section *Intégration* indique **Factures fournisseurs** (modèle livré : **Facture fournisseur**, type 380, type de document `PV`, échéance à 30 jours).

| Section | Sur une facture fournisseur |
|---|---|
| **Fournisseur** | *Un fournisseur du carnet d'adresses…* — les adresses marquées *Fournisseur* (Gamma SAS) : le vendeur, ses conditions et son code fiscal. |
| **Client** | **Notre société** — la société qui a reçu la facture, telle que la décrivent les valeurs UBL par défaut ; choisir la société dans l'en-tête la renseigne aussi. |
| **En-tête de la Facture** | **Numéro de facture du fournisseur** (BT-1), tel que l'a écrit le fournisseur — obligatoire ; l'ERP le garde avec la pièce. Le numéro de document est celui de l'ERP quand une intégration numérote les factures reçues. |
| **Lignes de Facture** | Le code fiscal est d'abord celui du fournisseur ; chaque ligne prend son propre compte de charge (et non le compte de produit de l'article). |
| **Intégration** | Le centre de coûts (vide : celui du fournisseur) et le **Compte de charge**. |

La facture est enregistrée dans NomaUBL **comme reçue**, n'est jamais transmise à la plateforme et figure dans les listes des factures reçues comme une facture importée. Il faut pour cela un NomaUBL dont la création de facture accepte le sens — voir [Version de NomaUBL requise](./overview.md#release) ; une version antérieure l'enregistre comme émise : l'éditeur le signale et ne l'envoie pas. Avec *Envoyer à l'ERP à l'enregistrement*, elle part vers les intégrations des factures reçues (JD Edwards : une pièce fournisseur).

Une facture fournisseur reçue de la plateforme part dans l'ERP depuis sa page : [Une facture reçue](./erp-integrations.md#send-received).

---

## Enregistrement \{#saving\}

**Enregistrer la facture** applique les contrôles, prend le numéro de l'ERP s'il y en a un, enregistre la facture par NomaUBL, puis l'envoie si demandé. La facture est enregistrée dans NomaUBL sous l'activité et le type de son modèle — avec un NomaUBL dont la création de facture les accepte, voir [Version de NomaUBL requise](./overview.md#release) ; une facture vierge laisse NomaUBL appliquer ses propres valeurs par défaut.

L'enregistrement ferme l'éditeur : une nouvelle facture s'affiche à la place de l'onglet de l'éditeur (*Annuler* revient à la liste de la même façon) ; une facture modifiée est relue sur sa page ; une copie s'ouvre sur sa propre page.

---

## Modèles de facture \{#templates\}

Un modèle est une facture sans ce qui en fait une facture unique : ce qui se répète d'une facture à l'autre — le client, les lignes, les conditions — conservé pour créer la suivante.

### Enregistrer comme modèle \{#save-as-template\}

**Enregistrer comme modèle**, au pied d'une facture nouvelle ou modifiée, demande le nom du modèle (le nom du client est proposé), puis s'il faut le partager avec tous les utilisateurs de l'environnement : **Le partager** ou **Le garder pour moi**. La facture elle-même n'est pas enregistrée pour autant.

### La liste des modèles \{#template-list\}

**Paramétrage → Intégrations → Modèles de facture** présente les modèles de l'environnement : *Nom*, *Désignation*, *Compte*, *Actif* (partagé), *Propriétaire*, *Utilisations*, *Dernière utilisation*. Une ligne ouvre le modèle dans l'éditeur de facture ; **Nouveau modèle** en ouvre un vide. Chaque environnement a ses propres modèles.

### L'éditeur de modèle \{#template-editor\}

<svg viewBox="0 0 1320 498" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlit-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlit-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlit-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlit-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="468" rx="14" fill="url(#nlit-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Modèle — Maintenance mensuelle</text>
  <rect x="240" y="60" width="840" height="24" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="250" y="76" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Un modèle : une facture créée à partir de lui reçoit ce qui est rempli ici — le numéro et les dates sont ceux de la facture.</text>
  <rect x="240" y="94" width="840" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="112" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM DU MODÈLE</text>
  <rect x="254" y="118" width="240" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="133.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Maintenance mensuelle</text>
  <text x="510" y="112" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="510" y="118" width="250" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="520" y="133.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME — support mensuel</text>
  <text x="780" y="112" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTAGE</text>
  <rect x="780" y="125" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M782.5,130.5 L784.8,132.8 L788.8,128" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="797" y="134" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Partagé avec tous les utilisateurs de cet environnement</text>
  <rect x="240" y="168" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="183" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête de la Facture</text>
  <text x="250" y="196" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">RI / 00001</text>
  <rect x="240" y="209" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="224" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Client</text>
  <text x="250" y="237" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="240" y="250" width="170" height="36" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="265" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes de Facture</text>
  <text x="250" y="278" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 ligne(s) · 400,00</text>
  <rect x="240" y="291" width="170" height="36" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="306" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Intégration</text>
  <text x="250" y="319" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">MAGASINS / FACTURE · envoyée à l'…</text>
  <rect x="420" y="168" width="660" height="262" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="434" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SES FACTURES</text>
  <rect x="434" y="192" width="233" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="435" y="193" width="102" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="486.0" y="207.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Factures clients</text>
  <line x1="538" y1="197" x2="538" y2="211" stroke="#334155" strokeWidth="1"/>
  <text x="602.5" y="207.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Factures fournisseurs</text>
  <text x="434" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVITÉ (NOMAUBL)</text>
  <rect x="434" y="246" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="261.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="610" y="262" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="638" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE (NOMAUBL)</text>
  <rect x="638" y="246" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="648" y="261.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="900" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERP</text>
  <rect x="900" y="253" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M902.5,258.5 L904.8,260.8 L908.8,256" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="917" y="262" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Factures ERP</text>
  <text x="917" y="276" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">codes TVA de l'ERP,</text>
  <text x="917" y="287" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">envoi à l'enregistrement</text>
  <text x="434" y="302" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PRIS PAR NOMAUBL COMME</text>
  <text x="434" y="318" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE TRANSACTION</text>
  <rect x="434" y="324" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="339.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="610" y="340" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="434" y="372" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">COMPTABILISATION DANS L'ERP</text>
  <text x="434" y="388" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CENTRE DE COÛTS</text>
  <rect x="434" y="394" width="190" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="444" y="409.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100 – Magasins</text>
  <text x="610" y="410" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="638" y="388" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPTE DE PRODUIT</text>
  <rect x="638" y="394" width="240" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="648" y="409.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">100.7010 – Prestations</text>
  <text x="864" y="410" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <line x1="240" y1="442" x2="1080" y2="442" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="463" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Total HT 400,00   TVA 80,00   Net à payer 480,00 EUR</text>
  <rect x="860" y="451" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="888.5" y="465.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="923" y="451" width="127" height="22" rx="5" fill="url(#nlit-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="986.5" y="465.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer le modèle</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom, description, partage</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un modèle livré garde les siens</text>
  <line x1="200" y1="117.0" x2="254" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">société et type de document seuls</text>
  <line x1="200" y1="193.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="20" y="410" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="425" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comptabilisation dans l'ERP</text>
  <text x="30" y="438" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une facture démarre avec</text>
  <line x1="200" y1="427.0" x2="434" y2="406" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Client ou fournisseur</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">factures qu'il produit</text>
  <line x1="1120" y1="127.0" x2="667" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrée dans NomaUBL</text>
  <text x="1130" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">activité et type</text>
  <line x1="1120" y1="197.0" x2="750" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Factures ERP</text>
  <text x="1130" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">codes fiscaux, envoi coché d'office</text>
  <line x1="1120" y1="279.0" x2="1000" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
  <rect x="1120" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer le modèle</text>
  <text x="1130" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien ne part vers NomaUBL</text>
  <line x1="1120" y1="447.0" x2="1040" y2="462" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlit-arrow)"/>
</svg>

C'est l'éditeur de facture, appliqué à un modèle : un bandeau le rappelle, une carte au-dessus porte le **nom**, la **description** et le **partage** du modèle, et **Enregistrer le modèle** remplace *Enregistrer la facture* — rien n'est transmis à NomaUBL, et l'éditeur revient à la liste. L'en-tête ne demande que la société et le type de document. La section *Intégration* du modèle contient :

| Champ | Ce qu'il définit |
|---|---|
| **Ses factures** | *Factures clients* (émises par notre société) ou *Factures fournisseurs* (reçues, saisies à la main : le vendeur dans le carnet d'adresses, l'acheteur notre société). Changer de choix fait passer notre société de l'autre côté. |
| **Activité (NomaUBL)** | L'activité sous laquelle NomaUBL enregistre ses factures — la liste des activités de NomaUBL, ou une saisie (10 caractères au plus) ; vide : le défaut de NomaUBL. |
| **Type (NomaUBL)** | `FACTURE`, `AVOIR`… (20 caractères au plus) ; vide : le défaut de NomaUBL. |
| **ERP** — *Factures ERP* | Ses factures sont des [factures ERP](#erp-lines), et *Envoyer à l'ERP à l'enregistrement* y est coché au départ (à décocher sur une facture pour la garder). |
| **Type de transaction** | La valeur de départ de ses factures, modifiable sur chacune ; vide : celui de chaque client. Factures clients uniquement. |
| **Centre de coûts**, **Compte de produit** | Les valeurs de départ de ses factures, chacune modifiable sur la facture. |

### Ce que garde un modèle \{#template-content\}

| Conservé | Jamais conservé |
|---|---|
| La société et le type de document, le vendeur ou le fournisseur, le client et son adresse dans le carnet, le paiement, la livraison, les notes, les remises et majorations | Le numéro de document et le numéro de facture |
| Les lignes avec leurs articles, quantités, prix, TVA, codes fiscaux et comptes ERP | La date d'émission (l'échéance est gardée en nombre de jours après elle), la période de facturation, la date d'expédition |
| Le formulaire de saisie dans lequel il a été rempli (sinon celui de l'installation) | Les factures antérieures, la référence de commande, le numéro de commande du vendeur, la référence d'expédition |
| Sa section Intégration | Les dates, références de commande et de document et factures antérieures propres à chaque ligne |

### Modèles livrés \{#delivered\}

Deux modèles partagés sont fournis avec l'application NomaUBL de Liberty, dans chaque environnement : **Facture client** (type 380, échéance 30 jours après sa date) et **Facture fournisseur** (type 380, type de document `PV`, reçue, échéance à 30 jours) — ainsi nommés dans le choix de départ d'une nouvelle facture. Ils gardent leur nom et restent partagés ; ce qu'ils remplissent peut être modifié. La tâche `nomaubl-init-db` les ajoute là où ils manquent — un modèle livré supprimé revient à son exécution suivante.

### Qui peut modifier un modèle

Un modèle est proposé à son propriétaire et, une fois partagé, à tous. Seul son propriétaire le renomme, le partage ou le supprime ; le contenu d'un modèle livré peut être modifié par quiconque a le droit de modifier les modèles. **Nouveau modèle** et l'éditeur demandent `invoice.create` dans le rôle NomaUBL de l'utilisateur.

---

## Accès

| Rôle | Ce qu'il peut faire ici |
|---|---|
| Lecteur de la facturation électronique | La liste des modèles, en lecture seule. |
| Opérateur de la facturation électronique | Les nouvelles factures à partir des données de référence, ses propres modèles, l'envoi des factures à l'ERP. |
| Administrateur de la facturation électronique | Tout, y compris les données de référence. |

L'éditeur, *Nouvelle facture* et *Nouveau modèle* demandent en plus `invoice.create` dans le rôle NomaUBL de l'utilisateur — voir [Rôles](./setup.md#roles) et [Les actions suivent le rôle NomaUBL de l'utilisateur](./setup.md#nomaubl-rights).

---

## Conseils & bonnes pratiques

- **Un modèle par facture récurrente** : le client, les lignes et la section Intégration sont définis une fois ; une nouvelle facture se résume alors à un clic et à quelques quantités.
- **Renseigner l'activité et le type sur les modèles** quand le modèle e-invoicing de NomaUBL n'a pas d'activité par défaut : sinon NomaUBL refuse la facture, et aucun numéro n'est pris dans l'ERP.
- **Garder une facture hors de l'ERP** en décochant *Envoyer à l'ERP à l'enregistrement* ; elle peut partir plus tard depuis sa page.
- **Synchroniser les données de référence avant la première facture** : les centres de coûts, les comptes et les codes fiscaux viennent de l'ERP — voir [Alimentation depuis JD Edwards](./reference-data.md#sync).
