---
title: Exporter en orchestration
description: "Nomajde écrit un point d'accès JD Edwards du connecteur AIS — un formulaire rempli, des lignes de grille ajoutées, un bouton actionné, ou un enregistrement ajouté par sa liste — en orchestration de l'Orchestrator Studio : la demande de service et l'orchestration qui la lance, une entrée par variable, la grille en tableau ; téléchargée en deux fichiers XML ou un zip, importée dans JD Edwards depuis Liberty (expérimental), ou créée par l'assistant IA depuis une carte qui ajoute aussi le point d'accès qui la lance."
keywords: [Nomajde, JD Edwards, JDE E1, Orchestrator Studio, orchestration, demande de service, AIS, export, Exporter…, import, AddSalesOrder, P4210, W4210A, assistant IA, expérimental]
---

# Exporter en orchestration

Un point d'accès du connecteur AIS qui **saisit quelque chose** dans JD Edwards — un formulaire rempli, des lignes de grille ajoutées, un bouton actionné, ou un enregistrement ajouté par sa liste — peut s'écrire en **orchestration JD Edwards** : les deux fichiers qu'importe l'Orchestrator Studio, la **demande de service** et l'**orchestration** qui la lance. JD Edwards exécute alors la même saisie comme sa propre orchestration, et Liberty l'appelle comme n'importe quelle autre.

Les fichiers suivent le format d'export du Studio lui-même (tools 9.2.26.2) et ont été testés sur celui-ci : une orchestration générée, importée puis lancée, a créé une commande client de deux lignes en un seul appel.

Accès : **Liberty Next → Données → Connecteurs**, connecteur `ais_connection`, onglet **Points d'accès**, le point d'accès, **Exporter…** — ou demander à l'[assistant IA](#assistant).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 462" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="njex-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="njex-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="njex-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="njex-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="408" rx="14" fill="url(#njex-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Exporter form_P4210_W4210A_add_row</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The endpoint as a service request and the orchestration that runs it, an input per variable.</text>
  <rect x="240" y="78" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="95" fill="#4ade80" fontSize="9" fontFamily="system-ui, sans-serif">Import ServiceRequests/SREQ_AddSalesOrder.xml first, then Orchestrations/ORCH_AddSalesOrder.xml.</text>
  <text x="240" y="126" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FICHIERS</text>
  <rect x="240" y="134" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="152" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ServiceRequests/SREQ_AddSalesOrder.xml</text>
  <rect x="867" y="137" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="908.5" y="151.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger</text>
  <rect x="240" y="166" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">Orchestrations/ORCH_AddSalesOrder.xml</text>
  <rect x="867" y="169" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="908.5" y="183.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger</text>
  <text x="240" y="212" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IMPORT INTO THE ORCHESTRATOR STUDIO · EXPÉRIMENTAL</text>
  <text x="240" y="228" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Through the Studio's own import — a service Oracle does not document. Checked first.</text>
  <rect x="240" y="238" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="256" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">SREQ_AddSalesOrder</text>
  <rect x="480" y="243" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="506.5" y="255.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nouveau</text>
  <rect x="240" y="270" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ORCH_AddSalesOrder</text>
  <rect x="480" y="275" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="506.5" y="287.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nouveau</text>
  <rect x="240" y="306" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="252" y="323" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">Ready: imported as JDE_AIS, who will own them.</text>
  <rect x="240" y="342" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="273.0" y="356.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Vérifier</text>
  <rect x="314" y="342" width="218" height="22" rx="5" fill="url(#njex-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="423.0" y="356.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Import into the Orchestrator Studio</text>
  <line x1="220" y1="382" x2="980" y2="382" stroke="#1f2937" strokeWidth="1"/>
  <rect x="849" y="394" width="111" height="22" rx="5" fill="url(#njex-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="904.5" y="408.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout télécharger</text>
  <rect x="786" y="394" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="813.5" y="408.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Fermer</text>
  <rect x="723" y="394" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="750.5" y="408.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retour</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ordre d'import</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la demande de service d'abord</text>
  <line x1="200" y1="93.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux fichiers</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou un zip, au choix</text>
  <line x1="200" y1="157.0" x2="240" y2="148" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifié d'abord</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien n'est créé</text>
  <line x1="200" y1="307.0" x2="240" y2="270" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="20" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier</text>
  <text x="30" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lecture de chaque fichier</text>
  <line x1="200" y1="417.0" x2="240" y2="353" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Télécharger</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un fichier, ou tous</text>
  <line x1="1000" y1="157.0" x2="950" y2="148" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Expérimental</text>
  <text x="1010" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'import, un switch</text>
  <line x1="1000" y1="227.0" x2="960" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État par objet</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nouveau · existe déjà · refusé</text>
  <line x1="1000" y1="297.0" x2="520" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="358" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="373" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Import</text>
  <text x="1010" y="386" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec le compte du connecteur</text>
  <line x1="1000" y1="375.0" x2="532" y2="353" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
</svg>

---

## Ce qui est écrit \{#what\}

| Partie | Contenu |
|---|---|
| **La demande de service** `SREQ_<nom>` | Les formulaires qu'utilise le point d'accès, dans l'ordre où un utilisateur les parcourt. Un formulaire de modification s'ouvre **par la liste qui l'ouvre**, comme pour un utilisateur (P4210 : W4210E, **Add**, puis W4210A) : ouvert seul, un formulaire JD Edwards peut manquer de ce que sa liste lui transmet — des dates, des valeurs par défaut. |
| **L'orchestration** `ORCH_<nom>` | Lance la demande de service : **une entrée par variable** du point d'accès, nommée en mots d'après son libellé (`Branch_Plant`) et transmise par son nom à la demande de service ; la grille sous forme de **tableau** parcouru par l'étape, si bien qu'un appel ajoute plusieurs lignes ; une entrée `<APP>_Version` par application — la version qu'utilisent les formulaires, celle du point d'accès à défaut. Une entrée date est typée comme une date. |

Ce qu'aucun export du Studio n'a encore montré est refusé, avec le motif : des filtres de grille, une ligne sélectionnée, des valeurs transmises par un formulaire appelant, ce que renvoie un formulaire, un enregistrement modifié ou supprimé. Un point d'accès qui ne fait que lire ne devient pas une orchestration.

---

## Exporter… \{#export\}

**Exporter…**, à côté d'un point d'accès dans l'éditeur du connecteur, écrit le point d'accès **tel qu'il est modifié**. D'abord les options :

| Option | Par défaut | Signification |
|---|---|---|
| **Name** | le nom du point d'accès | L'orchestration s'appelle `ORCH_<nom>`, sa demande de service `SREQ_<nom>`. |
| **Opened through** | la liste et son bouton **Add**, quand le formulaire du point d'accès est un formulaire de modification | La liste qui ouvre le formulaire, ou *On its own (the form opened directly)*. |
| **Object names end with** | le suffixe trouvé sur le serveur | La fin des noms d'objet des orchestrations du client (`ORC_2612040001CUST` : `CUST`). |
| **System code** | `55` | Un code système client, de 55 à 59. |
| **Written as** | *Two XML files* | *Two XML files (import the service request first)*, ou *One zip (for a Studio whose Import takes zips)*. |

**Écrire les fichiers** les présente, chacun avec **Télécharger**, et **Tout télécharger**. Dans l'Orchestrator Studio, **importer la demande de service d'abord**, puis l'orchestration. L'import du Studio refuse un zip venu d'un Mac (il attend le type qu'un zip a sous Windows) : importer les deux fichiers XML, depuis Windows, ou depuis Liberty.

---

## Importer depuis Liberty \{#import\}

:::warning[Expérimental]
L'import passe par la page d'import du Studio lui-même — un service qu'Oracle ne documente pas, et qu'une version des tools peut changer (relevé sur le Studio, tools 9.2.26.2).
:::

Quand le switch de l'export **Importer aussi dans l'autre outil (expérimental)** est activé — dans l'éditeur du connecteur, avec les exports —, les fichiers écrits sont suivis de **Import into the Orchestrator Studio** :

1. **Vérifier** indique comment le Studio lit chaque objet — *nouveau*, *existe déjà*, *refusé* — sans rien créer : *Ready: imported as …, who will own them*.
2. **Import into the Orchestrator Studio**, une fois chaque objet nouveau, importe la demande de service puis l'orchestration, avec le **compte du connecteur AIS**, qui en devient propriétaire.

Depuis **Exporter…**, un objet qui existe déjà n'est jamais remplacé : changer le nom et vérifier de nouveau.

---

## Avec l'assistant IA \{#assistant\}

L'assistant suit la procédure **Transformer un point d'accès en orchestration**. Il retrouve le point d'accès, propose un **nom métier court** — `AddSalesOrder`, jamais le nom technique du point d'accès — et attend la réponse. Son outil propose ensuite une carte qui indique ce qui sera créé dans JD Edwards : la demande de service et l'orchestration, leurs entrées, le compte qui en sera propriétaire, et le point d'accès `orch_<nom>` ajouté au connecteur pour la lancer. Rien n'est créé avant l'application de la carte.

Appliquée, la carte importe les deux objets, puis ajoute le point d'accès `orch_<nom>`, écrit d'après ce que l'export a produit — une variable par entrée, une entrée date typée comme une date. Si le point d'accès ne peut pas être ajouté, *Create from… → An orchestration* le construit à la main.

**Exportée de nouveau sous le même nom, l'orchestration est remplacée** — c'est ainsi qu'une modification du point d'accès arrive dans JD Edwards. La carte indique alors que l'orchestration et la demande de service seront remplacées dans JD Edwards, ce qui s'y trouve étant écrasé, et comment changent les entrées (ajoutées, retirées, renommées) ; appliquée, les deux objets sont importés de nouveau par-dessus les existants — leurs noms d'objet conservés — et le point d'accès `orch_<nom>` est remplacé, ce qui était réglé sur ses variables (aide, valeur par défaut, liste de choix) étant conservé. Seule une orchestration écrite par cet outil est remplacée : lue dans les tables de JD Edwards, elle doit lancer une seule étape, la demande de service `SREQ_<nom>` ; une autre de ce nom — ou des tables illisibles — est refusée, avec le motif. Le remplacement n'a pas encore été observé en conditions réelles.

Sur demande des **seuls fichiers**, l'assistant propose une carte qui télécharge les deux fichiers XML : rien n'est créé dans JD Edwards.

---

## Accès \{#access\}

**Exporter…** revient à qui modifie les connecteurs : un développeur (`liberty:develop`) ou un superutilisateur. L'outil de l'assistant est proposé à un développeur qui détient aussi `ai:write`, quand les **Outils d'écriture** de l'assistant sont activés — voir [L'outil d'une application qui modifie quelque chose](../../framework/ai-assistant.md#app-tool-writes). L'import s'exécute avec le compte du connecteur AIS : ses droits JD Edwards décident de ce que le Studio accepte.

---

## Conseils & bonnes pratiques \{#tips\}

- **Nommer l'orchestration d'après ce qu'elle fait** — `AddSalesOrder`, `AddAddressBookEntry` : c'est le nom que les utilisateurs de JD Edwards verront dans le Studio.
- **Construire le point d'accès d'abord, puis l'exporter** : l'essayer dans l'onglet **Test** — ce qu'il saisit là est ce que l'orchestration saisira.
- **Modifier le point d'accès, puis l'exporter de nouveau sous le même nom** avec l'assistant : la carte indique ce qui sera écrasé avant toute action.
- **Télécharger les fichiers** là où l'import n'est pas activé, et les importer à la main, la demande de service d'abord.

---

## Voir aussi

- [Créer à partir de…](./create-from.md) — les points d'accès exportés ici, et *An orchestration* pour le point d'accès qui en lance une.
- [Assistant IA](../ai-assistant.md#playbooks) — les procédures qu'il suit.
- [Points d'accès d'API](../../framework/build/api-endpoints.md) — le côté framework d'un export.
