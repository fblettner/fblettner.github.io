---
title: Installer l'application
sidebar_label: Application
description: "Installer l'application NomaUBL dans Liberty Next et la relier au serveur NomaUBL : le pool serveur et le compte avec lequel l'application se connecte, chaque appel fait au nom de l'utilisateur connecté, plusieurs environnements NomaUBL attachés depuis NomaHub, le pool de l'Explorateur de données et des tables de facturation, la version de NomaUBL requise — quel que soit le système source (JD Edwards, SAP, NetSuite, ERP spécifique)."
keywords: [NomaUBL, installation, application, Liberty Next, pool serveur, connecteur, utilisateur représenté, X-Acting-User, Acting user secret, environnements, NomaHub, Explorateur de données, nomaubl_db, tables de facturation, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Installer l'application

Les écrans de NomaUBL — le menu, les tableaux de bord, les factures, les éditeurs de paramétrage — sont ceux de l'**application NomaUBL**, installée dans **Liberty Next** à côté des autres applications de l'installation. L'application appelle le serveur NomaUBL par son API HTTP, avec un compte qui lui est propre, et fait chaque appel **au nom de l'utilisateur connecté** : NomaUBL conserve son API, ses données, son paramétrage et ses traitements, quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP spécifique).

Cette page s'adresse à l'administrateur qui installe l'application et la relie au serveur : où se renseignent l'adresse du serveur et le compte de l'application, comment chaque appel porte les droits de l'utilisateur, comment plusieurs environnements NomaUBL sont proposés, comment l'Explorateur de données atteint les tables de NomaUBL et où la facturation conserve les siennes. Le serveur est installé au préalable — voir [Installation et arborescence](./install-and-layout.md) ; les comptes et les rôles des utilisateurs sont traités dans [Utilisateurs](../configuration/security/users.md) et [Rôles](../configuration/security/roles.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 420" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nia-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nia-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nia-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nia-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="380" rx="14" fill="url(#nia-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">D'un utilisateur à un environnement NomaUBL</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Un connecteur, un pool serveur par environnement, un compte pour Liberty Next dans chaque NomaUBL.</text>
  <rect x="240" y="96" width="160" height="70" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="320.0" y="128.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="320.0" y="143.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Comptes sur les applications</text>
  <rect x="240" y="200" width="160" height="46" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="320.0" y="220.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Choix de l'environnement</text>
  <text x="320.0" y="235.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">prod · test</text>
  <rect x="425" y="90" width="170" height="230" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="437" y="110" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CONNECTEUR NOMAUBL</text>
  <text x="437" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MÉTHODE</text>
  <rect x="437" y="142" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="156.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">OAuth2 / JWT</text>
  <text x="437" y="180" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CHEMIN DU POINT D'ACCÈS</text>
  <rect x="437" y="186" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="200.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">/api/auth/login</text>
  <text x="437" y="224" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UTILISATEUR REPRÉSENTÉ</text>
  <rect x="437" y="230" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="244.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">X-Acting-User</text>
  <text x="437" y="268" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONNEMENTS</text>
  <rect x="437" y="274" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="447" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">un serveur chacun</text>
  <rect x="620" y="90" width="170" height="230" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="632" y="110" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">POOL NOMAUBL</text>
  <text x="632" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">URL</text>
  <rect x="632" y="142" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="156.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">https://srv-a/prod/</text>
  <text x="632" y="180" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPTE</text>
  <rect x="632" y="186" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="200.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">liberty</text>
  <text x="632" y="224" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOT DE PASSE</text>
  <rect x="632" y="230" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="244.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">••••••••</text>
  <text x="632" y="268" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLÉ DE SIGNATURE</text>
  <rect x="632" y="274" width="146" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">••••••••</text>
  <rect x="815" y="96" width="145" height="70" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="128.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL prod</text>
  <text x="887.5" y="143.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">compte de Liberty Next</text>
  <rect x="815" y="182" width="145" height="60" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="209.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Global ›</text>
  <text x="887.5" y="224.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Acting user secret</text>
  <rect x="815" y="258" width="145" height="60" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Son rôle</text>
  <text x="887.5" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Agir pour un utilisateur</text>
  <line x1="400" y1="130" x2="423" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="595" y1="160" x2="618" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="790" y1="130" x2="813" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="790" y1="280" x2="813" y2="212" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nia-flow)"/>
  <line x1="320" y1="200" x2="320" y2="168" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nia-flow)"/>
  <line x1="240" y1="340" x2="960" y2="340" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="362" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaHub → NomaUBL → Attacher à NomaUBL écrit le pool et le lie au connecteur.</text>
  <text x="240" y="380" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Même secret des deux côtés : clé de signature du pool = Acting user secret de NomaUBL.</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Son compte NomaUBL</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">créé par la synchronisation</text>
  <line x1="200" y1="113.0" x2="240" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque utilisateur choisit</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">prod ou test</text>
  <line x1="200" y1="227.0" x2="240" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Connecteur</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connexion, points d'accès</text>
  <line x1="200" y1="347.0" x2="437" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pool serveur</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">adresse et secrets</text>
  <line x1="1000" y1="51.0" x2="740" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Secret partagé</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque appel en son nom</text>
  <line x1="1000" y1="213.0" x2="962" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte de Liberty Next</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">agit pour chaque utilisateur</text>
  <line x1="1000" y1="307.0" x2="962" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nia-arrow)"/>
</svg>

---

## L'installer \{#install\}

L'application fait partie de la livraison de Liberty Next. Sa carte, **NomaUBL**, dans **Liberty → Vue d'ensemble**, ouvre sa page : ce qu'elle apporte, ce qu'elle demande — un serveur NomaUBL avec un compte pour l'application et, en option, un accès en lecture à la base de NomaUBL pour l'Explorateur de données —, et **Installer**. L'installation ajoute ses connecteurs, ses écrans, son menu, ses tâches et ses rôles prédéfinis, puis lance sa tâche de mise en place, *Créer les tables de nomaubl* — voir [Ajouter ou retirer une application](../../liberty/framework/studio.md#add-remove). Seul un super-utilisateur peut l'installer.

L'application apparaît dans le sélecteur d'applications, groupe *Facturation électronique*, dès que la licence Liberty Next couvre NomaUBL et que l'utilisateur possède l'un de ses rôles.

Ensuite, dans cet ordre :

1. faire pointer le pool `nomaubl` sur le serveur, avec le compte de l'application — [ci-dessous](#server) ;
2. renseigner le secret partagé, pour que chaque appel soit fait au nom de l'utilisateur connecté — [ci-dessous](#acting-user) ;
3. donner aux utilisateurs leurs comptes et leurs rôles NomaUBL — [Utilisateurs](../configuration/security/users.md), [Rôles](../configuration/security/roles.md) ;
4. pour l'Explorateur de données et la facturation vers l'ERP, faire pointer le pool `nomaubl_db` sur la base de NomaUBL — [ci-dessous](#explorer-database).

---

## Version de NomaUBL requise \{#release\}

Utiliser la version de NomaUBL livrée avec l'application, ou une version ultérieure : les fonctions les plus récentes — dont les champs d'extension de l'éditeur de facture — demandent **NomaUBL 2026.12.16.1**. Avec un NomaUBL plus ancien, une fonction qui demande une version plus récente l'indique à l'écran ou n'est pas proposée, et le reste fonctionne normalement. La version de chaque environnement est affichée dans **NomaHub** — voir [Environnements NomaUBL](../../liberty/nomahub/nomaubl-environments.md).

Mettre à jour NomaUBL d'abord, l'application ensuite — voir [Mise à niveau](./upgrade.md#application).

---

## Le serveur et le compte de l'application \{#server\}

Chaque environnement NomaUBL est un pool de type **Serveur HTTP (une API)**, sous **Liberty Next → Administrer → Pools** — voir [Un serveur HTTP](../../liberty/framework/connectors.md#pool-http). Le pool livré s'appelle `nomaubl`.

| Champ | Valeur à saisir |
|---|---|
| **URL** | L'adresse de NomaUBL. Derrière le [hub](./hub.md) de NomaUBL, l'adresse de l'environnement : `https://srv-a/<environnement>/`. |
| **Compte** | Le compte NomaUBL avec lequel l'application se connecte — un utilisateur local de NomaUBL créé pour elle. |
| **Mot de passe** | Le mot de passe de ce compte, chiffré à l'enregistrement. |
| **Clé de signature** | Le secret partagé avec NomaUBL pour que chaque appel soit fait au nom de l'utilisateur connecté — voir [Chaque appel au nom de l'utilisateur connecté](#acting-user). |
| **Vérifier le certificat du serveur** | Activé, sauf si le certificat de NomaUBL ne peut pas être vérifié depuis le serveur Liberty Next. |

Le connecteur se connecte sur la route de connexion de NomaUBL (*OAuth2 / JWT*, chemin `/api/auth/login`), garde la session sept heures et se reconnecte quand NomaUBL la refuse : rien à régler à ce niveau. Ses réglages se trouvent sous **Liberty Next → Données → Connecteurs → nomaubl** — voir [Le serveur d'un connecteur API](../../liberty/framework/connectors.md#api-server).

### Le rôle du compte de l'application dans NomaUBL \{#nomaubl-role\}

Le compte se connecte, puis désigne l'utilisateur pour qui chaque appel est fait : NomaUBL applique les droits de cet utilisateur, pas ceux du compte. Le compte lui-même a besoin de quatre choses, que son rôle dans les [Rôles](../configuration/security/roles.md) de NomaUBL doit accorder :

- **Agir pour un utilisateur** — la fonctionnalité qui lui permet de désigner l'utilisateur connecté ;
- **Accès aux paramètres** — la [synchronisation des utilisateurs](../configuration/security/users.md) crée par ce compte les comptes et les rôles de NomaUBL ;
- **toutes les actions** (aucune liste d'actions) — une tâche planifiée agit avec le compte de l'application : import plateforme, récupération des statuts, tâches propres à NomaUBL ;
- **l'administration de NomaUBL** — les appels des administrateurs et des super-utilisateurs, ainsi que la gestion des utilisateurs et des rôles de NomaUBL, de sa base et de ses mises à jour, sont faits au nom du compte de l'application — voir [Les appels faits au nom du compte de l'application](#as-liberty).

Une copie du rôle `admin` de NomaUBL, avec *Agir pour un utilisateur* coché, réunit ces quatre points.

:::info[Auteur des actions]
Un appel fait pour un utilisateur est le sien dans NomaUBL : son rôle en décide, et le journal de NomaUBL cite à la fois son nom et le compte de l'application par lequel il est passé. Quand une action porte un texte — motif d'un statut, note —, l'application y ajoute en plus le nom de l'utilisateur qui l'a faite : `[JSMITH via Liberty]`.
:::

---

## Chaque appel au nom de l'utilisateur connecté \{#acting-user\}

L'application transmet à NomaUBL l'utilisateur connecté **sur chaque appel**, dans un jeton de courte durée signé avec un secret commun aux deux côtés. NomaUBL travaille alors comme cet utilisateur : ses sociétés, ses filtres de lignes, ses pages et ses actions s'appliquent, et il lit sa propre boîte de notifications. Trois réglages :

1. **Dans NomaUBL** — **Paramétrage → Administration → Paramètres**, *Authentification* : **Acting user secret** (voir [Global](../configuration/system/global.md)) ; et, sur le rôle du compte de l'application, le droit **Agir pour un utilisateur** (voir [ci-dessus](#nomaubl-role)).
2. **Sur le pool** — le même secret dans **Clé de signature**. La section *Utilisateur représenté* du connecteur indique déjà l'en-tête de NomaUBL, `X-Acting-User`.
3. **Pour chaque utilisateur** — sous **Liberty Next → Administrer → Accès → Utilisateurs**, *Comptes sur les applications* : son nom d'utilisateur NomaUBL, s'il diffère de son nom dans Liberty Next (vide : le même nom). Voir [Utilisateurs](../../liberty/framework/build/secure/users.md).

Chaque utilisateur doit alors disposer d'un **compte actif dans NomaUBL**, sans quoi NomaUBL refuse ses appels — sauf ceux dont les appels passent par le compte de l'application ([ci-dessous](#as-liberty)) : la tâche *Utilisateurs Liberty vers NomaUBL* en crée un pour chaque utilisateur qui a l'application — voir [Utilisateurs](../configuration/security/users.md).

- Une tâche lancée à la main agit au nom de l'utilisateur qui l'a lancée ; une exécution planifiée, au nom du compte de l'application. La synchronisation des utilisateurs et le corpus de démonstration agissent toujours au nom du compte de l'application.
- Sans secret, chaque appel est fait au nom du compte de l'application, et tous les utilisateurs lisent la boîte de ce compte.

### Les appels faits au nom du compte de l'application \{#as-liberty\}

NomaUBL refuse d'agir au nom d'un compte dont le rôle donne accès à ses paramètres. L'application ne lui désigne donc jamais :

- **le titulaire du rôle *Administrateur de la facturation électronique*, ni un super-utilisateur de Liberty Next** : chacun de leurs appels est fait au nom du compte de l'application. Ils n'ont pas besoin de compte NomaUBL ; le journal de NomaUBL cite le compte de l'application, et celui de Liberty Next cite l'auteur de l'action ;
- pour **tout utilisateur**, les appels qui gèrent les utilisateurs et les rôles de NomaUBL (**Paramétrage → Utilisateurs et sécurité → Sécurité**), l'**initialisation** de sa base et l'**historique de ses mises à jour** : ils sont faits au nom du compte de l'application, et ce sont les permissions de Liberty Next qui décident qui y accède.

L'appel qui indique à l'application qui est l'utilisateur connecté dans NomaUBL reste fait au nom de celui-ci. Les actions proposées à chaque utilisateur suivent ensuite son rôle NomaUBL — voir [Rôles](../configuration/security/roles.md).

---

## Plusieurs environnements \{#environments\}

Une seule application dessert tous les environnements NomaUBL de l'installation — production, test, formation. Chaque environnement est un pool serveur rattaché au connecteur **nomaubl** ; chaque utilisateur **choisit l'environnement** sous la liste des applications, et tous les écrans, tableaux de bord et actions NomaUBL suivent ce choix — voir [L'environnement choisi sous la liste des applications](../../liberty/framework/connectors.md#pool-picker).

Le plus simple passe par **NomaHub** : dans **NomaHub → NomaUBL**, un environnement du hub est rattaché par **Attacher à NomaUBL** (le compte de l'application dans cet environnement, son mot de passe, son secret d'utilisateur représenté) — le pool est écrit et lié au connecteur. Voir [Attacher un environnement à NomaUBL](../../liberty/nomahub/nomaubl-environments.md#attach) et [Environnements de chaque application](../../liberty/nomahub/application-environments.md).

Sans NomaHub, la même chose se fait à la main : un pool par environnement dans *Pools*, puis chaque pool ajouté dans l'onglet *Environnements* du connecteur — voir [Un serveur par environnement](../../liberty/framework/connectors.md#api-environments).

Deux tâches travaillent environnement par environnement :

- la synchronisation des utilisateurs travaille sur l'environnement principal, sauf si d'autres sont choisis au lancement : pour donner leurs comptes aux utilisateurs d'un nouvel environnement, lancer une exécution qui le désigne — voir [Utilisateurs](../configuration/security/users.md) ;
- *Articles et carnet d'adresses depuis JD Edwards* alimente l'environnement sur lequel elle s'exécute — celui de sa planification, ou celui choisi dans *Lancer avec des paramètres* : prévoir une planification par environnement — voir [Données de référence](../application/reference-data.md#sync).

---

## La base de l'Explorateur de données \{#explorer-database\}

L'[Explorateur de données](../application/explorer.md) lit les tables de NomaUBL **sur place**, en lecture seule, par un second pool : `nomaubl_db`. Dans *Pools*, le faire pointer sur la base qui contient les tables de NomaUBL — le plus souvent celle de JD Edwards. Son compte lit les tables de NomaUBL (`SELECT`), et crée et alimente aussi, à côté d'elles, les [tables de la facturation](#invoicing-tables).

| Étape du pool | Valeur à saisir |
|---|---|
| **Schémas** | `NOMAUBL` : le schéma des tables de NomaUBL (F564230 à F564253). `JDE` : le schéma du carnet d'adresses, des comptes clients et des comptes fournisseurs de JD Edwards (F0101, F03B11, F0411) ; absent, le même schéma que `NOMAUBL`. |
| **Liens de base** | `JDE` : quand NomaUBL dispose de sa propre base Oracle, le lien de base de données qui atteint les tables de JD Edwards. |

:::info[Spécifique à JDE]
Quand la base de NomaUBL ne peut pas du tout atteindre celle de JD Edwards (ni base commune, ni lien de base de données), la tâche Nomaflow **Copier les tables JD Edwards pour l'Explorateur** recopie les colonnes lues par l'Explorateur depuis le pool `jdedwards` vers le schéma `JDE` de `nomaubl_db`. Avant de la lancer :

- associer `JDE`, sur le pool, à un schéma dédié de la base de NomaUBL — jamais au schéma des données de JD Edwards ; la tâche s'arrête tant que cette association manque ;
- donner au compte du pool, sur ce schéma uniquement, les droits de création de table, d'insertion, de suppression et de lecture.

Lancer la tâche une première fois, puis activer sa planification *Every night* (02:00, désactivée à la livraison). Le carnet d'adresses est relu en entier ; les comptes clients et fournisseurs, seulement pour les lignes modifiées depuis la dernière exécution. **Copier les tables JD Edwards pour l'Explorateur (en entier)** les relit en entier le dimanche (03:00, désactivée à la livraison).
:::

---

## Les tables de la facturation \{#invoicing-tables\}

La facturation vers l'ERP — les [données de référence](../application/reference-data.md), les [modèles de facture](../application/invoicing.md#templates), les [intégrations ERP](../management/erp-integrations.md) et leur journal — conserve ses lignes dans des tables propres, **F564270 à F564278**, nommées à la manière de JD Edwards et créées à côté de celles de NomaUBL dans le schéma `NOMAUBL` du pool `nomaubl_db`, avec un jeu de lignes par environnement NomaUBL. Le compte du pool doit donc aussi pouvoir **créer ces tables et y écrire**.

- **À l'installation**, la tâche **Créer les tables de nomaubl** (`nomaubl-init-db`) les crée, puis ajoute dans chaque environnement ce qui est livré et absent — les modèles *Facture client* et *Facture fournisseur*, les intégrations *JD Edwards receivables* et *JD Edwards payables*, inactives et en mode test. Elle peut être relancée sans risque, sous **Nomaflow → Tâches** : l'existant reste tel quel, et un modèle ou une intégration livrés qui auraient été supprimés sont rétablis.
- **À chaque mise à jour de Liberty Next**, `liberty upgrade` met ces tables à niveau comme celles des autres applications : il indique *up-to-date* quand rien ne manque, et ce qu'il ajoute dans le cas contraire — voir [Mise à niveau](./upgrade.md#application). Une installation sans base NomaUBL n'a rien à migrer.

Lancer ensuite **Articles et carnet d'adresses depuis JD Edwards** (`nomaubl-reference-sync`), qui alimente les données de référence depuis JD Edwards — voir [Synchronisées depuis JD Edwards](../application/reference-data.md#sync). Sa planification *Every night* (02:30) est désactivée à la livraison.

Tant que les tables n'existent pas, aucune intégration ERP n'est proposée.

---

## Accès

L'installation de l'application est réservée à un super-utilisateur de Liberty Next ; les pools et le connecteur se trouvent sous **Liberty Next → Administrer** et **Données**. Dans l'application, ce que chaque utilisateur voit dépend de ses rôles — les quatre rôles prédéfinis de la facturation électronique et *Lecteur – toutes applications* — et ce qu'il fait dépend aussi de son rôle NomaUBL : voir [Rôles](../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Un compte NomaUBL réservé à l'application dans chaque environnement**, utilisé par rien d'autre : son mot de passe se change sans gêner personne, et le journal de NomaUBL montre ce qui est passé par l'application.
- **Mettre en place l'utilisateur représenté dès le départ, puis donner leurs comptes aux utilisateurs.** Sans secret, chaque appel est fait au nom du compte de l'application ; avec le secret, un utilisateur sans compte NomaUBL est refusé — les administrateurs et les super-utilisateurs agissent au nom du compte de l'application et n'en ont pas besoin.
- **Attacher les environnements depuis NomaHub** plutôt qu'à la main : le pool, son secret et le connecteur restent cohérents.
- **Limiter le compte de `nomaubl_db` au nécessaire.** Lecture des tables de NomaUBL, création et alimentation des tables de la facturation et — pour la seule copie des tables JD Edwards — son propre schéma.
- **Mettre à jour NomaUBL d'abord.** Une fonction qui demande un NomaUBL plus récent l'indique ; amener chaque environnement à la version attendue par l'application fait disparaître ces messages.
