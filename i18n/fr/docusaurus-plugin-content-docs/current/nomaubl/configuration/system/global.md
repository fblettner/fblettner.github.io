---
title: Global
description: "Paramètres globaux de NomaUBL, chacun présenté comme un paramètre à part dans la page Paramètres : dossiers et environnement, traitement, journal du serveur, rendu PDF, e-mail (avec la redirection de test des factures envoyées par e-mail), assistant IA, réglages des tâches (plage de silence, envoi groupé, rétention, plusieurs serveurs, file d'impression BIP), marques BI Publisher, licence, authentification, navigation et listes."
keywords: [NomaUBL, paramètres globaux, répertoires, SMTP, redirection des e-mails de factures, Ghostscript, XSL, Anthropic, licence, journal serveur, rétention, réglages des tâches, marques BI Publisher, assistant IA, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Global

Les paramètres **Global** rassemblent ce qui s'applique à **l'ensemble de l'application NomaUBL** : arborescence de fichiers et environnement, options de traitement, journal serveur, rendu PDF, serveur d'e-mails, assistant IA, réglages communs aux tâches planifiées, licence et authentification. Ils valent quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé ; les quelques réglages propres à BIP sont signalés là où ils apparaissent.

Ils sont enregistrés ensemble, mais chaque partie est un paramètre à part dans la page [Paramètres](../settings-overview.md) (**Paramétrage → Administration → Paramètres**) : *Dossiers et environnement*, *Traitement*, *Journal du serveur*, *Rendu PDF*, *E-mail*, *Assistant IA* et *Licence* dans **Plateforme**, *Authentification* dans **Sécurité**, *Réglages des tâches* et *Marques BI Publisher* dans **Tâches et entrées**, *Navigation et listes* dans **Vues et affichage**. La recherche de l'accueil des Paramètres retrouve n'importe lequel de leurs champs par son libellé ou sa clé. Les libellés des champs restent en anglais : ils sont cités tels qu'ils s'affichent.

Les tâches elles-mêmes — interrogations de la PA, lots de documents, rapports quotidiens, reprises automatiques, contrôles du cycle de vie, purge de rétention — ne se règlent pas ici : elles se trouvent sur la page [Tâches planifiées](../../sync/scheduled-jobs/overview.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 536" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlgm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlgm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlgm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlgm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="488" rx="14" fill="url(#nlgm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="868" y="32" width="92" height="22" rx="5" fill="url(#nlgm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="914.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="794" y="32" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="827.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="240" y="66" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="81" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Plateforme</text>
  <text x="405.8" y="81" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="417.8" y="81" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">E-mail</text>
  <rect x="899" y="66" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="66" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="112" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Serveur SMTP, identifiants et adresse d'expédition</text>
  <text x="254" y="144" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">SMTP SERVER</text>
  <rect x="250" y="154" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="171" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Host</text>
  <text x="262" y="184" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpHost</text>
  <rect x="620" y="165" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="179.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">smtp.example.com</text>
  <rect x="250" y="198" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="215" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Port</text>
  <text x="262" y="228" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpPort</text>
  <rect x="620" y="209" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="223.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">587</text>
  <rect x="250" y="242" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="259" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">TLS (STARTTLS)</text>
  <text x="262" y="272" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpTls</text>
  <rect x="620" y="253" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="267.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Y – Yes ▾</text>
  <rect x="240" y="124" width="720" height="170" rx="10" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="306" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">SSL …</text>
  <text x="254" y="336" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">SMTP CREDENTIALS</text>
  <rect x="250" y="346" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="363" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Password</text>
  <text x="262" y="376" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">smtpPassword</text>
  <rect x="620" y="357" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="371.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">renseigné — laisser vide pour le garder</text>
  <rect x="858" y="357" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="891.0" y="371.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Le vider</text>
  <rect x="240" y="316" width="720" height="82" rx="10" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="426" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">TEST ENVIRONMENT</text>
  <rect x="250" y="436" width="700" height="54" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="453" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Redirect invoice emails to</text>
  <text x="262" y="466" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Every invoice email goes here instead. Blank in production.</text>
  <text x="262" y="479" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">invoiceEmailRedirect</text>
  <rect x="620" y="447" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="461.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">test@example.com</text>
  <rect x="240" y="406" width="720" height="92" rx="10" fill="none" stroke="#334155" strokeWidth="1"/>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un paramètre global</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Plateforme › E-mail</text>
  <line x1="200" y1="83.0" x2="240" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Serveur SMTP</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">hôte, port, TLS ou SSL</text>
  <line x1="200" y1="187.0" x2="262" y2="190" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="20" y="336" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mot de passe</text>
  <text x="30" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide pour le garder</text>
  <line x1="200" y1="353.0" x2="262" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="1000" y="336" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le vider</text>
  <text x="1010" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">effacé au prochain enregistrement</text>
  <line x1="1000" y1="353.0" x2="950" y2="368" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
  <rect x="1000" y="446" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="461" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environnement de test</text>
  <text x="1010" y="474" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tous les e-mails vers une adresse</text>
  <line x1="1000" y1="463.0" x2="942" y2="458" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlgm-arrow)"/>
</svg>

Les libellés de cet éditeur restent en anglais, comme dans l'application.

---

## Dossiers et environnement \{#directories\}

### Home Directories

| Champ | Description |
|---|---|
| **Application Home** | Répertoire racine d'installation de NomaUBL (par ex. `/app/nomaubl`). Résolu par le placeholder `%APP_HOME%` utilisé dans les chemins de documents. |
| **Demo instance** | `N` (défaut) / `Y`. Désigne l'instance comme instance de démonstration : elle peut alors, et seulement alors, être remplie de factures fictives — voir [Corpus de démonstration](../../installation/demo-corpus.md). Jamais sur une instance client. |
| **Environment** | Nom court d'environnement (par ex. `demo`, `PD`). Résout le placeholder `%ENV%` dans les chemins des documents (`rtf`, `xsl`, `ublXslt`), permettant à un même modèle de cibler plusieurs environnements. Le nom s'affiche aussi en **badge à droite du titre de l'application** et dans l'onglet du navigateur. |
| **Theme colour** | Couleur d'accent de l'environnement. Remplace le bleu d'accent de toute l'interface — titre, badge d'environnement, boutons principaux, liens, contours de focus — pour distinguer chaque environnement d'un coup d'œil. Badge et couleur sont servis par un endpoint public : la page de connexion les affiche déjà. Vide = bleu par défaut. |
| **Process Home** | Répertoire de travail utilisé par NomaUBL pendant le traitement (par ex. `/app/nomaubl/process`). |


Les champs de chemin — *Process Home*, les répertoires ci-dessous et le *Server log file* du *Journal du serveur* — portent le bouton `{ }` (*Insérer…*) : il liste `%APP_HOME%`, `%ENV%` et `%PROCESS_HOME%` et insère celle choisie à la position du curseur.

### File Paths

| Champ | Description |
|---|---|
| **Input Directory** | Répertoire de dépôt des nouveaux documents à traiter (spools XML, pièces jointes…). |
| **Process Directory** | Répertoire contenant les fichiers en cours de traitement. |
| **Temp Directory** | Répertoire temporaire utilisé pour les artéfacts intermédiaires. |
| **Single Output Dir** | Répertoire de sortie des documents traités en mode *single*. |
| **Bursting Directory** | Répertoire de sortie des documents produits en mode *bursting* (un fichier par facture). |
| **Errors Directory** | Répertoire où un fichier en échec de traitement est déplacé. Lors d'un traitement de dossier, mettre le fichier fautif de côté empêche un balayage répété de réessayer indéfiniment le même fichier. Laissé vide, le fichier reste en place (comportement précédent). |

---

## Traitement \{#processing\}

### XSL Paths

| Champ | Description |
|---|---|
| **XDO Config** | Chemin vers le fichier de configuration `xdo.cfg` de BI Publisher utilisé pour la génération PDF. |

### Options

| Champ | Valeurs | Description |
|---|---|---|
| **Update DB** | `Y` / `N` | À `Y`, les exécutions de traitement enregistrent leurs résultats en base de données. À positionner à `N` uniquement pour des exécutions à blanc (dry-run) ou des phases de débogage. |
| **Max threads** | *(vide = tous les cœurs)* | Limite le nombre de factures traitées simultanément. Un modèle à source XML peut traiter tout son dossier d'entrée en une seule exécution **parallèle** — bien plus rapide sur un dossier de milliers de fichiers mono-facture, et de la même façon pour un balayage planifié, une exécution à la demande et le traitement par lot en ligne de commande. Chaque fichier reste une unité à part entière (nom, archive source et traçabilité conservés) et l'échec d'un fichier n'arrête pas les autres. Renseignez une valeur pour garder des ressources aux autres services d'un serveur partagé ; laissez vide pour utiliser tous les cœurs disponibles. Les modèles UBL et le traitement par travail (BIP) ne sont pas concernés. Il limite aussi le retraitement groupé, qui lance un lot par modèle. |
| **`debugProfile`** | `Y` / `N` | À `Y`, chaque exécution écrit des **lignes de chronométrage par étape** dans `F564237` pour chaque phase du pipeline : analyse d'en-tête, analyse des lignes, validation, émission UBL, envoi PA. Les lignes apparaissent sur le [Tableau de bord IT](../../application/tech-dashboard.md) — le flux *Traitements en cours · direct* les marque avec le nom de l'étape, et le widget *Temps par modèle* décompose la moyenne par étape. À laisser à `N` en production ; à passer à `Y` le temps d'un lot pour analyser un pipeline lent. À désactiver dès que l'étape lente est identifiée — les lignes additionnelles gonflent rapidement `F564237` sous charge. |

### Ghostscript

| Champ | Description |
|---|---|
| **GS Command** | Ligne de commande complète Ghostscript utilisée pour le post-traitement PDF (par ex. `gs -dBATCH ...`). Les valeurs multi-lignes sont acceptées. |

---

## Journal du serveur \{#server-log\}

### Server log

| Champ | Défaut | Description |
|---|---|---|
| **Server log file** | *(vide = automatique)* | Fichier lu par la vue [Journal serveur](../../application/diagnostics/server-log.md). Vide = le fichier vers lequel le lanceur redirige la sortie du serveur (`nomaubl-<env>.log`) ; à renseigner quand le serveur est démarré par un autre lanceur. |
| **Log size cap (MB)** | `100` | Au-delà de cette taille, le journal courant est copié en `.1` puis vidé sur place, les copies plus anciennes étant décalées. Le lanceur continue d'écrire dans le même fichier. `0` = jamais de rotation. |
| **Log files kept** | `5` | Nombre de copies conservées à côté du journal. |
| **Log repeat window (s)** | `600` | Une ligne WARN ou ERROR identique à une ligne écrite dans cette fenêtre est comptée et non réécrite ; une ligne de synthèse suit avec le nombre de répétitions. `0` = désactivé. |
| **Log levels** | *(vide = tout)* | Niveau minimal par module — `DEBUG`, `INFO`, `WARN`, `ERROR` — sous forme de paires `MODULE=NIVEAU` séparées par des virgules ; `*` désigne tous les autres modules (par ex. `STATUS=WARN, API=INFO, *=INFO`). |

La rotation, la suppression des répétitions et les niveaux ne s'appliquent qu'en mode serveur ; un traitement en ligne de commande écrit sur sa propre sortie. Pour un code PA absent du catalogue des statuts ou une facture inconnue de NomaUBL, la récupération des statuts n'écrit pas d'avertissement par événement : l'exécution se termine par une ligne par code, avec son nombre et une facture en exemple, et les codes non reconnus sont listés par le contrôle de configuration du [Tableau de bord IT](../../application/tech-dashboard.md).

---

## Rendu PDF \{#pdf\}

### PDF

| Champ | Description |
|---|---|
| **Logo path** | Chemin du logo de la société, dessiné en haut du bloc fournisseur quand un modèle PDF a *Afficher le logo* activé (voir [Modèles PDF](../../management/pdf-templates.md)). Accepte les variables de chemin `%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%`, `%KCO%`, `%DOC%`, `%DCT%` et tout jeton `{{…}}` du catalogue de facture — par ex. `%APP_HOME%/logos/{{kco}}.png`, pour que chaque société pointe vers son propre logo. Un bouton `{ }` ouvre une liste de jetons filtrable. PNG, JPG et GIF sont pris en charge. |
| **Logo offset X (pt)** | Décalage horizontal du logo, en points, pour absorber une marge interne au fichier source. Défaut `0`. |
| **Logo width (pt)** / **Logo height (pt)** | Cadre dans lequel le logo est mis à l'échelle, en points : proportions conservées, agrandissement si l'image est plus petite ; une seule dimension laisse l'autre suivre l'image. Vide = l'ancien plafond de 200 × 80 points, sans agrandissement. L'aperçu du constructeur visuel utilise la même taille que le PDF produit. |

---

## E-mail \{#email\}

Configure le serveur SMTP sortant utilisé par NomaUBL pour l'envoi des notifications, des rapports et des factures par e-mail.

### SMTP Server

| Champ | Description |
|---|---|
| **Host** | Hôte SMTP (par ex. `smtp.example.com`). |
| **Port** | Port SMTP (typiquement `587` pour STARTTLS, `465` pour SSL implicite, `25` en clair). |
| **TLS (STARTTLS)** | `Y` / `N` — négocie l'élévation de la connexion en TLS via la commande `STARTTLS`. |
| **SSL** | `Y` / `N` — établit la connexion en SSL implicite (rare en SMTP moderne, incompatible avec STARTTLS). |

### SMTP Credentials

| Champ | Description |
|---|---|
| **Username** | Identifiant d'authentification SMTP. |
| **Password** | Mot de passe associé à l'identifiant SMTP. |

### Sender

| Champ | Description |
|---|---|
\1
### Environnement de test \{#invoice-email-redirect\}

| Champ | Description |
|---|---|
| **Redirect invoice emails to** | Sur un environnement de test, chaque facture envoyée par e-mail part vers cette adresse au lieu de celle de l'acheteur, l'adresse de l'acheteur étant rappelée dans l'objet. Vide en production. |

Les factures sont envoyées par e-mail pour les [types de document](./document-types.md) où *E-mail* est coché ; leur objet et leur corps se règlent sous [Facturation électronique › Email](./einvoicing.md#email).

---

## Assistant IA \{#ai\}

Réglages du lien de NomaUBL avec les modèles d'Anthropic. **API Key**, **Model** et **Max output tokens** servent au mapping que l'[éditeur XSL](../../ubl-tools/xsl-editor.md) demande à NomaUBL de proposer ; la documentation, les procédures (*playbooks*) et les outils sur les données servent à [Claude (MCP)](../../application/claude-mcp.md) quand le point d'accès MCP est activé. *System Prompt* et *Custom Tools* ne s'appliquent qu'aux réponses de la route de conversation de NomaUBL (`/api/ai/chat`) ; la proposition de mapping les ignore. L'assistant des écrans est décrit dans [Capacités IA](../../application/ai-capabilities.md).

### Anthropic AI

| Champ | Description |
|---|---|
| **API Key** | Clé d'API Anthropic. Sans clé valide, NomaUBL n'appelle aucun modèle. |
| **Model** | Modèle appelé par NomaUBL, sauf si la demande en désigne un autre. Par défaut *Sonnet 5.5* ; Opus, Fable et Haiku sont aussi proposés. |
| **Max output tokens** | Longueur maximale d'une réponse, de `1024` à `32000` (défaut `8192`). |

### Documentation

| Champ | Description |
|---|---|
| **Source** | `llms` *(défaut)* : le fichier de documentation est téléchargé et interrogé sur ce serveur. `sitemap` : le modèle consulte lui-même les pages. |
| **llms-full.txt URL** | Pages en anglais (défaut `https://docs.nomana-it.fr/llms-full.txt`). Rafraîchi toutes les 6 heures ; une URL, un chemin local ou une URL `file:`. S'il est injoignable au démarrage, la copie fournie avec l'application est utilisée. |
| **llms-full.fr.txt URL** | Pages en français, utilisées quand l'interface est en français (défaut `https://docs.nomana-it.fr/llms-full.fr.txt`, retenu aussi quand le champ est vide). Si le fichier français ne peut pas être chargé, l'assistant se replie sur les pages anglaises. |
| **Section** | Partie du fichier à indexer (son en-tête `# === … ===`, par ex. `NomaUBL`). Vide = tout le fichier. |

### Playbooks

| Champ | Description |
|---|---|
| **Custom playbooks** | Procédures de diagnostic que l'assistant charge à la demande, une par titre `## nom`. Un nom intégré — `refused-invoice`, `missing-invoice`, `ereporting-error`, `status-not-updated` — remplace la procédure fournie. |

### Assistant Behaviour

| Champ | Description |
|---|---|
| **System Prompt** | Consigne facultative utilisée à la place de la consigne NomaUBL intégrée. Vide = la consigne intégrée. |
| **Allowed Doc Domains** / **Docs Sitemap URL** / **Docs Path Prefix** | Mode *sitemap* uniquement : domaines que le modèle peut consulter, adresse du plan du site (mise en cache 6 heures), préfixe des entrées retenues. |
| **Custom Tools** | Outils en lecture seule sur les données de l'instance (factures, erreurs, historique, tableaux de bord, journal serveur, réglages avec secrets masqués, fichiers d'exemple et mapping), pour les réponses de la route de conversation. `N` : la documentation seulement. Claude en MCP a son propre réglage, *MCP endpoint*, plus bas. |
| **AI usage kept (days)** | Durée de conservation de l'enregistrement affiché par la vue [Utilisation de l'IA](../../application/diagnostics/ai-usage.md). Vide = 90. |

### MCP server

| Champ | Description |
|---|---|
| **MCP endpoint** | `N` par défaut. `Y` : Claude Desktop, Claude Code et un connecteur claude.ai utilisent les outils de cette instance sur `/mcp`, au nom d'un utilisateur dont le rôle a *Accès MCP* — voir [Claude (MCP)](../../application/claude-mcp.md). |
| **Allow changes over MCP** | `N` par défaut : lecture seule. `Y` : Claude peut enregistrer des analyses, des mappings et des documents à la demande de l'utilisateur — voir [Modifications](../../application/claude-mcp.md#changes). |

Ce que ces réglages laissent sortir de l'instance est décrit dans [Données transmises à Anthropic](../../application/ai-data-sent.md).

Le groupe **TLS / Corporate Proxy** porte le chemin et le mot de passe d'un magasin de certificats, et *Disable TLS validation*, réservé à un diagnostic bref.

---

## Réglages des tâches \{#job-defaults\}

<a id="onglet-7--job-defaults"></a>

Réglages communs aux tâches d'arrière-plan. Les tâches elles-mêmes — intervalles, heures quotidiennes, lots de documents, rapports, reprises automatiques et contrôles du cycle de vie — se gèrent dans **Synchronisation → [Tâches planifiées](../../sync/scheduled-jobs/overview.md)** ; un enregistrement depuis cette page recharge immédiatement la planification.

### Quiet window \{#quiet-window\}

| Champ | Description |
|---|---|
| **Quiet window from / to (HH:mm)** | Fenêtre quotidienne pendant laquelle les deux interrogations PA (import et récupération des statuts) sont automatiquement suspendues — à placer sur une campagne d'envoi pour que les interrogations d'import par facture ne s'accumulent pas pendant que la PA intègre le lot. Peut franchir minuit ; laisser les deux vides pour désactiver. S'applique sans redémarrage et s'affiche sur la carte *Planificateur* du Tableau de bord IT, en surbrillance quand elle est active. |

### Bulk Send \{#bulk-send\}

Valeurs par défaut de tout envoi groupé vers la PA — *Tout envoyer* (factures en attente) et *Tout renvoyer* du [Tableau de bord IT](../../application/tech-dashboard.md), le [renvoi groupé de la liste des factures](../../application/invoices.md#bulk-resend) et la commande `-send-waiting`. Chaque routine de reprise nocturne [Auto-Retry](../../sync/scheduled-jobs/auto-retry.md) peut les surcharger sur sa propre ligne.

| Champ | Description |
|---|---|
| **Parallel workers** | *(défaut `4`)* Nombre de factures envoyées à la PA en même temps. Mettre `1` pour un envoi séquentiel. |
| **Delay per worker (ms)** | *(défaut `100`)* Pause qu'observe chaque travailleur entre deux appels, pour rester dans l'enveloppe de débit de la PA. |

### Retention \{#retention\}

Lignes de base conservées par table par la tâche quotidienne **Purge de rétention**. Désactivée par défaut : rien n'est supprimé tant qu'un nombre de jours n'est pas saisi, sauf les notifications, qui gardent leurs 90 jours ; une mise à jour ne supprime donc rien d'elle-même. Le fichier journal du serveur est borné à part ([Journal du serveur](#server-log)).

| Champ | Défaut | Description |
|---|---|---|
| **Processing log (days)** | `0` | Lignes START / END / erreur par fichier du journal d'exécution (`F564237`). Vide ou `0` = conservation illimitée ; valeur conseillée `180`. |
| **Step timings (days)** | `0` | Lignes de chronométrage par étape écrites par `debugProfile` (`F564237`). Valeur conseillée `30`. |
| **Job runs (days)** | `0` | Lignes d'exécution des tâches planifiées (`F564237`). Valeur conseillée `90`. |
| **Validation errors of finished invoices (days)** | `0` | Erreurs (`F564236`) des factures en statut terminal (complétée, déposée, refusée…). Valeur conseillée `365`. |
| **Notifications (days)** | `90` | Notifications de la boîte de réception (`F564253`). Vide = 90 jours ; `0` = conservation illimitée. |

Avant de saisir une valeur, le bouton **Compter seulement** de la tâche Purge de rétention (ou `java -jar nomaubl.jar -purge <configFile> --dry-run`) indique ce que chaque table perdrait avec les valeurs enregistrées.

### Several servers \{#several-servers\}

| Champ | Description |
|---|---|
| **Run the jobs on one server only** | `N` *(défaut)* / `Y`. Pour des serveurs qui partagent cette base : les traitements planifiés et les lignes de commande de relève (`-fetch-import`, `-fetch-status`, `-fetch-received`, `-ereporting`, `-ereporting-status`, `-cdar-payments`, `-cdar-status`, `-watch-folders`, `-send-waiting`, `-fetch-all` — voir [Ligne de commande](../../management/command-line.md#cdar)) s'exécutent sur un seul d'entre eux ; les autres attendent, et l'un d'eux prend le relais en moins de deux minutes si ce serveur s'arrête, à partir du point atteint — les points d'avancement ne reculent jamais. La même ligne cron peut donc figurer sur chaque serveur. Avant de repasser à `N`, désactiver les traitements sur les autres serveurs. |

Avec `Y`, la page [Tâches planifiées](../../sync/scheduled-jobs/overview.md#several-servers) indique le serveur qui exécute les traitements, un lot peut toujours s'exécuter sur chaque serveur, et une ligne de commande accepte `--every-server` pour s'exécuter malgré tout — voir [Ligne de commande](../../management/command-line.md#every-server). L'administration du hub déplace les traitements vers un autre serveur, et sa synchronisation recopie alors le choix des traitements exécutés et leur fréquence — voir [Hub](../../installation/hub.md#one-server).

### BIP print queue \{#bip-print-queue\}

| Champ | Description |
|---|---|
| **Fenêtre BIP (jours)** | Limite l'analyse BIP dans le temps. À `0`, aucune limite : tous les jobs postérieurs au dernier numéro traité sont repris. À `N > 0`, seuls ceux modifiés au cours des N derniers jours le sont. Pratique à la première installation ou après une longue interruption : on évite ainsi de parcourir des années d'historique. L'analyse lancée à la main, le lot planifié et la commande `nomaubl -fetch-all` en tiennent compte. *(Spécifique BIP / JDE.)* |

Les **Marques BI Publisher** (*Tâches et entrées*) portent un repère **par hôte d'exécution JD Edwards** (`RJRPDEXHST`), une ligne par hôte : **Hôte**, **Dernier numéro de travail**, **Terminé le**. Le repère suit chaque hôte par **date de fin du travail**, et non par numéro — un numéro est attribué à la soumission, si bien qu'un travail long qui se termine après un travail plus court au numéro supérieur passerait sinon sous le repère et ne serait jamais récupéré. Le numéro ne sert que tant qu'aucune date de fin n'est renseignée ; le premier lot après une mise à jour la renseigne, et elle reste modifiable ou effaçable. Ajouter chaque hôte avec son numéro de départ, ou cliquer sur **Prendre les derniers travaux dans JD Edwards** : après confirmation, le dernier travail BI Publisher de chaque hôte JD Edwards est lu et enregistré comme son repère, les hôtes absents étant ajoutés. Les repères avancent ensuite après chaque travail, si bien qu'un lot interrompu reprend exactement où il s'était arrêté. **Seuls les hôtes listés sont relevés.** *(Spécifique BIP / JDE.)*

**États exécutés en sous-système.** Un état exécuté en sous-système garde le même numéro de job jusqu'à son redémarrage, et chaque déclenchement ajoute une entrée à la file d'impression sous ce numéro. Le lot planifié récupère chaque déclenchement, chacun formant son propre lot : le premier lot d'un numéro de job se nomme `report_version_job`, les suivants `report_version_job-entrée`, l'entrée étant le numéro de job de la définition d'état (`RJRPDJBNBR`). L'hôte doit pour cela être analysé par date de fin, ce qui est le cas dès que son premier lot planifié s'est exécuté. *(Spécifique BIP / JDE.)*

---

## Licence \{#license\}

### License

| Champ | Description |
|---|---|
| **License Key** | Clé de licence NomaUBL complète. **Sans clé valide, les menus *Navigation*, *Synchronisation* et *UBL* sont désactivés.** |

Sous le champ, une ligne indique ce que donne la clé **enregistrée** — *Saved key: client · offre · expires on … (n days left) · n users*, avec *no expiry* ou *unlimited users* quand la licence n'en fixe pas — ou *Restricted:* suivi du motif de refus de la clé (clé absente, format ou signature invalide, clé expirée).

| Sujet | Comportement |
|---|---|
| **Expiration** | À partir de 30 jours avant l'échéance, un bandeau le rappelle aux utilisateurs qui ont accès aux paramètres : *La licence expire le … (dans n jours). Renouvelez-la pour conserver l'application complète.* |
| **Nombre d'utilisateurs** | Une licence peut fixer un nombre maximal de comptes actifs. Une fois ce nombre atteint, la création d'un utilisateur, la réactivation d'un compte désactivé et la création automatique d'un compte à la première connexion SSO sont refusées ; les comptes déjà actifs continuent de fonctionner. La [liste des utilisateurs](../security/users.md) affiche les comptes actifs en regard de la limite. |
| **Rapport d'utilisation** | Une fois par jour, le serveur envoie à l'outil de gestion des licences, avec la clé de licence, le nombre de factures par mois, le nombre de comptes actifs, le nom de l'environnement et la version — aucun contenu de facture, aucun nom d'utilisateur. C'est la tâche *Rapport d'utilisation de la licence* de la page [Tâches planifiées](../../sync/scheduled-jobs/overview.md#usage-report). |

---

## Authentification \{#authentication\}

<a id="onglet-9--authentication"></a>

### Authentication

| Champ | Description |
|---|---|
| **Enable Authentication** | `Y` / `N` — active la connexion utilisateur par mot de passe. À `N`, NomaUBL s'exécute sans contrôle d'authentification préalable (typiquement en environnement de développement ou en installation interne derrière un VPN d'entreprise). |
| **Auth Mode** | `internal` / `oidc` / `both` — pilote l'écran de connexion. `internal` *(défaut)* conserve le formulaire local nom d'utilisateur + mot de passe. `oidc` bascule sur un bouton de connexion unique (SSO). `both` affiche le bouton SSO au-dessus du formulaire local, ce qui laisse une porte de secours pour un administrateur disposant d'un compte en base si le fournisseur d'identité est indisponible. La partie SSO se règle dans [Connexion unique (OIDC)](./oidc.md). |
| **Public address** | Adresse à laquelle les utilisateurs joignent cette instance (`https://nomaubl.example.com`) : les liens de réinitialisation de mot de passe et la [connexion depuis Claude](../../application/claude-mcp.md#connect) s'appuient dessus. Vide = l'adresse de la requête. À renseigner derrière un proxy inverse. Derrière le [hub](../../installation/hub.md), le laisser vide suffit : les liens reprennent le chemin de l'environnement ; une adresse saisie doit l'inclure (`https://serveur/prod`). |
| **Session Timeout (minutes)** | Durée de validité d'une session utilisateur authentifiée, exprimée en minutes. Valeur par défaut `480` (8 heures). |
| **Acting user secret** | Secret partagé avec une application autorisée à agir pour un utilisateur — un rôle doté du droit **Agir pour un utilisateur** ([Rôles](../security/roles.md#features)) ; les écrans en ont besoin pour que chaque appel soit fait au nom de l'utilisateur connecté ([Chaque appel au nom de l'utilisateur connecté](../../installation/application.md#acting-user)). Vide = désactivé. |

:::info[Réinitialisation de mot de passe en self-service]
Quand **Auth Mode = `internal`** (ou `both`), l'écran de connexion propose un lien *Mot de passe oublié ?*. L'utilisateur saisit son identifiant et son e-mail ; en cas de correspondance avec un compte actif doté d'un mot de passe local, un lien à usage unique valable 60 minutes est envoyé à l'e-mail enregistré. Un compte qui se connecte seulement par la connexion unique ne reçoit aucun lien, et l'écran répond de la même façon : rien ne révèle le type du compte. Le lien ouvre une page dédiée pour choisir un nouveau mot de passe.

Demande les réglages [E-mail](#email). Les jetons sont enregistrés dans `F564255` (voir [Tables de base de données](../../references/database-tables.md#f564255--tokens-de-réinitialisation-de-mot-de-passe)) et sont invalidés dès qu'ils ont été utilisés.
:::

---

## Navigation et listes \{#periods\}

**Navigation et listes** (*Vues et affichage*) porte la page de démarrage (`startPage`), la navigation (`navAutoCollapse`), les périodes par défaut (`defaultPeriod`, `defaultPeriod.<vue>`), les tailles par défaut des listes (`defaultPageSize`, `defaultMaxRows`) et le cache des tableaux de bord (`dashboardCacheMinutes`) — l'effet de chacun est décrit dans [Navigation et listes](../default-periods.md).

---

## Conseils & bonnes pratiques

- **Renseigner Environment et Theme colour.** Le placeholder `%ENV%` permet de propager une même configuration de `demo` à `PD` sans modifier chaque chemin, et une couleur propre à chaque environnement évite de travailler par erreur sur la production.
- **Borner le journal serveur avant la mise en production.** Les valeurs par défaut (100 Mo, 5 copies) conviennent à la plupart des serveurs ; ajouter `STATUS=WARN` aux niveaux quand la récupération des statuts est trop bavarde.
- **Activer la rétention une fois les volumes connus.** Partir des valeurs conseillées, lancer *Compter seulement*, puis activer la tâche de purge.
- **La licence conditionne l'exécution.** Si les menus *Navigation*, *Synchronisation* et *UBL* sont désactivés, vérifier d'abord la clé de licence.
- **Rediriger les e-mails de factures sur un environnement de test.** Renseigner *Redirect invoice emails to* avant de cocher *E-mail* sur un type de document de cet environnement.
- **Pointer l'assistant vers les pages françaises** pour des utilisateurs francophones : renseigner *llms-full.fr.txt URL*.
