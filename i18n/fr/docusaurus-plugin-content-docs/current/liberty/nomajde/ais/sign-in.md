---
title: AIS quand WebLogic refuse Basic
description: "Quand le WebLogic d'un serveur AIS JD Edwards refuse l'authentification HTTP Basic (chaque appel reçoit la page 401 de WebLogic), le connecteur AIS de Liberty se connecte avec l'utilisateur et le mot de passe dans le corps de la demande de jeton et envoie le jeton d'AIS dans l'en-tête jde-AIS-Auth : ce qu'il faut vérifier, régler, tester."
keywords: [Nomajde, JD Edwards, AIS, WebLogic, HTTP Basic, 401 Unauthorized, enforce-valid-basic-auth-credentials, tokenrequest, jde-AIS-Auth, 444, OAuth2, connexion]
---

# AIS quand WebLogic refuse Basic

Le connecteur AIS de Liberty (`ais_connection`) est livré en **HTTP Basic** : l'utilisateur et le mot de passe dans un en-tête à chaque appel. AIS l'accepte, mais le serveur WebLogic devant lui peut le refuser. Alors chaque appel échoue — l'onglet **Test** du connecteur affiche un `401` dont le corps est la page HTML de WebLogic (*Error 401--Unauthorized*), reçue en quelques millisecondes.

Le connecteur peut se connecter de l'autre façon documentée par AIS : l'utilisateur et le mot de passe **dans le corps** de la demande de jeton, puis le jeton d'AIS **dans l'en-tête `jde-AIS-Auth`** de chaque appel. Rien ne change côté AIS ni WebLogic. Il faut Liberty Next 7.0.121 et liberty-apps 0.1.62 ou plus récents.

---

## Pourquoi WebLogic le refuse

Par défaut, WebLogic vérifie chaque en-tête `Authorization: Basic` parmi **ses propres** utilisateurs (`enforce-valid-basic-auth-credentials = true` dans le `config.xml` du domaine). Un utilisateur JD Edwards n'en fait pas partie : WebLogic répond `401` avant qu'AIS ne voie l'appel. Le passer à `false` et redémarrer le domaine est l'autre solution — côté client, et pas toujours acceptée.

## Vérifier que c'est la cause

Depuis le serveur Liberty, avec un utilisateur AIS (le mot de passe est saisi sans être affiché ni gardé) :

```bash
read -p "JDE user: " U; read -s -p "Password: " P; echo
URL=https://<serveur-ais>/jderest/v2/tokenrequest

# les identifiants dans le corps : WebLogic ne les regarde pas
curl -s -o /dev/null -w "body:  %{http_code}\n" -X POST -H "Content-Type: application/json" \
     -d "{\"deviceName\":\"test\",\"username\":\"$U\",\"password\":\"$P\"}" $URL

# les identifiants en Basic, comme le connecteur livré les envoie
curl -s -o /dev/null -w "basic: %{http_code}\n" -X POST -H "Content-Type: application/json" \
     -u "$U:$P" -d '{"deviceName":"test"}' $URL
unset P
```

| Résultat | Sens |
|---|---|
| `body: 200`, `basic: 401` | WebLogic refuse Basic : régler le connecteur comme ci-dessous. |
| Les deux en `401` avec la page HTML de WebLogic | Quelque chose devant AIS (un répartiteur de charge, un proxy) refuse l'appel. |
| Les deux refusés avec un message JSON | L'utilisateur, le mot de passe ou l'environnement est faux. |

Le type de connexion *nom d'utilisateur et mot de passe* doit être autorisé dans Server Manager (serveur AIS → *Security settings*) ; `body: 200` montre qu'il l'est.

## Régler le connecteur

*Liberty → Connecteurs → `ais_connection` → Authentification* :

| Champ | Valeur |
|---|---|
| **Méthode** | *OAuth2 / JWT* |
| **Chemin du point d'accès** | `/tokenrequest` |
| **Content-Type du corps** | `application/json` |
| **Modèle du corps** | `{"deviceName":"liberty","username":"{{username}}","password":"{{password}}"}` |
| **Champ du jeton** | `userInfo.token` |
| **Jeton envoyé dans** | `jde-AIS-Auth` |
| **Se reconnecter sur** | `444` |

Dans les **En-têtes par défaut**, ajouter `jde-AIS-Auth-Device:liberty` à côté de `Accept-Encoding:identity` : AIS attend qu'un jeton demandé avec un nom d'appareil soit utilisé avec lui.

Le compte et l'adresse ne changent pas : ce sont toujours ceux du pool du serveur AIS (`jde_ais`), et `/tokenrequest` se lit sous son adresse `…/jderest/v2`. Les points d'accès ne changent pas non plus : chaque appel porte le jeton dans son en-tête.

En TOML, les mêmes réglages :

```toml
[connectors.ais_connection]
server = "jde_ais"
auth_type = "oauth2"
auth_token_endpoint = "/tokenrequest"
auth_token_body = '{"deviceName":"liberty","username":"{{username}}","password":"{{password}}"}'
auth_token_field = "userInfo.token"
auth_token_header = "jde-AIS-Auth"
auth_token_refresh_on = [444]

[connectors.ais_connection.default_headers]
Accept-Encoding = "identity"
jde-AIS-Auth-Device = "liberty"
```

Une mise à jour des applications sous licence garde ces réglages : ce sont ceux de l'installation.

## Comment cela fonctionne ensuite

- **Une session AIS pour le connecteur.** Le premier appel se connecte ; les autres utilisent le même jeton, y compris plusieurs à la fois. AIS ferme une session au délai réglé dans Server Manager (`rest.ini`) puis répond `444` *Invalid Token* : le connecteur se reconnecte et refait l'appel une fois.
- **Un Service à étapes de formulaire garde sa propre session** — les saisies de factures et de pièces fournisseurs, voir [Une saisie sur plusieurs formulaires, une session](./services.md#service-session). Elle est ouverte par `ais_session_start` et fermée par `ais_session_end` **sans** le jeton du connecteur : AIS rend la session du jeton qu'on lui envoie, et la déconnexion du Service aurait fermé celle du connecteur. `ais_session_start` se connecte avec l'utilisateur et le mot de passe dans son corps (cela marche aussi en Basic). Les enchaînements de formulaires de Nomajde et la question du format de date du compte ouvrent leur session de la même façon.
- **Une connexion qu'AIS refuse** arrête l'appel avant son envoi ; l'erreur dit ce qu'AIS a répondu.

Un point d'accès qui se connecte lui-même — un appel à `/tokenrequest` — a besoin de l'utilisateur et du mot de passe dans son corps, comme `get_token_for_ais` et `ais_session_start`. Les autres n'ont besoin de rien : le jeton va dans l'en-tête. Un point d'accès écrit à la main qui appelle `/tokenrequest` avec seulement `{"deviceName": …}` est refusé par AIS avec *The list of Environments and Roles was returned unexpectedly* : ajouter `"username": "{{username}}", "password": "{{password}}"` à son corps.

## Tester

1. *Liberty → Connecteurs → `ais_connection` → Test*, point d'accès `get_token_for_ais` : `200` et un jeton. Le Test se connecte d'abord ; une connexion refusée affiche le statut et le message d'AIS.
2. N'importe quel point d'accès de lecture (une table, un formulaire) : les lignes reviennent.
3. Un Service à étapes de formulaire — les [intégrations ERP](../../../nomaubl/management/erp-integrations.md) en mode test, par exemple.

L'onglet Test envoie le connecteur **tel que l'éditeur le tient** : après une modification du fichier (une mise à jour, un rechargement), fermer le connecteur et le rouvrir avant de tester.
