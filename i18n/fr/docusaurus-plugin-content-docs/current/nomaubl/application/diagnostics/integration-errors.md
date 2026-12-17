---
title: Erreurs d'intégration
description: "L'analyse des constats de validation et d'intégration de NomaUBL — Règles en échec, les plus fréquentes d'abord avec la description de chaque règle par NomaUBL et ses événements, et Événements d'intégration, une ligne par événement ou regroupés par facture, chacun ouvrant sa facture ou le détail de l'erreur. Catégorie UBL / Intégration, événements non rapprochés, export."
keywords: [NomaUBL, erreurs d'intégration, règles en échec, événements d'intégration, validation, F564236, par facture, détail de l'erreur, Schematron, XSD, FATAL, ERROR, WARNING, INFO, non rapprochés, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Erreurs d'intégration

Les **erreurs d'intégration** sont toutes les entrées que la chaîne de validation enregistre dans la table de validation (`F564236`) — des règles XSD et Schematron en échec jusqu'aux erreurs de traitement (PDF, plateforme, base de données…). Deux écrans du [Diagnostic](./overview.md) les présentent :

- **Règles en échec** — les règles en échec sur la période, les plus fréquentes d'abord, chacune avec la description de NomaUBL et ses événements. Le moyen le plus rapide de repérer *la règle qui pèse le plus en ce moment*.
- **Événements d'intégration** — chaque événement, du plus récent au plus ancien, une ligne par événement ou regroupés **par facture**. L'endroit pour examiner une ligne précise, ou lire toutes les erreurs d'une facture.

Accès : **IT → Diagnostic → Règles en échec** et **IT → Diagnostic → Événements d'intégration**. Les deux s'ouvrent sur les 30 derniers jours. La page s'applique quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé : les erreurs proviennent de la chaîne de validation, qui travaille sur l'UBL généré.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 446" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="406" rx="14" fill="url(#dgr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Règles en échec</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les règles en échec sur la période, les plus fréquentes d'abord, telles que NomaUBL les décrit ; une règle montre ses événements.</text>
  <rect x="240" y="80" width="128" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="376" y="79" width="171" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="377" y="80" width="44" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="399.0" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <line x1="422" y1="84" x2="422" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="442.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="462" y1="84" x2="462" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="504.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégration</text>
  <rect x="760" y="79" width="200" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="761" y="80" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="791.5" y="94.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="823" y1="84" x2="823" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="854.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="886" y1="84" x2="886" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="923.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="116" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="266.5" y="128.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous 18</text>
  <rect x="299" y="116" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="330.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EN16931 3</text>
  <rect x="368" y="116" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="402.0" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">CIUS-FR 14</text>
  <rect x="442" y="116" width="103" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EXTENDED-CTC-FR 1</text>
  <rect x="240" y="144" width="250" height="262" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="162" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">EN16931</text>
  <text x="478" y="162" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="170" width="234" height="38" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="256" y="181" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="192.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="306" y="186" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-61</text>
  <text x="306" y="200" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">10 · EN16931</text>
  <rect x="248" y="214" width="234" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="225" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="236.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="306" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-CO-09</text>
  <text x="306" y="244" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">8 · EN16931</text>
  <text x="252" y="274" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">CIUS-FR</text>
  <text x="478" y="274" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">14</text>
  <rect x="248" y="282" width="234" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="293" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="304.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="306" y="298" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="306" y="312" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">7 · CIUS-FR</text>
  <rect x="248" y="326" width="234" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="337" width="76" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="294.0" y="348.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Avertissement</text>
  <text x="342" y="342" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">BR-FR-16</text>
  <text x="342" y="356" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">6 · CIUS-FR</text>
  <rect x="500" y="144" width="460" height="262" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="512" y="164" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">BR-61</text>
  <rect x="512" y="172" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="532.0" y="183.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <rect x="556" y="172" width="49" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="580.5" y="183.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EN16931</text>
  <rect x="512" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OCCURRENCES</text>
  <text x="520" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">10</text>
  <rect x="622.5" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="630.5" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES</text>
  <text x="630.5" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">7</text>
  <rect x="733.0" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="741.0" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FATALES</text>
  <text x="741.0" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">10</text>
  <rect x="843.5" y="198" width="104.5" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="851.5" y="212" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ERREURS</text>
  <text x="851.5" y="228" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="512" y="254" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUE VÉRIFIE LA RÈGLE</text>
  <text x="512" y="268" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Une instruction de paiement par virement porte le compte du bénéficiaire (BT-84).</text>
  <text x="512" y="290" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SES ÉVÉNEMENTS</text>
  <rect x="512" y="298" width="436" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="522" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="592" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="682" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="742" y="312.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIERS</text>
  <rect x="512" y="324" width="436" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="522" y="327.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="542.5" y="338.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="592" y="338.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="682" y="338.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="742" y="338.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="512" y="350" width="436" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="522" y="353.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="542.5" y="364.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="592" y="364.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="682" y="364.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1037</text>
  <text x="742" y="364.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période et catégorie</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tous, UBL ou intégration</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une pastille par source</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">restreint la liste</text>
  <line x1="200" y1="157.0" x2="240" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Regroupées par source</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les plus fréquentes d'abord</text>
  <line x1="200" y1="217.0" x2="248" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nombres par niveau</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">occurrences, factures</text>
  <line x1="1000" y1="177.0" x2="948" y2="216" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="1000" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Telle que NomaUBL la décrit</text>
  <text x="1010" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que vérifie la règle</text>
  <line x1="1000" y1="257.0" x2="948" y2="264" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses événements</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">même période, chacun s'ouvre</text>
  <line x1="1000" y1="337.0" x2="948" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgr-arrow)"/>
</svg>

---

## Règles en échec \{#failing-rules\}

L'écran s'ouvre en vue **Lecture** : les règles regroupées par **source** (le moteur de validation — `EN16931`, `CIUS-FR`, `EXTENDED-CTC-FR`, `XSD`… ou une source d'intégration), les plus fréquentes d'abord ; des pastilles comptent les règles par niveau et par source. Chaque carte donne la règle, son niveau, ses occurrences et sa source. La règle choisie se lit à droite :

| Élément | Signification |
|---|---|
| **Règle** et **niveau** | L'identifiant de la règle — par ex. `BR-CL-23`, `BR-FR-12`, `UBL_CREATION` — et son niveau le plus élevé. |
| **Occurrences** / **Factures** | Le nombre d'événements enregistrés par la règle, et sur combien de factures. |
| **Fatales** / **Erreurs** / **Avertissements** / **Informations** | Les événements par niveau. |
| **Ce que vérifie la règle** | La description de la règle par NomaUBL — voir [Provenance des descriptions](#descriptions). |
| **Ses événements** | Les événements d'intégration de la règle sur la même période ; chacun s'ouvre comme sur l'écran *Événements d'intégration*. |

La vue **Tableau** présente les mêmes règles en grille, avec leurs nombres par niveau. La **Catégorie**, en haut, retient **Tous**, **UBL** (les règles Schematron et XSD) ou **Intégration** (les erreurs de traitement).

### Provenance des descriptions \{#descriptions\}

Chaque code de règle est accompagné de sa **description lisible** : un code comme `BR-CL-23` n'oblige pas à ouvrir un fichier Schematron. NomaUBL la lit dans les fichiers Schematron fournis — le texte qui suit l'identifiant de la règle dans chaque assertion, quel que soit le séparateur (`[BR-CL-23]-…`, `[BR-FREXT-IC-08] - …`, `[BR-FR-23/BT-49] : …`) —, dans la langue de l'interface quand elle existe. Les erreurs de traitement (`UBL_CREATION`, `DB_INSERT`, `PA_SEND`, `PDF_RENDER`, `XSL_TRANSFORM`, `EXTRACT_BIP`…) portent les descriptions propres à NomaUBL.

:::warning[Limite connue]
Les 34 assertions du schematron `BR-FR-CPRO` n'ont pas d'attribut `id` : le validateur enregistre pour elles des codes de règle vides — les événements correspondants apparaissent dans *Événements d'intégration* avec une colonne *Règle* vide et sont absents de *Règles en échec*. Le schematron fonctionne ; seuls les libellés de règle manquent.
:::

---

## Événements d'intégration \{#events\}

Une grille de tous les événements de validation et d'intégration de la période, du plus récent au plus ancien. La **Catégorie** (*Tous*, *UBL*, *Intégration*) et **Non rapprochés seulement** figurent en haut ; la grille dispose de sa recherche, de ses filtres avancés, du regroupement, des colonnes et de l'export.

| Colonne | Description |
|---|---|
| **Niveau** | *Fatal*, *Erreur*, *Avertissement* ou *Information*. |
| **Le** | Date et heure d'enregistrement de l'événement. |
| **DOC** / **DCT** / **Société** | La clé du document, dans la mesure où elle est connue. |
| **Tiers** | La contrepartie, quand la facture existe. |
| **Source** | Le moteur de validation, ou la source d'intégration. |
| **Règle** | L'identifiant de la règle. |
| **Message** | Le message enregistré avec l'événement. |
| **Statut** / **Message du statut** | Le statut **actuel** de la facture, lu en direct — pour savoir si l'échec a été retraité depuis. Vide quand aucune facture n'existe. |

### Clic sur une ligne

- Un événement qui désigne une facture ouvre la [fenêtre de la facture](../invoice-detail.md).
- Un événement qui n'en désigne aucune ouvre son **Détail de l'erreur** : le niveau, la date, la règle et sa source, *Ce que vérifie la règle*, la clé du document et le tiers dans la mesure où ils sont connus, **Ce qui a échoué** et les **Valeurs vérifiées** — le message découpé comme le lit la fenêtre d'erreur de NomaUBL.

Le menu de la ligne propose le reste — *Ouvrir la facture*, *Ouvrir le détail de l'erreur*, *Journal de traitement de ce fichier*, *Seulement cette règle*, *Demander à l'assistant* — voir [Suivre une erreur](./overview.md#diagnostics-menu).

### Non rapprochés seulement \{#unmatched\}

**Non rapprochés seulement** ne garde que les événements qui ne désignent aucune facture — en général des échecs de transformation qui ont empêché l'enregistrement de la facture (le XSL a produit un résultat illisible pour le validateur UBL, ou un `FATAL` a arrêté la chaîne avant l'insertion en base). Désactivé par défaut.

### Par facture \{#detailed-view\}

La vue **Par facture** regroupe les événements sous leur **facture** : tous les événements de chaque facture que la période retrouve — y compris ceux antérieurs à la période, car l'historique d'une facture comprend *toutes les erreurs qu'elle a enregistrées*. Ses colonnes : facture, niveau, date, tiers, source, règle, message, statut et message du statut. La vue *Événements* filtre strictement sur la période.

**Exporter** écrit dans un fichier tous les événements du périmètre — les mêmes données que celles jointes par le [rapport quotidien](../../sync/scheduled-jobs/daily-digest.md) à ses e-mails planifiés.

### Quel écran choisir

| Objectif | Écran |
|---|---|
| *Quelle règle pèse le plus en ce moment ?* | Règles en échec. |
| *Tous les événements du niveau X aujourd'hui.* | Événements d'intégration, *Événements*, filtrés sur le niveau. |
| *Lire dans l'ordre toutes les erreurs d'une facture.* | Événements d'intégration, *Par facture* — ou la fenêtre de la facture. |
| *Retrouver les erreurs de fichiers qui ne sont jamais devenus des factures.* | Événements d'intégration, *Non rapprochés seulement*. |
| *Transmettre les erreurs du jour à une autre équipe.* | Événements d'intégration → *Exporter*, ou un [rapport quotidien](../../sync/scheduled-jobs/daily-digest.md). |

---

## Démarche d'instruction

Les écrans servent uniquement à consulter — la correction se fait en amont (données source, modèle, XSL, connecteur) et une nouvelle exécution efface l'échec. Démarche type :

1. **Ouvrir Règles en échec.** Regarder les premières règles — une règle à plusieurs centaines d'occurrences est le point de départ évident.
2. **Restreindre la catégorie.** *UBL* ne montre que les règles Schematron / XSD ; *Intégration* que les erreurs de traitement.
3. **Lire les événements de la règle** dans son onglet *Ses événements* — chaque facture touchée par la règle.
4. **Ouvrir un événement** : la fenêtre de la facture, ou le détail de l'erreur d'un événement non rapproché. Les erreurs de validation, le cycle de vie et la réponse de la plateforme figurent dans la fenêtre de la facture.
5. **Lire le message et la description de la règle.** La description donne le *quoi* ; le message donne le *où* (quel champ, quelle ligne). Pour les motifs de la plateforme, se reporter à la page [Codes motifs](../../references/reason-codes.mdx).
6. **Examiner la source.** *Journal de traitement de ce fichier* montre comment le fichier a été traité ; le [visualiseur XML](../../ubl-tools/xml-viewer.md) lit le fichier source. La lecture de la source indique si l'échec vient des données (champ manquant) ou du modèle (XSL).
7. **Retraiter le document une fois la source corrigée** — voir [Traiter un document](../../processing/document.md). Une fois la facture enregistrée, son *Statut* évolue et l'événement cesse d'être non rapproché.

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique, ainsi que le rôle développeur, consultent les deux écrans. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Commencer par Règles en échec.** Une seule règle à plusieurs centaines d'occurrences désigne un seul changement en amont (un champ renommé, un code TVA périmé, une liste de tiers régénérée). La corriger efface en général la plupart des événements en une nouvelle exécution.
- **Trier par catégorie.** Les échecs *UBL* viennent le plus souvent du modèle ou du XSL ; les erreurs *Intégration* de l'environnement ou d'un connecteur (plateforme indisponible, délai SMTP, verrou en base).
- **Regarder d'abord les Fatal.** Un événement Fatal signifie que la chaîne s'est arrêtée — la facture n'a jamais été enregistrée et seul l'événement non rapproché existe. Les événements Erreur indiquent une facture partiellement traitée, que la liste *E-Invoicing* affiche aussi.
- **Les événements restent pour l'audit.** Une fois la facture enregistrée ou retraitée, le *Statut* de l'événement affiche le nouveau statut et un événement non rapproché sort de *Non rapprochés seulement* ; l'entrée elle-même reste dans `F564236`.
- **Le tableau de bord fait gagner une étape.** Une ligne de la carte *Règles en échec* du tableau de bord [Exploitation](../dashboard.md) ouvre les événements d'intégration de cette règle.
