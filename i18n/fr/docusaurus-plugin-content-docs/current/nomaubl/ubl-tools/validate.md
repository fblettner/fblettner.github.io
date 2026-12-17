---
title: Valider uniquement
description: "Valider uniquement, dans NomaUBL : contrôler un UBL, un XML source ou un PDF source selon le schéma XSD et les règles métier Schematron — la source lue par son document, comme la lit un traitement —, avec les constats par facture et rien d'enregistré."
keywords: [NomaUBL, UBL, validation, XSD, Schematron, EN 16931, BR-FR, règles métier, XSL, transformation, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Valider uniquement

La page **Valider uniquement** exécute les contrôles **schéma XSD** et **règles métier Schematron** sur un document. Trois natures sont prises en charge :

- **Un UBL** — une facture déjà en UBL 2.1, contrôlée telle quelle.
- **Un XML source** — lu par son document, comme un traitement le lit : transformé en UBL 2.1 par le pipeline XSL du document, puis validé.
- **Un PDF source** — un PDF texte ou un PDF JD Edwards, lu par son document, puis transformé et validé comme un XML.

Accès : **Traitement → Valider uniquement**.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé. La validation n'écrit rien en base, ne dépose rien sur la Plateforme Agréée et ne déclenche aucun autre effet de bord — c'est un contrôle en lecture seule.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 382" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="valolf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="valolf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="valolf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="valolf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="352" rx="14" fill="url(#valolf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Valider uniquement</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Un UBL, un XML ou un PDF source contrôlé, rien n'est enregistré</text>
  <rect x="240" y="84" width="200" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="270" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">QUOI</text>
  <text x="250" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Un XML source</text>
  <line x1="440" y1="111" x2="450" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#valolf-flow)"/>
  <rect x="452" y="84" width="200" height="54" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="468" cy="101" r="7" fill="none" stroke="#c084fc" strokeWidth="1.4"/>
  <text x="482" y="105" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FICHIER</text>
  <text x="462" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">spool-0412.xml · invoices</text>
  <line x1="652" y1="111" x2="662" y2="111" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#valolf-flow)"/>
  <rect x="664" y="84" width="200" height="54" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="680" cy="101" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="694" y="105" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="674" y="122" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">12 factures · 2 en erreur</text>
  <rect x="890" y="98" width="70" height="22" rx="5" fill="url(#valolf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="925.0" y="112.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valider</text>
  <rect x="240" y="152" width="230" height="200" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="160" width="214" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="174.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Chercher une facture…</text>
  <text x="254" y="206" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Tous 12</text>
  <rect x="246" y="221" width="218" height="22" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="254" y="235" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">FA-2026-00123</text>
  <rect x="416" y="223" width="40" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="436.0" y="234.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 · 1</text>
  <text x="254" y="264" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">FA-2026-00124</text>
  <rect x="412" y="252" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="434.0" y="263.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">valide</text>
  <text x="254" y="293" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">FA-2026-00125</text>
  <rect x="416" y="281" width="40" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="436.0" y="292.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">0 · 3</text>
  <text x="254" y="322" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Le traitement</text>
  <rect x="434" y="310" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="445.0" y="321.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="482" y="152" width="478" height="200" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="496" y="172" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Facture FA-2026-00123</text>
  <rect x="884" y="160" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="915.0" y="174.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="826" y="160" width="52" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="852.0" y="174.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="496" y="188" width="450" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="506" y="203.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="572" y="203.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="662" y="203.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="496" y="216" width="450" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="506" y="221.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="526.5" y="232.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">FATAL</text>
  <text x="572" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BR-FR-12</text>
  <text x="662" y="232.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">L'adresse électronique de l'acheteur (BT-49) manque</text>
  <rect x="496" y="246" width="450" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="506" y="251.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="526.5" y="262.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">FATAL</text>
  <text x="572" y="262.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BR-CO-15</text>
  <text x="662" y="262.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Total TTC ≠ total HT + TVA</text>
  <rect x="496" y="276" width="450" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="506" y="281.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="531.5" y="292.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">WARNING</text>
  <text x="572" y="292.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">BR-FR-05</text>
  <text x="662" y="292.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Mention PMD absente</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un UBL, un XML, un PDF</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lu par son document</text>
  <line x1="200" y1="101.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valolf-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Constats par facture</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">compteurs, ou valide</text>
  <line x1="200" y1="213.0" x2="254" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valolf-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes du traitement</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans lien avec une facture</text>
  <line x1="200" y1="317.0" x2="254" y2="319" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valolf-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rien n'est enregistré</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Valider lance le contrôle</text>
  <line x1="1000" y1="101.0" x2="960" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valolf-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Copier et Exporter</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le fichier entier</text>
  <line x1="1000" y1="177.0" x2="946" y2="171" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valolf-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La facture choisie</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses constats, par niveau</text>
  <line x1="1000" y1="277.0" x2="782" y2="254" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#valolf-arrow)"/>
</svg>

---

## Choix du fichier \{#input-configuration\}

La page se déroule en trois étapes — **Quoi**, **Fichier**, **Résultat** —, puis **Valider** lance le contrôle.

| Étape | Description |
|---|---|
| **Quoi** | *Un UBL*, *Un XML source* ou *Un PDF source*. |
| **Fichier** | Le fichier — de cet ordinateur, ou du serveur de NomaUBL (voir [Les fichiers des serveurs de NomaUBL](../processing/document.md#server-files)) — et, pour un XML ou un PDF source, le **document** par lequel il est lu : il fixe le pipeline XSL et les contrôles Schematron appliqués. Un UBL peut se contrôler *Sans modèle (règles par défaut)*. |
| **Résultat** | Les constats, par facture — voir plus bas. Rien n'est enregistré. |

---

## Résultats de la validation \{#validation-results\}

Le résultat présente les constats **par facture** : le journal de NomaUBL est découpé par facture, les factures sont listées avec leurs compteurs — ou *valide* —, les constats de la facture choisie s'affichent à côté et les lignes propres au traitement à part (*Le traitement*, sans lien avec une facture). *n factures · k en erreur* résume le fichier ; *Chercher une facture…* restreint la liste. **Copier** et **Exporter** portent sur le fichier entier.

Chaque constat porte :

| Colonne | Description |
|---|---|
| **Niveau** | `FATAL`, `ERROR`, `WARNING` ou `INFO`. `FATAL` et `ERROR` bloquent le dépôt sur la PA ; `WARNING` et `INFO` sont informatifs. |
| **Règle** | Identifiant de règle ou XPath qui a déclenché l'entrée (par ex. `BR-FR-12`, `cbc:CustomizationID`). |
| **Module** | Moteur de validation à l'origine de l'entrée — typiquement `XSD` (contrôle schéma) ou `Schematron` (règles métier). |
| **Message** | Description lisible de l'échec ou de l'alerte. |

Les échecs XSD signalent un problème structurel (élément requis manquant, type incorrect). Les entrées Schematron correspondent à des règles métier (règles de base EN 16931, extensions françaises `BR-FR-*`, etc.) ; leur sévérité provient de l'attribut `flag` / `role` de la règle dans le fichier Schematron.

---

## Séquence du profil de validation

NomaUBL exécute la validation en **quatre étapes empilées** suivant la publication AFNOR **XP Z12-012 V1.4.0** (30 juin 2026 — pack de référence du FNFE, obligatoire à l'émission à compter du 1er septembre 2026). Le profil est auto-sélectionné à partir du `CustomizationID` du document — l'utilisateur choisit un template, le moteur s'occupe du reste.

| Étape | Pack | S'applique à | Source `.sch` |
|---|---|---|---|
| **1** | **XSD 2.1** | Tout document UBL — contrôle structurel. | `UBL-2.1.xsd` (W3C XML Schema). |
| **2a** | **EN 16931** | Documents qui déclarent la customization EN 16931 (le profil européen socle). | `EN16931-UBL-validation.sch`. |
| **2b** | **Extended-CTC-FR** *(alternative à 2a)* | Documents qui déclarent le profil français Extended CTC (la majorité des factures B2B / B2G pour la réforme). | `CIUS-FR-validation.sch` + `EXTENDED-CTC-FR-validation.sch`. |
| **3** | **BR-FR-Flux 2** *(toujours exécuté)* | Tout document de profil français, **y compris Extended-CTC-FR** — fait remonter les règles `BR-FR-*` / `EXT-FR-FE-*` spécifiques à la réforme que la PA impose côté serveur. | `BR-FR-Flux-2-UBL.sch`. |
| **4a** | **CPRO-B2B** | Documents B2B français — profil `BR-FR-CPRO`. | `BR-FR-CPRO-Schematron-UBL.sch` *(rédigé en local, précompilé au build)*. |
| **4b** | **Règles maison NomaUBL** | Tout document — pack vide aujourd'hui, laissé en place comme point d'accroche pour de futures règles côté AIFE que les packs publics n'auraient pas encore reprises. | `BR-NOMAUBL-rules.sch` *(rédigé en local, précompilé au build)*. |

L'étape 2 est **exclusive** (un profil par document) ; les étapes 3 et 4 s'empilent par-dessus. Un document qui échoue à une règle avec `flag="fatal"` bloque le dépôt sur la PA ; les warnings et entrées informatives sont tracés sans bloquer le pipeline.

Les packs de profil français (`CIUS-FR-validation.sch`, `EXTENDED-CTC-FR-validation.sch`) appliquent leurs contrôles en mode **FATAL** — bloquant le dépôt — à compter du **1er octobre 2026**. Avant cette date, les mêmes contrôles remontent en warnings : un document qui sera rejeté sous la réforme peut ainsi être repéré et corrigé avant la bascule.

### Avertissements filtrés

Certaines règles des packs publics remontent un avertissement sur des structures que NomaUBL émet **volontairement** — les afficher tels quels habituerait les opérateurs à ignorer la liste des warnings. Le moteur écarte ces entrées au moment de la collecte et le fichier schematron reste intact — une future mise à jour du FNFE ne réintroduira donc pas l'avertissement.

| Règle | Pourquoi elle est filtrée |
|---|---|
| **`UBL-CR-001`** | *« Une facture UBL ne devrait pas contenir d'extensions. »* Le bloc `ext:UBLExtensions` est justement l'endroit où arrivent les [champs d'extension personnalisés](./xsl-editor.md#custom-extension-fields) — des données attendues par un partenaire mais sans équivalent EN 16931. Émettre l'extension est intentionnel, donc l'avertissement standard est filtré. |

### Règles maison NomaUBL

Le pack `BR-NOMAUBL-rules.sch` porte les règles qu'aucun pack Schematron livré n'encode encore, remontées localement pour que l'échec atterrisse dans `F564236` avant l'aller-retour PA. Il ne contient aujourd'hui qu'une seule règle :

- **`BR-NOMAUBL-02`** *(avertissement)* — compare le montant net de chaque ligne (BT-131) à la formule AFNOR (prix ÷ quantité de base × quantité, moins les remises de ligne, plus les charges de ligne) et avertit au-delà de `0,011`. EN 16931 ne contrôle pas cette formule aujourd'hui ; le cas typique détecté est un prix net laissé en BT-146 avec la remise répétée en remise de ligne. Un avertissement ne bloque jamais l'envoi.

L'obligation, pour un avoir, de référencer une facture antérieure n'est **pas** une règle maison : le pack **standard** Flux 2 l'impose via **`BR-FR-CO-05`**. Les règles maison sont assouplies à mesure que les packs AFNOR / FNFE-MPE amont rattrapent leur retard ; le pack reste donc un point d'accroche pour ce qu'ils ne couvrent pas encore.

### Règles client par modèle

Les règles propres à un client — une classification obligatoire, un format de référence acheteur — ne vont dans aucun des packs ci-dessus. Un document liste ses propres feuilles précompilées dans **Schematron propre** (voir [Éditeur de documents → UBL](../management/documents.md#ubl-settings)) ; elles s'exécutent **après** les packs standard, sur ce modèle uniquement, et leurs anomalies apparaissent sous une source courte tirée du nom de fichier.

La version du pack est accessible via `GET /api/build-info` sous la clé `schematron.nomaubl` — le pied de page du tableau de bord la lit pour le tampon de version par pack.

---

## Accès

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent les pages de traitement ; NomaUBL applique aussi ses propres droits, chaque appel étant fait au nom de l'utilisateur connecté.

---

## Conseils & bonnes pratiques

- **Choisir Un UBL quand le document est déjà au format UBL** — typiquement pour revalider un document archivé ou un fichier produit par un autre outil.
- **Choisir Un XML source ou Un PDF source pour valider d'un coup le flux amont et la transformation XSL** — utile pendant la mise au point d'un nouveau modèle avant la mise en production : tout le fichier est contrôlé, facture par facture.
- **Le document choisi fixe aussi le jeu de règles.** Différents documents peuvent fixer différentes versions de Schematron (par ex. EN 16931 ou extension française `extended-ctc-fr`). Choisir le document correspondant au profil réglementaire à valider.
- **La validation est en lecture seule.** Pour enregistrer et déposer réellement, utiliser [Traiter](../processing/document.md) pour un document unique ou [Fetch Input](../sync/fetch-input.md) pour un traitement en lot.
