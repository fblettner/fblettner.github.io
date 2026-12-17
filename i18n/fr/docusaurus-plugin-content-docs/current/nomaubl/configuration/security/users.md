---
title: Utilisateurs
description: "Gérer les comptes de NomaUBL dans Paramétrage → Utilisateurs et sécurité → Sécurité → Comptes : créer, modifier, désactiver ou supprimer un compte, lui donner un rôle, définir ou réinitialiser son mot de passe, les comptes au regard de la licence ; donner sans attendre son compte à un utilisateur de Liberty Next (Pousser un utilisateur Liberty) ou à tous par la tâche Utilisateurs Liberty vers NomaUBL et sa correspondance des rôles."
keywords: [NomaUBL, utilisateurs, comptes, affectation de rôle, mot de passe, désactivation, licence, connexion unique, synchronisation des utilisateurs, correspondance des rôles, pousser un utilisateur, RBAC, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Utilisateurs

Les **comptes** de NomaUBL : qui peut se connecter, avec quel **rôle** (voir [Rôles](./roles.md)) et quel mot de passe. Accès : **Paramétrage → Utilisateurs et sécurité → Sécurité**, onglet **Comptes**.

Les comptes sont propres à l'application et indépendants de la source — ils s'appliquent de la même façon quand NomaUBL est relié à JD Edwards, SAP, NetSuite ou un ERP spécifique. Le premier administrateur `admin` et les rôles par défaut sont créés par **Initialiser la base** ([Base NomaUBL](../database-connectors/nomaubl.md#initialize)). Les utilisateurs de Liberty Next reçoivent leur compte NomaUBL par la tâche [Utilisateurs Liberty vers NomaUBL](#users-sync), ou un par un avec [Pousser un utilisateur Liberty](#push-user).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 382" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlacc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlacc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlacc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlacc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="334" rx="14" fill="url(#nlacc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Sécurité</text>
  <rect x="240" y="62" width="115" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="63" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="271.5" y="77.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comptes</text>
  <line x1="303" y1="67" x2="303" y2="81" stroke="#334155" strokeWidth="1"/>
  <text x="329.0" y="77.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Rôles</text>
  <rect x="240" y="98" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="252" y="115" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">3 compte(s) · 3 / 25 actifs (licence) · authentification unique : un compte sans mot de passe se connecte par elle</text>
  <rect x="240" y="134" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="304.0" y="148.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="376" y="134" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="429.0" y="148.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <rect x="490" y="134" width="190" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="585.0" y="148.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Pousser un utilisateur Liberty</text>
  <rect x="840" y="134" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="850" y="148.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="240" y="170" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFIANT</text>
  <text x="370" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM COMPLET</text>
  <text x="530" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <text x="750" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÔLE</text>
  <text x="870" y="187.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIF</text>
  <rect x="240" y="202" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">admin</text>
  <text x="370" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Administrator</text>
  <text x="530" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">admin@example.com</text>
  <text x="750" y="218.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">admin</text>
  <rect x="870" y="207.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.0" y="218.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="232" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JSMITH</text>
  <text x="370" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">John Smith</text>
  <text x="530" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">j.smith@example.com</text>
  <text x="750" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">operator</text>
  <rect x="870" y="237.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.0" y="248.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="262" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">MDURAND</text>
  <text x="370" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Marie Durand</text>
  <text x="530" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">m.durand@example.com</text>
  <text x="750" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">viewer</text>
  <rect x="870" y="267.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="881.0" y="278.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="292" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">api-erp</text>
  <text x="370" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ERP integration</text>
  <text x="530" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="750" y="308.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">developer</text>
  <rect x="870" y="297.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="881.0" y="308.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <text x="240" y="338" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche : rôle, nom complet, e-mail, mot de passe (vide le garde), actif, nouveau mot de passe à la première connexion locale</text>
  <rect x="20" y="62" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="77" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux onglets</text>
  <text x="30" y="90" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comptes et rôles</text>
  <line x1="200" y1="79.0" x2="240" y2="74" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comptes et licence</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">actifs au regard du permis</text>
  <line x1="200" y1="117.0" x2="240" y2="111" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par compte</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son rôle NomaUBL</text>
  <line x1="200" y1="227.0" x2="250" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pousser un utilisateur</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son compte tout de suite</text>
  <line x1="1000" y1="77.0" x2="680" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rôle</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'il voit et peut faire</text>
  <line x1="1000" y1="247.0" x2="820" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte inactif</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">conservé, sans connexion</text>
  <line x1="1000" y1="307.0" x2="880" y2="304" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlacc-arrow)"/>
</svg>

---

## Comptes \{#accounts\}

Une ligne par compte :

| Colonne | Description |
|---|---|
| **Identifiant** | Nom de connexion du compte. Il ne change plus une fois le compte créé. |
| **Nom complet** | Nom affiché dans les écrans. |
| **E-mail** | Adresse utilisée pour les notifications et la réinitialisation du mot de passe. Un compte sans mot de passe local (connexion unique seulement) ne reçoit jamais de lien de réinitialisation. |
| **Rôle** | Le rôle NomaUBL du compte : ce qu'il voit et peut faire — voir [Rôles](./roles.md). |
| **Actif** | Le compte peut se connecter. Un compte inactif est conservé, avec son historique, mais ne peut plus se connecter. |

La ligne placée au-dessus de la grille compte les comptes et, quand la licence fixe une limite, les comptes actifs au regard de celle-ci (*n / m actifs (licence)*) ; avec la connexion unique, elle rappelle qu'un compte sans mot de passe se connecte par elle. Une fois la limite atteinte, la création d'un compte ou la réactivation d'un compte inactif est refusée (*User limit of the licence reached…*) jusqu'à la désactivation d'un compte ou l'extension de la licence.

La grille propose **+ Ajouter une ligne**, **Modifier en lot**, les filtres, les colonnes et l'export de toute grille ; une ligne ouvre sa fiche, et son menu la supprime après confirmation. Une suppression est définitive : préférer la désactivation du compte quand seul l'accès doit cesser.

### La fiche d'un compte \{#account-form\}

| Champ | Description |
|---|---|
| **Identifiant** | Nom de connexion, unique. Verrouillé une fois le compte créé. |
| **Rôle** | Le rôle du compte, choisi parmi les rôles de NomaUBL. |
| **Nom complet** · **E-mail** | Nom affiché dans les écrans ; adresse du compte. |
| **Mot de passe (vide le garde)** | Sur un nouveau compte, son premier mot de passe. Avec la connexion unique activée, il peut rester vide : le compte se connecte alors seulement par le fournisseur d'identité, n'a pas de mot de passe local et n'est jamais invité à en changer. Sur un compte existant, laissé vide, il garde le mot de passe actuel ; une valeur le remplace. Le mot de passe n'est jamais relu. |
| **Actif** | Coché : le compte peut se connecter. |
| **Demander un nouveau mot de passe à la première connexion locale** | L'utilisateur choisit son propre mot de passe à sa prochaine connexion locale. Une session ouverte par la connexion unique n'est jamais renvoyée vers l'écran de changement de mot de passe. |

Un nouveau mot de passe, comme la désactivation du compte, supprime les [jetons Claude](../../application/claude-mcp.md#tokens) de l'utilisateur. Une modification part du compte tel qu'il est enregistré : les champs non modifiés gardent leur valeur.

---

## Pousser un utilisateur Liberty \{#push-user\}

**Pousser un utilisateur Liberty**, au-dessus de la grille, donne sans attendre son compte NomaUBL à un utilisateur de Liberty Next, dans l'environnement choisi, selon les règles et la correspondance des rôles de la [synchronisation des utilisateurs](#users-sync) :

- **Utilisateur Liberty** — l'utilisateur à pousser ;
- **Dire seulement ce qui serait fait** — coché, rien n'est modifié et la réponse indique ce que ferait l'opération.

Son compte est créé ou mis à jour ; un utilisateur dont les rôles ne donnent pas accès à NomaUBL est refusé, et la réponse en donne la raison, dans la langue de l'utilisateur. L'opération agit toujours au nom du compte propre de l'application.

---

## Les comptes des utilisateurs de Liberty Next \{#users-sync\}

Chaque appel fait depuis les écrans l'est au nom de l'utilisateur connecté (voir [Chaque appel au nom de l'utilisateur connecté](../../installation/application.md#acting-user)) : chaque utilisateur a donc besoin d'un **compte NomaUBL actif**. La tâche **Utilisateurs Liberty vers NomaUBL** aligne les comptes de NomaUBL sur les utilisateurs de Liberty Next. **Paramétrage → Utilisateurs et sécurité → Utilisateurs Liberty vers NomaUBL** ouvre sa page — lancement, planification, dernières exécutions ; sa planification *Every night* (01:30) est désactivée à la livraison.

| Point | Traitement par la tâche |
|---|---|
| **Qui** | Chaque utilisateur actif qui a un rôle donnant accès à NomaUBL : l'un des [rôles prédéfinis](./roles.md#predefined-roles), ou tout rôle qui ouvre une entrée du menu de NomaUBL. |
| **Nom du compte** | Son nom NomaUBL sous *Comptes sur les applications* de sa fiche utilisateur (voir [Utilisateurs](../../../liberty/framework/build/secure/users.md)), sinon son nom d'utilisateur — le nom sous lequel chaque appel est fait. |
| **Rôle NomaUBL** | Celui que la [correspondance des rôles](#role-map) donne pour ses rôles ; s'il en a plusieurs, le plus élevé. Un rôle absent de l'environnement est d'abord créé ([rôles standard](./roles.md#standard-roles)) ; à défaut, l'utilisateur est ignoré et le journal de l'exécution l'indique. |
| **Mot de passe** | Aucun : l'utilisateur se connecte à Liberty Next et ses appels le désignent. |
| **Administrateurs et super-utilisateurs** | Le titulaire du rôle *Administrateur de la facturation électronique* et un super-utilisateur agissent au nom du compte de l'application ([Les appels faits au nom du compte de l'application](../../installation/application.md#as-liberty)) et n'ont pas besoin de compte NomaUBL : aucun n'est créé ni modifié pour eux, celui qu'ils ont déjà reste tel quel — jamais désactivé comme un départ —, et le journal de l'exécution l'indique (*acts as Liberty's account*). |
| **Départs** | Un compte créé par la tâche dont l'utilisateur n'a plus accès à NomaUBL — désactivé, supprimé, rôle retiré — est désactivé, jamais supprimé. |
| **Autres comptes** | Un compte que la tâche n'a pas créé — l'`admin` de NomaUBL, un compte d'API, le compte de l'application — n'est jamais modifié. |

Rien ne se règle utilisateur par utilisateur : ce qu'un utilisateur voit dans NomaUBL — sociétés, pages, actions — est ce que donne son rôle NomaUBL. Le journal de l'exécution détaille, environnement par environnement, les comptes créés, modifiés, désactivés et ignorés.

Le lancement demande **Un seul utilisateur Liberty (vide : tous)**, **Environnements (vide : le principal seulement)** et **Simulation : dire seulement ce qui serait fait** — une simulation ne modifie rien et indique ce que ferait une exécution. La tâche travaille sur l'environnement principal, sauf si d'autres sont désignés : chaque nouvel environnement reçoit ses comptes par une exécution qui le nomme.

### La correspondance des rôles \{#role-map\}

La correspondance des rôles et ses règles sont des paramètres de la tâche, modifiés dans **Nomaflow → Tâches → Utilisateurs Liberty vers NomaUBL** (*Paramètres partagés* — voir [Créer une tâche](../../../liberty/nomaflow/jobs/create.md#sections)) :

| Paramètre | À la livraison | Rôle du paramètre |
|---|---|---|
| `role_map` | `nomaubl_viewer = viewer, nomaubl_operator = operator, nomaubl_developer = developer, nomaubl_admin = admin` | Chaque rôle de Liberty Next et le rôle NomaUBL qu'il donne : lecteur → `viewer`, opérateur → `operator`, développeur → `developer`, administrateur → `admin`. |
| `role_order` | `viewer, operator, developer, admin` | Du plus bas au plus élevé : le plus élevé des rôles d'un utilisateur l'emporte. |
| `default_role` | `viewer` | Le rôle NomaUBL d'un rôle qui ouvre le menu de NomaUBL sans figurer dans la correspondance — dont *Lecteur – toutes applications*. |
| `superuser_role` | vide | Le rôle NomaUBL minimum d'un super-utilisateur. Vide : un super-utilisateur ne compte que par ses rôles. |
| `create_roles` | `yes` | Crée les [rôles standard](./roles.md#standard-roles) qui manquent dans un environnement ; `no` n'en crée jamais. |

---

## Par l'API \{#api\}

Les mêmes comptes se gèrent par l'API de NomaUBL (`/api/auth/users`, voir la [référence de l'API](/nomaubl/api-reference/)) :

- **Une modification ne change que les champs envoyés.** Un rôle, un nom complet ou un e-mail absent de l'appel garde sa valeur enregistrée.
- **`active` et `forcePasswordChange`** acceptent un booléen JSON (`false`) ou le texte `"true"` / `"false"` : `"active": false` désactive le compte.
- **`localLogin`**, dans la réponse de chaque utilisateur, indique si le compte a un mot de passe local ; `false` signifie qu'il se connecte seulement par la connexion unique.

Une application autorisée à agir pour les utilisateurs — un rôle avec **Agir pour un utilisateur** — peut désigner sur n'importe quelle route l'utilisateur pour qui elle appelle : l'appel s'exécute alors avec les droits propres de cet utilisateur. Voir [Rôles → Agir pour un utilisateur](./roles.md#features).

---

## Accès

**Paramétrage → Utilisateurs et sécurité → Sécurité**, *Pousser un utilisateur Liberty* et la synchronisation des utilisateurs sont donnés par le rôle *Administrateur de la facturation électronique*. Côté NomaUBL, créer, modifier et supprimer des comptes demande la fonction *Accès aux paramètres*, contrôlée par le serveur ([Droits contrôlés par le serveur](./roles.md#server-checks)) : les appels de la page Sécurité sont toujours faits au nom du compte de l'application, qui la détient. Chaque utilisateur enregistre lui-même son nom complet et son e-mail depuis sa fenêtre de profil — pas son rôle ni son statut.

---

## Conseils & bonnes pratiques

- **Lancer la synchronisation des utilisateurs plutôt que créer les comptes à la main.** Une simulation indique d'abord quels comptes seraient créés et avec quel rôle ; activer la planification de nuit une fois le résultat vérifié.
- **Aligner l'identifiant sur l'identifiant de l'entreprise** — celui de la connexion unique —, même avant sa mise en place.
- **Laisser *Demander un nouveau mot de passe à la première connexion locale* coché** sur un compte créé avec un mot de passe, pour que l'utilisateur choisisse le sien.
- **Désactiver plutôt que supprimer** au départ d'un collaborateur : l'historique reste lisible et l'accès cesse aussitôt.
- **Rattacher chaque compte à un rôle.** Sans rôle valide, l'utilisateur arrive sans droits et voit un menu vide.
