---
title: Rapport d'implémentation
description: "Produire la documentation technique et fonctionnelle d'une instance NomaUBL à partir de sa configuration et de sa base — contexte, architecture, règles de gestion, documents, transformation UBL et correspondances, réglages de plateforme, exploitation, sécurité et référentiels — en PDF ou en Markdown, en français ou en anglais, secrets masqués."
keywords: [NomaUBL, rapport d'implémentation, documentation, documentation technique, documentation fonctionnelle, PDF, Markdown, configuration, correspondance UBL, BT, pré-transformation, XSL, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Rapport d'implémentation

Le **Rapport d'implémentation** rédige la documentation de l'instance sur laquelle on est connecté : ce qui est configuré, comment chaque document devient un UBL, quelles règles s'appliquent, qui peut faire quoi. Tout est lu dans les fichiers de configuration et dans la base au moment de la génération : le rapport décrit donc toujours l'instance telle qu'elle fonctionne au moment de la génération, quel que soit le système source (JD Edwards, SAP, NetSuite ou ERP personnalisé).

Usages courants : le dossier de passation d'un projet, la description demandée par un auditeur ou un conseil fiscal, l'état des lieux avant une mise à jour, la référence qu'une équipe de support garde à côté de l'instance de production.

Accès : **Rapports → Rapport d'implémentation**.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpi-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpi-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpi-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpi-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#rpi-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="80" width="720" height="118" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport d'implémentation</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">L'instance décrite depuis sa configuration et sa base, pour sa documentation. Secrets masqués.</text>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RÉGLAGES</text>
  <rect x="837" y="88" width="111" height="22" rx="5" fill="url(#rpi-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="892.5" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Faire le rapport</text>
  <line x1="240" y1="112" x2="960" y2="112" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE EN COUVERTURE</text>
  <rect x="252" y="138" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="152.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Vide : aujourd'hui</text>
  <text x="430" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LANGUE</text>
  <rect x="430" y="137" width="123" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="431" y="138" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="462.0" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Français</text>
  <line x1="494" y1="142" x2="494" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="523.5" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">English</text>
  <text x="573" y="132" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FORMAT</text>
  <rect x="573" y="137" width="103" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="574" y="138" width="37" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="592.5" y="152.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <line x1="612" y1="142" x2="612" y2="156" stroke="#334155" strokeWidth="1"/>
  <text x="644.0" y="152.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Markdown</text>
  <rect x="252" y="175" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Afficher les clés techniques à côté des réglages</text>
  <text x="240" y="220" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECTIONS</text>
  <text x="240" y="238" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">9 sur 11 cochées   Toutes   Aucune</text>
  <rect x="240.0" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,261.5 L254.8,263.8 L258.8,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Contexte</text>
  <text x="267.0" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">L'instance, son environnement, connexions</text>
  <rect x="482.7" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,261.5 L497.46666666666664,263.8 L501.46666666666664,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Architecture</text>
  <text x="509.66666666666663" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Composants et chaîne de traitement</text>
  <rect x="725.3" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,261.5 L740.1333333333332,263.8 L744.1333333333332,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Fonctionnement et règles de gestion</text>
  <text x="752.3333333333333" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Pages, cycle de vie, modification, renvoi</text>
  <rect x="240.0" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,309.5 L254.8,311.8 L258.8,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Documents</text>
  <text x="267.0" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Source, fichiers, options, règles, modèle PDF</text>
  <rect x="482.7" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,309.5 L497.46666666666664,311.8 L501.46666666666664,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Transformation UBL et règles</text>
  <text x="509.66666666666663" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Défauts, sociétés, correspondances, paquets</text>
  <rect x="725.3" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,309.5 L740.1333333333332,311.8 L744.1333333333332,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Réglages de plateforme</text>
  <text x="752.3333333333333" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Types de document, connexion, Explorateur</text>
  <rect x="240.0" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,357.5 L254.8,359.8 L258.8,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Exploitation</text>
  <text x="267.0" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tâches, dossiers, notifications, actions</text>
  <rect x="482.7" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,357.5 L497.46666666666664,359.8 L501.46666666666664,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Sécurité</text>
  <text x="509.66666666666663" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Rôles et utilisateurs</text>
  <rect x="725.3" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,357.5 L740.1333333333332,359.8 L744.1333333333332,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Référentiels</text>
  <text x="752.3333333333333" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Statuts, listes de référence et tables</text>
  <text x="240" y="404" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">… et 2 autres</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Réglages</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que couvre le rapport</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="20" y="166" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="181" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Langue et format</text>
  <text x="30" y="194" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF, ou Markdown lu ici</text>
  <line x1="200" y1="183.0" x2="430" y2="149" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections en cartes</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Toutes / Aucune, une ligne chacune</text>
  <line x1="200" y1="277.0" x2="240" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Faire le rapport</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">produit aussitôt</text>
  <line x1="1000" y1="97.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
  <rect x="1000" y="174" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="189" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Option</text>
  <text x="1010" y="202" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">clés à côté des réglages</text>
  <line x1="1000" y1="191.0" x2="948" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpi-arrow)"/>
</svg>

| Contrôle | Description |
|---|---|
| **Langue** | **Français** ou **English**. Par défaut, la langue de l'interface. Les libellés des réglages, des statuts et des listes suivent la langue choisie. |
| **Date en couverture** | Texte libre imprimé sur la page de garde (par ex. *Mise en production V2*). Vide = date du jour. |
| **Afficher les clés techniques à côté des réglages** | Ajoute la clé de configuration après chaque libellé (`Allow reprocess · allowReprocess`). Utile pour un lecteur technique ; désactivé par défaut. |
| **Format** | **PDF** *(par défaut)* ou **Markdown**. |
| **Sections** | Une carte par section avec une ligne sur son contenu ; les neuf premières sont cochées par défaut, les deux annexes sont facultatives en raison de leur longueur. L'en-tête indique le nombre et les liens **Toutes** / **Aucune**. |
| **Faire le rapport** | Produit aussitôt le fichier et le télécharge — *Télécharger à nouveau* le garde à portée de main ; un rapport Markdown s'affiche aussi dans la page. Une copie est conservée dans le dossier `reports` de l'environnement (`<appHome>/<env>/reports/nomaubl-implementation-<date>-<heure>.pdf` ou `.md`). |

---

## Contenu du rapport

### L'instance et son fonctionnement \{#contents-instance\}

| Section | Contenu |
|---|---|
| **Contexte** | Environnement, version du produit et de la norme (XP Z12-014), date de génération, répertoire de l'application, type et schéma de base, sociétés, nombre de documents, auteur, et l'indication d'une éventuelle instance de démonstration. |
| **Architecture** | Les flux activés sur l'instance et leur déclencheur : envoi à la PA, suivi des imports, récupération des statuts, factures reçues, e-reporting, contrôle d'annuaire, lots planifiés, dossiers surveillés, états de la file d'impression JDE, connecteurs par type, authentification. Un flux indiqué *inactif* est configuré sans déclencheur et reste lançable à la demande. Puis la chaîne de traitement : sources, transformation, validation, tables d'archive, sens. |
| **Fonctionnement et règles de gestion** | Le guide fonctionnel : à quoi sert chaque page (dans l'ordre du menu — Synthèse, Exploitation, tableau de bord IT, Statistiques, … Explorateur, Schematrons), le cycle de vie d'une facture, la protection des factures déposées, les règles de modification, de correction de l'acheteur, de renvoi, de validation, de changement de statut et d'envoi par e-mail avec le droit requis pour chacune, les deux modes de retraitement, la récupération des statuts avec les contrôles d'intégrité et d'ordre, le marquage « vue » et les notifications, un aide-mémoire des statuts de plateforme (AFNOR XP Z12-014) et des étapes internes `99xx`, puis **Tableaux de bord, listes et exports** : ventes ou achats, période de comparaison, les cinq étapes, *Exclure les erreurs traitées*, *Hier*, exports avec libellés, vues de liste, et le tableau des [périodes par défaut](../../configuration/default-periods.md) de l'instance (toutes les vues et par vue, avec leur clé). |

### Configuration, sécurité et annexes \{#contents-configuration\}

| Section | Contenu |
|---|---|
| **Documents** | Un tableau de tous les documents (source, sens, type de traitement, modèle PDF), les variables de chemin avec leur valeur sur cette instance, puis une sous-section par document : dossiers, fichiers XSL et RTF, feuille UBL, options de retraitement, renvois vers sa pré-transformation et sa feuille UBL, champs d'indexation et autres réglages. Puis les modèles PDF : documents qui les utilisent, mise en page, logo, couleurs, sections et options. |
| **Transformation UBL et règles** | Valeurs par défaut communes (devise, identifiant de spécification, schémas, valeurs par BT), sociétés émettrices, tables de correspondance et règles (type de transaction, catégorie de TVA, exonération, moyen de paiement, unité…), jeux de règles de validation avec leur version et leur nombre de règles, règles spécifiques, couverture par document, puis une sous-section par pré-transformation (renommages, règles personnalisées, suppressions) et par feuille UBL : profil, correspondances redéfinies et correspondance complète **champ source → BT → chemin UBL**. |
| **Réglages de plateforme** | Réglages e-invoicing (par défaut et par société), e-reporting, annuaire, types de document avec leurs indicateurs d'envoi et de validation. |
| **Exploitation** | Tâches planifiées avec leur déclencheur, dossiers surveillés, règles de notification avec les actions qu'elles déclenchent, actions sur facture, contrôles d'intégrité, connecteurs avec leur hôte et leur type d'authentification, puis les analyses et tableaux de bord de l'[Explorateur](../explorer.md) enregistrés sur l'instance. |
| **Sécurité** | Mode d'authentification et durée de session, rôles (pages, actions, sociétés, fonctions, utilisateurs), utilisateurs avec leur rôle, leur état et un éventuel changement de mot de passe en attente. |
| **Référentiels** | Le catalogue des statuts (libellés, codes PA, groupes), chaque liste de référence et liste personnalisée avec ses entrées, les noms de tables configurés. |
| **Annexe : clés de configuration** | Toutes les propriétés de chaque modèle système, secrets masqués. |
| **Annexe : référence API** | Le document API de l'instance, opération par opération. |

:::info[Les secrets ne sont jamais imprimés]
Mots de passe, jetons, secrets client, clés d'API, URL des connecteurs et clés propres à l'instance apparaissent sous la forme `••••••`. Le rapport peut être remis à un tiers sans retouche ; reste à vérifier que le contenu métier (adresses e-mail des règles de notification, noms des utilisateurs) peut être communiqué.
:::

---

## Mise en page du PDF

Le PDF suit les conventions documentaires du produit : page de garde avec l'environnement, la date, l'auteur et la version ; table des matières cliquable et signets PDF ; en-tête et pied de page *x / y* ; notes de lecture dans des encadrés ; variables de chemin (`APP_HOME`, `ENV`, `PROCESS_HOME`, `TEMPLATE`, `FILE_NAME`) affichées comme pastilles dans les chemins ; renvois *voir § 5.10* entre un document et sa feuille UBL. Le fichier Markdown porte le même contenu, pour un wiki ou un dépôt Git.

---

## Ligne de commande

Le même rapport se produit sans l'interface, pour un état des lieux planifié ou une chaîne d'intégration :

```bash
java -jar nomaubl.jar -report <configFile> [--lang fr|en] [--format md|pdf] [--out <file>] \
     [--date <label>] [--keys] [--sections context,architecture,...]
```

Par défaut : les neuf premières sections, en Markdown, en français. Voir [Ligne de commande](../../management/command-line.md#report).

---

## Accès

Le rapport d'implémentation est réservé au rôle administrateur de la facturation électronique. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Le produire après chaque mise en production et chaque mise à jour.** La copie conservée dans le dossier `reports` forme l'historique daté de la configuration, à côté des [versions de fichiers](../../management/file-versions.md).
- **Laisser les clés techniques masquées pour un lecteur métier.** Les libellés suffisent à une équipe projet ; les clés servent à ceux qui modifient les fichiers de configuration ou lisent l'API.
- **Réserver les annexes au dossier d'audit.** Les annexes des clés de configuration et de l'API multiplient la longueur du PDF.
