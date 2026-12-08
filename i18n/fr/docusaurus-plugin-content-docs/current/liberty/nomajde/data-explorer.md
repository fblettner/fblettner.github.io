---
title: Explorateur de données
description: "L'analyse libre des données de sécurité, de développement et de montée de version de JD Edwards EnterpriseOne dans l'explorateur de données de Nomajde : les modèles Sécurité, Développement et Analyse de montée de version, leurs analyses et leur tableau de bord livrés, les modèles fournis par les préréglages JDE, et les libellés du dictionnaire de données."
keywords: [Nomajde, explorateur de données, JD Edwards, JDE, sécurité, utilisateurs, rôles, enregistrements de sécurité, sécurité UDO, environnements, Object Librarian, préréglages, dictionnaire de données]
---

# Explorateur de données

**Explorateur de données**, juste sous **Vue d'ensemble** dans le menu de Nomajde, ouvre l'explorateur sur les données de JD Edwards EnterpriseOne : lignes, mesures, filtres et période choisis dans une liste de champs, présentés en tableau, en croisé, en graphique ou en KPI, puis enregistrés, partagés, réunis en tableau de bord et exportés. Les chiffres sont lus en direct dans JD Edwards, avec les droits de l'utilisateur.

Le fonctionnement de l'explorateur est décrit dans la [documentation de Liberty Next](../framework/explorer/analysis.md). Cette page présente ce que livre Nomajde. Chaque modèle, ses entités, ses analyses et ses tableaux de bord livrés portent leur nom dans la langue de l'utilisateur.

---

## Sécurité \{#security\}

Les utilisateurs (F0092) avec leur nom du carnet d'adresses, leurs relations de rôles (F95921) et leurs rôles (F00926), leurs enregistrements de sécurité (F00950) et leur sécurité UDO (F00950W), leurs environnements (F0093).

**Analyses** : *Utilisateurs*, *Utilisateurs par type*, *Utilisateurs par langue*, *Utilisateurs ayant le plus de rôles*, *Utilisateurs par rôle*, *Enregistrements de sécurité par type*, *Objets sécurisés par utilisateur ou rôle*, *Environnements par utilisateur*.

**Tableau de bord** *Vue d'ensemble de la sécurité* : les utilisateurs par type, les rôles qui comptent le plus de membres, les utilisateurs qui cumulent le plus de rôles, les enregistrements de sécurité par type.

---

## Développement \{#development\}

L'Object Librarian (F9860) : les objets par type et par code produit.

**Analyses** : *Objets par type*, *Objets par code produit*.

---

## Analyse de montée de version \{#upgrade\}

Le modèle **Analyse de montée de version** porte les objets de l'[analyse de montée de version](./upgrade/analysis.md) : nature, reprise, complexité, jours, module, personne affectée, statut, utilisation.

**Analyses** : *Reprise par complexité et type d'objet*, *Jours de reprise par complexité et type d'objet*, *Jours de reprise par responsable et module*, *Les objets du client par nature*.

---

## Modèles fournis par les préréglages JDE \{#presets\}

Nomajde livre aussi **dix-huit modèles sur les modules JD Edwards** — ceux des préréglages JD Edwards de l'[assistant de création d'écran](../framework/build/screen-assistant.md), construits d'après les modèles de données Oracle E1 : la table pivot et les tables qui s'y rattachent.

| Domaine | Modèles |
|---|---|
| Carnet d'adresses | Carnet d'adresses — fiche complète (fiche principale, contacts, client, fournisseur). |
| Comptabilité générale | Grand livre (F0911), Soldes des comptes (F0902). |
| Comptabilité fournisseurs | Grand livre fournisseurs (F0411), Paiements (F0413). |
| Comptabilité clients | Grand livre clients (F03B11), Encaissements (F03B13). |
| Stocks | Article (F4101). |
| Ventes | Commande client (F4201), Historique des ventes (F42019 + F42119). |
| Achats | Commande d'achat (F4311, une ligne par ligne de commande), Réceptions (F43121, une ligne par réception ou rapprochement), Cheminement des réceptions (F43092, une ligne par étape de cheminement : quai, contrôle, transfert, stock). |
| Production | Ordre de fabrication (F4801), Coût de production (F3102). |
| Données techniques | Nomenclature (F3002), Gamme (F3003). |
| Calcul des coûts | Composants du coût d'article (F30026). |

Ils figurent dans le sélecteur de modèle avec les autres, regroupés par domaine (*JDE · Accounts Payable*, *JDE · Sales*…) ; l'en-tête de la page indique *fourni par le préréglage « … »*. Ce sont des modèles à part entière : dans le concepteur de l'explorateur (**Liberty Next → Analyse → Explorateur**), un superutilisateur en ouvre un et le modifie comme un modèle créé à la main — ses entités sur les vraies colonnes des tables, sa table pivot, ses relations. Leurs champs portent d'emblée les libellés du dictionnaire de données JD Edwards (en anglais, la langue de ce dictionnaire).

Les montants JD Edwards s'affichent en unités réelles : les décimales du dictionnaire de données s'appliquent aux tableaux, aux totaux et aux filtres.

---

## Libellés issus du dictionnaire de données \{#dictionary\}

Une colonne sans entrée de dictionnaire affiche son nom de colonne brut. Un superutilisateur voit sur la page de l'explorateur combien de colonnes sont dans ce cas, et **Créer les entrées depuis le dictionnaire de données** les complète en un clic à partir du dictionnaire de données JD Edwards (description, type, décimales, liste UDC). La [tâche de rafraîchissement du dictionnaire](./jobs.md#dictionary) fait de même pour tous les modèles, ou pour un seul.

---

## L'assistant sur cette page \{#ai\}

Sur la page de l'explorateur, l'assistant propose de créer ce que l'utilisateur décrit : *Crée une analyse des utilisateurs par rôle*, *Crée un tableau de bord avec les analyses de ce modèle*. Il construit l'analyse sur le modèle, la vérifie en l'exécutant, puis l'enregistre — en privé, sauf demande de partage. Voir [Assistant IA](../framework/ai-assistant.md#tools).

---

## Qui voit quoi \{#access\}

Un modèle est proposé aux titulaires d'un rôle qui l'accorde (**Explorateur de données** dans l'onglet [**Autres accès**](../framework/build/secure/roles-and-permissions.md#other) du rôle). Le périmètre de données des rôles de l'utilisateur s'applique à chaque analyse.
