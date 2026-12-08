---
title: Connexion OIDC
description: "Recette — permettre aux utilisateurs de se connecter avec le fournisseur d'identité de l'entreprise (Microsoft Entra ID, Keycloak, Okta, Auth0…) : déclarer l'application chez le fournisseur, renseigner Liberty Next → Administrer → App → OpenID Connect (SSO), et donner leurs rôles aux utilisateurs depuis les groupes du fournisseur ou dans Accès."
keywords: [Liberty Next, cookbook, OIDC, SSO, OpenID Connect, Entra ID, Azure AD, Keycloak, Okta, connexion, groupes, claim des rôles, association des rôles]
---

# Connexion OIDC

## Le besoin

Les utilisateurs doivent se connecter avec leur compte d'entreprise, sans mot de passe distinct.

## La démarche

Liberty Next accepte la connexion par tout fournisseur OpenID Connect. Le formulaire de connexion locale reste disponible ; un bouton **Se connecter avec OIDC** s'ajoute en dessous.

## La recette

### 1. Déclarer l'application chez le fournisseur

Chez le fournisseur (Entra ID, Keycloak, Okta…), créer une application web (client confidentiel) avec :

- l'**URI de redirection** `https://<hôte>/auth/oidc/callback` ;
- les scopes `openid email profile` ;
- un **secret client**.

Relever l'**identifiant client**, le **secret client** et l'**URL de découverte** (`…/.well-known/openid-configuration`).

### 2. Renseigner les paramètres

**Liberty Next → Administrer → App → OpenID Connect (SSO)** :

| Champ | Valeur |
|---|---|
| **Activé** | Coché. |
| **URL de découverte** | Le `.well-known/openid-configuration` du fournisseur. |
| **ID client**, **Secret client** | Tels que déclarés — le secret est chiffré à l'enregistrement. |
| **Scopes** | `openid email profile`. |
| **Revendication identifiant** | `preferred_username` par défaut ; `email` ou `upn` selon le fournisseur. |

Enregistrer : la modification s'applique sans redémarrage. Voir [Paramètres de l'application → OpenID Connect](../build/settings-app.md#section-4--openid-connect-sso).

### 3. Rôles venant du fournisseur

Les rôles restent définis dans Liberty (**Liberty Next → Administrer → Accès → Rôles**) ; le fournisseur indique seulement ceux que reçoit une personne. Dans la même section, sous *Comptes et rôles venant du fournisseur d'identité* :

| Fournisseur | **Claim des rôles** | Association |
|---|---|---|
| Entra ID, groupes émis dans le jeton | `groups` | **Valeur du fournisseur → rôles Liberty** : l'identifiant de chaque groupe → ses rôles Liberty (`sales_manager`). |
| Keycloak, rôles de realm | `realm_access.roles` | Des rôles de realm nommés comme les rôles Liberty : cocher **Une valeur égale à l'identifiant d'un rôle Liberty donne ce rôle** ; ou une ligne par valeur. |

À chaque connexion, les rôles que donne le fournisseur sont ajoutés et ceux qu'il n'envoie plus sont retirés ; les rôles donnés dans Liberty restent. Sans claim des rôles, renseigner **Rôles donnés à un compte créé**, ou donner les rôles dans Accès. **Domaines de messagerie pour lesquels un compte peut être créé** réserve la création de comptes aux domaines de l'entreprise. Voir [Comptes et rôles](../build/secure/sign-in.md#oidc-roles).

### 4. Première connexion

Une personne qui a déjà un compte Liberty — même nom d'utilisateur, sinon même e-mail vérifié — y est reliée et se connecte ensuite par l'authentification unique ; les autres obtiennent un compte à leur première connexion (**Créer le compte à la première connexion**, coché par défaut). Le compte apparaît dans **Liberty Next → Administrer → Accès → Utilisateurs** avec la mention *SSO*, ses rôles venant du fournisseur avec *rôle · SSO*. [Vérifier un utilisateur](../build/secure/check-a-user.md) présente ce que la personne peut utiliser. Voir [Utilisateurs](../build/secure/users.md#sso).

## Vérifications

| Symptôme | Cause |
|---|---|
| Pas de bouton OIDC | **Activé** n'est pas coché. |
| Le fournisseur refuse la redirection | L'URI de redirection déclarée chez le fournisseur n'est pas exactement `https://<hôte>/auth/oidc/callback`. |
| Connecté, mais application vide | Aucun rôle du fournisseur et aucun **Rôles donnés à un compte créé** : associer les groupes, ou attribuer les rôles dans Accès. |
| *Aucun compte n'est créé pour votre domaine de messagerie.* | L'e-mail de la personne est hors des **Domaines de messagerie pour lesquels un compte peut être créé**, absent ou non vérifié. |
| *Le compte Liberty de votre nom d'utilisateur ou de votre e-mail est lié à une autre identité.* | Le compte trouvé est relié à une autre identité du fournisseur. |
| Mauvais nom d'utilisateur | Changer **Revendication identifiant** pour le claim que renseigne le fournisseur. |

## Pour aller plus loin

- [Se connecter — local et OIDC](../build/secure/sign-in.md) — la connexion locale et OIDC en détail.
- [Rôles et permissions](../build/secure/roles-and-permissions.md) — ce que les nouveaux utilisateurs peuvent ouvrir.
- [Utilisateurs](../build/secure/users.md#sso) — les comptes en authentification unique dans Accès.
