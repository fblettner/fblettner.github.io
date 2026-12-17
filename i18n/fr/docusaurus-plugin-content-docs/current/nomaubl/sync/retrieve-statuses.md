---
title: Récupération des statuts
description: "La récupération des statuts de NomaUBL : les événements de cycle de vie de la Plateforme Agréée (codes XP Z12-012 200, 201, 206, 207, 210, 213…) reportés dans le cycle de vie et l'en-tête de facture, par une tâche lancée à la main ou planifiée — et le menu Intégrité : contrôles Intégrité des statuts, Ordre du cycle de vie et UUID plateforme."
keywords: [NomaUBL, synchronisation, récupération des statuts, cycle de vie, XP Z12-012, événements de statut, 200, 201, 206, 207, 210, 213, F564231, F564235, horodatage repère, intégrité, intégrité des statuts, ordre du cycle de vie, UUID plateforme, resolve-invoice, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Récupération des statuts

La **récupération des statuts** rapatrie les **événements de cycle de vie** émis par la Plateforme Agréée — les codes définis par la réforme française de la facturation électronique (XP Z12-012) : `200` Déposée, `201` Mise à disposition, `206` Approuvée partiellement, `207` En litige, `210` Refusée, `213` Rejetée, et le reste du cycle. Chaque événement est ajouté à la table de cycle de vie locale et le statut courant de la facture est mis à jour.

Elle est **distincte de l'[import plateforme](./import.md)** :

- l'*import plateforme* traite la **confirmation d'import asynchrone** qui suit un dépôt réussi (`9906` → `10` / `9907`) ;
- la *récupération des statuts* traite les **codes de cycle de vie** émis par la PA *après* l'import (`200`, `201`, `206`, `207`, `210`, `213`, …).

Les deux s'exécutent comme tâches planifiées, chacune avec son intervalle — voir *Conseils* ci-dessous. La récupération fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé — car la production des événements de cycle de vie incombe à la PA.

Accès : **Synchronisation → Récupération des statuts** pour la lancer ; **Intégrité → Intégrité des statuts**, **Ordre du cycle de vie** et **UUID plateforme** pour les [contrôles](#integrity-checks).

---

## Vue d'ensemble

<svg viewBox="0 0 1000 460" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="rs-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="rs-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="rs-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="240" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⏱ Récupération des statuts</text>
  <text x="160" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">tâche lancée ou planifiée</text>
  <rect x="40" y="110" width="240" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="134" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📅 Lecture du repère</text>
  <text x="160" y="152" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">date de dernière récupération</text>
  <line x1="160" y1="80" x2="160" y2="110" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <rect x="350" y="100" width="320" height="80" rx="10" fill="url(#rs-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="510" y="126" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">📡 Appel au point d'accès PA</text>
  <text x="510" y="146" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">since = horodatage repère</text>
  <text x="510" y="164" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">codes = statuts récupérés</text>
  <line x1="280" y1="140" x2="350" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <rect x="730" y="100" width="220" height="80" rx="10" fill="url(#rs-g-blue-strong)" stroke="#4a9eff" strokeWidth="2" strokeDasharray="6 3"/>
  <text x="840" y="128" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">🔁 Pour chaque événement</text>
  <text x="840" y="148" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">boucle</text>
  <line x1="670" y1="140" x2="730" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <rect x="40" y="240" width="380" height="80" rx="10" fill="url(#rs-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="230" y="266" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📜 Ajout au cycle de vie</text>
  <text x="230" y="286" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564235 — ajout seul</text>
  <text x="230" y="304" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">code · message · motif · action</text>
  <rect x="500" y="240" width="380" height="80" rx="10" fill="url(#rs-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="690" y="266" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 MAJ en-tête facture</text>
  <text x="690" y="286" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.78">F564231 — statut courant</text>
  <text x="690" y="304" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">= code de l'événement</text>
  <path d="M 840 180 L 840 220 L 230 220 L 230 240" stroke="#4a9eff" strokeWidth="1.4" fill="none" markerEnd="url(#rs-arrow)"/>
  <text x="510" y="213" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">par événement</text>
  <line x1="420" y1="280" x2="500" y2="280" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
  <path d="M 690 320 L 690 350 L 920 350 L 920 180" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#rs-arrow-slate)"/>
  <text x="930" y="270" fontSize="9" fill="#94a3b8" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">suivant</text>
  <rect x="350" y="380" width="220" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="460" y="404" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📅 Avance du repère</text>
  <text x="460" y="422" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">date de dernière récupération</text>
  <path d="M 950 140 L 980 140 L 980 360 L 460 360 L 460 380" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#rs-arrow-slate)"/>
  <text x="720" y="352" fontSize="9" fill="#94a3b8" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">événements traités</text>
  <rect x="640" y="380" width="200" height="60" rx="10" fill="url(#rs-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="740" y="404" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Journal</text>
  <text x="740" y="422" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">journal de l'exécution</text>
  <line x1="570" y1="410" x2="640" y2="410" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#rs-arrow)"/>
</svg>

Chaque exécution ne lit que les événements postérieurs à l'horodatage repère et l'avance après un passage réussi — l'exécution suivante reprend exactement là où la précédente s'est arrêtée.

---

## Exécution \{#run\}

**Synchronisation → Récupération des statuts** ouvre la page de la tâche **Récupération des statuts** (`nomaubl-status-retrieval`) : **Exécuter**, ses planifications et ses dernières exécutions. Une exécution démarre la récupération dans NomaUBL et la suit jusqu'à son terme ; une récupération déjà en cours dans NomaUBL est attendue, jamais lancée deux fois. L'exécution échoue quand NomaUBL la termine en erreur, ce qui déclenche l'alerte de la tâche — ce que garde une exécution, sous quel compte elle agit et combien de temps elle attend : [Tâches exécutées par Nomaflow](./scheduled-jobs/overview.md#nomaflow-jobs) et [Ce que garde une exécution](./scheduled-jobs/overview.md#run-outcome).

La récupération n'a aucun paramètre : tous les événements postérieurs à l'horodatage repère, pour chaque statut du catalogue marqué **Récupéré de la plateforme**, sont rapatriés dans la même exécution. Aucune sélection par facture.

NomaUBL exécute aussi la récupération selon sa propre planification : la tâche **Récupération des statuts** de **Synchronisation → Tâches planifiées**, avec son **Intervalle (minutes)** et sa plage de silence (**Silence à partir de** / **Silence jusqu'à**) dans son éditeur — voir [Tâches planifiées](./scheduled-jobs/overview.md). La planifier à un seul endroit : l'intervalle de NomaUBL ou une planification Nomaflow, jamais les deux.

---

## Déroulement

Chaque exécution enchaîne quatre étapes :

1. **Lecture de l'horodatage repère.** La date de la dernière récupération est conservée dans les paramètres de facturation électronique (champ **Last retrieved at**, onglet *Status*). Elle alimente le paramètre `since` de l'appel à la PA. Une société dont les paramètres propres interrogent leur propre connecteur ou point d'accès de statuts garde sa propre date.
2. **Appel aux points d'accès d'événements de la PA** — les **Lifecycle endpoints** des mêmes paramètres (vide : `invoice-statuses` ; par exemple `invoice-statuses, invoice-statuses-selfbilled` quand la plateforme sépare le cycle des ventes et celui de l'autofacturation). Les événements demandés sont ceux des statuts marqués **Récupéré de la plateforme** dans le [catalogue des statuts](../configuration/system/statuses.md).
3. **Application de chaque événement.** Pour chaque événement renvoyé par la PA :
   - une ligne est ajoutée à la **table de cycle de vie** (`F564235`) à sa place chronologique — la trace complète de chaque statut traversé par la facture ;
   - l'**en-tête de facture** (`F564231`) est mis à jour pour que le *statut courant* affiché dans la liste des factures corresponde au dernier événement reçu.
4. **Avance de l'horodatage repère** jusqu'à l'horodatage du dernier événement reçu. L'exécution suivante part de là.

La récupération ne fait qu'ajouter des lignes : elle ne modifie ni ne supprime jamais un événement déjà enregistré, et la relancer ne peut pas produire de doublon, l'horodatage repère n'avançant que dans un sens. Seuls les [contrôles](#integrity-checks) ci-dessous réécrivent, réordonnent ou retirent des lignes d'historique, sur les événements choisis.

:::info[Recherche ou facture par facture]
C'est le mode **Search** du paramètre **Lifecycle status mode** — une seule interrogation groupée sur une fenêtre de dates. Pour une plateforme sans API de recherche, le mode **Per invoice** lit à la place l'historique complet de chaque facture active (sans horodatage repère), dans les limites de ses champs *Poll statuses*, *Poll batch* et *Poll max days*. Les deux se règlent dans les [paramètres de facturation électronique](../configuration/system/einvoicing.md).
:::

---

## Statuts récupérés

Le cycle de vie couvre les codes **post-dépôt** définis par XP Z12-012 — `200` à `228`, ainsi que `500` / `501`. La liste complète figure dans la [Référence des statuts](../references/status-reference.mdx) ; l'ensemble effectivement récupéré correspond aux statuts marqués **Récupéré de la plateforme** dans le catalogue des statuts.

Sous-ensembles courants :

- **Tous les codes** *(défaut)* — toute la liste de référence. Adapté à tout déploiement qui demande une traçabilité complète.
- **Codes obligatoires uniquement** — récupération limitée aux codes obligatoires PPF (`200`, `201`, `213`, …). Réduit le volume sur les installations à très fort débit où les statuts intermédiaires ne sont pas exploités en aval.

Les codes `9906` / `9907` ne **font pas** partie de cette récupération — ce sont des statuts locaux de NomaUBL liés à la confirmation d'import asynchrone, traitée par l'[import plateforme](./import.md).

---

## Résultats

Chaque exécution écrit son journal — une ligne par événement appliqué, plus les événements de niveau pipeline, avec les colonnes habituelles `Severity / Module / Submodule / Message`. Une exécution de la planification de NomaUBL se lit dans **Synchronisation → Tâches planifiées** → *Récupération des statuts* → **Historique des exécutions** (une exécution s'ouvre sur ses lignes) ; une exécution de la tâche Nomaflow garde dans son historique le nombre de lignes de journal, d'erreurs et d'avertissements, ainsi que les derniers messages de NomaUBL.

Contenu typique d'une exécution réussie :

- une ligne `INFO` indiquant le nombre d'événements renvoyés par la PA ;
- une ligne `INFO` ou `SUCCESS` par événement appliqué — clé de facture et nouveau code de statut ;
- une ligne `INFO` finale donnant le nouvel horodatage repère.

Quand l'appel à la PA échoue pour une raison de transport (réseau, expiration, identifiants), l'exécution journalise une ligne `ERROR` et laisse l'horodatage repère inchangé — l'exécution suivante repart du même `since`.

---

## Contrôles d'intégrité \{#integrity-checks\}

Le menu **Intégrité** regroupe, à part des tâches de synchronisation, les contrôles qui confrontent le cycle de vie enregistré à la plateforme et à lui-même :

| Entrée | Ce qui est contrôlé |
|---|---|
| **Intégrité des statuts** | Les événements de statut de la plateforme sur une période, comparés à ceux de NomaUBL ; les manquants peuvent être enregistrés — [ci-dessous](#status-integrity). |
| **Ordre du cycle de vie** | Les événements dans le désordre ou en contradiction avec la facture ; ceux choisis peuvent être nettoyés — [ci-dessous](#lifecycle-order). |
| **UUID plateforme** | Les factures envoyées sans UUID plateforme, recherchées sur la plateforme — [ci-dessous](#platform-uuid). |
| **Contrôles d'intégrité** | Les contrôles SQL par rapport à un système source — voir [Rapports](../application/reports/overview.md). |

Les trois premiers sont des écrans du même type : la grille présente ce que le **dernier contrôle** a trouvé — relue à l'ouverture de l'écran, filtrable et exportable comme toute grille, chaque ligne ouvrant sa facture —, un contrôle se lance depuis la barre d'outils et ses chiffres s'affichent dans un message à la fin. Le contrôle s'exécute en arrière-plan dans NomaUBL : au-delà de trois minutes, l'écran cesse d'attendre et le signale — la liste se relit un peu plus tard. Chaque contrôle peut être relancé à tout moment sans risque. Pour exécuter chaque jour les contrôles d'intégrité et d'ordre sans opérateur, planifier un [contrôle du cycle de vie](./scheduled-jobs/lifecycle-checks.md).

### Intégrité des statuts \{#status-integrity\}

<svg viewBox="0 0 1320 440" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="400" rx="14" fill="url(#rst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Intégrité des statuts</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Compare les événements de statut de la plateforme avec ceux de NomaUBL sur une période ; les manquants peuvent ensuite être enregistrés.</text>
  <rect x="240" y="84" width="78" height="22" rx="5" fill="url(#rst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="279.0" y="98.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Contrôler…</text>
  <rect x="328" y="84" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="338" y="98.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="950" y="83" width="137" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="951" y="84" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="981.5" y="98.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="1013" y1="88" x2="1013" y2="102" stroke="#334155" strokeWidth="1"/>
  <text x="1050.0" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="116" width="840" height="26" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="133" fill="#93c5fd" fontSize="9" fontFamily="system-ui, sans-serif">Événements 1240 · Déjà enregistrés 1233 · Manquants 2 · À remplacer 1 · Remplacés 2 · Facture introuvable 1 · Code inconnu 1</text>
  <text x="240" y="166" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">3 cochées</text>
  <rect x="350" y="153" width="83" height="22" rx="5" fill="url(#rst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="391.5" y="167.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="178" width="840" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="276" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NUMÉRO DE FACTURE</text>
  <text x="408" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="478" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="524" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="594" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE PLATEFORME</text>
  <text x="706" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <text x="766" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="886" y="195.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <rect x="240" y="210" width="840" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="276" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="408" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10423</text>
  <text x="478" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">RECEIVED</text>
  <text x="706" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">202</text>
  <text x="766" y="226.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">05/11/2026 09:12</text>
  <rect x="886" y="215.0" width="56" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="914.0" y="226.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Manquant</text>
  <rect x="240" y="240" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="276" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00124</text>
  <text x="408" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10424</text>
  <text x="478" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">REFUSED</text>
  <text x="706" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">210</text>
  <text x="766" y="256.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">05/11/2026 10:40</text>
  <rect x="886" y="245.0" width="56" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="914.0" y="256.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Manquant</text>
  <rect x="240" y="270" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">☑</text>
  <text x="276" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00097</text>
  <text x="408" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10397</text>
  <text x="478" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">DEPOSITED</text>
  <text x="706" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">200</text>
  <text x="766" y="286.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">28/10/2026 17:03</text>
  <rect x="886" y="275.0" width="70" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="921.0" y="286.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À remplacer</text>
  <rect x="240" y="300" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="276" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00118</text>
  <text x="408" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10418</text>
  <text x="478" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ISSUED</text>
  <text x="706" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">201</text>
  <text x="766" y="316.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/11/2026 08:55</text>
  <rect x="886" y="305.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="914.0" y="316.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Remplacé</text>
  <rect x="240" y="330" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="346.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="276" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00131</text>
  <text x="408" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="478" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="524" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">APPROVED</text>
  <text x="706" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">205</text>
  <text x="766" y="346.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">06/11/2026 14:21</text>
  <rect x="886" y="335.0" width="108" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="940.0" y="346.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Facture introuvable</text>
  <rect x="240" y="360" width="840" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="376.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">☐</text>
  <text x="276" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">FA-2026-00140</text>
  <text x="408" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10440</text>
  <text x="478" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="524" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="594" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">processing</text>
  <text x="706" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="766" y="376.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">06/11/2026 15:02</text>
  <rect x="886" y="365.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="923.5" y="376.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Code inconnu</text>
  <text x="240" y="404" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Une ligne ouvre sa facture.</text>
  <rect x="20" y="78" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="93" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôler…</text>
  <text x="30" y="106" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">du · au · société · point d'accès</text>
  <line x1="200" y1="95.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cocher, puis Enregistrer</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec ou sans notifications</text>
  <line x1="200" y1="167.0" x2="350" y2="164" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grille du dernier contrôle</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtrable, exportable</text>
  <line x1="200" y1="277.0" x2="240" y2="270" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les chiffres du contrôle</text>
  <text x="1130" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par état</text>
  <line x1="1120" y1="129.0" x2="1080" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="215" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="230" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Manquant</text>
  <text x="1130" y="243" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sur la plateforme, pas dans NomaUBL</text>
  <line x1="1120" y1="232.0" x2="950" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À remplacer</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">déjà présent à une autre date</text>
  <line x1="1120" y1="307.0" x2="950" y2="282" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
  <rect x="1120" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Laissés en l'état</text>
  <text x="1130" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">remplacé · introuvable · inconnu</text>
  <line x1="1120" y1="387.0" x2="1028" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rst-arrow)"/>
</svg>

**Intégrité → Intégrité des statuts** compare **tous les événements de la plateforme sur une période** au cycle de vie déjà enregistré.

1. **Contrôler…** demande la période et son périmètre, attend NomaUBL puis affiche ses chiffres (*Événements*, *Déjà enregistrés*, *Manquants*, *À remplacer*, *Remplacés*…) :

   | Champ | Par défaut | Description |
   |---|---|---|
   | **Du** | une semaine avant | Début de la période. |
   | **Au** | aujourd'hui | Fin de la période. Elle parvient au connecteur par les variables `{{toDate}}` / `{{toDateRaw}}` (Esker `updatedBefore`) ; une date simple couvre la journée entière. |
   | **Société** | vide : toutes | Limitée à une société, l'exécution n'interroge que le connecteur de statuts de cette société et ne recherche que ses factures. |
   | **Point d'accès du cycle de vie** | vide : tous | N'interroge qu'un point d'accès (par exemple celui de l'autofacturation), choisi parmi les *Lifecycle endpoints* des paramètres de facturation électronique ; vide, tous sont interrogés, comme pour la récupération. |
   | **Remplacer le statut existant** | décoché | Un statut déjà présent dans l'historique à une autre date est listé **À remplacer** au lieu d'être ignoré. |

2. Les événements s'affichent : numéro de facture, DOC, DCT, société, code plateforme, statut, date (**Le**) et **État** en couleur.
3. Cocher les événements à enregistrer, puis **Enregistrer** — avec ou sans **Envoyer les notifications** (décoché par défaut : les [règles de notification](../management/notification-rules.md) ne se déclenchent pour les transitions enregistrées que si la case est cochée) —, après confirmation.

L'enregistrement ne demande pas de période : les jours portés par les événements cochés sont couverts. Chaque événement est enregistré via sa propre société — une société dotée de son propre connecteur de statuts est lue par ce connecteur ; les événements de plusieurs sociétés sont enregistrés une société après l'autre. Un événement *Manquant* est ajouté ; un événement *À remplacer* réécrit la ligne d'historique avec l'événement de la plateforme (motif, date, message), ainsi que l'en-tête de la facture s'il est le plus récent.

| État | Signification |
|---|---|
| **Manquant** | Présent sur la plateforme, absent de NomaUBL : peut être enregistré. |
| **À remplacer** | Déjà dans l'historique à une autre date (*Remplacer le statut existant* coché) : peut être réécrit. |
| **Enregistré** / **Statut remplacé** | Enregistré ou réécrit par la dernière exécution. |
| **Remplacé** | Un statut interne obsolète : la facture a déjà dépassé cette étape de la plateforme. |
| **Facture introuvable** | Aucune facture dans NomaUBL pour cet événement. |
| **Code inconnu** | Le code de la plateforme ne figure pas dans le catalogue des statuts. |

Les options **Point d'accès du cycle de vie** et **Remplacer le statut existant** sont propres au contrôle manuel : le contrôle du cycle de vie planifié interroge tous les points d'accès et ne remplace jamais rien. *Remplacer le statut existant* sert quand l'historique porte le bon statut avec de mauvais détails — un dépôt qui n'a jamais reçu son motif « non transmise », par exemple ; un événement strictement identique (même statut, même date) reste ignoré.

#### Enregistrement des événements manquants

Un événement récupéré s'insère à sa **position chronologique** — d'après son horodatage plateforme — et non en fin de liste, et le statut courant de la facture ne change que si l'événement récupéré est réellement le plus récent. Compléter un statut ancien ne peut donc pas ramener une facture à un état passé. La même insertion chronologique s'applique à la récupération régulière des statuts.

Les événements hors de la fenêtre demandée sont écartés et leur nombre est journalisé (un connecteur qui ne borne que la date de début renvoie tout jusqu'à maintenant), les événements reçus deux fois ne comptent qu'une fois, et chaque facture n'est recherchée qu'une seule fois. La liste des événements manquants n'est pas plafonnée ; seules les lignes informatives *facture introuvable* et *code inconnu* cessent d'être listées au-delà de deux mille, avec une ligne de journal qui le signale.

**Factures renvoyées.** Après un rejet et un renvoi, les statuts du nouveau cycle (déposée, reçue, transmise…) sont enregistrés comme les premiers : un code ne compte comme déjà enregistré que depuis le dernier événement d'envoi, de mise en attente ou de retraitement de la facture, tandis que le même événement plateforme — même code, même horodatage — reste reconnu d'un cycle à l'autre. La récupération régulière des statuts suit la même règle.

### Ordre du cycle de vie \{#lifecycle-order\}

**Intégrité → Ordre du cycle de vie** recherche dans la base les lignes d'historique dans le désordre ou en contradiction avec la facture. **Contrôler** lance la recherche et affiche ses chiffres ; chaque anomalie présente DOC, DCT, société, **Étape**, **Trouvé**, **Attendu** et son **État**. Cocher les anomalies, puis **Nettoyer** (*Nettoyer … événement(s) du cycle de vie de leurs factures ?*). Une ligne ouvre sa facture.

| État | Ce qui a été trouvé | Après **Nettoyer** |
|---|---|---|
| **Mal placé** | Une étape interne de la plateforme enregistrée après un statut standard du même cycle | **Retiré** |
| **Invalide** | Un code invalide — texte brut de la plateforme enregistré à cause d'une erreur de correspondance | **Retiré** |
| **Dans le désordre** | Des statuts standard enregistrés dans le mauvais ordre (par exemple `202` *Reçue* avant `200` *Déposée*, l'ordre numérique des codes standard faisant référence) | **Remis en ordre** — réordonnés, les statuts internes gardant leur place |
| **En-tête décalé** | Une facture dont le statut diffère du dernier état réel de son historique, affichée *actuel → attendu* | **Réaligné** |

Deux cas suivent leur propre règle :

- **Factures réémises.** Une facture renvoyée après une correction (*Corriger le destinataire*, fenêtre de modification, retraitement) porte plusieurs cycles PA. Chaque cycle — ouvert par un événement d'envoi, de mise en attente ou de retraitement — est ordonné séparément ; un événement appartient au cycle dans lequel tombe son horodatage, et une étape interne qui suit un marqueur de dépôt appartient au nouveau cycle : elle est à sa place.
- **En litige (`207`) et suspendue (`208`).** Ces statuts intermédiaires peuvent être suivis d'un code inférieur, comme `205` *Approuvée* ou `210` *Refusée* : ils gardent leur position chronologique dans leur cycle et ne comptent jamais comme une inversion.

Les historiques mal ordonnés par une règle antérieure sont détectés et remis en ordre à l'exécution suivante.

Le *dernier état réel* d'un historique ignore le marqueur de retraitement (`9912`) et le marqueur de courrier transmis (`9908`), dans n'importe quel ordre — un `200` `NON_TRANSMISE` déposé reste donc tel quel. La même règle s'applique à tous les réalignements d'en-tête : complément d'intégrité, récupération des statuts et suppression d'un événement d'historique. Le marqueur de courrier transmis compte comme un événement applicatif : il n'est jamais signalé comme mal placé. Un événement de génération placé juste sous un marqueur de retraitement — la trace laissée par un ancien retraitement — est ignoré comme le marqueur, de même qu'une ligne d'historique sans code. La recherche lit l'historique une seule fois, en un passage, et journalise sa progression toutes les 50 000 lignes, le résultat par paire *actuel → attendu* et une synthèse finale.

### UUID plateforme \{#platform-uuid\}

**Intégrité → UUID plateforme** liste les **factures envoyées dont l'UUID plateforme est vide ou contient le texte `null`** — au-delà de l'envoi, donc ni créées, ni validées, ni en échec, ni exclues, ni envoyées par courrier — et recherche chacune sur la plateforme par son **numéro de facture**, via le point d'accès `resolve-invoice` du connecteur (`resolve-invoice-selfbilled` pour une facture d'autofacturation quand le connecteur le définit, comme à l'envoi).

1. **Contrôler…** demande une **Société** (vide : toutes), puis affiche ses chiffres — *Factures sans UUID*, *UUID trouvés*, *Introuvables sur la plateforme*.
2. Chaque facture présente son numéro, DOC, DCT, société, **Type facture**, **Statut**, **UUID PA** (celui enregistré), **UUID trouvé** et son **État** — *Trouvé*, *Introuvable sur la plateforme* (avec le **Motif**), *Enregistré*, *Déjà renseigné* (un UUID a été enregistré entre-temps), *En échec*.
3. Cocher les factures trouvées, puis **Enregistrer les UUID**, après confirmation : seul un UUID vide ou `null` est écrit, jamais à la place d'un vrai. Le statut et l'historique ne changent pas.

Sans son UUID plateforme, une facture ne peut plus faire l'objet d'aucune action sur la plateforme ; le contrôle répare celles qu'une réponse de la plateforme a laissées vides. L'UUID d'une seule facture peut aussi être recherché, ou saisi, depuis l'écran [E-Documents](../application/edocuments.md).

---

## Accès

**Synchronisation → Récupération des statuts** et le menu **Intégrité** sont réservés au rôle *Administrateur de la facturation électronique*. Chaque appel est fait au nom de l'utilisateur connecté, et NomaUBL applique ses propres droits en plus : lancer la récupération et les contrôles, enregistrer, nettoyer et enregistrer les UUID demandent l'action **Lancer les traitements** (`integration-run`) dans le rôle NomaUBL de l'utilisateur.

---

## Conseils & bonnes pratiques

- **Planifier la récupération.** Donner un intervalle à la tâche *Récupération des statuts* dans **Synchronisation → Tâches planifiées** — toutes les 15 minutes à 1 heure en général —, ou planifier la tâche Nomaflow ; jamais les deux.
- **Distincte de l'import plateforme.** L'import traite la confirmation asynchrone qui suit le dépôt (`9906` → `10` / `9907`) ; la récupération traite les codes de cycle de vie émis ensuite par la PA. Chacune a son propre intervalle.
- **L'horodatage repère n'avance que dans un sens.** Relancer la récupération n'a aucun effet sur les événements déjà appliqués. Pour rejouer une fenêtre (par exemple après la restauration d'une ancienne sauvegarde de la base), indiquer une date antérieure dans **Last retrieved at** des paramètres de facturation électronique — l'exécution suivante rapatrie tous les événements depuis cette date. Pour une période seulement, **Intégrité des statuts** est plus léger : il ne déplace jamais l'horodatage repère.
- **Réduire les statuts récupérés en cas de volume.** Le catalogue livré couvre tous les codes de la réforme ; les installations à fort débit qui n'exploitent que les codes obligatoires PPF peuvent décocher **Récupéré de la plateforme** sur les autres.
- **Enregistrer après contrôle.** Dans *Intégrité des statuts*, n'enregistrer les événements *Manquants* qu'une fois la période contrôlée jugée correcte ; cocher *Envoyer les notifications* quand les règles de notification doivent se déclencher, et la laisser décochée pour un large rattrapage qui inonderait les destinataires de transitions passées.
- **Le cycle de vie est la trace d'audit.** La table de cycle de vie (`F564235`) contient l'historique complet ; l'en-tête de facture (`F564231`) ne porte que le statut le plus récent. Pour instruire un litige ou retrouver une mise à jour PA manquante, c'est dans le cycle de vie qu'il faut chercher.
