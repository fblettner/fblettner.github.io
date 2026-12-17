---
title: Diagnostic
description: "Le diagnostic de NomaUBL sous IT → Diagnostic — règles en échec, événements d'intégration par événement ou par facture avec le détail de l'erreur, échecs, journal de traitement par exécution ou à plat, journal des intégrations des envois vers l'ERP — et le journal du serveur : le menu de chaque ligne pour suivre l'erreur ou interroger l'assistant, la pagination de NomaUBL sans plafond."
keywords: [NomaUBL, diagnostic, règles en échec, événements d'intégration, détail de l'erreur, échecs, journal de traitement, journal des intégrations, journal du serveur, erreurs, journaux, dépannage, assistant, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Diagnostic

Le **Diagnostic** rassemble tout ce qui a échoué et tout ce que le serveur a consigné. Accès : **IT → Diagnostic**, puis un écran par question ; le journal du serveur se trouve à côté, sous **IT → Journal du serveur**.

| Écran | Question traitée | Page |
|---|---|---|
| **Règles en échec** | Quelles règles de validation échouent sur la période, les plus fréquentes d'abord, telles que NomaUBL les décrit — chacune avec ses événements. | [Erreurs d'intégration](./integration-errors.md) |
| **Événements d'intégration** | Chaque constat de validation et d'intégration, du plus récent au plus ancien — une ligne par événement, ou regroupés **par facture** ; un événement ouvre sa facture, ou le détail de l'erreur. | [Erreurs d'intégration](./integration-errors.md#events) |
| **Échecs** | Tous les échecs dans une seule liste — validation, rejet, envoi, traitement, tâche —, non résolus seulement par défaut. | [Échecs](./failures.md) |
| **Journal de traitement** | Ce qu'a fait chaque exécution, fichier par fichier, étape par étape — ou chaque événement sur sa ligne. | [Journal de traitement](./processing-log.md) |
| **Journal des intégrations** | Chaque facture envoyée à un ERP et sa réponse — intégrée, refusée avec le motif, un test. | [Intégrations ERP → Journal des intégrations](../../management/erp-integrations.md#log) |
| **Journal du serveur** *(IT → Journal du serveur)* | La fin du journal du serveur de NomaUBL, par gravité et par module, relue toutes les 15 secondes. | [Journal du serveur](./server-log.md) |

L'usage de l'assistant, de l'auto-mapping et de Claude connecté par MCP est décrit dans [Utilisation de l'IA](./ai-usage.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 462" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="416" rx="14" fill="url(#nlg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Événements d'intégration</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Constats de validation et d'intégration de la période ; un événement ouvre sa facture, ou son détail.</text>
  <rect x="240" y="80" width="117" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="365" y="79" width="162" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="366" y="80" width="42" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="387.0" y="94.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <line x1="409" y1="84" x2="409" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="428.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="448" y1="84" x2="448" y2="98" stroke="#334155" strokeWidth="1"/>
  <text x="487.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégration</text>
  <rect x="543" y="86" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="560" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Non rapprochés seulement</text>
  <rect x="240" y="111" width="153" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="112" width="72" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="277.0" y="126.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Événements</text>
  <line x1="314" y1="116" x2="314" y2="130" stroke="#334155" strokeWidth="1"/>
  <text x="353.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Par facture</text>
  <rect x="401" y="112" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="411" y="126.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="539" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="567.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="602" y="112" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.5" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="665" y="112" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="701.0" y="126.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="240" y="146" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="330" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="440" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="500" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="570" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="680" y="163.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="178" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="183.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="273.0" y="194.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="330" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 09:12</text>
  <text x="440" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="500" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-12</text>
  <text x="680" y="194.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Adresse électronique de l'acheteur absente</text>
  <rect x="240" y="208" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="213.0" width="46" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="273.0" y="224.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Avert.</text>
  <text x="330" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">02/12 08:47</text>
  <text x="440" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1041</text>
  <text x="500" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="570" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-CO-15</text>
  <text x="680" y="224.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Total TVA différent de la ventilation</text>
  <rect x="240" y="238" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="243.0" width="46" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="273.0" y="254.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreur</text>
  <text x="330" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">01/12 18:03</text>
  <text x="440" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="500" y="254.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="570" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">JDE-LOOKUP</text>
  <text x="680" y="254.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Tiers introuvable dans le carnet d'adresses</text>
  <rect x="520" y="196" width="250" height="126" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="218" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Ouvrir la facture</text>
  <text x="534" y="240" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Ouvrir le détail de l'erreur</text>
  <text x="534" y="262" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Journal de traitement de ce fichier</text>
  <text x="534" y="284" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Seulement cette règle</text>
  <line x1="528" y1="291" x2="762" y2="291" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="306" fill="#a78bfa" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Demander à l'assistant</text>
  <rect x="600" y="332" width="340" height="66" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="612" y="350" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DÉTAIL DE L'ERREUR</text>
  <text x="612" y="368" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Niveau · règle et ce qu'elle vérifie · où et quand</text>
  <text x="612" y="384" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Ce qui a échoué · valeurs contrôlées</text>
  <text x="240" y="422" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Lignes par page 50 · 1–50 sur 12 480 — lues page par page et triées par NomaUBL</text>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux vues</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque événement, ou par facture</text>
  <line x1="200" y1="147.0" x2="238" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu de la ligne</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">suivre l'erreur</text>
  <line x1="200" y1="257.0" x2="520" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="20" y="402" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="417" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pagination</text>
  <text x="30" y="430" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">celle de NomaUBL, sans plafond</text>
  <line x1="200" y1="419.0" x2="236" y2="418" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="20" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="35" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Catégorie</text>
  <text x="1010" y="48" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tous, UBL ou intégration</text>
  <line x1="1000" y1="37.0" x2="527" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Non rapprochés</text>
  <text x="1010" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans facture rattachée</text>
  <line x1="1000" y1="83.0" x2="689" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Outils de la grille</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">filtrer, regrouper, exporter</text>
  <line x1="1000" y1="129.0" x2="739" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Demander à l'assistant</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la question cite la ligne</text>
  <line x1="1000" y1="267.0" x2="770" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
  <rect x="1000" y="342" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="357" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Détail de l'erreur</text>
  <text x="1010" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qui a échoué, valeurs contrôlées</text>
  <line x1="1000" y1="359.0" x2="940" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlg-arrow)"/>
</svg>

- **Chaque écran s'ouvre sur sa propre période** — les 30 derniers jours, les 7 derniers pour le journal de traitement —, modifiable avec le sélecteur de période de sa barre.
- **La catégorie en haut.** Sur *Règles en échec* et *Événements d'intégration* : **Tous**, **UBL** (les règles de validation) ou **Intégration** (les erreurs de traitement).
- **Les outils de la grille** — recherche, filtres avancés, vues, regroupement, colonnes et export — et, sur *Règles en échec* et *Échecs*, la vue **Lecture** : les lignes en cartes regroupées par source ou par jour, des pastilles avec leur nombre en haut, la ligne choisie lue à droite.
- **Depuis le tableau de bord.** Une ligne de la carte *Règles en échec* du tableau de bord [Exploitation](../dashboard.md) ouvre les événements d'intégration de cette règle sur la période du tableau de bord.

---

## Suivre une erreur \{#diagnostics-menu\}

Le menu d'une ligne propose les suites possibles, chaque entrée n'apparaissant que si la ligne porte ce dont elle a besoin :

| Entrée | Sur | Ouvre |
|---|---|---|
| **Ouvrir la facture** | Événements d'intégration, Échecs | La [fenêtre de la facture](../invoice-detail.md). |
| **Ouvrir le détail de l'erreur** | Événements d'intégration | La fiche de l'événement — le niveau, la règle et ce qu'elle vérifie, l'endroit et le moment, le document dans la mesure où il est connu, ce qui a échoué et les valeurs contrôlées —, qu'il désigne une facture ou non. |
| **Journal de traitement de ce fichier** | Événements d'intégration, Échecs | Le journal de traitement restreint au fichier. |
| **Son exécution dans les tâches planifiées** | Échecs | Pour l'échec d'une tâche, les lignes écrites par son exécution, comme dans les [tâches planifiées](../../sync/scheduled-jobs/overview.md). |
| **Seulement cette règle** / **Les événements de cette règle** | Événements d'intégration / Échecs | Les événements d'intégration de la règle sur la même période. |
| **Demander à l'assistant** | Règles en échec, Événements d'intégration, Échecs, Journal de traitement | L'[assistant](../ai-capabilities.md), avec une question qui reprend les valeurs de la ligne — niveau, source, règle, message, facture, fichier —, dans la langue de l'utilisateur. |

---

## Pagination de NomaUBL \{#diagnostics-paging\}

Les listes n'ont pas de plafond : elles sont lues page par page avec la pagination de NomaUBL (*1–50 sur 12 480*), et un tri sur une colonne est fait par NomaUBL sur toute la période — pour les événements d'intégration et le journal à plat. Les échecs restent du plus récent au plus ancien, seul ordre que NomaUBL leur donne ; les exécutions du journal de traitement sont appariées sur toute la période, puis triées et paginées.

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique, ainsi que le rôle développeur, voient le diagnostic. Le journal du serveur est réservé à l'administrateur. *Demander à l'assistant* est proposé aux utilisateurs dont le rôle autorise l'assistant. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Partir des Échecs** pour savoir ce qui reste à corriger : la liste rassemble tous les types d'échec et écarte ceux déjà résolus.
- **Partir des règles en échec** quand une règle de validation domine : la règle la plus fréquente d'abord, puis *Ses événements*, puis la facture.
- **Interroger l'assistant depuis la ligne.** La question cite déjà la règle, le message et la facture : la réponse part de l'erreur elle-même.
- **Consulter le détail de l'erreur d'un événement non rapproché** avant de chercher dans les journaux : il indique ce qui a échoué et les valeurs contrôlées.
- **Le journal de traitement pour un fichier**, le **journal du serveur pour le serveur** — une exécution en échec apparaît dans le premier, une exception ou un problème de connexion dans le second.
