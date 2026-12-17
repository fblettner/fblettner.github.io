---
title: Journal de traitement
description: "Consulter le journal de traitement de NomaUBL — chaque événement START / END / intermédiaire enregistré pendant les traitements XML, UBL, BIP et FTP et par les tâches planifiées. La vue Étapes les apparie en exécutions avec statut et durée ; la vue À plat présente chaque événement sur sa ligne."
keywords: [NomaUBL, journal de traitement, journal d'exécution, F564237, START, END, exécutions, étapes, tâches planifiées, AUTO, SINGLE, BURST, UBL, trace de traitement, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Journal de traitement

Le **Journal de traitement** lit la **table du journal d'exécution** de NomaUBL (`F564237`). Chaque exécution qui passe par la plateforme — transformation XML, génération UBL, validation, extraction BIP, téléchargement FTP — écrit une suite d'événements : un `START`, des étapes intermédiaires (transformation, conversion, rendu…) et un `END` avec le résultat final. Chaque exécution d'une [tâche planifiée](../../sync/scheduled-jobs/overview.md) écrit aussi une ligne de début et une ligne de fin ou d'erreur, avec sa durée et son résultat.

Accès : **IT → Diagnostic → Journal de traitement**. L'écran s'ouvre sur les 7 derniers jours. Il s'applique quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 348" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgp-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgp-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="292" rx="14" fill="url(#dgp-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Journal de traitement</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Chaque exécution avec son fichier, son statut et ses étapes, ou chaque événement sur sa ligne.</text>
  <rect x="240" y="80" width="122" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">7 derniers jours ▾</text>
  <rect x="370" y="79" width="261" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="371" y="80" width="83" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="412.5" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Traitements</text>
  <line x1="455" y1="84" x2="455" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="514.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Tâches planifiées</text>
  <line x1="574" y1="84" x2="574" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="602.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Toutes</text>
  <rect x="643" y="79" width="114" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="644" y="80" width="55" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="671.5" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Étapes</text>
  <line x1="700" y1="84" x2="700" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="728.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">À plat</text>
  <text x="240" y="126" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">9 002 exécutions · OK 8 944 · Erreur 57 · Partielle 1</text>
  <rect x="240" y="138" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="342" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FICHIER</text>
  <text x="492" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODE</text>
  <text x="554" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODÈLE</text>
  <text x="634" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FLUX</text>
  <text x="722" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DURÉE (S)</text>
  <text x="784" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <text x="864" y="153.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAPES</text>
  <rect x="240" y="166" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="342" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_8812.xml</text>
  <text x="492" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="634" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → END</text>
  <text x="722" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3.2</text>
  <rect x="784" y="170.0" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="797.5" y="181.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">OK</text>
  <text x="864" y="181.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">6</text>
  <rect x="240" y="194" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 09:10</text>
  <text x="342" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_8811.xml</text>
  <text x="492" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="634" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → UBL</text>
  <text x="722" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1.4</text>
  <rect x="784" y="198.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="807.0" y="209.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="864" y="209.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240" y="222" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 08:58</text>
  <text x="342" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">credit_0012.pdf</text>
  <text x="492" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">credit_notes</text>
  <text x="634" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → END</text>
  <text x="722" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">4.0</text>
  <rect x="784" y="226.0" width="27" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="797.5" y="237.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">OK</text>
  <text x="864" y="237.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">6</text>
  <rect x="240" y="250" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 08:40</text>
  <text x="342" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_8810.xml</text>
  <text x="492" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="554" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <text x="634" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">START → SEND</text>
  <text x="722" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2.7</text>
  <rect x="784" y="254.0" width="60" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="814.0" y="265.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Partielle</text>
  <text x="864" y="265.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">5</text>
  <text x="240" y="296" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Lignes par page 50 · 1–50 sur 9 002 — chaque exécution s'ouvre avec ses étapes</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période et exécutions</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">traitements, tâches ou toutes</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par exécution</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">fichier, mode, modèle, flux</text>
  <line x1="200" y1="207.0" x2="240" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux vues</text>
  <text x="1010" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">étapes, ou chaque événement</text>
  <line x1="1000" y1="91.0" x2="743" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Statut de l'exécution</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">OK · Erreur · Partielle</text>
  <line x1="1000" y1="177.0" x2="960" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paginé par NomaUBL</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque exécution est accessible</text>
  <line x1="1000" y1="277.0" x2="620" y2="292" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgp-arrow)"/>
</svg>

---

## Provenance des événements

Chaque chemin de traitement de NomaUBL écrit sa trace dans `F564237` par le même journal : le **fichier** traité, le **mode** (`AUTO`, `SINGLE`, `BURST`, `UBL`, `PROCESS`), le **modèle** source, l'**étape** en cours (`START`, `END` ou un nom de méthode comme `TRANSFORM_XSL`, `CONVERT_RTF`, `RUN_TASKS`), le **message** et l'**horodatage**.

<svg viewBox="0 0 1000 160" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="plog-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <linearGradient id="plog-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="plog-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="plog-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="20" y="40" width="220" height="80" rx="12" fill="url(#plog-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="130" y="70" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📥 Entrée du traitement</text>
  <text x="130" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">XML · UBL · BIP · FTP</text>
  <rect x="275" y="40" width="240" height="80" rx="12" fill="url(#plog-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="395" y="70" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙️ Pipeline NomaUBL</text>
  <text x="395" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">transformation · rendu · validation · envoi</text>
  <rect x="555" y="40" width="200" height="80" rx="12" fill="url(#plog-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="655" y="70" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">📜 F564237</text>
  <text x="655" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">suite d'événements</text>
  <rect x="795" y="40" width="185" height="80" rx="12" fill="url(#plog-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="887" y="70" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📊 Journal de traitement</text>
  <text x="887" y="92" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">vues Étapes et À plat</text>
  <line x1="240" y1="80" x2="275" y2="80" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#plog-arrow)"/>
  <line x1="515" y1="80" x2="555" y2="80" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#plog-arrow)"/>
  <text x="535" y="73" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">événements</text>
  <line x1="755" y1="80" x2="795" y2="80" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#plog-arrow)"/>
</svg>

Le journal est **en ajout seul** — les événements sont écrits par la chaîne de traitement et jamais modifiés. L'écran sert uniquement à consulter.

---

## Deux vues, un même jeu de données

| Vue | Usage |
|---|---|
| **Étapes** *(par défaut)* | Le suivi au quotidien. Chaque exécution tient sur une ligne avec son statut (*OK*, *Erreur*, *Partielle*), sa durée, son message et son nombre d'étapes ; elle s'ouvre sur toutes ses étapes. |
| **À plat** | L'analyse détaillée, quand l'appariement masquerait un contexte utile — l'ordre des événements d'une exécution bloquée, un avertissement isolé entre deux exécutions sans rapport. Une ligne par événement. |

**Exécutions**, en haut, retient **Traitements** *(par défaut)* — le traitement des fichiers —, **Tâches planifiées** — les exécutions des tâches planifiées (interrogations des statuts et des imports, rétention, rapports…) — ou **Toutes**. L'exécution d'une tâche ouverte depuis [Échecs](./failures.md) arrive sur *Tâches planifiées*. La grille dispose de sa recherche, de ses filtres avancés, des vues, du regroupement, des colonnes et de l'export ; le fichier se recherche dans son nom.

---

## Vue Étapes — une ligne par exécution \{#steps\}

Au-dessus de la grille, le nombre d'exécutions de la période et leur répartition — *OK*, *Erreur*, *Partielle*.

| Colonne | Description |
|---|---|
| **Le** | Heure du `END` quand elle est connue, sinon du `START` ou de la première étape. |
| **Fichier** | Le fichier ou la clé de travail traité (en général `DOC_DCT_KCO`). |
| **Mode** | `SINGLE`, `BURST`, `UBL`, `PROCESS`… |
| **Modèle** | Le modèle source de l'exécution (par ex. `invoices`, `credit_notes`). |
| **Flux** | L'appariement START / END — `START → END` pour une exécution complète, `START → ?` sans END, `? → END` pour un END sans START. |
| **Durée (s)** | `END − START`. Vide quand une borne manque. |
| **Statut** | **OK** — START et END présents, aucune erreur dans le message ni dans une étape. **Erreur** — le message du END, ou une étape, contient `ERROR`, `FAIL`, `EXCEPTION` ou `FATAL`. **Partielle** — le START ou le END manque. |
| **Message** | Le message de fin d'exécution, ou celui de la dernière étape quand le END manque. |
| **Étapes** | Nombre d'étapes intermédiaires. |

Une ligne ouvre la fiche **Exécution** : ses champs, puis **Étapes de l'exécution** — chaque événement rattaché à l'exécution dans l'ordre chronologique, avec sa méthode (`TRANSFORM_XSL`, `CONVERT_RTF`, `RUN_TASKS`, `VALIDATE_UBL_ERROR`…) et son message. La ligne dit *ce qui* s'est passé, les étapes disent *où* dans la chaîne.

---

## Vue À plat — une ligne par événement \{#flat\}

**À plat** présente les événements eux-mêmes : **Le**, **Fichier**, **Mode**, **Modèle**, **Étape** (`START`, `END` ou la méthode) et **Message**. La liste est lue page par page et triée par NomaUBL sur toute la période — voir [Pagination de NomaUBL](./overview.md#diagnostics-paging). *Exporter* écrit la vue courante dans un fichier.

---

## Reconstitution des exécutions

Les événements de la période sont parcourus dans l'ordre chronologique **croissant**, avec `fichier | mode | modèle` comme **clé d'exécution** :

| Événement | Effet |
|---|---|
| `START` sur une clé sans exécution ouverte | Ouvre une nouvelle exécution. |
| `START` sur une clé qui a déjà une exécution ouverte | Clôt la précédente en **Partielle** et en ouvre une nouvelle. |
| `END` sur une clé avec une exécution ouverte | Clôt l'exécution, calcule la durée, fixe le statut (OK ou Erreur selon le message du END et les étapes). |
| `END` sur une clé sans exécution ouverte | Donne une exécution **Partielle** sans START. |
| Toute autre méthode | S'ajoute comme étape de l'exécution ouverte — ou d'une exécution qui attend son START ; une erreur dans la méthode ou le message marque l'exécution en erreur. |

Les exécutions sans `END` sur la période sont **Partielles**. La détection est volontairement large — toute méthode ou tout message contenant `ERROR`, `FAIL`, `EXCEPTION` ou `FATAL` (sans distinction de casse) marque l'exécution en erreur, même si le message de `END` est anodin.

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique, ainsi que le rôle développeur, consultent le journal de traitement. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Rester sur Étapes pour le suivi quotidien.** Un coup d'œil à la colonne *Statut* montre ce qui a échoué et ce qui s'est terminé correctement. Garder *À plat* pour les recherches détaillées.
- **Une exécution Partielle en bord de période est souvent un effet de la période.** Une exécution dont le START tombe le jour 1 et le END le jour 2 paraît partielle sur chacun des deux jours — élargir la période avant de conclure à un échec.
- **Filtrer par mode pour cibler une analyse.** Lors d'un incident sur la chaîne BIP, ne garder que `BURST` écarte les exécutions `SINGLE` sans rapport.
- **Ouvrir l'exécution avant de la citer.** La ligne dit *ce qui* a échoué ; les étapes disent *où* (transformation, conversion, validation, envoi). Toujours citer l'étape en échec dans un rapport d'incident.
- **Interroger l'assistant depuis la ligne** quand le message d'une étape n'est pas clair : la question cite le fichier et le message de l'exécution.
