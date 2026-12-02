---
title: NomaUBL dans Liberty
description: "L'application NomaUBL de Liberty : ce qu'elle est, ce que Liberty ajoute à NomaUBL (tableaux de bord, fenêtre de facture, rôles, boîte de notifications par utilisateur, tâches nomaflow, Explorateur de données à côté de JD Edwards), la version de NomaUBL requise et la correspondance entre chaque entrée du menu Liberty et la page NomaUBL qui documente la fonction."
keywords: [NomaUBL, Liberty, Liberty Next, facturation électronique, e-invoicing, application NomaUBL, menu, tableaux de bord, Explorateur de données, nomaflow, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# NomaUBL dans Liberty

**NomaUBL** existe aussi sous la forme d'une application **Liberty** : la même facturation électronique, ouverte depuis le sélecteur d'applications de Liberty (groupe *Facturation électronique*), à côté des autres applications de l'installation. Liberty dessine les écrans ; **NomaUBL conserve son API, ses données, son paramétrage et sa logique de traitement**. Chaque lecture de facture, chaque renvoi, chaque réglage enregistré passe par l'API de NomaUBL : validation, échanges avec la plateforme, numérotation et notifications se déroulent exactement comme sur ses propres écrans, quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP spécifique).

Cette section décrit **uniquement ce que Liberty ajoute ou fait autrement**. Pour les fonctions elles-mêmes, chaque page renvoie à la page NomaUBL qui les documente.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlo-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlo-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlo-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlo-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#nlo-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL dans Liberty</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Liberty dessine les écrans ; NomaUBL garde les données, le paramétrage et les traitements.</text>
  <rect x="240" y="84" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="103.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Au quotidien</text>
  <rect x="240" y="122" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="141.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Synchronisation</text>
  <rect x="240" y="160" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="179.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Traitement</text>
  <rect x="240" y="198" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="217.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="240" y="236" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="255.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rapports</text>
  <rect x="240" y="274" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="293.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Documentation</text>
  <rect x="240" y="312" width="170" height="30" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="331.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paramétrage</text>
  <rect x="480" y="140" width="190" height="52" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="575.0" y="163.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">connecteur nomaubl</text>
  <text x="575.0" y="178.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">son compte · nomme l'utilisateur</text>
  <rect x="480" y="262" width="190" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="575.0" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">pool nomaubl_db</text>
  <text x="575.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">lecture seule · Explorateur</text>
  <rect x="740" y="104" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="124.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · prod</text>
  <text x="850.0" y="139.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">API · paramétrage · traitements</text>
  <rect x="740" y="164" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="184.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · test</text>
  <text x="850.0" y="199.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">un pool serveur chacun</text>
  <rect x="740" y="262" width="220" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="285.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tables de NomaUBL</text>
  <text x="850.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ JD Edwards F0101 · F03B11 · F0411</text>
  <line x1="410" y1="175" x2="478" y2="166" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="99" x2="478" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="99" x2="478" y2="284" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="160" x2="738" y2="128" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="172" x2="738" y2="186" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="288" x2="738" y2="288" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="240" y1="344" x2="960" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="368" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty ajoute</text>
  <rect x="320" y="357" width="41" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="340.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">rôles</text>
  <rect x="367" y="357" width="117" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="425.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">boîte par utilisateur</text>
  <rect x="490" y="357" width="89" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="534.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">tâches nomaflow</text>
  <rect x="585" y="357" width="70" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="620.0" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Explorateur</text>
  <rect x="661" y="357" width="60" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="691.0" y="369.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">assistant</text>
  <rect x="727" y="357" width="117" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="785.5" y="369.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">choix d'environnement</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le menu de l'application</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sept groupes, comme NomaUBL</text>
  <line x1="200" y1="101.0" x2="240" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'ajoute Liberty</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">autour de NomaUBL</text>
  <line x1="200" y1="317.0" x2="240" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramétrage dans NomaUBL</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modifié depuis Liberty</text>
  <line x1="1000" y1="97.0" x2="962" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque appel</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par l'API de NomaUBL</text>
  <line x1="1000" y1="157.0" x2="672" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un environnement choisi</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par chaque utilisateur</text>
  <line x1="1000" y1="213.0" x2="962" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Explorateur de données</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lit les tables sur place</text>
  <line x1="1000" y1="297.0" x2="962" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
</svg>

---

## Ce qu'apporte Liberty \{#what-liberty-brings\}

### Performances

- **Des listes paginées par NomaUBL.** *E-Invoicing* et *E-Documents* lisent 500 lignes par page et demandent la suite à NomaUBL : toutes les factures restent accessibles, le total est affiché, le tri et les filtres sont appliqués par NomaUBL sur l'ensemble de ses données.
- **Des tableaux de bord alimentés par les chiffres de NomaUBL**, déjà agrégés de son côté ; le tableau de bord IT et la boîte de notifications se relisent d'eux-mêmes (toutes les 30 s et 60 s).
- **L'Explorateur de données lit les tables de NomaUBL sur place**, en lecture seule, sans passer par l'API — voir [Tableaux de bord et Explorateur de données](./dashboards.md#data-explorer).

### Présentation

- **Des tableaux de bord dessinés avec les graphiques de Liberty** : chaque chiffre comparé à la période précédente, chaque barre ou ligne ouvrant les factures qu'elle compte.
- **Une fenêtre de facture** qui parcourt les lignes de la liste (précédente / suivante, touches fléchées), affiche le PDF à côté de la facture et regroupe les actions par usage — voir [Factures et documents](./invoices.md).
- **Les statuts en couleur sur tous les écrans**, d'après les groupes de statuts de NomaUBL.
- **Des vues de lecture** pour les notifications, les échecs et les références : une liste regroupée par jour ou par famille, l'élément choisi lu à côté.

### Fonctions supplémentaires

- **Les rôles de Liberty** : lecteur, opérateur, administrateur et développeur, chacun donnant ses entrées de menu et ses actions — voir [Connecter Liberty à NomaUBL](./setup.md#roles).
- **Une application, plusieurs environnements** : chaque utilisateur choisit l'environnement NomaUBL (production, test…) dans le sélecteur d'application — voir [Plusieurs environnements](./setup.md#environments).
- **Une boîte de notifications propre à chaque utilisateur**, lue sous son propre compte NomaUBL — voir [Notifications](./notifications.md).
- **Des tâches nomaflow** qui lancent l'import plateforme, la récupération des statuts ou n'importe quelle tâche planifiée de NomaUBL selon les planifications de Liberty, avec leurs alertes — voir [Synchronisation et tâches](./sync-and-jobs.md#nomaflow-jobs).
- **Un Explorateur de données à côté de JD Edwards** : les factures de NomaUBL analysées avec le carnet d'adresses, les comptes clients et les comptes fournisseurs de JD Edwards.
- **L'assistant** de Liberty, qui prend la facture ouverte comme contexte.

---

## Version de NomaUBL requise \{#release\}

L'application est construite sur **NomaUBL 2026.12.01.1** : utiliser cette version ou une version ultérieure. Avec un NomaUBL plus ancien, les fonctions qui demandent une version plus récente l'indiquent à l'écran (par exemple l'éditeur de facture ou le résultat de l'éditeur XSL) ; les autres fonctionnent normalement. La version de NomaUBL de chaque environnement est affichée dans **NomaHub** — voir [Environnements NomaUBL](../../liberty/nomahub/nomaubl-environments.md).

---

## Correspondance du menu \{#menu-map\}

Le menu Liberty reprend les groupes de NomaUBL. Pour chaque entrée, le tableau donne la page NomaUBL qui documente la fonction et la page de cette section qui décrit les différences dans Liberty.

### Au quotidien \{#menu-daily\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Synthèse de la facturation** | [Synthèse](../application/billing-overview.md) | [Tableaux de bord](./dashboards.md#billing-overview) |
| **Exploitation** | [Exploitation](../application/dashboard.md) | [Tableaux de bord](./dashboards.md#operations) |
| **Statistiques** | [Statistiques](../application/statistics.md) | [Tableaux de bord](./dashboards.md#statistics) |
| **Explorateur de données** | [Explorateur](../application/explorer.md) | [Explorateur de données](./dashboards.md#data-explorer) |
| **E-Invoicing** | [E-Invoicing](../application/invoices.md), [Détail d'une facture](../application/invoice-detail.md), [Actions sur une facture](../application/invoice-actions.md) | [Factures et documents](./invoices.md) |
| **E-Documents** | [E-Documents](../application/edocuments.md) | [E-Documents](./invoices.md#e-documents) |
| **E-Annuaire** | [E-Directory](../application/edirectory.md) | [E-Annuaire](./diagnostics-and-reports.md#e-directory) |
| **Déclaration de TVA** | [Déclaration de TVA](../application/vat-declaration.md) | [Déclaration de TVA](./diagnostics-and-reports.md#vat-declaration) |
| **E-reporting** | [E-Reporting](../application/ereporting.md) | [E-reporting](./diagnostics-and-reports.md#e-reporting) |
| **Notifications** | [Notifications](../application/notifications.md) | [Boîte de notifications](./notifications.md#inbox) |

### Synchronisation \{#menu-sync\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Tâches planifiées** | [Tâches planifiées](../sync/scheduled-jobs/overview.md) | [Synchronisation et tâches](./sync-and-jobs.md#scheduled-jobs) |
| **Import plateforme** | [Import](../sync/import.md) | [Synchronisation et tâches](./sync-and-jobs.md#nomaflow-jobs) |
| **Récupération des statuts** | [Récupération des statuts](../sync/retrieve-statuses.md) | [Synchronisation et tâches](./sync-and-jobs.md#nomaflow-jobs) |
| **Intégrité des statuts**, **Ordre du cycle de vie** | [Contrôles du cycle de vie](../sync/scheduled-jobs/lifecycle-checks.md) | [Intégrité des statuts](./sync-and-jobs.md#status-integrity), [Ordre du cycle de vie](./sync-and-jobs.md#lifecycle-order) |
| **Documents à traiter** | [Récupération des entrées](../sync/fetch-input.md), [Dossiers surveillés](../management/watched-folders.md) | [Synchronisation et tâches](./sync-and-jobs.md#documents-to-process) |

### Traitement \{#menu-processing\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Traiter** | [Traiter un document](../processing/document.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |
| **Extraire et traiter** | [Extraire et traiter](../processing/extract-and-process.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |
| **Valider uniquement** | [Validation](../ubl-tools/validate.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |
| **Extraction → Archive**, **Serveur JDE**, **BI Publisher** | [Extraction de l'archive](../extract/extract-archive.md), [Extraction FTP](../extract/extract-ftp.md), [Extraction BIP](../extract/extract-bip.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |

### IT \{#menu-it\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Tableau de bord IT** | [Tableau de bord IT](../application/tech-dashboard.md) | [Tableaux de bord](./dashboards.md#it-dashboard) |
| **Diagnostic → Règles en échec**, **Événements d'intégration** | [Erreurs d'intégration](../application/diagnostics/integration-errors.md) | [Diagnostic](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostic → Échecs** | [Échecs](../application/diagnostics/failures.md) | [Diagnostic](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostic → Journal de traitement** | [Journal de traitement](../application/diagnostics/processing-log.md) | [Diagnostic](./diagnostics-and-reports.md#diagnostics) |
| **Journal du serveur** | [Journal du serveur](../application/diagnostics/server-log.md) | [Diagnostic](./diagnostics-and-reports.md#server-log) |
| **Règles de notification** | [Règles de notification](../management/notification-rules.md) | [Règles de notification](./notifications.md#rules) |

### Rapports et Documentation \{#menu-reports\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Rapports → Contrôles d'intégrité** | [Rapports](../application/reports/overview.md#integrite) | [Rapports](./diagnostics-and-reports.md#reports) |
| **Rapports → Rapport d'audit**, **Rapport d'implémentation**, **Rapport technique** | [Audit](../application/reports/audit-report.md), [Implémentation](../application/reports/implementation-report.md), [Technique](../application/reports/technical-report.md) | [Rapports](./diagnostics-and-reports.md#reports) |
| **Documentation → Versions** (Notes de version, Mises à jour) | [Notes de version](../release-notes.md), [Mise à jour](../installation/upgrade.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Facturation électronique** (Référence des statuts, Codes motifs, Référence UBL, Règles métier, Repères des règles de gestion, Jeux de règles, Schematrons) | [Référence des statuts](../references/status-reference.mdx), [Codes motifs](../references/reason-codes.mdx), [Référence UBL](../references/ubl-reference.mdx), [Règles métier](../references/business-rules.mdx), [Jeux de règles](../ubl-tools/rule-sets.md), [Schematrons](../references/schematrons.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Développeur** (Tables, Clés de configuration, Flux, API) | [Tables de la base](../references/database-tables.md), [Référence développeur](../references/developer.md), [Référence de l'API](/nomaubl/api-reference/) | [Documentation](./diagnostics-and-reports.md#documentation) |

### Paramétrage \{#menu-setup\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Éditeur de documents** | [Documents](../management/documents.md) | [Éditeurs de paramétrage](./setup-editors.md#document-editor) |
| **Éditeur XSL** | [Éditeur XSL](../ubl-tools/xsl-editor.md) | [Éditeurs de paramétrage](./setup-editors.md#xsl-editor) |
| **Valeurs UBL par défaut** | [Valeurs UBL par défaut](../ubl-tools/ubl-defaults/overview.md) | [Éditeurs de paramétrage](./setup-editors.md#ubl-defaults) |
| **PDF vers XML** | [PDF vers XML](../processing/pdf-to-xml.md) | [Éditeurs de paramétrage](./setup-editors.md#pdf-to-xml) |
| **Modèles PDF** | [Modèles PDF](../management/pdf-templates.md) | [Éditeurs de paramétrage](./setup-editors.md#pdf-templates) |
| **Actions** | [Liaisons d'actions](../management/actions.md) | [Éditeurs de paramétrage](./setup-editors.md#actions) |
| **Versions des fichiers** | [Versions des fichiers](../management/file-versions.md) | [Éditeurs de paramétrage](./setup-editors.md#file-versions) |
| **Promotion** | [Promotion](../management/promotion.md) | [Éditeurs de paramétrage](./setup-editors.md#promotion) |
| **Sécurité** | [Utilisateurs](../configuration/security/users.md), [Rôles](../configuration/security/roles.md) | [Paramètres et sécurité](./settings-and-security.md#security) |
| **Paramètres** | [Vue d'ensemble des paramètres](../configuration/settings-overview.md) | [Paramètres et sécurité](./settings-and-security.md#settings-home) |

---

## Accès

L'application apparaît dans le sélecteur dès que la licence Liberty couvre NomaUBL et que l'utilisateur possède l'un de ses rôles. Sa mise en place — le serveur, le compte avec lequel Liberty se connecte, les environnements — est décrite dans [Connecter Liberty à NomaUBL](./setup.md).

---

## Conseils & bonnes pratiques

- **Garder les écrans de NomaUBL pour ce qu'ils sont seuls à faire.** Liberty passe par l'API de NomaUBL : une fonction sans écran Liberty reste disponible dans NomaUBL.
- **Mettre NomaUBL à jour en premier.** Une fonction qui demande une version plus récente l'indique ; aligner tous les environnements sur la version attendue par l'application fait disparaître ces messages.
- **Mettre en place l'utilisateur représenté.** Sans lui, tous les utilisateurs lisent la boîte du compte de Liberty — voir [La boîte de chaque utilisateur](./setup.md#acting-user).
