---
title: Connecter Liberty à NomaUBL
description: "Mettre en place l'application NomaUBL de Liberty : le pool serveur et le compte NomaUBL de Liberty, la boîte de notifications propre à chaque utilisateur (utilisateur représenté), plusieurs environnements NomaUBL attachés depuis NomaHub, le pool en lecture seule de l'Explorateur de données et les quatre rôles prédéfinis."
keywords: [NomaUBL, Liberty, mise en place, pool serveur, connecteur, utilisateur représenté, X-Acting-User, Acting user secret, environnements, NomaHub, Explorateur de données, nomaubl_db, rôles, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Connecter Liberty à NomaUBL

Liberty appelle NomaUBL par son API HTTP, avec un compte qui lui est propre. Cette page s'adresse à l'administrateur qui met ce lien en place : où se renseignent l'adresse de NomaUBL et le compte de Liberty, comment chaque utilisateur lit ses propres notifications, comment plusieurs environnements NomaUBL sont proposés, comment l'Explorateur de données atteint les tables de NomaUBL et quels rôles attribuer.

Le connecteur **nomaubl** est livré configuré : une installation renseigne seulement le **pool** qui désigne chaque serveur NomaUBL et le compte que Liberty y utilise.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 420" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nls-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nls-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nls-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nls-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="380" rx="14" fill="url(#nls-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">D'un utilisateur Liberty à un environnement NomaUBL</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Un connecteur, un pool serveur par environnement, un compte pour Liberty dans chaque NomaUBL.</text>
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
  <text x="887.5" y="143.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">compte de Liberty</text>
  <rect x="815" y="182" width="145" height="60" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="209.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Global ›</text>
  <text x="887.5" y="224.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Acting user secret</text>
  <rect x="815" y="258" width="145" height="60" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="887.5" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Son rôle</text>
  <text x="887.5" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">actions + Agir pour un utilisateur</text>
  <line x1="400" y1="130" x2="423" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="595" y1="160" x2="618" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="790" y1="130" x2="813" y2="130" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="790" y1="280" x2="813" y2="212" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nls-flow)"/>
  <line x1="320" y1="200" x2="320" y2="168" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nls-flow)"/>
  <line x1="240" y1="340" x2="960" y2="340" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="362" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">NomaHub → NomaUBL → Attacher à NomaUBL écrit le pool et le lie au connecteur.</text>
  <text x="240" y="380" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Même secret des deux côtés : clé de signature du pool = Acting user secret de NomaUBL.</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Son compte NomaUBL</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : son nom Liberty</text>
  <line x1="200" y1="113.0" x2="240" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque utilisateur choisit</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">prod ou test</text>
  <line x1="200" y1="227.0" x2="240" y2="223" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Connecteur</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connexion, points d'accès</text>
  <line x1="200" y1="347.0" x2="437" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pool serveur</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">adresse et secrets</text>
  <line x1="1000" y1="51.0" x2="740" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Secret partagé</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacun sa propre boîte</text>
  <line x1="1000" y1="213.0" x2="962" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rôle dans NomaUBL</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que Liberty peut faire</text>
  <line x1="1000" y1="307.0" x2="962" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
</svg>

---

## Le serveur et le compte de Liberty \{#server\}

Chaque environnement NomaUBL est un pool de type **Serveur HTTP (une API)**, sous **Liberty Next → Administrer → Pools** — voir [Un serveur HTTP](../../liberty/framework/connectors.md#pool-http). Le pool livré s'appelle `nomaubl`.

| Champ | Valeur à saisir |
|---|---|
| **URL** | L'adresse de NomaUBL. Derrière le [hub](../installation/hub.md) de NomaUBL, l'adresse de l'environnement : `https://srv-a/<environnement>/`. |
| **Compte** | Le compte NomaUBL avec lequel Liberty se connecte — un utilisateur local de NomaUBL créé pour Liberty. |
| **Mot de passe** | Le mot de passe de ce compte, chiffré à l'enregistrement. |
| **Clé de signature** | Le secret partagé avec NomaUBL pour que chaque utilisateur lise sa propre boîte — voir [La boîte de chaque utilisateur](#acting-user). |
| **Verify SSL** | Activé, sauf si le certificat de NomaUBL ne peut pas être vérifié depuis le serveur Liberty. |

Le connecteur se connecte sur la route de connexion de NomaUBL (*OAuth2 / JWT*, chemin `/api/auth/login`), garde la session sept heures et se reconnecte quand NomaUBL la refuse : rien à régler à ce niveau. Ses réglages se trouvent sous **Liberty Next → Données → Connecteurs → nomaubl** — voir [Le serveur d'un connecteur API](../../liberty/framework/connectors.md#api-server).

### Le rôle du compte de Liberty dans NomaUBL \{#nomaubl-role\}

NomaUBL contrôle ce que le compte de Liberty peut faire. Dans les [Rôles](../configuration/security/roles.md) de NomaUBL, ce compte doit avoir un rôle qui accorde ce que l'application propose : la lecture des factures et les actions sur une facture — renvoi, modification, revue, statut, e-mail, validation, suppression, suppression d'un événement du cycle de vie. Une action que le rôle n'accorde pas est refusée par NomaUBL, et Liberty affiche ce refus dans les termes de NomaUBL.

Les factures et les sociétés que NomaUBL renvoie sont celles que ce compte peut voir dans NomaUBL. Liberty décide ensuite, utilisateur par utilisateur, des entrées de menu et des actions proposées (voir [Rôles](#roles)).

:::info[Auteur des actions]
NomaUBL enregistre chaque action sous le compte de Liberty. Quand une action porte un texte — motif d'un statut, note —, Liberty y ajoute le nom de l'utilisateur Liberty qui l'a faite : `[JSMITH via Liberty]`.
:::

---

## La boîte de chaque utilisateur \{#acting-user\}

NomaUBL tient une boîte de notifications par utilisateur NomaUBL. Pour que chaque utilisateur Liberty lise **sa propre** boîte, Liberty transmet à NomaUBL l'utilisateur connecté sur les routes des notifications, dans un jeton de courte durée signé avec un secret commun aux deux côtés. Trois réglages :

1. **Dans NomaUBL** — *Settings › Global › Authentication* : **Acting user secret** (voir [Global](../configuration/system/global.md)) ; et, sur le rôle du compte de Liberty, le droit **Agir pour un utilisateur** (voir [Rôles](../configuration/security/roles.md)).
2. **Dans Liberty, sur le pool** — le même secret dans **Clé de signature**. La section *Utilisateur représenté* du connecteur indique déjà l'en-tête de NomaUBL, `X-Acting-User`.
3. **Pour chaque utilisateur** — sous **Liberty Next → Administrer → Accès → Utilisateurs**, *Comptes sur les applications* : son nom d'utilisateur NomaUBL, s'il diffère de son nom Liberty (vide : son nom d'utilisateur Liberty). Voir [Utilisateurs](../../liberty/framework/build/secure/users.md).

Sans ce secret, tous les utilisateurs Liberty lisent la boîte du compte de Liberty. Une tâche nomaflow ne désigne personne : elle agit avec le compte de Liberty.

---

## Plusieurs environnements \{#environments\}

Une seule application dessert tous les environnements NomaUBL de l'installation — production, test, formation. Chaque environnement est un pool serveur rattaché au connecteur **nomaubl** ; chaque utilisateur **choisit l'environnement** sous la liste des applications, et tous les écrans, tableaux de bord et actions NomaUBL suivent ce choix — voir [L'environnement choisi sous la liste des applications](../../liberty/framework/connectors.md#pool-picker).

Le plus simple passe par **NomaHub** : dans **NomaHub → NomaUBL**, un environnement du hub est rattaché par **Attacher à NomaUBL** (le compte de Liberty dans cet environnement, son mot de passe, son secret d'utilisateur représenté) — le pool est écrit et lié au connecteur. Voir [Environnements NomaUBL](../../liberty/nomahub/nomaubl-environments.md) et [Environnements de chaque application](../../liberty/nomahub/application-environments.md).

Sans NomaHub, la même chose se fait à la main : un pool par environnement dans *Pools*, puis chaque pool ajouté dans l'onglet *Environnements* du connecteur — voir [Un serveur par environnement](../../liberty/framework/connectors.md#api-environments).

---

## La base de l'Explorateur de données \{#explorer-database\}

L'[Explorateur de données](./dashboards.md#data-explorer) lit les tables de NomaUBL **sur place**, en lecture seule, par un second pool : `nomaubl_db`. Dans *Pools*, le faire pointer sur la base qui contient les tables de NomaUBL — le plus souvent celle de JD Edwards — avec un compte limité à la lecture (`SELECT`).

| Étape du pool | Valeur à saisir |
|---|---|
| **Schémas** | `NOMAUBL` : le schéma des tables de NomaUBL (F564230 à F564253). `JDE` : le schéma du carnet d'adresses, des comptes clients et des comptes fournisseurs de JD Edwards (F0101, F03B11, F0411) ; absent, le même schéma que `NOMAUBL`. |
| **Liens de base** | `JDE` : quand NomaUBL dispose de sa propre base Oracle, le lien de base de données qui atteint les tables de JD Edwards. |

:::info[Spécifique à JDE]
Quand la base de NomaUBL ne peut pas du tout atteindre celle de JD Edwards (ni base commune, ni lien de base de données), la tâche nomaflow **Copier les tables JD Edwards pour l'Explorateur** recopie les colonnes lues par l'Explorateur depuis le pool `jdedwards` vers le schéma `JDE` de `nomaubl_db`. Avant de la lancer :

- associer `JDE`, sur le pool, à un schéma dédié de la base de NomaUBL — jamais au schéma des données de JD Edwards ; la tâche s'arrête tant que cette association manque ;
- donner au compte du pool, sur ce schéma uniquement, les droits de création de table, d'insertion, de suppression et de lecture.

Lancer la tâche une première fois, puis activer sa planification *Every night* (02:00, désactivée à la livraison). Le carnet d'adresses est relu en entier ; les comptes clients et fournisseurs, seulement pour les lignes modifiées depuis la dernière exécution. **Copier les tables JD Edwards pour l'Explorateur (en entier)** les relit en entier le dimanche (03:00, désactivée à la livraison).
:::

---

## Rôles \{#roles\}

L'application est livrée avec quatre rôles prédéfinis. Les ajouter sous **Liberty Next → Administrer → Accès → Rôles → Ajouter un rôle prédéfini…** (voir [Rôles prédéfinis](../../liberty/framework/build/secure/roles-and-permissions.md#predefined)), puis les attribuer aux utilisateurs.

| Rôle | Ce qu'il donne |
|---|---|
| **Lecteur de la facturation électronique** | Les tableaux de bord, les factures et les documents, une facture en entier, l'e-annuaire, l'Explorateur de données, les notes de version et les références de la facturation électronique. Ne modifie rien ; pas le tableau de bord IT. |
| **Opérateur de la facturation électronique** | Ce que lit le lecteur, et les actions sur une facture ou une sélection : renvoi, retraitement, revue, statut, correction du destinataire, e-mail, actions de NomaUBL. |
| **Administrateur de la facturation électronique** | Tout ce que l'application propose sur NomaUBL : le tableau de bord IT et ses reprises, les tâches, les éditeurs de paramétrage, les paramètres, la suppression d'une facture. |
| **Développeur de la facturation électronique** | La façon dont les documents deviennent des factures : les modèles de document, leurs mappings XSL, les outils de traitement pour les essayer, le diagnostic. Pas les paramètres de NomaUBL. |

Chaque action n'est proposée qu'aux utilisateurs dont le rôle l'autorise, et NomaUBL la contrôle à nouveau selon le [rôle du compte de Liberty](#nomaubl-role).

---

## Conseils & bonnes pratiques

- **Un compte NomaUBL réservé à Liberty dans chaque environnement**, utilisé par rien d'autre : son historique se lit alors comme « fait depuis Liberty », et son mot de passe se change sans gêner personne.
- **Mettre en place l'utilisateur représenté dès le départ.** Chacun voit alors ses propres notifications, et une notification adressée à tous, lue ou supprimée, ne l'est que pour lui.
- **Attacher les environnements depuis NomaHub** plutôt qu'à la main : le pool, son secret et le connecteur restent cohérents.
- **Garder le compte de l'Explorateur en lecture seule.** Seule la copie des tables JD Edwards demande davantage, et uniquement sur son propre schéma.
