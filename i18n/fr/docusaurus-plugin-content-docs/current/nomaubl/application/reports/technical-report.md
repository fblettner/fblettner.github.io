---
title: Rapport technique
description: "Le rapport technique de NomaUBL — la documentation développeur de la version, produite à partir des analyses du code embarquées à la construction : architecture, modèle de données, flux, référence de configuration, modèle de statuts, matrice d'impact, référence de l'API, ligne de commande, compilation et paquetage, en PDF ou Markdown, en français ou en anglais."
keywords: [NomaUBL, rapport technique, documentation développeur, modèle de données, flux, référence de configuration, modèle de statuts, matrice d'impact, référence API, ligne de commande, compilation, paquetage, PDF, Markdown, -techreport, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Rapport technique

Le **Rapport technique** produit la **documentation développeur de la version** : comment NomaUBL est construit, à quoi sert chaque table et chaque clé de configuration, quels flux les utilisent, ce que propose l'API. Il est produit à partir des analyses du code intégrées à l'application à la construction — les mêmes sources que la [référence développeur](../../references/developer.md) — et il est donc **identique sur toutes les instances d'une même version**, quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP personnalisé).

Accès : **Rapports → Rapport technique**. Il complète les deux autres rapports : le [rapport d'implémentation](./implementation-report.md) décrit le paramétrage de *cette* instance, le [rapport d'audit](./audit-report.md) l'activité d'une période.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="rpt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="rpt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="rpt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="rpt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#rpt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="80" width="720" height="118" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport technique</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">La version décrite : architecture, données, flux, configuration, statuts, API, ligne de commande.</text>
  <text x="252" y="100" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RÉGLAGES</text>
  <rect x="837" y="88" width="111" height="22" rx="5" fill="url(#rpt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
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
  <text x="269" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Détailler chaque opération de l'API (description, paramètres)</text>
  <rect x="620" y="175" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="637" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Inclure les extraits de code (long)</text>
  <text x="240" y="220" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SECTIONS</text>
  <text x="240" y="238" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">11 sur 11 cochées   Toutes   Aucune</text>
  <rect x="240.0" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,261.5 L254.8,263.8 L258.8,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Périmètre</text>
  <text x="267.0" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Version, date de compilation, sources</text>
  <rect x="482.7" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,261.5 L497.46666666666664,263.8 L501.46666666666664,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Architecture</text>
  <text x="509.66666666666663" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Composants, exécution, sécurité</text>
  <rect x="725.3" y="248" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="256" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,261.5 L740.1333333333332,263.8 L744.1333333333332,259" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="265" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Modèle de données</text>
  <text x="752.3333333333333" y="280" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tables et colonnes</text>
  <rect x="240.0" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,309.5 L254.8,311.8 L258.8,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Flux</text>
  <text x="267.0" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Flux de traitement, points d'appel</text>
  <rect x="482.7" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,309.5 L497.46666666666664,311.8 L501.46666666666664,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Référence de configuration</text>
  <text x="509.66666666666663" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Chaque clé, qui la lit</text>
  <rect x="725.3" y="296" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="304" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,309.5 L740.1333333333332,311.8 L744.1333333333332,307" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="313" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Modèle de statuts</text>
  <text x="752.3333333333333" y="328" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Statuts facture et e-reporting</text>
  <rect x="240.0" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250.0" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M252.5,357.5 L254.8,359.8 L258.8,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="267.0" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Matrice d'impact</text>
  <text x="267.0" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Impact par flux</text>
  <rect x="482.7" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="492.66666666666663" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M495.16666666666663,357.5 L497.46666666666664,359.8 L501.46666666666664,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="509.66666666666663" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Référence API</text>
  <text x="509.66666666666663" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Chaque point d'accès et son droit</text>
  <rect x="725.3" y="344" width="234.7" height="42" rx="7" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="735.3333333333333" y="352" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M737.8333333333333,357.5 L740.1333333333332,359.8 L744.1333333333332,355" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="752.3333333333333" y="361" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Ligne de commande</text>
  <text x="752.3333333333333" y="376" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Modes et aide intégrée</text>
  <text x="240" y="404" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">… et 2 autres</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Réglages</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que couvre le rapport</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="20" y="166" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="181" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Langue et format</text>
  <text x="30" y="194" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF, ou Markdown lu ici</text>
  <line x1="200" y1="183.0" x2="430" y2="149" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections en cartes</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Toutes / Aucune, une ligne chacune</text>
  <line x1="200" y1="277.0" x2="240" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Faire le rapport</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">produit aussitôt</text>
  <line x1="1000" y1="97.0" x2="948" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
  <rect x="1000" y="174" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="189" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Option</text>
  <text x="1010" y="202" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affichée si sa section est cochée</text>
  <line x1="1000" y1="191.0" x2="948" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#rpt-arrow)"/>
</svg>

---

## Contrôles

| Contrôle | Description |
|---|---|
| **Langue** | **Français** ou **English** ; par défaut, la langue de l'interface. |
| **Date en couverture** | Texte libre imprimé sur la page de garde ; vide = date du jour. |
| **Format** | **PDF** *(par défaut)* ou **Markdown**. |
| **Sections** | Les onze sections sous forme de cartes, chacune avec une ligne sur son contenu, toutes cochées par défaut ; l'en-tête indique le nombre et les liens **Toutes** / **Aucune**. |
| **Détailler chaque opération de l'API (description, paramètres)** | Visible quand *Référence de l'API* est cochée. Décochée par défaut : la référence liste alors les opérations avec leur accès seulement. |
| **Inclure les extraits de code dans l'annexe (long)** | Visible quand *Annexe : références dans le code* est cochée. Décochée par défaut. |
| **Faire le rapport** | Produit aussitôt le fichier et le télécharge (`nomaubl-technical-<date>-<heure>.pdf` ou `.md`). Une copie est conservée dans le dossier `reports` de l'environnement. |

---

## Sections

| Section (identifiant) | Contenu |
|---|---|
| **Périmètre** (`scope`) | La version de NomaUBL, sa date de compilation, l'analyse du code à l'origine du document, la date et l'auteur de la génération, et l'environnement dont les noms de tables sont résolus. |
| **Architecture** (`architecture`) | Composants (interface, serveur, clients de plateforme, rapports), exécution (un dossier et un serveur par environnement), la couche **tableaux de bord et analyses** (`/api/dashboard/synthese`, `overview`, `tech`, `statistics`, l'Explorateur), l'**interface commune** (listes de valeurs, sélecteur de période et son `/api/ui/period-defaults`, étapes des statuts) et sécurité (authentification, sessions). |
| **Modèle de données** (`data`) | Chaque table avec ses colonnes, les clés de configuration, flux et appels qui les utilisent, et le nom retenu dans cette instance quand il diffère. |
| **Flux** (`flows`) | Les documents de flux — traiter un fichier, suivi des imports, récupération des statuts, e-reporting, dossiers surveillés, retraitement — chacun complété des tables, statuts et clés que son code utilise. |
| **Référence de configuration** (`configuration`) | Chaque clé avec son champ de paramétrage, l'endroit où elle se modifie, les flux qui la lisent, ses appels et son état, avec une synthèse des écarts. |
| **Modèle de statuts** (`statuses`) | Statuts des factures et de l'e-reporting : noms, codes, libellés, groupes et flux qui les attribuent. |
| **Matrice d'impact** (`impact`) | Pour chaque flux, les colonnes et clés les plus référencées. |
| **Référence de l'API** (`api`) | Les opérations de l'API avec l'accès que chacune demande ; avec l'option, leur description et leurs paramètres. |
| **Ligne de commande** (`cli`) | Les options, tirées de l'aide intégrée. |
| **Compilation et paquetage** (`build`) | Les étapes de construction, les éléments produits et l'organisation du jar. |
| **Annexe : références dans le code** (`appendix`) | Les références du code qui fondent les sections ; avec l'option, les extraits. |

---

## Ligne de commande et API

```bash
java -jar nomaubl.jar -techreport /opt/nomaubl/demo/config/config.json [--lang fr|en] [--format md|pdf] [--out <fichier>] [--date <libellé>] [--sections a,b,...] [--api-detail] [--snippets]
```

Par défaut : toutes les sections, Markdown, français, fichier `nomaubl-technical-<langue>.md` dans le dossier courant (la ligne de commande ne conserve pas de copie dans `reports`). Voir [Ligne de commande](../../management/command-line.md#techreport).

La route de l'API est `GET /api/reports/technical`, avec les paramètres `lang`, `format`, `date`, `sections`, `apiDetail` et `snippets`.

---

## Accès

Le rapport technique est réservé au rôle administrateur de la facturation électronique. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Le produire à chaque mise à jour** et le conserver avec les notes de version : c'est la vue développeur de ce qui a changé.
- **Le remettre à un intégrateur** avec le [rapport d'implémentation](./implementation-report.md) de l'instance : le premier explique le produit, le second son paramétrage.
- **Ne cocher que les sections utiles** pour un document ciblé — modèle de données et référence de configuration pour une question de base ou de réglage, référence de l'API pour une intégration.
