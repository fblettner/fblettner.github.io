---
title: E-Documents
description: "Parcourir tous les documents de l'archive NomaUBL — pas seulement ceux devenus factures — avec le XML source archivé et l'UBL produit ; depuis une ligne, changer le type de transaction, rechercher ou renseigner l'UUID de la plateforme, envoyer la facture à son acheteur par e-mail, modifier l'UBL, télécharger le fichier converti ou extraire et traiter à nouveau ; interroger la même archive en REST."
keywords: [NomaUBL, e-documents, archive, documents, XML source, UBL produit, type de transaction, UUID PA, UUID de plateforme, envoi par e-mail, list-documents, API REST, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# E-Documents

**Au quotidien → E-Documents** présente **tous les documents de l'archive** — pas seulement ceux devenus factures. Un spool en échec dès le début, ou un type de document qui ne produit jamais de facture, y figure aussi. C'est le navigateur d'archive, à côté de la liste [E-Invoicing](./invoices.md) qui ne présente que les factures.

Chaque ligne est un document tel qu'il a été reçu ; l'ouvrir affiche le **XML source archivé** et, quand le document est devenu une facture, l'**UBL produit**. Son menu agit sur le document enregistré : type de transaction, UUID de plateforme, e-mail à l'acheteur, UBL, fichier converti, nouveau traitement.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 442" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="edl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="edl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="edl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="388" rx="14" fill="url(#edl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Documents</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Tous les documents archivés par NomaUBL, devenus facture ou non, les plus récents en premier.</text>
  <rect x="240" y="80" width="223" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1 nov. – 30 nov. 2026 · Archivé le ▾</text>
  <rect x="240" y="112" width="720" height="22" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="600.0" y="126.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">›  Filtres avancés</text>
  <rect x="240" y="144" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="158.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="450" y="144" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="489.0" y="158.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter</text>
  <text x="960" y="159" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">500 premières sur 12 480</text>
  <rect x="240" y="176" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="324" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="396" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="456" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIVITÉ</text>
  <text x="522" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVOI PA</text>
  <text x="642" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MONTANT</text>
  <text x="704" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UUID PA</text>
  <text x="788" y="193.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="324" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="396" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="522" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 · À transmettre à la PA</text>
  <text x="642" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 254,00</text>
  <text x="704" y="224.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="788" y="213.0" width="151" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="863.5" y="224.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904 · Echec d'envoi à la PA</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="324" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="396" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Centrale</text>
  <text x="522" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 · À transmettre à la PA</text>
  <text x="642" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">980,40</text>
  <text x="704" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">4f2c…a91e</text>
  <rect x="788" y="243.0" width="89" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="832.5" y="254.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">205 · Approuvée</text>
  <rect x="240" y="268" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1040</text>
  <text x="324" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RM · Avoir</text>
  <text x="396" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="522" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 · À transmettre à la PA</text>
  <text x="642" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">120,00</text>
  <text x="704" y="284.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">9b07…33c2</text>
  <rect x="788" y="273.0" width="79" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="827.5" y="284.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">200 · Déposée</text>
  <rect x="240" y="298" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">⋮</text>
  <text x="272" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1039</text>
  <text x="324" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="396" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="456" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="522" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 · Non destinée à la PA</text>
  <text x="642" y="314.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3 600,00</text>
  <text x="704" y="314.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="788" y="303.0" width="137" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="856.5" y="314.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9901 · Validation réussie</text>
  <rect x="260" y="228" width="230" height="164" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="272" y="248" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Changer le type de transaction</text>
  <rect x="264" y="255" width="222" height="21" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="272" y="270" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Rechercher l'UUID PA</text>
  <text x="272" y="292" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Renseigner l'UUID PA…</text>
  <text x="272" y="314" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Envoyer par e-mail</text>
  <text x="272" y="336" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Modifier l'UBL</text>
  <text x="272" y="358" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Télécharger le fichier converti</text>
  <text x="272" y="380" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Extraire et traiter à nouveau</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une seule période</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">date d'archivage ou du document</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">⋮ ou clic droit</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le menu de la ligne</text>
  <line x1="200" y1="213.0" x2="252" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">UUID de plateforme</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">recherché ou saisi à la main</text>
  <line x1="200" y1="317.0" x2="260" y2="287" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Envoyer par e-mail</text>
  <text x="30" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à l'acheteur, avec son PDF</text>
  <line x1="200" y1="377.0" x2="260" y2="309" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compté par NomaUBL</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">500 par page, total affiché</text>
  <line x1="1000" y1="157.0" x2="960" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Résumé · XML source · UBL</text>
  <line x1="1000" y1="267.0" x2="780" y2="225" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Statut en couleur</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">selon les groupes de NomaUBL</text>
  <line x1="1000" y1="347.0" x2="860" y2="287" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
</svg>

---

## Contenu de chaque ligne

L'écran s'ouvre sur la vue de liste `documents` ([Vues de liste](../configuration/list-views.md)), lue comme pour les factures, et sur les documents **archivés dans les 30 derniers jours**. Une seule période en haut, portant sur la **date d'archivage** ou la **date du document**. NomaUBL filtre, trie et compte — 500 documents par page, total affiché (*500 premières sur 12 480*) ; chaque filtre des **Filtres avancés** a son opérateur, ainsi que *vide* / *non vide*.

Les colonnes par défaut sont les champs de l'archive : **DOC**, **DCT**, **Société**, **Activité**, **Sous-type**, **Envoi PA**, **Code tiers**, **Montant**, **Date document**, **Archivé le**, **UUID PA**, **Statut** (pastille colorée selon les groupes de statuts de NomaUBL), **Modèle**, **Échéance**, **Numéro UBL**, le type de transaction, **Code motif**, **Motif** et **Fichier source**. Les colonnes s'ajoutent ou se retirent dans la vue de liste `documents` : la vue de l'archive s'ouvre ainsi sur les champs que l'équipe consulte.

---

## Ouvrir un document

Un clic sur une ligne ouvre la fiche du document, avec trois onglets :

- **Résumé** — les champs d'archive du document : numéro, type et société, statut, client, numéro UBL, fichier source, date d'archivage, type de facture, modèle, date du document, UUID PA, montant.
- **XML source** — la source archivée, le document exactement tel qu'il a été reçu, avant toute transformation.
- **UBL** — présent quand le document est devenu une facture ; l'UBL produit et envoyé.

La source et l'UBL s'affichent comme du code, avec **Copier** et **Télécharger**. Un document en échec avant la production de l'UBL ne montre que sa source — précisément ce qu'il faut pour comprendre pourquoi.

---

## Le menu de la ligne \{#ubl-tab-actions\}

Le **⋮** en début de ligne, ou un clic droit sur la ligne, ouvre le menu du document. Chaque entrée n'est proposée qu'à qui peut l'exécuter — selon le rôle de l'utilisateur et la clé de son rôle NomaUBL :

| Entrée | Effet | Droit NomaUBL |
|---|---|---|
| **Changer le type de transaction** | Demande le nouveau type, choisi parmi les [types de document](../configuration/system/document-types.md) (B2B, B2C, B2G…), et l'écrit dans la note de routage de l'UBL enregistré (`#BAR#B2C`, `#ADN#B2G` pour le B2G ; la note est ajoutée après le code type quand l'UBL n'en a pas) et dans l'en-tête de la facture : les listes le présentent aussitôt. Seul le type change : ni validation, ni changement de statut, rien n'est transmis à la plateforme. | `invoice.edit-ubl` |
| **Rechercher l'UUID PA** | Voir [UUID de plateforme](#pa-uuid). | `invoice.edit-ubl` |
| **Renseigner l'UUID PA…** | Voir [UUID de plateforme](#pa-uuid). | `invoice.edit-ubl` |
| **Envoyer par e-mail** | Voir [Envoyer par e-mail](#send-by-email). | `invoice.email` |
| **Modifier l'UBL** | Ouvre l'UBL enregistré en texte. L'enregistrement suit celui de l'éditeur de facture : l'UBL est validé de nouveau, et le statut obtenu et chaque constat de validation restent affichés après la fermeture de la fiche. Une facture déjà traitée par la plateforme est refusée, et le message l'indique ; la déverrouiller d'abord par *Positionner un statut*. | `invoice.edit-ubl` |
| **Télécharger le fichier converti** | L'UBL archivé converti à la demande par la [post-transformation](../ubl-tools/post-transform.md) du document (CII…). | — |
| **Extraire et traiter à nouveau** | Après confirmation, la source archivée est extraite dans le dossier d'entrée du modèle du document et traitée à nouveau — la même chaîne que [Extract & Process](../processing/extract-and-process.md) avec la source *Archive* —, en remplaçant ce que NomaUBL détient pour lui. Un avertissement de NomaUBL — un document déjà traité est ignoré — s'affiche comme un avertissement. Utile pour régénérer les sorties d'un document après une modification de modèle ou de paramétrage. | — |

Chaque entrée relit la liste à la fin. Un usage typique de *Changer le type de transaction* : une facture produite en B2B qui aurait dû être déclarée en B2C, corrigée avant son envoi.

### UUID de plateforme \{#pa-uuid\}

L'identifiant d'une facture sur la plateforme (son UUID PA) est ce dont NomaUBL a besoin pour agir sur elle à la plateforme. Quand il manque ou qu'il est faux :

- **Rechercher l'UUID PA** interroge la plateforme sur la facture par son numéro, affiche l'UUID trouvé et l'endpoint qui a répondu, et l'enregistre après confirmation. L'entrée signale quand la facture porte déjà cet UUID, et quand la plateforme ne connaît pas la facture — rien n'est alors modifié.
- **Renseigner l'UUID PA…** enregistre un UUID saisi à la main (sans espace), et indique la valeur remplacée.

Le statut et l'historique de la facture ne changent pas. Pour retrouver en une fois toutes les factures envoyées dont l'UUID est vide, utiliser le contrôle **Intégrité → UUID plateforme** — voir [Contrôles du cycle de vie](../sync/scheduled-jobs/lifecycle-checks.md).

### Envoyer par e-mail \{#send-by-email\}

**Envoyer par e-mail** envoie la facture émise **à son acheteur** par e-mail avec son PDF lisible, par l'envoi propre à NomaUBL : le destinataire est l'e-mail de l'acheteur (BT-58), sinon une adresse électronique de schéma `EM` ; une facture qui n'a ni l'un ni l'autre n'est pas envoyée. L'envoi est confirmé d'abord, et le message indique l'adresse — ainsi que l'adresse réellement utilisée quand NomaUBL redirige les e-mails de facture (*Redirect invoice emails to* dans *Settings › Global › SMTP*, sur un environnement de test).

Le résultat est enregistré sur la facture : une facture non destinée à la plateforme prend le statut *Envoyée par e-mail* (`9915`, ou *Echec d'envoi par e-mail*, `9916`) ; une facture aussi transmise à la plateforme garde le statut de la plateforme, et l'e-mail devient un événement de son historique. Un nouveau traitement de la source ne renvoie jamais une facture déjà envoyée par e-mail ; cette entrée, si. Les types de document cochés *Email* envoient ainsi d'eux-mêmes leurs factures validées — voir [Types de document](../configuration/system/document-types.md).

---

## L'interroger en REST

La même archive est accessible depuis une application externe par `GET /api/list-documents` (documenté dans la référence API intégrée), avec des endpoints par document pour le XML source et l'UBL produit. C'est le point d'intégration d'un système aval qui doit récupérer un document archivé sans passer par l'interface.

---

## Accès

| Rôle | E-Documents |
|---|---|
| **Lecteur de la facturation électronique**, **Opérateur de la facturation électronique** | La liste, la fiche, *Télécharger le fichier converti*. |
| **Administrateur de la facturation électronique** | + toutes les entrées du menu de la ligne. |

**Lecteur – toutes applications** lit la liste et la fiche comme le lecteur de la facturation électronique. Seul *Télécharger le fichier converti* est accordé avec la lecture de l'écran. Les autres entrées demandent le droit de modification : *Rechercher l'UUID PA* et *Renseigner l'UUID PA…* ne sont proposées qu'à l'utilisateur qui dispose de toutes les fonctions de leur enchaînement, enregistrement compris, et n'apparaissent donc jamais pour un lecteur ; l'envoi d'un e-mail et la modification du document lui sont de même refusés. Chaque entrée n'est en outre proposée que si le rôle NomaUBL de l'utilisateur accorde sa clé (`invoice.edit-ubl`, `invoice.email` — voir [Rôles](../configuration/security/roles.md#action-catalog)), et NomaUBL la contrôle à nouveau de son côté. La page suit les mêmes règles d'accès **société / rôle** que la liste [E-Invoicing](./invoices.md) : un utilisateur ne voit que les sociétés que son rôle NomaUBL autorise.

---

## Conseils & bonnes pratiques

- **Commencer ici quand un spool a « disparu ».** Si un document n'est jamais arrivé dans la liste des factures, E-Documents indique s'il a seulement été archivé, et sa source permet d'en trouver la raison.
- **Rechercher l'UUID avant d'agir à la plateforme.** Une facture sans son UUID PA ne peut pas être traitée à la plateforme ; *Rechercher l'UUID PA* corrige une facture, le contrôle *UUID plateforme* les corrige toutes.
- **Épingler les colonnes consultées.** Régler une fois la vue de liste `documents` pour que l'archive s'ouvre sur les champs utiles à l'équipe.
- **Utiliser l'endpoint REST pour les récupérations en aval.** `/api/list-documents` donne à un système externe la même archive, sans lecture d'écran.
