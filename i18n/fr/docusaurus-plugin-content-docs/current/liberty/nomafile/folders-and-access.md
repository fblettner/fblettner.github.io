---
title: Dossiers et accès
description: "Fichiers → Dossiers et accès : les dossiers du serveur en arborescence, choisis par leur nom ; un dossier proposé en un clic, son libellé, son type (partagé ou un dossier par utilisateur) et ses versions ; qui peut faire quoi par rôle ou utilisateur jusque dans les sous-dossiers ; qui est prévenu à l'arrivée d'un fichier ; l'activité de tous ; les paramètres — dossiers du serveur par leur nom, stockage des versions, taille maximale d'un e-mail, destinations d'Envoyer vers…, dépôt par API."
keywords: [Fichiers, nomafile, dossiers, droits d'accès, Lecture, Lecture et écriture, Gestion, Aucun accès, proposer un dossier, versions, avis, activité, destinations, point d'accès API, dépôt par API, volume Docker]
---

# Dossiers et accès

**Fichiers → Dossiers et accès** détermine quels dossiers du serveur apparaissent dans Fichiers et ce que chacun peut y faire. Aucun chemin n'est saisi : les dossiers du serveur se choisissent par leur nom, dans une arborescence. La page comporte trois onglets — **Dossiers**, **Activité** et, pour un superutilisateur, **Paramètres**. Rien ne s'ouvre automatiquement : un dossier doit être choisi.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 430" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfadm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfadm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfadm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfadm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="396" rx="14" fill="url(#nfadm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers et accès</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les dossiers du serveur proposés, qui peut y faire quoi, qui est prévenu quand un fichier arrive ; l'activité.</text>
  <rect x="240" y="74" width="202" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="75" width="62" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="272.0" y="88.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Dossiers</text>
  <line x1="304" y1="79" x2="304" y2="91" stroke="#334155" strokeWidth="1"/>
  <text x="336.0" y="88.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Activité</text>
  <line x1="368" y1="79" x2="368" y2="91" stroke="#334155" strokeWidth="1"/>
  <text x="405.0" y="88.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="104" width="220" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="122" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LES DOSSIERS DU SERVEUR</text>
  <text x="252" y="144" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾ Documents</text>
  <rect x="246" y="154" width="208" height="21" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="266" y="168" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">▸ Factures</text>
  <rect x="364.6" y="157" width="87.4" height="14" rx="7.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="408.3" y="167.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">proposé · 3 accès</text>
  <text x="266" y="192" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▸ Entrées</text>
  <text x="266" y="216" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▸ Contrats</text>
  <rect x="470" y="104" width="490" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482" y="122" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DOCUMENTS › FACTURES</text>
  <rect x="696" y="110" width="107" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="749.5" y="122.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Ne plus le proposer</text>
  <rect x="807" y="110" width="66" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="840.0" y="122.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="877" y="110" width="71" height="18" rx="5" fill="url(#nfadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="912.5" y="122.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <text x="482" y="150" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Libellé</text>
  <rect x="580" y="137" width="368" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="590" y="150.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="482" y="176" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <rect x="580" y="163" width="368" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="590" y="176.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Factures à envoyer et reçues</text>
  <text x="482" y="202" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Type</text>
  <rect x="580" y="189" width="204" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="581" y="190" width="55" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="608.5" y="202.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Partagé</text>
  <line x1="637" y1="194" x2="637" y2="204" stroke="#334155" strokeWidth="1"/>
  <text x="710.5" y="202.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Un dossier par utilisateur</text>
  <text x="482" y="228" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Versions</text>
  <text x="580" y="228" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10  gardées, pendant  90  jours</text>
  <line x1="470" y1="240" x2="960" y2="240" stroke="#1f2937" strokeWidth="1"/>
  <text x="482" y="258" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUI A ACCÈS</text>
  <text x="482" y="284" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rôle · Comptabilité</text>
  <rect x="600" y="270" width="292" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="601" y="271" width="53" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="627.5" y="283.5" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="655" y1="275" x2="655" y2="285" stroke="#334155" strokeWidth="1"/>
  <text x="709.5" y="283.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et écriture</text>
  <line x1="764" y1="275" x2="764" y2="285" stroke="#334155" strokeWidth="1"/>
  <text x="791.5" y="283.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Gestion</text>
  <line x1="819" y1="275" x2="819" y2="285" stroke="#334155" strokeWidth="1"/>
  <text x="855.5" y="283.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun accès</text>
  <rect x="900" y="272" width="31" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="915.5" y="283.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ici</text>
  <text x="482" y="310" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="600" y="296" width="292" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="627.5" y="309.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <rect x="656" y="297" width="107" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="709.5" y="309.5" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et écriture</text>
  <line x1="764" y1="301" x2="764" y2="311" stroke="#334155" strokeWidth="1"/>
  <text x="791.5" y="309.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Gestion</text>
  <line x1="819" y1="301" x2="819" y2="311" stroke="#334155" strokeWidth="1"/>
  <text x="855.5" y="309.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun accès</text>
  <rect x="900" y="298" width="31" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="915.5" y="309.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ici</text>
  <rect x="482" y="330" width="230" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="492" y="343.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Donner accès à un rôle ou à un utilisateur…</text>
  <rect x="720" y="330" width="75" height="20" rx="5" fill="url(#nfadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="757.5" y="343.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Donner accès</text>
  <text x="482" y="370" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUAND UN FICHIER ARRIVE</text>
  <text x="482" y="388" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rôle · Comptabilité</text>
  <rect x="600" y="376" width="186" height="18" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="601" y="377" width="75" height="16" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="638.5" y="388.5" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Dans Liberty</text>
  <line x1="677" y1="381" x2="677" y2="389" stroke="#334155" strokeWidth="1"/>
  <text x="702.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">E-mail</text>
  <line x1="727" y1="381" x2="727" y2="389" stroke="#334155" strokeWidth="1"/>
  <text x="756.5" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Les deux</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois onglets</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Paramètres : super-utilisateur</text>
  <line x1="200" y1="87.0" x2="240" y2="85" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les dossiers du serveur</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par leur nom, jamais un chemin</text>
  <line x1="200" y1="167.0" x2="252" y2="144" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les dossiers proposés</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec leurs accès</text>
  <line x1="200" y1="267.0" x2="410" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les réglages du dossier</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">libellé, type, versions</text>
  <line x1="1000" y1="137.0" x2="940" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Qui peut faire quoi</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par rôle ou utilisateur</text>
  <line x1="1000" y1="287.0" x2="880" y2="282" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Qui est prévenu</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans Liberty, par e-mail, ou les deux</text>
  <line x1="1000" y1="377.0" x2="770" y2="385" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
</svg>

---

## Dossiers \{#folders\}

**Les dossiers du serveur**, à gauche, présentent chaque dossier du serveur autorisé dans les [paramètres](#settings) sous son nom, les dossiers en dessous étant lus au fil du dépliage. Un dossier proposé est marqué avec ses accès (*proposé · 3 accès*, *proposé · un dossier par utilisateur*). Un dossier proposé hors des dossiers du serveur est listé à part, marqué *absent du serveur*.

La partie droite dépend du dossier choisi :

| Dossier choisi | Partie droite |
|---|---|
| **Non proposé** | *Personne ne voit ce dossier dans Fichiers* et **Proposer ce dossier** : un clic le propose comme dossier partagé, sous son propre nom. |
| **Proposé** | Ses réglages, puis qui peut y faire quoi, et qui est prévenu à l'arrivée d'un fichier. |
| **À l'intérieur d'un dossier proposé** | Qui peut faire quoi à cet endroit : réglé ici, un accès remplace celui du dossier proposé, pour ce rôle ou cet utilisateur. |

### Les réglages d'un dossier proposé \{#folder-settings\}

| Champ | Contenu |
|---|---|
| **Libellé** | Ce que les utilisateurs voient dans Fichiers. |
| **Description** | Affichée sous le libellé, sur la carte de l'utilisateur. |
| **Type** | **Partagé** — tous ceux qui y ont accès voient les mêmes fichiers —, ou **Un dossier par utilisateur** — chaque utilisateur y a son propre dossier, que personne d'autre ne voit (sauf un administrateur). |
| **Versions** | Le nombre de contenus précédents gardés quand un fichier est remplacé ou supprimé, et pendant combien de jours (10 et 90 par défaut). |

**Ne plus le proposer**, **Annuler** et **Enregistrer** se trouvent au-dessus du formulaire. Ne plus proposer un dossier demande confirmation : ses accès et ses avis sont retirés, ses fichiers restent sur le serveur, intacts. Un dossier proposé mais absent du disque est signalé : le créer, ou vérifier le volume.

### Qui a accès \{#access-rights\}

Une ligne par rôle ou utilisateur ayant un accès à cet endroit : **Qui**, **Accès** — **Lecture**, **Lecture et écriture**, **Gestion**, **Aucun accès**, modifiable d'un clic —, et **Défini sur** : *ici*, ou le dossier d'où il vient. **Retirer** supprime ce qui est défini ici, et ce qui vient d'au-dessus s'applique de nouveau.

Pour en ajouter un : **Donner accès à un rôle ou à un utilisateur…**, un niveau, **Donner accès**. Les droits s'additionnent entre les rôles d'un utilisateur. Défini sur un sous-dossier, un accès remplace celui d'au-dessus pour ce rôle ou cet utilisateur — **Aucun accès** le retire à cet endroit. Ce que permet chaque niveau : [Droits](./overview.md#rights).

### Quand un fichier arrive \{#watchers\}

Les rôles, utilisateurs ou adresses e-mail prévenus quand un fichier arrive à cet endroit ou en dessous, chacun **Dans Liberty**, par **E-mail** ou **Les deux** (une adresse, par e-mail). **Prévenir un rôle ou un utilisateur…** ou une adresse, le canal, **Ajouter**. Les utilisateurs peuvent aussi le demander eux-mêmes, avec [Me prévenir](./files.md#notify).

---

## Activité \{#activity\}

**Activité** recense tout ce qui est fait dans Fichiers : **Quand**, **Qui**, **A fait** (dépôt, téléchargement, ouverture, renommage, déplacement, suppression, restauration, commentaire, signalement, envoi par e-mail, envoi vers une destination, création d'un dossier, changement d'un accès, d'un dossier, des paramètres ou d'une destination), **Dossier**, **Fichier**, **Vers / depuis**, **Taille**, **Détail**. La liste se filtre par dossier, par personne, par action et par quelques lettres d'un fichier, d'un destinataire ou d'un détail, et s'exporte comme toute liste.

---

## Paramètres \{#settings\}

L'onglet **Paramètres** est réservé à un superutilisateur.

### Le serveur \{#server\}

| Paramètre | Contenu |
|---|---|
| **Nom** · **Où sur le serveur** · **État** | Une ligne par disque monté pour les fichiers (avec Docker, un volume du conteneur) : le nom choisi dans **Dossiers**, son emplacement sur le serveur (`/files`), et *trouvé · modifiable*, *trouvé · lecture seule* ou *introuvable*. **Ajouter un dossier du serveur** ajoute une ligne. |
| **Stockage des versions** | L'emplacement des versions précédentes et des fichiers supprimés. Vide : `.nomafile-store` dans le premier dossier autorisé, que Fichiers masque — jamais listé, compressé, déplacé ni accessible. Un dossier lu par un autre programme devrait le placer ailleurs. |
| **Plus gros e-mail (Mo)** | Les fichiers joints à un e-mail, ensemble (20 par défaut). |

Avec Docker, monter le disque en volume du conteneur Liberty (par exemple `- /srv/files:/files`) et autoriser `/files` ici ; le conteneur écrit en uid 1000. **Enregistrer** / **Annuler** en dessous. Après un enregistrement sans dossier encore proposé, la page indique l'étape suivante, **Proposer un dossier**.

### Destinations \{#destinations\}

Une **destination** est un endroit où les utilisateurs peuvent envoyer des fichiers depuis la page Fichiers (**Envoyer vers…**) : un point d'accès API de Liberty — son connecteur, son serveur — et la valeur que prend chacun de ses paramètres. La liste à gauche, **Ajouter une destination** ; la destination choisie à droite :

| Champ | Contenu |
|---|---|
| **Libellé** | Ce que les utilisateurs choisissent dans *Envoyer vers…*. |
| **Point d'accès** | Un point d'accès API de Liberty (*multipart* indiqué pour celui qui envoie une partie fichier). |
| **Réponse affichée** | Le champ de la réponse montré après l'envoi ; vide, celui du point d'accès. |
| **Ses paramètres** | Chaque paramètre du point d'accès, avec sa valeur. |

Un paramètre prend **Le fichier** (une partie fichier, toujours), **Le nom du fichier**, **Son contenu, en texte**, **Son contenu, en base64**, **Le dossier**, **L'utilisateur**, **Une valeur fixe**, ou **Demandé à l'envoi** (avec une valeur par défaut, qui peut être vide). Une destination dont le point d'accès a disparu est marquée *point d'accès introuvable*.

Une destination est proposée à qui peut appeler son point d'accès (la permission `api:<connecteur>:<point d'accès>`), sur les fichiers qu'il peut lire. Le fichier parvient au point d'accès tel que Fichiers le lit sur le serveur, après contrôle du droit de l'utilisateur sur ce fichier : l'utilisateur ne fournit jamais de chemin. **Retirer** cesse de proposer la destination ; le point d'accès lui-même reste tel quel. La définition d'un point d'accès API : [Connecteurs API](../framework/connectors.md).

### Dépôt par API \{#api\}

Un autre système — celui d'un client, une interface — peut déposer des fichiers dans un dossier avec un jeton d'API : un compte doté du rôle **Fichiers — dépôt par API** et de **Lecture et écriture** sur le dossier. Chaque fichier est écrit en une fois : un programme qui lit le dossier (l'entrée de NomaUBL) ne lit jamais un fichier à moitié. L'onglet affiche l'appel, prêt à adapter :

```bash
curl -X POST https://liberty.example.com/api/plugins/upload \
  -H "Authorization: Bearer <jeton d'API>" \
  -F callable=nomafile.files:j_upload \
  -F 'params={"space": "<id du dossier>", "path": "<sous-dossier>"}' \
  -F files=@invoice.xml
```

---

## Accès \{#access\}

La page est ouverte par le rôle **Fichiers — administrateur**, qui voit tous les dossiers et toute l'activité. Le rôle **Fichiers — gestionnaire de dossier**, donné avec **Fichiers — utilisateur**, l'ouvre sur les seuls dossiers où son titulaire a le niveau **Gestion** : leurs accès et les personnes prévenues à l'arrivée d'un fichier — ni les réglages du dossier, ni l'onglet **Activité**. L'onglet **Paramètres** demande un superutilisateur.

---

## Conseils & bonnes pratiques \{#tips\}

- **Nommer les dossiers du serveur comme les utilisateurs les connaissent** (*Documents*, *Échanges*) : c'est le seul nom qu'un administrateur voit dans l'arborescence.
- **Régler l'accès sur le dossier proposé, puis affiner en dessous** : l'accès d'un sous-dossier ne remplace celui d'au-dessus que pour le rôle ou l'utilisateur concerné.
- **Préférer Aucun accès à un trou dans les droits** : la liste montre ainsi que l'endroit est fermé volontairement.
- **Faire pointer la réponse d'une destination sur un champ lisible** (un message, une référence) : c'est ce que voient les utilisateurs après *Envoyer vers…*.

---

## Voir aussi

- [Fichiers](./overview.md)
- [La page Fichiers](./files.md)
