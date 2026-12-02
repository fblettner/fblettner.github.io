---
title: Hubs, serveurs et grappes
description: "NomaHub → Hubs : les hubs NomaUBL administrés par Liberty (adresse et jeton d'administrateur), le hub choisi, les serveurs d'un hub (Serveurs : nom de ce serveur, hubs des autres serveurs), les grappes — l'environnement principal, la synchronisation de ses réglages vers les autres serveurs, le serveur qui exécute les tâches planifiées."
keywords: [NomaHub, NomaUBL, hub, jeton d'administrateur, serveurs, grappe, principal, synchronisation, tâches planifiées, Exécuter les tâches ici, Liberty]
---

# Hubs, serveurs et grappes

Un **hub** est un serveur NomaUBL qui fait fonctionner plusieurs environnements derrière une seule adresse (`https://srv-a:8100/prod/`, `https://srv-a:8100/test/`). Liberty l'administre avec le **jeton d'administrateur** du hub, jamais avec le compte d'un environnement : le hub agit sur tout le serveur. Quand le client exploite NomaUBL sur plusieurs serveurs, un hub administre les hubs des autres, et les environnements d'un même nom sur ces serveurs forment une **grappe**.

Accès : **NomaHub → Hubs** pour les hubs ; **NomaHub → NomaUBL → Serveurs** pour les serveurs d'un hub.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 340" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhhub-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhhub-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhhub-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhhub-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="300" rx="14" fill="url(#nhhub-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <rect x="760" y="32" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="791.0" y="46.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Serveurs</text>
  <rect x="828" y="32" width="132" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="894.0" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvel environnement</text>
  <rect x="240" y="70" width="190" height="150" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="88" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ce serveur · srv-a</text>
  <rect x="248" y="96" width="174" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="113" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="370" y="101" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="394.5" y="111.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <rect x="248" y="126" width="174" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="143" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">test</text>
  <rect x="370" y="131" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="394.5" y="141.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <text x="250" y="172" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">srv-b · 2026.12.02.1</text>
  <rect x="248" y="180" width="174" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="197" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="370" y="185" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="394.5" y="195.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <rect x="442" y="70" width="518" height="230" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="90" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs</text>
  <text x="456" y="106" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les serveurs de la grappe vus par ce hub.</text>
  <text x="456" y="126" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE SERVEUR · 2026.12.02.1</text>
  <text x="456" y="144" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM DE CE SERVEUR</text>
  <rect x="456" y="150" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="164.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="456" y="194" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">AUTRES SERVEURS · 1</text>
  <rect x="830" y="180" width="117" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="888.5" y="193.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un serveur</text>
  <rect x="456" y="206" width="490" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="536" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADRESSE</text>
  <text x="686" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="776" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="866" y="220.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="456" y="232" width="490" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">srv-b</text>
  <text x="536" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-b:9000</text>
  <text x="686" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026.12.02.1</text>
  <rect x="776" y="237.0" width="56" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="804.0" y="248.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">connecté</text>
  <text x="866" y="248.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Modifier · Retirer</text>
  <text x="456" y="284" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Jeton vide en modification : celui du hub est gardé.</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Par serveur</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">celui-ci, puis les autres</text>
  <line x1="200" y1="107.0" x2="250" y2="88" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un autre serveur</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">joint par ce hub</text>
  <line x1="200" y1="217.0" x2="250" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre ce panneau</text>
  <line x1="1000" y1="107.0" x2="780" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom de ce serveur</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">montré aux autres</text>
  <line x1="1000" y1="177.0" x2="656" y2="161" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Hubs des autres serveurs</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">adresse, jeton, certificat</text>
  <line x1="1000" y1="247.0" x2="940" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhhub-arrow)"/>
</svg>

---

## Les hubs connus de Liberty \{#hubs\}

**NomaHub → Hubs** présente les hubs, chacun étant un environnement de NomaHub. C'est le [formulaire des environnements](./application-environments.md#form), sur l'unique partie du hub, **Hub NomaUBL**, présentée en deux étapes :

| Étape | Contenu |
|---|---|
| **Serveur** | Le type *Serveur HTTP (une API)*, l'**Hôte**, le **Port** et le **Chemin de base** du hub — l'adresse servie par `nomaubl.sh hub start`. |
| **Compte** | Le jeton d'administrateur du hub, affiché par `nomaubl.sh hub token` sur ce serveur. Il agit sur tout le serveur. |

**Tester la connexion** vérifie l'adresse avant l'enregistrement.

Le premier hub est celui de NomaHub ; **Ajouter un environnement** en ajoute un autre, sous un nom propre. L'enregistrement écrit le pool du hub — jeton chiffré — et recharge Liberty. Le hub de travail se choisit dans la liste des environnements, sous la liste des applications : la page **NomaUBL** suit le hub choisi, alors que la [Vue d'ensemble](./overview.md#overview) et les [Licences](./licences.md) lisent tous les hubs à la fois.

:::info[Version de NomaUBL]
Les serveurs multiples et les grappes demandent un hub NomaUBL 2026.11.30.1 ou ultérieur ; un hub plus ancien ne montre que son propre serveur.
:::

---

## Les serveurs d'un hub \{#servers\}

**Serveurs**, dans l'en-tête de la [page NomaUBL](./nomaubl-environments.md), présente les serveurs de la grappe vus par ce hub. La liste des environnements de cette page les regroupe alors par serveur : ce serveur d'abord, puis chaque autre serveur avec sa version (*autre version* quand elle diffère de celle-ci), ou la raison pour laquelle il ne répond pas. Toute action sur l'environnement d'un autre serveur — démarrage, arrêt, redémarrage, mise à jour, réglages de démarrage, journal, création — passe par ce hub.

| Partie | Contenu |
|---|---|
| **Nom de ce serveur** | Le nom montré aux autres serveurs ; vide, son nom d'hôte. **Annuler** / **Enregistrer** dans l'en-tête de la page. |
| **Autres serveurs** | Une ligne par serveur : son nom, l'adresse de son hub (*certificat non vérifié* le cas échéant), sa version, son état — *connecté*, *jeton refusé*, *injoignable* —, **Modifier** et **Retirer**. |
| **Ajouter un serveur** | Une boîte de dialogue : **Nom**, **Adresse de son hub**, **Son jeton d'administrateur**, **Vérifier son certificat**. |

Le jeton est conservé par le hub, chiffré — jamais par Liberty. En modification, un jeton laissé vide conserve celui que détient le hub. **Retirer** met fin à l'administration de ce serveur : rien ne change sur celui-ci.

---

## Les grappes \{#clusters\}

Une **grappe** réunit les environnements d'un même nom — `prod` sur `srv-a` et sur `srv-b` — sur des serveurs qui se connaissent. L'un d'eux en est le **principal** : ses réglages font référence.

### Le principal \{#primary\}

Un environnement devient principal dans ses réglages de démarrage (**Principal de sa grappe**, sur la [page NomaUBL](./nomaubl-environments.md#start-settings)). Sa section **Grappe** affiche alors l'étiquette **Principal** et, tant qu'il est démarré, **Synchroniser…**. Un environnement qui a reçu une synchronisation en indique l'origine et la date (*Réglages de srv-a · 2026-12-02 06:10*).

### Synchronisation des réglages \{#sync\}

**Synchroniser…** demande d'abord à chaque autre serveur ce qu'il recevrait, et le présente serveur par serveur (un choix segmenté quand ils sont plusieurs) :

- un résumé — modifiés, nouveaux, identiques, seulement là-bas ; fichiers modifiés et nouveaux ;
- une ligne par élément — sa nature (fichier, document, modèle PDF, formulaire de saisie, liste, règle de notification, synthèse, renvoi automatique, contrôle du cycle de vie, réglages, connecteur, analyse, tableau de bord), son nom, son état (*nouveau*, *modifié*, *identique*, *seulement là-bas*, *ignoré*) et le nombre de champs qui diffèrent ;
- une ligne se déplie sur ses différences champ par champ : clé, changement, valeur sur ce serveur, valeur du principal.

Les secrets, les chemins, la licence et les tâches lancées sur chaque serveur ne sont jamais transmis ; ce qui n'existe que sur un serveur y reste. **Appliquer sur n serveur(s)** demande confirmation — les réglages du principal remplacent ceux des serveurs cités, après conservation d'une version de chaque fichier —, puis affiche le résultat ligne par ligne. Les tâches de ces serveurs relisent aussitôt leurs réglages.

### Les tâches planifiées sur un seul serveur \{#jobs\}

Quand plusieurs serveurs partagent une même base, les tâches planifiées s'exécutent sur l'un d'eux. La section **Grappe** de l'environnement l'indique : **Exécute les tâches**, ou le serveur qui les exécute, avec **Exécuter les tâches ici** (pour un environnement démarré). Le transfert demande confirmation : les tâches planifiées et les commandes de relève passent sur ce serveur, l'autre cesse de les lancer à son prochain contrôle, et une exécution en cours là-bas va à son terme.

Côté NomaUBL, voir [Plusieurs serveurs](../../nomaubl/installation/hub.md#servers), [Mêmes paramètres sur chaque serveur](../../nomaubl/installation/hub.md#sync) et [Traitements planifiés sur un seul serveur](../../nomaubl/installation/hub.md#one-server).

---

## Accès \{#access\}

**Hubs** est réservé à un superutilisateur : les hubs sont des pools de Liberty. **Serveurs**, **Synchroniser…** et **Exécuter les tâches ici** sont ouverts au rôle **Administrateur des installations**.

---

## Conseils & bonnes pratiques \{#tips\}

- **Un seul hub par serveur suffit** : ajouter les autres serveurs dans **Serveurs** d'un même hub plutôt qu'en hubs distincts, pour que chaque serveur n'apparaisse qu'une fois et que ses grappes soient vues en entier.
- **Lire l'aperçu avant d'appliquer** : une ligne *seulement là-bas* est un réglage absent du principal — il reste en place, mais signale que les serveurs ont divergé.
- **Garder les serveurs à la même version** : une grappe sur deux versions reste signalée dans la Vue d'ensemble jusqu'à leur alignement.

---

## Voir aussi

- [NomaHub](./overview.md)
- [Environnements NomaUBL](./nomaubl-environments.md)
- [Hub NomaUBL](../../nomaubl/installation/hub.md)
