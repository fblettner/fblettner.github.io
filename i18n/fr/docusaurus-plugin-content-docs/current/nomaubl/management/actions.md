---
title: Actions
description: "Actions de NomaUBL : lier les actions de la plateforme proposées sur une facture — Paiement reçu, Avoir, Facture rectificative, Envoi complété, Annuler en comptabilité, Nouvelle facture, Renvoyer à la plateforme — à un ou plusieurs appels de connecteur API ou SQL. Suite d'appels par action avec un choix En cas d'échec, chaînage des réponses via {call.N.fieldName} et sélecteur de portée qui permet à chaque société de surcharger le template e-invoicing par défaut."
keywords: [NomaUBL, liaisons d'actions, actions, actions de la plateforme, actions personnalisées, paymentReceived, creditNote, correctedInvoice, sendCompleted, cancelAccounting, newInvoice, resendPA, connecteur API, connecteur SQL, multi-call, chaînage de réponses, arrêt sur échec, e-invoicing, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Actions

La page **Actions** est l'endroit où les **actions de la plateforme** — les boutons qu'offre une facture selon son statut — sont liées à une suite d'appels de connecteur. *Renvoyer à la PA* sur une facture en `9904` doit rappeler la PA, *Paiement reçu* sur un `205` peut mettre à jour l'ERP source et notifier l'acheteur, *Avoir* sur un `206` peut exécuter une requête SQL qui marque la ligne rejetée. La liste des actions est figée par la réglementation française ; ce qui se passe au clic se configure ici.

La page est sur le même pied que les [Règles de notification](./notification-rules.md) : les deux surfaces portent une liste d'appels de connecteur avec la même structure `Description / Connecteur / Cible / Paramètres / En cas d'échec` et le même contrat de chaînage de réponses `{call.N.fieldName}`.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé. Le **Connecteur** d'un appel est l'un des connecteurs API ou SQL de NomaUBL.

---

## Accès à l'éditeur

- Accès : **Paramétrage → Intégrations → Actions**.
- La page s'ouvre sur la **portée par défaut** (`e-invoicing`), sans rien de sélectionné : choisir une action à gauche pour voir sa suite d'appels, ou ajouter une action personnalisée. Le sélecteur *Portée* bascule sur la portée propre à une société (`e-invoicing-{kco}`).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="actlf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="actlf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="actlf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="actlf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="420" rx="14" fill="url(#actlf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Actions</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les boutons qu'offre une facture, chacun une suite d'appels à un connecteur.</text>
  <rect x="877" y="34" width="83" height="22" rx="5" fill="url(#actlf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="918.5" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="808" y="34" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="838.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <text x="240" y="101" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Portée</text>
  <rect x="286" y="88" width="280" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="296" y="102.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Par défaut — toutes les sociétés (e-invoicing)  ▾</text>
  <rect x="240" y="122" width="230" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="140" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Actions de la plateforme</text>
  <text x="460" y="140" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">2 / 7</text>
  <rect x="248" y="150" width="214" height="38" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="166" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Paiement reçu</text>
  <text x="258" y="179" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">proposée en 205</text>
  <rect x="386" y="161" width="62" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="417.0" y="172.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1 appel(s)</text>
  <rect x="248" y="194" width="214" height="38" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="210" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Avoir</text>
  <text x="258" y="223" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">proposée en 206 / 207</text>
  <rect x="395" y="205" width="53" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="421.5" y="216.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">non liée</text>
  <rect x="248" y="238" width="214" height="38" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="254" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Envoi complété</text>
  <text x="258" y="267" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">proposée en 208</text>
  <rect x="386" y="249" width="62" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="417.0" y="260.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 appel(s)</text>
  <rect x="248" y="282" width="214" height="38" rx="7" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="298" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Annuler en comptabilité</text>
  <text x="258" y="311" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">proposée en 210 / 213</text>
  <rect x="395" y="293" width="53" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="421.5" y="304.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">non liée</text>
  <text x="250" y="338" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Actions personnalisées</text>
  <rect x="248" y="348" width="214" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="355.0" y="362.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Action personnalisée</text>
  <rect x="482" y="122" width="478" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="496" y="142" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Envoi complété</text>
  <text x="496" y="156" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">proposée sur une facture en 208 · les appels s'exécutent dans l'ordre</text>
  <rect x="890" y="132" width="56" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="918.0" y="146.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Délier</text>
  <rect x="496" y="172" width="130" height="34" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="561.0" y="193.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">le clic de l'utilisateur</text>
  <line x1="626" y1="189" x2="640" y2="189" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#actlf-flow)"/>
  <rect x="642" y="172" width="116" height="34" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="700.0" y="186.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Appel 1</text>
  <text x="700.0" y="201.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">erp-api · completeSale</text>
  <line x1="758" y1="189" x2="772" y2="189" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#actlf-flow)"/>
  <rect x="774" y="172" width="112" height="34" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="830.0" y="186.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Appel 2</text>
  <text x="830.0" y="201.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">db-erp · markSent</text>
  <rect x="892" y="178" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="922.5" y="192.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ appel</text>
  <text x="496" y="241" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Connecteur</text>
  <rect x="622" y="228" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="242.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">erp-api  ▾</text>
  <text x="496" y="271" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Point d'accès</text>
  <rect x="622" y="258" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="272.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">completeSale  ▾</text>
  <text x="496" y="301" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="622" y="288" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="302.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">invoiceId</text>
  <rect x="718" y="288" width="104" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="728" y="302.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">&#123;&#123;fedoc&#125;&#125;</text>
  <rect x="828" y="288" width="30" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="843.0" y="302.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">&#123; &#125;</text>
  <rect x="622" y="318" width="90" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="632" y="332.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">uuid</text>
  <rect x="718" y="318" width="104" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="728" y="332.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">&#123;call.1.uuid&#125;</text>
  <text x="496" y="365" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">En cas d'échec</text>
  <rect x="622" y="352" width="279" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="623" y="353" width="102" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="674.0" y="366.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter la suite</text>
  <line x1="726" y1="357" x2="726" y2="369" stroke="#334155" strokeWidth="1"/>
  <text x="813.5" y="366.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Continuer avec l'appel suivant</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Portée</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par défaut ou d'une société</text>
  <line x1="200" y1="105.0" x2="286" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actlf-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les sept actions de NomaUBL</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liées ou non, statuts proposés</text>
  <line x1="200" y1="187.0" x2="240" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actlf-arrow)"/>
  <rect x="20" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions personnalisées</text>
  <text x="30" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">boutons de l'installation</text>
  <line x1="200" y1="387.0" x2="248" y2="359" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actlf-arrow)"/>
  <rect x="1000" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La suite d'appels</text>
  <text x="1010" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le clic, puis chaque appel</text>
  <line x1="1000" y1="189.0" x2="832" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actlf-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Champs, réponses</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">&#123; &#125; insère · &#123;call.N.champ&#125;</text>
  <line x1="1000" y1="267.0" x2="858" y2="297" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actlf-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En cas d'échec</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">arrêter, ou continuer</text>
  <line x1="1000" y1="347.0" x2="901" y2="363" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#actlf-arrow)"/>
</svg>

---

## Sélecteur de portée

**Portée**, en haut de la page, choisit **dans quel template** les liaisons sont enregistrées — *la portée d'une société remplace celle par défaut pour ses factures* :

| Portée | Template | Effet |
|---|---|---|
| **Par défaut — toutes les sociétés (e-invoicing)** | `e-invoicing` | Les liaisons par défaut héritées par chaque société. Modifier ici quand la même suite d'appels s'applique à toute la plateforme. |
| **Société 00001 (e-invoicing-00001)** | `e-invoicing-00001` | La portée propre à une société, proposée pour chaque template `e-invoicing-{kco}` qui existe. À l'exécution, le template de la société est lu en premier, puis celui par défaut — une liaison présente dans les deux est remplacée par celle de la société. |

La portée propre à une société se crée depuis les paramètres e-invoicing (*Paramètres propres à une société*). **Enregistrer**, dans l'en-tête de la page, écrit dans la **portée choisie uniquement** ; changer de portée ou quitter la page avec des modifications non enregistrées demande confirmation, et la page affiche *modifié, non enregistré* en attendant.

---

## La liste des actions

La colonne de gauche présente les **Actions de la plateforme** — les sept de NomaUBL, chacune avec les statuts où elle est proposée et le nombre de ses appels (*non liée*, *n appel(s)*, ou *un appel est incomplet*) — puis les **Actions personnalisées** (**+ Action personnalisée**).

L'action choisie est dessinée **sous forme de suite** — *le clic de l'utilisateur*, puis chaque appel dans son ordre d'exécution, nommé par sa description ou par `connecteur · point d'accès`, *appel non configuré* tant que rien n'est renseigné —, l'appel choisi se modifiant en dessous. **+ appel** ajoute un appel ; un appel se monte, se descend ou se retire. **Délier** retire tous les appels d'une action de la plateforme : le bouton n'est plus proposé sur les factures.

### Les actions de la plateforme

Les sept actions de la plateforme de NomaUBL — les boutons que la fenêtre de la facture propose selon le statut de la facture. Une action sans liaison n'est pas proposée.

| ID d'action | Libellé | Déclenché sur le statut |
|---|---|---|
| `paymentReceived` | **Paiement reçu** | `205` (statut réglementaire *Encaissement constaté*). |
| `creditNote` | **Avoir** | `206` / `207` (rejet acheteur, réémission en avoir). |
| `correctedInvoice` | **Facture rectificative** | `206` / `207` (réémission avec corrections plutôt qu'un avoir). |
| `sendCompleted` | **Envoi complété** | `208` (suspension acheteur, marquer le flux en cours comme résolu). |
| `cancelAccounting` | **Annuler en comptabilité** | `210` / `213` (litige, contre-passer l'écriture comptable). |
| `newInvoice` | **Nouvelle facture** | `213` (litige clos, émettre une nouvelle facture pour la même livraison). |
| `resendPA` | **Renvoyer à la plateforme (connecteur)** | `9904` / `9907` (rejet technique PA, re-soumettre le même UBL). |

Chaque action est liée au plus une fois **par portée**.

### Liste d'appels

L'appel choisi se modifie sous la suite :

| Champ | Description |
|---|---|
| **Description** | Libellé court de cet appel (par exemple *Mettre à jour le statut client CRM*), affiché sur la suite et dans le journal de l'exécution. |
| **Connecteur** | Un des connecteurs API ou SQL de NomaUBL. |
| **Point d'accès** / **Requête** | Le point d'accès (API) ou la requête (SQL) du connecteur. En changer garde les valeurs déjà saisies. |
| **Paramètres** | Ceux de la cible, remplis de leurs valeurs par défaut, une ligne chacun ; **+ paramètre** en ajoute un que la cible ne déclare pas. Les valeurs peuvent mêler texte libre et placeholders ; **`{ }`** place un champ de la facture à l'endroit du curseur. |
| **En cas d'échec** | *Arrêter la suite* interrompt la chaîne et saute tous les appels restants ; *Continuer avec l'appel suivant* poursuit — comme dans les règles de notification. |

Un appel sans connecteur ou sans cible est signalé, et **Enregistrer** le refuse.

### Placeholders — valeurs de la facture

Les valeurs de paramètres acceptent des placeholders résolus au clic à partir de la facture sur laquelle l'utilisateur agit. La syntaxe `{field}` (accolade simple, celle qu'insère `{ }`) et l'ancienne `{{field}}` fonctionnent toutes les deux — les jetons inconnus passent inchangés afin qu'une faute de frappe soit visible à l'exécution.

**`{ }`**, à côté d'un paramètre, ouvre une liste consultable par recherche de toutes les variables disponibles ; celle choisie s'insère à l'endroit du curseur. La liste fusionne les 10 champs canoniques ci-dessous avec toutes les colonnes du catalogue de la vue [Factures](../application/invoices.md) (`{customerName}`, `{contractRef}`, `{logBusinessUnit}`, `{logPaUuid}`, …) — un appel vers un système aval n'a plus besoin de câblage sur mesure.

| Placeholder | Source |
|---|---|
| `{{fedoc}}` | Numéro de document (`UHDOC` / `UHFEDOC`). |
| `{{fedct}}` | Type de document (`UHDCT`). |
| `{{kco}}` | Code société (`UHKCO`). |
| `{{ublNumber}}` | Identifiant UBL de la facture (`UHK74UBLNB`). |
| `{{statusCode}}` | Code de statut courant (`UHK74RSCD`). |
| `{{customerName}}` | Nom du client (`UHALPH`). |
| `{{totalHT}}` | Montant total HT. |
| `{{totalTTC}}` | Montant total TTC. |
| `{{currency}}` | Code devise ISO 4217. |
| `{{amountDue}}` | Solde restant dû. |
| `{{invoiceType}}` | Type de facture UBL (`380`, `381`, …). |
| `{{orderRef}}` | Référence du bon de commande client. |
| `{{contractRef}}` | Référence du contrat client. |
| `{{message}}` | Message de statut complet renvoyé par la plateforme. |
| `{{reasonLabel}}` | Motif de rejet courant (libellé). |
| `{{actionLabel}}` | Action attendue courante (libellé). |
| `{{actionNote}}` | Note de statut courante. |

Texte libre et placeholders peuvent se mélanger — `Y;reason={statusCode}` est une valeur valide.

### Chaînage des réponses

Quand la liaison porte deux appels ou plus, les sorties de chaque appel sont versées dans le contexte de dispatch sous des clés `call.N.*`, et les appels suivants y accèdent via les placeholders `{call.N.fieldName}` dans leurs valeurs de paramètres.

| Champ | Source — appel API | Source — appel SQL |
|---|---|---|
| `call.N.success` | `true` quand le statut HTTP est inférieur à 400. | `true` quand l'instruction s'est exécutée sans erreur. |
| `call.N.statusCode` | Code de statut HTTP renvoyé par l'endpoint. | — |
| `call.N.statementType` | — | `SELECT` / `INSERT` / `UPDATE` / `DELETE` / `MERGE`. |
| `call.N.rowCount` | — | Pour `SELECT` — nombre de lignes renvoyées. |
| `call.N.updateCount` | — | Pour les non-`SELECT` — nombre de lignes affectées. |
| `call.N.error` | Message d'erreur quand `success` vaut `false`. | Idem. |
| `call.N.<nom>` | Tout mapping `endpoint.N.response.<nom>` que le connecteur définit. | Chaque colonne de la **première ligne** du résultat, par son nom. |

Exemple : une liaison *Renvoyer à la PA* qui re-soumet d'abord la facture à la PA via un appel API, puis enregistre une ligne d'audit dans l'ERP source via un appel SQL, donne au paramètre SQL `submission_uuid` la valeur `{call.1.uuid}` (le champ `uuid` du mapping de réponse du connecteur API). Si l'appel API échoue et qu'il est réglé sur *Arrêter la suite*, l'appel SQL ne part pas et la trace d'audit indique `STOP · 1 appel(s) restant(s) ignoré(s)`.

---

## Actions personnalisées \{#actions-personnalisees\}

Les **Actions personnalisées** sont des boutons propres à l'installation, sur les factures qu'ils désignent — indépendants des transitions réglementaires. À utiliser pour les opérations qui ne correspondent pas à un statut réglementaire : pousser la facture vers un CRM, notifier un canal de discussion, ouvrir un dossier dans un outil de tickets. **+ Action personnalisée** en ajoute une ; **Retirer** la supprime avec ses appels.

Chaque action personnalisée porte :

| Champ | Description |
|---|---|
| **Libellé du bouton** | Ce que dit le bouton sur une facture (par ex. *Pousser vers le CRM*). |
| **Identifiant** | Lettres, chiffres, « - » et « _ », stable (par ex. `pushToCrm`). |
| **Factures** | *Émises et reçues* *(défaut)* / *Émises seulement (ventes)* / *Reçues seulement (achats)*. Une fois réglé, le bouton est masqué sur les factures de l'autre sens — un *Synchroniser le CRM* côté émission et un *Marquer payée* côté réception peuvent coexister dans la même portée. |
| **Statuts** | Liste facultative de codes de statut auxquels le bouton se limite ; aucun choisi : tous les statuts. À renseigner pour qu'un bouton *Créer un dossier* n'apparaisse que sur les factures rejetées, par exemple. |
| **Appels** | La même suite et le même éditeur d'appels que les actions de la plateforme — connecteur, point d'accès / requête, paramètres, *En cas d'échec*. Le même contrat de chaînage `{call.N.fieldName}` s'applique. |

Sur une facture, les actions personnalisées apparaissent à côté des actions de NomaUBL, seulement sur les factures qui répondent à leurs filtres **Statuts** et **Factures**. Le clic sur l'une d'elles ouvre d'abord une **fenêtre de revue** listant toutes les valeurs sur le point d'être envoyées — résolues depuis la facture et **modifiables** — avec **Exécuter** et **Annuler** : ajuster une valeur (par exemple le `{message}` transmis au système aval) avant l'envoi, ou renoncer sans qu'aucun appel ne parte.

---

## Déroulement d'une liaison

Quand l'utilisateur clique sur un bouton d'action d'une facture :

1. Le frontend résout d'abord le template par société (`e-invoicing-{kco}`) et retombe sur `e-invoicing` quand aucune surcharge n'existe.
2. Le bloc `action.N` correspondant sur ce template est lu ; sans liaison, le bouton n'est pas proposé (le clic n'atteint jamais l'étape 3).
3. Les appels liés partent **dans l'ordre de déclaration**. Chaque appel passe par `executeConnectorAction`, qui route vers `/api/connectors/{nom}/call/{endpoint}` pour un connecteur API ou vers `/api/sql-connectors/{nom}/call/{requête}` pour un connecteur SQL.
4. Les sorties sont versées dans `call.N.*`. Les valeurs `{{placeholder}}` et `{call.N.…}` du prochain appel sont résolues sur le contexte fusionné.
5. Un `FAIL` sur un appel réglé sur *Arrêter la suite* interrompt la chaîne et trace `STOP · N appel(s) restant(s) ignoré(s)`. Sinon la chaîne continue avec l'appel suivant.
6. Le résultat agrégé est affiché sur la facture — *Action terminée · 2 / 2 appels réussis* en cas de succès, le motif d'échec sinon.

Le dispatch est synchrone : le résultat arrive une fois tous les appels revenus. Les requêtes SQL longues sont bornées par le *Query timeout* du connecteur SQL ; les appels HTTP longs sont bornés par le *Default timeout* du connecteur API.

---

## Accès

Le rôle prédéfini *Administrateur de la facturation électronique* donne la page ; *Lecteur – toutes applications* l'ouvre sans rien modifier. NomaUBL applique aussi ses propres droits, chaque appel étant fait au nom de l'utilisateur connecté.

---

## Conseils & bonnes pratiques

- **Commencer par la portée par défaut.** Configurer `e-invoicing` d'abord, ne surcharger par société que quand un client demande un connecteur différent ou un paramètre supplémentaire. Le résolveur de repli garde la lecture claire.
- **Une finalité par liaison.** *Renvoyer à la PA* ne doit pas en plus mettre à jour l'ERP et notifier les comptables — séparer en plusieurs appels dans la même liaison. La *Description* de chaque appel rend la chaîne lisible d'un coup d'œil.
- **Réserver *Arrêter la suite* à l'appel amont.** Une chaîne typique est `soumission PA · audit ERP · notification finance`. Le régler sur le premier appel seulement — si la soumission PA échoue, la ligne d'audit n'a pas de sens. Un échec sur l'audit ou la notification ne justifie pas de sauter le reste.
- **Référencer les appels précédents avec `{call.N.fieldName}`.** Une ligne d'audit SQL qui a besoin de l'UUID de la soumission PA le récupère via `{call.1.uuid}` plutôt que de re-questionner la PA. La chaîne reste cohérente lors des relances.
- **Tester avec la portée qui sera utilisée.** Une liaison enregistrée sur `e-invoicing` mais testée sur une facture de la société `00070` exécute la surcharge par société quand elle existe — basculer la portée d'abord lors de la validation.
- **Préserver l'exactitude des `{{placeholder}}`.** Les noms de placeholders listés ci-dessus sont les seuls que le runtime substitue ; une faute (`{{customer}}` au lieu de `{{customerName}}`) est laissée telle quelle et envoyée au connecteur sous forme de chaîne littérale. Le panneau Test des pages connecteur capture l'écart.
- **Désactiver une liaison en la vidant.** Il n'y a pas d'option actif / inactif — pour suspendre une action, la **Délier** (le bouton n'est plus proposé) ou retirer l'appel défaillant (le reste de la chaîne s'exécute toujours).
