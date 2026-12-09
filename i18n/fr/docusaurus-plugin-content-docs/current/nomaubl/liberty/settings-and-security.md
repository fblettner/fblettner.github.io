---
title: Paramètres et sécurité dans Liberty
description: "NomaUBL dans Liberty — la page Paramètres (un accueil par domaine, chaque paramètre en formulaire selon les étapes de NomaUBL, listes d'entrées, vues de liste, listes de valeurs, catalogues de statuts, types de document, file d'impression, repères, dossiers surveillés, cibles de promotion, formulaires de saisie, licence, paramètres propres à une société) et Paramétrage → Utilisateurs et sécurité → Sécurité avec ses comptes (Pousser un utilisateur Liberty) et ses rôles (Copier, Créer les rôles standard)."
keywords: [NomaUBL, Liberty, paramètres, paramètres NomaUBL, vues de liste, listes de valeurs, catalogue des statuts, types de document, file d'impression BI Publisher, repères, dossiers surveillés, cibles de promotion, formulaires de saisie, licence, utilisateurs, comptes, rôles, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Paramètres et sécurité dans Liberty

**Paramétrage → Administration → Paramètres** présente tous les paramètres de NomaUBL, groupés comme dans la page [Paramètres](../configuration/settings-overview.md) de NomaUBL, et les modifie là où NomaUBL les conserve. **Paramétrage → Utilisateurs et sécurité → Sécurité** gère les comptes et les rôles de NomaUBL. Les pages de NomaUBL décrivent le rôle de chaque paramètre ; cette page décrit comment Liberty les présente et les modifie.

Chaque formulaire est construit à partir de la **référence des paramètres** de NomaUBL — la description que NomaUBL produit à partir de ses propres éditeurs. Un paramètre ajouté ou modifié par NomaUBL arrive donc avec sa version suivante, avec les libellés, les groupes et les conditions de l'éditeur de NomaUBL.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlset-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlset-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlset-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlset-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="344" rx="14" fill="url(#nlset-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les paramètres de NomaUBL, groupés comme dans NomaUBL.</text>
  <rect x="240" y="82" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="96.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Chercher un paramètre ou un champ…</text>
  <rect x="888" y="82" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="924.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <text x="240" y="122" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLATEFORME</text>
  <text x="315.0" y="122" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers et environnement</text>
  <text x="250.0" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dossiers, nom de l'environnement</text>
  <rect x="482.66666666666663" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Licence</text>
  <text x="492.66666666666663" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Clé de licence de cette instance</text>
  <rect x="725.3333333333333" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Base NomaUBL</text>
  <text x="735.3333333333333" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">connexion, tables, initialisation</text>
  <text x="240" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SÉCURITÉ</text>
  <text x="302.4" y="196" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240.0" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Authentification</text>
  <text x="250.0" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">connexion locale ou unique (SSO)</text>
  <rect x="482.66666666666663" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Connexion unique (OIDC)</text>
  <text x="492.66666666666663" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">fournisseur d'identité</text>
  <text x="240" y="270" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TÂCHES ET ENTRÉES</text>
  <text x="359.1" y="270" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Repères BI Publisher</text>
  <text x="250.0" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dernier travail par hôte</text>
  <rect x="482.66666666666663" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">File d'impression JD Edwards (BIP)</text>
  <text x="492.66666666666663" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">rapports, types de sortie</text>
  <rect x="725.3333333333333" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers surveillés</text>
  <text x="735.3333333333333" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dossiers parcourus, un passage</text>
  <text x="240" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">… Facturation électronique · E-reporting · Vues et affichage · Connecteurs · Données</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recherche</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un paramètre ou un de ses champs</text>
  <line x1="200" y1="99.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Domaines en tuiles</text>
  <text x="30" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'ordre de NomaUBL</text>
  <line x1="200" y1="149.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un paramètre choisi</text>
  <text x="30" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">occupe toute la page</text>
  <line x1="200" y1="229.0" x2="250" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connecteur, liste, formulaire…</text>
  <line x1="1000" y1="99.0" x2="960" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comptes et rôles</text>
  <text x="1010" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans Utilisateurs et sécurité</text>
  <line x1="1000" y1="229.0" x2="695.3333333333333" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="292" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="307" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers surveillés</text>
  <text x="1010" y="320" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cartes et quatre étapes</text>
  <line x1="1000" y1="309.0" x2="920" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
</svg>

---

## L'accueil \{#settings-home\}

La page s'ouvre sur un **accueil** : les domaines en tuiles, dans l'ordre de NomaUBL — *Plateforme*, *Sécurité*, *Facturation électronique*, *E-reporting*, *Tâches et entrées*, *Vues et affichage*, *Connecteurs API*, *Connecteurs SQL*, *Connecteurs FTP*, *Données de référence*, *Données propres* —, chacun présentant ses paramètres par nom avec leur contenu (un domaine long est replié au-delà de six, *+ n de plus*). La recherche placée au-dessus trouve un paramètre ou un champ qu'il contient. Les modèles de document ont leur propre page, l'[éditeur de documents](./setup-editors.md#document-editor) ; les comptes et les rôles se trouvent sous [Paramétrage → Utilisateurs et sécurité → Sécurité](#security).

Un paramètre choisi occupe toute la page. Une barre indique où il se trouve (*domaine › paramètre*), avec **← Paramètres** pour revenir à l'accueil, **Copier** et **Retirer** :

- **+ Nouveau** crée un connecteur API, un connecteur SQL, une liste propre ou un formulaire de saisie — ainsi que la connexion unique ou les contrôles d'intégrité tant que NomaUBL n'en a pas ;
- **Copier** et **Retirer** s'appliquent à ce que l'installation a créé elle-même ; les paramètres propres à NomaUBL ne se copient ni ne se retirent.

Un paramètre que Liberty ne modifie pas est présenté en lecture seule, groupé comme dans l'éditeur de NomaUBL, secrets masqués.

---

## Le formulaire d'un paramètre \{#setting-forms\}

Les onglets d'un paramètre sont présentés en **étapes**, chacune résumant son contenu. Chaque groupe de champs forme une section, listée à gauche pour y accéder directement ; chaque champ occupe sa propre ligne — libellé, aide et clé à gauche, contrôle à droite, dimensionné selon son contenu :

- un choix est une liste (options fixes, ou rôles, connecteurs et modèles PDF lus en direct) ; quelques choix courts et fixes (Y / N, trois modes) sont un switch ;
- un champ n'apparaît que dans la condition où l'éditeur de NomaUBL l'affiche ; un groupe indique combien de champs d'un autre mode il masque ;
- les variables acceptées par un champ s'insèrent à la position du curseur avec **Insérer…** ; le SQL d'une requête et le corps JSON d'un appel se modifient dans l'éditeur de code ;
- un **secret** est un champ mot de passe : laissé vide, il est conservé ; **Le vider** l'efface au prochain enregistrement ;
- un champ modifié depuis le dernier enregistrement est signalé, sa valeur par défaut rappelée en dessous ; **Enregistrer** n'écrit que ce qui a changé, **Annuler** abandonne les modifications.

Les clés que NomaUBL conserve sans les afficher dans son éditeur sont citées sur une ligne sous le formulaire.

### Étapes ajoutées par Liberty \{#extra-stages\}

| Paramètre | Étape | Rôle |
|---|---|---|
| **Base NomaUBL** | **Columns** | Les noms des colonnes par table, retrouvés par quelques lettres ; un nom n'est saisi que là où la base nomme la colonne autrement |
| | **List Views** | Les [vues de liste](#list-views) |
| | **Initialize** | **Initialiser la base** crée les tables manquantes, le premier administrateur et les rôles (après confirmation, journal affiché) |
| | Tables | **Vérifier le schéma** compare la base aux tables livrées par NomaUBL, sans rien modifier |
| Un **connecteur API** | **Test** | **Essayer la connexion**, puis exécuter un point d'accès avec des valeurs pour ses paramètres : statut, adresse appelée, valeurs lues, réponse |
| Un **connecteur SQL** | **Test** | Exécuter une requête : ses lignes |

Un test exécute le connecteur tel qu'enregistré : enregistrer ou annuler les modifications au préalable. Champ par champ : [Base NomaUBL](../configuration/database-connectors/nomaubl.md), [Connecteurs API](../configuration/api-connectors.md), [Connecteurs SQL](../configuration/sql-connectors.md).

### Paramètres propres à une société \{#company-settings\}

*Facturation électronique* et *E-reporting* s'ouvrent sur la portée par défaut (**Paramètres de** *Toutes les sociétés (par défaut)*) et proposent chaque société dotée de paramètres propres. **Paramètres propres à une société** les crée à partir de la portée par défaut, sans son compte ; pour cette société, ils remplacent entièrement la portée par défaut. **Retirer les paramètres de cette société** la ramène sur la portée par défaut.

---

## Listes d'entrées \{#lists-of-entries\}

Les contrôles d'intégrité, les points d'accès d'un connecteur et les requêtes d'un connecteur SQL se modifient sous forme de listes : une ligne par entrée (son nom, sa description), dépliée sur ses champs groupés comme dans l'éditeur de NomaUBL, chacun affiché selon la condition de NomaUBL (la cible d'un contrôle seulement quand il compare deux côtés, sa tolérance seulement pour un écart). Paramètres et correspondances de réponse sont de petits tableaux ; un contrôle d'intégrité s'ajoute à partir d'une des comparaisons connues de NomaUBL (**Ajouter depuis un point de départ…**). La liste est réécrite avec l'enregistrement du formulaire, un secret enregistré suivant son entrée.

Les autres listes sont des écrans du framework intégrés au paramètre — une grille, une fiche, un ajout, une modification ou une suppression à la fois :

| Paramètre | Ce que modifie l'écran |
|---|---|
| **Cibles de promotion** | Chaque instance : **Instance**, **Adresse**, **Compte**, mot de passe (jamais relu, vide pour le garder), **Vérifier son certificat** ; **Mot de passe enregistré** indique s'il en existe un. La page [Promotion](./setup-editors.md#promotion) promeut vers ces instances |
| **File d'impression JD Edwards (BIP)** | **Types de sortie par défaut** (un formulaire au-dessus de la liste) et les **rapports pris** : **Rapport (UBE)**, **Version** ou **Toutes les versions**, **Traité par** (le modèle de document), ses propres types de sortie |
| **Repères BI Publisher** | Une ligne par hôte JD Edwards : **Dernier numéro de travail**, **Terminé le** ; **Prendre les derniers travaux dans JD Edwards** les lit dans JD Edwards (après confirmation) |

Pages de NomaUBL : [Promotion](../management/promotion.md), [Récupération des factures](../configuration/system/fetch-invoices.md), [Rapports d'intégrité](../configuration/system/integrity-reports.md).

:::info[Spécifique à JDE]
La file d'impression et les repères BI Publisher ne concernent qu'une source JD Edwards : ils déterminent les tâches BI Publisher prises par NomaUBL et la tâche à partir de laquelle reprend le relevé de chaque hôte.
:::

---

## Vues, listes de valeurs et catalogues de statuts \{#views-and-lists\}

### Vues de liste \{#list-views\}

**Vues et affichage → Vues de liste** — les [vues de liste](../configuration/list-views.md) de NomaUBL — présente les listes de NomaUBL groupées comme dans NomaUBL, celles dotées d'une présentation propre étant signalées. La liste choisie affiche son étape **Tri et tailles** (tri, sens, lignes par page, nombre maximal de lignes lues) et ses **Colonnes** en grille — libellés anglais et français, type, format, alignement, largeur, masquée, filtre, retour à la ligne, liste de valeurs —, modifiées ligne par ligne ou toutes à la fois ; une colonne s'ajoute parmi celles que NomaUBL propose pour la liste, se déplace vers le haut ou le bas, se retire. **Reprendre la présentation de NomaUBL** rétablit la présentation standard. Le même écran forme l'étape *List Views* de la base NomaUBL.

### Listes de valeurs \{#value-lists\}

**Données de référence** et **Données propres** — les [listes de référence](../configuration/reference-lists.md) et les [listes personnalisées](../configuration/custom-lists.md) de NomaUBL — ouvrent une liste dans une grille : chaque code avec son **Libellé français** et son **Libellé anglais** (un type de facture aussi sa **Nature** et s'il est **Proposé**), ajouté, modifié ou supprimé dans la grille ou la fiche. Une liste propre se crée avec **Nouvelle liste propre**, se décrit avec **Changer la description** et se supprime avec **Supprimer cette liste**.

### Catalogues de statuts \{#status-catalogues\}

**Catalogue des statuts** et **Catalogue des statuts d'e-reporting** — les [statuts](../configuration/system/statuses.md) de NomaUBL — présentent une ligne par statut : **Code**, **Étiquette**, libellés français et anglais, code plateforme, **Récupéré de la plateforme**, et les **Groupes** sous forme d'étiquettes colorées cochées dans la fiche. L'étiquette ne change jamais : le code de NomaUBL désigne un statut par elle. *Facturation électronique → Statut* est présenté en trois groupes selon leur usage : le statut des factures envoyées, les événements du cycle de vie, le connecteur et son heure limite.

---

## Types de document et dossiers surveillés \{#document-types\}

**Facturation électronique → Types de document** — les [types de documents](../configuration/system/document-types.md) de NomaUBL — présente les sept codes de NomaUBL ; chacun se modifie dans sa fiche : **Description**, **Par défaut** (le type coché remplace l'ancien type par défaut), **Plateforme** (*Transmis*, *Non transmis*, *Forcé*, *En attente de revue*), **Mode**, **Schematron**, **Ghostscript**, **Garder l'UBL**, **Garder le PDF**, avec **Ce qu'il couvre** en lecture seule.

### Dossiers surveillés \{#watched-folders\}

**Tâches et entrées → Dossiers surveillés** — les [dossiers surveillés](../management/watched-folders.md) de NomaUBL — commence par **Conversions simultanées** (un champ au-dessus de la liste), puis présente les dossiers en cartes — le dossier, ses fichiers et son modèle, son mode en badge — et la fiche du dossier choisi en quatre étapes :

| Étape | Champs |
|---|---|
| **Dossier** | **Dossier** (un partage monté ou un dossier local), **Masque** |
| **Document** | **Modèle de document**, **Manifeste** (PDF JD Edwards seulement) |
| **Passage** | **Fichiers pris** (depuis le dernier passage, ou tous), **Recouvrement (heures)** et **Dernier passage** quand le passage prend les fichiers depuis le précédent, **Doit être monté** |
| **Lot** | **Mode**, **Plateforme**, **Remplacer l'existant** |

Chaque champ porte sa ligne d'aide. L'enregistrement passe par les contrôles de NomaUBL (un dossier et un modèle sur chaque dossier). **Parcourir maintenant** ouvre [Synchronisation → Documents à traiter](./sync-and-jobs.md#watched-folders) sur les dossiers surveillés, où un passage se restreint — *Jusqu'au* une date, *Un fichier*, *Remplacement* ou non — sans rien changer à ce qui est réglé ici.

---

## Formulaires de saisie et licence \{#entry-forms\}

**Vues et affichage → Formulaire** — les [formulaires de saisie](../configuration/entry-forms.md) de NomaUBL — modifie un formulaire de l'éditeur de factures : ses libellés anglais et français et, pour chaque section et chaque champ, **Affiché** / **Lecture seule** / **Masqué**, **Obligatoire** et une **Valeur par défaut** (choisie dans la liste de référence quand il y en a une). L'avertissement de NomaUBL apparaît quand le jeu de règles exige un champ que le formulaire ne permet pas de remplir. Une section ou un champ jamais cité par le formulaire le reste tant qu'il n'est pas affiché ; un enregistrement sans modification n'écrit rien. **+ Nouveau** crée un formulaire à partir de la définition complète de NomaUBL ; **Aperçu** ouvre l'éditeur de factures avec ce formulaire.

### Licence \{#licence\}

**Plateforme → Licence** indique ce qu'ouvre la clé enregistrée : client, offre, échéance et jours restants, comptes autorisés. La clé est celle de NomaUBL — voir [Licences](../../liberty/nomahub/licences.md) pour la récupérer depuis NomaLMS.

---

## Paramétrage → Utilisateurs et sécurité → Sécurité \{#security\}

**Paramétrage → Utilisateurs et sécurité → Sécurité** est une page à deux onglets, **Comptes** et **Rôles** — les [utilisateurs](../configuration/security/users.md) et les [rôles](../configuration/security/roles.md) de NomaUBL.

### Comptes \{#accounts\}

Les comptes de NomaUBL en grille : **Identifiant**, **Nom complet**, **E-mail**, **Rôle**, **Actif**. La ligne au-dessus de la grille compte les comptes actifs au regard de ce qu'autorise la licence (*n / m actifs (licence)*) et, avec la connexion unique, rappelle qu'un compte sans mot de passe se connecte par elle. Un compte se crée, se modifie ou se supprime dans sa fiche : **Mot de passe (vide le garde)** — jamais relu —, **Demander un nouveau mot de passe à la première connexion locale**.

**Pousser un utilisateur Liberty** donne immédiatement à un utilisateur Liberty son compte NomaUBL, dans l'environnement choisi, comme le ferait la synchronisation des utilisateurs : choisir l'**Utilisateur Liberty**, cocher **Dire seulement ce qui serait fait** pour voir d'abord la réponse — voir [Pousser un utilisateur Liberty](./setup.md#push-user).

### Rôles \{#roles\}

Un rôle s'ouvre à côté de la liste, en étapes qui résument chacune ce qu'il accorde :

| Étape | Contenu |
|---|---|
| **Accès** | **Rôle**, **À quoi sert le rôle**, **Fonctions** et **Pages (aucune cochée : toutes)** en cartes à cocher, groupées par menu avec ce que chacune donne (la description de NomaUBL), **Formulaires de saisie** et **Formulaire ouvert d'abord** |
| **Actions** | **Seulement les actions cochées**, puis les **Actions permises**, groupées par vue |
| **Sociétés** | **Sociétés (aucune : toutes)** |
| **Filtres de lignes** | Une liste propre : **Filtré sur** (une clé ou une colonne), **Valeurs (l'une suffit)** |
| **Membres** | Les comptes qui ont ce rôle |

Un enregistrement conserve les filtres de lignes. Un rôle se crée à partir de rien ou se supprime après confirmation.

- **Copier**, dans le menu de la ligne d'un rôle (et par son icône), demande le **Nom du nouveau rôle** et, au besoin, **À quoi il sert (vide : celui du rôle, marqué copie)**, puis crée le rôle dans NomaUBL avec les mêmes droits — pages, fonctionnalités, actions, sociétés, filtres de lignes, formulaires de saisie. Les pages et actions que le catalogue de NomaUBL ne connaît plus sont laissées de côté, et la réponse les cite ; un rôle dont toutes les pages ont été retirées n'est pas copié, puisque sans page il les atteindrait toutes.
- **Créer les rôles standard** crée les rôles `operator` et `developer` de NomaUBL quand l'environnement choisi ne les a pas, avec une simulation si besoin — voir [Les rôles standard](./setup.md#standard-roles).

Ces rôles sont ceux de NomaUBL et s'appliquent à ses comptes. Un utilisateur Liberty atteint les entrées de menu que ses rôles Liberty ouvrent ; ce qu'il y voit et y fait dépend de son rôle NomaUBL — voir [Chaque appel au nom de l'utilisateur connecté](./setup.md#acting-user).

---

## Accès

Paramètres et Sécurité sont réservés au rôle *Administrateur de la facturation électronique*. Chaque enregistrement est inscrit au journal de Liberty avec son auteur. Les appels d'un administrateur — et d'un super-utilisateur — sont faits au nom du compte de Liberty, que cite donc le journal de NomaUBL (voir [Les appels faits au nom du compte de Liberty](./setup.md#as-liberty)) ; il en va de même, pour tout utilisateur, des comptes et des rôles de *Sécurité*. *Pousser un utilisateur Liberty* et *Créer les rôles standard* agissent toujours au nom du compte de Liberty.

---

## Conseils & bonnes pratiques

- **Chercher plutôt que parcourir.** La recherche de l'accueil trouve un champ à l'intérieur d'un paramètre (`smtp`, `cutoff`), pas seulement le nom d'un paramètre.
- **Tester un connecteur enregistré.** Enregistrer, puis lancer l'étape *Test* : elle appelle le connecteur exactement comme le fera NomaUBL.
- **Vérifier le schéma après une mise à jour.** *Vérifier le schéma* compare la base aux tables livrées par NomaUBL, sans rien modifier.
- **Réserver les paramètres de société aux vraies différences.** Les paramètres propres à une société remplacent entièrement la portée par défaut : une modification ultérieure de celle-ci ne les atteint pas.
