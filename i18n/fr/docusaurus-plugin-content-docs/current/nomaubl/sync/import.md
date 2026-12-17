---
title: Import plateforme
description: "L'import plateforme de NomaUBL — vérifier que les factures déposées sur la Plateforme Agréée ont effectivement été importées : interrogation asynchrone qui fait passer chaque facture en attente 9906 vers 10 (déposée) ou 9907 (import rejeté par la PA), lancée depuis Synchronisation → Import plateforme ou sur planification."
keywords: [NomaUBL, synchronisation, import plateforme, import, 9906, 9907, 10, Plateforme Agréée, asynchrone, interrogation, tâche planifiée, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Import plateforme

L'**import plateforme** vérifie que les factures déposées sur la Plateforme Agréée ont effectivement été importées côté plateforme. Ce n'est **pas** la récupération des statuts du cycle de vie (voir [Récupération des statuts](./retrieve-statuses.md)), mais la **confirmation d'import asynchrone** qui suit un dépôt réussi.

Quand une plateforme importe les factures **en mode asynchrone**, un dépôt réussi ne fait que placer la facture en statut local `9906` (en attente) — la plateforme accuse réception sans avoir encore importé. L'import plateforme interroge la plateforme pour chaque facture en `9906` et met à jour le statut local avec le résultat réel.

Accès : **Synchronisation → Import plateforme**. L'import fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé —, car l'import asynchrone de la plateforme ne dépend pas du système qui a produit la facture.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 386" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pim-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pim-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pim-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pim-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="332" rx="14" fill="url(#pim-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Import plateforme</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Demande à la plateforme ce que sont devenues les factures envoyées en attente (statut 9906)…</text>
  <rect x="240" y="80" width="66" height="26" rx="5" fill="url(#pim-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="273.0" y="96.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Lancer</text>
  <rect x="240" y="124" width="720" height="92" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="144" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOURNAL</text>
  <rect x="290" y="134" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="314.5" y="144.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RÉUSSIE</text>
  <text x="254" y="166" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">08:00:01 INFO   nomaubl the platform import started (job)</text>
  <text x="254" y="182" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">08:00:04 INFO   PA · FA-2026-00123 · 9906 → 10</text>
  <text x="254" y="198" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">08:00:04 WARN   PA · FA-2026-00124 · 9906 → 9907</text>
  <text x="240" y="244" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXÉCUTIONS PRÉCÉDENTES</text>
  <rect x="240" y="254" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉBUT</text>
  <text x="400" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="540" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DURÉE</text>
  <text x="650" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAR</text>
  <text x="790" y="271.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="286" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">il y a 10 min</text>
  <rect x="400" y="291.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="425.5" y="302.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Réussie</text>
  <text x="540" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3s</text>
  <text x="650" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">planification</text>
  <text x="790" y="302.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="316" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="332.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">il y a 1 h</text>
  <rect x="400" y="321.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="425.5" y="332.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Échouée</text>
  <text x="540" y="332.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">5s</text>
  <text x="650" y="332.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="790" y="332.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">… ended with 1 error(s)</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lancer</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lance l'import dans NomaUBL</text>
  <line x1="200" y1="93.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Journal de l'exécution</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son état, rafraîchi en cours</text>
  <line x1="200" y1="187.0" x2="240" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
  <rect x="1000" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par facture</text>
  <text x="1010" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">9906 → 10 ou 9907</text>
  <line x1="1000" y1="187.0" x2="720" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exécutions précédentes</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à la main ou planifiées</text>
  <line x1="1000" y1="307.0" x2="960" y2="298" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pim-arrow)"/>
</svg>

---

## Lancement \{#run\}

**Synchronisation → Import plateforme** ouvre la page de la tâche *Import plateforme* : **Lancer**, le **Journal** de l'exécution avec son état, puis les **Exécutions précédentes** — début, état, durée, auteur (ou la planification), lignes et début de l'erreur ; un clic sur une exécution affiche son journal. Voir [La page de la tâche](../../liberty/nomaflow/jobs/run-from-menu.md#page).

**Lancer** démarre l'import dans NomaUBL et le suit jusqu'à ce que NomaUBL le termine ; un import déjà en cours dans NomaUBL est attendu, jamais lancé deux fois. Toutes les factures en `9906` sont vérifiées dans la même exécution : aucune sélection par facture — pour agir sur une facture, passer par les actions de ligne de [Au quotidien → E-Invoicing](../application/invoices.md). L'exécution **échoue quand NomaUBL termine l'import en erreur** : son alerte part. Ce que garde une exécution : [Ce que garde une exécution](./scheduled-jobs/overview.md#run-outcome).

Le même import s'exécute sur planification de deux façons — en choisir une seule :

- la tâche propre à NomaUBL **Import plateforme** dans les [Tâches planifiées](./scheduled-jobs/overview.md) — **Intervalle (minutes)** et la plage de silence dans son éditeur ;
- une planification de la tâche ci-dessus — voir [Tâches exécutées par Nomaflow](./scheduled-jobs/overview.md#nomaflow-jobs).

---

## Vue d'ensemble du pipeline

<svg viewBox="0 0 1000 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="imp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="imp-arrow-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4ade80"/></marker>
    <marker id="imp-arrow-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#f87171"/></marker>
    <marker id="imp-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="imp-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="imp-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="imp-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="imp-g-green" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4ade80" stopOpacity="0.18"/><stop offset="100%" stopColor="#4ade80" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="imp-g-red" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#f87171" stopOpacity="0.16"/><stop offset="100%" stopColor="#f87171" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="40" y="20" width="220" height="60" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Import plateforme</text>
  <text x="150" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">lancement ou planification</text>
  <rect x="40" y="110" width="220" height="60" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="150" y="134" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🔎 Requête base</text>
  <text x="150" y="152" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">factures en statut 9906</text>
  <line x1="150" y1="80" x2="150" y2="110" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <rect x="40" y="200" width="220" height="60" rx="10" fill="url(#imp-g-blue-strong)" stroke="#4a9eff" strokeWidth="2" strokeDasharray="6 3"/>
  <text x="150" y="224" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">🔁 Pour chaque 9906</text>
  <text x="150" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">boucle</text>
  <line x1="150" y1="170" x2="150" y2="200" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <rect x="320" y="200" width="290" height="60" rx="10" fill="url(#imp-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="465" y="224" fill="#4a9eff" fontSize="12" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">📡 GET /api/v1/sale/invoices/import/&#123;uuid&#125;</text>
  <text x="465" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">endpoint PA</text>
  <line x1="260" y1="230" x2="320" y2="230" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <text x="290" y="222" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">par facture</text>
  <rect x="660" y="200" width="180" height="60" rx="10" fill="url(#imp-g-blue)" stroke="#4a9eff" strokeWidth="2" strokeDasharray="6 3"/>
  <text x="750" y="224" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙ Résultat PA</text>
  <text x="750" y="244" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">décision</text>
  <line x1="610" y1="230" x2="660" y2="230" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#imp-arrow)"/>
  <rect x="320" y="320" width="240" height="80" rx="10" fill="url(#imp-g-green)" stroke="#4ade80" strokeWidth="1.5"/>
  <text x="440" y="346" fill="#4ade80" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✅ Statut → 10 Déposée</text>
  <text x="440" y="366" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">stockage UUID facture</text>
  <text x="440" y="384" fill="#4ade80" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">succès</text>
  <rect x="600" y="320" width="240" height="80" rx="10" fill="url(#imp-g-red)" stroke="#f87171" strokeWidth="1.5"/>
  <text x="720" y="346" fill="#f87171" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Statut → 9907 Rejet</text>
  <text x="720" y="366" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">stockage messages d'erreur</text>
  <text x="720" y="384" fill="#f87171" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">échec</text>
  <rect x="40" y="320" width="240" height="80" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="346" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⏳ Pas de changement</text>
  <text x="160" y="366" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">nouvelle tentative au passage suivant</text>
  <text x="160" y="384" fill="currentColor" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">en attente</text>
  <path d="M 720 260 L 720 295 L 440 295 L 440 320" stroke="#4ade80" strokeWidth="1.4" fill="none" markerEnd="url(#imp-arrow-green)"/>
  <line x1="750" y1="260" x2="720" y2="320" stroke="#f87171" strokeWidth="1.4" markerEnd="url(#imp-arrow-red)"/>
  <path d="M 680 260 L 680 280 L 160 280 L 160 320" stroke="#94a3b8" strokeWidth="1.4" fill="none" markerEnd="url(#imp-arrow-slate)"/>
  <path d="M 160 400 L 160 440 L 25 440 L 25 230 L 40 230" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#imp-arrow-slate)"/>
  <text x="50" y="432" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">itération suivante</text>
  <rect x="780" y="20" width="180" height="60" rx="10" fill="url(#imp-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="870" y="44" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📋 Logs agrégés</text>
  <text x="870" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">terminé</text>
  <path d="M 260 230 L 290 230 L 290 50 L 780 50" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="4 3" fill="none" markerEnd="url(#imp-arrow-slate)"/>
  <text x="540" y="42" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">en fin de boucle</text>
</svg>

Seules les factures en `9906` sont vérifiées — celles déjà en `10` ou `9907` sont ignorées. Lancer l'import plusieurs fois reste donc sans risque : aucune facture n'est traitée deux fois, aucun doublon n'est créé.

---

## Raison d'être de l'import

Certaines Plateformes Agréées renvoient un résultat synchrone au dépôt — la facture passe directement de l'état local avant dépôt à un état final côté plateforme (`10`, `9907`, etc.). Pour ces plateformes, l'import n'a pas d'utilité.

D'autres plateformes accusent réception immédiatement et importent en mode asynchrone : la facture reste en `9906` (en attente) côté local jusqu'à ce que le traitement d'import de la plateforme l'ait effectivement prise en charge. **Pour ces plateformes, l'import est le moyen de le confirmer** — sans lui, les factures en `9906` resteraient en attente indéfiniment côté local, même quand la plateforme les a depuis longtemps acceptées ou rejetées.

---

## Transitions de statut

L'import ne fait passer une facture que de `9906` vers l'un des trois états suivants :

| Depuis | Résultat plateforme | Vers | Effet |
|---|---|---|---|
| `9906` (en attente) | succès | `10` (Déposée) | L'UUID de facture attribué par la plateforme est enregistré sur la facture locale. |
| `9906` (en attente) | échec | `9907` (Import rejeté par la PA) | Les messages d'erreur renvoyés par la plateforme sont enregistrés sur la facture locale. |
| `9906` (en attente) | toujours en attente | `9906` (inchangé) | Pas de mise à jour — l'exécution suivante vérifie de nouveau. |

Un `9907` n'est **pas** un échec Schematron ou XSD (ces échecs bloquent le dépôt avant même d'atteindre le traitement d'import de la plateforme et produisent un autre statut). `9907` couvre les problèmes d'acceptation que la plateforme ne signale qu'au moment de l'import.

Voir la [Référence des statuts](../references/status-reference.mdx) pour le détail de chaque code.

---

## Résultats \{#results\}

Le journal de l'exécution compte une ligne par facture vérifiée, plus les lignes propres à l'exécution (`Niveau / Module / Message`). Une exécution sur une facture en `9906` produit typiquement au moins :

- une ligne `INFO` indiquant la facture vérifiée ;
- une ligne `SUCCESS` (passage à `10`), `WARNING` (passage à `9907`) ou `INFO` (toujours en attente) qui contient la réponse de la plateforme.

Quand l'appel à la plateforme échoue pour une raison de transport (réseau, expiration, identifiants), une ligne `ERROR` est journalisée et la facture reste en `9906` — une exécution ultérieure retente l'opération.

---

## Accès

Le menu **Synchronisation** est réservé au rôle *Administrateur de la facturation électronique* (voir [Rôles](../configuration/security/roles.md)), et la page de la tâche à qui peut lancer la tâche. NomaUBL vérifie en plus l'action **Lancer les traitements** (`integration.run`) dans le rôle NomaUBL de l'utilisateur.

---

## Conseils & bonnes pratiques

- **Planifier l'import.** Pour une plateforme à import asynchrone, une exécution toutes les 5 à 15 minutes est courante — par la tâche *Import plateforme* de NomaUBL ou par une planification de la tâche, jamais les deux.
- **Une exécution ne produit pas de dépôt en double.** Elle ne fait que lire — la plateforme renvoie le résultat d'import d'une facture déjà déposée. Lancer l'import à la main après une exécution planifiée reste sans risque.
- **Les factures en `9907` se corrigent ailleurs.** L'import signale seulement le rejet ; la correction (des données, puis un nouveau dépôt) passe par [Au quotidien → E-Invoicing](../application/invoices.md) (*Renvoyer*) ou par le traitement du fichier corrigé.
- **Distinguer l'import de la récupération des statuts.** La [récupération des statuts](./retrieve-statuses.md) traite les codes du cycle de vie (200, 201, 206, 207, 210, 213…) émis par la plateforme après l'import ; l'import ne traite que la confirmation asynchrone (9906 → 10 / 9907). Les deux s'exécutent sur planification, chacun avec son intervalle.
- **Une `9906` qui dure est un signal.** Si une facture reste en `9906` pendant plusieurs heures malgré les exécutions successives, la plateforme a vraisemblablement perdu le dépôt ou l'`uuid` ne correspond à rien de son côté. Consulter le tableau de bord de la plateforme avant de mettre en cause NomaUBL.
