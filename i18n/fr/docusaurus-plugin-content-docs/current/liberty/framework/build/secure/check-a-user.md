---
title: Vérifier un utilisateur
description: "Liberty Next → Administrer → Accès → Vérifier un utilisateur : une personne et une application, son menu tel qu'elle le verra, chaque entrée indiquant si elle fonctionne en lecture ou en lecture et modification, ce qui manque en clair, et lequel de ses rôles la donne."
keywords: [Liberty Next, Accès, vérifier un utilisateur, permissions, rôles, menu, fonctionne, lecture, lecture et modification, permission manquante, diagnostic]
---

# Vérifier un utilisateur

**Vérifier un utilisateur** répond à la question qui suit chaque modification de rôle : *que peut réellement utiliser cette personne ?* Une fois la personne et l'application choisies, son menu s'affiche tel qu'elle le verra, chaque entrée indiquant si elle fonctionne, à quel niveau, ce qui manque le cas échéant, et lequel de ses rôles la donne.

Accès : **Liberty Next → Administrer → Accès → Vérifier un utilisateur**, troisième vue de la page à côté d'**Utilisateurs** et de **Rôles**.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="acck-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="acck-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="acck-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="acck-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="428" rx="14" fill="url(#acck-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Accès</text>
  <rect x="240.0" y="62" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250.0" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Utilisateurs</text>
  <text x="278.0" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les comptes, leurs rôles et attributs</text>
  <rect x="523.3333333333333" y="62" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="533.3333333333333" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#a855f7" strokeWidth="1"/>
  <text x="561.3333333333333" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rôles</text>
  <text x="561.3333333333333" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce que chaque rôle peut ouvrir et les données qu'il voit</text>
  <rect x="806.6666666666666" y="62" width="273.3333333333333" height="38" rx="8" fill="rgba(168,85,247,0.10)" stroke="#4ade80" strokeWidth="1.2"/>
  <rect x="816.6666666666666" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="844.6666666666666" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier un utilisateur</text>
  <text x="844.6666666666666" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce qu'une personne peut utiliser, entrée par entrée</text>
  <text x="240" y="129" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Utilisateur</text>
  <rect x="306.52" y="114" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="316.52" y="128.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">jsmith  John Smith  ▾</text>
  <rect x="486.52" y="116" width="79" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="526.02" y="128.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager</text>
  <rect x="571.52" y="116" width="46" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="594.52" y="128.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">reader</text>
  <text x="890" y="129" fill="#94a3b8" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">Application</text>
  <rect x="900" y="114" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="910" y="128.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">crm  Ventes  ▾</text>
  <rect x="240" y="150" width="560" height="278" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="170" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QUE JOHN SMITH VOIT DANS VENTES</text>
  <text x="420" y="170" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CET UTILISATEUR PEUT-IL S'EN SERVIR</text>
  <text x="640" y="170" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DONNÉ PAR</text>
  <line x1="240" y1="178" x2="800" y2="178" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="199" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ventes</text>
  <text x="640" y="199" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace"></text>
  <line x1="240" y1="210" x2="800" y2="210" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="229" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Clients</text>
  <rect x="420" y="217" width="177" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="508.5" y="228.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne · lecture et modification</text>
  <text x="640" y="229" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sales_manager</text>
  <line x1="240" y1="240" x2="800" y2="240" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="259" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Commandes</text>
  <rect x="420" y="247" width="177" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="508.5" y="258.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne · lecture et modification</text>
  <text x="640" y="259" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sales_manager</text>
  <line x1="240" y1="270" x2="800" y2="270" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="289" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Synthèse des ventes</text>
  <rect x="420" y="277" width="177" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="508.5" y="288.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚠ affiché, ne peut pas lire KPI ventes</text>
  <text x="640" y="289" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sales_manager</text>
  <line x1="240" y1="300" x2="800" y2="300" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="319" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Paramétrage</text>
  <text x="640" y="319" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace"></text>
  <line x1="240" y1="330" x2="800" y2="330" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241" y="330" width="558" height="30" fill="rgba(74,158,255,0.10)"/>
  <text x="270" y="349" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Commerciaux</text>
  <rect x="420" y="337" width="198" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="519.0" y="348.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne · lecture, pas de modification</text>
  <text x="640" y="349" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">reader</text>
  <line x1="240" y1="360" x2="800" y2="360" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="380" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Listes de prix · Tâches</text>
  <rect x="650" y="368" width="140" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="720.0" y="379.2" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">absent du menu de cet utilisateur</text>
  <rect x="812" y="150" width="268" height="278" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="826" y="174" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Commerciaux</text>
  <text x="826" y="190" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">screen · sales_reps</text>
  <rect x="826" y="198" width="198" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="925.0" y="209.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne · lecture, pas de modification</text>
  <text x="826" y="236" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">✓ S'ouvre et se lit</text>
  <text x="826" y="254" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">✗ Commerciaux (sales_reps_update)</text>
  <text x="826" y="272" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">✗ Commerciaux (sales_reps_insert)</text>
  <line x1="826" y1="290" x2="1066" y2="290" stroke="#1f2937" strokeWidth="1"/>
  <text x="826" y="308" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Pour donner plus, ouvrez le rôle et</text>
  <text x="826" y="322" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">passez l'entrée en Lecture et modification :</text>
  <text x="826" y="338" fill="#4a9eff" fontSize="8.5" fontFamily="ui-monospace, monospace">reader</text>
  <rect x="20" y="106" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="121" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La personne</text>
  <text x="30" y="134" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses rôles : un clic en ouvre un</text>
  <line x1="200" y1="123.0" x2="306.52" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Son menu, tel qu'il le voit</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dossiers et entrées</text>
  <line x1="200" y1="217.0" x2="282" y2="225" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Il manque quelque chose</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dit en clair</text>
  <line x1="200" y1="297.0" x2="440" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Absent de son menu</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">entrées masquées, sur une ligne</text>
  <line x1="200" y1="397.0" x2="262" y2="376" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="106" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="121" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'application</text>
  <text x="1130" y="134" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un menu à la fois</text>
  <line x1="1120" y1="123.0" x2="1080" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quel rôle la donne</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modification d'abord</text>
  <line x1="1120" y1="217.0" x2="690" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une entrée expliquée</text>
  <text x="1130" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qui fonctionne, ce qui manque</text>
  <line x1="1120" y1="297.0" x2="1060" y2="254" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
  <rect x="1120" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le rôle à ouvrir</text>
  <text x="1130" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pour donner plus</text>
  <line x1="1120" y1="377.0" x2="872" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acck-arrow)"/>
</svg>

---

## Choisir une personne et une application \{#pick\}

| Champ | Rôle |
|---|---|
| **Utilisateur** | La personne, choisie par son nom ou son identifiant. Ses rôles s'affichent à côté, chacun sous forme de lien qui ouvre le rôle dans **Rôles** ; un compte désactivé porte la mention *inactif*. |
| **Application** | L'application dont le menu est vérifié — une à la fois. |

Tant que les deux ne sont pas choisis, la page indique *Choisissez un utilisateur et une application : son menu s'affiche tel qu'il le verra, chaque entrée disant si elle fonctionne et quel rôle la donne.* Pour un superutilisateur, elle indique *Un superutilisateur : tout fonctionne.*

La réponse vient du serveur : le menu présenté à la personne quand elle se connecte et les permissions dont chaque entrée a besoin, contrôlées avec ses rôles — rien n'est déduit dans le navigateur.

---

## Le menu de la personne \{#menu\}

Le tableau **Ce que … voit dans …** liste les dossiers et entrées du menu de la personne, dans l'ordre du menu.

| Colonne | Contenu |
|---|---|
| L'entrée | Son libellé, sous son dossier. |
| **Cet utilisateur peut-il s'en servir** | *fonctionne · lecture*, *fonctionne · lecture et modification*, *fonctionne · lecture, pas de modification* (l'entrée s'ouvre, ses modifications sont refusées), ou *affiché, ne peut pas lire …* quand l'entrée figure au menu mais qu'une partie de ce qu'elle lit est refusée — le premier élément manquant est nommé. Un dossier qui ne contient que d'autres entrées n'affiche rien en propre. |
| **Donné par** | Les rôles qui donnent l'entrée, ceux qui la donnent en **Lecture et modification** d'abord. |

Les entrées absentes du menu de la personne sont regroupées sur une ligne en fin de tableau, avec la mention *absent du menu de cet utilisateur* : une entrée masquée par un rôle, ou qu'aucun rôle ne donne.

---

## Le détail d'une entrée \{#detail\}

Un clic sur une entrée l'ouvre à côté du tableau : son libellé, son type et son identifiant (`screen · sales_reps`), son verdict, puis ligne par ligne :

- *S'ouvre et se lit* quand elle s'ouvre ;
- en vert, ce que la personne peut modifier par elle ;
- en rouge, ce qu'elle ne peut pas lire ; en orange, ce qu'elle ne peut pas modifier — chaque élément en clair : l'écran et sa requête (`Commerciaux (sales_reps_update)`), le libellé d'un point d'accès, la description d'une fonction.

Quand quelque chose manque, *Pour donner plus, ouvrez le rôle et passez l'entrée en Lecture et modification :* nomme les rôles à ouvrir — un clic en ouvre un dans **Rôles**.

---

## Cas d'usage \{#uses\}

| Situation | Ce qu'affiche Vérifier un utilisateur |
|---|---|
| Une personne signale un écran absent | Si l'entrée figure dans son menu et, sinon, qu'elle se trouve sur la ligne *absent du menu de cet utilisateur*. |
| Une personne ouvre un écran mais ne peut pas enregistrer | *fonctionne · lecture, pas de modification*, avec les modifications refusées en orange et le rôle à passer en **Lecture et modification**. |
| Un écran s'ouvre vide ou une liste reste blanche | *affiché, ne peut pas lire …*, avec la requête, le point d'accès ou la fonction refusés. |
| Deux rôles se recouvrent | **Donné par**, pour savoir quel rôle donne réellement une entrée. |

Une modification de rôle atteint une personne connectée au renouvellement de sa session — dans l'heure, ou aussitôt après une déconnexion et une reconnexion —, alors que Vérifier un utilisateur présente le nouvel état immédiatement.

---

## Suite

- [Rôles et permissions](./roles-and-permissions.md) — les menus, les autres accès et le périmètre de données d'un rôle.
- [Utilisateurs](./users.md) — donner ou retirer un rôle.
