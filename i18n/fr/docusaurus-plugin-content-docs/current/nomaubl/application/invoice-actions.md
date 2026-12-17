---
title: "Actions sur une facture"
description: "Les fenêtres d'action sur une facture NomaUBL — positionner un statut sur la plateforme (transmis sous forme de message de cycle de vie CDAR : 212 Encaissée sur une facture émise, les statuts de l'acheteur sur une facture reçue) ou dans la base de NomaUBL, saisir un paiement encaissé, envoyer le PDF, créer, modifier ou copier une facture dans l'éditeur (section Extensions comprise), confirmer un renvoi."
keywords: [NomaUBL, facturation électronique, positionner un statut, CDAR, statut de cycle de vie, 212 Encaissée, paiement encaissé, statut acheteur, motifs AFNOR, e-mail, éditeur de facture, créer une facture, modifier une facture, extensions, renvoi, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Actions sur une facture

Les fenêtres ci-dessous s'ouvrent depuis la [fenêtre de facture](./invoice-detail.md) — ses menus **Plateforme**, **Corriger** et **Fichiers**, **Modifier** et **Copier** — et depuis **Nouvelle facture** sur la liste [E-Invoicing](./invoices.md). Chacune attend la réponse de NomaUBL : un refus s'affiche dans la fenêtre, et tout ce qui a été saisi est conservé.

---

## Positionner un statut \{#set-status\}

**Plateforme → Positionner un statut** place la facture sur un statut choisi, sur la plateforme ou dans la base de NomaUBL. Chaque cible n'est proposée que si le rôle NomaUBL de l'utilisateur l'accorde : `invoice.status.pa` pour la plateforme, `invoice.status.db` pour la base.

<svg viewBox="0 0 1200 430" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="sst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="sst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="sst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="sst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="300" y="20" width="600" height="380" rx="14" fill="url(#sst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="320" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Positionner un statut</text>
  <line x1="300" y1="62" x2="900" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="320" y="82" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OÙ</text>
  <rect x="320" y="90" width="271" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="321" y="91" width="117" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="379.5" y="105.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sur la plateforme</text>
  <line x1="439" y1="95" x2="439" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="515.0" y="105.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Dans la base de NomaUBL</text>
  <text x="320" y="130" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Transmis à la plateforme sous forme de CDAR : le statut de l'acheteur sur cette facture reçue.</text>
  <text x="320" y="146" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <rect x="320" y="152" width="560" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="167.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">207 – En litige   ▾</text>
  <text x="320" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMMENTAIRE AU VENDEUR</text>
  <rect x="320" y="198" width="560" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="213.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Facultatif</text>
  <text x="320" y="238" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOTIF DE REFUS</text>
  <rect x="320" y="244" width="274.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="259.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">QTE_ERR – Quantité facturée incorrecte   ▾</text>
  <text x="606.0" y="238" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOTIF, TEL QU'ENVOYÉ</text>
  <rect x="606.0" y="244" width="274.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="259.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Quantité facturée incorrecte</text>
  <text x="320" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTION ATTENDUE</text>
  <rect x="320" y="290" width="560" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="305.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">(aucun)   ▾</text>
  <text x="320" y="336" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">NomaUBL le construit, le contrôle, le garde dans les statuts transmis et l'envoie aussitôt.</text>
  <line x1="300" y1="352" x2="900" y2="352" stroke="#1f2937" strokeWidth="1"/>
  <rect x="707" y="366" width="173" height="22" rx="5" fill="url(#sst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="793.5" y="380.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Transmettre à la plateforme</text>
  <rect x="638" y="366" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="668.5" y="380.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="20" y="82" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Où</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">plateforme : CDAR · base : historique</text>
  <line x1="260" y1="99.0" x2="320" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="150" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les statuts transmissibles</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">émise : 212 · reçue : 204 à 211</text>
  <line x1="260" y1="167.0" x2="320" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="20" y="236" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Motif tiré de la liste du statut</text>
  <text x="30" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liste AFNOR · obligatoire de 206 à 210</text>
  <line x1="260" y1="253.0" x2="320" y2="256" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="940" y="192" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="207" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Commentaire au vendeur</text>
  <text x="950" y="220" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">factures reçues uniquement</text>
  <line x1="940" y1="209.0" x2="880" y2="210" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="940" y="282" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="297" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Action attendue</text>
  <text x="950" y="310" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que le vendeur doit faire</text>
  <line x1="940" y1="299.0" x2="880" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
  <rect x="940" y="362" width="240" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="377" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Transmis aussitôt</text>
  <text x="950" y="390" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">puis listé dans Statuts transmis</text>
  <line x1="940" y1="379.0" x2="880" y2="377" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#sst-arrow)"/>
</svg>

### Sur la plateforme \{#set-status-platform\}

Un statut positionné sur la plateforme est transmis sous forme de **message de cycle de vie (CDAR)** : NomaUBL le construit, le contrôle selon les règles AFNOR, le garde dans **Au quotidien → Statuts transmis** et l'envoie aussitôt. Les statuts proposés dépendent du sens de la facture :

| Facture | Statuts proposés | Ce que demande la fenêtre |
|---|---|---|
| **Émise** | **212** *Encaissée* (paiement reçu) | **Date du règlement**, **Montant encaissé TTC** (le total de la facture par défaut), **Référence du règlement** (vide = générée). Uniquement pour une facture émise B2B déjà à la plateforme — voir [Paiement encaissé](#payment-received). |
| **Reçue** | Les statuts de l'acheteur : **204** *Prise en charge*, **205** *Approuvée*, **206** *Approuvée partiellement*, **207** *En litige*, **208** *Suspendue*, **210** *Refusée*, **211** *Paiement transmis* | **Commentaire au vendeur** (facultatif) ; un **Motif de refus** choisi dans la liste AFNOR propre au statut — obligatoire pour 206, 207, 208 et 210 —, son texte modifiable dans **Motif, tel qu'envoyé** ; une **Action attendue**. **211** demande à la place la **Date du règlement** et le **Montant payé TTC**. |

Les motifs proposés pour un statut sont ceux que les plateformes acceptent pour lui (la liste AFNOR de ce statut) : *Autre* n'est proposé que là où la liste le prévoit, jamais pour un refus. **Transmettre à la plateforme** renvoie la réponse de NomaUBL :

- *Transmis à la plateforme* (avec la référence du règlement) — le message est parti aussitôt ;
- *Contrôlé et enregistré, non transmis* — le message est conservé avec la raison pour laquelle il n'est pas parti (le connecteur de la plateforme n'a pas d'endpoint **Status (CDAR)**, par exemple) et pourra être envoyé plus tard depuis *Statuts transmis* ;
- sinon, ce qui l'a arrêté (une règle que le message enfreint, le refus de la plateforme).

Le statut de la facture dans NomaUBL ne change pas : une ligne *Statut transmis à la PA* (`9918`) s'ajoute à son historique, avec le règlement et l'identifiant du flux, et le statut propre de la plateforme revient avec la [récupération des statuts](../sync/retrieve-statuses.md). Une fois transmis, le message attend l'accusé de réception de la plateforme — accepté, ou refusé avec son motif —, suivi dans *Statuts transmis*.

### Dans la base de NomaUBL \{#set-status-db\}

**Dans la base de NomaUBL** propose tous les statuts de la liste de référence *statuses*. La fenêtre demande :

| Champ | Description |
|---|---|
| **Statut** | Code et libellé. |
| **Motif** | Texte libre, prérempli avec le libellé du statut, modifiable. NomaUBL note qui a fait la modification. |
| **Motif de refus** | Un code de la liste *rejection-reason-codes* ; son texte est modifiable dans **Motif, tel qu'envoyé**. |
| **Action attendue** | Un code de la liste *action-codes* ; son texte est modifiable dans **Action, telle qu'envoyée**. |

Le statut est écrit dans l'historique de NomaUBL et ses notifications sont envoyées ; rien n'est transmis à la plateforme, le dossier local ne correspond donc plus à celui de la PA. À réserver aux nettoyages après restauration d'une sauvegarde ou aux statuts que la récupération des statuts ne peut pas obtenir.

---

## Paiement encaissé \{#payment-received\}

**Plateforme → Paiement encaissé** ouvre directement *Positionner un statut* sur **212** *Encaissée*, pour transmettre un règlement reçu saisi à la main. L'entrée est proposée sur une **facture émise B2B que la plateforme détient déjà** — un statut de la plateforme autre qu'un rejet, ou `9911` / `9913` — et à un utilisateur autorisé à positionner un statut sur la plateforme. La fenêtre demande la date du règlement, le montant encaissé TTC et une référence facultative ; un même règlement n'est jamais transmis deux fois.

Les règlements enregistrés dans l'ERP sont transmis de la même façon, sans ouvrir chaque facture, par la tâche planifiée de NomaUBL *Paiements encaissés (212)* — voir [Tâches planifiées](../sync/scheduled-jobs/overview.md).

---

## Envoyer le PDF \{#email\}

**Fichiers → Envoyer le PDF** envoie le PDF lisible de la facture à un destinataire saisi dans la fenêtre. NomaUBL produit le PDF et l'envoie avec ses propres paramètres de messagerie ([SMTP](../configuration/system/global.md)).

| Champ | Description |
|---|---|
| **À** *(obligatoire)* | Adresse e-mail du destinataire. |
| **Cc** | Copie facultative. |
| **Objet** | Prérempli avec *Votre facture n° …* ; modifiable. |
| **Message** | Prérempli dans la langue de l'utilisateur : formule d'appel, une ligne avec le numéro de la facture et son montant TTC, formule de politesse. Entièrement modifiable. |

Pour envoyer une facture émise **à son acheteur** — l'e-mail de l'acheteur, sinon son adresse électronique de schéma EM — avec un envoi enregistré sur la facture, utiliser **Envoyer par e-mail** dans [E-Documents](./edocuments.md#send-by-email) ; les types de document cochés *Email* envoient ainsi d'eux-mêmes leurs factures validées (voir [Types de document](../configuration/system/document-types.md)).

---

## Créer / modifier une facture \{#create-invoice\}

L'éditeur de facture s'ouvre depuis **Nouvelle facture** sur la liste E-Invoicing, et depuis **Modifier** / **Copier** dans la fenêtre de facture. *Nouvelle facture* demande d'abord le point de départ : une facture vierge, ou l'un des [modèles de facture](./invoicing.md#templates). L'éditeur demande un NomaUBL qui sert sa logique de facture ; sinon, il l'indique.

La fenêtre présente **ses sections à gauche**, chacune résumée en quelques mots et marquée *à saisir* quand une valeur obligatoire manque ; une seule section est ouverte à la fois, les totaux restent sous la fenêtre. **La logique de facture de NomaUBL**, chargée depuis l'environnement, fait le reste : lecture de l'UBL dans le formulaire et écriture en retour, montants des lignes, ventilation de la TVA, totaux, et ce que le **Formulaire** choisi affiche, masque, préremplit ou rend obligatoire. L'UBL enregistré est celui qu'écrit NomaUBL.

Les sections et champs affichés dépendent du rôle de l'utilisateur : un rôle qui dispose de [formulaires de saisie](../configuration/entry-forms.md) ouvre l'éditeur sur son formulaire par défaut — certains champs en lecture seule ou masqués, valeurs par défaut renseignées, champs obligatoires contrôlés à l'enregistrement — et **Formulaire** passe d'un formulaire à l'autre. Sans formulaire, le rôle garde l'éditeur complet.

La modification d'une facture existante conserve son `cbc:CustomizationID` : le formulaire reprend la valeur de l'UBL source et la réécrit telle quelle ; une nouvelle facture prend `urn:cen.eu:en16931:2017`. **Copier** ouvre l'éditeur rempli avec la facture copiée — vendeur, client, lignes et notes — et un numéro de facture vide : l'enregistrement crée une nouvelle facture. Une nouvelle facture prend son vendeur dans les [valeurs UBL par défaut](../ubl-tools/ubl-defaults/suppliers-companies.md) de l'installation, avec leurs notes par défaut.

### Sections de l'éditeur

- **Clés** — numéro, type et société du document, pour une nouvelle facture uniquement.
- **En-tête de la facture** — numéro de facture, type, profil, dates d'émission et d'échéance, devise, période, références de contrat, d'acheteur et de commande, l'**Avis d'expédition** (BT-16 — numéro et date) et les **Factures antérieures** (BG-3, 0..n) : chacune un numéro (BT-25) et une date facultative (BT-26), ajoutée par **Ajouter une facture antérieure**. Sur un avoir, c'est la référence à la facture corrigée.
- **Vendeur** — choisi parmi les sociétés des [valeurs UBL par défaut](../ubl-tools/ubl-defaults/suppliers-companies.md) ; modifiable par facture.
- **Client** — **Chercher une société** par nom, SIREN ou SIRET auprès de l'INSEE : le siège et chaque établissement actif sont présentés. L'adresse électronique n'est **pas déduite** du SIREN/SIRET : **Adresses de l'annuaire** présente les adresses que l'annuaire PPF détient pour le SIREN, avec leur état ; en choisir une renseigne l'identifiant et son schéma. **Autres identifiants** (BT-46) ajoute autant d'identifiants acheteur que nécessaire, chacun avec son schéma de la liste EAS.
- **Livraison** — le groupe de livraison au niveau du document (BG-13) : date de livraison, livré à, identifiant du lieu, adresse. Les livraisons portées par les lignes restent sur les lignes.
- **Paiement** — moyen de paiement, IBAN, BIC, mandat, conditions.
- **Remises et majorations** — celles du document, une ligne chacune : remise ou majoration, **Code motif**, **Motif**, **Montant**, **Sur** (la base) et **%** (BT-93 / BT-94 pour une remise, BT-100 / BT-101 pour une majoration), catégorie de **TVA** et **Taux %**. Seul le montant entre dans les totaux : il doit rester égal à base × pourcentage. Une **Remise sur tout le document** peut être saisie en pourcentage : une remise par taux de TVA, calculée sur les lignes de ce taux, qui suit les lignes quand elles changent.
- **Notes** — notes libres, chacune avec son type `BT-22`.
- **Extensions** — les champs propres à la facture, quand son UBL en porte : voir [Extensions](#extensions).
- **Intégration** — le type de transaction, et ce sur quoi l'ERP comptabilise la facture : voir [Facturation › La section Intégration](./invoicing.md#integration).

#### Lignes et totaux

- **Lignes de facture** — chaque ligne avec son article (choisi parmi les [articles](./invoicing.md#items) ou saisi), nom, désignation, quantité, unité, prix unitaire, catégorie et taux de TVA, code et motif d'exonération. **Détails** ouvre le reste de la ligne : les références article de l'acheteur et standard, chaque **classification** (BT-158) — liste, version et code — modifiable ou supprimable séparément et ajoutée par **Ajouter une classification**, le pays d'origine, les **propriétés** (BG-32), la note de la ligne, les références de commande portées par `cac:OrderLineReference` — **Commande client** (EXT-FR-FE-135, la clé de regroupement des lignes sur le PDF), **N° de commande (vendeur)** (EXT-FR-FE-144) et **Ligne client** (BT-132) —, les références de documents, les **factures antérieures de la ligne** (EXT-FR-FE-136), la livraison de la ligne, et le prix : le **Prix unitaire brut** (BT-148) et sa **Remise** (BT-147) donnent le **Prix unitaire net**, qui détermine le montant de la ligne, divisé par la quantité de base (BT-149) : un prix pour 100 ou 1 000 unités est ainsi calculé correctement.
- **Récapitulatif TVA** — calculé à partir des lignes.
- **Totaux** — calculés.

#### Extensions \{#extensions\}

La section **Extensions** s'affiche quand l'UBL de la facture porte des **champs personnalisés dans son bloc d'extension** (`ext:UBLExtensions`, hors norme EN 16931 — un `DeliveryMethod` écrit par le mapping, par exemple) : chaque champ sous son nom, sa valeur modifiable et enregistrée avec la facture. Le nom d'un champ ne se modifie pas, et aucun champ ne s'ajoute ni ne se supprime. Le formulaire de saisie peut masquer la section ou la passer en lecture seule (un formulaire personnalisé l'affiche une fois cochée dans l'éditeur de [formulaires de saisie](../configuration/entry-forms.md)). Une facture sans tels champs ne présente pas la section.

### Enregistrement

**Enregistrer la facture** contrôle la saisie et enregistre la facture par NomaUBL, qui écrit l'UBL, le valide et le dépose sur la PA selon le paramétrage de la facturation électronique. Une facture déjà traitée par la plateforme est refusée (*Non enregistré : la plateforme a déjà traité cette facture*) ; la déverrouiller d'abord par *Positionner un statut*. La facture reçoit son PDF lisible quand son document en demande un ou, pour une facture manuelle, quand *E-invoicing › UBL Validation › Manual / template-less invoice defaults* a *LISIBLE* à *Yes* ; sur une modification ou une copie, le nouveau PDF remplace l'ancien. Une copie enregistrée s'ouvre comme une facture à part entière. Fermer une facture non enregistrée demande une confirmation.

---

## Confirmation de renvoi

**Plateforme → Renvoyer à la plateforme** ouvre une confirmation avant de redéposer l'UBL enregistré sur la Plateforme Agréée, dans le respect des [règles de renvoi](./invoices.md#resend-reprocess-rules) : le document part immédiatement et son statut passe à *En attente* (`9906`). Une autofacture (types 261, 389, 471, 473, 500, 501, 502) est renvoyée par l'endpoint `import-selfbilled` du connecteur quand il est défini, comme lors du premier envoi — voir [Autofacturation](../configuration/system/einvoicing.md). La fenêtre affiche ensuite *Envoyée à la plateforme* ou l'erreur renvoyée par la PA, et le cycle de vie montre le nouveau dépôt.
