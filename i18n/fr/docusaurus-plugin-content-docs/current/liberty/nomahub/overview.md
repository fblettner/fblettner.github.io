---
title: NomaHub
description: "NomaHub pilote depuis Liberty les installations avec lesquelles Liberty travaille : les hubs NomaUBL, leurs serveurs et leurs grappes, les environnements NomaUBL (démarrage, arrêt, redémarrage, mise à jour, Tout redémarrer / Tout mettre à jour), les environnements de chaque application (JD Edwards, NomaSX1, NomaJDE) et les clés de licence prises dans NomaLMS."
keywords: [NomaHub, Liberty, NomaUBL, hub, environnements, serveurs, grappe, Tout redémarrer, Tout mettre à jour, JD Edwards, AIS, Server Manager, NomaLMS, licence, administration]
---

# NomaHub

**NomaHub** pilote depuis Liberty les installations avec lesquelles Liberty travaille. Le **hub** de NomaUBL — un serveur NomaUBL qui fait fonctionner plusieurs environnements derrière une seule adresse — s'administre d'ici : ses environnements sont créés, démarrés, arrêtés, redémarrés et mis à jour, leurs journaux consultés, et les autres serveurs du client sont joints à travers lui. Les environnements des autres applications — une base JD Edwards avec son serveur AIS et son Server Manager, la base propre d'une application — se règlent chacun dans un seul formulaire, et les clés de licence sont prises dans NomaLMS à la demande.

NomaHub est un outil d'administration : il n'est pas soumis à licence et s'adresse aux détenteurs de son rôle prédéfini, **Administrateur des installations**. Il s'ouvre depuis le sélecteur d'applications, sous **Administration**. Un superutilisateur l'installe depuis **Liberty Next → Vue d'ensemble** : sa carte, **NomaHub**, sous *Applications disponibles*, ouvre sa page — ce qu'il apporte, ce qu'il lui faut — et **Installer** l'ajoute (voir [La page d'une application](../framework/studio.md#app-page)).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 438" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhov-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhov-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhov-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhov-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="406" rx="14" fill="url(#nhov-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Tous les hubs, serveurs et grappes sous la main — démarrer, arrêter, redémarrer, ouvrir.</text>
  <text x="960" y="46" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">↻  Mis à jour à 10:12</text>
  <rect x="240.0" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="96" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="250.0" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVEURS</text>
  <text x="250.0" y="121" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">2 hub(s)</text>
  <rect x="385.6" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="395.6" y="96" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <text x="395.6" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉMARRÉS</text>
  <rect x="531.2" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="541.2" y="96" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="541.2" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ARRÊTÉS</text>
  <rect x="676.8" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="686.8" y="96" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="686.8" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRAPPES</text>
  <text x="686.8" y="121" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">tout va bien</text>
  <rect x="822.4" y="76" width="137.6" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="832.4" y="96" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="832.4" y="110" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">À REGARDER</text>
  <rect x="240" y="138" width="720" height="72" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="156" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">À REGARDER</text>
  <circle cx="256" cy="175" r="3.5" fill="#fb923c"/>
  <text x="266" y="178" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">test · srv-b est démarré, mais ne se choisit pas dans NomaUBL.</text>
  <text x="586.48" y="178" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">Attacher</text>
  <circle cx="256" cy="195" r="3.5" fill="#4a9eff"/>
  <text x="266" y="198" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">train a été démarré hors du hub (nomaubl.sh start) : le hub n'y touche pas.</text>
  <text x="240" y="240" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ENVIRONNEMENTS · 5</text>
  <rect x="470" y="226" width="97" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="518.5" y="240.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout redémarrer</text>
  <rect x="573" y="226" width="112" height="22" rx="5" fill="url(#nhov-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="629.0" y="240.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout mettre à jour</text>
  <rect x="691" y="226" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="701" y="240.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Chercher un environnement…</text>
  <rect x="847" y="226" width="103" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="848" y="227" width="52" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="874.0" y="240.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Cartes</text>
  <line x1="901" y1="231" x2="901" y2="243" stroke="#334155" strokeWidth="1"/>
  <text x="925.5" y="240.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Liste</text>
  <text x="240" y="270" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="276" y="270" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.02.1 · https://srv-a:8100</text>
  <rect x="240.0" y="280" width="234.66666666666666" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252.0" y="300" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="411.34666666666664" y="288" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="436.84666666666664" y="299.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <text x="252.0" y="320" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/prod/</text>
  <rect x="252.0" y="330" width="75" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="289.5" y="341.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">dans Liberty</text>
  <rect x="333.0" y="330" width="60" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="363.0" y="341.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Principal</text>
  <rect x="252.0" y="354" width="69" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="286.5" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Redémarrer</text>
  <rect x="325.0" y="354" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="352.5" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <rect x="384.0" y="354" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="409.0" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir</text>
  <text x="462.66666666666663" y="384" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Journal et réglages</text>
  <rect x="482.66666666666663" y="280" width="234.66666666666666" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="494.66666666666663" y="300" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <rect x="654.0133333333332" y="288" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="679.5133333333332" y="299.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <text x="494.66666666666663" y="320" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/test/</text>
  <rect x="494.66666666666663" y="330" width="89" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="539.1666666666666" y="341.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">hors de Liberty</text>
  <rect x="494.66666666666663" y="354" width="69" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="529.1666666666666" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Redémarrer</text>
  <rect x="567.6666666666666" y="354" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="595.1666666666666" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <rect x="626.6666666666666" y="354" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="651.6666666666666" y="367.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir</text>
  <text x="705.3333333333333" y="384" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Journal et réglages</text>
  <rect x="725.3333333333333" y="280" width="234.66666666666666" height="112" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="737.3333333333333" y="300" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">train</text>
  <rect x="877.6399999999999" y="288" width="70" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="912.6399999999999" y="299.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">hors du hub</text>
  <text x="737.3333333333333" y="320" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/train/</text>
  <rect x="737.3333333333333" y="330" width="89" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="781.8333333333333" y="341.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">hors de Liberty</text>
  <text x="947.9999999999999" y="384" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Journal et réglages</text>
  <text x="240" y="414" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">srv-b · 2 environnements…</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cinq chiffres</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">serveurs, démarrés, arrêtés…</text>
  <line x1="200" y1="97.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À regarder</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le plus grave d'abord, et sa solution</text>
  <line x1="200" y1="177.0" x2="252" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une carte par environnement</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">groupées par serveur</text>
  <line x1="200" y1="347.0" x2="240" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tout redémarrer · mettre à jour</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les environnements affichés</text>
  <line x1="1000" y1="217.0" x2="550" y2="237" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cartes ou liste</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une liste au-delà de douze</text>
  <line x1="1000" y1="267.0" x2="905" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
  <rect x="1000" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Journal et réglages</text>
  <text x="1010" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre la page NomaUBL</text>
  <line x1="1000" y1="357.0" x2="940" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhov-arrow)"/>
</svg>

---

## Le menu \{#menu\}

| Entrée | Rôle |
|---|---|
| **Vue d'ensemble** | Tous les hubs, serveurs et grappes, ce qui demande attention, et chaque environnement avec Démarrer / Arrêter / Redémarrer / Ouvrir — cette page. |
| **Hubs** | Les hubs administrés par Liberty : l'adresse et le jeton d'administrateur de chacun. Voir [Hubs, serveurs et grappes](./hubs.md). |
| **NomaUBL** | Les environnements NomaUBL du hub choisi : créés, démarrés, arrêtés, mis à jour, attachés à Liberty. Voir [Environnements NomaUBL](./nomaubl-environments.md). |
| **JD Edwards** | Les environnements JD Edwards — base, serveur AIS, Server Manager — que choisissent les utilisateurs. Voir [Environnements des applications](./application-environments.md). |
| **NomaSX1**, **NomaJDE** | La base propre de chaque application. Voir [Environnements des applications](./application-environments.md#own-database). |
| **Licences** | Les clés de licence prises dans NomaLMS : celle de Liberty et celle de chaque environnement NomaUBL. Voir [Licences](./licences.md). |

Les entrées **NomaUBL**, **JD Edwards**, **NomaSX1** et **NomaJDE** suivent la licence : chacune n'apparaît que si l'application qu'elle sert fait partie de l'installation (JD Edwards dès que NomaSX1 ou NomaJDE en fait partie).

---

## La page Vue d'ensemble \{#overview\}

La **Vue d'ensemble** lit en une fois tous les hubs connus de Liberty, quel que soit leur nombre. Chaque serveur n'y figure qu'une fois : le serveur propre d'un hub, puis les autres serveurs que ce hub administre ; un serveur joint par son propre hub n'est pas répété sous un autre hub. Un hub ou un serveur qui ne répond pas est signalé avec la raison, et les autres sont lus malgré tout.

### Les chiffres \{#figures\}

| Chiffre | Contenu |
|---|---|
| **Serveurs** | Le nombre de serveurs lus ; en dessous, combien ne répondent pas, ou le nombre de hubs. |
| **Démarrés** · **Arrêtés** | Les environnements dans chaque état. |
| **Grappes** | Les environnements d'un même nom sur plusieurs serveurs ; en dessous, combien sont à regarder, ou *tout va bien*. |
| **À regarder** | Le nombre de lignes du panneau **À regarder** (hors lignes d'information). |

### À regarder \{#to-look-at\}

Le panneau recense ce qui demande attention, le plus grave en premier, chaque ligne avec sa solution :

| Ligne | Couleur | Solution |
|---|---|---|
| Un hub, ou un serveur, ne répond pas | rouge | **Gérer** (les hubs) ou **Serveurs** (les serveurs du hub). |
| Une grappe en désordre — pas de principal, plusieurs principaux, arrêtée sur un serveur, aucun serveur pour les tâches planifiées | rouge | **Gérer** : la page des environnements, sur le principal de la grappe. |
| Les serveurs d'une grappe à des versions différentes, ou jamais synchronisés | orange | **Gérer**. |
| Un environnement démarré, mais que les utilisateurs ne peuvent pas choisir dans NomaUBL | orange | **Attacher**. Seul le principal d'une grappe a vocation à être attaché. |
| Un environnement choisi dans NomaUBL, mais arrêté | rouge | **Démarrer**. |
| Un environnement démarré hors du hub (`nomaubl.sh start`) | bleu | Rien : le hub n'y touche pas. |

Au-delà de trois environnements dans le même cas, une seule ligne cite les premiers et **Liste** les affiche tous. Huit lignes sont visibles ; **n de plus…** déplie la suite.

### Grappes \{#clusters\}

Une **grappe** réunit les environnements d'un même nom sur plusieurs serveurs qui se connaissent. Le panneau indique pour chacune :

| Colonne | Contenu |
|---|---|
| **Grappe** | Son nom. |
| **Serveurs** | Une étiquette par serveur, avec le principal et les serveurs arrêtés. |
| **Tâches planifiées** | Le serveur qui les exécute, ou *chaque serveur lance les siennes*. |
| **Dernière synchronisation** | La date de la dernière synchronisation depuis le principal, ou *jamais*. |
| **État** | *en ordre*, ou le premier problème trouvé (les autres au survol). |

**Gérer** ouvre le principal de la grappe sur la [page NomaUBL](./nomaubl-environments.md). Le fonctionnement des grappes : [Hubs, serveurs et grappes](./hubs.md#clusters).

### Environnements \{#environments\}

Les environnements s'affichent en **cartes** regroupées par serveur — nom, version et adresse du serveur au-dessus de ses cartes —, les environnements démarrés d'abord. Au-delà de douze, ou avec **Liste**, ils forment une seule liste à rechercher, regrouper, filtrer et exporter (colonnes *Serveur*, *Environnement*, *État*, *Grappe*, *Liberty*, *Adresse*, *Hub*). **Chercher un environnement ou un serveur…** restreint l'une et l'autre.

Chaque carte ou ligne donne l'adresse de l'environnement, s'il est **dans Liberty** (attaché à NomaUBL) ou non, ses marques **Principal** et **exécute les tâches**, et ses actions : **Démarrer** pour un environnement arrêté, **Redémarrer** et **Arrêter** pour un environnement démarré, **Ouvrir** (son NomaUBL dans un nouvel onglet) et **Journal et réglages**, qui ouvre la [page NomaUBL](./nomaubl-environments.md) sur lui. Arrêter et Redémarrer demandent confirmation : les utilisateurs de l'environnement sont coupés. Un environnement démarré hors du hub ne propose aucune de ces actions.

### Tout redémarrer · Tout mettre à jour \{#all\}

**Tout redémarrer** et **Tout mettre à jour**, au-dessus des environnements, s'appliquent à tous les environnements affichés — la recherche permet de les restreindre —, après confirmation :

- un environnement à la fois sur chaque serveur, les serveurs en parallèle ;
- une mise à jour arrête l'environnement, le met à jour vers la version déjà présente sur son serveur (après sauvegarde) et le redémarre ;
- les environnements arrêtés et ceux démarrés hors du hub sont laissés de côté, et signalés.

Un panneau suit l'opération, une ligne par environnement : *en attente*, *redémarrage…* / *mise à jour…*, *terminé* ou *en échec* avec sa durée, la version avant → après d'une mise à jour (pour un environnement du serveur du hub) et son **Journal**. **Arrêter après celui en cours** termine proprement : les environnements pas encore traités sont marqués *non exécuté*. La liste est relue à la fin.

### Applications dans Liberty \{#applications\}

En bas de page, un bouton par page d'application — **JD Edwards** avec son nombre d'environnements, **NomaSX1** et **NomaJDE** avec leur base propre — ouvre les [Environnements des applications](./application-environments.md).

Sans hub encore monté, la page propose **Monter un hub**, qui ouvre [Hubs](./hubs.md).

---

## Accès \{#access\}

| Qui | Quoi |
|---|---|
| **Administrateur des installations** (rôle prédéfini) | Toutes les pages de NomaHub : environnements démarrés, arrêtés, mis à jour, journaux consultés, clés de licence des environnements NomaUBL appliquées. |
| Un **superutilisateur** | En plus, ce que Liberty conserve lui-même : les hubs et les environnements des applications (leurs pools), l'attachement d'un environnement NomaUBL, la clé de licence de Liberty, l'enrôlement du serveur auprès de NomaLMS. |

Sans droits de superutilisateur, la Vue d'ensemble omet ce que conserve Liberty : les marques *dans Liberty*, les lignes sur l'attachement et les boutons des applications.

---

## Conseils & bonnes pratiques \{#tips\}

- **Commencer la journée par À regarder** : un environnement choisi par les utilisateurs mais arrêté est la première chose qu'ils remarqueront.
- **N'attacher que le principal** d'une grappe : les environnements des autres serveurs reçoivent ses réglages par [synchronisation](./hubs.md#sync).
- **Lancer Tout mettre à jour sur une liste restreinte** — le nom d'un serveur dans la recherche — pour mettre à jour un serveur à la fois.
- **Préférer Arrêter après celui en cours** à la fermeture de la page : aucun environnement ne reste à moitié mis à jour.

---

## Voir aussi

- [Hubs, serveurs et grappes](./hubs.md)
- [Environnements NomaUBL](./nomaubl-environments.md)
- [Environnements des applications](./application-environments.md)
- [Licences](./licences.md)
- [Hub NomaUBL](../../nomaubl/installation/hub.md) — le hub côté NomaUBL.
