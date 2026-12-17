---
title: Dossiers surveillés
description: "Les dossiers surveillés de NomaUBL récupèrent les sorties PDF / XML de JD Edwards dans des répertoires montés, convertissent les PDF en XML en parallèle et lancent un lot par modèle de document. Paramétrage dans Paramètres → Tâches et entrées → Dossiers surveillés, planification comme lot, passage immédiat depuis Documents à traiter (y compris un rattrapage sur un jour ou un fichier) ou en ligne de commande."
keywords: [NomaUBL, dossiers surveillés, watch-folders, récupération PDF, pdf2xml, lot, planificateur, partage monté, fenêtre de recouvrement, rattrapage, PDF manquant, retraitement, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Dossiers surveillés

Les **dossiers surveillés** permettent à NomaUBL d'aller chercher les documents source directement dans des répertoires — typiquement le partage réseau où JD Edwards dépose ses sorties d'états — au lieu d'attendre qu'on les pousse dans le dossier d'entrée. Chaque exécution parcourt les dossiers configurés, garde les nouveaux fichiers, **convertit les PDF en XML en parallèle** (les fichiers XML et UBL sont copiés tels quels) dans le dossier d'entrée du modèle de document, puis lance **un lot par modèle** — le lot en une seule JVM pour un modèle XML ou PDF, la boucle fichier par fichier pour un modèle UBL.

Accès : **Paramétrage → Administration → Paramètres**, rubrique **Tâches et entrées → Dossiers surveillés**. Les dossiers se définissent ici ; un lot des [Tâches planifiées](../sync/scheduled-jobs/overview.md) les parcourt sur planification, et [Synchronisation → Documents à traiter](../sync/fetch-input.md#watched-folders) les parcourt tout de suite. La configuration est livrée vide : rien ne s'exécute tant qu'aucun dossier n'est défini ni aucune tâche planifiée.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 396" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="wfs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="wfs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="wfs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="wfs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="760" height="352" rx="14" fill="url(#wfs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="30" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="45" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Tâches et entrées</text>
  <text x="448.96000000000004" y="45" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">›  Dossiers surveillés</text>
  <text x="240" y="80" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conversions simultanées</text>
  <rect x="410" y="66" width="60" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="420" y="80.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">4</text>
  <rect x="240" y="98" width="134" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="307.0" y="112.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Parcourir maintenant</text>
  <rect x="240" y="134" width="230" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="355.0" y="148.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <rect x="240" y="166" width="230" height="46" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="185" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">#1 /data/mnt/jde_outputs</text>
  <text x="250" y="201" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_?????.pdf → invoices</text>
  <rect x="420" y="194" width="40" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="440.0" y="204.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">AUTO</text>
  <rect x="240" y="218" width="230" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="237" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">#2 /data/in/credit_notes</text>
  <text x="250" y="253" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">CN_????.xml → credit_notes</text>
  <rect x="420" y="246" width="40" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="440.0" y="256.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">AUTO</text>
  <rect x="486.0" y="134" width="112.5" height="50" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="502.0" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="515.0" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DOSSIER</text>
  <text x="496.0" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">/data/mnt/jde…</text>
  <rect x="606.5" y="134" width="112.5" height="50" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="622.5" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="635.5" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DOCUMENT</text>
  <text x="616.5" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="727.0" y="134" width="112.5" height="50" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <circle cx="743.0" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="756.0" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PASSAGE</text>
  <text x="737.0" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Depuis le dernier</text>
  <rect x="847.5" y="134" width="112.5" height="50" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="863.5" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="876.5" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LOT</text>
  <text x="857.5" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO · Selon le…</text>
  <text x="486" y="212" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FICHIERS PRIS</text>
  <rect x="486" y="218" width="474" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="496" y="232.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Depuis le dernier passage</text>
  <text x="486" y="264" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RECOUVREMENT (HEURES)</text>
  <rect x="486" y="270" width="231.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="496" y="284.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2</text>
  <text x="729.0" y="264" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DERNIER PASSAGE</text>
  <rect x="729.0" y="270" width="231.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="739.0" y="284.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">2026-11-25T05:00:00Z</text>
  <rect x="486" y="311" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M488.5,316.5 L490.8,318.8 L494.8,314" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="503" y="320" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Doit être monté</text>
  <text x="486" y="340" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Un partage non monté est signalé, pas lu comme vide.</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conversions simultanées</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF convertis ensemble</text>
  <line x1="200" y1="77.0" x2="236" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Parcourir maintenant</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre Documents à traiter</text>
  <line x1="200" y1="127.0" x2="240" y2="109" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une carte par dossier</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dossier, masque → modèle</text>
  <line x1="200" y1="217.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quatre étapes</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Dossier · Document · Passage · Lot</text>
  <line x1="1000" y1="137.0" x2="960" y2="159" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="1000" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fenêtre du passage</text>
  <text x="1010" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">recouvrement, dernier passage</text>
  <line x1="1000" y1="237.0" x2="960" y2="281" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Doit être monté</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pour les partages réseau</text>
  <line x1="1000" y1="317.0" x2="606" y2="316" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
</svg>

---

## Dossiers \{#folders\}

La page commence par **Conversions simultanées** — le nombre de PDF convertis ensemble (vide : la valeur par défaut de NomaUBL, `4`) ; le lot garde ses propres fils de traitement. Viennent ensuite les dossiers, présentés en cartes : `#1` et le dossier, puis *masque → modèle*, le mode du lot en badge. **+ Nouveau** ajoute un dossier en fin de liste, **Copier** et **Retirer** agissent sur le dossier choisi, **Parcourir maintenant** ouvre [Documents à traiter](../sync/fetch-input.md#watched-folders).

Le dossier choisi s'ouvre en quatre étapes — **Dossier**, **Document**, **Passage** et **Lot** —, chacune résumée en quelques mots (le dossier, le modèle, les fichiers pris, le mode et le choix d'envoi à la plateforme). Chaque champ porte sa ligne d'aide. L'enregistrement passe par les contrôles de NomaUBL : un dossier et un modèle sur chaque ligne.

### Dossier

| Champ | Description |
|---|---|
| **Dossier** | Le répertoire à parcourir — un partage monté ou un dossier local (par ex. `/data/mnt/jde_outputs`) ; `%APP_HOME%` / `%ENV%` acceptés. Quand c'**est** le dossier d'entrée du modèle, le dossier surveillé déclenche simplement son lot — voir [Mode dossier d'entrée](#input-folder-mode). |
| **Masque** | Masque de nom des fichiers à récupérer (par ex. `R42565_*`). Par défaut `*.xml` sur le dossier d'entrée du modèle. |

### Document

| Champ | Description |
|---|---|
| **Modèle de document** | Le modèle qui traite les fichiers — les modèles XML, PDF et UBL sont tous pris en charge. |
| **Manifeste** | PDF de JD Edwards seulement : manifeste pdf2xml facultatif (un exemple XML de JD Edwards). Vide : rubriques lues par alias. |

### Passage

| Champ | Description |
|---|---|
| **Fichiers pris** | **Depuis le dernier passage** *(défaut)* : les fichiers plus récents que le dernier passage, moins le recouvrement. **Tous les fichiers** : tous ceux qui correspondent au masque, quelle que soit leur date, sans repère — seul le contrôle des fichiers déjà traités empêche un second traitement. |
| **Recouvrement (heures)** | *Depuis le dernier passage* uniquement — fenêtre reprise sous le dernier passage (défaut `2`) ; un fichier en échec est retenté tant qu'il y reste. |
| **Dernier passage** | *Depuis le dernier passage* uniquement — le repère écrit à chaque exécution, hors [rattrapage](#catch-up) (instant UTC). Le vider ou saisir une date (`yyyy-MM-dd`, `yyyy-MM-ddTHH:mm:ss` en heure du serveur, ou un instant ISO) fait repartir de ce point ; un premier passage sans repère ne prend que le recouvrement. |
| **Doit être monté** | Coché, le répertoire doit être un partage monté — un point de montage non monté est signalé au lieu d'être lu comme vide. |

### Lot

Les options du lot du modèle, comme pour un lot planifié sur *Le dossier du modèle* :

| Champ | Description |
|---|---|
| **Mode** | Mode de traitement d'un lot XML : `AUTO` *(défaut, déterminé document par document)*, `SINGLE`, `BURST` ou `UBL`. |
| **Plateforme** | **Selon le modèle** *(défaut)*, **Y — forcé (modèles UBL)** ou **N — non transmis**. |
| **Remplacer l'existant** | Un fichier déjà traité est repris. À éviter avec *Tous les fichiers*, sauf si les fichiers sont retirés après traitement. Un [passage immédiat](#run-now) peut en décider autrement le temps d'une exécution. |

Les dossiers qui alimentent le **même modèle** doivent porter les mêmes options de lot : le premier dossier l'emporte, et un écart est journalisé.

---

## Déroulement d'une exécution \{#how-a-run-works\}

<svg viewBox="0 0 1000 300" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="wf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
  </defs>
  <rect x="20" y="70" width="200" height="150" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="120" y="98" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Dossier surveillé</text>
  <text x="120" y="122" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="ui-monospace, monospace">/data/mnt/jde_outputs</text>
  <text x="120" y="142" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="ui-monospace, monospace">motif R42565_&#42;</text>
  <text x="120" y="170" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">nouveaux depuis le dernier passage − recouvrement</text>
  <text x="120" y="188" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">déjà traités → écartés</text>

  <line x1="222" y1="145" x2="300" y2="145" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#wf-arrow)"/>

  <rect x="304" y="70" width="200" height="150" rx="12" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="404" y="98" fill="#4a9eff" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Conversion</text>
  <text x="404" y="124" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF → XML (pdf2xml)</text>
  <text x="404" y="142" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">en parallèle</text>
  <text x="404" y="170" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML copiés tels quels</text>

  <line x1="506" y1="145" x2="584" y2="145" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#wf-arrow)"/>

  <rect x="588" y="70" width="180" height="150" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="678" y="98" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Entrée du modèle</text>
  <text x="678" y="124" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="ui-monospace, monospace">dirInput/invoices</text>

  <line x1="770" y1="145" x2="828" y2="145" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#wf-arrow)"/>

  <rect x="832" y="70" width="148" height="150" rx="12" fill="rgba(50,215,75,0.06)" stroke="rgba(50,215,75,0.45)" strokeWidth="1.2"/>
  <text x="906" y="98" fill="#4ade80" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lot</text>
  <text x="906" y="124" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">un par modèle</text>
  <text x="906" y="142" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL · PDF · PA</text>
</svg>

1. **Lister** — chaque dossier est parcouru à la recherche des fichiers qui correspondent à son masque — plus récents que *dernier passage − recouvrement*, ou tous avec *Tous les fichiers*. Un dossier parcouru pour la première fois, sans date, ne prend que la fenêtre de recouvrement — utiliser une date de rattrapage pour l'historique.
2. **Filtrer** — les fichiers déjà traités (nom de fichier source présent dans l'archive) ou déjà en attente au format XML dans le dossier d'entrée du modèle sont écartés, sauf en mode remplacement — réglage du dossier ou choix **Remplacement** du passage.
3. **Convertir** — les PDF sont convertis en XML en parallèle dans le dossier d'entrée du modèle ; les fichiers XML et UBL sont copiés tels quels. Pour un [modèle à source PDF](./documents.md#extraction-pdf), tout PDF texte passe par les réglages d'extraction PDF du modèle au lieu du convertisseur JD Edwards.
4. **Traiter** — une fois toutes les conversions faites, un lot s'exécute par modèle : le lot en une seule JVM pour un modèle XML ou PDF, avec le parallélisme propre au lot ; la boucle fichier par fichier pour un modèle UBL, les fichiers en échec étant déplacés dans le dossier des erreurs.

La date du dernier passage avance à chaque exécution, sauf pour un [rattrapage](#catch-up). Un fichier en échec est **retenté** tant qu'il reste dans la fenêtre de recouvrement et signalé **par son nom** — il ne bloque jamais les autres : dans un lot, un fichier en erreur est marqué en échec et déplacé dans le dossier des erreurs pendant que les autres fichiers se terminent.

**Un seul lot à la fois.** Le lot d'un modèle verrouille son dossier d'entrée pendant toute sa durée : un second lot ne peut pas démarrer sur les mêmes fichiers. Un passage manuel ou planifié qui trouve le dossier verrouillé convertit quand même les nouveaux fichiers, laisse le traitement au lot en cours et le signale dans son journal.

### Mode dossier d'entrée \{#input-folder-mode\}

Un dossier surveillé dont le **Dossier est le dossier d'entrée du modèle** déclenche simplement le lot : ni copie, ni date, ni contrôle des fichiers déjà traités — le lot prend ce que contient le dossier. C'est la forme « dossier surveillé » d'un lot planifié sur *Le dossier du modèle*.

---

## Passage immédiat \{#run-now\}

**Synchronisation → Documents à traiter**, source **Dossiers surveillés**, parcourt à la demande les dossiers enregistrés — un dossier ou tous, une période, un fichier, remplacement ou non, un essai à blanc d'abord. Ses champs valent pour ce seul passage et ne sont jamais enregistrés : voir [Dossiers surveillés](../sync/fetch-input.md#watched-folders) sur cette page. Le passage se déroule en arrière-plan dans NomaUBL ; son journal signale tout dossier dont le réglage diffère du choix **Remplacement** du passage.

### Rattrapage \{#catch-up\}

Un passage avec une date **Jusqu'au** ou **Un fichier** reprend ce que le parcours habituel a manqué — une journée, un PDF absent — sans attendre le prochain passage ni décaler la planification :

- **La date du dernier passage reste inchangée** : le prochain passage planifié repart du même point.
- **Les fichiers déjà traités restent écartés**, sauf en mode remplacement. Avec un nom de fichier et **Remplacer**, un PDF mal converti est traité de nouveau, même s'il l'a déjà été. Une facture déjà envoyée à la plateforme ou traitée par elle conserve sa protection habituelle — voir [Nouvelle exécution de la source](../application/invoices.md#source-rerun).
- Les dates et le fichier s'appliquent aussi aux dossiers *Tous les fichiers*. Un dossier en [mode dossier d'entrée](#input-folder-mode) n'en tient pas compte : son lot prend tout le dossier.
- Une date **Jusqu'au** antérieure à **Depuis** est refusée, de même qu'un nom de fichier qui comporte un chemin.

---

## Planification et ligne de commande

- **Planifié** — dans **Synchronisation → [Tâches planifiées](../sync/scheduled-jobs/overview.md)**, **Nouvelle tâche → Lot**, source **Les dossiers surveillés**, exécutée **Toutes les** *N* minutes ou **Ou chaque jour à** heure fixe. La tâche cible un **Dossier** ou *Tous les dossiers*. Les sources *BI Publisher (JD Edwards)* et *Le dossier du modèle* restent disponibles. La tâche planifiée s'exécute toujours avec les réglages propres à chaque dossier.
- **Ligne de commande** — `nomaubl.sh watch-folders <env> [--folder N] [--since <date>] [--until <date>] [--file <name>] [--replace|--no-replace] [--dry-run] [--no-process]` — voir [`watch-folders`](./command-line.md#watch-folders).
- **API** — `POST /api/watch-folders/run`.

---

## Conseils & bonnes pratiques

- **Garder un recouvrement plus long que le temps de copie.** Un fichier encore en cours d'écriture au moment du passage est repris à l'exécution suivante tant qu'il reste dans la fenêtre.
- **Cocher *Doit être monté* sur les partages réseau.** Sinon, un partage non monté ressemble à un dossier vide et rien n'est traité, sans alerte.
- **Commencer par un essai à blanc.** Il montre exactement quels fichiers un nouveau dossier récupérerait avant toute conversion.
- **Récupérer un PDF manquant par son nom.** **Un fichier** avec **Depuis** et **Jusqu'au** sur son jour de dépôt le cible sans toucher à la planification ; **Remplacer** en plus retraite un PDF mal converti.
- **Un modèle, un seul jeu d'options de lot.** Deux dossiers qui alimentent le même modèle avec des options différentes sont traités avec les options du premier dossier.
