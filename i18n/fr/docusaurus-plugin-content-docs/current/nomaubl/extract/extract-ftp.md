---
title: Serveur JDE
description: "NomaUBL Extraction → Serveur JDE : parcourir le dossier de la connexion SFTP de NomaUBL et copier un fichier — la sortie d'un UBE JD Edwards, ou tout fichier déposé à cet endroit — dans l'un des dossiers d'entrée de NomaUBL."
keywords: [NomaUBL, SFTP, FTP, extraction, serveur JDE, transfert de fichiers JD Edwards, UBE, téléchargement, navigation, dossier d'entrée, JD Edwards, SAP, NetSuite, ERP sur mesure]
---

# Serveur JDE

La page **Serveur JDE** — *la sortie d'un UBE téléchargée en SFTP* — parcourt le dossier de la connexion SFTP de NomaUBL et copie le fichier choisi dans l'un des dossiers d'entrée de NomaUBL, où le traitement peut le prendre. La connexion est le paramètre **Transfert de fichiers JD Edwards** de NomaUBL (*Accès SFTP aux dossiers de sortie de JD Edwards*), sous **Paramètres → Connecteurs FTP** (voir [Connecteurs FTP](../configuration/ftp-connectors.md)) ; cette page se limite à la navigation et au téléchargement.

Accès : **Traitement → Extraction → Serveur JDE**. Rien n'est traité ici : pour télécharger la sortie d'un UBE à partir de son rapport, de sa version et de son job, puis la traiter en une seule opération, utiliser [Extraire et traiter](../processing/extract-and-process.md).

:::info[Spécifique à JDE]
La connexion et la page portent le nom de JD Edwards, dont les UBE écrivent leurs sorties dans un dossier du serveur JD Edwards. La navigation et le téléchargement sont toutefois du SFTP standard : tout fichier du dossier de la connexion peut être copié — un export que SAP, NetSuite ou un ERP sur mesure dépose sur un serveur SFTP se récupère de la même façon.
:::

---

## Vue d'ensemble

<svg viewBox="0 0 1200 412" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="exf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="exf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="exf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="exf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#exf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Serveur JDE</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">La sortie d'un UBE téléchargée en SFTP</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="98" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">Serveur JDE : /R42565</text>
  <rect x="240" y="110" width="720" height="128" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="132" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">↑ Remonter</text>
  <line x1="244" y1="144" x2="956" y2="144" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="162" fill="#4a9eff" fontSize="9.5" fontFamily="ui-monospace, monospace">▸ archive</text>
  <rect x="244" y="174" width="712" height="28" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="256" y="192" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">R42565_XJDE0001_FR_123456.xml</text>
  <text x="944" y="192" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">18 Ko</text>
  <line x1="244" y1="204" x2="956" y2="204" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="222" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">R42565_XJDE0001_FR_123457.xml</text>
  <text x="944" y="222" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">19 Ko</text>
  <text x="240" y="262" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOSSIER SUR LE SERVEUR DE NOMAUBL</text>
  <rect x="240" y="270" width="630" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="284.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/prod/input</text>
  <rect x="878" y="270" width="82" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="284.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Parcourir</text>
  <rect x="240" y="306" width="320" height="26" rx="5" fill="url(#exf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="400.0" y="322.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger R42565_XJDE0001_FR_123456.xml</text>
  <rect x="240" y="346" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="363" fill="#4ade80" fontSize="9.5" fontFamily="ui-monospace, monospace">Downloaded: /opt/nomaubl/prod/input/R42565_XJDE0001_FR_123456.xml</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Emplacement</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans le dossier de la connexion</text>
  <line x1="200" y1="99.0" x2="240" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Remonter</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jamais au-dessus de ce dossier</text>
  <line x1="200" y1="145.0" x2="256" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un clic choisit le fichier</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sur un dossier, l'ouvre</text>
  <line x1="200" y1="213.0" x2="256" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="20" y="276" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="291" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un dossier de NomaUBL</text>
  <text x="30" y="304" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un dossier d'entrée ; Parcourir</text>
  <line x1="200" y1="293.0" x2="240" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Télécharger</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmé : Copier … dans … ?</text>
  <line x1="1000" y1="317.0" x2="560" y2="319" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
  <rect x="1000" y="346" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="361" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le fichier garde son nom</text>
  <text x="1010" y="374" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">réponse de NomaUBL</text>
  <line x1="1000" y1="363.0" x2="960" y2="359" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#exf-arrow)"/>
</svg>

---

## Connexion non paramétrée

Quand l'adresse du serveur ou le compte manque à la connexion SFTP, la page l'indique — *La connexion SFTP au serveur JD Edwards n'est pas encore paramétrée. Il lui faut : l'adresse du serveur, le compte.* — et propose **La paramétrer**, qui ouvre les paramètres de NomaUBL sur **Transfert de fichiers JD Edwards**. Rien d'autre n'est affiché d'ici là.

---

## Navigation sur le serveur JD Edwards

La ligne au-dessus de la liste indique l'emplacement courant — *Serveur JDE : /…*, ou *Serveur JDE : le dossier du connecteur* au départ.

| Élément | Description |
|---|---|
| **↑ Remonter** | Revient au niveau supérieur. Affiché dans un sous-dossier seulement : la navigation part du dossier désigné par la connexion et ne remonte jamais au-dessus. |
| Dossier | Un clic l'ouvre. Les dossiers viennent en premier, puis les fichiers, chacun par ordre alphabétique. |
| Fichier | Un clic le choisit (mis en évidence) ; sa taille est affichée en Ko. |

Seul le dossier désigné par la connexion SFTP est lu, avec ce qu'il contient ; une connexion qui ne désigne aucun dossier n'affiche que sa propre liste. Voir [Les fichiers des serveurs de NomaUBL](../processing/document.md#server-files).

---

## Téléchargement

| Champ | Description |
|---|---|
| **Dossier sur le serveur de NomaUBL** | Dossier où le fichier est copié. Il s'ouvre sur le dossier d'entrée de NomaUBL ; **Parcourir** ouvre *Le serveur de NomaUBL* pour en choisir un autre. Le dossier doit être l'un des dossiers d'entrée de NomaUBL — le dossier général ou celui d'un document. |
| **Télécharger** *fichier* | Proposé une fois un fichier choisi et le dossier renseigné. Le bouton demande d'abord confirmation — *Copier … dans … ?* —, puis attend la réponse de NomaUBL. |

Le fichier garde son nom distant. La réponse de NomaUBL s'affiche sous le formulaire — *Downloaded: …* avec le chemin écrit, ou l'erreur. Chaque téléchargement est journalisé avec l'utilisateur qui l'a lancé.

---

## Accès

Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent accès aux pages d'extraction.

---

## Conseils & bonnes pratiques

- **Faire pointer la connexion sur le dossier où arrivent les sorties.** La navigation ne remonte jamais au-dessus : un dossier proche des sorties des UBE garde une liste courte.
- **La page copie un fichier à la fois.** Pour que les nouveaux fichiers soient pris sans intervention, utiliser les [dossiers surveillés](../management/watched-folders.md) ou les [tâches planifiées](../sync/scheduled-jobs/overview.md).
- **Un fichier existant de même nom est écrasé.** Le renommer ensuite sur le serveur de NomaUBL si deux versions doivent être conservées.
- **Télécharger dans le dossier d'entrée du document qui traitera le fichier**, pour que **Traitement → Traiter** le trouve dans son propre dossier.
