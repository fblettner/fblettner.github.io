---
title: Renvoi automatique
description: "NomaUBL Synchronisation → Tâches planifiées → Renvoi automatique : une fois par jour, toutes les factures dans les statuts d'erreur technique choisis (9904 par défaut à 03:00) sont renvoyées à la Plateforme Agréée, avec une fenêtre sur la date de facture, une pause entre deux envois et plusieurs envois simultanés ; chaque facture passe par les règles de renvoi."
keywords: [NomaUBL, renvoi automatique, reprise auto, renvoi nocturne, échec d'envoi, statut 9904, 9907, Plateforme Agréée, renvoi PA, tâche planifiée, cadencement, envois simultanés, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Renvoi automatique

Une tâche **Renvoi automatique** renvoie à la Plateforme Agréée (PA), une fois par jour, toutes les factures qui se trouvent dans les statuts choisis. La tâche habituelle renvoie à 03:00 les factures en *Échec d'envoi* (`9904`), pour que ce qui a échoué dans la journée — indisponibilité de la plateforme, délai dépassé — reparte avant le matin.

Accès : **Synchronisation → Tâches planifiées**, **Changer ses réglages** sur une tâche de nature *Reprise*, ou **Nouvelle tâche → Renvoi automatique** pour en créer une. **Enregistrer et appliquer** recharge aussitôt les planifications, sans redémarrage du serveur.

Plusieurs tâches peuvent coexister, chacune avec son heure et ses statuts. La tâche emprunte le même renvoi que le bouton **Tout renvoyer** de la carte *Échec d'envoi* du [Tableau de bord IT](../../application/tech-dashboard.md), et chaque facture passe par les [règles de renvoi](../../application/invoices.md#resend-reprocess-rules). Le fonctionnement est identique quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP spécifique : c'est l'UBL enregistré pour chaque facture qui est renvoyé.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="art-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="art-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="art-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="art-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="310" rx="14" fill="url(#art-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Renvoi automatique · retry-send-failed</text>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="240" y="84" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Échecs d'envoi, chaque nuit</text>
  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUTS RENVOYÉS</text>
  <rect x="240" y="136" width="166" height="44" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="252" y="145" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,150.5 L256.8,152.8 L260.8,148" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="154" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">9904</text>
  <text x="269" y="171" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Échec d'envoi</text>
  <rect x="417" y="136" width="166" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="429" y="145" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="446" y="154" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">9907</text>
  <text x="446" y="171" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Échec d'import PA</text>
  <rect x="594" y="136" width="166" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="606" y="145" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="623" y="154" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">9909</text>
  <text x="623" y="171" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Échec d'export PA</text>
  <text x="240" y="200" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Les erreurs techniques (jamais 9905 : un échec de validation n'est pas renvoyé).</text>
  <line x1="776" y1="70" x2="776" y2="262" stroke="#1f2937" strokeWidth="1"/>
  <rect x="790" y="77" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,82.5 L794.8,84.8 L798.8,80" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="86" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <text x="790" y="112" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="790" y="134" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Chaque jour à</text>
  <rect x="970" y="121" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="135.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">03:00</text>
  <text x="790" y="160" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Factures des</text>
  <rect x="970" y="147" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="161.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">0</text>
  <text x="1016" y="160" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">derniers jours</text>
  <text x="790" y="186" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">À QUEL RYTHME</text>
  <text x="790" y="208" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">En même temps</text>
  <rect x="970" y="195" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="209.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">4</text>
  <text x="790" y="234" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Pause entre deux</text>
  <rect x="970" y="221" width="50" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="235.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">100</text>
  <text x="1026" y="234" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">ms</text>
  <rect x="240" y="222" width="520" height="42" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="240" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Chaque jour à 03:00, les factures en 9904 (toutes dates) sont renvoyées,</text>
  <text x="252" y="255" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">4 à la fois.</text>
  <line x1="240" y1="280" x2="1080" y2="280" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="292" width="72" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="306.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="830" y="292" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="870.0" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="920" y="292" width="160" height="22" rx="5" fill="url(#art-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="306.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer et appliquer</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affichée dans la liste</text>
  <line x1="200" y1="97.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Statuts renvoyés</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">erreurs techniques cochées</text>
  <line x1="200" y1="167.0" x2="240" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La phrase</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que fera la tâche</text>
  <line x1="200" y1="245.0" x2="240" y2="243" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1130" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">décochée : gardée, jamais lancée</text>
  <line x1="1120" y1="87.0" x2="850" y2="82" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quand</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">heure · fenêtre de dates</text>
  <line x1="1120" y1="147.0" x2="1040" y2="134" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À quel rythme</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">envois simultanés · pause</text>
  <line x1="1120" y1="217.0" x2="1030" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
  <rect x="1120" y="286" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="301" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer et appliquer</text>
  <text x="1130" y="314" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">planifications rechargées</text>
  <line x1="1120" y1="303.0" x2="1080" y2="303" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#art-arrow)"/>
</svg>

---

## Champs

L'éditeur se lit comme une phrase : à gauche, ce qui est renvoyé ; sur le côté, l'activation, l'heure et le rythme ; en dessous, la phrase qui résume le tout — *Chaque jour à 03:00, les factures en 9904 (toutes dates) sont renvoyées, 4 à la fois.*

### Ce qui est renvoyé

| Champ | Défaut | Description |
|---|---|---|
| **Nom** | — | Saisi à la création (**Nouvelle tâche**) : lettres, chiffres, `-` et `_`. Il identifie la tâche dans les Tâches planifiées. |
| **Description** | vide | Texte libre : ce que couvre la tâche. |
| **Statuts renvoyés** | `9904` | Une carte par statut du groupe *Erreur – technique* du [catalogue des statuts](../../configuration/system/statuses.md), cochée ou non ; jamais `9905` — un échec de validation n'est pas renvoyé. Plusieurs statuts s'additionnent. Aucun coché : rien n'est renvoyé. |

Un renvoi n'accepte que les statuts internes `99xx` autres que `9905`, `9911` et `9913` (voir les [règles de renvoi](../../application/invoices.md#resend-reprocess-rules)) :

| Code | Libellé | Renvoyée ? |
|---|---|---|
| `9904` | *Échec d'envoi à la PA* | Oui — la cible habituelle. |
| `9907` | *Échec d'import par la PA* | Oui. |
| `9909` | *Échec d'export par la PA* | Oui. |
| `9905` | *Échec de validation* | Non proposé — un UBL en échec de validation n'est jamais envoyé : corriger la facture, ou lancer un [retraitement complet](../../application/invoices.md#reprocess), qui le valide de nouveau. |
| `213` | *Rejetée* | Non — statut de la plateforme, refusé par le renvoi et compté en échec. Une `213` pour motif d'adressage (`ADR_ERR`, `REJ_ADR`, `DEST_INC`) se rouvre par [Corriger destinataire](../../application/invoice-detail.md#fix-buyer), qui la revalide et peut la renvoyer. |

### Heure et rythme

| Champ | Défaut | Description |
|---|---|---|
| **Active** | cochée | Décochée, la tâche est conservée mais jamais lancée par sa planification. |
| **Chaque jour à** | `03:00` | Heure de l'exécution quotidienne, à l'heure du serveur, saisie d'un bloc (`3`, `3:05`, `0305` sont aussi lus). Décaler les minutes évite que deux tâches démarrent ensemble. |
| **Factures des … derniers jours** | `0` | Ne garde que les factures dont la **date de facture** tombe dans les N derniers jours. `0` garde toutes les factures des statuts choisis. |
| **En même temps** | `4` | Nombre d'envois menés simultanément (1 à 8). `1` envoie les factures l'une après l'autre. |
| **Pause entre deux (ms)** | `100` | Pause entre deux envois. À augmenter quand la plateforme limite le débit ; `0` envoie sans pause. La pause s'applique à chaque envoi simultané : le débit vers la plateforme vaut donc environ *envois simultanés ÷ pause*. |

Les [limites de requêtes](../../configuration/api-connectors.md) du connecteur s'ajoutent à ces réglages.

---

## Déroulement à l'heure prévue

1. La tâche sélectionne les factures dont le statut fait partie des codes choisis, restreintes aux N derniers jours de date de facture si ce réglage est renseigné — jusqu'à 100 000 factures par exécution.
2. Chaque facture est renvoyée selon les [règles de renvoi](../../application/invoices.md#resend-reprocess-rules) : type de document *Ne pas envoyer*, UBL absent, échec de validation ou statut de la plateforme → échec, sans appel à la plateforme.
3. L'exécution se termine par un résumé `ok=… fail=… of …`, affiché comme message de l'exécution dans l'[historique](./overview.md#runs) de la tâche.

**Lancer maintenant**, dans les Tâches planifiées, déclenche la tâche immédiatement avec ses réglages en cours ; la prochaine exécution planifiée reste inchangée. Une exécution manquée pendant un arrêt du serveur n'est pas rattrapée : la suivante part à son heure habituelle.

---

## Conseils & bonnes pratiques

- **Une tâche sur 9904 suffit le plus souvent.** N'en ajouter une que pour une autre heure ou d'autres statuts.
- **Laisser `213` de côté.** Une `213` est toujours refusée par le renvoi ; un rejet d'adressage passe par Corriger destinataire.
- **Décaler les minutes.** Deux tâches à la même minute se disputent les connexions à la base et la plateforme.
- **Augmenter l'attente en cas de `429`.** Une réponse *Too Many Requests* de la plateforme signale un débit trop élevé : augmenter la pause ou réduire les envois simultanés.
- **Décocher Active plutôt que supprimer** pendant une indisponibilité connue de la plateforme : la tâche reste visible et se réactive facilement.
