---
title: Se connecter — local et OIDC
description: "Utilisateurs locaux et connexion OIDC facultative avec tout fournisseur conforme (Keycloak, Entra ID, Auth0, Okta…) : un seul compte par personne, relié ou créé à la première connexion, les rôles envoyés par le fournisseur associés aux rôles Liberty, les motifs de refus d'une connexion. Ce que voit l'utilisateur à la connexion."
keywords: [Liberty Framework, connexion, authentification, OIDC, SSO, authentification unique, Keycloak, Entra ID, Azure AD, Auth0, Okta, utilisateurs locaux, claim des rôles, groupes, association des rôles, domaines autorisés]
---

# Se connecter — local et OIDC

Un utilisateur se connecte à Liberty par l'un de ces deux chemins :

| Chemin | Quand |
|---|---|
| **Nom d'utilisateur + mot de passe local** | L'utilisateur saisit ses identifiants sur l'écran de connexion. Le framework les vérifie auprès des utilisateurs enregistrés et émet un JWT. |
| **OIDC** | L'utilisateur clique sur *Se connecter avec OIDC*, est redirigé vers l'IdP, s'y connecte, puis revient sur Liberty avec son identité. Le framework retrouve, relie ou crée son compte, applique les rôles envoyés par le fournisseur et émet un JWT. |

Les deux peuvent coexister — une fois l'OIDC activé, l'écran de connexion propose les deux, et chacun choisit celui qui le concerne.

---

## L'écran de connexion

<svg viewBox="0 0 1200 344" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="login-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="login-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="login-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="login-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="440" y="20" width="320" height="304" rx="14" fill="url(#login-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="464" y="58" fill="#4a9eff" fontSize="16" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty Next</text>
  <text x="464" y="76" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">framework low-code</text>
  <text x="464" y="102" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFIANT</text>
  <rect x="464" y="108" width="272" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="474" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">jdoe</text>
  <text x="464" y="152" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOT DE PASSE</text>
  <rect x="464" y="158" width="272" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="474" y="173.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">••••••••••</text>
  <rect x="464" y="194" width="272" height="28" rx="5" fill="url(#login-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="600.0" y="211.5" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Se connecter</text>
  <text x="600.0" y="238" fill="#4a9eff" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Mot de passe oublié ?</text>
  <rect x="464" y="252" width="272" height="28" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="600.0" y="269.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Se connecter avec OIDC</text>
  <text x="464" y="294" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Authentification unique avec le compte de votre organisation,</text>
  <text x="464" y="306" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">si votre administrateur l'a configurée.</text>
  <rect x="160" y="40" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le nom de l'application</text>
  <text x="170" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Nom de l'application, sinon Liberty Next</text>
  <line x1="360" y1="57.0" x2="440" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
  <rect x="160" y="160" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="170" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compte local</text>
  <text x="170" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">identifiant et mot de passe</text>
  <line x1="360" y1="177.0" x2="464" y2="208" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
  <rect x="840" y="170" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mot de passe oublié ?</text>
  <text x="850" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seulement si l'e-mail est configuré</text>
  <line x1="840" y1="187.0" x2="660.0" y2="234" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
  <rect x="840" y="260" width="200" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="850" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Authentification unique</text>
  <text x="850" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seulement si l'OIDC est activé</text>
  <line x1="840" y1="277.0" x2="736" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#login-arrow)"/>
</svg>

L'écran affiche le nom de l'application (**Nom de l'application**, sinon *Liberty Next*), le formulaire local, puis — seulement si l'OIDC est activé — **Se connecter avec OIDC** et, dessous, une ligne destinée à l'utilisateur : *Authentification unique avec le compte de votre organisation, si votre administrateur l'a configurée.* Tant que l'OIDC n'est pas activé, l'écran ne propose que le formulaire local. **Mot de passe oublié ?** apparaît sous **Se connecter** seulement si les notifications par e-mail sont configurées — voir [Utilisateurs → Mot de passe oublié](./users.md#forgot).


---

## Étape 1 — Utilisateurs locaux

Les utilisateurs locaux et les rôles se gèrent dans **Liberty Next → Administrer → Accès**. L'installation détermine leur lieu de stockage (le dossier de configuration du serveur, ou la base du framework quand plusieurs instances partagent les mêmes utilisateurs) ; les écrans sont identiques dans les deux cas.

### Amorcer le premier utilisateur

Sur une installation neuve sans utilisateur, exécuter :

```bash
liberty-admin init-db
```

La commande crée le superutilisateur `admin` et affiche une seule fois un mot de passe aléatoire (`--admin-username`, `--password-env` pour les choisir). L'installation Docker la lance d'elle-même. Se connecter une fois, puis utiliser *Liberty Next → Administrer → Accès → Utilisateurs* pour en ajouter d'autres (voir [Utilisateurs](./users.md)).

---

## Étape 2 — Configurer l'OIDC (optionnel) \{#oidc\}

L'OIDC se superpose aux utilisateurs locaux. N'importe quel fournisseur conforme OIDC fonctionne — Liberty découvre les endpoints, les JWKS et les scopes pris en charge depuis le `.well-known/openid-configuration` du fournisseur.

| Fournisseur | Motif d'URL de découverte |
|---|---|
| **Keycloak** | `https://<host>/realms/<realm>/.well-known/openid-configuration` |
| **Azure AD** | `https://login.microsoftonline.com/<tenant>/v2.0/.well-known/openid-configuration` |
| **Auth0** | `https://<tenant>.auth0.com/.well-known/openid-configuration` |
| **Okta** | `https://<tenant>.okta.com/oauth2/default/.well-known/openid-configuration` |
| **Google** | `https://accounts.google.com/.well-known/openid-configuration` |

### Configuration

L'OIDC se règle dans **Liberty Next → Administrer → App → OpenID Connect (SSO)**. Le secret client est chiffré à l'enregistrement, dans une saisie masquée avec un œil pour l'afficher. L'enregistrement s'applique aussitôt — **sans redémarrage** ; la connexion suivante en tient compte.

| Champ | Requis | Remarques |
|---|---|---|
| **Activé** | oui | Affiche **Se connecter avec OIDC** sur l'écran de connexion, vers le fournisseur ; désactivé, le bouton n'apparaît pas. |
| **URL de découverte** | oui | L'URL `.well-known/openid-configuration` du fournisseur. |
| **ID client** | oui | L'identifiant client déclaré chez le fournisseur. |
| **Secret client** | oui | Chiffré à l'enregistrement. |
| **Scopes** | oui | Au moins `openid` ; `email` et `profile` apportent ces claims (`openid email profile` par défaut). |
| **Revendication identifiant** | non | Le claim qui devient le nom d'utilisateur Liberty (`preferred_username` par défaut ; puis `email`, puis `sub` s'il manque). |
| **Revendication e-mail**, **Revendication nom** | non | Les claims qui renseignent l'adresse e-mail et le nom complet. |
| **Attributs depuis les claims (périmètre : attribut → claim)** | non | Une ligne par attribut de l'utilisateur et le claim qui le renseigne à chaque connexion. |
| **URL de redirection (proxy)** | non | Uniquement derrière un proxy inverse qui réécrit l'hôte. |
| **Redirection frontend** | non | Uniquement pour une interface qui gère elle-même les jetons. |

Un claim — identifiant, e-mail, nom, attributs comme claim des rôles — peut être imbriqué : il se désigne alors par son chemin à points (`realm_access.roles`).

### Comptes et rôles \{#oidc-roles\}

La dernière partie de la section — *Comptes et rôles venant du fournisseur d'identité* — décide qui obtient un compte et avec quels rôles. **Les rôles sont définis dans Liberty**, dans Accès : les groupes ou rôles du fournisseur y sont associés, jamais créés à partir d'un jeton.

| Champ | Remarques |
|---|---|
| **Créer le compte à la première connexion** | Coché par défaut : une personne sans compte en obtient un, sans mot de passe local. Décoché : seules les personnes qui ont déjà un compte se connectent. |
| **Rôles donnés à un compte créé** | Les rôles Liberty que reçoit tout compte créé. Aucun (et aucun rôle du fournisseur) : le compte se connecte mais ne voit rien tant qu'un rôle ne lui est pas donné dans Accès. |
| **Domaines de messagerie pour lesquels un compte peut être créé** | Vide = tous. Renseigné (`corp.com`), un compte n'est créé que pour un e-mail de ces domaines : une personne hors de ces domaines, sans e-mail, ou dont l'e-mail est signalé non vérifié par le fournisseur n'en obtient pas. |
| **Claim des rôles** | Le claim qui porte les groupes ou rôles de la personne : `groups`, `roles`, `realm_access.roles`… — une liste, ou un texte séparé par des espaces ou des virgules. Vide : les rôles se gèrent dans Liberty seulement. |
| **Une valeur égale à l'identifiant d'un rôle Liberty donne ce rôle** | Une valeur du claim des rôles identique à l'identifiant d'un rôle donne ce rôle. |
| **Valeur du fournisseur → rôles Liberty** | Une ligne par valeur envoyée par le fournisseur — un nom de groupe, l'identifiant d'un groupe Entra ID — et les rôles Liberty qu'elle donne (**Ajouter une valeur**, **+ rôle…**). |

À chaque connexion, avant l'ouverture de la session, les rôles que donne le fournisseur sont ajoutés au compte, ceux qu'il donnait et n'envoie plus sont retirés, et les rôles donnés dans Liberty restent. Un rôle associé que Liberty ne définit pas est ignoré (signalé une fois dans le journal). Quand Entra ID omet les groupes d'un jeton parce qu'ils sont trop nombreux, les rôles restent en l'état — il faut alors envoyer moins de groupes (un filtre de groupes sur l'application, chez le fournisseur). Dans **Accès → Utilisateurs**, ces comptes portent *SSO* et chaque rôle venant du fournisseur *rôle · SSO* — voir [Utilisateurs](./users.md#sso).

Voir [Paramètres de l'application → OpenID Connect](../settings-app.md#section-4--openid-connect-sso).

### Enregistrer l'URL de redirection auprès du fournisseur

L'URL de redirection attendue par Liberty est :

```
https://<your-framework-host>/auth/oidc/callback
```

L'ajouter dans les *Redirect URIs* du client OAuth2 dans la console du fournisseur. Sans cela, le fournisseur rejette le retour avec `redirect_uri_mismatch`.

---

## Étape 3 — Ce qui se passe à la connexion OIDC \{#oidc-account\}

1. L'utilisateur clique sur **Se connecter avec OIDC** sur l'écran de connexion.
2. Liberty redirige vers le endpoint d'autorisation du fournisseur (`/auth/oidc/login`).
3. L'utilisateur se connecte chez le fournisseur — MFA, réinitialisation de mot de passe, tous les flux propres à l'IdP compris.
4. Le fournisseur renvoie sur `https://<host>/auth/oidc/callback?code=…&state=…`.
5. Liberty échange le code contre un ID token, valide la signature via JWKS, extrait les claims.
6. Liberty retrouve le compte de la personne — **jamais un second compte pour la même personne** :
   - le compte déjà relié à cette identité ;
   - sinon le compte Liberty du même nom d'utilisateur, sinon l'unique compte dont l'e-mail est l'e-mail vérifié du fournisseur (comparé sans tenir compte de la casse ; un e-mail signalé non vérifié par le fournisseur n'est pas retenu). Ce compte est **relié** : il se connecte ensuite par l'authentification unique, et un mot de passe local éventuel est supprimé ;
   - sinon, avec **Créer le compte à la première connexion**, un nouveau compte : le nom d'utilisateur tiré de la revendication identifiant, le nom et l'e-mail des leurs, sans mot de passe local, avec les rôles donnés à un compte créé et ceux qu'associe le fournisseur.
7. À cette connexion comme aux suivantes, le nom, l'e-mail et les attributs sont repris des claims, et les rôles du fournisseur appliqués — voir [Comptes et rôles](#oidc-roles).
8. Liberty émet sa propre paire JWT (accès + rafraîchissement) et l'utilisateur est connecté.

Les jetons du fournisseur **ne sont pas propagés** — Liberty émet de nouveaux jetons avec sa propre clé de signature. La session du fournisseur se termine ; celle de Liberty commence.

### Une connexion refusée \{#oidc-refused\}

Une connexion qui n'aboutit à aucun compte en donne la raison sur la page de retour, dans la langue de l'utilisateur — rien n'est deviné :

| Message | Cause |
|---|---|
| *Vous n'avez pas de compte dans Liberty. Demandez à un administrateur de vous en créer un.* | Aucun compte ne correspond et **Créer le compte à la première connexion** est décoché. |
| *Aucun compte n'est créé pour votre domaine de messagerie. Adressez-vous à un administrateur.* | L'e-mail de la personne est hors des domaines autorisés, absent ou non vérifié. |
| *Le compte Liberty de votre nom d'utilisateur ou de votre e-mail est lié à une autre identité. Adressez-vous à un administrateur.* | Le compte trouvé est déjà relié à une autre identité du fournisseur. |
| *Plusieurs comptes Liberty ont votre adresse e-mail. Demandez à un administrateur de n'en garder qu'un.* | Deux comptes portent cet e-mail : un administrateur n'en garde qu'un. |
| *Votre compte est désactivé. Adressez-vous à un administrateur.* | Le compte est désactivé dans Accès. |

---

## Les utilisateurs OIDC dans la page Accès

Un compte qui se connecte par OIDC apparaît dans *Liberty Next → Administrer → Accès → Utilisateurs* à sa première connexion — ou avant, quand un administrateur le prépare avec **Se connecte par le SSO seulement (sans mot de passe)** et ses rôles. La liste le signale par *SSO*, et chaque rôle venant du fournisseur par *rôle · SSO*. Voir [Utilisateurs → Comptes en authentification unique](./users.md#sso).

Un utilisateur connecté par OIDC n'a pas de mot de passe local : sa fenêtre **Profil** n'a pas d'onglet Sécurité.

---

## Jetons — la paire JWT

À chaque connexion réussie (locale ou OIDC), Liberty émet deux jetons :

| Jeton | Durée de vie par défaut | Ce qu'il transporte |
|---|---|---|
| **Jeton d'accès** | 1 heure | Le `username`, les rôles, les permissions, les attributs et le périmètre de données calculé. Envoyé à chaque appel API en `Authorization: Bearer <token>`. |
| **Jeton de rafraîchissement** | 14 jours | Sert à `POST /auth/refresh` pour émettre un nouveau jeton d'accès sans ressaisir les identifiants. |

**Les jetons de rafraîchissement sont à usage unique.** Chaque `POST /auth/refresh` renvoie un nouveau jeton de rafraîchissement et consomme celui présenté. Le même jeton présenté de nouveau plus de 60 secondes après (deux onglets en concurrence) est refusé. Un client d'API doit conserver le jeton de rafraîchissement de chaque réponse. Le renouvellement relit aussi l'utilisateur : un utilisateur désactivé est refusé, et les changements de rôles, d'attributs et de périmètre s'appliquent dès ce moment.

### Rafraîchissement silencieux

Le rafraîchissement est **silencieux** — l'opérateur ne voit jamais de message « session expirée » sur une session active dans le navigateur :

- Un **minuteur proactif** déclenche le rafraîchissement peu avant l'expiration du jeton d'accès, pour que l'appel API suivant embarque déjà un jeton neuf.
- Tout appel API qui revient en **401** déclenche un rafraîchissement suivi d'un nouvel essai : Liberty demande au serveur un nouveau jeton d'accès à partir du jeton de rafraîchissement, rejoue la requête initiale et renvoie le résultat à l'appelant. Ce 401 unique est transparent pour le code appelant.
- Si le rafraîchissement lui-même est refusé (jeton de rafraîchissement expiré ou révoqué), l'écran de connexion reprend la main — c'est le seul chemin qui redemande une authentification.

Les deux mécanismes se complètent. Le minuteur proactif couvre le cas courant d'une session assez calme pour qu'aucune requête ne tombe sur le jeton en fin de vie ; le rejeu sur 401 rattrape le cas limite où le minuteur a manqué (onglet en pause, appareil qui sort de veille). Ensemble, ils font traverser à une session active la fin du TTL du jeton d'accès sans coupure visible.

---

## Un jeton pour un autre système \{#api-token\}

Un autre système — une interface, un script, le serveur d'un partenaire — peut appeler les routes `/api` de Liberty au nom d'un utilisateur, avec un jeton personnel au lieu d'une connexion.

1. Un rôle donne la permission : **Administrer → Accès**, un rôle, **Autres accès**, type **Point d'accès API**, première ligne — **Appeler les routes /api depuis un autre système — créer un jeton d'API** (`token:api`).
2. L'utilisateur ouvre son profil — son nom dans la barre du haut —, onglet **Jetons d'accès**, **Pour un autre système (API)** : la page donne l'**Adresse de l'API** et la façon d'envoyer le jeton ; **Valable (jours)** (90 par défaut), puis **Créer un jeton**. Le jeton n'est affiché qu'une fois et n'est pas conservé : il se copie aussitôt.
3. L'autre système l'envoie à chaque appel : `Authorization: Bearer <jeton>`. Les routes sont décrites dans **Liberty Next → Documenter → Référence de l'API** — voir [Référence de l'API REST](../../../references/rest-api.md).

```bash
curl -H "Authorization: Bearer $LIBERTY_TOKEN" \
     "https://liberty.example.com/api/sql/crm/customers_get?limit=50"
```

| Règle | Effet |
|---|---|
| Où il est accepté | Sur les routes `/api/…` seulement — jamais l'administration (`/admin`), `/auth` ni l'assistant. |
| Au nom de qui | Le compte tel qu'il est à chaque appel : les permissions de ses rôles et son périmètre de données — **jamais en superutilisateur**, même quand le compte en est un. |
| Durée | **Valable (jours)**, plafonnée par **Jeton d'API le plus long (jours)** dans **Liberty Next → Administrer → App → Connexion** (366 par défaut). |
| Fin | À son expiration, quand le compte est désactivé, supprimé ou perd `token:api`, et quand son mot de passe change — le moyen de mettre fin à un jeton qui a fuité. Le jeton d'un compte supprimé n'est jamais accepté pour un compte recréé sous le même nom. |
| Distinct de celui de Claude | Le jeton pour Claude (MCP) et le jeton pour un autre système sont refusés là où va l'autre. |

---

## Trop d'échecs de connexion \{#throttle\}

Après 10 échecs de connexion pour un même nom d'utilisateur en 5 minutes, `/auth/login` répond *429 — Too many failed logins — try again in N s* jusqu'à la fin de la fenêtre. Depuis une même adresse cliente, la limite est cinq fois plus haute. Une connexion réussie remet le compteur de cet utilisateur à zéro.

Les compteurs sont tenus en mémoire par le serveur : un redémarrage les remet à zéro.

---

## Se déconnecter

La déconnexion est **uniquement côté client** — le jeton d'accès est retiré du stockage local et l'utilisateur est redirigé vers l'écran de connexion. Le jeton en lui-même reste valide jusqu'à expiration de son TTL (il ne peut simplement plus être présenté sans le stockage).

Les onglets ouverts et la page de retour appartiennent à la personne qui les a ouverts : une autre personne qui se connecte dans le même onglet du navigateur part de sa propre page d'accueil, tandis que la même personne qui se reconnecte retrouve ses onglets.

Pour les installations OIDC qui souhaitent une **déconnexion côté fournisseur** (terminer aussi la session de l'IdP), pointer le *Post-logout redirect URI* du fournisseur sur Liberty et configurer son endpoint de fin de session. Liberty n'initie pas lui-même la déconnexion du fournisseur.

---

## Pièges courants

| Erreur | Symptôme | Correction |
|---|---|---|
| L'URL de redirection déclarée chez le fournisseur diffère de celle de Liberty. | La connexion renvoie `redirect_uri_mismatch`. | Enregistrer l'URL exacte envoyée par Liberty — schéma et port compris. |
| L'**URL de découverte** renvoie 404 ou du HTML. | La connexion échoue au démarrage avec une erreur de config. | Vérifier l'URL — la plupart des fournisseurs ajoutent `/.well-known/openid-configuration` à une URL de base ; Liberty attend le chemin complet. |
| La **Revendication identifiant** est absente du jeton. | La première connexion échoue avec « no username ». | Soit changer le claim pour un que l'IdP émet réellement (`email` convient à la plupart), soit configurer l'IdP pour qu'il émette le claim attendu. |
| Un utilisateur OIDC se connecte mais voit une application vide. | Le compte a été créé sans rôle : aucun rôle du fournisseur et aucun **Rôles donnés à un compte créé**. | Attribuer les rôles dans *Liberty Next → Administrer → Accès → Utilisateurs*, ou associer les groupes du fournisseur — voir [Comptes et rôles](#oidc-roles). |
| Un rôle du fournisseur n'est pas donné. | Sa valeur ne figure pas dans **Valeur du fournisseur → rôles Liberty**, ou le rôle associé n'existe pas dans Liberty (le journal du serveur le signale une fois). | Ajouter la ligne, ou créer le rôle dans Accès. |
| *Le compte Liberty de votre nom d'utilisateur ou de votre e-mail est lié à une autre identité.* | Le compte est relié à une autre identité du fournisseur. | Un administrateur vérifie à quelle identité appartient le compte. |
| OIDC configuré mais non activé. | L'écran de connexion n'affiche pas le bouton **Se connecter avec OIDC**. | Cocher **Activé**. |

---

## Suite

- [Utilisateurs](./users.md) — ajouter des utilisateurs locaux, gérer les comptes en authentification unique, attribuer des rôles.
- [Rôles et permissions](./roles-and-permissions.md) — ce qu'il faut attribuer une fois l'utilisateur connecté.
- [Concepts → Authentification](./sign-in.md) — la référence détaillée.
