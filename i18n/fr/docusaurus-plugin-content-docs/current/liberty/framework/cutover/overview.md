---
title: Plans de bascule
description: "Plans de bascule de Liberty Next : le démarrage d'une montée de version ou d'un projet, tâche par tâche — un plan créé depuis un modèle fourni par l'application ou vide, des phases avant la bascule, dans sa fenêtre et après, des tâches avec équipe, responsable, type, durée, dépendances et échéance, la fenêtre calculée depuis T0 avec son chemin critique, conservés par application et par environnement."
keywords: [Liberty Next, plan de bascule, bascule, mise en production, montée de version, projet de mise en œuvre, runbook, T0, chemin critique, répétition, go / no-go, modèle de bascule, plans d'exemple]
---

# Plans de bascule

Un **plan de bascule** décrit tâche par tâche le démarrage d'une montée de version ou d'un projet : ce qui doit être prêt dans les semaines qui précèdent, ce qui se fait pendant la fenêtre où les applications sont arrêtées, et ce qui est surveillé ensuite. Le plan est d'abord **planifié** (qui fait quoi, en combien de temps, quelle tâche attend quelle autre), puis **répété** sur un environnement inférieur, et enfin **exécuté en direct** la nuit de la bascule — voir [Répétitions et bascule](./runs.md).

Les plans de bascule appartiennent à une application : une entrée de menu de type **page** dont la cible est `/cutover/<app>` les ouvre — par exemple **Revues → Plans de bascule** dans [Nomajde](../../nomajde/reviews/cutover-plans.md). Une application peut fournir des **modèles**, chacun un plan prêt à l'emploi pour un type de bascule ; un plan créé depuis un modèle devient ensuite autonome, et ses modifications ne touchent jamais le modèle.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cop-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cop-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cop-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cop-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="450" rx="14" fill="url(#cop-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Plans de bascule</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Le démarrage d'une montée de version ou d'un projet, tâche par tâche : planifié, répété, exécuté.</text>
  <rect x="240" y="84" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="270.5" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Plans</text>
  <text x="316" y="92" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Montée de version ERP — week-end</text>
  <text x="316" y="106" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">T0 2026-12-12 21:00 · Doit finir avant 2026-12-13 11:00</text>
  <rect x="853" y="84" width="107" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="906.5" y="98.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer le plan</text>
  <rect x="760" y="84" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="803.5" y="98.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Runbook Excel</text>
  <text x="240" y="120" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">DÉBUT DE LA BASCULE (T0)</text>
  <rect x="240" y="125" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="139.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-12   21:00</text>
  <text x="452" y="120" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">DOIT FINIR AVANT</text>
  <rect x="452" y="125" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="462" y="139.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2026-12-13   11:00</text>
  <text x="664" y="120" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <rect x="664" y="125" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="674" y="139.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Planifié ▾</text>
  <rect x="240.0" y="158" width="172.5" height="38" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.55)" strokeWidth="1.1"/>
  <text x="252.0" y="174" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="252.0" y="188" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Où en est le plan</text>
  <rect x="422.5" y="158" width="172.5" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="434.5" y="174" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches</text>
  <text x="434.5" y="188" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Chaque tâche, modifiée à côté</text>
  <rect x="605.0" y="158" width="172.5" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="617.0" y="174" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Planning</text>
  <text x="617.0" y="188" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">La fenêtre depuis T0</text>
  <rect x="787.5" y="158" width="172.5" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.1"/>
  <text x="799.5" y="174" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Exécutions</text>
  <text x="799.5" y="188" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">Répétitions et bascule</text>
  <rect x="240.0" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="230" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">10 / 44</text>
  <text x="249.0" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TÂCHES FAITES</text>
  <rect x="343.7142857142857" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="352.7142857142857" y="230" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="352.7142857142857" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">À REVOIR OU EN ÉCHEC</text>
  <rect x="447.42857142857144" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456.42857142857144" y="230" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="456.42857142857144" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">EN RETARD</text>
  <rect x="551.1428571428571" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="560.1428571428571" y="230" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">10 h 30</text>
  <text x="560.1428571428571" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">LA FENÊTRE PREND</text>
  <rect x="654.8571428571429" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="663.8571428571429" y="230" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">14 h 00</text>
  <text x="663.8571428571429" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">LA FENÊTRE PERMET</text>
  <rect x="758.5714285714286" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="767.5714285714286" y="230" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3 h 30</text>
  <text x="767.5714285714286" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">MARGE</text>
  <rect x="862.2857142857142" y="208" width="97.71428571428571" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="871.2857142857142" y="230" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">17</text>
  <text x="871.2857142857142" y="243" fill="#94a3b8" fontSize="6.6" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">SUR LE CHEMIN CRITIQUE</text>
  <rect x="240" y="266" width="720" height="196" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="284" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PHASES</text>
  <text x="252" y="306" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PHASE</text>
  <text x="462" y="306" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="652" y="306" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TÂCHES</text>
  <text x="712" y="306" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FAITES</text>
  <text x="772" y="306" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">À REVOIR / ÉCHEC</text>
  <text x="872" y="306" fill="#cbd5e1" fontSize="7.8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVANCEMENT</text>
  <line x1="248" y1="316" x2="952" y2="316" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="330" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">1 · Préparation</text>
  <text x="252" y="341" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">avant la bascule</text>
  <text x="462" y="334" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">2026-11-14 → 2026-12-05</text>
  <text x="652" y="334" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">19</text>
  <text x="712" y="334" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">10</text>
  <rect x="872" y="328" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <rect x="872" y="328" width="42.1" height="6" rx="3" fill="#4ade80"/>
  <line x1="248" y1="344" x2="952" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="358" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">2 · Gel et arrêt</text>
  <text x="252" y="369" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">dans la fenêtre</text>
  <text x="462" y="362" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">T+0:00 → T+3:00</text>
  <text x="652" y="362" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">7</text>
  <text x="712" y="362" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="356" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <line x1="248" y1="372" x2="952" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="386" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 · Montée de version</text>
  <text x="252" y="397" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">dans la fenêtre</text>
  <text x="462" y="390" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">T+2:30 → T+8:30</text>
  <text x="652" y="390" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">9</text>
  <text x="712" y="390" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="384" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <line x1="248" y1="400" x2="952" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="414" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 · Validation</text>
  <text x="252" y="425" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">dans la fenêtre</text>
  <text x="462" y="418" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">T+8:30 → T+10:30</text>
  <text x="652" y="418" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">5</text>
  <text x="712" y="418" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="412" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <line x1="248" y1="428" x2="952" y2="428" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="442" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">5 · Ouverture et hypercare</text>
  <text x="252" y="453" fill="#64748b" fontSize="7.8" fontFamily="system-ui, sans-serif">après la bascule</text>
  <text x="462" y="446" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">2026-12-13 → 2026-12-17</text>
  <text x="652" y="446" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="712" y="446" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">0</text>
  <rect x="872" y="440" width="80" height="6" rx="3" fill="#0a0e1a" stroke="#334155" strokeWidth="0.8"/>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retour aux plans</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la liste de cet environnement</text>
  <line x1="200" y1="67.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="20" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quatre vues</text>
  <text x="30" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ensemble · tâches · planning · exécutions</text>
  <line x1="200" y1="181.0" x2="240" y2="177" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="20" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Phases</text>
  <text x="30" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avant · dans la fenêtre · après</text>
  <line x1="200" y1="287.0" x2="252" y2="326" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">T0 et la fin</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">déplacer T0 décale les échéances</text>
  <line x1="200" y1="127.0" x2="240" y2="136" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Runbook Excel</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque tâche sur une ligne</text>
  <line x1="1000" y1="77.0" x2="803.5" y2="84" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Marge ou dépassement</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">fenêtre face à la fin</text>
  <line x1="1000" y1="207.0" x2="807.4285714285714" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chemin critique</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la chaîne qui fixe la fin</text>
  <line x1="1000" y1="277.0" x2="950" y2="246" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Avancement</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tâches faites et sautées</text>
  <line x1="1000" y1="377.0" x2="952" y2="332" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cop-arrow)"/>
</svg>

---

## Les plans d'une application \{#plans\}

La page s'ouvre sur la liste des plans de l'**environnement choisi** — la base sélectionnée sous la liste des applications (voir [Pools](../connectors.md#pools)). Deux environnements d'une même application ont chacun leurs plans : changer d'environnement affiche la liste de l'autre.

| Colonne | Contenu |
|---|---|
| **Plan** | Le nom donné à la création. Un clic ouvre le plan. |
| **Modèle** | Le modèle d'origine du plan ; vide pour un plan parti de zéro. |
| **Début de la bascule (T0)** | L'ouverture de la fenêtre. |
| **Doit finir avant** | L'heure à laquelle la fenêtre doit être terminée. |
| **Tâches** / **Faites** | Le nombre de tâches du plan et celles faites ou sautées ; un nombre orange à côté de **Faites** donne les tâches à revoir ou en échec. |
| **État** | Brouillon, Planifié, En cours, Terminé ou Annulé. |

**Relire** recharge la liste ; **Nouveau plan** ouvre la fenêtre de création. Les dates et heures sont affichées et saisies dans le fuseau horaire du navigateur.

---

## Un nouveau plan \{#new\}

**Nouveau plan** ouvre *Nouveau plan de bascule*. Chaque modèle fourni par l'application y figure sous forme de carte : son nom, ce qu'il couvre, ses premières sections en exemple — une reprise de données citée une fois, et non une fois par objet —, et trois chiffres — le nombre de phases, le nombre de tâches et la longueur de la fenêtre (`fenêtre ≈ 10 h 30`, en jours au-delà de deux : `fenêtre ≈ 3,5 j`).

| Champ | Contenu |
|---|---|
| **Nom** | Obligatoire — 200 caractères au plus. |
| **Début de la bascule (T0)** | Facultatif à la création ; sans T0, la fenêtre s'affiche en heures depuis T0 (`T+2:30`) et les échéances restent vides. |
| **Doit finir avant** | Facultatif ; s'il est renseigné, il doit être postérieur à T0. |

**Créer depuis le modèle** crée le plan à partir de la carte sélectionnée ; **Partir de zéro** crée un plan de trois phases — *Préparation* (avant la bascule), *Bascule* (la fenêtre) et *Hypercare* (après) — sans aucune tâche. Le nouveau plan s'ouvre aussitôt. Une application sans modèle ne propose que **Partir de zéro**.

Un plan créé depuis un modèle en reprend toutes les phases, sections et tâches, en anglais et en français. Avant et après la fenêtre, l'échéance de chaque tâche est calculée depuis T0 selon sa section (28 jours avant, par exemple) ; dans la fenêtre, chaque tâche attend la précédente.

---

## Phases, sections et tâches \{#tasks\}

### Phases

Un plan est découpé en **phases**, chacune placée à l'un des trois moments suivants :

| Moment | Ses tâches |
|---|---|
| **Avant la bascule** | Ont une **échéance** : préparation, installation dans les environnements inférieurs, tests, comité de go / no-go. |
| **Dans la fenêtre** | Ont une **durée** et s'attendent les unes les autres : le planning est calculé depuis T0. |
| **Après la bascule** | Ont une échéance : ouverture aux utilisateurs, hypercare. |

Un plan peut compter plusieurs phases dans la fenêtre — *Gel et arrêt*, *Montée de version*, *Validation*… —, enchaînées l'une après l'autre.

### Sections et codes

Dans une phase, les tâches sont regroupées en **sections**. Chaque tâche porte un **code** `phase.section.tâche` : `2.1.03` est la troisième tâche de la première section de la deuxième phase. Une tâche ajoutée plus tard prend le numéro suivant de sa section ; une nouvelle section prend le numéro de section suivant de sa phase. Ce sont ces codes qu'une tâche cite pour indiquer ce qu'elle attend.

### Contenu d'une tâche \{#task-fields\}

| Champ | Contenu |
|---|---|
| **Tâche** | Ce qui est à faire, en anglais et en français — la page affiche la langue de la session, et l'autre langue quand un texte manque. |
| **Phase**, **Section** | L'emplacement de la tâche. |
| **Équipe** | L'équipe qui s'en charge (CNC, DBA, métier…), choisie parmi les équipes du plan ou saisie. |
| **Responsable** | La personne en charge : un utilisateur de Liberty choisi dans la liste, ou un nom saisi librement. Un utilisateur de Liberty est prévenu, pendant une exécution, quand sa tâche peut commencer. |
| **Type** | **Manuelle**, **Contrôle**, **Job** ou **Go / no-go**. |
| **Minutes** | La durée. Une tâche de la fenêtre à 0 minute est un **jalon**. |
| **Après (codes)** | Tâches de la fenêtre seulement : les codes des tâches attendues, séparés par des virgules, des espaces ou des points-virgules (`2.1.03, 2.1.04`). Chaque code doit exister dans le plan. |
| **Échéance** | Tâches avant ou après la fenêtre : la date à laquelle elle doit être faite. |
| **Statut** | À faire, En cours, Faite, À revoir, En échec ou Sautée. *En cours* enregistre l'heure de début ; *Faite*, *En échec* ou *Sautée*, l'heure de fin. |
| **Commentaires, preuves** | Texte libre : ce qui a été vérifié, où se trouve la preuve. |

---

## La fenêtre depuis T0 \{#window\}

La fenêtre est calculée à partir des tâches de ses phases :

- une tâche commence quand les tâches qu'elle attend sont terminées — quand elle en attend plusieurs, à la fin de la dernière ;
- une tâche qui n'attend rien commence quand les phases de la fenêtre qui précèdent la sienne sont terminées (la première à T0) ;
- deux tâches qui attendent la même tâche s'exécutent en parallèle.

Le **chemin critique** est la chaîne de tâches qui fixe la fin de la fenêtre : en partant de la tâche qui finit le plus tard, chaque maillon est la tâche dont la fin a déclenché le début du suivant. Une tâche du chemin critique est marquée en rouge dans les listes ; raccourcir la fenêtre revient à raccourcir l'une de ces tâches.

Avec **Doit finir avant**, le plan compare la longueur de la fenêtre au temps disponible : la vue d'ensemble affiche la **marge**, ou le **dépassement** de la fenêtre. Les tâches qui s'attendent mutuellement en boucle sont exclues du planning, et un bandeau les cite.

Déplacer **T0** seul dans l'en-tête du plan décale d'autant **Doit finir avant** et toutes les échéances : le plan entier suit.

---

## État du plan \{#state\}

L'en-tête d'un plan ouvert affiche son nom, T0 et la fin, et permet de les modifier directement, ainsi que l'**État** :

| État | Signification |
|---|---|
| **Brouillon** | En cours de rédaction. |
| **Planifié** | Validé : le plan sert de référence. |
| **En cours** | La bascule a commencé — positionné au lancement de la bascule sur un plan en brouillon ou planifié. |
| **Terminé** | La bascule est finie — positionné quand l'exécution de bascule se termine normalement. |
| **Annulé** | Abandonné. |

**Supprimer le plan** demande une confirmation, puis supprime le plan avec ses tâches et ses exécutions. Chaque vue du plan est décrite dans [Vues du plan](./views.md).

---

## Conservation des plans \{#kept\}

Les plans et leurs exécutions sont enregistrés dans la base propre au framework, par **application** et par **environnement** : les plans d'un environnement de production et ceux d'un environnement de test ne se mélangent jamais. Un environnement vide désigne la base principale de l'application.

---

## Modèles fournis par une application \{#templates\}

Pour les concepteurs d'applications : une application fournit ses modèles sous forme de fichiers TOML dans `plugins/<app>/cutover/`, un fichier par modèle — à côté des pages et des fonctions de l'application (voir [Plugins](../apps/plugins.md#folder)). Un fichier donne les noms et la description du modèle en anglais et en français, sa place dans la liste, ses phases (`before`, `window` ou `after`), leurs sections — une section avant ou après la fenêtre indique à combien de jours de T0 ses tâches sont dues — et les tâches :

```toml
[[phases.sections]]
label = "Freeze"
fr = "Gel"
tasks = [
  ["Ops", 60, "manual", "Wait for the end of the batch chain", "Attendre la fin de la chaîne batch"],
  ["CNC", 30, "manual", "Snapshot the databases", "Prendre un instantané des bases", "with"],
]
```

Une tâche s'écrit `[équipe, minutes, type, anglais, français]` ; une sixième valeur `"with"` l'exécute en même temps que la tâche précédente. Une section peut aussi croiser une liste d'objets et une liste d'étapes — une section par objet, une tâche par étape —, ce qui convient à une reprise de données. Les fichiers sont lus à l'ouverture de la fenêtre de création : un modèle modifié est proposé sans redémarrage, pour les nouveaux plans uniquement.

---

## Plans d'exemple \{#samples\}

Pour découvrir la fonctionnalité ou l'essayer, l'étape Nomaflow `liberty.cutover.samples:j_sample_plans` crée **un plan d'exemple par modèle** d'une application, nommé d'après le modèle (`… — sample`) :

- sa bascule dans 14 jours à 20:00 UTC (`days_ahead`), et sa fin un quart au-delà de la longueur de la fenêtre ;
- l'état *Planifié*, les tâches de préparation dont l'échéance est passée déjà faites ;
- avec `rehearsal` (actif par défaut), une répétition en cours : les premières tâches de la fenêtre faites avec des durées réelles un peu au-dessus ou en dessous du plan, la suivante en cours.

L'étape reçoit l'application dans `app`. Les plans sont créés pour l'environnement sur lequel l'étape s'exécute. Relancée, elle remplace les plans d'exemple qu'elle a créés, et rien d'autre. Nomajde la fournit dans la tâche Nomaflow *Plans de bascule d'exemple* — voir [Nomajde → Plans de bascule](../../nomajde/reviews/cutover-plans.md#samples).

---

## Accès \{#access\}

| Permission | Donne |
|---|---|
| `cutover:<app>` | L'ouverture des plans de l'application, de leurs vues, de leurs exécutions et du runbook Excel — en lecture seule. |
| `cutover:<app>:change` | La création, la modification et la suppression des plans et des tâches, le lancement et le suivi des exécutions. Comprend la lecture. |

Les deux viennent de l'entrée de menu qui ouvre `/cutover/<app>` : dans un rôle, l'entrée (ou son dossier) en **Lecture** donne `cutover:<app>`, en **Lecture et modification** donne `cutover:<app>:change` — voir [L'onglet Accès](../build/secure/roles-and-permissions.md#access). L'application doit être couverte par la licence.

---

## Conseils & bonnes pratiques \{#tips\}

- Renseigner **Doit finir avant** dès que la fenêtre est arrêtée : la marge et la zone de dépassement grisée du planning n'apparaissent qu'avec elle.
- Désigner un utilisateur de Liberty comme **responsable** des tâches de la fenêtre : il est prévenu quand sa tâche peut commencer, dans sa boîte de réception et par mail.
- Répéter au moins une fois sur un environnement inférieur, puis utiliser **Prendre ses durées comme plan** pour que le plan de la bascule repose sur des durées mesurées.
- Consigner la preuve de chaque contrôle dans **Commentaires, preuves** : le runbook Excel la reprend.

---

## Voir aussi

- [Vues du plan](./views.md) — vue d'ensemble, tâches, planning et runbook Excel.
- [Répétitions et bascule](./runs.md) — une exécution suivie en direct et comparée au plan.
- [Nomajde → Plans de bascule](../../nomajde/reviews/cutover-plans.md) — les trois modèles pour JD Edwards EnterpriseOne.
- [Types d'éléments](../build/menus/item-types.md) — l'entrée `page` qui ouvre les plans.
