---
title: Répétitions et bascule
description: "Exécutions d'un plan de bascule de Liberty Next : une répétition sur un environnement inférieur, puis la bascule — les tâches de la fenêtre copiées et suivies en direct (horloge depuis T0, avance ou retard, fin prévue, Commencer / Fait / Échec / À revoir / Sauter, notes et journal, filtrées par application ou par entité), responsables et contributeurs prévenus quand leur tâche peut commencer, exécutions comparées au plan phase par phase, leçons, durées réelles reprises dans le plan."
keywords: [Liberty Next, plan de bascule, répétition, répétition générale, bascule, exécution, suivi en direct, go / no-go, retour arrière, retour d'expérience, notifications]
---

# Répétitions et bascule

Une **exécution** est un passage de la fenêtre d'un [plan de bascule](./overview.md) : une **répétition** sur un environnement inférieur, autant que nécessaire, puis la **bascule** elle-même. Elle se lance depuis la vue **Exécutions** du plan, se suit en direct pendant la nuit, puis se compare au plan et aux autres exécutions.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 445" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="col-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="col-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="col-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="col-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="384" rx="14" fill="url(#col-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="273.5" y="50.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">← Le plan</text>
  <text x="320" y="45" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Montée de version ERP — week-end · Répétition 1</text>
  <text x="320" y="60" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Répétition · PY920 · T0 2026-11-28 17:35 · actualisé toutes les 30 s</text>
  <rect x="734" y="66" width="226" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="847.0" y="80.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler l'exécution (no-go, retour arrière)</text>
  <rect x="611" y="66" width="117" height="22" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="669.5" y="80.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminer l'exécution</text>
  <rect x="541" y="68" width="58" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="570.0" y="80.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En cours</text>
  <rect x="240" y="96" width="250" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="112" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DEPUIS T0</text>
  <text x="252" y="140" fill="#e2e8f0" fontSize="22" fontWeight="700" fontFamily="system-ui, sans-serif">T+5:07</text>
  <rect x="252" y="150" width="226" height="7" rx="3.5" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <rect x="252" y="150" width="118" height="7" rx="3.5" fill="#4a9eff"/>
  <rect x="430" y="149" width="2" height="9" fill="#fb923c"/>
  <text x="252" y="172" fill="#fb923c" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">0 h 25 de retard sur le plan</text>
  <text x="252" y="183" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">fin prévue 2026-11-29 04:00 · doit finir 2026-11-29 07:35</text>
  <rect x="500.0" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="509.0" y="118" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">5 / 21</text>
  <text x="509.0" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">FAITES</text>
  <rect x="593.2" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="602.2" y="118" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="602.2" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">EN COURS</text>
  <rect x="686.4" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="695.4" y="118" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="695.4" y="134" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">ATTENDENT UNE</text>
  <text x="695.4" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DÉCISION</text>
  <rect x="779.6" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="788.6" y="118" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="788.6" y="134" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PEUVENT</text>
  <text x="788.6" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">COMMENCER</text>
  <rect x="872.8" y="96" width="87.2" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="881.8" y="118" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">14</text>
  <text x="881.8" y="143" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">À VENIR</text>
  <rect x="240" y="198" width="440" height="104" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="216" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">MAINTENANT</text>
  <line x1="246" y1="226" x2="674" y2="226" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241" y="228" width="2.5" height="32" fill="#f87171"/>
  <text x="252" y="242" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.06</text>
  <text x="292" y="241" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Sauvegarde des bases</text>
  <rect x="292" y="246" width="48" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="316.0" y="255.7" fill="#4a9eff" fontSize="6.8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En cours</text>
  <text x="346" y="256" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">DBA · 1 h 00 · Commencée 2026-11-28 21:42</text>
  <rect x="621" y="234" width="49" height="19" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="645.5" y="247.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">À revoir</text>
  <rect x="581" y="234" width="36" height="19" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="599.0" y="247.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Échec</text>
  <rect x="546" y="234" width="31" height="19" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="561.5" y="247.0" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fait</text>
  <line x1="246" y1="262" x2="674" y2="262" stroke="#1f2937" strokeWidth="1"/>
  <rect x="241" y="264" width="2.5" height="32" fill="#f87171"/>
  <text x="252" y="278" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.07</text>
  <text x="292" y="277" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Instantané des bases (retour arrière)</text>
  <rect x="292" y="282" width="82" height="13" rx="6.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="333.0" y="291.7" fill="#c084fc" fontSize="6.8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">peuvent commencer</text>
  <text x="380" y="292" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">CNC · MJONES · 0 h 30</text>
  <rect x="630" y="270" width="40" height="19" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="650.0" y="283.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Sauter</text>
  <rect x="595" y="270" width="31" height="19" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="610.5" y="283.0" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fait</text>
  <rect x="537" y="270" width="54" height="19" rx="5" fill="url(#col-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="564.0" y="283.0" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Commencer</text>
  <rect x="690" y="198" width="270" height="194" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="702" y="216" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUI S'EST PASSÉ</text>
  <rect x="702" y="226" width="196" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="712" y="240.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Écrire dans le journal…</text>
  <rect x="904" y="226" width="46" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="927.0" y="240.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Ajouter</text>
  <text x="702" y="264" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:42</text>
  <text x="754" y="264" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace"></text>
  <text x="786" y="264" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">prévenu — JSMITH (2.1.07)</text>
  <text x="950" y="264" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">MJONES</text>
  <text x="702" y="284" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:42</text>
  <text x="754" y="284" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace">2.1.06</text>
  <text x="786" y="284" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">En cours</text>
  <text x="950" y="284" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">MJONES</text>
  <text x="702" y="304" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:41</text>
  <text x="754" y="304" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace">2.1.05</text>
  <text x="786" y="304" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">Faite</text>
  <text x="950" y="304" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">MJONES</text>
  <text x="702" y="324" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:20</text>
  <text x="754" y="324" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace"></text>
  <text x="786" y="324" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">note — DBA d'astreinte</text>
  <text x="950" y="324" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="702" y="344" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 21:15</text>
  <text x="754" y="344" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace">2.1.04</text>
  <text x="786" y="344" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">Faite</text>
  <text x="950" y="344" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="702" y="364" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">11-28 17:35</text>
  <text x="754" y="364" fill="#94a3b8" fontSize="7.2" fontFamily="ui-monospace, monospace"></text>
  <text x="786" y="364" fill="#cbd5e1" fontSize="7.6" fontFamily="system-ui, sans-serif">exécution lancée — Répétition 1</text>
  <text x="950" y="364" fill="#64748b" fontSize="7" textAnchor="end" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="240" y="312" width="440" height="80" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="330" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TOUTES LES TÂCHES DE L'EXÉCUTION</text>
  <text x="252" y="352" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.02</text>
  <text x="292" y="352" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Attendre la fin de la chaîne batch</text>
  <text x="520" y="352" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">1 h 00</text>
  <text x="560" y="352" fill="#f87171" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">1 h 18</text>
  <rect x="600" y="340" width="54" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="607" y="352.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Faite ▾</text>
  <rect x="658" y="340" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="667" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <text x="252" y="376" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">2.1.03</text>
  <text x="292" y="376" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Suspendre les jobs planifiés</text>
  <text x="520" y="376" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">0 h 20</text>
  <text x="560" y="376" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">0 h 20</text>
  <rect x="600" y="364" width="54" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="607" y="376.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Faite ▾</text>
  <rect x="658" y="364" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="667" y="376.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retour au plan</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la vue Exécutions</text>
  <line x1="200" y1="47.0" x2="240" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Horloge depuis T0</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avance ou retard, fin prévue</text>
  <line x1="200" y1="137.0" x2="252" y2="166" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Maintenant</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic par statut</text>
  <line x1="200" y1="247.0" x2="292" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="20" y="372" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="387" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pris / prévu</text>
  <text x="30" y="400" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">en rouge au-delà de 10 %</text>
  <line x1="200" y1="389.0" x2="572" y2="356" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Terminer ou annuler</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no-go, retour arrière</text>
  <line x1="1000" y1="57.0" x2="960" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Où en est l'exécution</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">actualisé toutes les 30 s</text>
  <line x1="1000" y1="137.0" x2="960" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le journal</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statuts, notes, qui est prévenu</text>
  <line x1="1000" y1="247.0" x2="960" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
  <rect x="1000" y="398" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="413" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">✎ Commenter une tâche</text>
  <text x="1010" y="426" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">repris comme leçon</text>
  <line x1="1000" y1="415.0" x2="678" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#col-arrow)"/>
</svg>

---

## Lancer une exécution \{#start\}

La vue **Exécutions** propose **Lancer une répétition** et **Lancer la bascule**. Les deux ouvrent la même fenêtre :

| Champ | Contenu |
|---|---|
| **Nom** | Vide : *Rehearsal 1*, *Rehearsal 2*… ou *Go-live*. |
| **Environnement** | Le lieu de l'exécution, en texte libre — `PY920`, `PP — répétition générale`. |
| **T0 réel (vide : maintenant)** | L'heure de début réelle — pour une exécution saisie après coup. |

**Lancer** copie dans l'exécution les tâches des phases de la fenêtre et ouvre son suivi en direct. Une modification ultérieure du plan ne change pas une exécution déjà lancée. Un plan sans tâche dans sa fenêtre ne peut pas être exécuté. Lancer la bascule d'un plan *Brouillon* ou *Planifié* le passe *En cours*.

### Les exécutions d'un plan

La vue **Exécutions** les présente de la plus récente à la plus ancienne :

| Colonne | Contenu |
|---|---|
| **Exécution** | Son nom — un clic ouvre son suivi en direct. |
| **Type** | *Répétition* ou *Bascule*. |
| **Environnement** | Tel que saisi. |
| **T0** | Son heure de début. |
| **Faites** | Les tâches faites ou sautées, sur les tâches de l'exécution. |
| **Pris / prévu** | La durée réelle — la durée attendue tant qu'elle est en cours — face à la durée du plan. |
| **Par rapport au plan** | Retard (en rouge), avance, ou dans le plan. |
| **État** | *En cours*, *Terminée* ou *Annulée*. |

---

## Le suivi en direct \{#live\}

L'en-tête cite le plan et l'exécution, son type, son environnement et son T0. Tant que l'exécution est en cours, la page est **actualisée toutes les 30 s**.

### Où en est l'exécution

- **L'horloge** : le temps écoulé depuis T0 (`T+5:07`), avec une barre du temps passé sur la durée attendue, la durée du plan repérée dessus.
- **Avance ou retard** : `0 h 25 de retard sur le plan`, `… d'avance sur le plan` ou `dans le plan` — la fin recalculée avec les durées réelles déjà connues, face à celle du plan.
- **fin prévue** et **doit finir** — le T0 de l'exécution augmenté du temps que le plan accorde.
- **Les chiffres** : tâches **faites**, **en cours**, qui **attendent une décision** (à revoir ou en échec), qui **peuvent commencer**, et **à venir**.

Une tâche **peut commencer** quand ce qu'elle attend est fait ou sauté ; une tâche qui n'attend rien peut commencer quand les phases de la fenêtre qui précèdent la sienne sont terminées.

Sur un plan dont les tâches portent une application ou une entité, **Toutes les applications** et **Toutes les entités** restreignent les listes du suivi à un système ou à une société, avec le nombre de tâches de l'exécution affichées ; les chiffres restent ceux de l'exécution entière.

### Maintenant \{#now\}

*Ce qui est en cours, ce qui attend, ce qui peut commencer.* Les tâches en échec, à revoir, en cours et celles qui peuvent commencer — dans cet ordre —, chacune avec son application, son entité et son fichier, son équipe, son responsable, sa durée et son heure de début, et les boutons de l'étape suivante :

| La tâche est | Boutons |
|---|---|
| À faire (peut commencer) | **Commencer**, **Fait**, **Sauter** |
| En cours | **Fait**, **Échec**, **À revoir** |
| À revoir ou en échec | **Commencer**, **Fait**, **Sauter** |

Chaque clic enregistre son auteur et son heure, fixe le début ou la fin de la tâche, et inscrit le changement au journal.

### Toutes les tâches de l'exécution

Toutes les tâches de l'exécution avec leur phase et leur section, l'équipe et le responsable, la durée prévue, **Pris / prévu** — en rouge quand une tâche a dépassé sa durée prévue de plus de 10 % —, l'heure de début, le statut et les **Commentaires, preuves**. Pendant l'exécution, chaque statut se modifie dans sa liste, **Remettre à faire** compris, et le crayon à côté d'un commentaire ouvre *Commentaire sur 2.1.03* — *Ce que cette tâche a appris : la comparaison des exécutions le liste comme leçon.* L'enregistrement écrit le commentaire sur la tâche et une note au journal ; un commentaire seul ne change pas l'auteur de la tâche.

### Le journal \{#log\}

*Ce qui s'est passé* présente les 200 derniers événements, du plus récent au plus ancien : chaque changement de statut, les notes, le début et la fin de l'exécution, et les personnes prévenues — avec l'heure, le code de la tâche et l'utilisateur. **Écrire dans le journal…** ajoute une note (Entrée ou **Ajouter**) ; la comparaison reprend ces notes comme leçons, avec les commentaires des tâches.

---

## Qui est prévenu \{#notify\}

Quand un statut libère des tâches — ce qu'elles attendaient vient d'être terminé ou sauté —, le **responsable** et les **contributeurs** de chaque tâche libérée sont prévenus qu'elle peut commencer, chacun une seule fois, selon les [ressources](./views.md#resources) du plan :

| La personne est | Prévenue |
|---|---|
| Un utilisateur de Liberty — une ressource liée à un utilisateur, ou un nom qui est un identifiant | Dans la boîte de réception de la cloche, et par mail quand un compte de messagerie est configuré (voir [Ce que voient les utilisateurs](../../nomaflow/notifications.md#inbox)). |
| Une ressource avec un e-mail, sans utilisateur Liberty | Par mail, à cette adresse. |
| Ni l'un ni l'autre | Pas prévenue. |

Le message ouvre le suivi en direct de l'exécution. Le journal enregistre `prévenu — <personne> (<code>)`. Une notification en échec n'interrompt jamais l'exécution.

---

## Terminer, annuler ou supprimer une exécution \{#end\}

- **Terminer l'exécution** la clôt avec l'état *Terminée* ; ses tâches restent en l'état. Terminer ainsi la bascule passe le plan *Terminé*.
- **Annuler l'exécution (no-go, retour arrière)** la clôt avec l'état *Annulée*.
- Une exécution close ne peut plus être modifiée. **Supprimer l'exécution** l'efface avec ses tâches et son journal.

---

## Comparer au plan \{#compare\}

Sous la liste des exécutions, **Le plan face à ses exécutions** donne une ligne par phase de la fenêtre : la durée du plan (**Prévu**) et la durée réelle de chaque exécution — de la première tâche commencée à la dernière terminée —, en rouge au-delà de 10 % de dépassement. La dernière ligne, **Jusqu'à la fin de la fenêtre**, compare la durée totale — en rouge dès qu'une exécution dure plus longtemps que le plan.

Puis, pour chaque exécution (la plus récente en premier), une carte avec son nom et son environnement :

- **Où le temps est passé** — les tâches qui ont le plus dépassé leur durée prévue (huit au plus), prévu face au réel ;
- **Leçons** — les commentaires de ses tâches, chacun avec son code, puis les notes écrites dans son journal.

### Reprendre les durées d'une exécution dans le plan \{#take\}

**Prendre ses durées comme plan**, sur une exécution qui compte des tâches faites, donne à chacune de ces tâches dans le plan la durée qu'elle a réellement prise, arrondie aux 5 minutes supérieures (5 au minimum), après confirmation. La page indique le nombre de tâches modifiées, et la fenêtre, le chemin critique et la marge sont recalculés : la bascule est planifiée sur des durées mesurées.

---

## Accès \{#access\}

Consulter les exécutions, leur suivi et la comparaison demande `cutover:<app>` ; lancer une exécution, modifier ses tâches, écrire dans son journal, la terminer, l'annuler, la supprimer ou reprendre ses durées demande `cutover:<app>:change` — voir [Accès](./overview.md#access).

---

## Conseils & bonnes pratiques \{#tips\}

- Saisir l'environnement réel de chaque répétition : la comparaison se lit alors *PY920 — 11 h 40, PP — 10 h 55*.
- Alimenter le journal au fil de la nuit — un incident, une décision, un contournement — et commenter la tâche concernée : l'un et l'autre forment le retour d'expérience de l'exécution.
- Après la dernière répétition, reprendre ses durées dans le plan, puis vérifier la marge avant le go / no-go.

---

## Voir aussi

- [Plans de bascule](./overview.md) — le plan, ses tâches et sa fenêtre.
- [Vues du plan](./views.md) — vue d'ensemble, tâches, planning et runbook Excel.
- [Notifications](../../nomaflow/notifications.md) — la boîte de réception et le compte de messagerie.
