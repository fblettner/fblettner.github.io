---
title: Fichiers
description: "Fichiers (nomafile) propose dans Liberty des dossiers du serveur — un disque ou un partage monté pour les fichiers — aux personnes qui s'en servent : glisser-déposer, aperçu, téléchargement, e-mail, signalement, envoi vers un autre système par un point d'accès API, commentaires, versions, activité ; dossiers choisis par leur nom, accès par rôle ou utilisateur, dépôt par API pour un autre système."
keywords: [Fichiers, nomafile, partage de fichiers, dossiers du serveur, glisser-déposer, aperçu, versions, commentaires, droits d'accès, Envoyer vers, point d'accès API, dépôt par API, entrée NomaUBL, Liberty]
---

# Fichiers

**Fichiers** met des dossiers du serveur — un disque ou un partage monté pour les fichiers, un volume Docker — à la disposition des personnes qui s'en servent, dans Liberty. Les utilisateurs ouvrent les dossiers auxquels ils ont accès, y déposent des fichiers ou des dossiers entiers, ouvrent sur place un PDF, une image ou un XML, téléchargent, envoient par e-mail, signalent un fichier à des collègues ou l'envoient vers un autre système. Chaque fichier conserve ses commentaires, ses versions et son activité ; un fichier supprimé peut être restauré.

Les fichiers restent sur le disque tels quels : un programme qui lit le dossier — l'entrée de NomaUBL, une interface — voit ce que les utilisateurs et les autres systèmes y déposent, et jamais un fichier à moitié écrit.

Fichiers est une application soumise à licence. Elle s'ouvre depuis le sélecteur d'applications, sous **Fichiers**. Un superutilisateur l'installe depuis **Liberty Next → Vue d'ensemble** : sa carte, sous *Applications disponibles*, ouvre sa page — ce qu'elle apporte, ce qu'il lui faut — et **Installer** l'ajoute, avec sa base (voir [La page d'une application](../framework/studio.md#app-page)).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 280" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfov-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfov-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfov-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfov-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="10" y="14" width="1180" height="250" rx="14" fill="url(#nfov-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="30" y="42" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Fichiers — les dossiers du serveur, pour ceux qui s'en servent</text>
  <rect x="30" y="70" width="200" height="70" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="130.0" y="102.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1 · Un disque du serveur</text>
  <text x="130.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">un volume Docker, un partage</text>
  <rect x="270" y="70" width="200" height="70" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="370.0" y="102.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 · Paramètres</text>
  <text x="370.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">chaque dossier par son nom</text>
  <rect x="510" y="70" width="200" height="70" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="610.0" y="102.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">3 · Dossiers</text>
  <text x="610.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">proposé, qui fait quoi</text>
  <rect x="750" y="70" width="200" height="70" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="850.0" y="102.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">4 · Fichiers</text>
  <text x="850.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">déposer, ouvrir, partager</text>
  <line x1="230" y1="105.0" x2="270" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <line x1="470" y1="105.0" x2="510" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <line x1="710" y1="105.0" x2="750" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <rect x="990" y="70" width="180" height="70" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="1080.0" y="102.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Destinations</text>
  <text x="1080.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyer vers… un point d'accès</text>
  <line x1="950" y1="105.0" x2="990" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <rect x="835" y="196" width="200" height="50" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="935.0" y="218.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Dépôt par API</text>
  <text x="935.0" y="233.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">un autre système, un jeton</text>
  <line x1="935" y1="196" x2="935" y2="140" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nfov-flow)"/>
  <text x="270" y="160" fill="#c084fc" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Super-utilisateur · onglet Paramètres</text>
  <text x="510" y="160" fill="#fb923c" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Fichiers — administrateur</text>
  <text x="510" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Dossiers et accès</text>
  <text x="30" y="160" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">monté pour les fichiers</text>
  <text x="990" y="160" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">qui peut appeler le point d'accès</text>
  <text x="750" y="160" fill="#4a9eff" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Fichiers — utilisateur</text>
  <text x="750" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">les droits de chaque dossier</text>
</svg>

---

## Les deux pages \{#pages\}

| Page | Pour | Rôle |
|---|---|---|
| **[Fichiers](./files.md)** | Chaque utilisateur de Fichiers | Les dossiers accessibles, en cartes, puis l'arborescence et le contenu d'un dossier : dépôt, aperçu, téléchargement, e-mail, signalement, envoi, déplacement, renommage, suppression ; commentaires, versions, activité ; *Me prévenir*. |
| **[Dossiers et accès](./folders-and-access.md)** | Les administrateurs | Les dossiers du serveur en arborescence, chacun proposé ou non ; qui peut faire quoi dans un dossier proposé et ses sous-dossiers ; qui est prévenu à l'arrivée d'un fichier ; l'activité de tous ; les paramètres (ceux d'un superutilisateur) : les dossiers du serveur par leur nom, l'emplacement des versions, la taille maximale d'un e-mail, les destinations d'*Envoyer vers…*, le dépôt par API. |

---

## Mise en place \{#setup\}

1. **Monter le disque** destiné aux fichiers. Avec Docker, l'ajouter en volume du conteneur Liberty — par exemple `- /srv/files:/files` ; le conteneur écrit en uid 1000.
2. **Autoriser le dossier du serveur** — **Dossiers et accès → Paramètres → Le serveur** : une ligne par disque, un **Nom** et son emplacement (**Où sur le serveur**, `/files`). Son état indique *trouvé · modifiable*, *trouvé · lecture seule* ou *introuvable*.
3. **Proposer un dossier** — **Dossiers et accès → Dossiers** : choisir le dossier du serveur, ou un dossier en dessous, par son nom, puis **Proposer ce dossier**.
4. **Donner accès** aux rôles ou utilisateurs qui doivent le voir, et désigner qui est prévenu à l'arrivée d'un fichier.

Les utilisateurs trouvent alors le dossier parmi leurs cartes dans **Fichiers**. Tant qu'aucun dossier n'est proposé, la page Fichiers le signale et propose **Proposer un dossier** à un administrateur.

---

## Droits \{#rights\}

Dans un dossier proposé, un rôle ou un utilisateur reçoit un niveau, à n'importe quel endroit :

| Niveau | Ce qu'il permet |
|---|---|
| **Lecture** | Parcourir, ouvrir, télécharger, commenter, signaler, envoyer par e-mail ou vers une destination, *Me prévenir*. |
| **Lecture et écriture** | En plus : déposer, créer un dossier, renommer, déplacer, supprimer, restaurer une version. |
| **Gestion** | En plus : régler qui peut faire quoi dans ce dossier et qui est prévenu des nouveaux fichiers — depuis **Dossiers et accès**, avec le rôle **Fichiers — gestionnaire de dossier**. |
| **Aucun accès** | Retire l'accès à cet endroit et en dessous. |

Le réglage le plus proche au-dessus d'un endroit s'applique ; les droits s'additionnent entre les rôles d'un utilisateur. Un utilisateur qui n'a accès qu'à un sous-dossier traverse les dossiers supérieurs pour l'atteindre, sans en voir le contenu. Chaque droit est contrôlé côté serveur, et un chemin ne sort jamais de son dossier.

---

## Sa base \{#database\}

Ce que Fichiers enregistre — dossiers proposés, droits, index des versions, commentaires, activité — est conservé dans sa propre base, comme pour les autres applications : le pool `nomafile`, sur le serveur PostgreSQL du framework, créé avec les bases des applications ; ses tables se créent à la première utilisation. Une autre base se règle dans **Liberty → Pools**. Les versions précédentes et les fichiers supprimés sont conservés sur disque, dans le stockage des versions (voir [Paramètres](./folders-and-access.md#settings)).

---

## Accès \{#access\}

| Rôle prédéfini | Ce qu'il donne |
|---|---|
| **Fichiers — utilisateur** | La page **Fichiers** : les dossiers auxquels l'utilisateur a accès — les droits de chaque dossier décident de ce qu'il peut y faire —, et *Envoyer vers…* là où il peut appeler le point d'accès de la destination. |
| **Fichiers — administrateur** | Les deux pages : tous les dossiers, la proposition des dossiers, les accès, les avis, toute l'activité. |
| **Fichiers — gestionnaire de dossier** | Donné avec **Fichiers — utilisateur** aux personnes qu'un administrateur nomme gestionnaires d'un dossier, avec le niveau **Gestion** sur ce dossier : **Dossiers et accès** ne leur présente que ces dossiers, où elles règlent qui y a accès et qui est prévenu à l'arrivée d'un fichier. La proposition d'un dossier, ses réglages, l'activité et les paramètres restent réservés aux administrateurs. |
| **Fichiers — dépôt par API** | Pour un autre système : un jeton d'API pour déposer des fichiers dans les dossiers où il a **Lecture et écriture**, et les lister. Voir [Dépôt par API](./folders-and-access.md#api). |

L'onglet **Paramètres** de Dossiers et accès est réservé à un superutilisateur.

---

## Conseils & bonnes pratiques \{#tips\}

- **Proposer le dossier le plus restreint** qui convient à une équipe, et donner l'accès à des rôles plutôt qu'à des utilisateurs : les personnes changent, les rôles restent.
- **Placer le stockage des versions hors d'un dossier lu par un autre programme** (l'entrée de NomaUBL, le dossier de dépôt d'une interface) : le régler ailleurs dans les paramètres.
- **Utiliser un dossier par utilisateur** pour les dépôts personnels : chacun a le sien, personne d'autre ne le voit.
- **Inviter les utilisateurs à cliquer sur Me prévenir** pour les dossiers qu'ils surveillent, plutôt que de les consulter régulièrement.

---

## Voir aussi

- [La page Fichiers](./files.md)
- [Dossiers et accès](./folders-and-access.md)
