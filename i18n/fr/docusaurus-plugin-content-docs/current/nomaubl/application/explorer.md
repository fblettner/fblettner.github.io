---
title: Explorateur de données
description: "L'Explorateur de données de NomaUBL — analyser les factures sans SQL dans le modèle Facturation électronique (NomaUBL et JD Edwards) : les factures de NomaUBL avec leurs documents, leur cycle de vie, leurs contrôles de validation, leurs lignes, leur TVA et leurs notifications, à côté du carnet d'adresses, des créances clients et des dettes fournisseurs de JD Edwards ; huit analyses livrées et le tableau de bord Vue d'ensemble de la facturation électronique ; tableau croisé, graphiques, exports, analyses enregistrées et partagées ; les tâches de copie quand les bases sont séparées ; une autre application source ajoutée par un connecteur."
keywords: [NomaUBL, explorateur de données, explorateur, analyse, libre-service, tableau croisé, tableau de bord, graphique, créances clients, dettes fournisseurs, carnet d'adresses, F0101, F03B11, F0411, déposées mais non payées, TVA par taux, rejets par motif, analyse enregistrée, export Excel, export PDF, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Explorateur de données

L'**Explorateur de données** analyse les factures sans écrire de SQL. Son modèle, **Facturation électronique (NomaUBL et JD Edwards)**, lit les tables de NomaUBL **sur place** — en lecture seule — et place à côté les données de l'application source : les factures déposées sur la plateforme mais toujours ouvertes en comptabilité client, les rejets par catégorie de client, les jours entre émission et dépôt, la TVA par taux et par mois. Les champs se déposent sur **Lignes**, **Mesures** et **Filtres** ; le résultat s'affiche en tableau, en tableau croisé, en graphique ou en lignes de détail ; les analyses s'enregistrent, se partagent et se regroupent en tableaux de bord.

Accès : **Au quotidien → Explorateur de données**. L'Explorateur lui-même — étagères, vues, champs calculés, enregistrement et tableaux de bord — est décrit dans les pages [Explorateur de données](../../liberty/framework/explorer/overview.md) de Liberty Next ; cette page décrit le modèle NomaUBL et ce qui l'accompagne.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 376" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nexp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nexp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nexp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nexp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="342" rx="14" fill="url(#nexp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Explorateur de données</text>
  <rect x="620" y="32" width="340" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="46.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Facturation électronique (NomaUBL et JD Edwards) ▾</text>
  <rect x="240" y="66" width="208" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="67" width="82" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="282.0" y="80.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Analyses (8)</text>
  <line x1="324" y1="71" x2="324" y2="83" stroke="#334155" strokeWidth="1"/>
  <text x="386.0" y="80.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableaux de bord (1)</text>
  <rect x="456" y="66" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="492.0" y="80.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher</text>
  <rect x="536" y="66" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="546" y="80.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Déposées mais non payées ▾</text>
  <rect x="880" y="66" width="80" height="22" rx="5" fill="url(#nexp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="920.0" y="80.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Définition</text>
  <rect x="240" y="100" width="210" height="250" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="108" width="194" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="121.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Rechercher un champ…</text>
  <text x="250" y="146" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Factures</text>
  <text x="250" y="166" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Documents (archive)</text>
  <text x="250" y="186" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Évènements du cycle de vie</text>
  <text x="250" y="206" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Contrôles de validation</text>
  <text x="250" y="226" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Lignes de facture</text>
  <text x="250" y="246" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Ventilation de la TVA</text>
  <text x="250" y="266" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Notifications</text>
  <text x="250" y="286" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Tiers (JD Edwards)</text>
  <text x="250" y="306" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Créances clients (JD Edwards)</text>
  <text x="250" y="326" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">▸ Dettes fournisseurs (JD Edwards)</text>
  <rect x="460" y="100" width="500" height="28" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="118" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES</text>
  <rect x="550" y="105" width="70" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="585.0" y="117.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tiers · nom</text>
  <rect x="460" y="134" width="500" height="28" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="152" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESURES</text>
  <rect x="550" y="139" width="84" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="592.0" y="151.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Montant ouvert</text>
  <rect x="640" y="139" width="56" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="668.0" y="151.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Factures</text>
  <rect x="460" y="168" width="500" height="28" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="186" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILTRES</text>
  <rect x="550" y="173" width="75" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="587.5" y="185.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Statut = 200</text>
  <rect x="631" y="173" width="127" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="694.5" y="185.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouverte dans JD Edwards</text>
  <rect x="460" y="210" width="500" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="225.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIERS</text>
  <text x="670" y="225.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MONTANT OUVERT</text>
  <text x="820" y="225.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES</text>
  <rect x="460" y="238" width="500" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="253.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="670" y="253.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">48 210 €</text>
  <text x="820" y="253.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">12</text>
  <rect x="460" y="266" width="500" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="281.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="670" y="281.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">17 940 €</text>
  <text x="820" y="281.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">5</text>
  <rect x="460" y="294" width="500" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="470" y="309.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="670" y="309.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">6 120 €</text>
  <text x="820" y="309.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="896" y="328" width="64" height="20" rx="5" fill="url(#nexp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.0" y="341.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécuter</text>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le modèle NomaUBL</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">8 analyses, 1 tableau de bord</text>
  <line x1="200" y1="51.0" x2="620" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les entités</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la facture au centre</text>
  <line x1="200" y1="157.0" x2="250" y2="146" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Données JD Edwards</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tiers, clients, fournisseurs</text>
  <line x1="200" y1="307.0" x2="250" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Définition</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affiche ou masque les étagères</text>
  <line x1="1000" y1="77.0" x2="960" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étagères</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lignes, mesures, filtres</text>
  <line x1="1000" y1="167.0" x2="960" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le résultat</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tableau, croisé, graphique</text>
  <line x1="1000" y1="287.0" x2="960" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nexp-arrow)"/>
</svg>

---

## Le modèle \{#model\}

Le modèle **Facturation électronique (NomaUBL et JD Edwards)** place la facture au centre : toutes les autres entités s'y rattachent.

| Entité | Contenu |
|---|---|
| **Factures** | Une ligne par facture (F564231) : statut, sens, dates, tiers, montants (HT, TTC, TVA). Les autres entités s'y rattachent. |
| **Documents (archive)** | La source archivée de chaque facture (F564230) : fichier, activité, routage, indicateur d'envoi, transaction plateforme. |
| **Évènements du cycle de vie** | Chaque statut par lequel une facture est passée (F564235), avec le motif et l'action attendue. |
| **Contrôles de validation** | Les constats de validation et d'intégration par facture (F564236) : niveau, source, règle, message. |
| **Lignes de facture** | Les lignes de chaque facture (F564233), quand NomaUBL les conserve : quantité, prix unitaire, montant de ligne, remise. |
| **Ventilation de la TVA** | Les sous-totaux de TVA de chaque facture (F564234) : catégorie, taux, base et montant de TVA. |
| **Notifications** | Ce que les [règles de notification](../management/notification-rules.md) de NomaUBL ont enregistré par facture et par destinataire (F564253). |
| **Tiers (JD Edwards)** | Le client ou le fournisseur de la facture dans le carnet d'adresses de JD Edwards (F0101) : nom, type de recherche, codes catégorie. |
| **Créances clients (JD Edwards)** | La facture émise dans le grand livre clients de JD Edwards (F03B11), ses échéances cumulées : brut, ouvert, échu, payée ou non. |
| **Dettes fournisseurs (JD Edwards)** | La pièce fournisseur de la facture reçue dans le grand livre fournisseurs de JD Edwards (F0411), ses échéances cumulées : brut, ouvert, échu, payée ou non. |

Chaque colonne porte son libellé dans la langue du lecteur ; un champ codé affiche son code, son libellé ou les deux.

---

## Analyses et tableau de bord livrés \{#delivered\}

| Analyse | Contenu |
|---|---|
| **Factures du mois** | Le nombre de factures émises ou reçues ce mois-ci, et leurs montants. |
| **Factures par statut et par mois** | Les factures par mois d'émission, selon leur statut actuel. |
| **Déposées mais non payées** | Les factures émises déposées sur la plateforme dont la créance JD Edwards est encore ouverte, par client. |
| **Statut de facturation électronique et paiement** | Les factures émises selon leur statut plateforme, croisé avec leur état de paiement dans JD Edwards. |
| **Rejets par motif et catégorie de client** | Les refus et rejets (statuts 210 et 213) par motif, croisés avec le code catégorie 01 du tiers dans JD Edwards. |
| **TVA par taux et par mois** | Les bases et montants de TVA des factures émises, par mois et par taux. |
| **Jours entre émission et dépôt** | Le nombre moyen et maximal de jours entre la date d'une facture et son dépôt sur la plateforme (statut 200), par mois. |
| **Contrôles par règle** | Les constats de validation et d'intégration des 30 derniers jours, par règle et par gravité. |

Le tableau de bord **Vue d'ensemble de la facturation électronique** les rassemble : les factures du mois, les statuts par mois, ce qui est déposé mais non payé, le statut plateforme face au paiement, les rejets, la TVA, les délais et les constats.

Une analyse s'ouvre depuis **Analyses** ou *Analyses enregistrées…*, le tableau de bord depuis **Tableaux de bord** ; **Rechercher** en retrouve un par son nom ou un mot de sa description. Une analyse livrée est un point de départ : modifiée puis enregistrée avec **Enregistrer sous**, la copie devient celle de l'utilisateur — voir [Analyses enregistrées et tableaux de bord](../../liberty/framework/explorer/saved-and-dashboards.md).

---

## Construire une analyse \{#analysis\}

| Étape | Action |
|---|---|
| **Lignes** | Cliquer ou déposer un champ pour grouper dessus — le client, le mois, le statut, la société. |
| **Mesures** | Cliquer ou déposer une mesure — un montant, une quantité ; **+** compte les lignes. |
| **Filtres** | L'entonnoir d'un champ, ou un champ déposé sur l'étagère : un statut, une société, une créance ouverte. |
| **Période** | La date sur laquelle porte la période, et la période. |
| **Vue** | Tableau, tableau croisé, barres, courbes, secteurs, indicateur ou lignes de détail ; **Top** limite le nombre de groupes affichés ; **Exécuter** lit le résultat. |

Le résultat s'exporte en Excel ou en PDF, et les analyses enregistrées se regroupent en tableaux de bord — voir [Construire une analyse](../../liberty/framework/explorer/analysis.md) et [Champs calculés](../../liberty/framework/explorer/calculated-fields.md).

---

## Sa base \{#database\}

Le modèle lit les tables de NomaUBL par le pool `nomaubl_db`, pointé sur la base où NomaUBL les conserve — le plus souvent celle de JD Edwards ; son schéma `JDE` désigne l'emplacement du carnet d'adresses, des créances clients et des dettes fournisseurs de JD Edwards (sans précision, le même schéma que NomaUBL). La configuration du pool fait partie de l'[installation de l'application NomaUBL](../installation/overview.md).

:::info[Spécifique à JDE]
Quand la base de NomaUBL ne peut pas atteindre celle de JD Edwards (ni base commune, ni lien de base de données), la tâche **Copier les tables JD Edwards pour l'Explorateur** recopie les colonnes lues par l'Explorateur depuis le pool `jdedwards` dans le schéma `JDE` de `nomaubl_db`. Avant de la lancer :

- associer `JDE`, sur le pool, à un schéma dédié dans la base de NomaUBL — jamais au schéma des données de JD Edwards ; la tâche s'arrête tant que l'association manque ;
- donner au compte du pool, sur ce seul schéma, les droits de créer des tables, d'insérer, de supprimer et de lire.

Lancer la tâche une première fois, puis activer sa planification *Every night* (02:00, désactivée à la livraison). Le carnet d'adresses est relu en entier ; les créances et les dettes, seulement pour les lignes modifiées depuis la dernière exécution. **Copier les tables JD Edwards pour l'Explorateur (en entier)** les relit en entier le dimanche (03:00, désactivée à la livraison).
:::

---

## Une autre application source \{#other-source\}

Le modèle est livré pour JD Edwards. Avec une autre application source — SAP, NetSuite, un ERP personnalisé —, ses tables s'ajoutent au modèle par un connecteur, dans l'[éditeur de modèle](../../liberty/framework/explorer/model.md) de Liberty Next, et se relient aux factures de la même façon : la créance ou la dette de chaque facture, le client ou le fournisseur.

---

## Interrogé en langage naturel \{#assistant\}

Sur la page de l'Explorateur de données, l'[assistant](./ai-capabilities.md) connaît le modèle et l'analyse en cours : *Enregistre ceci comme analyse* ou *Fais-en un tableau de bord* se comprennent sans autre précision. Il interroge le modèle avec les droits de l'utilisateur ; les mêmes outils répondent à Claude par [MCP](./claude-mcp.md).

---

## Accès

Le modèle est attribué aux rôles prédéfinis *Lecteur de la facturation électronique*, *Opérateur de la facturation électronique* et *Administrateur de la facturation électronique*, ainsi qu'à *Lecteur – toutes applications* — voir [Rôles](../configuration/security/roles.md). Qui peut enregistrer une analyse partagée ou un tableau de bord est décrit dans [Qui voit quoi](../../liberty/framework/explorer/overview.md#access).

---

## Conseils & bonnes pratiques

- **Réserver l'Explorateur de données aux questions qui croisent NomaUBL et JD Edwards**, comme les factures acceptées mais impayées ; les [tableaux de bord](./billing-overview.md) suffisent pour les chiffres du quotidien.
- **Partir d'une analyse livrée.** *Déposées mais non payées* ou *Rejets par motif et catégorie de client* relient déjà les bonnes entités.
- **Planifier les tâches de copie avant d'ouvrir l'Explorateur aux utilisateurs** quand les bases sont séparées : sans elles, les entités JD Edwards restent vides.
