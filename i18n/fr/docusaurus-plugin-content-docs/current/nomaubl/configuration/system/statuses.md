---
title: Statuts
description: "Définit les statuts de cycle de vie reconnus par NomaUBL : code réglementaire, étiquette interne, libellés bilingues, nom d'événement attendu par la Plateforme Agréée, indicateur Récupéré de la plateforme, et Groupes qui pilotent les compteurs du tableau de bord et les filtres SQL. Une grille avec filtres, une fiche par statut, les groupes en étiquettes colorées ; le même écran pour le catalogue des statuts d'e-reporting."
keywords: [NomaUBL, statuts, cycle de vie facture, e-invoicing, e-reporting, Plateforme Agréée, code statut, groupes de statut, InvoiceStatusCatalog, polling, tableau de bord, JD Edwards, SAP, NetSuite]
---

# Statuts

Le **Catalogue des statuts** définit les **statuts de cycle de vie** qu'une facture peut prendre dans NomaUBL — codes tels que `200` *Déposée*, `205` *Paiement reçu*, `9906` *En cours de traitement*. Les mêmes codes apparaissent dans **E-Invoicing → Actions**, dans la **modale de détail facture** et dans tous les widgets du tableau de bord.

Chaque ligne associe un code réglementaire à :

- l'**Étiquette** interne par laquelle le code de NomaUBL le désigne ;
- les **libellés bilingues** affichés dans l'interface ;
- le **Code plateforme** envoyé à l'API de la Plateforme Agréée ;
- **Récupéré de la plateforme**, qui détermine si le statut est relu sur la plateforme ;
- les **Groupes** qui rattachent le statut aux compteurs du tableau de bord et aux filtres SQL.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé — tant que la source est mappée vers UBL.

---

## Accès au paramètre \{#opening\}

- Accès : **Paramétrage → Administration → Paramètres → Facturation électronique → Catalogue des statuts** ; les statuts des déclarations se trouvent sous **E-reporting → Catalogue des statuts d'e-reporting**, sur le même écran.
- La grille présente chaque statut déclaré, une ligne par statut : **Code**, **Étiquette**, **Libellé français**, **Libellé anglais**, **Code plateforme**, **Récupéré de la plateforme** et les **Groupes** en étiquettes colorées. **Filtres avancés** et les filtres de colonnes la restreignent ; **+ Ajouter une ligne** ajoute un statut, **Modifier en lot** change plusieurs lignes d'un coup, et une ligne ouvre sa fiche (*Statut*), où se cochent les groupes.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlsc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlsc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlsc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlsc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="348" rx="14" fill="url(#nlsc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="62" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Facturation électronique</text>
  <text x="488.12" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="500.12" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Catalogue des statuts</text>
  <rect x="899" y="62" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Codes de statut des factures, libellés, groupes et codes plateforme</text>
  <rect x="240" y="118" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="293.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres avancés</text>
  <rect x="354" y="118" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="418.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="490" y="118" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="543.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <rect x="240" y="152" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE</text>
  <text x="296" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTIQUETTE</text>
  <text x="460" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ FRANÇAIS</text>
  <text x="564" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ ANGLAIS</text>
  <text x="672" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE PLAT.</text>
  <text x="754" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉCUPÉRÉ</text>
  <text x="818" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GROUPES</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">205</text>
  <text x="296" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_APPROVED</text>
  <text x="460" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Approuvée</text>
  <text x="564" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Approved</text>
  <text x="672" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="189.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="846.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminal</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">207</text>
  <text x="296" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_DISPUTED</text>
  <text x="460" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">En litige</text>
  <text x="564" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Disputed</text>
  <text x="672" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="219.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="230.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="219.0" width="94" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="865.0" y="230.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error · business</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">212</text>
  <text x="296" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_PAYMENT_RECEIPT</text>
  <text x="460" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Encaissée</text>
  <text x="564" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Payment received</text>
  <text x="672" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="249.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="846.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminal</text>
  <rect x="240" y="274" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">213</text>
  <text x="296" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_REJECTED</text>
  <text x="460" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejetée</text>
  <text x="564" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Rejected</text>
  <text x="672" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="765.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="818" y="279.0" width="98" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="867.0" y="290.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Error · technical</text>
  <rect x="240" y="304" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">9903</text>
  <text x="296" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STATUS_SENT_TO_PA</text>
  <text x="460" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Envoi à la PA</text>
  <text x="564" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Sent to PA</text>
  <text x="672" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="754" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="765.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="818" y="309.0" width="60" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="848.0" y="320.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">In flight</text>
  <text x="240" y="350" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche : les groupes cochés en étiquettes colorées</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chercher un statut</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtres sur chaque colonne</text>
  <line x1="200" y1="117.0" x2="240" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étiquette</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jamais modifiée</text>
  <line x1="200" y1="217.0" x2="300" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter une ligne</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un statut propre</text>
  <line x1="1000" y1="117.0" x2="482" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Récupéré</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lu sur la plateforme</text>
  <line x1="1000" y1="217.0" x2="776" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupes</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">compteurs et étapes</text>
  <line x1="1000" y1="287.0" x2="880" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsc-arrow)"/>
</svg>

---

## Champs par ligne

| Colonne | Exemple | Description |
|---|---|---|
| **Code** | `200` | Code de statut réglementaire enregistré en base (`tableHeader`). Identifiant de référence du statut dans NomaUBL. |
| **Étiquette** *(lecture seule)* | `STATUS_DEPOSITED` | Nom interne par lequel le code de NomaUBL désigne le statut. Jamais modifié. |
| **Libellé français** | `Déposée` | Libellé français affiché dans l'interface quand la locale active est le français. |
| **Libellé anglais** | `Deposited` | Libellé anglais affiché dans l'interface quand la locale active est l'anglais. |
| **Code plateforme** | `fr_e_invoicing_200` | Nom d'événement transmis à l'API de la Plateforme Agréée — placé dans le tableau `names[]` des appels de statut. **Plusieurs codes, séparés par des virgules**, peuvent pointer vers ce statut : une seule liste sert des factures dont les statuts viennent de sources différentes (la plateforme principale et Chorus Pro, par exemple) sans la dupliquer. Chaque code doit correspondre exactement à ce qu'attend sa PA. **Laissé vide** sur une ligne où *Récupéré de la plateforme* est coché, le statut est rapproché sur son propre code — ce que renvoie une plateforme à base de CDAR — et la liste livrée fonctionne telle quelle ; ces codes implicites restent hors du filtre `names[]` envoyé aux PA qui filtrent côté serveur. |
| **Récupéré de la plateforme** | case à cocher | Quand elle est cochée, NomaUBL relit ce statut sur la plateforme à chaque récupération des statuts. Décocher pour écarter un statut. |
| **Groupes** | multi-sélection | Compteur de niveau supérieur et étape funnel auxquels le statut est rattaché — alimente les compteurs et les filtres des tableaux de bord. Voir [Groupes](#groupes) ci-dessous. |

Une modification part du statut tel qu'il est enregistré : les champs non modifiés gardent leur valeur. Le menu d'une ligne la supprime.

Les statuts 212 *Encaissée* et 211 *Paiement transmis* sont aussi ceux que NomaUBL **transmet** à la plateforme sous forme de flux de statut de cycle de vie (CDAR) — voir [Statuts transmis](../../sync/statuses-sent.md).

---

## Groupes

Le champ Groupes propose dix valeurs prédéfinies sur deux axes :

### Niveau supérieur — compteurs et filtres SQL

| Valeur | Libellé | Utilisé par |
|---|---|---|
| `inflight` | **En cours** | Carte hero *En cours* du tableau de bord ; filtres SQL qui dénombrent les factures « encore en mouvement ». |
| `errorTech` | **Erreur · Tech** | Carte hero *Rejetée — IT* du tableau de bord ; remonte les échecs techniques / pipeline (XSL, PDF, HTTP PA, base). |
| `errorBusiness` | **Erreur · Métier** | Carte hero *Rejetée — Métier* du tableau de bord ; remonte les échecs de validation / réglementaires émis par l'acheteur ou la PA. |
| `terminal` | **Terminal** | Drill-down *Total* du tableau de bord pour les factures en fin de vie (déposée, payée, archivée, refusée). |

### Étapes funnel — graphes du pipeline

| Valeur | Libellé | Utilisé par |
|---|---|---|
| `created` | **Étape · Créée** | *Funnel pipeline* — créée localement, pas encore envoyée. |
| `sent` | **Étape · Envoi** | *Funnel pipeline* — envoyée à la PA, en attente d'acquittement. |
| `pending` | **Étape · Attente PA** | *Funnel pipeline* — PA a acquitté, en attente du traitement aval. |
| `transmission` | **Étape · Transmission** | *Funnel pipeline* — transmise à la PA de l'acheteur. |
| `approved` | **Étape · Acceptée** | *Funnel pipeline* / *Couverture e-Reporting* — acceptée à chaque étape. |
| `rejected` | **Étape · Rejetée** | *Funnel pipeline* / *Couverture e-Reporting* — rejetée à une étape quelconque. |

Un statut déclare **autant de groupes que nécessaire** — typiquement une valeur de niveau supérieur plus une étape. La palette des pastilles de l'en-tête de ligne reprend celle de la multi-sélection : l'affectation se vérifie d'un coup d'œil.

L'endpoint `/api/status-codes/groups` sert la carte fusionnée, et le store React `statusGroupsStore` la met en cache une fois au démarrage de l'application. Ajouter un nouveau code de statut PA devient une modification d'une ligne dans le template — aucune intervention Java requise.

---

## Articulation des champs entre eux

- **Code** est la source de vérité en base (`tableHeader`).
- **Étiquette** est le nom par lequel le code de NomaUBL désigne le statut. Elle est en lecture seule.
- **Libellé français / anglais** alimentent les textes des écrans. Les deux doivent être renseignés — quand un libellé est vide, l'interface se replie sur le Code.
- **Code plateforme** définit le contrat avec la Plateforme Agréée. Si la plateforme renomme un événement, seul le code plateforme change — l'Étiquette reste stable.
- **Récupéré de la plateforme** pilote la récupération des statuts. Les statuts positionnés uniquement en local (résultats de validation interne par exemple) l'ont en général désactivé.
- **Groupes** alimente les compteurs du tableau de bord via `/api/status-codes/groups`. Un statut sans groupe est invisible au tableau de bord.

---

## Conseils & bonnes pratiques

- **Aligner les Codes sur la réglementation.** C'est le langage commun entre NomaUBL, la PA et les outils aval — éviter les codes personnalisés.
- **Traiter l'Étiquette comme un contrat interne stable.** Elle est en lecture seule à dessein : le code de NomaUBL désigne le statut par elle.
- **Faire correspondre les codes plateforme exactement au catalogue de la PA.** Une faute de frappe dans `fr_e_invoicing_xxx` produit des échecs d'intégration silencieux (la PA rejette les noms d'événements inconnus).
- **Cocher *Récupéré de la plateforme* uniquement sur les statuts effectivement émis par la PA.** Interroger des statuts non supportés gaspille des appels API et pollue les journaux par des résultats vides.
- **Affecter au moins un groupe de niveau supérieur à chaque statut actif.** Faute de quoi les cartes hero *En cours / Rejetée — IT / Rejetée — Métier* du tableau de bord sous-comptent.
- **Un statut peut appartenir à deux groupes de niveau supérieur.** Une validation rejetée localement que la PA ne voit jamais peut être à la fois `errorTech` et `terminal` — le tableau de bord la compte une fois par axe.
- **Utiliser les filtres.** Un filtre sur un fragment de libellé ou de code plateforme va plus vite que le défilement de la liste, surtout après une mise à jour réglementaire qui ajoute cinq ou six codes.
- **Les libellés bilingues ne sont pas optionnels.** Renseigner *Libellé français* et *Libellé anglais* — l'interface se replie sur le Code quand le libellé de la locale active est vide, ce qui est peu lisible.
