---
title: Éditeur de documents
description: "Éditeur de documents de NomaUBL : régler, étape par étape dans l'ordre d'un traitement (Source, Identification, Enrichissement, Règles, UBL, Sortie, Avancé), la lecture de chaque type de document depuis un spool XML, un PDF texte, une facture UBL ou un connecteur SQL / REST, son activité et son type, sa transformation en UBL et son rendu PDF."
keywords: [NomaUBL, documents, XPath, éclatement, bursting, source, idPattern, cbc:ID, UHTMPL, UBL, XSL, modèle PDF, activité, type, règles, règles de traitement, ERP, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Éditeur de documents

L'**éditeur de documents** définit comment NomaUBL transforme un **spool XML source**, un **PDF texte** ou une **facture UBL déjà formée** en l'enregistrement sur lequel s'appuie le reste de la plateforme. NomaUBL **fonctionne quelle que soit la source** : le même modèle de configuration sert, que le spool vienne de **JD Edwards**, de SAP, de NetSuite, d'un ERP personnalisé ou de tout autre système capable de produire du XML, du PDF ou de l'UBL. (Seules les fonctions *Extract* et *synchronisation BIP* sont propres à JD Edwards.)

Accès : **Paramétrage → Documents → Éditeur de documents**. La page s'ouvre sur [la liste des documents](#steps) ; un document se règle par **les étapes de NomaUBL, dans l'ordre d'un traitement** :

1. **Source** — l'origine des données : spool XML, PDF texte, facture UBL 2.1, ou **connecteur SQL ou REST** qui renvoie les données en direct, sans fichier.
2. **Identification** — l'identité du document : activité, type, clé, dates, montant, client.
3. **Enrichissement** — les données absentes du spool, lues sur un connecteur.
4. **Règles** — l'activité et le type par règle, et les règles de traitement (autre type, exclusion).
5. **UBL** — la chaîne XSL vers l'UBL 2.1, le jeu de règles de validation, la post-transformation.
6. **Sortie** — pièces jointes, PDF lisible et sa mise en page, retraitement.
7. **Avancé** — nombre de fils de traitement.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 392" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nldoc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nldoc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nldoc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nldoc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="342" rx="14" fill="url(#nldoc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur de documents</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment chaque type de document est lu et transformé en UBL.</text>
  <rect x="810" y="34" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="840.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="877" y="34" width="83" height="22" rx="5" fill="url(#nldoc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="918.5" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="82" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="97" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Modèles de document  ›  invoices</text>
  <rect x="766" y="82" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="799.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="838" y="82" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="865.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="899" y="82" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="240" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="248" y="134" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="248" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">XML spool</text>
  <rect x="344" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="352" y="134" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="352" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">10 sur 12 rense…</text>
  <rect x="448" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="134" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHISSEMENT</text>
  <text x="456" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2 enrichment ru…</text>
  <rect x="552" y="118" width="98" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="560" y="134" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLES</text>
  <text x="560" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">3 règle(s) · 1 …</text>
  <rect x="656" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="664" y="134" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="664" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <rect x="760" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="768" y="134" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="768" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">PDF lisible</text>
  <rect x="864" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="872" y="134" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVANCÉ</text>
  <text x="872" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="240" y="176" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACTIVITÉ ET TYPE</text>
  <text x="240" y="190" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">fixés par la première règle qui s'applique ; sinon ce que lit l'Identification</text>
  <rect x="240" y="200" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="217.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="400" y="217.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUAND (TOUTES VRAIES)</text>
  <text x="730" y="217.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ALORS</text>
  <rect x="240" y="232" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Avoirs magasins</text>
  <text x="400" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">Type JDE dans la liste RM, RC</text>
  <text x="730" y="248.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins · avoir</text>
  <rect x="240" y="262" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Centrale</text>
  <text x="400" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">Société = 00001</text>
  <text x="730" y="278.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Centrale · facture</text>
  <rect x="240" y="292" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="308.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="400" y="308.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">aucune règle ne s'applique</text>
  <text x="730" y="308.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">ce que lit l'Identification</text>
  <rect x="240" y="326" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="304.0" y="340.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une règle</text>
  <rect x="376" y="326" width="145" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="448.5" y="340.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Essayer sur un exemple</text>
  <rect x="840" y="237" width="103" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="891.5" y="248.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">gagne sur l'exemple</text>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Annuler / Enregistrer</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'en-tête de la page</text>
  <line x1="200" y1="51.0" x2="850" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retour à la liste</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les documents en lignes</text>
  <line x1="200" y1="99.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les étapes de NomaUBL</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="200" y1="167.0" x2="240" y2="139" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="20" y="256" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="271" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Table de décision</text>
  <text x="30" y="284" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la première l'emporte ; glisser</text>
  <line x1="200" y1="273.0" x2="250" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exporter · Copier · Retirer</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un document en .json</text>
  <line x1="1000" y1="99.0" x2="860" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="1000" y="206" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="221" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Essayer sur un exemple</text>
  <text x="1010" y="234" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marque la règle gagnante</text>
  <line x1="1000" y1="223.0" x2="920" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
  <rect x="1000" y="312" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="327" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sinon</text>
  <text x="1010" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la valeur lue par l'Identification</text>
  <line x1="1000" y1="329.0" x2="780" y2="306" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldoc-arrow)"/>
</svg>

---

## La liste et les étapes \{#steps\}

La page s'ouvre sur **la liste des documents**, une ligne chacun :

| Colonne | Contenu |
|---|---|
| **Document** | Son nom et sa description. |
| **Lit** | *Spool XML*, *PDF texte*, *UBL* ou *Connecteur*. |
| **Sens** | *↑ Émis* ou *↓ Reçu*. |
| **Mapping** | La feuille de style UBL. |
| **Découpé par** | La clé d'éclatement. |
| **Ajoute** | Ce que le document ajoute à l'UBL : pré-transformation, mise en page RTF, PDF lisible, pièce jointe, modèle PDF, règles, traitement, enrichissement. |

Quelques lettres retrouvent un document, un mapping ou une clé d'éclatement ; des pastilles filtrent sur ce que lit le document et sur son sens. **+ Nouveau document** et **Importer** se trouvent au-dessus de la liste — Importer lit un document exporté au format `.json`, depuis cette page ou depuis NomaUBL, et le crée, ou remplace après confirmation le document du même nom.

Un document s'ouvre avec une barre — **← Paramètres** (retour à la liste), *Modèles de document › nom*, **Exporter**, **Copier**, **Retirer** —, sa **Description** (affichée sous son nom dans la liste, modifiable à tout moment) et **les étapes de NomaUBL en bandeau**. Chaque étape résume son contenu en quelques mots ; une valeur manquante est signalée. Les étapes sans objet pour la source du document sont masquées.

| Étape | Résumé affiché | Présente pour |
|---|---|---|
| **Source** | La source, par ex. *Spool XML*. | Toutes les sources. |
| **Identification** | Le nombre de champs d'identification renseignés sur douze (*10 sur 12 renseignés*) ; signalée quand le numéro du document n'a ni élément ni valeur. | Toutes les sources. |
| **Enrichissement** | Le nombre de règles d'enrichissement. | Sources XML, PDF et connecteur ; pour une source UBL, seulement si des règles y ont été définies. |
| **Règles** | Les règles d'activité et de type et les règles de traitement (*3 règle(s) · 1 traitement*). | Toutes les sources. |
| **UBL** | La feuille de style UBL. | Toutes les sources. |
| **Sortie** | Le premier réglage de sortie, par ex. le PDF lisible. | Toutes les sources. |
| **Avancé** | Le nombre de fils de traitement, ou *—*. | Toutes les sources. |

Chaque formulaire se lit de haut en bas, un champ par ligne : libellé, aide et clé à gauche, contrôle à droite, valeur par défaut en dessous. Un champ modifié depuis le dernier enregistrement est signalé. **Annuler** et **Enregistrer** se trouvent dans l'en-tête de la page ; seules les clés modifiées sont écrites, quelle que soit l'étape ouverte. Quitter la page, ou ouvrir un autre document, avec des modifications non enregistrées demande confirmation.

**Exporter** télécharge le document tel qu'il est enregistré, au format `.json` (comme l'exporte NomaUBL) : enregistrer ou annuler les modifications au préalable. **Copier** crée une copie du document sous un nouveau nom.

---

## Charger un exemple \{#sample\}

Un exemple — un vrai spool du système source — rend chaque étape plus lisible : chaque champ indique ce qu'il y lit. Le tableau de l'*Identification*, **Essayer sur un exemple** dans l'étape *Règles* et l'**Essai à blanc** de l'étape *Enrichissement* en prennent chacun un, parmi les mêmes quatre sources (**Charger un exemple**) :

| Source | Ce qui est chargé |
|---|---|
| **Un fichier XML de cet ordinateur** | Envoyé et lu dans le navigateur. |
| **Un fichier du serveur de NomaUBL** | Un XML choisi dans les dossiers propres à NomaUBL (voir [Les fichiers des serveurs de NomaUBL](../processing/document.md#server-files)). |
| **Un PDF, lu avec les règles de son document** | Un PDF texte, ou un PDF JD Edwards lu par le convertisseur de NomaUBL avec le manifeste du dossier surveillé par le document et sa clé de facture — le XML que lirait un traitement. |
| **La réponse d'un connecteur** | L'appel source d'un document connecteur, avec ses paramètres : NomaUBL appelle le connecteur comme le ferait un traitement et renvoie sa réponse en XML ; rien n'est traité ni enregistré. |

Un document se règle aussi sans exemple, mais l'exemple évite les noms d'éléments mal saisis.

---

## Source \{#source\}

La première étape indique à NomaUBL **d'où viennent les données**.

### Source et sens

| Champ | Valeurs | Description |
|---|---|---|
| **Source** | `XML` (défaut) / `UBL` / `Connecteur` / `PDF` | Sélectionne le pipeline d'entrée. **`PDF`** — un PDF texte issu de n'importe quel système, converti en XML à plat puis traité exactement comme un spool XML — voir [Extraction PDF](#extraction-pdf). **`XML`** — un spool XML provenant de tout système source, transformé en UBL 2.1 par la chaîne XSL. **`UBL`** — des fichiers déjà au format UBL 2.1 (l'ERP émet de l'UBL nativement, ou le fichier vient d'un système amont en UBL) ; aucune transformation XSL ne s'exécute. **`Connecteur`** — aucun fichier : NomaUBL appelle une requête SQL ou un endpoint REST qui renvoie le document, puis applique la même chaîne XSL au résultat. |
| **Sens** | `Émise` (défaut) / `Reçue` | Côté de la transaction traité par ce modèle. **`Émise`** — factures envoyées par l'opérateur à un client. **`Reçue`** — factures reçues d'un fournisseur ; la contrepartie de la ligne est la partie fournisseur, les actions vendeur (Renvoyer à la PA, Marquer envoyée, Avoir…) sont masquées dans la modale de détail, et la liste Factures classe la ligne sous le chip *Reçues*. Positionné par défaut sur le modèle livré `received-ubl`. |

Le choix de la Source modifie les champs de cette étape et de l'étape *Identification*, et masque les étapes sans objet. Le champ Sens est indépendant : toute combinaison Source × Sens est valide, même si *Reçue* va le plus souvent de pair avec *UBL* (factures fournisseur poussées par la PA).

:::info[Le sens est stocké sur la ligne]
La valeur du sens est écrite une fois sur la ligne au moment de l'insertion (colonne `UHDRIN` sur F564231 — `'1'` pour reçue, `'2'` pour émise). Changer le *Sens* du modèle ensuite ne **reclasse pas** les lignes déjà existantes — le filtre de la liste Factures, les règles de notification et les enveloppes e-Reporting lisent la valeur figée, pas le réglage courant du modèle. Choisir le bon sens avant de traiter la première facture sur un nouveau modèle ; n'en changer plus tard qu'en acceptant que les lignes historiques restent sur le sens précédent.
:::

### Éclatement (racine du document) *(quand Source = XML ou PDF)*

| Champ | Description |
|---|---|
| **Clé d'éclatement** | Nom de balise XML utilisé pour découper le spool en documents individuels. Cet élément marque la **racine d'un document** — chaque occurrence dans le spool produit un document de sortie. |
| **Clé de facture JDE** | Source XML uniquement. PDF JD Edwards dont les sections diffèrent de l'impression de facture standard : `section:champ` du numéro de facture (par ex. `11:3`). Donne un `<Invoice>` par valeur, avec la clé de découpage `Invoice`. Se règle depuis la page [PDF vers XML](../processing/pdf-to-xml.md). |

### Extraction PDF *(quand Source = PDF)* \{#extraction-pdf\}

Avec **Source = PDF**, le modèle prend en entrée un **PDF texte** issu de n'importe quel système — pas seulement JD Edwards — et le convertit en un XML à plat que l'[éditeur XSL](../ubl-tools/xsl-editor.md) mappe comme un spool. La conversion reconstruit la mise en page et écrit ce qu'elle lit ; elle ne connaît rien des factures. Les PDF scannés (images sans texte) sont refusés avec une erreur explicite.

Le groupe **Extraction PDF** règle cette conversion. Le tableau, le récapitulatif TVA, le numéro de facture et la société se règlent plus simplement sur la page [PDF vers XML](../processing/pdf-to-xml.md), en cliquant sur les lignes d'un PDF d'exemple : **Le régler depuis un PDF**, à l'étape *Identification*, l'ouvre sur ce document.

<svg viewBox="0 0 1000 230" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pdfx-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
  </defs>
  <rect x="20" y="40" width="190" height="150" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="115" y="70" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF texte</text>
  <text x="115" y="94" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">tout générateur</text>
  <text x="115" y="114" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">facture, avoir…</text>
  <text x="115" y="150" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">scans refusés</text>
  <line x1="212" y1="115" x2="270" y2="115" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#pdfx-arrow)"/>
  <rect x="274" y="20" width="300" height="190" rx="12" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="424" y="46" fill="#4a9eff" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">XML à plat</text>
  <text x="294" y="74" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Montant_TTC&gt;1189.55&lt;/Montant_TTC&gt;</text>
  <text x="294" y="94" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;TVA&gt; + &lt;TVA_taux&gt;</text>
  <text x="294" y="114" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Lignes&gt;&lt;Ligne&gt;…</text>
  <text x="294" y="134" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Adresse_1&gt; Nom · Rue · Ville</text>
  <text x="294" y="154" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;Textes&gt;&lt;Texte&gt;…</text>
  <text x="294" y="174" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">&lt;FichierPDF&gt;</text>
  <text x="294" y="196" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">+ champs regex du modèle</text>
  <line x1="576" y1="115" x2="634" y2="115" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#pdfx-arrow)"/>
  <rect x="638" y="60" width="150" height="110" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="713" y="98" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">XSL</text>
  <text x="713" y="122" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">mappage comme un spool</text>
  <line x1="790" y1="115" x2="830" y2="115" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#pdfx-arrow)"/>
  <rect x="834" y="60" width="146" height="110" rx="12" fill="rgba(50,215,75,0.06)" stroke="rgba(50,215,75,0.45)" strokeWidth="1.2"/>
  <text x="907" y="98" fill="#4ade80" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL 2.1</text>
  <text x="907" y="122" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">validation · stockage · envoi</text>
</svg>

#### Contenu du XML

| Ce que contient le PDF | Ce que reçoit le XML |
|---|---|
| Une ligne lue comme *Libellé : valeur* (ou libellé et valeur sur deux colonnes) | Un élément nommé d'après le libellé — `Montant TTC 1 189,55 €` → `<Montant_TTC>1189.55</Montant_TTC>`. Montants et pourcentages passent au point décimal, les dates `dd/MM/yyyy` au format ISO, et les identifiants imprimés avec des espaces (numéro de TVA, SIREN, code postal) sont compactés. |
| Un taux inclus dans un libellé (`TVA 20,00%`) | Un élément voisin, pour que le nom reste stable : `<TVA>198.26</TVA><TVA_taux>20.00</TVA_taux>`. |
| Une valeur faite de segments séparés par ` / `, dont certains portent leur propre libellé (`VIREMENT / IBAN : FR76 … / BIC : CCBPFRPPBDX / Titulaire : ACME SA`) | La partie sans libellé reste dans l'élément et chaque segment libellé devient un élément voisin — `Paiement`, `Paiement_IBAN`, `Paiement_BIC`, `Paiement_Titulaire` — mappable séparément ; les espaces de regroupement de l'IBAN sont supprimés. |
| Une période (`01/09/2026 – 30/09/2026`) | Ses dates de début et de fin en `<…_debut>` et `<…_fin>`, chacune mappable sur son propre champ UBL. |
| Un libellé imprimé avec le code de son terme métier (`Date d'échéance (BT-9)`) | Un élément nommé d'après le libellé, sans le code ; la cellule suivante est sa valeur même quand c'est du texte, et un code final entre parenthèses (`Facture (380)`) donne aussi `<…_code>` — voir [Factures imprimées avec les codes des termes métier](../processing/pdf-to-xml.md#business-term-codes). |
| Le tableau entre les ancres de début et de fin | `<Lignes>/<Ligne>`, colonnes nommées d'après la ligne d'en-tête (déduites de la première ligne quand l'en-tête tient dans une seule cellule) ; les libellés sur plusieurs lignes sont fusionnés, un trait horizontal ferme le tableau. Un tableau poursuivi sur la page suivante laisse de côté le pied de page et l'en-tête de la page suivante — voir [Tableaux des lignes](../processing/pdf-to-xml.md#line-tables). |
| Les cadres des parties | Des blocs `<Adresse_N>` — `Titre` (un titre de bloc tel que *Vendeur* ou *Client*), `Nom`, lignes `Rue`, `Code_postal`, `Ville`, `Pays` (lu aussi dans `VILLE, FR`), ainsi que les lignes libellées imprimées dans le cadre (code fournisseur, SIRET, TVA, téléphone, e-mail). |
| Chaque ligne imprimée | `<Textes>/<Texte n="…" page="…">`, cellules séparées par ` \| `, pour que tout ce que les règles ci-dessus n'ont pas capté reste accessible par XPath. |
| Le fichier lui-même | `<FichierPDF>` avec son chemin — `{FichierPDF}` en [pièce jointe complémentaire](#additional-attachments) intègre le PDF d'origine dans l'UBL. |

#### Champs de l'extraction PDF

Le groupe **Extraction PDF** règle la conversion :

| Champ | Description |
|---|---|
| **Début du tableau** | Regex testée sur chaque ligne : les cellules de la ligne trouvée nomment les colonnes du tableau (par ex. `PRESTATION \| Qté \| P.U. HT \| Montant HT`). |
| **Lignes d'en-tête** | Nombre de lignes d'un en-tête de tableau imprimé sur plusieurs lignes, la ligne *Début du tableau* étant la première (défaut `1`). L'en-tête est fusionné par colonne et les cellules empilées sur une ligne sont placées dans leur propre colonne. Au-delà d'une ligne, le tableau s'arrête à la première ancre de fin. |
| **Fin du tableau** | Regex testée sur la première ligne qui suit le tableau — cette ligne n'en fait pas partie. |
| **Lignes ignorées** | Regex testée sur les lignes du tableau qui ne sont pas des lignes de facture, comme le sous-total qui ferme une section (par ex. `^Sous total`) : le tableau se poursuit après elles, et leurs valeurs libellées restent des champs du document. La casse est ignorée. Avec ce réglage, **Fin du tableau** désigne la ligne qui suit la dernière section. Vide = aucune ligne ignorée. |
| **Découpage des factures** | Regex dont le premier groupe est le numéro de facture, pour un PDF qui contient plusieurs factures (par ex. `N° de facture :\s*(\S+)`) : un `<Document>` par numéro, chacun avec ses propres pages. Vide = une facture par PDF. |
| **Début du tableau de TVA** | Regex sur la ligne d'en-tête du récapitulatif TVA : ses lignes deviennent `<Recap_TVA>/<Ligne_TVA>`, une par taux. Vide = aucun récapitulatif TVA lu. |
| **Colonnes de TVA** | Cellules d'en-tête conservées à partir de la gauche, quand un autre bloc est imprimé à côté du récapitulatif. Vide = toutes. |
| **Fin du tableau de TVA** | Regex sur la première ligne après les taux ; vide = la première ligne sans valeur. |
| **Reconnaissance de la mise en page** | Regex facultative que le texte de la page doit contenir ; un fichier qui ne correspond pas est refusé — utile quand un dossier mélange plusieurs mises en page. |
| **Reconnaissance des pages** | Regex facultative : seules les pages dont le texte correspond sont converties — une impression qui contient un relevé et la facture ne garde que les pages de la facture. |
| **Champ 1** … **Champ 5** | `Nom\|regex` appliquée au texte de la page ; le premier groupe (à défaut la correspondance entière) devient `<Nom>`. Ajouter `=>texte` pour réécrire la correspondance, `$1` admis — `Type_JDE\|^FACTURE=>F9`. Deux champs peuvent porter le même nom si un seul des deux peut correspondre. |

Le tableau, le récapitulatif TVA, le numéro de facture et la société se règlent plus simplement sur la page [PDF vers XML](../processing/pdf-to-xml.md), en cliquant sur les lignes d'un PDF d'exemple.

#### Exemple de conversion

```xml
<Document fichier="invoice-2026-0412.pdf" pages="1">
  <Numero>F2026-0412</Numero>
  <Date_document>2026-10-05</Date_document>
  <Période>01/09/2026 – 30/09/2026</Période>
  <Période_debut>2026-09-01</Période_debut>
  <Période_fin>2026-09-30</Période_fin>
  <TVA>198.26</TVA>
  <TVA_taux>20.00</TVA_taux>
  <Montant_TTC>1189.55</Montant_TTC>
  <Adresse_1>
    <Nom>ACME SERVICES</Nom>
    <Rue>12 rue des Lilas</Rue>
    <Code_postal>75011</Code_postal>
    <Ville>PARIS</Ville>
    <SIRET>80320631700015</SIRET>
  </Adresse_1>
  <Lignes>
    <Ligne><PRESTATION>Maintenance</PRESTATION><Qté>1</Qté><P_U_HT>991.29</P_U_HT><Montant_HT>991.29</Montant_HT></Ligne>
  </Lignes>
  <Textes>
    <Texte n="1" page="1">FACTURE | N° : F2026-0412</Texte>
  </Textes>
  <FichierPDF>/data/input/invoices/invoice-2026-0412.pdf</FichierPDF>
</Document>
```

L'éditeur de documents et l'éditeur XSL **chargent tous deux un exemple directement depuis un PDF** — le PDF est converti côté serveur avec les réglages enregistrés du modèle (enregistrer le modèle après avoir modifié les ancres). La page [Traitement de document](../processing/document.md), les [dossiers surveillés](./watched-folders.md) et la ligne de commande traitent les modèles à source PDF comme les modèles XML ; `-pdf2xml <in.pdf> <out.xml> --text` convertit un fichier isolé (voir [Ligne de commande](./command-line.md)).

### Source Connecteur *(quand Source = Connecteur)*

Quand *Source* vaut `Connecteur`, NomaUBL récupère les données du document en direct depuis un [connecteur SQL](../configuration/sql-connectors.md) ou un [connecteur API](../configuration/api-connectors.md) au lieu de lire un fichier. La même chaîne XSLT transforme ensuite le résultat en UBL — pas de spool, pas de surveillance de répertoire, pas de fichier temporaire.

Deux schémas sont gérés :

| Mode | Quand l'utiliser |
|---|---|
| **Un appel** | Une requête / un endpoint renvoie l'en-tête **et** le tableau de lignes imbriqué d'un coup. Idéal quand la source sait joindre l'en-tête à ses lignes côté serveur (typique d'une vue SQL ou d'un endpoint REST conçu pour la facturation). |
| **Deux appels** | Un appel renvoie l'en-tête, un second renvoie les lignes. Pratique quand l'endpoint de lignes accepte les clés de l'en-tête comme paramètres (`{customer}`, `{docNumber}`…) — les paramètres de lignes peuvent reprendre toute valeur renvoyée par l'appel d'en-tête via des placeholders `{header.champ}`. |

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '12px', margin: '20px 0'}}>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.05)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '6px'}}>Source d'en-tête</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.55'}}>Choisir un connecteur SQL ou API, puis sa requête ou son endpoint. Les paramètres optionnels deviennent les champs du formulaire affiché dans <em>Traiter un document</em>.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(34,197,94,0.35)', background: 'rgba(34,197,94,0.05)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#22c55e', fontWeight: 700, marginBottom: '6px'}}>Source de lignes <em>(optionnelle)</em></div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.55'}}>Laisser vide pour le mode un appel. Sinon, choisir un second connecteur — ses paramètres peuvent lire chaque valeur renvoyée par l'appel d'en-tête, y compris les clés.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(192,132,252,0.35)', background: 'rgba(192,132,252,0.05)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#c084fc', fontWeight: 700, marginBottom: '6px'}}>Forme de sortie</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.55'}}>La réponse du connecteur est matérialisée en document XML, de la même forme qu'aurait un spool XML, pour que la chaîne XSLT existante s'exécute sans modification. Chaque XPath déjà en place fonctionne tel quel.</div>
  </div>
</div>

Pour une source connecteur, l'étape *Identification* lit le XML du connecteur : un champ de l'appel d'en-tête (par ex. `DocNumber`), ou un chemin pour un champ imbriqué (`Header/customer/id`) — voir [Identification du document](#document-identification). Charger *La réponse d'un connecteur* comme exemple — ici ou dans l'[éditeur XSL](../ubl-tools/xsl-editor.md#sample) — permet de choisir les chemins sur une vraie réponse.

L'exécution d'un document à source connecteur est décrite sur [Traitement → Traiter](../processing/document.md) : la page remplace le sélecteur de fichier par le formulaire de paramètres dérivé du connecteur d'en-tête. Les mêmes paramètres sont transmis en ligne de commande via des arguments `--param clé=valeur` répétables (voir [Ligne de commande](./command-line.md)).

### Source UBL : dossier d'entrée et routage *(quand Source = UBL)*

Un modèle source UBL lit son **propre** dossier d'entrée `<input>/<template>` — la même convention par modèle que pour un modèle XML —, si bien que plusieurs modèles UBL peuvent être planifiés sur des dossiers différents. Un fichier UBL traité avec succès est retiré du dossier ; un fichier en échec, et les exécutions en validation seule, le conservent.

Chaque facture UBL est validée et routée selon **son propre** type de transaction — B2B, B2G, B2C ou B2B international — lu dans la note de routage de la facture : un lot qui mélange les types est donc traité fichier par fichier. Un fichier sans note de routage reprend le type de document par défaut du modèle.

---

## Identification \{#identification\}

Cette étape indique à NomaUBL **quel est le document** : son activité et son type, sa clé, et les données fonctionnelles lues dans le spool. Ses champs dépendent de la source ; un jeu pour une source XML, PDF ou connecteur, un autre pour une source UBL.

### Identification en un seul tableau \{#identification-table\}

Pour une source XML, PDF ou connecteur, l'étape présente ce qui alimente F564230 pour chaque document dans **un seul tableau**, une ligne par champ — activité, type, numéro, type et société du document, client, montant, dates, routage, établissement, type de traitement (chacun décrit plus bas) :

<svg viewBox="0 0 1320 624" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldif-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldif-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldif-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldif-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="590" rx="14" fill="url(#ldif-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="176" width="840" height="418" rx="10" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur de documents</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment chaque type de document est lu et transformé en UBL.</text>
  <rect x="930" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="960.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#ldif-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="80" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="283.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="339" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Modèles de document  ›  </text>
  <text x="473.4" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="886" y="80" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="958" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="985.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="1019" y="80" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1049.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Spool XML → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 champs</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.3"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 sur 12 renseignés</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHISSEMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichissement</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 règle(s) · 1 trai…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 champs</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PDF lisible</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 champs</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVANCÉ</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="198" fill="#e2e8f0" fontSize="10.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370" y="198" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">choisissez un élément dans la liste d'un champ, ou cliquez la ligne du champ puis un élément de l'échantillon</text>
  <rect x="920" y="186" width="146" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="993.0" y="200.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄ Le régler depuis un PDF</text>
  <text x="254" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CHAMP</text>
  <text x="366" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LU DEPUIS</text>
  <text x="554" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉLÉMENT OU VALEUR</text>
  <text x="712" y="235" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÈGLE QUI LE LIT</text>
  <text x="712" y="245" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DANS LE PDF</text>
  <line x1="248" y1="252" x2="846" y2="252" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="271" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="254" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">activite</text>
  <rect x="366" y="262" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="396.5" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <rect x="428" y="263" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="457.5" y="275.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="266" x2="488" y2="278" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="262" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="275.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="554" y="292" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 règle(s) le décident ›</text>
  <line x1="248" y1="296" x2="846" y2="296" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="311" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Type</text>
  <text x="254" y="323" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typePiece</text>
  <rect x="366" y="302" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="396.5" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <rect x="428" y="303" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="457.5" y="315.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="306" x2="488" y2="318" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="302" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="315.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">FAC</text>
  <text x="554" y="332" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 règle(s) le décident ›</text>
  <line x1="248" y1="336" x2="846" y2="336" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="351" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">ID du document</text>
  <text x="254" y="363" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">docID</text>
  <rect x="366" y="342" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="343" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="355.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="346" x2="427" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="346" x2="488" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="342" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="355.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Number — 10452</text>
  <text x="690" y="355.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="373" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 10452</text>
  <rect x="554" y="377" width="152" height="16" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">+ une valeur s'il ne donne rien</text>
  <text x="712" y="355.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">règle: Facture N° (\d+)</text>
  <line x1="248" y1="396" x2="846" y2="396" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="411" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Type de document (JDE)</text>
  <text x="254" y="423" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typeJDE</text>
  <rect x="366" y="402" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="403" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="415.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="406" x2="427" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="406" x2="488" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="402" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="415.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">DocType — RI</text>
  <text x="690" y="415.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="433" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= RI</text>
  <text x="712" y="415.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">règle: Type ([A-Z]+)</text>
  <line x1="248" y1="440" x2="846" y2="440" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="455" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Société (JDE)</text>
  <text x="254" y="467" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">societeJDE</text>
  <rect x="366" y="446" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="447" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="459.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="450" x2="427" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="450" x2="488" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="446" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="459.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Company — 00001</text>
  <text x="690" y="459.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="477" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 00001</text>
  <text x="712" y="459.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">règle: Société (\d+)</text>
  <line x1="248" y1="484" x2="846" y2="484" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="484" width="598" height="44" rx="4" fill="rgba(74,158,255,0.10)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <rect x="248" y="484" width="3" height="44" fill="#4a9eff"/>
  <text x="254" y="499" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Numéro de client</text>
  <text x="254" y="511" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">numClient</text>
  <rect x="366" y="490" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="491" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="503.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="494" x2="427" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="494" x2="488" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="490" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="503.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Customer — ACME</text>
  <text x="690" y="503.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="521" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= ACME</text>
  <line x1="248" y1="528" x2="846" y2="528" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="543" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Montant</text>
  <text x="254" y="555" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">montant</text>
  <rect x="366" y="534" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="535" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="547.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="538" x2="427" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="538" x2="488" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="534" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="547.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Total — 1 440,00</text>
  <text x="690" y="547.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="565" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 1 440,00</text>
  <line x1="248" y1="572" x2="846" y2="572" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="588" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Date du document · Date d'échéance · Code de routage · Établissement · Type de traitement…</text>
  <rect x="858" y="216" width="208" height="310" rx="8" fill="#0d1220" stroke="#334155" strokeWidth="1"/>
  <text x="868" y="234" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉCHANTILLON</text>
  <rect x="940" y="224" width="94" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="987.0" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Un autre exemple ▾</text>
  <rect x="1038" y="224" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="868" y="256" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <rect x="866" y="264" width="192" height="22" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="874" y="278.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Un clic écrit dans Numéro de client</text>
  <rect x="866" y="292" width="192" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="876" y="305.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Chercher un élément…</text>
  <text x="870" y="330" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Document</text>
  <text x="880" y="344" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Number</text>
  <text x="917.62" y="344" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">10452</text>
  <text x="880" y="358" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DocType</text>
  <text x="922.89" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="880" y="372" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Company</text>
  <text x="922.89" y="372" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="864" y="375" width="196" height="15" rx="3" fill="rgba(74,158,255,0.16)" stroke="rgba(74,158,255,0.0)" strokeWidth="0"/>
  <text x="880" y="386" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Customer</text>
  <text x="928.16" y="386" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="880" y="400" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Total</text>
  <text x="912.35" y="400" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 440,00</text>
  <text x="880" y="414" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">InvoiceDate</text>
  <text x="943.97" y="414" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="880" y="428" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DueDate</text>
  <text x="922.89" y="428" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="880" y="442" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Routing</text>
  <text x="922.89" y="442" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="880" y="456" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Lines</text>
  <text x="890" y="470" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Line</text>
  <text x="917.08" y="470" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">× 2</text>
  <text x="900" y="484" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Item</text>
  <text x="927.08" y="484" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="900" y="498" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Amount</text>
  <text x="937.62" y="498" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">600,00</text>
  <rect x="16" y="121" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="136" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les étapes en bandeau</text>
  <text x="26" y="149" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="206" y1="137.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="16" y="210" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par champ</text>
  <text x="26" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lu dans le document, fixe</text>
  <text x="26" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou aucun</text>
  <line x1="206" y1="232.0" x2="368" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="16" y="267" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="282" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les règles le décident</text>
  <text x="26" y="295" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'étape Règles fixe la valeur ;</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic l'ouvre</text>
  <line x1="206" y1="289.0" x2="551" y2="289" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="16" y="348" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="363" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que donne l'élément</text>
  <text x="26" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la valeur de l'échantillon, lue</text>
  <text x="26" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comme NomaUBL lit le champ</text>
  <line x1="206" y1="370.0" x2="551" y2="370" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le régler depuis un PDF</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre PDF vers XML sur ce document ;</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque ligne nomme sa règle PDF</text>
  <line x1="1114" y1="192.0" x2="1066" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="1114" y="360" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un échantillon à côté du tableau</text>
  <text x="1124" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cliquer la ligne d'un champ, puis</text>
  <text x="1124" y="400" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un élément : son nom est écrit</text>
  <line x1="1114" y1="382.0" x2="1066" y2="382" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
</svg>

| Colonne | Contenu |
|---|---|
| **Champ** | Le champ d'identification. |
| **Lu depuis** | *Le document*, *Valeur fixe* ou *Aucun*. |
| **Élément ou valeur** | L'élément lu — choisi parmi les règles du PDF et les éléments lus par les autres champs, ou saisi — ou la valeur fixe. |
| **Règle qui le lit dans le PDF** | La règle PDF qui produit l'élément (source PDF). |

**+ une valeur s'il ne donne rien** ajoute la valeur retenue quand l'élément est vide — la valeur par défaut du champ. Toutes les valeurs fixes se modifient ici. L'activité et le type indiquent combien de règles de l'étape *Règles* les fixent (*n règle(s) le décident ›*). Un [exemple](#sample) chargé à côté du tableau liste ses éléments avec leurs valeurs : cliquer la ligne d'un champ, puis un élément ; chaque ligne indique alors ce que l'exemple donne pour elle. **Le régler depuis un PDF** ouvre [PDF vers XML](../processing/pdf-to-xml.md) sur le document. La recherche de la société et le format de date ferment l'étape.

### Identification du document *(quand Source = XML, PDF ou connecteur)* \{#document-identification\}

NomaUBL utilise ces cinq champs pour savoir **quel est le document**, à qui il appartient et à quel type métier il correspond. Chaque champ prend une balise XML (*Le document*) et une valeur utilisée si la balise est absente, ou seulement une *Valeur fixe*.

Une balise est un nom d'élément — le premier élément de ce nom dans le document — ou un **chemin** comme `Header/customer/id` quand plusieurs éléments portent le même nom (réponse imbriquée d'un connecteur, spool qui répète une balise dans plusieurs blocs). Un chemin qui ne trouve rien ne donne rien : la valeur par défaut s'applique.

| Champ | Concept du système source |
|---|---|
| **Activité** | Activité métier / module auquel appartient le document. |
| **Type** | Code de type de document tel que connu dans NomaUBL. |
| **ID du document** | Numéro de facture / numéro de document. |
| **Type de document (JDE)** | Type de document tel que défini dans le système source (nommé d'après les codes JD Edwards RI/RM, mais accepte n'importe quelle valeur source). |
| **Société (JDE)** | Société / unité métier propriétaire du document dans le système source (nom de champ historique, valable pour tout ERP). |

L'activité et le type trouvés ici peuvent être remplacés, document par document, par les [règles d'activité et de type](#activity-and-type-rules) de l'étape *Règles*.

### Données du document (XPath) *(quand Source = XML ou PDF)*

Données fonctionnelles que NomaUBL lit dans le spool pour alimenter la facture UBL et piloter le routage.

| Champ | Description |
|---|---|
| **Trouver la société par** | *Société (JDE) ci-dessus* (défaut) / *Numéro de TVA* / *SIRET* / *SIREN*. Recherche dans les [sociétés fournisseur](../ubl-tools/ubl-defaults/suppliers-companies.md) l'identifiant lu dans **Élément de l'identifiant**, et ajoute la société trouvée en `<CompanyCode>` (mapper `TAG_COMPANY_CODE` sur `CompanyCode`). Un SIRET sans correspondance se rabat sur son SIREN. **Sans correspondance, la facture est arrêtée**, avec le motif dans le journal de traitement (*… not found in the supplier companies*, *… is on several supplier companies*). |
| **Élément de l'identifiant** | Élément qui porte l'identifiant recherché (par ex. `TaxId2_ID7`). Affiché une fois *Trouver la société par* renseigné. |
| **Numéro de client** | Numéro client / numéro d'adresse. |
| **Montant** | Montant brut du document. |
| **Date du document** | Date d'émission du document. |
| **Date d'échéance** | Date d'échéance du paiement. |
| **Code de routage** | Code qui oriente le document vers le bon **canal de distribution** : archivage, e-mail, courrier, transmission à une Plateforme Agréée, etc. |
| **Établissement** | Balise XML du spool contenant le code **bureau / unité opérationnelle**. |
| **Type de traitement** | Balise XML portant le code de type de traitement (B2B, B2BINT…). Laisser vide pour utiliser la **valeur par défaut définie dans Types de documents**. |

> 💡 Chaque champ « Données du document » dispose de sa propre **valeur par défaut**, utilisée quand la balise XML est absente ou vide — pratique quand une valeur est constante pour un modèle donné.

### Format de date *(quand Source = XML ou PDF)*

| Champ | Défaut | Description |
|---|---|---|
| **Format lu** | `yyyy-MM-dd` *(ISO)* | Format de lecture des **dates de document et d'échéance** extraites du XML source avant leur écriture dans `F564230` / `F564231`. Les sources UBL sont toujours en ISO (la XSL produit de l'ISO) ; sur les sources XML, le format du spool dépend de la langue du système (`dd/MM/yyyy` pour beaucoup d'ERP français, `MM/dd/yyyy` pour les spools nord-américains, etc.). |

Choisir le format qui correspond littéralement aux dates source. La liste propose :

| Exemple de date source | Format |
|---|---|
| `2024-12-31` | `yyyy-MM-dd` *(défaut — ISO)* |
| `31/12/2024` | `dd/MM/yyyy` |
| `31/12/24` | `dd/MM/yy` |
| `12/31/2024` | `MM/dd/yyyy` |
| `31-12-2024` | `dd-MM-yyyy` |
| `20241231` | `yyyyMMdd` |

Les sources UBL restent en ISO via la XSL : le champ ne les concerne pas.

### Identification du document *(quand Source = UBL)* \{#document-identification-ubl\}

Un fichier UBL ne porte aucun spool d'où extraire les données : l'**Activité** et le **Type** que la source XML récupère par XPath se saisissent ici en texte. Les deux champs sont **obligatoires** — ils sont écrits dans la ligne de suivi `F564230` dont dépendent l'envoi PA et fetch-import.

| Champ | Description |
|---|---|
| **Activité** | Le code d'activité inscrit sur la ligne (par ex. `UBL`). Stocké dans `F564230.FEAA10`. |
| **Type** | Le type de document (par ex. `FACTURE`). Stocké dans `F564230.FEAA20`. |

Ces deux valeurs peuvent être remplacées facture par facture par les [règles d'activité et de type](#activity-and-type-rules), qui lisent l'UBL lui-même (vendeur, acheteur, code de type, devise…).

:::info[Pourquoi cette ligne compte]
Le pipeline source UBL insère la même ligne de suivi `F564230` que le pipeline XML, en lisant le reste de ses valeurs directement dans l'UBL : BT-47 SIREN acheteur → `FEALKY`, BT-115 PayableAmount → `FEAEXP`, BT-2 IssueDate → `FEIVD`, BT-9 DueDate → `FEARDU`. Sans elle, l'envoi PA n'aurait aucune ligne où inscrire son identifiant de transaction, `FEUKIDSZ` resterait vide et fetch-import n'aurait rien à interroger. Le mode remplacement met à jour la ligne existante au lieu de la dupliquer ; sans remplacement, une facture déjà traitée est ignorée avec l'avertissement habituel.
:::

### Clé du document *(quand Source = UBL)* \{#cle-du-document\}

Le groupe **Clé du document (doc / dct / kco)** détermine comment un document UBL obtient sa clé primaire `(doc, dct, kco)` — le triplet qui identifie le document partout ailleurs dans NomaUBL. Le sélecteur **Mode de la clé** propose deux modes :

| Mode de la clé | Fonctionnement |
|---|---|
| **Depuis cbc:ID (expression régulière)** *(défaut)* | La clé est extraite du `cbc:ID` de la facture par une regex — voir plus bas. |
| **Séquence (NomaUBL numérote le document)** | NomaUBL attribue lui-même le numéro de document, sous un type de document et une société fixes. |

**Trouver la société par** — *Comme réglé ci-dessous* (défaut) / *Numéro de TVA* / *SIRET* / *SIREN* / *TVA, puis SIREN, puis SIRET* : recherche dans les [sociétés fournisseur](../ubl-tools/ubl-defaults/suppliers-companies.md) l'identifiant du vendeur présent dans l'UBL (celui de l'acheteur quand le sens est `R`) pour fixer la société. Sans correspondance, le document est arrêté.

#### Mode séquence

Prévu pour les **factures reçues**, dont le `cbc:ID` suit le format propre à chaque fournisseur ; utilisable aussi pour de l'UBL émis quand le format de numérotation n'est pas connu.

| Champ | Description |
|---|---|
| **Type de document (dct)** | Type de document JDE fixe de la séquence — `II` (facture entrante) s'il est vide. Choisir un type que JD Edwards n'utilise pas pour la même société. |
| **Société (kco)** | Code société fixe. Obligatoire. |
| **Début de la séquence** | Premier numéro attribué ; ensuite, le plus grand numéro enregistré pour ce type de document et cette société, plus un. |

Le numéro de facture du fournisseur reste enregistré comme **numéro UBL** (BT-1). Chaque traitement attribue un nouveau numéro : un document reçu deux fois obtient deux numéros.

#### Depuis `cbc:ID` (regex)

La clé est extraite du `cbc:ID` de la facture via une regex à **groupes nommés**. Aucune convention de nommage de fichier n'est exigée ; le fichier peut porter n'importe quel nom.

| Champ | Description |
|---|---|
| **Modèle d'ID** | Regex appliquée à `cbc:ID`. Groupes autorisés : `doc`, `dct`, `kco`. Tout sous-ensemble est admis ; les groupes manquants prennent les valeurs par défaut ci-dessous. |
| **doc par défaut** | Utilisé quand la regex ne correspond pas ou que le groupe `doc` est absent. |
| **dct par défaut** | Utilisé quand le groupe `dct` est absent. |
| **kco par défaut** | Utilisé quand le groupe `kco` est absent — courant quand le `cbc:ID` n'inclut pas de code société. |

#### Assistant Exemple de cbc:ID + Proposer + Tester

Pour éviter d'écrire la regex à la main, la section comprend un assistant :

| Action | Effet |
|---|---|
| **Exemple de cbc:ID** | Coller un identifiant réel issu d'une facture (par ex. `38706889RI00001` ou `F202600025`). |
| **Proposer** | Génère un `idPattern` en découpant l'exemple aux transitions lettres / chiffres, renseigne les valeurs par défaut correspondantes et lance *Tester* sur le résultat. |
| **Tester** | Applique l'`idPattern` et les valeurs par défaut à l'exemple et affiche le `(doc, dct, kco)` extrait — en vert en cas de correspondance, en rouge sur une erreur de regex. |

Exemples :

| Exemple | `idPattern` proposé | Valeurs par défaut | Extraction |
|---|---|---|---|
| `F202600025` | `^(?<dct>[A-Z]+)(?<doc>\d+)$` | `kcoDefault = 00001` | `doc=202600025`, `dct=F`, `kco=00001` |
| `38706889RI00001` | `^(?<doc>\d+)(?<dct>[A-Z]+)(?<kco>\d+)$` | (aucune) | `doc=38706889`, `dct=RI`, `kco=00001` |

### Recherche du numéro de document *(quand Source = UBL)*

Sur un modèle **Reçu**, le `cbc:ID` de l'UBL est le numéro de facture du *fournisseur*, pas la clé interne de l'opérateur. La regex sur `cbc:ID` n'a alors plus de sens : le triplet interne `(doc, dct, kco)` doit être retrouvé à partir de champs côté fournisseur (numéro UBL, nom du fournisseur, TVA du fournisseur, etc.).

Le groupe **Recherche du numéro de document (factures reçues)**, à la fin du groupe *Clé du document*, confie cette recherche à un [connecteur SQL](../configuration/sql-connectors.md) ou à un [connecteur API](../configuration/api-connectors.md).

| Champ | Description |
|---|---|
| **Connecteur** | Nom du connecteur SQL ou API qui porte la requête / l'endpoint de recherche. |
| **Point d'accès / requête** | La requête nommée (SQL) ou le point d'accès (API) de ce connecteur. Il doit renvoyer les champs `doc`, `dct` et `kco` (noms réglés plus bas). |
| **Paramètres** | Couples `clé=valeur` séparés par des points-virgules, par ex. `ublNumber={ublNumber};supplierVat={supplierVat}`. Placeholders lus dans l'UBL : `{ublNumber}`, `{issueDate}`, `{supplierName}`, `{supplierVat}`, `{supplierEndpoint}`, `{currency}`. |
| **Champ doc** / **Champ dct** / **Champ kco** | Champs de la réponse qui portent `doc`, `dct` et `kco` (par défaut `doc`, `dct`, `kco`). |

Quand le groupe est renseigné, la regex sur `cbc:ID` est ignorée et la réponse du connecteur donne la clé. Laisser le groupe vide pour conserver l'assistant de regex et les valeurs par défaut `(doc, dct, kco)` ci-dessus.

Le modèle livré `received-ubl` arrive avec ce groupe **présent mais vide** : choisir le connecteur et l'endpoint, renseigner les paramètres, et le flux de réception est en place de bout en bout.

---

## Enrichissement \{#enrichment\}

Quand le spool source n'a pas une donnée dont la facture a besoin — le numéro de TVA d'un client, un libellé issu d'une table de référence —, l'étape **Enrichissement** va la chercher sur un [connecteur SQL](../configuration/sql-connectors.md) ou [API](../configuration/api-connectors.md) et l'injecte dans le spool **avant** la transformation XSL. Les valeurs récupérées se mappent alors dans l'[éditeur XSL](../ubl-tools/xsl-editor.md) comme n'importe quel champ du spool, et sont archivées avec la source. Une source UBL n'est pas enrichie : l'étape est masquée pour elle, sauf si des recherches y ont été définies.

Les règles forment une liste ; chaque **règle** décrit une recherche. Partout où NomaUBL dispose d'une liste, l'éditeur la propose — points d'accès ou requêtes du connecteur, jeu de règles parmi ceux de NomaUBL :

| Réglage | Rôle |
|---|---|
| **Portée (XPath)** | Un XPath qui choisit où la règle s'applique — tout le document, ou un nœud répété comme chaque ligne de facture. Les champs de ce périmètre alimentent la recherche, et les résultats y sont réécrits. |
| **Connecteur + point d'accès / requête** | La requête SQL ou le point d'accès REST à appeler. |
| **Paramètres** | Les champs pris dans le périmètre, envoyés comme paramètres de la requête ou du point d'accès. |
| **Correspondances de sortie** | Chaque colonne / champ retourné → le nom du nouvel élément écrit dans le spool. |
| **Cible** | L'emplacement des nouveaux éléments — sur le nœud du périmètre, dans un nouveau groupe, ou dans un groupe existant. |
| **Résultat** | Un jeu de champs à plat, ou un groupe répété (un enfant par ligne retournée). |

Les règles s'exécutent dans l'ordre : une règle peut utiliser ce qu'une règle précédente a ajouté ; les recherches identiques sont mises en cache, et le connecteur n'est appelé qu'une fois par clé distincte. Le spool enrichi est stocké avec la source archivée (`F564230`) : une réimpression n'appelle pas de nouveau le connecteur. Un retraitement complet l'interroge de nouveau, et l'enrichissement **remplace** alors les lignes du passage précédent au lieu de s'y ajouter (les règles à ligne unique écrasaient déjà leurs champs). Rien ne s'exécute tant qu'aucune règle n'est configurée.

**Essai à blanc** — avec un [exemple](#sample) de spool chargé à côté du bouton, l'essai applique les règles en cours de modification, enregistrées ou non : il appelle les connecteurs réels et affiche le bilan de NomaUBL, les éventuels avertissements et le XML enrichi, sans rien enregistrer. **Télécharger le XML** garde le résultat (nommé d'après l'exemple, par ex. `26000001CG00005_enrich.xml`) pour construire le mapping XSL dans la foulée.

---

## Règles \{#rules\}

L'étape **Règles** réunit deux listes, appliquées dans cet ordre au traitement du document :

1. **Activité et type** — donne au document une activité, un type ou les deux, d'après son contenu.
2. **Traitement : traiter comme un autre type, ou exclure** — oriente le document vers un autre type de document, ou l'enregistre seulement.

Les deux sont présentées en **tables de décision**, une ligne par règle dans l'ordre où NomaUBL les essaie : son nom, ses conditions sous forme de pastilles (*Quand (toutes vraies)*) et son résultat (*Alors*). La dernière ligne, *sinon*, indique ce qui vaut quand aucune règle ne s'applique — pour l'activité et le type, ce que lit l'*Identification*. Une ligne se déplace par glisser-déposer ; ouverte, elle permet de modifier son nom, ses conditions — un champ, un opérateur, une valeur — et son résultat. **+ Ajouter une règle** ajoute une ligne ; une règle sans condition ni résultat reste affichée avec la mention *non enregistrée tant qu'elle n'a pas une condition et un résultat*.

<svg viewBox="0 0 1320 686" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldrf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldrf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldrf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldrf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="592" rx="14" fill="url(#ldrf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur de documents</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment chaque type de document est lu et transformé en UBL.</text>
  <rect x="930" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="960.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#ldrf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="80" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="283.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="339" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Modèles de document  ›  </text>
  <text x="473.4" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="886" y="80" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="958" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="985.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="1019" y="80" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1049.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Spool XML → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 champs</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 sur 12 renseignés</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHISSEMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichissement</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 règle(s) · 1 trai…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 champs</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PDF lisible</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 champs</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVANCÉ</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="197" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACTIVITÉ ET TYPE</text>
  <text x="380.0" y="197" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">fixés par la première règle qui s'applique ; sinon ce que lit l'Identification</text>
  <rect x="953" y="185" width="113" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1009.5" y="199.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une règle</text>
  <text x="254" y="226" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Essayer sur un exemple</text>
  <rect x="374.88" y="214" width="103" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="426.38" y="227.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Un autre exemple ▾</text>
  <rect x="485.88" y="216" width="103" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="537.38" y="227.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <text x="254" y="252" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">donne</text>
  <rect x="289.2" y="241" width="228" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="403.2" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Activité MAGASINS · règle « Factures magasins »</text>
  <rect x="523.2" y="241" width="188" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="617.2" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Type FAC · règle « Factures magasins »</text>
  <rect x="240" y="266" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="450" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">QUAND (TOUTES VRAIES)</text>
  <text x="796" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ALORS</text>
  <text x="252" y="304" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="304" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="304" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Avoirs magasins</text>
  <rect x="450" y="294" width="153.36" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type JDE</text>
  <text x="501.4" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">dans la liste</text>
  <text x="563.64" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RM, RC</text>
  <rect x="607.36" y="294" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="615.36" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Société</text>
  <text x="653.96" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="662.96" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="304" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="304" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="796" y="316" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">AV</text>
  <text x="1030" y="304" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="304" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="328" x2="1080" y2="328" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="328" width="840" height="40" rx="0" fill="rgba(50,215,75,0.09)" stroke="rgba(50,215,75,0.0)" strokeWidth="0"/>
  <rect x="240" y="328" width="3" height="40" fill="#4ade80"/>
  <text x="252" y="344" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="344" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="292" y="344" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Factures magasins</text>
  <rect x="292" y="351" width="101" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="342.5" y="361.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">gagne sur l'exemple</text>
  <rect x="450" y="334" width="132.88" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type JDE</text>
  <text x="501.4" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">dans la liste</text>
  <text x="563.64" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RI</text>
  <rect x="586.88" y="334" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="594.88" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Société</text>
  <text x="633.48" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="642.48" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="344" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="344" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="796" y="356" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="356" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">FAC</text>
  <text x="1030" y="344" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="368" x2="1080" y2="368" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="384" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="384" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="292" y="384" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Centrale</text>
  <rect x="450" y="374" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="386" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Société</text>
  <text x="496.6" y="386" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="505.6" y="386" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00002</text>
  <text x="796" y="384" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="384" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">CENTRALE</text>
  <text x="796" y="396" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="396" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">FAC</text>
  <text x="1030" y="384" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="384" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="408" x2="1080" y2="408" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="450" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">aucune règle ne s'applique</text>
  <text x="796" y="424" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="424" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">MAGASINS (fixe)</text>
  <text x="796" y="436" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="436" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">FAC (fixe)</text>
  <rect x="240" y="176" width="840" height="268" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="479" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRAITEMENT</text>
  <text x="338.0" y="479" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">traiter comme un autre type de document, ou exclure — la première règle qui s'applique</text>
  <rect x="953" y="467" width="113" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1009.5" y="481.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une règle</text>
  <rect x="240" y="492" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="450" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">QUAND (TOUTES VRAIES)</text>
  <text x="796" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ALORS</text>
  <text x="252" y="530" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="530" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="530" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Clients internes</text>
  <rect x="450" y="520" width="138.64" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="532" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Client</text>
  <text x="491.8" y="532" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">dans la liste</text>
  <text x="554.04" y="532" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">99999</text>
  <text x="796" y="530" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">Exclure (enregistré seulement,</text>
  <text x="796" y="542" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">jamais envoyé)</text>
  <text x="1030" y="530" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="530" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="554" x2="1080" y2="554" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="450" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">aucune règle ne s'applique</text>
  <text x="796" y="570" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">→ Traiter comme le type de traitement</text>
  <text x="796" y="582" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">lu (Routing)</text>
  <rect x="240" y="458" width="840" height="132" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <rect x="16" y="279" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="294" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Table de décision</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la première qui s'applique l'emporte ;</text>
  <text x="26" y="319" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ligne se déplace en la glissant</text>
  <line x1="206" y1="301.0" x2="249" y2="301" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="16" y="342.5" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="357.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La règle gagnante signalée</text>
  <text x="26" y="370.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">celle qui l'emporte sur l'exemple</text>
  <line x1="206" y1="358.5" x2="289" y2="358.5" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="16" y="454" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Traitement</text>
  <text x="26" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">traiter comme un autre type, ou</text>
  <text x="26" y="494" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">exclure (enregistré, jamais envoyé)</text>
  <line x1="206" y1="476.0" x2="240" y2="476" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="1114" y="214" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Essayer sur un exemple</text>
  <text x="1124" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">XML, fichier du serveur ou PDF ;</text>
  <text x="1124" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL essaie les règles modifiées</text>
  <line x1="1114" y1="236.0" x2="590.88" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="1114" y="399" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="414" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sinon</text>
  <text x="1124" y="427" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucune règle ne s'applique : ce</text>
  <text x="1124" y="439" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">que lit l'Identification</text>
  <line x1="1114" y1="421.0" x2="946" y2="421" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="640" y="624" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="650" y="639" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions en pastilles</text>
  <text x="650" y="652" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un champ, un opérateur, une valeur —</text>
  <text x="650" y="664" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">toutes doivent être vraies</text>
  <line x1="750.0" y1="624" x2="574.64" y2="537" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
</svg>

### Activité et type par règle \{#activity-and-type-rules\}

Un même modèle de document reçoit souvent des documents qui n'appartiennent pas tous à la même activité. Cas typique : un spool qui **mélange factures B2B et B2C** ; les ventes des magasins doivent être classées sous l'activité *Magasins* avec le type `B2C`, la facturation centrale sous *Centrale* avec le type `B2B`. Plutôt qu'un modèle par cas, les règles lisent chaque document et fixent son activité et son type.

Une règle porte un nom (repris dans le journal de traitement), une ou plusieurs conditions (toutes requises) et un résultat :

| Résultat | Description |
|---|---|
| **Activité** | Un code d'activité de la liste [`list-activite`](../configuration/custom-lists.md), ou un code saisi (10 caractères au plus). `— inchangé —` laisse l'activité telle quelle. |
| **Type** | Le type de document, saisi librement (20 caractères au plus). Vide = inchangé. |

Une règle demande au moins une condition et une activité ou un type : une règle sans résultat n'est pas enregistrée (l'éditeur le signale).

#### Ordre de lecture

- Les règles se lisent **de haut en bas** ; un glisser-déposer change leur ordre. La première règle qui correspond **et donne une activité** fixe l'activité ; la première qui correspond **et donne un type** fixe le type — une règle peut ainsi fixer l'activité et une autre, plus bas, le type.
- **Sans correspondance**, le document conserve l'activité et le type de son étape [Identification](#identification) (balise lue dans le spool, ou valeur par défaut).
- Les règles s'appliquent **au traitement du document**, dans les deux pipelines : spool (XML, PDF, connecteur) et UBL. Les valeurs obtenues sont écrites dans la ligne de suivi du document (`F564230`).
- Un **enregistrement manuel** — depuis la fenêtre de la facture ou celle du document — ne les applique jamais : l'activité et le type enregistrés restent inchangés.
- Les [règles de traitement](#regles-de-traitement) ci-dessous sont évaluées ensuite : elles peuvent donc tester l'activité fixée par une règle.

#### Conditions

Les champs proposés dépendent de la source :

| Source | Champs |
|---|---|
| **XML, PDF, connecteur** | Type de document JDE (typeJDE), Société (societeJDE), Montant de la facture (montant), Numéro de client (numClient), Numéro de document, **Élément du document…** — n'importe quel élément du spool, par son nom ou par un chemin. |
| **UBL** | Identifiant d'immatriculation légale du vendeur, Identifiant TVA du vendeur, Identifiant d'immatriculation légale de l'acheteur, Code pays de l'acheteur, Code du type de facture, Code du type d'avoir, Code de la devise de la facture, Référence de l'acheteur, **Autre élément de l'UBL…** — n'importe quel élément, sous forme de chemin de noms d'éléments (préfixes ignorés, par ex. `AccountingCustomerParty/Party/PartyName/Name`). |

Les opérateurs sont ceux des règles de traitement : dans la liste / hors de la liste (`A, B`), `=`, `≠`, nul ou vide, non nul, `<`, `>`, vide, non vide, correspond à une regex. Un élément du document se saisit par son nom ou par son chemin.

#### Essayer sur un exemple \{#try-on-a-sample\}

**Essayer sur un exemple** — un XML de cet ordinateur, un fichier du serveur de NomaUBL ou un PDF — lance l'essai des règles par NomaUBL, telles qu'elles sont en cours de modification, enregistrées ou non, et le relance à chaque changement : pour un spool, sur le premier élément de la *Clé d'éclatement* du document ; pour un UBL, sur la facture elle-même. La ligne de la règle qui s'applique est marquée *gagne sur l’exemple*, et le tableau indique ce que donne l'exemple — l'activité et le type, chacun avec la règle qui le fixe (`Magasins · règle « Ventes magasins »`), ou *aucune règle ne le fixe*. Rien n'est écrit.

:::info[Type du document et type de transaction]
Le type donné par une règle est le **Type** de l'étape *Identification*. Le type de transaction qui pilote la validation et l'envoi (B2B, B2C, B2BINT… — voir [Types de documents](../configuration/system/document-types.md)) est lu dans la balise *Type de traitement*, ou fixé par une règle de traitement *Traiter comme le type de document* ci-dessous.
:::

### Règles de traitement \{#regles-de-traitement\}

La liste **Traitement : traiter comme un autre type, ou exclure** oriente les documents du flux XML **avant toute génération**. Chaque règle associe une ou plusieurs conditions sur le document à un résultat. Les règles sont évaluées pour chaque document une fois son type de document déterminé, **dans l'ordre — la première qui correspond l'emporte** ; sans règle correspondante, le traitement est normal. Elles s'appliquent à tous les chemins d'entrée XML : planificateur, [dossiers surveillés](./watched-folders.md), *process*, *fetch-single* et *Fetch Input*. La liste n'apparaît pas pour une source UBL : le type de transaction d'un document UBL figure déjà dans le document.

| Résultat | Effet |
|---|---|
| **Traiter comme le type de document** | Le document poursuit son traitement sous le [type de document](../configuration/system/document-types.md) choisi, avec les réglages d'envoi / validation / mode / conservation de ce type — par exemple une gratuité à montant nul orientée vers `ARCHIVEONLY`. Le document porte aussi ce type comme type de transaction dans l'UBL (la note de routage `#BAR#` / `#ADN#`) : la colonne **Type doc.** des listes, les statistiques, le type et l'indicateur d'archivage seul transmis à la plateforme, les contrôles du secteur public et l'[e-reporting](../application/ereporting.md) suivent la règle. Une règle qui fait passer des factures B2C ou B2B international sous un autre type les sort de la déclaration d'e-reporting. |
| **Exclure (enregistrer seulement)** | Le document est seulement enregistré : sa source est archivée et son en-tête conservé, avec le statut **Exclue par règle** (`9914`, le message reprenant le nom de la règle) et un événement de cycle de vie. Il apparaît dans la liste des factures et est compté par les contrôles d'intégrité, mais il n'est jamais validé, produit ni envoyé. |

**Conditions** — toutes les conditions d'une règle doivent être remplies. Champs : type de document JDE, type de document déterminé, type de traitement (valeur brute du spool), montant de la facture, société, code activité, type pièce, numéro client, numéro de document, ou **XPath sur le document…**. Opérateurs : dans la liste / hors de la liste (`RM, RX`), `=`, `≠`, nul ou vide, non nul, `<`, `>`, vide, non vide, correspond à une regex. Un glisser-déposer change l'ordre des règles ; le nom de la règle apparaît dans le journal et dans le message de statut.

**XPath sur le document…** accepte un nom d'élément ou un chemin, lu à partir de l'élément racine du document (l'élément de la *Clé d'éclatement*) :

- un nom seul (`Code_Nature_ID12`) désigne le premier élément de ce nom, où qu'il se trouve dans le document ;
- un chemin (`Invoice_Header/Document_Type`), un prédicat ou un attribut est évalué comme un XPath à partir de la racine du document ; un chemin qui commence par le nom de la racine est lu à partir d'elle aussi ;
- un chemin qui ne trouve rien se rabat sur son **dernier nom d'élément**, recherché dans tout le document.

---

## UBL \{#ubl\}

Cette étape règle la chaîne XSL qui produit l'UBL 2.1 et la manière de le valider. Plusieurs champs (XSL, RTF) ne servent que sur le pipeline XML.

### Transformation XSL

| Champ | Valeurs | Description |
|---|---|---|
| **Transformer** | `Y` / `N` | Active ou non la chaîne de transformation XSL avant la génération UBL. |
| **Prétraitement XSL** | chemin | XSL optionnelle appliquée avant l'indexation, par exemple pour normaliser le XML source brut (JD Edwards, SAP, NetSuite, ERP personnalisé…). Elle doit **supporter un second passage** : un retraitement rejoue la source archivée, qui l'a déjà traversée — chaque élément ajouté par la XSL doit être protégé par `not(...)` pour qu'un second passage n'ajoute rien. |
| **Indexation XSL** | chemin | XSL qui produit l'indexation / les métadonnées du document : un fichier XML associé au PDF généré, utilisé pour l'indexation. |
| **Modèle RTF** | chemin | Modèle RTF utilisé par BI Publisher pour produire le PDF lisible. Un document sans modèle RTF, traité sans mode défini nulle part, produit uniquement son UBL. |

### Réglages UBL \{#ubl-settings\}

| Champ | Valeurs | Description |
|---|---|---|
| **XSLT UBL** | chemin | Transformation XSL du XML source vers l'**UBL 2.1**. Le placeholder `%APP_HOME%` est remplacé par la racine d'installation de NomaUBL. Le nom du fichier est le résumé affiché sur l'étape *UBL*. |
| **Inverser le signe** | `N – Non` (défaut) / `Avoirs seulement` / `Tous les documents` | Inverse le signe des montants lus dans la source : montants nets de ligne, totaux du document, montants payés d'avance et d'arrondi, TVA totale et chaque ligne du récapitulatif TVA. Le prix unitaire est toujours émis en positif, les remises et charges sont lues en valeur absolue, et la quantité prend le signe du montant de sa ligne. *Avoirs seulement* s'applique aux documents résolus en `381`, `396`, `261`, `262`, `502` ou `503`. Un spool qui imprime un avoir avec des montants négatifs donne ainsi l'avoir (CreditNote) positif attendu par la norme, sans modifier la XSL du document. |
| **Schematron propre** | chemin(s) | Une ou plusieurs feuilles Schematron **précompilées** (`.xsl`, séparées par des virgules, `%APP_HOME%` / `%ENV%` acceptés) qui portent les règles propres au client — une classification obligatoire, un format de référence acheteur… Elles s'exécutent **après** les packs standard, sur ce modèle uniquement : les règles client ne touchent jamais aux packs livrés que la mise à niveau rafraîchit. Une feuille est chargée une fois par horodatage de fichier : un fichier modifié est pris en compte à la validation suivante, sans redémarrage. Les anomalies arrivent dans les erreurs de validation sous une source courte tirée du nom de fichier (`BR-ACME-rules.xsl` → `ACME`) ; un fichier absent ou invalide est signalé en erreur sur la facture. Le traitement par lot et unitaire, le bouton *Valider* et l'API de validation en tiennent tous compte. |
| **Jeu de règles** | *(vide = déduit)* / `EN 16931 basique` / `EN 16931` / `France étendu (CTC)` | La norme selon laquelle le document est produit : les contrôles de validation et les champs obligatoires affichés dans l'onglet de mapping de l'éditeur XSL viennent de ce jeu. Vide conserve le choix déduit de l'identifiant de personnalisation des valeurs UBL par défaut. Voir [Jeux de règles](../ubl-tools/rule-sets.md). |
| **Post-transformation** | chemin | Feuille appliquée à l'UBL validé pour écrire une autre syntaxe à côté de lui — par exemple la feuille livrée `ubl-to-cii.xsl` (UBL vers CII D16B). Vide = aucune. Voir [Post-transformation](../ubl-tools/post-transform.md). |
| **Sortie de la post-transformation** | suffixe, défaut `-cii.xml` | Remplace le `.xml` du nom du fichier UBL ; le téléchargement depuis les fenêtres de la facture et du document reprend ce nom. |
| **Nom de la post-transformation** | texte | Nom court de la syntaxe produite sur les boutons de téléchargement (`CII` → *Télécharger CII*). Le connecteur de la plateforme peut envoyer le fichier converti avec `{{derivedContent}}` / `{{derivedFilePath}}`. |

---

## Sortie \{#output\}

Cette étape règle ce qui accompagne l'UBL — PDF principal, copie lisible, pièces jointes complémentaires — et la possibilité de retraiter une facture.

### Pièces jointes et retraitement

| Champ | Valeurs | Description |
|---|---|---|
| **Pièce jointe** | `— Aucune` / `create` / `attach` / `generate` | Comment le PDF principal est associé à l'UBL. `create` = rendu via RTF / BI Publisher puis incorporé. `attach` = réutiliser un PDF déjà présent dans le répertoire d'entrée. `generate` = rendre le PDF avec le [concepteur de modèle PDF](./pdf-templates.md) et l'attacher en **PJA** (`cac:AdditionalDocumentReference`) — à utiliser quand le PDF conçu n'est pas une copie lisible conforme. Vide = aucun PDF. Indépendante de **LISIBLE** ci-dessous. Pour une source PDF, `source` joint le PDF d'entrée lui-même en **PJA** — avec *Découpage des factures*, seulement les pages de la facture. |
| **LISIBLE** | `Y` / `N` / `source` | Quand `Y`, rendre un PDF lisible depuis l'UBL via le modèle PDF résolu et l'incorporer comme copie LISIBLE (`cbc:ID="LISIBLE"`). Indépendant de *Pièce jointe* — les deux peuvent être actifs. Pour une source PDF, `source` incorpore le PDF d'entrée comme copie LISIBLE au lieu d'un PDF généré — avec *Découpage des factures*, seulement les pages de la facture. Le PDF d'entrée n'est pas conservé après traitement : un retraitement complet ne peut donc pas l'incorporer de nouveau. |
| **Permettre le retraitement** | `Y` / `N` (défaut `N`) | Quand `Y`, les factures produites depuis ce modèle peuvent être **retraitées** — reconstruites à partir de la source archivée lors du premier traitement (XML source, ou XML issu d'une source PDF) — quand elles ont été **déposées sans être transmises** (statut 200, motif `NON_TRANSMISE`). Le retraitement régénère la facture électronique, le PDF et le XML, conserve le statut courant de la facture, inscrit une entrée *Retraitement* dans son historique et ne renvoie jamais rien à la plateforme ; chaque facture n'est retraitée qu'une fois. Sources XML et PDF. Se déclenche depuis la [liste des factures](../application/invoices.md#reprocess), le [Tableau de bord IT](../application/tech-dashboard.md#to-reprocess) ou la ligne de commande ; l'ensemble des conditions figure dans les [règles de retraitement](../application/invoices.md#resend-reprocess-rules). |
| **Permettre le retraitement complet** | `Y` / `N` (défaut `N`) | Quand `Y`, une facture en *Échec de validation* (`9905`) peut être **retraitée en totalité** depuis sa source archivée, une fois les données corrigées dans le système source : l'enrichissement est interrogé de nouveau, l'UBL régénéré, validé et envoyé à la PA selon les réglages du modèle et du type de document. L'historique des statuts est conservé et un marqueur de retraitement ouvre un nouveau cycle. Sources XML et PDF. Se déclenche depuis la fenêtre facture (bouton *Retraiter* sur une `9905`), la [liste des factures](../application/invoices.md#reprocess), le [Tableau de bord IT](../application/tech-dashboard.md#to-reprocess-full), l'API (`kind: "full"`) ou `-reprocess --full`. |

### Modèle PDF

Le groupe **Modèle PDF** désigne la **mise en page PDF** appliquée au rendu de ce document. Les mises en page sont des ressources partageables, éditées sur la page dédiée [Modèles PDF](./pdf-templates.md) ; ce champ en référence une simplement **par son nom**, via la propriété `pdfTemplate` du modèle.

| Champ | Description |
|---|---|
| **Modèle** | Liste déroulante qui regroupe toutes les mises en page enregistrées (les ressources `pdf-template` issues de *Modèles PDF*) et les deux mises en page livrées `built-in` (classique) et `built-in-modern` (style moderne). Laisser vide pour utiliser le défaut global (`global.defaultPdfTemplate`) ; champ vide et défaut global vide ramènent à `built-in`. |

La chaîne de résolution au moment du rendu se lit donc : ce champ → `global.defaultPdfTemplate` → `built-in`. Chaque facture enregistrée porte le nom du document dans `F564231.UHTMPL`, ce qui permet au générateur PDF de la produire de nouveau à la demande avec la mise en page active pour ce document.

:::tip[Édition de la mise en page]
L'éditeur visuel — les sections dans l'ordre d'impression, le vrai PDF au centre, les blocs — se trouve sur la page [Paramétrage → Documents → Modèles PDF](./pdf-templates.md). Y créer ou affiner une mise en page une seule fois, puis revenir ici pour y rattacher le document. Une même mise en page peut servir plusieurs documents.
:::

### Pièces jointes complémentaires \{#additional-attachments\}

En plus du PDF lisible principal, un type de document peut joindre **d'autres fichiers à l'UBL** — un bon de livraison, un bon de commande, un RIB, une annexe. Une ligne par fichier :

| Champ | Description |
|---|---|
| **Code** | Code métier de la pièce jointe, choisi dans une liste déroulante (bon de livraison, bon de commande, RIB, annexe…). Il identifie le fichier dans l'UBL, pour que le destinataire sache à quoi correspond chaque pièce jointe. |
| **Chemin** | Où lire le fichier. Accepte les variables de chemin `%APP_HOME%`, `%ENV%`, `%DOCNAME%`, `%KCO%`, `%DOC%`, `%DCT%` ainsi que tout jeton `{{…}}` du catalogue de facture : le chemin est alors calculé pour chaque facture — par ex. `%APP_HOME%/cgv/CGV_{{kco}}.pdf`. Une accolade simple `{…}` lit une valeur du spool source, par ex. `%APP_HOME%/pj/{Attachment_ID}.pdf`. |

Un placeholder à accolade simple lit le spool comme le champ *XPath sur le document…* d'une [règle de traitement](#regles-de-traitement) : un nom d'élément, ou un chemin comme `{Invoice_Header/Attachment_ID}` lu à partir de la racine du document, avec repli sur son dernier nom d'élément si le chemin ne trouve rien.

Le champ chemin propose une liste filtrable et insère le jeton choisi à l'endroit du curseur — aussi bien les jetons du catalogue de facture (`{{kco}}`, `{{fedoc}}`, …) que les variables de chemin `%APP_HOME%`, `%ENV%`, `%PROCESS_HOME%` —, ce qui évite d'avoir à retenir leur écriture exacte. **Ajouter une pièce jointe** crée une nouvelle ligne.

:::info[Les modèles source UBL embarquent aussi les pièces jointes]
Un modèle en *Source = UBL* embarque les mêmes PDF que le flux XML — après validation et avant l'insertion en base, pour que l'UBL stocké corresponde à ce qui est envoyé à la PA :

- **Pièce jointe `attach`** embarque un PDF voisin depuis le répertoire d'entrée sous `cbc:ID="PJA"`.
- **Le PDF lisible (`lisible`)** est rendu directement depuis l'UBL lu par le moteur PDF et embarqué sous `cbc:ID="LISIBLE"` (DocumentTypeCode 916).
- **Les pièces jointes complémentaires** sont traitées exactement comme ci-dessus ; les jetons de chemin sont résolus facture par facture.

`attachment=create` n'est pas pris en charge en source UBL — il exige un rendu BI Publisher depuis un XML source, qu'un fichier UBL n'a pas. Utiliser `attach` ou `lisible` à la place.
:::

### Clé d'absence de données et langue

| Champ | Description |
|---|---|
| **Clé d'absence de données** | Nom d'un élément XML qui **doit exister** dans le spool. S'il est absent, NomaUBL considère le document comme vide et l'ignore. Utile pour écarter les sections de spool qui ne correspondent pas à de vraies factures. |
| **Langue et région** | Langue et pays utilisés pour rendre le PDF (par ex. `en_US`, `fr_FR`). N'affecte que le format des dates et des nombres dans le PDF. |

---

## Avancé \{#advanced\}

| Champ | Description |
|---|---|
| **Nombre de processeurs** | Nombre de fils de traitement parallèles utilisés par la chaîne de traitement pour ce type de document. L'augmenter accélère le traitement des spools volumineux ; le diminuer soulage un hôte à court de mémoire. Valeur par défaut : `4`. |

---

## Conseils & bonnes pratiques

- **Suivre les étapes de gauche à droite.** Elles reprennent l'ordre d'un traitement ; une étape signalée indique la valeur qui manque encore.
- **Toujours définir des valeurs par défaut** sur les champs « Identification du document » — elles couvrent les variations de spool où une balise manque ponctuellement.
- **Un seul modèle pour un spool mixte.** Quand un spool mélange documents B2B et B2C, ou plusieurs activités, fixer l'activité et le type par [règles](#activity-and-type-rules) plutôt que de dupliquer le modèle, et les vérifier avec *Essayer sur un exemple*.
- **Pour les sources UBL, utiliser *Proposer*** pour amorcer l'expression régulière — l'assistant gère les cas courants (chiffres seuls, lettres + chiffres, chiffres + lettres + chiffres). Ajustement manuel uniquement quand le format est inhabituel.
- **Laisser Type de traitement vide** sauf besoin de remplacer la valeur par défaut du type de document ; la configuration reste ainsi en un seul endroit.
- Pour un nouveau type de document, **commencer par charger un exemple**, régler *Source* et *Identification* en choisissant ses éléments, puis tester sur quelques documents avant d'affiner la chaîne XSL de l'étape *UBL*.
- La **clé d'éclatement est le champ XML le plus critique** — une valeur erronée produit soit un document géant unique, soit aucun document.
- **Éditer la mise en page PDF sur sa page dédiée.** [Modèles PDF](./pdf-templates.md) accueille l'éditeur visuel et le vrai PDF ; l'étape *Sortie* permet uniquement de la sélectionner. Partager une même mise en page entre plusieurs documents évite d'éditer N copies dès qu'une mention légale ou un jeu de colonnes évolue.
