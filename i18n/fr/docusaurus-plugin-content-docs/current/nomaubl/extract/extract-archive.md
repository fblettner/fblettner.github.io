---
title: Archive
description: "NomaUBL Extraction → Archive : réécrire une facture archivée dans un dossier du serveur de NomaUBL — son XML source (F564230) ou l'UBL 2.1 généré par NomaUBL (F564231) — à partir de son numéro, de son type et de sa société."
keywords: [NomaUBL, extraction, archive, facture, XML, UBL, F564230, F564231, numéro de document, type de document, société, dossier d'entrée, JD Edwards, SAP, NetSuite, ERP sur mesure, XML source, UBL généré]
---

# Archive

La page **Archive** — *le XML ou l'UBL d'une facture écrit dans un dossier* — lit une facture archivée dans la base de NomaUBL et écrit son fichier dans un dossier du serveur de NomaUBL. Deux fichiers peuvent être repris :

- **Le XML source** — le XML reçu lors de l'entrée de la facture dans NomaUBL, stocké dans la table `F564230`.
- **L'UBL généré** — le document UBL EN 16931 produit par NomaUBL à partir de ce XML, stocké dans la table `F564231`.

Accès : **Traitement → Extraction → Archive**. La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP sur mesure —, l'archive étant interne à NomaUBL. Rien n'est traité ici : pour extraire une facture et la traiter de nouveau en une seule opération, utiliser [Extraire et traiter](../processing/extract-and-process.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 310" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="exa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="exa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="exa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="exa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="270" rx="14" fill="url(#exa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Archive</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Le XML ou l'UBL d'une facture écrit dans un dossier</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOCUMENT</text>
  <rect x="240" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">42803</text>
  <text x="420" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <rect x="420" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="430" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">RI</text>
  <text x="600" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <rect x="600" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="610" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">00001</text>
  <text x="780" y="100" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUOI</text>
  <rect x="780" y="108" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="790" y="122.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Le XML source ▾</text>
  <text x="240" y="160" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOSSIER SUR LE SERVEUR DE NOMAUBL</text>
  <rect x="240" y="168" width="630" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="182.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/prod/input</text>
  <rect x="878" y="168" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="182.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Parcourir</text>
  <rect x="240" y="204" width="90" height="26" rx="5" fill="url(#exa-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="285.0" y="220.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Extraire</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="261" fill="#4ade80" fontSize="9.5" fontFamily="ui-monospace, monospace">XML extracted: /opt/nomaubl/prod/input/42803_RI_00001.xml (18 KB)</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La clé de la facture</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">numéro en chiffres, type, société</text>
  <line x1="200" y1="117.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un dossier de NomaUBL</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un dossier d'entrée ; Parcourir</text>
  <line x1="200" y1="185.0" x2="240" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Extraire</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmé : Écrire le fichier dans … ?</text>
  <line x1="200" y1="245.0" x2="240" y2="217" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quoi</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">XML source ou UBL généré</text>
  <line x1="1000" y1="117.0" x2="940" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La réponse de NomaUBL</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le fichier écrit, ou l'erreur</text>
  <line x1="1000" y1="247.0" x2="960" y2="257" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exa-arrow)"/>
</svg>

---

## Champs

| Champ | Description |
|---|---|
| **Document** | Le numéro du document, en chiffres. |
| **Type** | Le type de document (par ex. `RI`, `RN`). |
| **Société** | Le code société (par ex. `00001`). |
| **Quoi** | **Le XML source** (par défaut) ou **L'UBL généré**. |
| **Dossier sur le serveur de NomaUBL** | Dossier où le fichier est écrit. Il s'ouvre sur le dossier d'entrée de NomaUBL ; **Parcourir** ouvre *Le serveur de NomaUBL* pour en choisir un autre (**Choisir ce dossier**). Le dossier doit être l'un des dossiers d'entrée de NomaUBL — voir [Les fichiers des serveurs de NomaUBL](../processing/document.md#server-files). |

**Extraire** est proposé une fois le document, le type, la société et le dossier renseignés. Le bouton demande d'abord confirmation — *Écrire le fichier dans … ?* —, puis attend la réponse de NomaUBL. Une facture se désigne par son numéro de document (en chiffres), son type et sa société : une clé qui ne respecte pas cette forme est refusée avant tout appel à NomaUBL.

---

## Nom du fichier écrit

Le nom du fichier dérive de la clé de la facture et du choix **Quoi** :

| Quoi | Fichier écrit |
|---|---|
| **Le XML source** | `<document>_<type>_<société>.xml` |
| **L'UBL généré** | `<document>_<type>_<société>_ubl.xml` |

Le suffixe `_ubl` permet de conserver les deux fichiers dans le même dossier sans que l'un écrase l'autre.

---

## Résultat

La réponse de NomaUBL s'affiche sous le formulaire : le fichier écrit et sa taille (*XML extracted: …*, *UBL XML extracted: …*), ou l'erreur — par exemple *No record found* quand aucune facture ne porte cette clé. Chaque extraction est journalisée avec l'utilisateur qui l'a lancée.

---

## Accès

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent accès aux pages d'extraction.

---

## Conseils & bonnes pratiques

- **Reprendre l'UBL généré pour retrouver le document émis par NomaUBL** — pour une comparaison directe avec la réponse de la plateforme, ou pour valider de nouveau un UBL archivé sans le régénérer.
- **Reprendre le XML source pour examiner ce qui a été reçu**, sans solliciter le système amont.
- **Un fichier existant de même nom est écrasé.** Choisir un dossier dédié pour comparer plusieurs versions d'une même facture.
- **Le champ du dossier accepte les variables de NomaUBL** (`%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%`) : elles sont résolues avant le contrôle du dossier.
