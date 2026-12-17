---
title: Contrôles du cycle de vie
description: "Planifier le contrôle d'intégrité du cycle de vie de NomaUBL (enregistrer les statuts de la plateforme manqués par la relève) et son contrôle d'ordre (remettre en ordre les événements enregistrés dans le désordre) pour une exécution quotidienne sans opérateur — une tâche Contrôle du cycle de vie modifiée depuis les Tâches planifiées, les mêmes réparations que les écrans du menu Intégrité, et les modes CLI équivalents pour un cron."
keywords: [NomaUBL, contrôles du cycle de vie, contrôle du cycle de vie, contrôle d'intégrité, contrôle d'ordre, récupération de statuts, tâches planifiées, cron, status-integrity, status-order-check, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Contrôles du cycle de vie

Un **contrôle du cycle de vie** est une tâche planifiée qui exécute les deux contrôles de maintenance du cycle de vie **chaque jour, sans opérateur** — les mêmes contrôles que les écrans du menu [Intégrité](../retrieve-statuses.md#integrity-checks) :

- le **contrôle d'intégrité** — retrouve les événements de statut livrés par la Plateforme Agréée mais manqués par la relève régulière, et les enregistre ;
- le **contrôle d'ordre** — retrouve les événements de cycle de vie enregistrés dans le désordre et les remet en ordre.

Les deux peuvent être relancés sans effet de bord et respectent l'ordre chronologique : relancer un contrôle sur un cycle de vie déjà propre ne change rien, des fenêtres qui se recouvrent sont donc sans risque.

Accès : **Synchronisation → Tâches planifiées** — une tâche de type *Contrôle du cycle de vie* → **Changer ses réglages** ; **Nouvelle tâche** → *Contrôle du cycle de vie — intégrité et ordre des statuts* pour en créer un. Plusieurs contrôles peuvent coexister, par exemple une réparation nocturne et un rapport hebdomadaire plus large. Ce que partagent toutes les tâches de la liste — lancement immédiat, pause, historique des exécutions, cadre de l'éditeur — est décrit dans [Tâches planifiées](./overview.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 350" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lck-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lck-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lck-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lck-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="310" rx="14" fill="url(#lck-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôle du cycle de vie · nightly-check</text>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="240" y="84" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Rapprochement nocturne</text>
  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QUI EST CONTRÔLÉ</text>
  <rect x="240" y="136" width="255" height="52" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="252" y="147" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,152.5 L256.8,154.8 L260.8,150" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="156" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Intégrité avec la plateforme</text>
  <text x="269" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Statuts livrés mais manqués par la relève…</text>
  <rect x="505" y="136" width="255" height="52" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="517" y="147" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M519.5,152.5 L521.8,154.8 L525.8,150" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="534" y="156" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Ordre du cycle de vie</text>
  <text x="534" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Événements enregistrés dans le désordre…</text>
  <rect x="240" y="198" width="255" height="52" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="252" y="209" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="218" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Enregistrer / nettoyer ce qui est trouvé</text>
  <text x="269" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Non coché : seulement signalé, dans le journal.</text>
  <rect x="505" y="198" width="255" height="52" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="517" y="209" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="534" y="218" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Envoyer les notifications</text>
  <text x="534" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les règles se déclenchent pour les statuts remis.</text>
  <line x1="776" y1="70" x2="776" y2="262" stroke="#1f2937" strokeWidth="1"/>
  <rect x="790" y="77" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M792.5,82.5 L794.8,84.8 L798.8,80" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="807" y="86" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <text x="790" y="116" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="790" y="141" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Chaque jour à</text>
  <rect x="970" y="128" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="142.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">03:00</text>
  <text x="790" y="171" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Factures des</text>
  <rect x="970" y="158" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="980" y="172.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1</text>
  <text x="1016" y="171" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">derniers jours</text>
  <rect x="790" y="190" width="270" height="60" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="802" y="210" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Chaque jour à 03:00, les factures des 1</text>
  <text x="802" y="224" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">dernier(s) jour(s) sont contrôlées : intégrité</text>
  <text x="802" y="238" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">avec la plateforme, ordre du cycle de vie.</text>
  <line x1="240" y1="280" x2="1080" y2="280" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="292" width="72" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="276.0" y="306.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="830" y="292" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="870.0" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="920" y="292" width="160" height="22" rx="5" fill="url(#lck-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1000.0" y="306.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer et appliquer</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affichée dans la liste</text>
  <line x1="200" y1="97.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qui est contrôlé</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cartes cochées ou non</text>
  <line x1="200" y1="167.0" x2="240" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Signaler ou réparer</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">coché : réparé</text>
  <line x1="200" y1="247.0" x2="240" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1130" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">décochée : gardée, jamais lancée</text>
  <line x1="1120" y1="87.0" x2="850" y2="82" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quand</text>
  <text x="1130" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une heure · fenêtre en jours</text>
  <line x1="1120" y1="157.0" x2="1040" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La phrase</text>
  <text x="1130" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que fera la tâche</text>
  <line x1="1120" y1="227.0" x2="1060" y2="220" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
  <rect x="1120" y="286" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="301" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer et appliquer</text>
  <text x="1130" y="314" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">planifications rechargées</text>
  <line x1="1120" y1="303.0" x2="1080" y2="303" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lck-arrow)"/>
</svg>

---

## L'éditeur du contrôle \{#editor\}

L'éditeur se lit comme une phrase : **ce qui est contrôlé** à gauche, **s'il s'exécute et quand** à droite, et en dessous une phrase qui le résume — *Chaque jour à 03:00, les factures des 1 dernier(s) jour(s) sont contrôlées : intégrité avec la plateforme, ordre du cycle de vie.*

| Champ | Description |
|---|---|
| **Description** | Texte libre affiché dans la liste (par exemple *Rapprochement nocturne*). |
| **Ce qui est contrôlé** | Quatre cartes, cochées ou non (ci-dessous). |
| **Active** | Décochée : le contrôle reste dans la liste mais ne s'exécute jamais — la phrase indique alors *Inactive — rien ne s'exécute tant que Active n'est pas coché.* |
| **Chaque jour à** | Heure d'exécution, dans le fuseau du serveur, saisie dans un seul champ (`03:00`). |
| **Factures des … derniers jours** | La fenêtre du contrôle d'intégrité. Les événements de la plateforme de ces jours sont relus ; relire ce qui est déjà enregistré ne change rien, une large fenêtre est donc sans risque. |

| Carte | Effet |
|---|---|
| **Intégrité avec la plateforme** | Les statuts livrés par la plateforme mais manqués par la relève sont retrouvés. |
| **Ordre du cycle de vie** | Les événements enregistrés dans le désordre sont retrouvés. |
| **Enregistrer / nettoyer ce qui est trouvé** | Cochée : les statuts manquants sont remis à leur place et les événements dans l'ordre. Décochée : seulement signalé, dans le journal du serveur. |
| **Envoyer les notifications** | Les [règles de notification](../../management/notification-rules.md) se déclenchent pour les statuts remis. |

Si aucune des deux premières cartes n'est cochée, la phrase indique *rien n'est contrôlé : cochez ce qu'il faut contrôler*.

**Enregistrer et appliquer** enregistre le contrôle et recharge aussitôt les planifications de NomaUBL, sans redémarrage du serveur. **Supprimer** le retire, après confirmation. **Annuler** demande confirmation quand quelque chose a été modifié.

Le nom d'un nouveau contrôle s'écrit avec des lettres, des chiffres, `-` et `_` : il devient le nom de son fichier dans NomaUBL.

Le contrôle planifié interroge toujours tous les points d'accès du cycle de vie et ne remplace jamais un statut existant : les options **Point d'accès du cycle de vie** et **Remplacer le statut existant** sont propres au contrôle manuel [Intégrité des statuts](../retrieve-statuses.md#status-integrity).

:::info[Signaler d'abord, réparer ensuite]
Démarrer un nouveau contrôle avec **Enregistrer / nettoyer ce qui est trouvé** décoché et lire ce que signalent quelques exécutions avant de la cocher — les écrans [Intégrité des statuts](../retrieve-statuses.md#status-integrity) et [Ordre du cycle de vie](../retrieve-statuses.md#lifecycle-order) montrent précisément quels événements seraient enregistrés ou remis en ordre.
:::

---

## Ligne de commande

Les deux mêmes contrôles s'exécutent en ligne de commande, pour un cron hors du serveur web :

```bash
# Contrôle d'intégrité — enregistrer les statuts manquants de la plateforme
java -jar nomaubl.jar -status-integrity <configFile> [--lookback <days>] [--since <ISO>] [--until <ISO>] [--company <kco>] [--apply] [--notify]

# Contrôle d'ordre — remettre en ordre les événements enregistrés dans le désordre
java -jar nomaubl.jar -status-order-check <configFile> [--apply]
```

| Option | Effet |
|---|---|
| **`--lookback <days>`** | Fenêtre d'intégrité en jours (par défaut : le dernier jour). |
| **`--since <ISO>`** | Début de la fenêtre, sous forme d'instant ISO (par exemple `2026-09-01T00:00:00Z`) ; prioritaire sur `--lookback`. |
| **`--until <ISO>`** | Fin de la fenêtre. |
| **`--company <kco>`** | Une seule société. |
| **`--apply`** | Applique les réparations ; sans elle, simple rapport. |
| **`--notify`** | Déclenche les règles de notification pour les statuts enregistrés (intégrité seulement). |

---

## Conseils & bonnes pratiques

- **Une réparation nocturne, un rapport plus large.** Une réparation sur `1` jour chaque nuit garde le cycle de vie à jour ; un contrôle hebdomadaire sur `7` jours, *Enregistrer / nettoyer ce qui est trouvé* décoché, rattrape ce que la fenêtre nocturne a manqué sans modifier aucune donnée de lui-même.
- **Les réparations sont celles des écrans Intégrité.** Rien ici ne fait plus que les contrôles manuels [Intégrité des statuts et Ordre du cycle de vie](../retrieve-statuses.md#integrity-checks) — la tâche ne fait que les planifier.
- **Laisser les notifications décochées pour les grands rattrapages.** Enregistrer une large fenêtre avec *Envoyer les notifications* (ou `--notify`) peut inonder les destinataires de transitions passées ; ne la cocher que sur l'étroite fenêtre nocturne.
