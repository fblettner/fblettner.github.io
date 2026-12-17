---
title: Configurer
description: "Après l'installation, chaque connecteur, intervalle d'ordonnanceur et paramètre opérationnel se configure depuis Paramétrage → Administration → Paramètres et la page des tâches planifiées — sans édition manuelle des fichiers de configuration. Démarrer le service, installer l'application NomaUBL, puis parcourir les paramètres, quel que soit le système source (JD Edwards, SAP, NetSuite, ERP spécifique)."
keywords: [NomaUBL, configurer, post-installation, paramètres, paramétrage, connecteurs base de données, connecteurs API, connecteurs FTP, paramètres système, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Configurer

La configuration post-installation de NomaUBL se fait **intégralement depuis les écrans**. Chaque connexion base de données, point d'accès API, serveur FTP et paramètre global dispose de son entrée sous **Paramétrage → Administration → Paramètres**, et chaque intervalle de tâche de son éditeur sous **Synchronisation → Tâches planifiées** — aucune retouche manuelle de `config.json` n'est nécessaire.

Le déroulé est le suivant :

1. L'étape `install` ([Installation et arborescence](./install-and-layout.md)) écrit un `config.json` initial avec des emplacements de connecteurs vides.
2. Le service se démarre via le wrapper — `./nomaubl.sh start <env>` sous Linux / macOS, `nomaubl.cmd start <env>` sous Windows. Voir [Supervision du service](./service-and-systemd.md). Le service démarre même sans identifiants.
3. L'application NomaUBL est installée dans Liberty Next et reliée à l'environnement — voir [Installer l'application](./application.md).
4. Ouvrir **Paramétrage → Administration → Paramètres** et configurer chaque connecteur depuis son entrée. La page présente les paramètres de NomaUBL regroupés par domaine ; sa recherche trouve un paramètre, ou un champ qu'il contient.

Cette page est la **carte de transition** entre l'installation et la section Configuration existante. Chaque lien ci-dessous renvoie à un écran à parcourir pour rendre le service opérationnel.

---

## Où se configure quoi

| Sujet | Entrée des paramètres | Ce qui se renseigne |
|---|---|---|
| **Base de données propre de NomaUBL** (les tables F564* — factures, cycle de vie, authentification, notifications). | *Plateforme* › **Base NomaUBL** — voir [Base NomaUBL](../configuration/database-connectors/nomaubl.md) | URL JDBC, identifiants, schéma, catalogue de tables, action *Initialize* en un clic pour amorcer le schéma. Oracle et PostgreSQL sont pris en charge. |
| **Base de données source JD Edwards** (lectures BIP / archive — installations JDE uniquement). | *Plateforme* › **Base JD Edwards** — voir [Base JD Edwards](../configuration/database-connectors/jdedwards.md) | URL JDBC, identifiants, noms des tables BIP. À ignorer pour les installations hors JDE. |
| **Plateforme Agréée** (API REST) ainsi que toute autre API utilisée par l'installation. | *Connecteurs API* — voir [Connecteurs API](../configuration/api-connectors.md) | URL de base, authentification (OAuth2 / Bearer / Basic / clé API), catalogue de points d'accès avec testeur intégré. |
| **Source FTP / SFTP** (en cas d'extraction de fichiers spool via FTP). | *Connecteurs FTP* — voir [Connecteurs FTP](../configuration/ftp-connectors.md) | Hôte, port, identifiants, répertoire de base. |
| **Lectures SQL personnalisées** (ERP source hors JDE — SAP, NetSuite, ERP spécifique). | *Connecteurs SQL* — voir [Connecteurs SQL](../configuration/sql-connectors.md) | SQL par requête avec paramètres de liaison. |
| **Paramètres système** — répertoire applicatif, répertoires de batch, SMTP, assistant IA, licence, connexion. | *Plateforme* › **Dossiers et environnement**, **Traitement**, **Journal du serveur**, **Rendu PDF**, **E-mail**, **Assistant IA**, **Licence** ; *Sécurité* › **Authentification** ; *Tâches et entrées* › **Réglages des tâches** — voir [Global](../configuration/system/global.md) | Une entrée par bloc des paramètres globaux. |
| **Intervalles des tâches** (import plateforme, récupération des statuts, accusés de réception de l'e-reporting et des statuts, paiements…). | **Synchronisation → Tâches planifiées** — voir [Tâches planifiées](../sync/scheduled-jobs/overview.md) | L'intervalle de chaque tâche dans son éditeur ; `0` la désactive. |
| **Paramètres e-invoicing** (choix du connecteur PA, validation, mode d'envoi). | *Facturation électronique* › **Facturation électronique** — voir [E-invoicing](../configuration/system/einvoicing.md) | Valeurs par défaut par environnement. |
| **Paramètres e-reporting**. | *E-reporting* › **E-reporting** — voir [E-reporting](../configuration/system/ereporting.md) | Même structure. |
| **E-directory** (recherche PPF + INSEE). | *Facturation électronique* › **Recherche annuaire** — voir [E-directory](../configuration/system/edirectory.md) | Point d'accès / identifiants. |
| **Extraction de la file d'impression** (filtres de rapports BIP qui pilotent les exécutions `-fetch-all bip`). | *Tâches et entrées* › **File d'impression JD Edwards (BIP)** — voir [Fetch invoices](../configuration/system/fetch-invoices.md) | Filtres par rapport. |
| **Types de documents** et **statuts**. | *Facturation électronique* › **Types de document**, **Catalogue des statuts** — voir [Types de document](../configuration/system/document-types.md) / [Statuts](../configuration/system/statuses.md) | Éditeurs de catalogue. |
| **Listes de référence, listes personnalisées, vues de liste**. | *Données de référence*, *Données propres*, *Vues et affichage* › **Vues de liste** — voir [Listes de référence](../configuration/reference-lists.md) et pages associées. | Éditeurs par liste. |
| **Utilisateurs et rôles**. | **Paramétrage → Utilisateurs et sécurité → Sécurité** — voir [Utilisateurs](../configuration/security/users.md) / [Rôles](../configuration/security/roles.md) | Identité et autorisations. |

---

## L'ordre pragmatique

Pour monter un environnement neuf, parcourir les entrées dans cet ordre :

1. **[Base NomaUBL](../configuration/database-connectors/nomaubl.md)** — premier raccordement à faire. *Initialize* crée chaque table NomaUBL et provisionne l'utilisateur `admin` par défaut ; sans cela, rien d'autre ne peut fonctionner.
2. **[Base JD Edwards](../configuration/database-connectors/jdedwards.md)** — uniquement si la source est JDE ; à ignorer sinon.
3. **[Connecteurs API](../configuration/api-connectors.md)** — raccorder la Plateforme Agréée. Le testeur intégré permet de confirmer le bon fonctionnement de l'authentification avant de poursuivre.
4. **[E-mail, Assistant IA, Authentification](../configuration/system/global.md)** — SMTP pour les notifications sortantes, clé IA optionnelle, secret d'utilisateur représenté de l'[application](./application.md#acting-user).
5. **[Facturation électronique](../configuration/system/einvoicing.md)** + **[E-reporting](../configuration/system/ereporting.md)** — choix du connecteur PA et des valeurs par défaut.
6. **[Tâches planifiées](../sync/scheduled-jobs/overview.md)** — régler l'intervalle de chaque tâche utile à l'environnement.
7. **[Sécurité](../configuration/security/users.md)** — remplacer l'`admin` par défaut par des comptes nominatifs.

Le reste peut attendre qu'un document réel circule dans la chaîne.

---

## Ce qui se trouve sur disque

`config.json`, `xdo.cfg`, `config-documents.json` et `config-lists.json` se trouvent dans `<envDir>/config/` — ils forment le **stockage** derrière les paramètres. Chaque enregistrement depuis un écran des paramètres réécrit l'un de ces fichiers ; en pratique, ils ne s'ouvrent jamais dans un éditeur de texte.

Les deux cas où l'accès direct au fichier se justifie :

| Cas | Quoi |
|---|---|
| Promouvoir un environnement entièrement configuré vers un nouveau serveur. | Copier l'ensemble du répertoire `<envDir>/config/` ainsi que le fichier `.nomaubl-master.key`. La prochaine installation sur la machine cible réutilise la configuration existante (l'installeur ignore les fichiers déjà présents). |
| Restauration depuis sauvegarde. | Idem — les quatre fichiers de configuration et la clé maîtresse forment l'état canonique. À conserver avec la sauvegarde base de données. |

Pour les **valeurs secrètes chiffrées** (blocs `ENC:<…>` dans la configuration enregistrée), le fichier de clé maîtresse `<envDir>/.nomaubl-master.key` est ce qui les déchiffre. **Il est essentiel de le sauvegarder en parallèle de la configuration** — sa perte oblige à ressaisir chaque identifiant à la main.

---

## Quand quelque chose ne fonctionne pas

Chaque écran de configuration porte son propre bouton *Test connection* (ou *Test endpoint*, *Validate schema*, selon le connecteur). Il convient de s'en servir — ces tests sont plus fiables qu'une lecture de log pour diagnostiquer une coquille dans une URL JDBC ou une portée OAuth manquante.

Pour un diagnostic plus profond — *le service ne démarre pas*, *l'ordonnanceur ne s'active pas*, *la base renvoie Connection refused* — se reporter à [Monitoring → Service et logs](../monitoring/service-and-logs.md) et à [Management → Ligne de commande](../management/command-line.md).

---

## Et ensuite

- [Service et systemd](./service-and-systemd.md) — rendre le service persistant au démarrage.
- [Configuration → Database Connectors → NomaUBL](../configuration/database-connectors/nomaubl.md) — le premier raccordement à faire.
- [Monitoring → Overview](../monitoring/overview.md) — ce qu'il convient de surveiller une fois le service en marche.
