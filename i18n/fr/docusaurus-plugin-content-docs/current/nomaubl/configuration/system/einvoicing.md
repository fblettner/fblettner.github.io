---
title: E-Invoicing
description: "Configure le dialogue entre NomaUBL et une Plateforme Agréée (PA) — par référence à un api-connecteur réutilisable, avec un repli SFTP optionnel pour la soumission sortante et une section de récupération des statuts. Cinq étapes : UBL Validation · PA Connection · FTP/SFTP · Status (avec les règlements transmis en 212 Encaissée / 211 Paiement transmis) · Email (factures envoyées par e-mail), et les paramètres propres à une société. L'api-connecteur porte le flux d'authentification et les endpoints ; cette page le référence par son nom et surcharge les noms d'endpoint par tâche au besoin."
keywords: [NomaUBL, e-invoicing, CDAR, encaissement, 212 Encaissée, facture par e-mail, Plateforme Agréée, PA, api-connecteur, paMode, OAUTH2, REST API, SFTP, validation UBL, réforme facturation électronique, récupération des statuts, cycle de vie, JD Edwards, SAP, NetSuite]
---

# E-Invoicing

Le paramètre **Facturation électronique** définit **comment NomaUBL parle à une Plateforme Agréée (PA)** — la plateforme certifiée qui reçoit, valide et achemine les factures électroniques vers l'infrastructure publique française. Il définit aussi l'étape locale de transformation UBL (répertoire XSL) et les paramètres de la boucle de récupération des statuts.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé — une fois la source mappée vers UBL.

Le paramètre présente ses **cinq étapes** alignées en haut. Chaque étape indique son nom, son état — la première valeur renseignée parmi ses champs — et son nombre de champs ; un clic affiche ses champs ([fonctionnement des étapes](../settings-overview.md#section-cards)) :

1. **UBL Validation** — répertoire des transformations XSL utilisées pour convertir le XML source en UBL.
2. **PA Connection** — choix de l'api-connecteur qui porte le transport HTTP de la PA, plus surcharges de noms d'endpoint par tâche et paramètres de connexion.
3. **FTP/SFTP** — sélecteur Send Mode et identifiants du serveur SFTP utilisés quand le sélecteur est positionné sur `FTP`.
4. **Status** — la récupération du statut des factures envoyées et de leurs événements de cycle de vie, et la source des règlements transmis à la plateforme.
5. **Email** — objet et corps des factures envoyées par e-mail.

---

## Accès au paramètre \{#opening\}

- Accès : **Paramétrage → Administration → Paramètres → Facturation électronique → Facturation électronique**.
- **Paramètres de** choisit la portée : *Toutes les sociétés (par défaut)*, ou une société dotée de paramètres propres. **+ Paramètres propres à une société** en crée pour une société, à partir des paramètres par défaut sans le compte de la plateforme ; pour cette société, ils remplacent entièrement les paramètres par défaut, et NomaUBL les lit en premier. Voir [Paramètres propres à une société](../settings-overview.md#company-settings).

---

## Vue d'ensemble

<svg viewBox="0 0 1000 624" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="einv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="einv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="einv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.10"/></linearGradient>
    <marker id="einv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="580" height="584" rx="14" fill="url(#einv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>

  <rect x="232" y="30" width="127" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="240" y="37" width="16" height="16" rx="5" fill="rgba(74,158,255,0.14)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="248.0" y="48.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="262" y="48.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL VALIDATION</text>
  <text x="241" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">%APP_HOME%/%ENV%/…</text>
  <line x1="360" y1="52.0" x2="372" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#einv-flow)"/>
  <rect x="375" y="30" width="127" height="44" rx="8" fill="rgba(168,85,247,0.14)" stroke="#c084fc" strokeWidth="1.3"/>
  <rect x="383" y="37" width="16" height="16" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="391.0" y="48.5" fill="#c084fc" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄</text>
  <text x="405" y="48.5" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PA CONNECTION</text>
  <text x="384" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">pa-default · impo…</text>
  <line x1="503" y1="52.0" x2="515" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#einv-flow)"/>
  <rect x="518" y="30" width="127" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="526" y="37" width="16" height="16" rx="5" fill="rgba(255,159,10,0.14)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="534.0" y="48.5" fill="#fb923c" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">≡</text>
  <text x="548" y="48.5" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FTP/SFTP</text>
  <text x="527" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">API · 22</text>
  <line x1="646" y1="52.0" x2="658" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#einv-flow)"/>
  <rect x="661" y="30" width="127" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="669" y="37" width="16" height="16" rx="5" fill="rgba(50,215,75,0.14)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="677.0" y="48.5" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">☰</text>
  <text x="691" y="48.5" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="670" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">pa-default · 100</text>
  <line x1="220" y1="84" x2="800" y2="84" stroke="#1f2937" strokeWidth="1"/>

  <g transform="translate(0,24)">

  <text x="240" y="86" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">api-connecteur</text>
  <text x="240" y="104" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Le transport HTTP de la PA — flux d'auth, base URL, endpoints — vit dans un api-connecteur réutilisable.</text>

  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTEUR</text>
  <rect x="320" y="118" width="280" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="135" fill="#e2e8f0" fontSize="11" fontFamily="ui-monospace, monospace">pa-default ▾</text>
  <text x="610" y="135" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">éditer sous Connecteurs API</text>

  <text x="240" y="170" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Surcharges d'endpoint par tâche</text>
  <text x="240" y="186" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Nom d'endpoint sur pa-default pour chaque tâche PA. Vide = utilise le nom par défaut affiché.</text>

  <rect x="240" y="196" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="211" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Import            |  import</text>
  <rect x="240" y="220" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="235" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Import status     |  import-status</text>
  <rect x="240" y="244" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="259" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Invoice statuses  |  invoice-statuses</text>
  <rect x="240" y="268" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="283" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Resolve invoice   |  resolve-invoice</text>
  <rect x="240" y="292" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="307" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Post status       |  post-status</text>
  <rect x="240" y="316" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="331" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Report import     |  report-import</text>

  <line x1="240" y1="358" x2="780" y2="358" stroke="#1f2937" strokeWidth="1"/>

  <text x="240" y="382" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Connection</text>
  <text x="240" y="404" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIMEOUT (MS)</text>
  <rect x="320" y="394" width="120" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="411" fill="#e2e8f0" fontSize="11" fontFamily="ui-monospace, monospace">30000</text>

  <text x="460" y="404" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SSL VERIFY</text>
  <rect x="540" y="394" width="240" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="550" y="411" fill="rgb(50,215,75)" fontSize="11" fontFamily="ui-monospace, monospace">true ▾</text>

  <line x1="240" y1="438" x2="780" y2="438" stroke="#1f2937" strokeWidth="1"/>

  <text x="240" y="462" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Section FTP/SFTP — aperçu</text>
  <text x="240" y="484" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SEND MODE</text>
  <rect x="320" y="474" width="200" height="26" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="330" y="491" fill="rgb(50,215,75)" fontSize="11" fontFamily="ui-monospace, monospace">API ▾</text>
  <text x="540" y="491" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">carte SFTP atténuée hors mode FTP</text>

  <rect x="240" y="510" width="540" height="60" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1" opacity="0.5"/>
  <text x="252" y="528" fill="#94a3b8" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SFTP SERVER</text>
  <text x="252" y="542" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Host / Port / User / Password / Outbound / Inbound</text>
  <text x="252" y="558" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">utilisé quand Send Mode = FTP</text>

  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">api-connecteur réutilisable</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucun champ d'auth ni endpoint inline ici</text>
  <line x1="200" y1="115" x2="320" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  <rect x="820" y="220" width="160" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="830" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Surcharges par tâche</text>
  <text x="830" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">noms d'endpoint sur le connecteur</text>
  <line x1="820" y1="236" x2="780" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  <rect x="20" y="396" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="411" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Timeout + SSL verify</text>
  <text x="30" y="424" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">paramètres de connexion uniquement</text>
  <line x1="200" y1="412" x2="320" y2="406" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  <rect x="820" y="476" width="160" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="830" y="491" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">paMode = API / FTP</text>
  <text x="830" y="504" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide = pas d'envoi sortant</text>
  <line x1="820" y1="492" x2="520" y2="492" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#einv-arrow)"/>

  </g></svg>

---

## Carte 1 — UBL Validation

Cette section configure le **répertoire des fichiers XSL** utilisés pour **transformer le XML source en UBL**. La validation de conformité UBL passe par des schématrons standards, documentés sur la page [Validate](../../ubl-tools/validate.md).

| Champ | Description |
|---|---|
| **XSLT Directory** | Répertoire qui contient les fichiers de transformation `.xsl` utilisés pour convertir le XML source en UBL. Le placeholder `%APP_HOME%` se développe vers la racine d'installation NomaUBL. |

### Défauts pour les factures manuelles / sans modèle

Utilisés quand une facture n'a **aucun document** — créée dans l'éditeur manuel, ou un UBL déjà formé traité sans modèle. Les valeurs d'un document priment toujours.

| Champ | Description |
|---|---|
| **Activity (FEAA10)** | Code d'activité obligatoire écrit dans la ligne de log `F564230`. Sans lui, une facture manuelle ne peut pas être enregistrée. |
| **Type (typePiece)** | Type de document inscrit sur la ligne de log. |
| **LISIBLE** | `Y` rend un PDF lisible depuis l'UBL et l'incorpore comme copie LISIBLE. |
| **PDF template** | Le modèle qui rend la LISIBLE — *Built-in*, ou un modèle personnalisé depuis [Modèles PDF](../../management/pdf-templates.md). |
| **Locale** | Locale du PDF rendu (par ex. `fr_FR`, `en_US`). |

---

## Carte 2 — PA Connection

### api-connecteur

Le transport HTTP de la PA — flux d'authentification, base URL, endpoints — vit dans un [api-connecteur](../api-connectors.md) réutilisable. Cette page **le référence par son nom uniquement** et ne porte jamais de champ d'auth ni d'endpoint HTTP en ligne. L'`pa-default` embarqué couvre le flux standard ; choisir un autre connecteur quand la PA utilise un schéma d'auth non standard ou quand plusieurs PA demandent des connecteurs différents.

| Champ | Description |
|---|---|
| **Connector** | Liste déroulante des templates `api-connector`. Le connecteur sélectionné porte le `baseUrl`, l'`authType`, les identifiants, l'endpoint de jeton et le catalogue d'endpoints HTTP. Modifier le connecteur lui-même sous [Connecteurs API](../api-connectors.md). |

### Surcharges d'endpoint par tâche

Chaque tâche PA dans NomaUBL a un nom d'endpoint par défaut. Quand l'api-connecteur utilise un nom différent pour la même tâche, saisir une surcharge ci-dessous. Laisser vide pour utiliser le nom par défaut affiché.

| Champ | Défaut | Utilisé par |
|---|---|---|
| **Import** | `import` | Soumission d'une facture à la PA. |
| **Import status** | `import-status` | Sondage du statut d'import de la PA. |
| **Invoice statuses** | `invoice-statuses` | Boucle de récupération des statuts du cycle de vie. |
| **Resolve invoice** | `resolve-invoice` | Résolution d'un identifiant attribué par la PA à partir d'une clé de document NomaUBL. **Facultatif** — laissé indéfini, la mise à jour d'un statut vers la plateforme utilise l'UUID plateforme capturé lors du dépôt au lieu d'une recherche : un connecteur sans endpoint de recherche fonctionne donc quand même. Les plateformes qui exigent la recherche continuent de l'utiliser. |
| **Post status** | `post-status` | Renvoi des statuts vendeur (actions réglementaires) vers la PA. |
| **Report import** | `report-import` | Soumission e-Reporting quand les paramètres [e-reporting](./ereporting.md) retombent sur le connecteur e-invoicing. |
| **Status (CDAR)** | `cdar-import` | Dépôt d'un statut transmis par NomaUBL — 212 Encaissée, statuts de l'acheteur, 211 Paiement transmis — sous forme de flux de statut de cycle de vie (CDAR). Sans lui, les statuts sont construits et contrôlés mais pas transmis. |
| **Status (CDAR) check** | `cdar-status` | L'accusé de la plateforme pour un flux de statut transmis : accepté, ou refusé avec son motif (même recherche de flux que `report-status`). |

### Connection

Paramètres de niveau connexion qui s'appliquent à **chaque appel routé via l'api-connecteur choisi**.

| Champ | Défaut | Description |
|---|---|---|
| **Timeout (ms)** | `30000` | Timeout des requêtes HTTP en millisecondes. Les appels trop longs sont annulés au-delà. |
| **SSL Verify** | `true` | Validation du certificat TLS de la PA. À positionner sur `false` uniquement en environnement de non-production avec des certificats auto-signés. |

---

## Carte 3 — FTP/SFTP

### Send Mode

| Champ | Valeurs | Description |
|---|---|---|
| **Send Mode** *(`paMode`)* | `API` *(défaut)* / `FTP` / *(vide)* | Transport utilisé pour **envoyer les factures à la PA**. `API` route la soumission via l'api-connecteur choisi sur la carte précédente ; `FTP` écrit l'UBL dans un fichier temporaire et le pousse en SFTP via le serveur ci-dessous ; *(vide)* ignore complètement la soumission sortante (utile pendant le câblage d'un nouveau type de document). La récupération des statuts, le polling d'import et les actions vendeur passent toujours par l'API quel que soit ce choix. |

### SFTP Server

La carte entière est atténuée quand *Send Mode* ≠ `FTP` — ces champs ne s'appliquent qu'au transport SFTP.

| Champ | Description |
|---|---|
| **Host** | Hôte SFTP (par exemple `ftp.plateformeagree.fr`). |
| **Port** | Port SFTP. Défaut `22`. |
| **User** | Utilisateur SFTP. |
| **Password** | Mot de passe SFTP. |
| **Outbound Dir** | Répertoire distant où NomaUBL dépose les fichiers UBL pour la PA (par exemple `/out/invoices/`). |
| **Inbound Dir** | Répertoire distant où la PA écrit les mises à jour de statut que NomaUBL récupère (par exemple `/in/status/`). |

---

## Carte 4 — Status

La section **Status Retrieval** pilote la boucle de récupération des statuts de cycle de vie.

| Champ | Défaut | Description |
|---|---|---|
| **Page size** | `100` | Nombre de statuts récupérés par page lors du polling de la PA. Pour une recherche de flux AFNOR (un `limit`, sans offset), il doit correspondre à ce que l'endpoint envoie comme `limit` via la variable `{{pageSize}}` : en mode *Last event*, une page pleine est suivie d'une nouvelle recherche à partir de son événement le plus récent jusqu'à obtenir une page incomplète — une rafale plus grande qu'une page n'est jamais tronquée. |
| **Last retrieved at** | *(mis à jour automatiquement)* | Date ISO de la dernière récupération réussie (par exemple `2025-01-01T00:00:00Z`). Mis à jour automatiquement après chaque exécution ; une édition manuelle agit comme point de départ — utile pour rejouer une fenêtre. Tenue **par source de statuts** : une surcharge société qui interroge via son propre connecteur ou endpoint de statuts garde sa propre date (à sa première exécution, elle part de celle du modèle par défaut), tandis que les surcharges qui partagent le connecteur par défaut suivent la date du modèle par défaut. Une page en échec ne retient que cette source. |
| **Status connector** | *(vide = même connecteur que la PA)* | Connecteur utilisé **uniquement** pour la récupération des statuts de cycle de vie. À renseigner sur une surcharge société quand la PA délivre des identifiants de statuts distincts par société (Esker) : l'envoi garde le connecteur PA partagé, les statuts passent par celui-ci. |
| **Watermark advance** | `Now` *(défaut)* | Mode recherche uniquement. *Now* place le curseur à l'heure d'interrogation. *Last event* le place sur le `updatedAt` source de l'élément le plus récent récupéré — pour les PA qui plafonnent leur recherche sans pagination (Yooz : 200 flux), une rafale est ainsi vidée sur plusieurs interrogations au lieu d'en perdre la fin. Demande le mappage connecteur `event.updatedAt` (par ex. `item.updatedAt`) et des éléments renvoyés du plus ancien au plus récent. |

### Import et interrogation du cycle de vie

| Champ | Défaut | Description |
|---|---|---|
| **Import status mode** | `per-invoice` *(défaut)* | `per-invoice` interroge chaque facture en attente par son id de transaction. `search` demande plutôt à la plateforme tous les flux mis à jour depuis la dernière récupération (la date est conservée d'une exécution à l'autre) et rapproche les résultats des factures en attente — pour les plateformes sans recherche de statut par facture, comme Yooz Rising. |
| **Import parallel** | *(défaut `4`, max `8`)* | Nombre de factures en attente (statut 9906) que le contrôle de statut d'import interroge **en même temps**. À augmenter pour résorber plus vite un gros arriéré ; mettre `1` pour l'ancien comportement séquentiel. |
| **Import group size** | *(défaut `1`, max `100`)* | Mode d'import `per-invoice` uniquement. Nombre de factures par requête, pour une plateforme qui accepte une liste d'identifiants (TX2 : `10`) : le corps du point d'accès contient alors `{{uuids}}` dans son tableau JSON — les identifiants entre guillemets doubles, séparés par des virgules ; `{{uuid}}` reste le premier identifiant. Les factures sont regroupées par société et par flux, et une facture sans identifiant de la plateforme est interrogée seule. Une facture absente de la réponse, ou sans statut dans celle-ci, reste en attente. `1` = une requête par facture. |
| **Poll parallel** | *(défaut `4`)* | Même réglage pour l'interrogation du cycle de vie par facture — nombre de factures dont le statut est récupéré simultanément. |
| **Poll group size** | *(défaut `1`, max `100`)* | Même regroupement pour le relevé du cycle de vie facture par facture, pour une plateforme qui accepte une liste d'identifiants de documents (TX2 : `10`), avec `{{uuids}}` dans le corps du point d'accès. `1` = une requête par facture (`{{uuid}}`). |
| **Min invoice date** | *(vide = pas de seuil)* | Un **seuil d'ingestion** : une facture du pipeline XML datée avant cette date est écartée d'emblée — pas d'écriture en base, pas de génération, pas d'envoi PA. Il protège les relances d'anciens jobs BIP et les archives héritées (un document avec une ligne d'archive mais sans en-tête paraîtrait sinon « jamais envoyé » et serait renvoyé). Les dates de facture vides ou illisibles ne sont jamais bloquées. |
| **Lifecycle endpoints** | *(vide = `invoice-statuses`)* | Nom(s) d'endpoint du connecteur à interroger pour les événements de cycle de vie, séparés par des virgules. Ajoutez `invoice-statuses-selfbilled` à côté de `invoice-statuses` quand la plateforme répartit ses cycles de vie ventes et achats (auto-facturation) sur des endpoints distincts, pour collecter les deux. Les endpoints inconnus sont ignorés. |

### Règlements (212 Encaissée, 211 Paiement transmis) \{#payments\}

Sur les paramètres par défaut seulement. La tâche *Payments received (212)* lit les règlements de cette source et transmet un statut *Encaissée* (212) par règlement d'une facture B2B émise et parvenue à la plateforme et — quand une requête des paiements fournisseurs est renseignée — un statut *Paiement transmis* (211) par paiement fait à un fournisseur, sur la facture reçue qu'il règle (retrouvée par le numéro de facture du fournisseur et son SIREN). Chaque statut est contrôlé selon les règles AFNOR avant sa transmission ; un règlement n'est jamais transmis deux fois, et un règlement dont la facture n'est pas encore à la plateforme l'attend. Les statuts sont présentés dans [Statuts transmis](../../sync/statuses-sent.md#payments) ; sa [mise en place](../../sync/statuses-sent.md#setup) détaille ce qu'il faut prévoir.

| Champ | Défaut | Description |
|---|---|---|
| **Payments source** | *— none —* | Connecteur SQL qui renvoie les règlements, par exemple [`jde-sql`](../sql-connectors.md#jde-sql). |
| **Payments query** | `getPayments` | Requête de ce connecteur, qui renvoie `DOC`, `DCT`, `KCO`, `PAYMENT_ID`, `PAYMENT_DATE`, `AMOUNT`, `CURRENCY`. |
| **Invoices** | Every B2B invoice | Factures B2B émises et acceptées par la plateforme : *Every B2B invoice* (toutes), ou *VAT due on payment only (212 mandatory)* (seulement celles dont la TVA est exigible à l'encaissement). |
| **Days read back** | `30` | Règlements des N derniers jours. |
| **Supplier payments query** | *— none —* | Requête des paiements faits aux fournisseurs, transmis en 211 Paiement transmis (par exemple `getSupplierPayments`). Vide : aucun. |

L'intervalle de la tâche se règle dans les [Tâches planifiées](../../sync/scheduled-jobs/overview.md).

### Autofacturation et fréquences d'interrogation

:::info[Les factures d'auto-facturation empruntent leurs propres endpoints]
Une facture d'auto-facturation (type 261, 389, 471, 473, 500, 501 ou 502) est transmise via le canal « achats » de la plateforme : NomaUBL emploie automatiquement la variante `-selfbilled` d'un endpoint (`import-selfbilled`, `import-status-selfbilled`) quand le connecteur la définit, et retombe sur l'endpoint standard sinon. La connexion à la plateforme — URL et identifiants — reste identique ; seuls les endpoints diffèrent.
:::

:::info[Les intervalles de polling se règlent dans `global`]
Les intervalles qui pilotent la fréquence de polling de la PA — `fetchImportInterval`, `fetchStatusInterval`, cadence e-reporting — sont des réglages globaux modifiés depuis chaque tâche de la page [Tâches planifiées](../../sync/scheduled-jobs/overview.md) ; ils s'appliquent à toutes les sociétés.
:::

---

## Carte 5 — Email \{#email\}

Objet et corps des factures envoyées par e-mail, pour les [types de document](./document-types.md#email) où *E-mail* est coché. La langue suit celle du PDF lisible ; vide = le texte intégré affiché dans le champ. Un modèle de document peut définir les siens.

| Champ | Texte intégré |
|---|---|
| **Subject (FR)** · **Body (FR)** | `{{documentType}} {{number}} du {{date}} - {{issuer}}` et un court message qui reprend le numéro, la date et le montant. |
| **Subject (EN)** · **Body (EN)** | `{{documentType}} {{number}} of {{date}} - {{issuer}}` et le même message en anglais. |

**Insérer…** présente les variables : `{{documentType}}` (Facture / Avoir), `{{number}}`, `{{date}}`, `{{dueDate}}`, `{{amount}}`, `{{currency}}`, `{{issuer}}`, `{{customer}}`. Le serveur de messagerie se règle sous [E-mail](./global.md#email).

---

## Liaisons d'actions

Les liaisons d'actions multi-appels se modifient sur une page dédiée, sous [Gestion → Liaisons d'actions](../../management/actions.md). Elles sont stockées sur ce modèle (`action.N.id` / `.connector` / `.endpoint` / `.params`). Cette page gère la liste multi-appels, le drapeau *Arrêt sur échec* par appel et le chaînage des réponses via les placeholders `{call.N.fieldName}`.

---

## Conseils & bonnes pratiques

- **Choisir d'abord l'api-connecteur.** Sans connecteur, les champs *Surcharges d'endpoint par tâche* restent masqués et la PA est inaccessible. L'`pa-default` embarqué est un point de départ raisonnable.
- **Laisser les surcharges par tâche vides quand les noms d'endpoint du connecteur correspondent déjà.** Un connecteur `pa-default` qui propose un endpoint littéralement nommé `import` n'a pas besoin d'une surcharge sur la ligne *Import*. La page n'enregistre que les valeurs qui diffèrent du défaut — saisir le défaut est sans effet mais ajoute du bruit.
- **Démarrer en `paMode=` (vide)** lors du câblage d'un nouveau type de document. Le pipeline UBL fonctionne de bout en bout sans impliquer la PA, ce qui fait remonter les mappings sources et les échecs Schematron avant que le réseau soit dans la boucle. Basculer sur `API` une fois le côté données propre.
- **N'utiliser SFTP que quand la PA l'exige réellement.** REST est plus simple à diagnostiquer, et le panneau de test de l'api-connecteur fournit un retour clair. SFTP convient quand la PA impose un dépôt fichier ou pour des soumissions par lots à fort volume.
- **Modifier les intervalles d'interrogation sur la page Tâches planifiées, pas ici.** Ouvrir la tâche *Import PA (suivi des dépôts)* ou *Récupération des statuts PA* ; l'enregistrement recharge immédiatement la planification.
- **Tester contre un mock Postman ou un stub local** en hors-ligne : il suffit de pointer l'api-connecteur vers l'URL du mock.
- **Ne donner des paramètres propres à une société que si elle diffère.** **+ Paramètres propres à une société** part des paramètres par défaut ; ne modifier que ce qui diffère — typiquement le connecteur, quelques surcharges d'endpoint ou les identifiants SFTP quand la société `00070` utilise une PA distincte.
- **Ajouter les points d'accès `cdar-import` et `cdar-status` au connecteur de la plateforme** avant de régler l'intervalle de la tâche des règlements.
