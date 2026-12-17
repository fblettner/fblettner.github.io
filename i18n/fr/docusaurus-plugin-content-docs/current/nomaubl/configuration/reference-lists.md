---
title: Listes de référence
description: "Catalogue des listes de référence standard de la facturation électronique française intégrées à NomaUBL : listes de codes ISO / UN / CEN, valeurs des termes métier Factur-X / EN 16931, et codes action / rejet côté PA."
keywords: [NomaUBL, listes de référence, facturation électronique, EN 16931, Factur-X, UNTDID, ISO 4217, ISO 3166, UN/ECE, BT-3, BT-23, BT-29, BT-118, VATEX, scheme IDs, JD Edwards, SAP, NetSuite]
---

# Listes de référence

La section **Reference Lists** rassemble les **listes de codes standard** requises par la Réforme française de la facturation électronique et par le modèle sémantique européen sous-jacent (EN 16931 / Factur-X). Chaque liste est un vocabulaire contrôlé — codes pays, codes devise, types de facture, catégories de TVA, etc. — utilisé par NomaUBL pour valider les documents UBL et alimenter les listes déroulantes de l'interface.

La majorité de ces listes proviennent de standards internationaux (ISO, UN/CEFACT, CEN) ; quelques-unes correspondent à des codes côté PA spécifiques à l'infrastructure française (codes action, codes de motif de rejet). NomaUBL est livré avec un contenu par défaut pré-renseigné pour chaque liste ; ses libellés se personnalisent (notamment les traductions bilingues FR/EN) et des codes propres à l'activité peuvent s'ajouter.

Cette page s'applique à des documents issus de n'importe quel système source — JD Edwards, SAP, NetSuite, ERP personnalisé — tant que la source est mappée vers UBL.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlvl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlvl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlvl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlvl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="348" rx="14" fill="url(#nlvl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="62" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Données de référence</text>
  <text x="464.6" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="476.6" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">invoice-types</text>
  <rect x="899" y="62" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice Type Codes (UNTDID 1001 — BT-3)</text>
  <rect x="240" y="118" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="304.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="376" y="118" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="429.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <rect x="490" y="118" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="559.5" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Nouvelle liste propre</text>
  <rect x="637" y="118" width="145" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="709.5" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Changer la description</text>
  <rect x="790" y="118" width="139" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="859.5" y="132.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer cette liste</text>
  <rect x="240" y="152" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE</text>
  <text x="310" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ FRANÇAIS</text>
  <text x="520" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ ANGLAIS</text>
  <text x="750" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NATURE</text>
  <text x="850" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROPOSÉ</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">380</text>
  <text x="310" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture commerciale</text>
  <text x="520" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Commercial invoice</text>
  <text x="750" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture</text>
  <rect x="850" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">381</text>
  <text x="310" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Avoir</text>
  <text x="520" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Credit note</text>
  <text x="750" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Avoir</text>
  <rect x="850" y="219.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="230.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">384</text>
  <text x="310" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture rectificative</text>
  <text x="520" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Corrected invoice</text>
  <text x="750" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture</text>
  <rect x="850" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="274" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">389</text>
  <text x="310" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Autofacture</text>
  <text x="520" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Self-billed invoice</text>
  <text x="750" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture</text>
  <rect x="850" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="861.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="304" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">751</text>
  <text x="310" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture — informations comptables</text>
  <text x="520" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoice information for accounting</text>
  <text x="750" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Facture</text>
  <rect x="850" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="861.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <text x="240" y="350" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche : code, nature, libellés, proposé</text>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une liste, ses codes</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ajoutés, modifiés, supprimés</text>
  <line x1="200" y1="137.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux libellés</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">français et anglais</text>
  <line x1="200" y1="237.0" x2="340" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une liste propre</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">créer, décrire, supprimer</text>
  <line x1="1000" y1="67.0" x2="929" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Types de facture seulement</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nature et proposé</text>
  <line x1="1000" y1="217.0" x2="820" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Non proposé</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">gardé, absent des choix</text>
  <line x1="1000" y1="287.0" x2="900" y2="335" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlvl-arrow)"/>
</svg>

---

## Mode d'édition commun à toutes les listes

Accès : **Paramétrage → Administration → Paramètres → Données de référence**, puis la liste. Chaque liste de référence s'ouvre dans la même **grille** ; seules les valeurs de codes et la référence réglementaire associée diffèrent.

| Colonne | Description |
|---|---|
| **Code** | Code standard, tel que défini par le référentiel d'origine (par ex. `EUR`, `380`, `S`, `0088`). |
| **Libellé français** | Libellé affiché quand l'interface est en français. |
| **Libellé anglais** | Libellé affiché quand l'interface est en anglais. |
| **Nature** · **Proposé** | *Types de facture seulement* : si le code est une facture ou un avoir, et s'il est proposé dans les listes de choix — voir [Types de facture](#invoice-types). |

**+ Ajouter une ligne** ajoute un code, **Modifier en lot** change plusieurs lignes d'un coup, une ligne ouvre sa fiche (*Code*) et son menu la supprime. Une modification part du code tel qu'il est enregistré : les champs non modifiés gardent leur valeur. Les filtres de la grille retrouvent un code ou un libellé.

:::info[Listes personnalisées (non standard)]
Les quinze listes ci-dessous sont les catalogues réglementaires livrés avec NomaUBL. Les listes définies par les opérateurs — qui alimentent les listes déroulantes et les filtres d'une grille depuis des données externes — se trouvent sur une page dédiée : [Listes personnalisées](./custom-lists.md). Elles peuvent aussi être synchronisées depuis un connecteur API ou SQL au lieu d'être saisies ligne par ligne.
:::

---

## Listes standard fournies par NomaUBL

Les quinze listes ci-dessous sont intégrées à NomaUBL et alignées sur la réglementation. Elles couvrent tous les référentiels nécessaires à la validation de bout en bout des documents UBL dans la chaîne française de facturation électronique.

| Liste | Standard / terme métier | Rôle |
|---|---|---|
| **Country Codes** | ISO 3166-1 alpha-2 | Codes pays sur deux lettres utilisés pour les adresses acheteur / vendeur / livraison. |
| **Currency Codes** | ISO 4217 — `BT-5` / `BT-6` | Devise du document et devise comptable des factures. |
| **Invoice Type Codes** | UNTDID 1001 — `BT-3` | Type de document de facturation (par ex. facture commerciale, avoir, facture rectificative), chacun qualifié de facture ou d'avoir — voir [plus bas](#invoice-types). |
| **Note Type Codes** | UNTDID 4451 — `BT-22` | Qualificatif des notes en texte libre attachées à la facture. |
| **Payment Means Codes** | UNTDID 4461 — `BT-81` | Modalités de règlement de la facture (virement, prélèvement, carte…). |
| **Profile IDs** | `BT-23` (*Cadre de facturation*) | Identifiant du cadre de facturation / processus métier. |
| **Customization IDs** | `BT-24` | Identifiant de spécification ; il détermine le Schematron appliqué (CIUS-FR ou CTC FR étendu). |
| **Scheme IDs** | `BT-29` / `BT-30` / `BT-34` / `BT-49` / `BT-71` | Référentiels d'identifiants (schémas d'adressage électronique, schémas d'identifiant tiers). |
| **Unit of Measure Codes** | Recommandation UN/ECE 20 — `BT-130` | Codes d'unité de quantité sur les lignes de facture (pièce, kilogramme, heure…). |
| **VAT Category Codes** | UN/ECE 5305 — `BT-118` / `BT-151` | Catégorie de TVA au niveau document et au niveau ligne (taux normal, taux zéro, exonéré, autoliquidation…, y compris `L` IGIC des Canaries et `M` IPSI de Ceuta et Melilla). |
| **VATEX Exemption Reason Codes** | VATEX — `BT-121` | Codification du motif d'exonération de TVA, référencé quand une ligne est exonérée. |
| **VAT Point Date Codes** | UNTDID 2005 — `BT-8` | Exigibilité de la TVA : date de facture, de livraison ou de paiement. |
| **Document Reference Codes** | UNTDID 1153 — `BT-128-1` | Schéma de l'identifiant d'objet facturé (bon de livraison, bon de commande…). |
| **Expected Action Codes** | `Y56ACTN` (*Action attendue*) | Codes d'action attendus par la Plateforme Agréée (catalogue côté PA). |
| **Rejection Reason Codes** | `Y56RSRC` (*Motif de rejet*) | Motifs renvoyés par la PA lors du rejet d'une facture. |

Les listes contiennent l'intégralité des codes de leur norme — par exemple 62 codes de type de facture, 84 moyens de paiement, 30 unités de mesure. Une mise à jour **ajoute** les codes manquants d'une liste sans jamais supprimer ni renommer un code présent : les libellés adaptés sur une instance sont conservés.

### Types de facture : facture ou avoir \{#invoice-types\}

La liste *invoice-types* comporte une colonne **Nature**, avec *Facture* ou *Avoir* — la lecture EN 16931 de chaque code, enregistrée sous la forme `code = libelléFr|libelléEn|INVOICE` ou `CREDIT`. Treize codes sont des avoirs dès l'installation : `81`, `83`, `261`, `262`, `296`, `308`, `381`, `396`, `420`, `458`, `502`, `503`, `532`. Le type détermine :

- si l'UBL est produit sous forme de document **CreditNote** plutôt que d'Invoice ;
- la façon dont un document compte dans la [Synthèse](../application/billing-overview.md) (les avoirs viennent en déduction du chiffre d'affaires) ;
- le **signe** des montants B2C en [e-reporting](../application/ereporting.md).

Un code absent de la liste, ou listé sans type, suit la table EN 16931.

La colonne **Proposé** décide si un code est proposé. Un code décoché reste dans la liste — ses libellés s'affichent toujours sur les factures existantes et son type facture / avoir s'applique encore — mais il n'est plus proposé dans aucune liste de choix : valeurs par défaut UBL, formulaire de facture, filtres des listes et de l'Explorateur (enregistré comme quatrième champ `N`). Une nouvelle installation contient les 62 codes, dont seuls les **16 codes de la facturation électronique française** sont actifs : `380`, `381`, `384`, `386`, `389`, `393`, `396`, `261`, `262`, `471`, `472`, `473`, `500` à `503`. Une mise à jour complète le type des codes existants et ne modifie jamais ceux qui sont actifs.

---

## Conseils & bonnes pratiques

- **S'en tenir aux codes standard.** Ajouter un code hors référentiel rompt la validation en aval — la PA, la PA destinataire et l'annuaire PPF s'attendent tous à des valeurs standard.
- **Personnaliser les libellés, pas les codes.** Adapter un libellé au vocabulaire métier est sans risque ; renommer le code sous-jacent ne l'est pas.
- **Les libellés bilingues ne sont pas optionnels.** Renseigner systématiquement Label FR et Label EN — l'interface se replie sur le code brut quand le libellé de la locale active est vide.
- **Maintenir VATEX cohérent avec les catégories de TVA.** Les codes VATEX n'ont de sens qu'associés à une catégorie de TVA exonérante — l'un sans l'autre produit des factures invalides.
- **Les codes Action / Rejet sont définis côté PA.** Si la PA renomme ou ajoute des codes dans son catalogue, répliquer la modification ici pour maintenir l'alignement entre l'interface et les payloads d'API.
