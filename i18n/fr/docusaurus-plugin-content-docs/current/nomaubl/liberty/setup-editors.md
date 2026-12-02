---
title: Éditeurs de paramétrage et traitement dans Liberty
description: "NomaUBL dans Liberty — les éditeurs du dossier Paramétrage (éditeur de documents avec ses règles en tables de décision et son identification en un seul tableau, éditeur XSL en trois étapes Modifier / Valider / Résultat, PDF vers XML, valeurs UBL par défaut, modèles PDF, actions, versions des fichiers, promotion) et les pages du dossier Traitement (Traiter, Extraire et traiter, Valider uniquement, Extraction) : ce que Liberty ajoute aux éditeurs de NomaUBL."
keywords: [NomaUBL, Liberty, éditeur de documents, modèles de document, éditeur XSL, mapping, mapping par IA, PDF vers XML, valeurs UBL par défaut, modèles PDF, actions, versions des fichiers, promotion, traitement, valider uniquement, extraction, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Éditeurs de paramétrage et traitement dans Liberty

Le dossier **Paramétrage** de l'application NomaUBL dans Liberty regroupe les éditeurs qui décident comment un document devient une facture — éditeur de documents, éditeur XSL, valeurs UBL par défaut, PDF vers XML, modèles PDF, actions —, les outils qui transfèrent une configuration (versions des fichiers, promotion) et les pages Sécurité et Paramètres ([Paramètres et sécurité](./settings-and-security.md)). Le dossier **Traitement** fait passer un document par tout cela à la main.

Chaque éditeur lit et écrit par l'intermédiaire de NomaUBL : le sens d'un paramètre, la façon d'écrire une feuille de style ou une mise en page sont déterminés par le code de NomaUBL. Un document paramétré dans Liberty contient donc exactement ce qu'écrirait la page de NomaUBL. Les pages de NomaUBL décrivent chaque champ ; cette page décrit ce que Liberty présente autrement ou ajoute.

Tous les éditeurs de cette page suivent les mêmes conventions : **Annuler** et **Enregistrer** dans l'en-tête de la page, un champ modifié depuis le dernier enregistrement signalé, sa valeur par défaut rappelée en dessous, et une confirmation avant d'ouvrir un autre fichier ou de quitter la page avec des modifications non enregistrées.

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
  <text x="456" y="134" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHMENT</text>
  <text x="456" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2 enrichment ru…</text>
  <rect x="552" y="118" width="98" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="560" y="134" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RULES</text>
  <text x="560" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">3 règle(s) · 1 …</text>
  <rect x="656" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="664" y="134" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="664" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <rect x="760" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="768" y="134" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OUTPUT</text>
  <text x="768" y="150" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">PDF lisible</text>
  <rect x="864" y="118" width="98" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="872" y="134" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADVANCED</text>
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

## Éditeur de documents \{#document-editor\}

**Paramétrage → Éditeur de documents** — l'éditeur [Documents](../management/documents.md) de NomaUBL — s'ouvre sur **la liste des documents**, une ligne chacun : son nom et sa description, ce qu'il **Lit** (*Spool XML*, *PDF texte*, *UBL*, *Connecteur*), son **Sens** (*↑ Émis*, *↓ Reçu*), son **Mapping**, ce par quoi il est **Découpé** (la clé d'éclatement) et ce qu'il **Ajoute** (pré-transformation, mise en page RTF, PDF lisible, pièce jointe, modèle PDF, règles, traitement, enrichissement). Quelques lettres retrouvent un document, un mapping ou une clé d'éclatement ; des pastilles filtrent sur ce qu'il lit et sur son sens. **+ Nouveau document** et **Importer** se trouvent au-dessus de la liste.

Un document s'ouvre avec une barre — **← Paramètres**, *Modèles de document › nom*, **Exporter**, **Copier**, **Retirer** —, sa **Description** (affichée sous son nom dans la liste, modifiable à tout moment) et **les étapes de NomaUBL** en bandeau : *Source*, *Identification*, *Enrichment*, *Rules*, *UBL*, *Output*, *Advanced*, chacune résumant son contenu (*10 sur 12 renseignés*, *3 règle(s) · 1 traitement*…). Chaque formulaire se lit de haut en bas, un champ par ligne : libellé, aide et clé à gauche, contrôle à droite. Seules les clés modifiées sont enregistrées.

### Identification en un seul tableau \{#identification\}

L'étape *Identification* présente ce qui alimente F564230 pour chaque document dans **un seul tableau**, une ligne par champ (activité, type, numéro, type et société du document, client, montant, dates, routage, bureau, type de traitement) :

| Colonne | Contenu |
|---|---|
| **Champ** | Le champ d'identification |
| **Lu depuis** | *Le document*, *Valeur fixe* ou *Aucun* |
| **Élément ou valeur** | L'élément lu — choisi parmi les règles du PDF et les éléments lus par les autres champs, ou saisi — ou la valeur fixe |
| **Règle qui le lit dans le PDF** | La règle PDF qui produit l'élément |

**+ une valeur s'il ne donne rien** ajoute la valeur retenue quand l'élément est vide, comme NomaUBL lit un champ. Toutes les valeurs fixes se modifient ici, y compris celles que l'éditeur de NomaUBL n'affiche pas. L'activité et le type indiquent combien de règles de l'étape *Rules* les fixent (*n règle(s) le décident ›*). Un exemple chargé à côté du tableau propose ses éléments : cliquer la ligne d'un champ, puis un élément. **Le régler depuis un PDF** ouvre [PDF vers XML](#pdf-to-xml) sur le document.

### Règles en tables de décision \{#rules\}

L'étape *Rules* présente les [règles](../management/documents.md#rules) de NomaUBL sous forme de deux **tables de décision**, une ligne par règle dans l'ordre où NomaUBL les essaie — la première qui s'applique l'emporte, une ligne se déplace par glisser-déposer :

- **Activité et type** — ce que fixe chaque règle ; la dernière ligne, *sinon*, indique ce qui vaut quand aucune règle ne s'applique (ce que lit l'*Identification*) ;
- **Traitement** — *Traiter comme* un autre type de document, ou *Exclure (enregistré seulement, jamais envoyé)*.

Chaque ligne affiche son nom, ses conditions sous forme de pastilles et son résultat. Ouverte, elle permet de modifier ses conditions — un champ (type de document JDE, société, montant de la facture, numéro client, numéro du document, élément du document…), un opérateur (*dans la liste*, *hors de la liste*, `=`, `≠`, `<`, `>`, *est vide*, *correspond à*…) et une valeur — ainsi que son résultat. Une règle sans condition ni résultat reste affichée avec la mention *non enregistrée tant qu'elle n'a pas une condition et un résultat*.

**Essayer sur un exemple** — un XML de cet ordinateur, un fichier du serveur de NomaUBL ou un PDF — lance l'essai des règles par NomaUBL, telles qu'elles sont en cours de modification, et signale la règle qui l'emporte.

### Enrichissement, identifiant UBL, import et export \{#enrichment\}

- **Enrichissement** : les règles forment une liste. Partout où NomaUBL dispose d'une liste, l'éditeur la propose : **Point d'accès** ou **Requête** d'une règle ou d'un document connecteur parmi ceux du connecteur, paramètres d'un document connecteur à raison d'une ligne par paramètre de l'appel choisi, jeu de règles parmi ceux de NomaUBL, pièces jointes supplémentaires en lignes (un code, un chemin).
- **Essai à blanc** exécute les règles d'enrichissement en cours de modification sur un spool d'exemple (un XML, un fichier du serveur, un PDF ou un document connecteur) avec les connecteurs réels ; le XML enrichi s'affiche avec le bilan et les avertissements de NomaUBL, et se télécharge. Rien n'est enregistré.
- **Modèle d'identifiant UBL** : à côté du champ, **Exemple de cbc:ID**, **Proposer** (déduit le modèle d'un numéro d'exemple) et **Tester** (applique le modèle et les valeurs par défaut à l'exemple).
- **Exporter** télécharge le document enregistré au format `.json` (comme l'exporte NomaUBL) ; **Importer** lit un document exporté depuis NomaUBL ou Liberty — créé, ou remplaçant après confirmation le document du même nom.

---

## Éditeur XSL \{#xsl-editor\}

**Paramétrage → Éditeur XSL** — l'[Éditeur XSL](../ubl-tools/xsl-editor.md) de NomaUBL — modifie le mapping d'un document. La barre propose **Mapping** (une feuille de style du dossier de NomaUBL), **+ Nouvelle transformation** (un mapping créé à partir du modèle de NomaUBL), **Exemple** et, une fois l'exemple chargé, **Traité comme**. L'éditeur fonctionne en trois étapes : **Modifier**, **Valider**, **Résultat**.

### Modifier \{#xsl-edit\}

- les **groupes** du mapping à gauche, chacun avec sa part déjà renseignée ;
- au centre, les **champs** du groupe choisi : ce que contient chacun, son terme métier (BT), son chemin et ce que ce chemin lit dans l'exemple — le premier de combien quand l'élément se répète ;
- à droite, l'**arbre de l'exemple** : un clic écrit son chemin dans le champ choisi ; hors du groupe du champ, le chemin remonte avec `../`, un élément répété en dessous est pris avec `//` ;
- **Champs** ou **Feuille de style** : la feuille de style entière dans l'éditeur de code, une valeur modifiée à cet endroit étant enregistrée telle quelle.

**ƒx**, à côté d'un champ, ouvre sa valeur **partie par partie** : un élément, un texte fixe, une somme de montants, assemblés comme NomaUBL les assemble (deux éléments séparés par une espace, un texte placé entre eux la remplaçant), chaque partie indiquant ce qu'elle lit et se déplaçant par glisser-déposer. Une valeur que NomaUBL lirait d'un seul tenant est signalée, et ƒx la réécrit en parties. Les valeurs répétées — identifiants et leur schéma, pièces jointes, propriétés d'article, classifications — sont des **valeurs structurées** présentées en cartes, avec leurs conditions (*Seulement si*).

Le **Jeu de règles** choisi affiche *Obligatoires m / n renseignés* et filtre les champs (*Tous*, *Obligatoires et conditionnels*, *Obligatoires manquants*, *Montrer les champs hors du jeu*). **Mapper avec l'IA** lit l'exemple et propose des chemins, chacun marqué *nouveau*, *modifié*, *remplace*, *absent de l'exemple* ou *expression* ; cocher ceux à garder, puis **Accepter les n cochées**, et les vérifier avant **Enregistrer**.

### Exemple et « Traité comme » \{#xsl-sample\}

**Charger un exemple** propose quatre sources : **Un fichier XML de cet ordinateur**, **Un fichier du serveur de NomaUBL**, **Un PDF, lu avec les règles de son document** (un PDF texte, ou un PDF JD Edwards lu par le convertisseur de NomaUBL avec le manifeste du dossier surveillé par le document et sa clé de facture) et **La réponse d'un connecteur** (l'appel source d'un document, avec ses paramètres — rien n'est traité ni enregistré).

Un même mapping peut servir plusieurs documents, chacun avec sa pré-transformation ou sans. **Traité comme** désigne le document dont le contrôle reproduit le traitement : sa pré-transformation est appliquée à l'exemple avant le mapping, et ses propres règles valident l'UBL ; *— le mapping seul —* contrôle sans. Avec une pré-transformation, les chemins choisis et les valeurs affichées proviennent de l'exemple après celle-ci (*XML lu*).

Un exemple qui contient **plusieurs factures** est découpé comme le ferait un traitement — par la clé d'éclatement du document, à défaut par l'élément racine du mapping — et les étapes Valider et Résultat portent sur une facture à la fois (*Facture n de N*).

### Valider et Résultat \{#xsl-validate\}

**Valider** lance le contrôle de NomaUBL sur les valeurs en cours de modification, avant enregistrement : d'abord les champs obligatoires sans source, puis l'exemple transformé et validé. Chaque anomalie porte son BT, les champs qui l'alimentent et ce qu'ils lisent dans l'exemple ; **Ouvrir le champ ›** revient à l'étape Modifier sur ce champ, encadré. Le décompte par groupe du mapping ouvre le groupe. Quand les valeurs, le jeu de règles ou l'exemple changent, l'étape le signale et propose **Relancer**.

**Résultat** présente l'UBL produit par l'exemple **sous forme de facture** — vendeur, numéro et dates, références, acheteur, lignes, TVA et paiement, totaux, mentions — avec, à côté, les termes métier que contient l'UBL, consultables par recherche, les anomalies du contrôle en premier et en rouge ; un terme cliqué est encadré sur la facture. La vue XML et **Télécharger l'UBL** sont à portée de clic.

---

## PDF vers XML \{#pdf-to-xml\}

**Paramétrage → PDF vers XML** — la page [PDF vers XML](../processing/pdf-to-xml.md) de NomaUBL — règle la façon dont un PDF devient le XML lu par son mapping, en étapes : **Source** (le PDF, sa nature — *PDF texte* ou *PDF JD Edwards* —, le document dont les réglages s'appliquent), **Facture et clé**, **Identification**, **Lignes**, **Récap. TVA** et **Résultat** (les lignes de chaque facture rapprochées de son total).

Le tableau des lignes se règle un réglage à la fois : on choisit une carte — **En-tête du tableau**, **Fin des lignes**, **Lignes à ignorer**, l'en-tête, les colonnes et les taux du récapitulatif de TVA — et les lignes du PDF répondent pour elle seule (glisser sur les lignes d'en-tête, cliquer la ligne qui suit la dernière ligne de facture). Chaque ligne affiche, dans sa couleur, ce que les réglages en font (*En-tête*, *Ligne*, *Ignorée*, *Fin*…), et chaque choix est essayé aussitôt sur le PDF. Le PDF se consulte en **Lignes**, **Éléments**, **Le PDF** ou **XML**. **Enregistrer…** garde les réglages dans un document existant ou dans un nouveau document.

---

## Valeurs UBL par défaut \{#ubl-defaults\}

**Paramétrage → Valeurs UBL par défaut** — les [valeurs UBL par défaut](../ubl-tools/ubl-defaults/overview.md) de NomaUBL — modifie les valeurs sur lesquelles se replie toute transformation UBL (`ubl-defaults.xsl`) et les valeurs propres d'un document. **Édition** choisit les valeurs partagées ou un document. Les treize sections sont listées à gauche avec leur contenu — *En-tête*, *Schémas d'identifiants*, *Type de facture*, *Profil*, *Paiement*, *Unités*, *Devise*, *Type de document*, *TVA*, *Remises / frais*, *Ligne d'article*, *Fournisseurs*, *Mentions* —, la section choisie à côté : un champ par ligne, les correspondances en tableaux, les règles en table de décision dans leur ordre avec ce qui vaut *sinon*, les sociétés vendeuses en cartes à ordonner (la première fournit toute valeur absente chez une autre), les mentions légales générales ou propres à une société.

Sur un document, une section **Suit les valeurs partagées** (affichées en grisé) ou est surchargée (**Surcharger pour ce fichier**, **Retirer la surcharge**) ; la valeur partagée est rappelée à côté de chaque champ, signalée quand elle diffère.

Avant l'enregistrement, Liberty liste ce que NomaUBL ignorerait ou refuserait — une correspondance ou une règle à moitié remplie, un code en double, un SIREN, un SIRET ou un IBAN impossible, deux mentions du même type —, les sections concernées étant marquées en rouge. Le texte produit est relu avant l'envoi : rien n'est envoyé si une valeur ne se retrouve pas à la relecture.

---

## Modèles PDF \{#pdf-templates\}

**Paramétrage → Modèles PDF** — les [modèles PDF](../management/pdf-templates.md) de NomaUBL — modifie les mises en page du PDF lisible dans le concepteur de documents de Liberty, un modèle à la fois, en deux onglets :

- **Mise en page** : les réglages de toute la page dans un bandeau (**Style** classique ou moderne, **Couleur**, **Logo**, **Dates**, **Décimales** des montants, prix et quantités, suppression des zéros inutiles) ; les sections dans l'ordre d'impression, chacune indiquant ce qu'elle affiche, déplacées, ajoutées, retirées ; **le vrai PDF au centre** — la *Facture exemple*, *Une facture* ou *Mon UBL…*, en français ou en anglais —, une section choisie d'un clic dessus, ses options à côté. Un bloc se modifie tel qu'il s'imprime, avec les valeurs de la facture : des éléments ajoutés en langage courant (un libellé et une valeur, un texte avec des valeurs, une liste, une mention légale, une image, un trait, un espace) ou les blocs prêts à l'emploi de NomaUBL (coordonnées bancaires, conditions de paiement, livraison, attributs d'article), glissés sur un *+ ajouter ici* ; le mode avancé garde l'arbre des éléments et des chemins.
- **Textes imprimés** : chaque texte imprimé par le PDF, par partie, en anglais et en français, le texte par défaut affiché, une modification signalée et réversible, les textes d'un autre modèle copiables.

Les modèles propres à NomaUBL sont en lecture seule : les **Copier** pour les modifier. **En faire celui par défaut** et **Supprimer** s'appliquent aux modèles de l'installation.

---

## Actions \{#actions\}

**Paramétrage → Actions** — les [liaisons d'actions](../management/actions.md) de NomaUBL — modifie les boutons proposés sur une facture, chacun étant une suite d'appels. **Portée** choisit la portée par défaut (toutes les sociétés) ou celle d'une société, qui la remplace pour les factures de cette société. À gauche, les **Actions de la plateforme** (les sept de NomaUBL, liées ou non, avec les statuts où chacune est proposée) et les **Actions personnalisées** (**+ Action personnalisée**) ; rien n'est sélectionné à l'ouverture.

L'action choisie est dessinée **sous forme de suite** — le clic de l'utilisateur, puis chaque appel dans l'ordre —, l'appel choisi se modifiant en dessous : **Connecteur** (un connecteur API ou SQL de NomaUBL), **Point d'accès** ou **Requête**, **Paramètres** pré-remplis avec ceux de la cible et leurs valeurs par défaut (le bouton `{ }` insère un champ de la facture à la position du curseur ; un appel lit la réponse d'un appel précédent sous la forme `{call.N.field}`), **En cas d'échec** (*Arrêter la suite* ou *Continuer avec l'appel suivant*). Un appel incomplet est signalé et refusé à l'enregistrement. **Délier** retire tous les appels d'une action de la plateforme.

---

## Versions des fichiers \{#file-versions\}

**Paramétrage → Versions des fichiers** — les [versions de fichiers](../management/file-versions.md) de NomaUBL — présente les fichiers dont NomaUBL garde les versions sous forme d'**arborescence**, consultable par recherche, tous les dossiers repliés. L'historique du fichier choisi s'affiche à côté : le fichier **en service**, la version **framework** laissée par une mise à jour (à examiner et à fusionner), puis chaque version avec son origine, son auteur et son motif.

Deux lignes cochées se **comparent** côte à côte ; une version se **restaure** (après confirmation, le fichier courant étant gardé comme version) ou se télécharge ; un fichier texte se modifie directement (**Modifier le fichier en service**, **Enregistrer comme nouvelle version**) ou se remplace par **Envoyer une nouvelle version**. Le commentaire indique l'auteur dans Liberty. Le mode **Paquet** permet de cocher des fichiers ou des dossiers entiers pour les **Exporter** en ZIP, ou d'**Importer un ZIP…** après confirmation.

---

## Promotion \{#promotion\}

**Paramétrage → Promotion** — la [promotion](../management/promotion.md) de NomaUBL — transfère modèles, listes, tâches, connecteurs et paramètres vers une autre instance NomaUBL, selon trois modes :

- **Préparer et promouvoir** : les éléments par nature, retrouvés par quelques lettres, une nature cochée en entier ; ce que chaque élément emporte (les éléments qu'il cite, ses fichiers) est coché avec lui et signalé. À côté, la sélection, l'**Instance cible** (parmi les [cibles de promotion](./settings-and-security.md#lists-of-entries)), le traitement de ce que la cible possède déjà (*Remplacer par les miens*, *Garder les leurs, ajouter les nouveaux*) et un **Commentaire**. **Vérifier sur …** donne d'abord le plan de la cible — *nouveau*, *modifié*, *identique*, *ignoré*, *là-bas seulement*, les différences d'un élément modifié clé par clé —, sans rien écrire ; **Promouvoir** écrit ensuite, après confirmation. **Télécharger en paquet** enregistre la sélection.
- **Importer un paquet** : un paquet exporté par une autre instance, lu d'abord (son plan), appliqué après confirmation.
- **Historique** : chaque export, import et promotion avec son plan.

La page rappelle ce qui ne voyage jamais : mots de passe, secrets, jetons, clés d'API, licence, URL, hôtes, utilisateurs et paramètres propres à l'environnement.

---

## Traitement \{#processing\}

Le dossier **Traitement** lance les traitements de NomaUBL à la main, chaque tâche étant présentée en étapes ; NomaUBL répond une fois le travail terminé.

| Entrée | Étapes | Page de NomaUBL |
|---|---|---|
| **Traiter** | **Modèle**, **Fichier** (de cet ordinateur ou du serveur de NomaUBL) ou **Paramètres** de l'appel d'un connecteur, **Options** (mode, envoi à la plateforme, *Remplacer l'existant*, *Réparer*, *Durées*, *Valider seulement* sur un modèle UBL), **Résultat** | [Traitement de document](../processing/document.md) |
| **Extraire et traiter** | **Source** (*L'archive de NomaUBL*, *Le serveur JD Edwards*, *BI Publisher*), **Facture** (document, type et société, ou rapport, version et tâche), **Modèle**, **Options**, **Résultat** | [Extraction et traitement](../processing/extract-and-process.md) |
| **Valider uniquement** | **Quoi** (*Un UBL*, *Un XML source*, *Un PDF source* — texte ou JD Edwards, lu par son document), **Fichier**, **Résultat** — rien n'est enregistré | [Validation](../ubl-tools/validate.md) |
| **Extraction → Archive**, **Serveur JDE**, **BI Publisher** | Le XML ou l'UBL d'une facture écrit dans un dossier ; la sortie d'un UBE téléchargée en SFTP ; l'entrée et les sorties d'une tâche BI Publisher | [Extraction d'archive](../extract/extract-archive.md), [Extraction FTP](../extract/extract-ftp.md), [Extraction BIP](../extract/extract-bip.md) |

**Valider uniquement** présente les anomalies **par facture** : le journal de NomaUBL est découpé par facture, les factures sont listées avec leurs compteurs (ou *valide*), les anomalies de la facture choisie s'affichent à côté et les lignes propres au traitement à part (*Le traitement*). Les compteurs, **Copier** et **Exporter** portent sur le fichier entier.

:::info[Spécifique à JDE]
*Le serveur JD Edwards*, *BI Publisher* et le PDF JD Edwards lisent les sorties et les tables de JD Edwards. Une tâche BI Publisher traitée par un modèle XML est marquée comme prise dans JD Edwards, selon les paramètres de NomaUBL ; les pages Extraction ne modifient rien dans JD Edwards.
:::

---

## Accès

- Le rôle *Développeur de la facturation électronique* donne les éditeurs de paramétrage qui font d'un document une facture — éditeur de documents, éditeur XSL, valeurs UBL par défaut, PDF vers XML, modèles PDF — et les pages de traitement, sans les paramètres de NomaUBL.
- Le rôle *Administrateur de la facturation électronique* donne tout, y compris Actions, Versions des fichiers, Promotion, Sécurité et Paramètres.

Chaque enregistrement et chaque exécution sont inscrits au journal de Liberty avec leur auteur ; NomaUBL enregistre le compte de Liberty.

---

## Conseils & bonnes pratiques

- **Charger d'abord un exemple.** Les règles, le tableau d'identification et l'éditeur XSL sont bien plus lisibles sur un exemple réel : chaque champ indique ce qu'il lit.
- **Valider avant d'enregistrer un mapping.** L'étape Valider contrôle les valeurs en cours de modification ; enregistrer ensuite.
- **Renseigner « Traité comme ».** Quand un mapping sert plusieurs documents, le contrôler pour chacun : leurs pré-transformations et jeux de règles diffèrent.
- **Vérifier sur la cible avant de promouvoir.** Le plan montre, clé par clé, ce que changerait une promotion avant toute écriture.
