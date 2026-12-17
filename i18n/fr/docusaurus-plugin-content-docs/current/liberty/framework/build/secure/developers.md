---
title: Développeurs
description: "Des développeurs Liberty Next sans droits de superutilisateur : la permission liberty:develop ouvre l'espace de travail Liberty Next — Studio, connecteurs, écrans, menus, services, tests, tableaux de bord, paquets — sans Administrer ; ce qui reste au superutilisateur (paramètres, pools, accès, bases propres à Liberty, installation des applications, approbations), et le rôle prédéfini Développeur Liberty."
keywords: [Liberty Next, développeur, liberty:develop, Développeur Liberty, superutilisateur, Administrer, espace de travail, Studio, connecteurs, rôles, permissions, approbation des tâches]
---

# Développeurs

Construire les applications — connecteurs, écrans, menus, services, tableaux de bord, paquets — ne demande pas d'être superutilisateur. La permission **`liberty:develop`** ouvre l'espace de travail **Liberty Next** sans son dossier **Administrer** : un développeur construit et livre les applications, tandis que l'installation elle-même — ses paramètres, ses connexions, les personnes qui s'y connectent, les bases propres à Liberty — reste du ressort du superutilisateur.

Accès : un rôle la donne dans **Liberty Next → Administrer → Accès → Rôles**, onglet **Autres accès**, type **Liberty Next** — *Construire les applications dans Liberty Next (connecteurs, écrans, menus, actions, Studio, paquets) — pas Administrer* ; ou bien ajouter le rôle prédéfini [Développeur Liberty](#role).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="450" rx="14" fill="url(#accv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty Next — vu par un développeur</text>
  <rect x="240" y="64" width="250" height="390" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="88" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="254" y="114" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Construire</text>
  <text x="266" y="129" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Studio · Nouvelle application · Interfaces ·…</text>
  <text x="254" y="152" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Données</text>
  <text x="266" y="167" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Connecteurs · Dictionnaire</text>
  <text x="254" y="190" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Écrans</text>
  <text x="266" y="205" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Écrans · Menus</text>
  <text x="254" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Logique</text>
  <text x="266" y="243" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Services · Tests · Notifications · IA</text>
  <text x="254" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Analyse</text>
  <text x="266" y="281" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Tableaux de bord · Graphiques · Explorateur …</text>
  <text x="254" y="304" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Exploiter</text>
  <rect x="436" y="293" width="44" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="458.0" y="303.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">lecture</text>
  <text x="266" y="319" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Résultats des tests · Surveillance · Bases ·…</text>
  <text x="254" y="342" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Déployer</text>
  <text x="266" y="357" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Intégrité · Paquet · Modifications · Histori…</text>
  <text x="254" y="380" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">▾ Documenter</text>
  <text x="266" y="395" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Référence développeur · Notes de version · API</text>
  <rect x="248" y="404" width="234" height="22" rx="5" fill="rgba(255,69,58,0.06)" stroke="rgba(255,69,58,0.35)" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="254" y="419" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Administrer — absent</text>
  <rect x="506" y="64" width="454" height="200" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="86" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un rôle → Autres accès</text>
  <text x="520" y="104" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Ce que les menus ne disent pas : … la construction des applications.</text>
  <rect x="520" y="114" width="103" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="571.5" y="126.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">liberty:develop  ×</text>
  <rect x="520" y="144" width="122" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="521" y="145" width="64" height="20" rx="4" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="553.0" y="158.0" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Autoriser</text>
  <line x1="586" y1="148" x2="586" y2="162" stroke="#334155" strokeWidth="1"/>
  <text x="614.0" y="158.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⊘ Refuser</text>
  <rect x="650" y="144" width="110" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="660" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Liberty Next  ▾</text>
  <rect x="520" y="174" width="426" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="188.5" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Construire les applications dans Liberty Next (connecteurs, écrans…) — pas Administrer</text>
  <rect x="890" y="206" width="56" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="918.0" y="220.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter</text>
  <text x="520" y="250" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Donnée par son nom seulement : l'accès complet ne la donne pas.</text>
  <rect x="506" y="278" width="454" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="300" fill="#f87171" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Reste au superutilisateur</text>
  <text x="520" y="322" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Paramètres App · Pools · Accès · Thème</text>
  <text x="520" y="343" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Les bases propres à Liberty (comptes, exécutions…)</text>
  <text x="520" y="364" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Installer ou retirer une application</text>
  <text x="520" y="385" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Sauvegarde ou suppression d'une base, niveau de log, purge</text>
  <text x="520" y="406" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Import de paquet, paquet de modifications, promotion</text>
  <text x="520" y="427" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· Approbation des étapes qui touchent le serveur</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'espace de travail</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans le sélecteur d'applications</text>
  <line x1="200" y1="97.0" x2="254" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tous les éditeurs</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connecteurs, écrans, menus…</text>
  <line x1="200" y1="217.0" x2="254" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exploiter en lecture</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tâches modifiées avec nomaflow:edit</text>
  <line x1="200" y1="317.0" x2="436" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="20" y="410" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="425" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pas d'Administrer</text>
  <text x="30" y="438" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les pages du superutilisateur</text>
  <line x1="200" y1="427.0" x2="254" y2="415" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La permission</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Autres accès → Liberty Next</text>
  <line x1="1000" y1="117.0" x2="616" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ou le rôle prédéfini</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Développeur Liberty</text>
  <line x1="1000" y1="217.0" x2="946" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refusé au développeur</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">403, rien n'est écrit</text>
  <line x1="1000" y1="347.0" x2="666" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accv-arrow)"/>
</svg>

---

## Ce qu'ouvre un développeur \{#opens\}

L'espace de travail figure dans le sélecteur d'applications comme pour un superutilisateur, sans **Administrer** :

| Dossier | Pages |
|---|---|
| **Vue d'ensemble** | Les applications et leurs pages, en lecture — installer ou retirer une application reste réservé au superutilisateur. |
| **Construire** | Studio, Nouvelle application (sa base et son pool compris), Interfaces, l'Assistant de création d'écran et les outils de construction de l'assistant. |
| **Données** | Connecteurs — requêtes, points d'accès, tests SQL et API, schémas des pools —, Dictionnaire. |
| **Écrans** | Écrans, Menus. |
| **Logique** | Services, Tests (comme avec `tests:edit`), règles de Notifications, IA. |
| **Analyse** | Tableaux de bord, Graphiques, modèles de l'Explorateur, Modèles de rapport. |
| **Exploiter** | En lecture : Résultats des tests, Surveillance (la vue en direct, la recherche dans le journal du serveur), Bases de données (la liste et les chiffres), Tâches — modifier une tâche demande `nomaflow:edit`. |
| **Déployer** | Intégrité, Paquet (la construction), Modifications, Historique. |
| **Documenter** | Référence développeur, Rapports de documentation, Notes de version, la référence de l'API. |

La référence développeur signale par `liberty:develop` les routes ouvertes à un développeur.

Un lien vers une page de l'espace que la personne ne peut pas ouvrir indique à qui elle est réservée : une page d'**Administrer** affiche *Superutilisateur requis*, toute autre page *Réservé à un développeur ou un superutilisateur*. **Tests** et **Résultats des tests** s'ouvrent aussi à qui détient un droit sur les tests (`tests:view`, `tests:run` ou `tests:edit`) — ces deux pages peuvent figurer dans le menu d'une application : voir [Tests → Accès](../tests.md#access).

---

## Ce qui reste au superutilisateur \{#superuser\}

| Domaine | Réservé au superutilisateur |
|---|---|
| **Administrer** | Paramètres App, Pools, Accès, Thème. |
| Applications | L'installation ou le retrait d'une application. |
| Bases de données | La sauvegarde ou la suppression d'une base. |
| Serveur | Le changement de niveau de journalisation, l'export du journal, une purge de rétention, la consommation de l'IA. |
| Livraison | L'import d'un paquet, l'application d'un paquet de modifications (et de ses étapes postérieures), la promotion vers une autre instance. |
| Tâches | L'approbation des étapes de tâche qui touchent le serveur — voir [Administration de Nomaflow](../../../nomaflow/administration.md#permissions). |

**Les bases propres à Liberty.** Les pools qui portent les données du framework — comptes et rôles, exécutions et approbations des tâches, paquets de modifications, vues enregistrées, boîte de réception, consommation de l'IA, plans de bascule — restent hors de portée d'un développeur : le test SQL, la structure d'une table, une interface (source ou cible), les schémas d'un pool, l'analyse du dictionnaire, un modèle de l'Explorateur, les colonnes d'un rapport, l'Assistant de création d'écran et les outils de construction de l'assistant les refusent (*403*), et la page Interfaces ne les présente pas. Un connecteur sur l'un d'eux n'est ni ajouté, ni modifié, ni supprimé, et **Nouvelle application** ne s'y crée pas. Sur les pools métier, le test SQL reste en lecture et en écriture.

**Les secrets.** Ce qui s'affiche pour un développeur ne contient jamais les secrets du serveur : les pools sans leurs mots de passe, le secret d'un connecteur API sous forme de référence, et l'historique des paramètres App, des pools, des comptes, du thème et des rôles, ni listé ni restauré. Une modification ne peut pas introduire de nouvelle référence `${VAR}` à l'environnement du serveur : c'est au superutilisateur de les écrire. Un connecteur API qu'un développeur fait pointer vers un autre serveur ne garde aucun des secrets du précédent — voir [Connecteurs](../../connectors.md).

Une modification refusée pour ces raisons n'écrit rien : la configuration reste en l'état et la réponse est un *403*.

---

## Attribution \{#given\}

- **Par son nom seulement.** L'**Accès complet** — un rôle qui détient `*` — ne fait pas un développeur : construire les applications est un rôle à part, donné délibérément.
- **Un refus l'emporte.** Une règle *Refuser* sur `liberty:develop` dans **Autres accès** la retire, quoi que donne un autre rôle.
- **Un superutilisateur est développeur** — et garde **Administrer**.

Un développeur a en général aussi besoin de `nomaflow:edit` pour modifier les tâches, de `tests:edit` pour écrire les tests et d'`ai:chat` pour l'assistant : le rôle prédéfini ci-dessous les réunit.

---

## Le rôle Développeur Liberty \{#role\}

**Développeur Liberty** (`liberty_developer`) est le rôle prédéfini propre à Liberty Next, proposé sur toute installation dans **Ajouter un rôle prédéfini…** — voir [Rôles prédéfinis](./roles-and-permissions.md#predefined). Il donne :

| Droit | Usage |
|---|---|
| `liberty:develop` | L'espace de travail Liberty Next sans Administrer. |
| `nomaflow:edit`, `tests:edit` | La modification des tâches et l'écriture des tests. |
| `ai:chat` | L'assistant. |
| Les menus de NomaSX1, NomaJDE, NomaUBL et Nomaflow, en **Lecture** | La lecture des applications sur lesquelles il construit — leurs écrans et leurs pages, jamais ce qui agit : redémarrer une instance, lire l'INI JD Edwards, modifier la configuration de NomaUBL. |

NomaHub et Fichiers, qui ont leurs propres droits, ainsi que la démonstration facultative, n'en font pas partie. Comme tout rôle prédéfini, il [suit la livraison](./roles-and-permissions.md#follow).

---

## Suite

- [Rôles et permissions](./roles-and-permissions.md) — les onglets d'un rôle, les rôles prédéfinis.
- [Vérifier un utilisateur](./check-a-user.md) — ce que donne le menu d'un développeur, entrée par entrée.
- [L'espace de travail Liberty Next](../../configuration/settings-ui.md) — les pages de l'espace de travail.
