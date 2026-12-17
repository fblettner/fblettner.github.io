---
title: Versions des fichiers
description: "Versions des fichiers de NomaUBL : parcourir l'arborescence d'un environnement, consulter, comparer et restaurer les versions antérieures, modifier les fichiers texte sur place, revoir la version framework laissée par une mise à jour, et exporter / importer des paquets de fichiers entre environnements."
keywords: [NomaUBL, versions des fichiers, historique des versions, restauration, comparaison, paquet, export, import, fichiers d'environnement, JD Edwards, SAP, NetSuite]
---

# Versions des fichiers

La page **Versions des fichiers** parcourt tous les fichiers dont NomaUBL garde les versions dans un environnement (XSL, RTF, XML, configuration, scripts…), présente l'**historique des versions** de chaque fichier et permet aux administrateurs de **comparer** deux versions, de **modifier les fichiers texte**, de **restaurer une version antérieure** ou de **réunir des fichiers en paquet** pour les transférer d'un environnement à un autre.

Accès : **Paramétrage → Administration → Versions des fichiers**. La page a deux modes, **Historique** et **Paquet**.

Le référentiel de fichiers est commun à tous les déploiements NomaUBL — la page s'applique que le système source soit JD Edwards, SAP, NetSuite ou tout autre ERP. Les artéfacts extraits depuis JDE coexistent avec les fichiers édités à la main ; leur origine est tracée dans l'historique (voir les [origines](#source-badges) ci-dessous).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 414" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="fvlf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="fvlf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="fvlf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="fvlf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="384" rx="14" fill="url(#fvlf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Versions des fichiers</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Chaque fichier de configuration et de modèle dont NomaUBL garde les versions : comparé, restauré, modifié, transféré.</text>
  <rect x="820" y="34" width="137" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="821" y="35" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="860.0" y="49.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Historique</text>
  <line x1="900" y1="39" x2="900" y2="53" stroke="#334155" strokeWidth="1"/>
  <text x="928.5" y="49.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Paquet</text>
  <rect x="240" y="84" width="200" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="92" width="184" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="106.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Trouver un fichier…</text>
  <text x="252" y="132" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ backup</text>
  <text x="428" y="132" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">185</text>
  <text x="252" y="156" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ config</text>
  <text x="428" y="156" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">24</text>
  <text x="252" y="180" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾ xsl</text>
  <text x="428" y="180" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">7</text>
  <rect x="246" y="191" width="188" height="20" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="268" y="204" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="428" y="204" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">41 KB</text>
  <text x="268" y="228" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">credit_notes.xsl</text>
  <text x="428" y="228" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">38 KB</text>
  <text x="268" y="252" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ubl-defaults.xsl  •</text>
  <text x="428" y="252" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">52 KB</text>
  <text x="252" y="276" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ template</text>
  <text x="428" y="276" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <text x="252" y="300" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▸ validation</text>
  <text x="428" y="300" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">53</text>
  <rect x="452" y="84" width="508" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="104" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">xsl/invoices.xsl</text>
  <text x="466" y="118" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">6 version(s) · dernière modification il y a 2 h par JSMITH</text>
  <rect x="466" y="128" width="173" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="552.5" y="142.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier le fichier en service</text>
  <rect x="645" y="128" width="163" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="726.5" y="142.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyer une nouvelle version</text>
  <rect x="814" y="128" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="852.5" y="142.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger</text>
  <rect x="466" y="162" width="480" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">⇄</text>
  <text x="502" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="576" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="654" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ORIGINE</text>
  <text x="730" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAR</text>
  <text x="794" y="178.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMMENTAIRE</text>
  <rect x="466" y="192" width="480" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="502" y="197.0" width="65" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="534.5" y="208.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">en service</text>
  <text x="576" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">17/12 09:12</text>
  <text x="654" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">UI</text>
  <text x="730" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Code d'exonération TVA</text>
  <rect x="466" y="222" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="502" y="227.0" width="60" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="532.0" y="238.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">framework</text>
  <text x="576" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">16/12 18:00</text>
  <text x="654" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">mise à jour</text>
  <text x="730" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="794" y="238.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">à revoir et fusionner</text>
  <rect x="466" y="252" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">☑</text>
  <rect x="502" y="257.0" width="27" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="515.5" y="268.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">v5</text>
  <text x="576" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">15/12 14:30</text>
  <text x="654" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">API</text>
  <text x="730" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="268.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Identifiants vendeur</text>
  <rect x="466" y="282" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="502" y="287.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="515.5" y="298.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">v4</text>
  <text x="576" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">10/12 11:02</text>
  <text x="654" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">promotion</text>
  <text x="730" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="298.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">depuis la recette</text>
  <rect x="466" y="312" width="480" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="476" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="502" y="317.0" width="27" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="515.5" y="328.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">v3</text>
  <text x="576" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">02/12 16:45</text>
  <text x="654" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">UI</text>
  <text x="730" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="794" y="328.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Remises de ligne</text>
  <rect x="466" y="350" width="142" height="22" rx="5" fill="url(#fvlf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="537.0" y="364.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comparer v5 ⇄ en service</text>
  <rect x="614" y="350" width="137" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="682.5" y="364.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Restaurer cette version</text>
  <rect x="20" y="92" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Arborescence</text>
  <text x="30" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">retrouvée par quelques lettres</text>
  <line x1="200" y1="109.0" x2="248" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvlf-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Version framework en attente</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un point sur le fichier</text>
  <line x1="200" y1="217.0" x2="350" y2="248" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvlf-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Historique ou Paquet</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">exporter / importer un ZIP</text>
  <line x1="1000" y1="51.0" x2="960" y2="46" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvlf-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier, envoyer, télécharger</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le fichier en service, en version</text>
  <line x1="1000" y1="137.0" x2="940" y2="139" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvlf-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En service et framework</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">puis chaque version, son origine</text>
  <line x1="1000" y1="213.0" x2="946" y2="215" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvlf-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux cochées, comparées</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou une restaurée</text>
  <line x1="1000" y1="337.0" x2="946" y2="361" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#fvlf-arrow)"/>
</svg>

---

## Disposition

| Zone | Contenu |
|---|---|
| **À gauche — l'arborescence** | Chaque fichier versionné de l'environnement, sous forme d'arbre : *Trouver un fichier…* le filtre, chaque dossier est replié au départ et indique son nombre de fichiers, chaque fichier sa taille. Un point signale un fichier dont la version framework attend d'être revue. |
| **À droite — le fichier choisi** | Son chemin, son nombre de versions et sa dernière modification, ses actions, puis son historique. En mode **Paquet**, les fichiers cochés et les actions d'export et d'import. |

---

## L'arborescence

| Élément | Description |
|---|---|
| **Trouver un fichier…** | Filtre instantané sur le chemin du fichier. |
| **Dossiers** | Un par répertoire, replié au départ ; le nombre à droite est le nombre de fichiers qu'il contient. |
| **Fichiers** | Le nom court et la taille. Un clic le choisit ; le fichier choisi est encadré. Un point : *une nouvelle version du framework attend d'être revue*. |
| **Tout sélectionner (n)** *(mode Paquet uniquement)* | Coche tous les fichiers du filtre courant. |

En mode **Paquet**, chaque fichier et chaque dossier porte une case à cocher ; cocher un dossier coche tous les fichiers qu'il contient.

---

## Mode Historique (par défaut)

Choisir un fichier dans l'arborescence ouvre son **historique des versions** à côté : son chemin, *n version(s) · dernière modification … par …*, et trois actions :

| Action | Effet |
|---|---|
| **Modifier le fichier en service** | Ouvre un fichier texte dans l'éditeur de code — voir [Mode édition](#mode-édition-fichiers-texte). |
| **Envoyer une nouvelle version** | Écrit un fichier du poste comme nouveau fichier en service, après confirmation : *le fichier actuel est gardé comme version*. |
| **Télécharger** | Télécharge le fichier en service. |

### Tableau d'historique des versions

| Colonne | Description |
|---|---|
| **⇄** | Coche une ligne pour la comparer — voir [Mode Comparer](#mode-comparer). |
| **Version** | **en service** pour le fichier qu'exécute NomaUBL, **framework** pour la nouvelle version du framework laissée par une mise à jour (à revoir et fusionner), `v1`, `v2`… pour les versions gardées. |
| **Quand** | Date de création de la version. |
| **Origine** | La façon dont la version a été produite — voir les [origines](#source-badges) ci-dessous. |
| **Par** | L'auteur de la version : l'utilisateur connecté pour une modification faite depuis l'application, `system` pour une modification faite par une tâche, la ligne de commande ou une mise à jour. |
| **Commentaire** | Le commentaire enregistré avec la version ; une modification faite depuis la page nomme l'utilisateur. |
| **Taille** | Taille stockée de la version. |

### Origines \{#source-badges\}

| Origine | Signification |
|---|---|
| `upload` | Envoyée comme nouvelle version, ou enregistrée depuis l'éditeur. |
| `restore` | Le fichier en service gardé lors de la restauration d'une version plus ancienne. |
| `upstream` | La version livrée d'un fichier conservé par une mise à jour du framework — présentée comme la ligne **framework**, à comparer à un fichier en service personnalisé (voir [Comparer un fichier personnalisé à sa version framework](#upstream) plus bas). |
| `jde_bip` | Extraite de JD Edwards BIP — source propre à JDE. |
| `promotion` | Gardée par une [promotion](./promotion.md) avant l'écrasement du fichier ; le commentaire est celui saisi avec la promotion. |
| *(autre)* | Toute autre origine reconnue par NomaUBL. |

### Actions par ligne

Une ligne de l'historique propose **Comparer avec v…** (la ligne juste en dessous), **Restaurer cette version** et **Télécharger** (une version gardée se nomme `<fichier>.v<n>`). **Restaurer cette version** demande confirmation — *Remettre vN en service ? Le fichier actuel est gardé comme version.* — puis indique *vN restaurée : c'est de nouveau le fichier en service.*

---

## Mode édition (fichiers texte)

**Modifier le fichier en service** ouvre un fichier texte dans l'éditeur de code (*Modification du fichier en service*), avec la coloration syntaxique de son extension.

| Aspect | Comportement |
|---|---|
| **Extensions texte reconnues** | `xml`, `xsl`, `xslt`, `json`, `txt`, `cfg`, `csv`, `html`, `htm`, `css`, `js`, `properties`, `md`, `log`. |
| **Enregistrer comme nouvelle version** | Écrit le texte comme nouveau fichier en service ; le fichier précédent est gardé comme version (*Enregistré comme version n.*). |
| **Annuler** | Ferme l'éditeur sans enregistrer. |
| **Un autre fichier** | Choisir un autre fichier dans l'arborescence avec des modifications non enregistrées demande confirmation — *Les modifications de … ne sont pas enregistrées. Ouvrir l'autre fichier et les perdre ?* |

---

## Mode Comparer \{#mode-comparer\}

Pour n'importe quel fichier **texte** (XSL, XML, JSON, SQL, properties, MD, CSS, JS, HTML, TXT, CSV, CFG, LOG…), deux versions peuvent s'ouvrir côte à côte — la même vue de différences que VS Code, utile pour revoir l'évolution d'un modèle ou d'un fichier de configuration au fil du temps. Le fichier courant figure aussi dans le sélecteur, donc une version historique peut être confrontée à l'état actuel.

### Ouvrir la comparaison

Deux façons d'entrer dans la comparaison :

- **En un clic — comparer à la précédente.** **⇄** sur une ligne la compare avec celle du dessous — le cas courant pour voir ce qu'a apporté une version.
- **Comparer deux versions.** Cocher deux lignes dans la colonne **⇄** (*Cochez deux lignes dans la colonne ⇄ pour les comparer (n/2)*), puis **Comparer vA ⇄ vB**. **Décocher** efface la paire.

### La vue côte à côte

<div style={{border: '1px solid rgba(255,255,255,0.1)', borderRadius: '10px', overflow: 'hidden', margin: '20px 0', background: 'rgba(255,255,255,0.02)', fontSize: '12px'}}>
  <div style={{display: 'flex', alignItems: 'center', justifyContent: 'space-between', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.08)', background: 'rgba(255,255,255,0.02)'}}>
    <div style={{fontWeight: 700, fontSize: '13px'}}>invoices/invoices.xsl — v3 ↔ v4</div>
    <div style={{display: 'flex', gap: '12px', alignItems: 'center', fontSize: '12px'}}>
      <span style={{padding: '3px 9px', borderRadius: '999px', background: 'rgba(255,159,10,0.10)', border: '1px solid rgba(255,159,10,0.40)', color: '#fb923c', fontWeight: 600}}>3 modifications</span>
      <span style={{opacity: 0.6}}>✕ Fermer</span>
    </div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '1fr 1fr', borderBottom: '1px solid rgba(255,255,255,0.08)'}}>
    <div style={{padding: '8px 14px', fontWeight: 600, fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.06em', opacity: 0.7, borderRight: '1px solid rgba(255,255,255,0.08)', background: 'rgba(255,255,255,0.03)'}}>v3 — 12/04/2026</div>
    <div style={{padding: '8px 14px', fontWeight: 600, fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.06em', opacity: 0.7, background: 'rgba(255,255,255,0.03)'}}>v4 — 02/05/2026 <span style={{marginLeft: 8, opacity: 0.55, fontStyle: 'italic', textTransform: 'none', letterSpacing: 0}}>live</span></div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '1fr 1fr', fontFamily: 'ui-monospace, monospace', fontSize: '11px', lineHeight: '1.7'}}>
    <div style={{padding: '10px 14px', borderRight: '1px solid rgba(255,255,255,0.08)'}}>
      <div><span style={{opacity: 0.4, marginRight: 10}}>17</span>&lt;xsl:variable name="<span style={{color: '#60a5fa'}}>currency</span>"&gt;</div>
      <div style={{background: 'rgba(255,69,58,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>18</span>  <span style={{color: '#f87171'}}>EUR</span></div>
      <div><span style={{opacity: 0.4, marginRight: 10}}>19</span>&lt;/xsl:variable&gt;</div>
      <div style={{opacity: 0.5}}>…</div>
      <div style={{background: 'rgba(255,69,58,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>42</span>&lt;xsl:value-of select="<span style={{color: '#f87171'}}>$amount</span>"/&gt;</div>
    </div>
    <div style={{padding: '10px 14px'}}>
      <div><span style={{opacity: 0.4, marginRight: 10}}>17</span>&lt;xsl:variable name="<span style={{color: '#60a5fa'}}>currency</span>"&gt;</div>
      <div style={{background: 'rgba(50,215,75,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>18</span>  <span style={{color: '#4ade80'}}>$header/cbc:DocumentCurrencyCode</span></div>
      <div><span style={{opacity: 0.4, marginRight: 10}}>19</span>&lt;/xsl:variable&gt;</div>
      <div style={{opacity: 0.5}}>…</div>
      <div style={{background: 'rgba(50,215,75,0.10)'}}><span style={{opacity: 0.4, marginRight: 10}}>42</span>&lt;xsl:value-of select="<span style={{color: '#4ade80'}}>format-number($amount, '0.00')</span>"/&gt;</div>
    </div>
  </div>
</div>

| Aspect | Comportement |
|---|---|
| **Disposition** | Version la plus ancienne à gauche, la plus récente à droite. L'en-tête rappelle les deux versions comparées (*les deux sont identiques* quand rien ne diffère). |
| **Mise en évidence** | Chaque ligne colorée selon le changement — vert pour les ajouts, rouge pour les suppressions, les deux teintes pour les modifications. Les zones inchangées sont repliables. |
| **Coloration syntaxique** | Comme dans le [Mode édition](#mode-édition-fichiers-texte), d'après l'extension du fichier. |
| **Défilement** | Synchronisé entre les deux volets — faire défiler un côté entraîne l'autre dans le même mouvement. |
| **Fermer** | **Retour aux versions** revient à l'historique. |

Les fichiers binaires (PDF, ZIP, images…) ne se comparent pas — la comparaison est réservée aux extensions texte listées dans le [Mode édition](#mode-édition-fichiers-texte).

### Comparer un fichier personnalisé à sa version framework \{#upstream\}

Quand une montée de version du framework **conserve** un fichier personnalisé (par exemple un `ubl-defaults.xsl` dérivé, modifié à la main), elle enregistre à côté la version éditeur fraîchement livrée sous `<name>.upstream`. Elle apparaît dans l'historique comme la ligne **framework** — *la nouvelle version du framework, à revoir et fusionner* —, et un point signale le fichier dans l'arborescence.

Le mode d'emploi :

1. Ouvrir l'historique de versions du fichier personnalisé.
2. Cocher la ligne **en service** et la ligne **framework** dans la colonne **⇄**.
3. Les **Comparer**.
4. Lire précisément ce que la nouvelle version du framework a changé, puis reporter ces changements à la main dans le fichier personnalisé.

La ligne **framework** est rafraîchie à chaque mise à jour qui continue de conserver le fichier — `<name>.upstream` reflète donc toujours la référence éditeur actuelle, pas celle d'une version passée. Quand la montée de version finit par ne plus conserver le fichier (parce que les modifications locales ont été reprises dans la version livrée, ou parce que le fichier a été remis à la valeur livrée), la ligne **framework** cesse d'être rafraîchie.

---

## Mode Paquet \{#mode-package\}

**Paquet** fait passer la page des actions par fichier à une **sélection de plusieurs fichiers** pour les transferts entre environnements (*Cochez des fichiers dans l'arborescence pour les exporter en ZIP, ou importez un paquet ZIP*).

| Action | Description |
|---|---|
| **Exporter** | Télécharge tous les fichiers cochés en un paquet ZIP. Le bandeau indique le nombre de fichiers sélectionnés et leur taille totale. |
| **Importer un ZIP…** | Écrit les fichiers d'un paquet exporté par un autre environnement, après confirmation : chaque fichier est gardé comme version avant d'être remplacé. La page indique le nombre de fichiers importés. |

Aides à la sélection : une case à cocher par fichier, une case à cocher par dossier (tous les fichiers qu'il contient), et **Tout sélectionner (n)** pour tous les fichiers du filtre courant. Revenir à **Historique** efface la sélection.

---

## Messages de statut

La page confirme chaque action par une ligne au-dessus de l'historique : *Enregistré comme version n.*, *vN restaurée : c'est de nouveau le fichier en service.*, *n fichier(s) importé(s).*, ou le message d'erreur de NomaUBL en cas d'échec.

---

## Accès

- Le rôle prédéfini *Administrateur de la facturation électronique* donne la page ; *Lecteur – toutes applications* l'ouvre, télécharge et compare des versions et exporte un paquet, sans rien modifier.
- NomaUBL applique aussi ses propres droits : la page suit la page **Versions fichiers** des [rôles](../configuration/security/roles.md) ; envoyer une nouvelle version (ou enregistrer depuis l'éditeur), restaurer une version et importer un paquet demandent cette page ou la fonctionnalité *Accès aux paramètres* ; le serveur le contrôle (voir [Droits contrôlés par le serveur](../configuration/security/roles.md#server-checks)).

L'envoi, la restauration et l'import de paquet ne portent que sur les fichiers des dossiers `config`, `template`, `ubl` et `xslt` de l'environnement. Les fichiers cachés, comme la clé maître, ne sont jamais exportés ; à l'import, une entrée de paquet hors de ces dossiers, ou cachée, est ignorée.

---

## Conseils & bonnes pratiques

- **Utiliser l'éditeur pour les ajustements ponctuels**, l'envoi d'une nouvelle version pour les remplacements en masse. Chacun enregistre une nouvelle version avec son commentaire, facile à repérer dans l'historique.
- **Restaurer n'est pas destructif.** L'opération garde le fichier en service comme version avant de restaurer l'ancienne, ce qui permet de revenir en arrière en cas d'erreur de manipulation.
- **Le mode Paquet est la méthode recommandée pour propager des modèles XSL / RTF de dev → recette → production.** Éviter les copies manuelles entre environnements — le packaging préserve les métadonnées de version.
- **Exclure les fichiers d'origine `jde_bip` d'un paquet**, sauf si l'environnement cible pointe sur le même JDE — ce sont en général des sorties spécifiques à un environnement, non transférables.
- **Surveiller le compteur de fichiers par dossier** en cas de travail sur de grandes arborescences XSL — c'est le moyen le plus rapide de repérer un paquet incomplet.
- **Revoir la ligne framework après une mise à jour.** Un point dans l'arborescence signale un fichier personnalisé dont la version livrée a changé : comparer les deux et fusionner.
- **Télécharger une version historique avant de la restaurer** pour garder une copie locale du fichier courant et de la version restaurée hors de NomaUBL.
