---
title: Connecter Liberty à NomaUBL
description: "Mettre en place l'application NomaUBL de Liberty : le pool serveur et le compte NomaUBL de Liberty, chaque appel fait au nom de l'utilisateur connecté (utilisateur représenté) avec ses droits NomaUBL, la tâche qui donne leurs comptes NomaUBL aux utilisateurs de Liberty et les rôles standard, plusieurs environnements NomaUBL attachés depuis NomaHub, le pool de l'Explorateur de données et les quatre rôles prédéfinis."
keywords: [NomaUBL, Liberty, mise en place, pool serveur, connecteur, utilisateur représenté, X-Acting-User, Acting user secret, synchronisation des utilisateurs, correspondance des rôles, pousser un utilisateur Liberty, rôles standard, environnements, NomaHub, Explorateur de données, nomaubl_db, rôles, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Connecter Liberty à NomaUBL

Liberty appelle NomaUBL par son API HTTP, avec un compte qui lui est propre, et fait chaque appel au nom de l'utilisateur connecté. Cette page s'adresse à l'administrateur qui met ce lien en place : où se renseignent l'adresse de NomaUBL et le compte de Liberty, comment chaque appel porte les droits de l'utilisateur, comment les utilisateurs de Liberty reçoivent leur compte NomaUBL, comment plusieurs environnements NomaUBL sont proposés, comment l'Explorateur de données atteint les tables de NomaUBL et quels rôles attribuer.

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
  <text x="887.5" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Agir pour un utilisateur</text>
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
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">créé par la synchronisation</text>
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
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque appel en son nom</text>
  <line x1="1000" y1="213.0" x2="962" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nls-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte de Liberty</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">agit pour chaque utilisateur</text>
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
| **Clé de signature** | Le secret partagé avec NomaUBL pour que chaque appel soit fait au nom de l'utilisateur connecté — voir [Chaque appel au nom de l'utilisateur connecté](#acting-user). |
| **Vérifier le certificat du serveur** | Activé, sauf si le certificat de NomaUBL ne peut pas être vérifié depuis le serveur Liberty. |

Le connecteur se connecte sur la route de connexion de NomaUBL (*OAuth2 / JWT*, chemin `/api/auth/login`), garde la session sept heures et se reconnecte quand NomaUBL la refuse : rien à régler à ce niveau. Ses réglages se trouvent sous **Liberty Next → Données → Connecteurs → nomaubl** — voir [Le serveur d'un connecteur API](../../liberty/framework/connectors.md#api-server).

### Le rôle du compte de Liberty dans NomaUBL \{#nomaubl-role\}

Le compte de Liberty se connecte, puis désigne l'utilisateur pour qui chaque appel est fait : NomaUBL applique les droits de cet utilisateur, pas ceux du compte. Le compte lui-même a besoin de quatre choses, que son rôle dans les [Rôles](../configuration/security/roles.md) de NomaUBL doit accorder :

- **Agir pour un utilisateur** — la fonctionnalité qui lui permet de désigner l'utilisateur connecté ;
- **Accès aux paramètres** — la [synchronisation des utilisateurs](#users-sync) crée par ce compte les comptes et les rôles de NomaUBL ;
- **toutes les actions** (aucune liste d'actions) — une tâche planifiée agit avec le compte de Liberty : import plateforme, récupération des statuts, tâches propres à NomaUBL ;
- **l'administration de NomaUBL** — les appels des administrateurs et des super-utilisateurs, ainsi que la gestion des utilisateurs et des rôles de NomaUBL, de sa base et de ses mises à jour, sont faits au nom du compte de Liberty — voir [Les appels faits au nom du compte de Liberty](#as-liberty).

Une copie du rôle `admin` de NomaUBL, avec *Agir pour un utilisateur* coché, réunit ces quatre points.

:::info[Auteur des actions]
Un appel fait pour un utilisateur est le sien dans NomaUBL : son rôle en décide, et le journal de NomaUBL cite à la fois son nom et le compte de Liberty par lequel il est passé. Quand une action porte un texte — motif d'un statut, note —, Liberty y ajoute en plus le nom de l'utilisateur Liberty qui l'a faite : `[JSMITH via Liberty]`.
:::

---

## Chaque appel au nom de l'utilisateur connecté \{#acting-user\}

Liberty transmet à NomaUBL l'utilisateur connecté **sur chaque appel**, dans un jeton de courte durée signé avec un secret commun aux deux côtés. NomaUBL travaille alors comme cet utilisateur : ses sociétés, ses filtres de lignes, ses pages et ses actions s'appliquent, et il lit sa propre boîte de notifications. Trois réglages :

1. **Dans NomaUBL** — *Settings › Global › Authentication* : **Acting user secret** (voir [Global](../configuration/system/global.md)) ; et, sur le rôle du compte de Liberty, le droit **Agir pour un utilisateur** (voir [ci-dessus](#nomaubl-role)).
2. **Dans Liberty, sur le pool** — le même secret dans **Clé de signature**. La section *Utilisateur représenté* du connecteur indique déjà l'en-tête de NomaUBL, `X-Acting-User`.
3. **Pour chaque utilisateur** — sous **Liberty Next → Administrer → Accès → Utilisateurs**, *Comptes sur les applications* : son nom d'utilisateur NomaUBL, s'il diffère de son nom Liberty (vide : son nom d'utilisateur Liberty). Voir [Utilisateurs](../../liberty/framework/build/secure/users.md).

Chaque utilisateur Liberty doit alors disposer d'un **compte actif dans NomaUBL**, sans quoi NomaUBL refuse ses appels — sauf ceux dont les appels passent par le compte de Liberty ([ci-dessous](#as-liberty)) : la tâche [Utilisateurs Liberty vers NomaUBL](#users-sync) en crée un pour chaque utilisateur qui a l'application.

- Une tâche lancée à la main agit au nom de l'utilisateur qui l'a lancée ; une exécution planifiée, au nom du compte de Liberty. La synchronisation des utilisateurs et le corpus de démonstration agissent toujours au nom du compte de Liberty.
- Sans secret, chaque appel est fait au nom du compte de Liberty, et tous les utilisateurs lisent la boîte de ce compte.

### Les appels faits au nom du compte de Liberty \{#as-liberty\}

NomaUBL refuse d'agir au nom d'un compte dont le rôle donne accès à ses paramètres. Liberty ne lui désigne donc jamais :

- **le titulaire du rôle *Administrateur de la facturation électronique*, ni un super-utilisateur Liberty** : chacun de leurs appels est fait au nom du compte de Liberty. Ils n'ont pas besoin de compte NomaUBL ; le journal de NomaUBL cite le compte de Liberty, et celui de Liberty cite l'auteur de l'action ;
- pour **tout utilisateur**, les appels qui gèrent les utilisateurs et les rôles de NomaUBL (*Paramétrage → Utilisateurs et sécurité → Sécurité*), l'**initialisation** de sa base et l'**historique de ses mises à jour** : ils sont faits au nom du compte de Liberty, et ce sont les permissions de Liberty qui décident qui y accède.

L'appel qui indique à Liberty qui est l'utilisateur connecté dans NomaUBL reste fait au nom de celui-ci.

### Les actions suivent le rôle NomaUBL de l'utilisateur \{#nomaubl-rights\}

Liberty demande à NomaUBL, au nom de l'utilisateur, quelles actions son rôle NomaUBL accorde — les clés d'action de NomaUBL, comme `invoice.create`, `invoice.resend`, `invoice.review`, `invoice.edit-ubl`, `ereporting.generate`, `ereporting.resend`, `integration.run` — et garde la réponse une minute. Sur les écrans **E-Invoicing**, **E-Documents** (et l'UBL d'un document), **E-reporting** et **Tâches planifiées**, ainsi que dans la fenêtre d'une facture, une action n'est proposée que si les deux l'autorisent : le rôle Liberty de l'utilisateur, et son rôle NomaUBL par la clé de l'action. *Nouvelle facture* n'apparaît qu'avec `invoice.create`.

Un rôle NomaUBL en lecture seule n'accorde aucune action ; un NomaUBL sans authentification les accorde toutes. Quand NomaUBL ne peut pas répondre, ces actions sont masquées. Les clés et ce que chacune permet : [Catalogue des actions](../configuration/security/roles.md#action-catalog).

---

## Les comptes NomaUBL des utilisateurs de Liberty \{#users-sync\}

La tâche **Utilisateurs Liberty vers NomaUBL** aligne les comptes de NomaUBL sur les utilisateurs de Liberty. **Paramétrage → Utilisateurs et sécurité → Utilisateurs Liberty vers NomaUBL** ouvre sa page — *Lancer*, sa planification, ses dernières exécutions — ; sa planification *Every night* (01:30) est désactivée à la livraison. Elle est réservée au rôle *Administrateur de la facturation électronique*.

| Point | Traitement par la tâche |
|---|---|
| **Qui** | Chaque utilisateur Liberty actif qui a un rôle donnant accès à NomaUBL : l'un des [rôles prédéfinis](#roles) de l'application, ou tout rôle qui ouvre une entrée de son menu. |
| **Nom du compte** | Son nom NomaUBL sous *Comptes sur les applications*, sinon son nom d'utilisateur Liberty — le nom sous lequel chaque appel est fait. |
| **Rôle NomaUBL** | Celui que la correspondance des rôles donne pour ses rôles Liberty ; s'il en a plusieurs, le plus élevé. Un rôle absent de l'environnement est d'abord créé ([rôles standard](#standard-roles)) ; à défaut, l'utilisateur est ignoré et le journal de l'exécution l'indique. |
| **Mot de passe** | Aucun : l'utilisateur passe par Liberty. |
| **Administrateurs et super-utilisateurs** | Le titulaire du rôle *Administrateur de la facturation électronique* et un super-utilisateur Liberty agissent au nom du [compte de Liberty](#as-liberty) et n'ont pas besoin de compte NomaUBL : aucun n'est créé ni modifié pour eux, celui qu'ils ont déjà reste tel quel — jamais désactivé comme un départ —, et le journal de l'exécution l'indique (*acts as Liberty's account*). |
| **Départs** | Un compte créé par la tâche dont l'utilisateur n'a plus NomaUBL — désactivé, supprimé, rôle retiré — est désactivé, jamais supprimé. |
| **Autres comptes** | Un compte que la tâche n'a pas créé — l'admin de NomaUBL, un compte d'API, le compte de Liberty — n'est jamais modifié. |

Rien ne se règle utilisateur par utilisateur : ce qu'un utilisateur voit dans NomaUBL — sociétés, pages, actions — est ce que donne son rôle NomaUBL. Le journal de l'exécution détaille, environnement par environnement, les comptes créés, modifiés, désactivés et ignorés.

**Lancer** demande **Un seul utilisateur Liberty (vide : tous)**, **Environnements (vide : le principal seulement)** et **Simulation : dire seulement ce qui serait fait** — une simulation ne modifie rien et indique ce que ferait une exécution.

### La correspondance des rôles \{#role-map\}

La correspondance des rôles et ses règles sont des paramètres de la tâche, modifiés dans **Nomaflow → Tâches → Utilisateurs Liberty vers NomaUBL** (*Paramètres partagés* — voir [Créer une tâche](../../liberty/nomaflow/jobs/create.md#sections)) :

| Paramètre | À la livraison | Rôle du paramètre |
|---|---|---|
| `role_map` | `nomaubl_viewer = viewer, nomaubl_operator = operator, nomaubl_developer = developer, nomaubl_admin = admin` | Chaque rôle Liberty et le rôle NomaUBL qu'il donne : lecteur → `viewer`, opérateur → `operator`, développeur → `developer`, administrateur → `admin`. |
| `role_order` | `viewer, operator, developer, admin` | Du plus bas au plus élevé : le plus élevé des rôles d'un utilisateur l'emporte. |
| `default_role` | `viewer` | Le rôle NomaUBL d'un rôle Liberty qui ouvre le menu sans figurer dans la correspondance. |
| `superuser_role` | vide | Le rôle NomaUBL minimum d'un super-utilisateur Liberty. Vide : un super-utilisateur ne compte que par ses rôles. |
| `create_roles` | `yes` | Crée les rôles standard qui manquent dans un environnement ; `no` n'en crée jamais. |

### Pousser un utilisateur Liberty \{#push-user\}

Pour donner sans attendre son compte à un utilisateur, **Paramétrage → Utilisateurs et sécurité → Sécurité → Comptes** propose **Pousser un utilisateur Liberty** : choisir l'**Utilisateur Liberty** et, au besoin, cocher **Dire seulement ce qui serait fait**. Son compte NomaUBL est créé ou mis à jour dans l'environnement choisi, selon les règles et la correspondance des rôles de la tâche ; un utilisateur dont les rôles ne donnent pas accès à NomaUBL est refusé, et la réponse en donne la raison dans la langue de l'utilisateur. Réservé au rôle *Administrateur de la facturation électronique*.

### Les rôles standard \{#standard-roles\}

NomaUBL est livré avec deux rôles, `admin` et `viewer`. La correspondance des rôles cite aussi `operator` et `developer` : quand un environnement ne les a pas, la synchronisation les crée avant leurs utilisateurs, à partir de leur définition — les paramètres de la tâche `define_role_operator` et `define_role_developer`, modifiés au même endroit (un `define_role_<nom>` définit un rôle propre à l'installation). Le journal de l'exécution et la simulation l'indiquent. Un rôle existant n'est jamais modifié, `admin` et `viewer` compris.

| Rôle NomaUBL | Reprend | Donne |
|---|---|---|
| `operator` | *Opérateur de la facturation électronique* | Les tableaux de bord, les factures, les e-documents, l'e-reporting, la déclaration de TVA, l'e-annuaire, les notifications, le rapport d'audit, le diagnostic et la documentation de la facturation électronique ; toutes les actions sur les factures, sauf la suppression d'une facture, la suppression d'un événement du cycle de vie et la modification brute de l'UBL. Aucun paramétrage. |
| `developer` | *Développeur de la facturation électronique* | Les documents, l'éditeur XSL, les valeurs UBL par défaut, les modèles PDF, le traitement et l'extraction, les e-documents, le diagnostic et la documentation, avec l'action `integration.run` que NomaUBL demande sur ses routes de traitement (traitement, validation, extraction BI Publisher…). Aucune action sur les factures, aucun paramétrage. |

Les deux couvrent toutes les sociétés. Un rôle `developer` déjà créé dans un environnement garde ce qu'il avait : y ajouter `integration.run` à la main, dans les [Rôles](../configuration/security/roles.md) de NomaUBL. **Paramétrage → Utilisateurs et sécurité → Sécurité → Rôles** propose **Créer les rôles standard** : ceux qui manquent sont créés dans l'environnement choisi, avec une simulation si besoin — réservé au rôle *Administrateur de la facturation électronique*.

---

## Plusieurs environnements \{#environments\}

Une seule application dessert tous les environnements NomaUBL de l'installation — production, test, formation. Chaque environnement est un pool serveur rattaché au connecteur **nomaubl** ; chaque utilisateur **choisit l'environnement** sous la liste des applications, et tous les écrans, tableaux de bord et actions NomaUBL suivent ce choix — voir [L'environnement choisi sous la liste des applications](../../liberty/framework/connectors.md#pool-picker).

Le plus simple passe par **NomaHub** : dans **NomaHub → NomaUBL**, un environnement du hub est rattaché par **Attacher à NomaUBL** (le compte de Liberty dans cet environnement, son mot de passe, son secret d'utilisateur représenté) — le pool est écrit et lié au connecteur. Voir [Environnements NomaUBL](../../liberty/nomahub/nomaubl-environments.md) et [Environnements de chaque application](../../liberty/nomahub/application-environments.md).

Sans NomaHub, la même chose se fait à la main : un pool par environnement dans *Pools*, puis chaque pool ajouté dans l'onglet *Environnements* du connecteur — voir [Un serveur par environnement](../../liberty/framework/connectors.md#api-environments).

La synchronisation des utilisateurs travaille sur l'environnement principal, sauf si d'autres sont choisis au lancement : pour donner leurs comptes aux utilisateurs d'un nouvel environnement, lancer une exécution qui le désigne.

---

## La base de l'Explorateur de données \{#explorer-database\}

L'[Explorateur de données](./dashboards.md#data-explorer) lit les tables de NomaUBL **sur place**, en lecture seule, par un second pool : `nomaubl_db`. Dans *Pools*, le faire pointer sur la base qui contient les tables de NomaUBL — le plus souvent celle de JD Edwards. Son compte lit les tables de NomaUBL (`SELECT`), et crée et alimente aussi, à côté d'elles, les [tables de la facturation](#invoicing-tables).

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

## Les tables de la facturation \{#invoicing-tables\}

La facturation depuis Liberty — les [données de référence](./reference-data.md), les [modèles de facture](./invoicing.md#templates), les [intégrations ERP](./erp-integrations.md) et leur journal — conserve ses lignes dans des tables propres, **F564270 à F564278**, nommées à la manière de JD Edwards et créées à côté de celles de NomaUBL dans le schéma `NOMAUBL` du pool `nomaubl_db`, avec un jeu de lignes par environnement NomaUBL. Le compte du pool doit donc aussi pouvoir **créer ces tables et y écrire**.

Après l'installation ou la mise à jour de l'application :

1. lancer une fois la tâche **Créer les tables de nomaubl** (`nomaubl-init-db`), sous **Nomaflow → Tâches** : elle crée les tables ou ajoute les colonnes qui leur manquent, puis ajoute dans chaque environnement ce qui est livré et absent — les modèles *Facture client* et *Facture fournisseur*, les intégrations *JD Edwards receivables* et *JD Edwards payables*, inactives et en mode test. Une nouvelle exécution est sans effet sur l'existant, qui reste tel quel ;
2. lancer ensuite **Articles et carnet d'adresses depuis JD Edwards** (`nomaubl-reference-sync`), qui alimente les données de référence depuis JD Edwards — voir [Synchronisées depuis JD Edwards](./reference-data.md#sync). Sa planification *Every night* (02:30) est désactivée à la livraison.

Tant que les tables n'existent pas, aucune intégration ERP n'est proposée.

---

## Rôles \{#roles\}

L'application est livrée avec quatre rôles prédéfinis. Les ajouter sous **Liberty Next → Administrer → Accès → Rôles → Ajouter un rôle prédéfini…** (voir [Rôles prédéfinis](../../liberty/framework/build/secure/roles-and-permissions.md#predefined)), puis les attribuer aux utilisateurs.

| Rôle | Ce qu'il donne | Rôle NomaUBL (correspondance) |
|---|---|---|
| **Lecteur de la facturation électronique** | Les tableaux de bord, les factures et les documents, une facture en entier, l'e-annuaire, l'Explorateur de données, les notifications (lues et marquées lues, dans la cloche aussi), les notes de version et les références de la facturation électronique ; les données de référence, les modèles de facture et le journal des intégrations, en lecture. Ne modifie rien ; pas le tableau de bord IT. | `viewer` |
| **Opérateur de la facturation électronique** | Ce que lit le lecteur, et les actions sur une facture ou une sélection : renvoi, retraitement, revue, statut, correction du destinataire, e-mail, actions de NomaUBL ; les factures établies à partir des données de référence, ses propres modèles de facture, l'envoi des factures à l'ERP. | `operator` |
| **Administrateur de la facturation électronique** | Tout ce que l'application propose sur NomaUBL : le tableau de bord IT et ses reprises, les tâches, les éditeurs de paramétrage, les paramètres, la sécurité et la synchronisation des utilisateurs, la suppression d'une facture ; l'éditeur de facture, les données de référence, les modèles de facture et les intégrations ERP, en modification. | `admin` |
| **Développeur de la facturation électronique** | La façon dont les documents deviennent des factures : les cinq éditeurs du *Paramétrage* qui s'en chargent — éditeur de documents, éditeur XSL, valeurs UBL par défaut, PDF vers XML, modèles PDF —, les pages du *Traitement* pour les essayer, les e-documents, le diagnostic et la documentation. Ni *Actions*, ni *Versions des fichiers*, ni *Promotion*, ni *Sécurité*, ni *Paramètres*. | `developer` |

Un utilisateur voit une entrée de menu quand son rôle Liberty l'ouvre ; une action lui est proposée quand son rôle NomaUBL l'accorde aussi — voir [Les actions suivent le rôle NomaUBL de l'utilisateur](#nomaubl-rights). La [synchronisation des utilisateurs](#users-sync) donne à chacun le rôle NomaUBL qui correspond à ses rôles Liberty.

---

## Conseils & bonnes pratiques

- **Un compte NomaUBL réservé à Liberty dans chaque environnement**, utilisé par rien d'autre : son mot de passe se change sans gêner personne, et le journal de NomaUBL montre ce qui est passé par Liberty.
- **Mettre en place l'utilisateur représenté dès le départ, puis lancer la synchronisation des utilisateurs.** Une simulation indique d'abord quels comptes seraient créés et avec quel rôle ; activer la planification de nuit une fois le résultat vérifié.
- **Garder une correspondance des rôles proche des rôles prédéfinis.** Le rôle NomaUBL d'un utilisateur suit alors le rôle Liberty qui lui est donné, et les actions proposées correspondent au menu qu'il voit.
- **Attacher les environnements depuis NomaHub** plutôt qu'à la main : le pool, son secret et le connecteur restent cohérents.
- **Limiter le compte de `nomaubl_db` au nécessaire.** Lecture des tables de NomaUBL, création et alimentation des tables de la facturation et — pour la seule copie des tables JD Edwards — son propre schéma.
- **Lancer Créer les tables de nomaubl après chaque mise à jour.** La tâche ajoute ce qu'une nouvelle version demande, laisse le reste intact et rétablit un modèle ou une intégration livrés qui auraient été supprimés.
