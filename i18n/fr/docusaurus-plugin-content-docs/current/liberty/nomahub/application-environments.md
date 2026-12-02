---
title: Environnements des applications
description: "NomaHub → JD Edwards, NomaSX1, NomaJDE : les environnements de chaque application réglés dans un seul formulaire — base, serveur AIS et Server Manager d'un environnement JD Edwards, base propre d'une application — leurs pools écrits et liés aux connecteurs de l'application ; les utilisateurs choisissent ensuite l'environnement."
keywords: [NomaHub, environnements, JD Edwards, AIS, Server Manager, NomaSX1, NomaJDE, Nomasx-1, Nomajde, pool, base de données, Tester la connexion, choix de l'environnement]
---

# Environnements des applications

Chaque application décrit ce qui compose **un de ses environnements** : un environnement JD Edwards réunit une base, un serveur AIS et un Server Manager ; un environnement NomaUBL est un serveur NomaUBL ; NomaSX1 et NomaJDE ont chacun leur base propre. NomaHub règle ces environnements dans **un seul formulaire par environnement** : toutes ses parties — base ou serveur — au même endroit, enregistrées ensemble et liées aux connecteurs de l'application. Les utilisateurs choisissent ensuite l'environnement sous la liste des applications.

Accès : **NomaHub → JD Edwards**, **NomaHub → NomaSX1**, **NomaHub → NomaJDE** (et **NomaHub → Hubs** pour les hubs eux-mêmes, voir [Hubs](./hubs.md#hubs)).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhapp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhapp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhapp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhapp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="370" rx="14" fill="url(#nhapp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les environnements JD Edwards de NomaSX1 et NomaJDE — les utilisateurs choisissent l'environnement.</text>
  <rect x="830" y="32" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="858.5" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="893" y="32" width="77" height="22" rx="5" fill="url(#nhapp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="931.5" y="46.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="76" width="190" height="134" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="94" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Environnement JD Edwards</text>
  <rect x="248" y="102" width="174" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="115" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">premier (celui de l'application)</text>
  <text x="258" y="127" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">oracle://srv-a:1521/JDEPROD</text>
  <rect x="248" y="136" width="174" height="30" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="149" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <text x="258" y="161" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">oracle://srv-a:1521/JDETEST</text>
  <rect x="248" y="176" width="145" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="320.5" y="189.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un environnement</text>
  <rect x="442" y="76" width="518" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="96" fill="#e2e8f0" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ENVIRONNEMENT JD EDWARDS · TEST</text>
  <rect x="880" y="84" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="907.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="456.0" y="108" width="158.0" height="46" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="466.0" y="126" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE JD EDWARDS</text>
  <text x="466.0" y="142" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">srv-a:1521 / JDETEST</text>
  <rect x="622.0" y="108" width="158.0" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="632.0" y="126" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVEUR AIS</text>
  <text x="632.0" y="142" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">srv-b:7077/jderest/v2</text>
  <rect x="788.0" y="108" width="158.0" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="798.0" y="126" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER MANAGER</text>
  <text x="798.0" y="142" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">srv-b:8998/manage/…</text>
  <text x="456" y="174" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les données métier et tables de contrôle · jdedwards_test</text>
  <rect x="456.0" y="184" width="63.2" height="36" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="464.0" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Base</text>
  <rect x="525.2" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="533.2" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Compte</text>
  <rect x="594.4" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602.4" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Schémas</text>
  <rect x="663.6" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="671.6" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Liens de base</text>
  <rect x="732.8" y="184" width="63.2" height="36" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="740.8" y="206" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Réglages fins</text>
  <rect x="806" y="191" width="140" height="22" rx="5" fill="url(#nhapp-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="876.0" y="205.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tester la connexion</text>
  <text x="456" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE BASE</text>
  <rect x="456" y="248" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="262.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Oracle</text>
  <text x="616" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HÔTE</text>
  <rect x="616" y="248" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="626" y="262.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="776" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="776" y="248" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="786" y="262.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">1521</text>
  <text x="456" y="290" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM DU SERVICE</text>
  <rect x="456" y="296" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="310.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">JDETEST</text>
  <text x="456" y="346" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Un nouvel environnement part d'une copie des pools du premier, sans les mots de passe.</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses environnements</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le premier est celui de l'application</text>
  <line x1="200" y1="117.0" x2="250" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter un environnement</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses pools portent son nom</text>
  <line x1="200" y1="207.0" x2="248" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le pool de la partie choisie</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comme dans l'éditeur de pools</text>
  <line x1="200" y1="317.0" x2="456" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Annuler · Enregistrer</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pools écrits et liés</text>
  <line x1="1000" y1="57.0" x2="910" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses parties en étapes</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">base, AIS, Server Manager</text>
  <line x1="1000" y1="137.0" x2="900" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tester la connexion</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avant d'enregistrer</text>
  <line x1="1000" y1="217.0" x2="940" y2="202" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhapp-arrow)"/>
</svg>

---

## Le formulaire \{#form\}

La page présente à gauche les environnements de l'application — le premier est celui de l'application, *premier (celui de l'application)*, puis les autres par nom, chacun avec son adresse principale. **Ajouter un environnement** en commence un nouveau.

L'environnement choisi affiche ses parties en **étapes** au-dessus du formulaire (les bases en bleu, les serveurs en vert), chacune avec son adresse et son compte ; une partie encore sans adresse est signalée, et le formulaire indique ce qui reste à renseigner. La partie choisie affiche sa ligne d'aide, le nom du pool qu'elle écrit (`jdedwards_test`), puis ce pool **en entier**, dans le même formulaire que l'éditeur de pools — la base ou le serveur, le compte, les schémas, les liens de base, les réglages fins — avec **Tester la connexion**. Voir [Pools](../framework/connectors.md#pools).

**Annuler** / **Enregistrer** se trouvent dans l'en-tête de la page. **Enregistrer** écrit les pools — mots de passe et clés de signature chiffrés —, les lie aux connecteurs de l'application et recharge Liberty. Un mot de passe ou une clé de signature laissé vide conserve la valeur déjà enregistrée.

### Un nouvel environnement \{#new\}

Un nouvel environnement demande un **Nom** (minuscules, chiffres et `_`) : ses pools en portent le nom (`jdedwards_test`, `jde_ais_test`, `jde_server_manager_test`). Il part d'une **copie des pools du premier environnement** — schémas, liens de base, réglages fins et options — sans les mots de passe : il reste à modifier ce qui diffère (les adresses, les noms de schémas) et à saisir les mots de passe.

### Retirer un environnement \{#remove\}

**Retirer** propose deux choix : **Garder ses pools** (les connecteurs de l'application ne l'utilisent plus, les pools restent dans Liberty) ou **Supprimer aussi ses pools**. Le premier environnement et la base propre d'une application ne se retirent jamais.

---

## JD Edwards \{#jdedwards\}

**NomaHub → JD Edwards** regroupe les environnements JD Edwards lus par [Nomasx-1](../nomasx1/overview.md) et [Nomajde](../nomajde/overview.md) ; l'entrée apparaît dès que l'une de ces applications fait partie de la licence. Chaque environnement a trois parties :

| Partie | Contenu |
|---|---|
| **Base JD Edwards** | Les données métier et tables de contrôle de l'environnement (Oracle, SQL Server ou Db2) : le compte avec lequel Liberty lit. |
| **Serveur AIS** | L'AIS de l'environnement (`…/jderest/v2`) : le compte avec lequel Liberty l'appelle, et la clé qui signe un jeton par utilisateur quand chacun agit en son nom. |
| **Server Manager** | L'API REST du Server Manager de l'environnement (`…/manage/mgmtrestservice`) : le compte avec lequel Liberty lit la plateforme. |

À l'enregistrement, la base s'ajoute aux bases du connecteur JD Edwards, et chaque serveur devient le serveur de son connecteur pour cet environnement. Les utilisateurs de l'une ou l'autre application choisissent ensuite l'environnement dans la liste placée sous la liste des applications ; tout ce qu'ils lisent suit ce choix — voir [L'environnement JD Edwards choisi](../nomajde/overview.md#environment).

---

## NomaSX1 et NomaJDE \{#own-database\}

**NomaHub → NomaSX1** et **NomaHub → NomaJDE** portent la **base propre** de chaque application — la base PostgreSQL où elle conserve ce qu'elle calcule :

| Page | Partie | Contenu |
|---|---|---|
| **NomaSX1** | **Base NomaSX1** | Licences, revues, résultats. |
| **NomaJDE** | **Base NomaJDE** | Références croisées, plans de mise à jour, instantanés. |

Une application n'a qu'une base de ce type : la page s'ouvre directement dessus ; elle se modifie, mais ne s'ajoute ni ne se retire.

---

## NomaUBL \{#nomaubl\}

Un environnement NomaUBL a une seule partie, **Serveur NomaUBL** : son adresse derrière le hub (`https://srv-a:8100/prod/`), le compte de Liberty dans cet environnement et son secret d'utilisateur représenté (`global.actingUserSecret`), pour que chacun lise sa propre boîte. Il se règle depuis l'environnement du hub lui-même, avec **Attacher à NomaUBL** — voir [Attacher un environnement à NomaUBL](./nomaubl-environments.md#attach).

---

## Accès \{#access\}

Ces pages sont réservées à un **superutilisateur** : elles écrivent les pools et les connecteurs de Liberty, et le serveur refuse tout autre utilisateur. Chaque entrée de menu n'apparaît que si son application fait partie de la licence.

Les mêmes environnements se règlent aussi depuis l'administration de Liberty, pour toutes les applications à la fois — voir [Environnements](../framework/environments.md).

---

## Conseils & bonnes pratiques \{#tips\}

- **Régler entièrement le premier environnement d'abord** — schémas, liens, réglages fins — : chaque nouvel environnement en part.
- **Tester la connexion de chaque partie** avant d'enregistrer : une base jointe mais un serveur AIS refusé font échouer la moitié des pages.
- **Nommer les environnements comme les utilisateurs les connaissent** (`prod`, `test`) : c'est le nom qu'ils choisissent, et celui des pools.

---

## Voir aussi

- [NomaHub](./overview.md)
- [Un connecteur sur plusieurs bases](../framework/connectors.md#multi-pool)
- [Nomajde — l'environnement JD Edwards choisi](../nomajde/overview.md#environment)
