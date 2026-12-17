---
title: BI Publisher
description: "NomaUBL Extraction → BI Publisher : écrire le XML d'entrée (F95630), les sorties produites (F95631) ou les deux d'une tâche BI Publisher de JD Edwards dans un dossier du serveur de NomaUBL — en lecture seule, rien n'est modifié dans JD Edwards."
keywords: [NomaUBL, BIP, BI Publisher, JD Edwards, JDE, extraction, F9563110, F95630, F95631, file d'impression, RJJOBNBR, XDJOBNBR, XML, PDF, dossier d'entrée]
---

# BI Publisher

La page **BI Publisher** — *l'entrée et les sorties d'une tâche* — écrit le contenu d'une tâche **BI Publisher** de JD Edwards dans un dossier du serveur de NomaUBL. Elle lit trois tables de la base JD Edwards :

- `F9563110` — Report Definition Job Control (l'index des tâches, clé `RJJOBNBR`).
- `F95630` — XMLP Data Output Repository (le **XML d'entrée**).
- `F95631` — XMLP Output Repository (les **sorties produites** — en général des PDF).

Accès : **Traitement → Extraction → BI Publisher**. Rien n'est traité ici : pour extraire une tâche et la traiter en une seule opération, utiliser [Extraire et traiter](../processing/extract-and-process.md).

:::info[Spécifique à JDE]
Cette page ne concerne que les sources JD Edwards. La connexion et les noms des tables se règlent dans le paramètre **Base JD Edwards** de NomaUBL (voir [Base JD Edwards](../configuration/database-connectors/jdedwards.md)). La page le rappelle en tête — *Lit les tables BI Publisher de JD Edwards ; rien n'est modifié dans JD Edwards.*
:::

---

## Vue d'ensemble

<svg viewBox="0 0 1200 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="exb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="exb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="exb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="exb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="310" rx="14" fill="url(#exb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">BI Publisher</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">L'entrée et les sorties d'une tâche</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="90" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="252" y="107" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">Lit les tables BI Publisher de JD Edwards ; rien n'est modifié dans JD Edwards.</text>
  <text x="240" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TÂCHE (JOB OU JOB-RAPPORT)</text>
  <rect x="240" y="148" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="162.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">123456</text>
  <text x="480" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LANGUE (SORTIES)</text>
  <rect x="480" y="148" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="490" y="162.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">FR</text>
  <text x="720" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXTRAIRE</text>
  <rect x="720" y="148" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="730" y="162.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">entrée ▾</text>
  <text x="240" y="200" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOSSIER SUR LE SERVEUR DE NOMAUBL</text>
  <rect x="240" y="208" width="630" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="222.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/prod/input</text>
  <rect x="878" y="208" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="222.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Parcourir</text>
  <rect x="240" y="244" width="90" height="26" rx="5" fill="url(#exb-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="285.0" y="260.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Extraire</text>
  <rect x="240" y="284" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="301" fill="#4ade80" fontSize="9.5" fontFamily="ui-monospace, monospace">Input extracted: /opt/nomaubl/prod/input/R42565_XJDE0001_123456.xml (18 KB)</text>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La tâche BI Publisher</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">job, ou job-rapport pour une entrée</text>
  <line x1="200" y1="157.0" x2="240" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="20" y="208" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="223" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un dossier de NomaUBL</text>
  <text x="30" y="236" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un dossier d'entrée ; Parcourir</text>
  <line x1="200" y1="225.0" x2="240" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="20" y="268" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="283" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Extraire</text>
  <text x="30" y="296" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmé avant</text>
  <line x1="200" y1="285.0" x2="240" y2="257" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lecture seule</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien modifié dans JD Edwards</text>
  <line x1="1000" y1="107.0" x2="960" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">entrée, sortie ou les deux</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">XML de données, fichiers produits</text>
  <line x1="1000" y1="167.0" x2="960" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
  <rect x="1000" y="276" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="291" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La réponse de NomaUBL</text>
  <text x="1010" y="304" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">fichiers écrits, ou l'erreur</text>
  <line x1="1000" y1="293.0" x2="960" y2="297" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exb-arrow)"/>
</svg>

---

## Champs

| Champ | Description |
|---|---|
| **Tâche (job ou job-rapport)** | Le numéro de la tâche BI Publisher (`RJJOBNBR` dans `F9563110`, `XDJOBNBR` dans `F95630`). Pour un rapport exécuté en sous-système, le numéro seul reprend toutes les entrées que la file d'impression range sous lui ; `<job>-<job du rapport>` n'en reprend qu'une. |
| **Langue (sorties)** | Code langue facultatif (par ex. `FR`) : seules les sorties dans cette langue sont extraites. Sans effet sur le XML d'entrée. |
| **Extraire** | **entrée** (par défaut), **sortie** ou **les deux** — voir ci-dessous. |
| **Dossier sur le serveur de NomaUBL** | Dossier où les fichiers sont écrits. Il s'ouvre sur le dossier d'entrée de NomaUBL ; **Parcourir** ouvre *Le serveur de NomaUBL* pour en choisir un autre. Le dossier doit être l'un des dossiers d'entrée de NomaUBL — voir [Les fichiers des serveurs de NomaUBL](../processing/document.md#server-files). |

**Extraire** est proposé une fois la tâche et le dossier renseignés. Le bouton demande d'abord confirmation — *Écrire le fichier dans … ?* —, puis attend la réponse de NomaUBL.

### Ce qui est extrait

| Extraire | Table source | Contenu |
|---|---|---|
| **entrée** | `F95630` | Le XML de données à partir duquel BI Publisher a produit le rapport. Utile pour travailler un mapping XSL, ou pour traiter de nouveau la tâche. |
| **sortie** | `F95631` | Les sorties produites — en général des PDF ; les sorties XLS, HTML, RTF et ETEXT sont écrites telles quelles. |
| **les deux** | `F95630` + `F95631` | Les deux à la fois. |

Les fichiers portent le rapport, la version et le numéro de la tâche — `<rapport>_<version>_<job>` (par ex. `R42565_XJDE0001_123456.xml`), suivi de `-<job du rapport>` pour une entrée d'une tâche en sous-système. Avec **les deux**, le XML et les sorties partagent le même nom de base et se retrouvent côte à côte.

---

## Résultat

La réponse de NomaUBL s'affiche sous le formulaire — *Input extracted: …* avec le fichier écrit et sa taille, *n output file(s) extracted*, suivis du nombre de sorties —, ou l'erreur. Chaque extraction est journalisée avec l'utilisateur qui l'a lancée.

---

## Accès

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent accès aux pages d'extraction.

---

## Conseils & bonnes pratiques

- **Extraire l'entrée pour travailler un mapping XSL.** Le XML de données est exactement ce que BI Publisher met en forme ; l'[Éditeur XSL](../ubl-tools/xsl-editor.md) peut le prendre comme exemple.
- **Extraire la sortie quand c'est le PDF produit qui compte** — pour un archivage ou une comparaison avec la facture imprimée.
- **La langue ne restreint que les sorties.** Avec **entrée**, elle ne change rien.
- **Pour que les tâches soient prises sans intervention**, utiliser une tâche de lot sur la source BI Publisher dans les [tâches planifiées](../sync/scheduled-jobs/overview.md#batch-jobs) : elle repère les nouvelles tâches et les traite.
- **Réserver un dossier à ces extractions.** Un fichier existant de même nom est écrasé.
