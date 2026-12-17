---
title: Listes personnalisées
description: "Créer des listes de référence définies par l'opérateur (code / libellés FR / EN) et les rattacher aux colonnes d'une grille — dropdowns et filtres s'activent automatiquement. Chaque liste se saisit ligne par ligne ou se synchronise depuis un connecteur API / SQL."
keywords: [NomaUBL, listes personnalisées, liste de référence, dropdown, picker, filtre, grille, vues de liste, refList, sync, connecteur api, connecteur sql]
---

# Listes personnalisées

Une **liste personnalisée** est une liste de référence définie par l'opérateur — une table `code → libelléFr / libelléEn` gérée à côté des catalogues réglementaires de [Listes de référence](./reference-lists.md). Son rôle : alimenter une grille. Rattacher une liste personnalisée à une colonne dans l'éditeur [Vues de liste](./list-views.md) et la colonne reçoit automatiquement un dropdown de filtre, un picker multi-sélection dans *Filtres avancés* et un renderer de cellule `code — libellé` — sans aucune modification de code.

Chaque liste se saisit ligne par ligne, se **complète depuis les tables NomaUBL** (les codes réellement présents dans les documents traités), ou se **synchronise depuis un connecteur** ([API](./api-connectors.md) ou [SQL](./sql-connectors.md)) quand la source de référence se trouve dans un système externe. La même requête / le même endpoint peut alimenter plusieurs listes en passant des paramètres différents par liste.

Les listes personnalisées ont leur propre domaine sur l'accueil des [Paramètres](./settings-overview.md), **Données propres**, juste après *Données de référence* (qui conserve les listes livrées).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 334" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlcl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlcl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlcl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlcl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="288" rx="14" fill="url(#nlcl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="62" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Données propres</text>
  <text x="435.2" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="447.2" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">list-activities</text>
  <rect x="899" y="62" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Activités des factures</text>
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
  <text x="340" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ FRANÇAIS</text>
  <text x="600" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ ANGLAIS</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">STORES</text>
  <text x="340" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="600" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Stores</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">CENTRAL</text>
  <text x="340" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Centrale</text>
  <text x="600" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Central</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">WEB</text>
  <text x="340" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Vente en ligne</text>
  <text x="600" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Online sales</text>
  <text x="240" y="290" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche : code et libellés</text>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une liste, ses codes</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ajoutés, modifiés, supprimés</text>
  <line x1="200" y1="137.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux libellés</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">code — libellé dans les grilles</text>
  <line x1="200" y1="247.0" x2="340" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
  <rect x="1000" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La liste elle-même</text>
  <text x="1010" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">créer, décrire, supprimer</text>
  <line x1="1000" y1="67.0" x2="929" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Utilisée par une vue</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtres et listes de choix</text>
  <line x1="1000" y1="247.0" x2="780" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlcl-arrow)"/>
</svg>

---

## La liste et ses codes \{#rows\}

Accès : **Paramétrage → Administration → Paramètres → Données propres**, puis la liste ; **+ Nouveau** sur l'accueil des Paramètres, ou **Nouvelle liste propre** au-dessus de la grille d'une liste, en crée une — son nom est l'identifiant auquel les [vues de liste](./list-views.md) font référence. La liste s'ouvre dans une grille, une ligne par code :

| Colonne | Description |
|---|---|
| **Code** | La valeur enregistrée — ce que contient la cellule de la colonne dans la grille (par ex. `PAR`, `MCU0070`, `01`). |
| **Libellé français** | Libellé affiché à côté du code dans la liste de choix et dans la cellule (`code — libellé`). |
| **Libellé anglais** | Libellé affiché quand l'interface est en anglais ; vide, le libellé français est repris. |

**+ Ajouter une ligne** ajoute un code, **Modifier en lot** change plusieurs lignes d'un coup, une ligne ouvre sa fiche et son menu la supprime. **Changer la description** réécrit la ligne affichée sous le nom de la liste ; **Supprimer cette liste** retire la liste après confirmation. Les codes sont triés dans les listes de choix.

---

## Source de synchronisation

Une liste personnalisée peut s'appuyer sur un système externe au lieu d'être saisie à la main. Le groupe *Source de sync (optionnelle)* se trouve sous le tableau des lignes. Choisir un [connecteur API](./api-connectors.md) ou un [connecteur SQL](./sql-connectors.md), puis un endpoint / une requête, puis mapper les champs de la réponse vers les trois colonnes de la liste.

| Champ | Description |
|---|---|
| **Connector** | **NomaUBL database** (`@nomaubl`, voir ci-dessous), puis tous les modèles `api-connector` et `sql-connector` définis. Le choix restreint le champ suivant aux cibles de ce connecteur. |
| **Endpoint / Requête** | Liste déroulante des endpoints (API) ou des requêtes (SQL) du connecteur. Désactivée tant qu'aucun connecteur n'est choisi. |
| **Code field** | Nom de colonne (SQL) ou clé JSON (API) que la sync lit comme `code` de chaque ligne. Obligatoire. |
| **Label FR field** | Colonne / clé du libellé français. Obligatoire. |
| **Label EN field** | Colonne / clé du libellé anglais. Optionnel. |
| **List path** *(API seulement)* | Chemin pointé vers le tableau dans le corps JSON. Supporte `data.items` et `items[0]`. Vide quand le corps est déjà un tableau JSON. |
| **Paramètres** | Couples clé / valeur par liste envoyés au connecteur comme valeurs fixes (pas de substitution de variables). La même requête peut alimenter plusieurs listes en enregistrant des valeurs différentes par liste ; les valeurs par défaut de la définition d'endpoint s'appliquent quand un champ est laissé vide. |
| **Sync now** | Appelle le connecteur, parcourt la réponse, construit l'ensemble de lignes et remplace les lignes en place. Un bandeau traduit indique `N ligne(s) synchronisée(s) depuis connecteur · endpoint` en cas de succès ou l'erreur sous-jacente en cas d'échec. |

### Depuis la base NomaUBL \{#nomaubl-source\}

Avec le connecteur **NomaUBL database**, la liste est alimentée par les valeurs présentes dans les tables NomaUBL. L'endpoint choisit la colonne :

| Endpoint | Valeurs |
|---|---|
| *Activity code (F564230)* | Codes activité des documents traités. |
| *Sub-type (F564230)* | Sous-types de document. |
| *Document type (F564230)* | Types de document (`dct`). |
| *Company (F564230)* | Sociétés (`kco`). |
| *Business unit (F564230)* | Unités d'activité. |
| *Send to PA flag (F564230)* | Indicateurs d'envoi à la PA. |
| *Validation level (F564236)* | Niveaux de gravité des contrôles de validation. |

Aucun mappage de champ n'est nécessaire. **Sync now** se contente d'**ajouter** les codes absents de la liste et conserve chaque code existant avec ses libellés ; le bandeau indique `N new code(s) added, M kept`. Les libellés des nouveaux codes se complètent ensuite à la main.

La configuration de synchronisation est enregistrée dans le même modèle de liste, sous `sync.connector`, `sync.endpoint`, `sync.codeField`, `sync.labelFrField`, `sync.labelEnField`, `sync.listPath` et `sync.params`. Les consommateurs de liste (renderer de cellule, dropdown *Filtres avancés*, ligne de filtre par colonne) ne voient jamais ces clés comme des entrées — elles sont filtrées par `parseRefOptions`.

Une synchronisation n'enregistre pas la liste automatiquement ; elle ne fait que reconstruire le tableau des lignes. Cliquer sur **Enregistrer** pour valider les lignes synchronisées.

---

## Listes fournies \{#ready-made-lists\}

NomaUBL livre des listes personnalisées utilisées par les [Vues de liste](./list-views.md) par défaut pour leurs colonnes à liste de valeurs :

| Liste | Contenu |
|---|---|
| `list-activite` | Codes activité, complétés depuis la base NomaUBL. |
| `list-sub-type` | Sous-types de document, complétés depuis la base NomaUBL. |
| `list-companies` | Sociétés, synchronisées par la requête `getCompanies` du [connecteur `jde-sql`](./sql-connectors.md#jde-sql) livré. |
| `list-send-pa` | Destination de la facture : `1` À transmettre à la PA, `2` Non destinée à la PA, `3` En attente de revue avant envoi. |
| `list-level` | Niveaux de gravité : Bloquant, Erreur, Avertissement, Information. |
| `list-validation-sources` | Sources des contrôles de validation : schéma XSD, EN 16931, CIUS-FR, CTC FR étendu, Chorus Pro, règles NomaUBL, et les étapes techniques (UBL, XML, PDF, transformation XSL, validation, PA, base de données, traitement). |
| `list-flux` | Sens de l'e-reporting : `1` Réception (achats), `2` Émission (ventes). |
| `list-review` | Indicateur de suivi : `Y` Traité, `N` En attente. |

Une liste intégrée **`validation-rules`** est aussi proposée aux vues de liste : les règles du catalogue [Schematron](../references/schematrons.md), pour qu'une colonne de règle affiche sa description à côté de son code.

---

## Utiliser une liste personnalisée dans une grille

Une liste personnalisée se rattache à une grille via l'éditeur [Vues de liste](./list-views.md). Sur la ligne de colonne, renseigner le champ `refList` avec le `name` de la liste :

```json
{
  "name": "logBusinessUnit",
  "label": "Business unit",
  "labelFr": "Unité d'activité",
  "type": "string",
  "refList": "business-units",
  "width": 150,
  "visible": true,
  "filter": true
}
```

Effets sur la grille :

- **Renderer de cellule** — chaque cellule affiche `code — libellé` (FR ou EN selon la locale) au lieu du code brut. Les valeurs vides restent vides.
- **Ligne de filtre par colonne** — le champ texte est remplacé par un dropdown recherchable alimenté par les lignes de la liste. Chaque entrée est `code — libellé`.
- **Picker multi-sélection des Filtres avancés** — la liste alimente le picker multi-sélection. Choisir plusieurs entrées émet une clause `IN (?,?,?)` côté serveur.

Aucune modification de code n'est nécessaire — ajouter une ligne à la liste, la synchroniser depuis un connecteur ou renommer un libellé met à jour la grille au rendu suivant.

---

## Endpoints REST

L'éditeur de liste et les consommateurs de la grille partagent le même back-end :

| Méthode | Chemin | Rôle |
|---|---|---|
| `GET` | `/api/ref-lists` | Renvoie toutes les listes définies avec leurs lignes. La grille charge une fois par session et met en cache ; l'éditeur invalide le cache à l'enregistrement. |
| `GET` | `/api/ref-lists/{name}` | Renvoie une liste avec ses lignes + la config sync quand elle existe. |
| `PUT` | `/api/ref-lists/{name}` | Écrit la liste. Corps : `{ name, rows: [...], sync: {...} ou null }`. |
| `POST` | `/api/ref-lists/{name}/sync` | Déclenche la synchronisation. Renvoie l'ensemble de lignes reconstruit en cas de succès, l'erreur du connecteur sous-jacent en cas d'échec. |

---

## Conseils & bonnes pratiques

- **Choisir un nom stable.** Le nom de la liste est ce que les specs de colonne référencent sous `refList`. Renommer une liste plus tard casse toutes les specs qui pointent dessus — mieux vaut supprimer puis recréer sous le nouveau nom une fois les specs de colonne mises à jour.
- **Garder le libellé FR rempli.** Le renderer de cellule retombe sur le libellé FR quand la locale active est FR ; un libellé FR vide fait apparaître le code brut dans la grille, ce qui n'est rarement ce qu'un opérateur attend.
- **Une requête connecteur, plusieurs listes.** Quand plusieurs listes partagent la même requête back-end (par ex. *unités actives pour la société 00070* vs. *unités actives pour la société 00080*), enregistrer la requête une fois sur un connecteur SQL ou API et alimenter des *Paramètres* différents par liste. Les valeurs par défaut de l'endpoint complètent le reste.
- **La synchronisation par connecteur remplace, la source NomaUBL complète.** Avec un connecteur API ou SQL, *Sync now* retire toutes les lignes existantes avant d'insérer les nouvelles : les modifications manuelles faites entre deux synchronisations sont perdues. Avec la base NomaUBL, la synchronisation ajoute seulement les nouveaux codes et conserve les libellés saisis à la main.
- **Une colonne cachée reste filtrable.** Une colonne rattachée à une liste personnalisée peut être marquée `visible: false` dans la spec et continuer à apparaître dans *Filtres avancés* — utile pour les champs techniques comme `logBusinessUnit` qu'un opérateur veut filtrer sans les afficher.
