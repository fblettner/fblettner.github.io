---
title: Vues d'un écran
description: "Les vues d'un écran Liberty Next en dehors de sa grille — la vue Lecture (des cartes et l'enregistrement choisi présenté comme une page), la vue Édition (les enregistrements modifiés à côté de leur liste, les onglets en étapes), la vue Liste (une liste groupée avec des boutons-icônes) —, l'écran à enregistrement unique, plusieurs écrans en onglets d'une même page, la page ouverte depuis une ligne qui parcourt les lignes, l'écran en direct et les choix qu'un écran conserve."
keywords: [Liberty Framework, écran, vue Lecture, vue Édition, vue Liste, enregistrement unique, étapes, clic sur une ligne, page, en direct, actualisation, Concepteur d'écran]
---

# Vues d'un écran

Un écran présente ses lignes dans une grille — la vue **Tableau** —, avec son graphique, et son arbre ou son résumé s'il en a un. Trois autres vues présentent les mêmes lignes selon l'usage qu'on en fait :

- la vue **Lecture**, pour des lignes que l'on **lit** — référentiels, catalogues, règles : des cartes à gauche, l'enregistrement choisi présenté comme une page à droite ;
- la vue **Édition**, pour des enregistrements **modifiés** un par un : des cartes à gauche, le formulaire de l'enregistrement choisi à droite, sur place ;
- la vue **Liste**, pour une liste que l'on **surveille** et sur laquelle on agit — tâches, chargements, file d'attente : des groupes repliables, une ligne par enregistrement, ses actions en boutons-icônes.

Un écran doté de l'une d'elles s'ouvre dessus ; la vue Tableau reste à un clic. Cette page décrit aussi l'écran à **enregistrement unique**, **plusieurs écrans en onglets d'une même page**, la **page ouverte depuis une ligne** et le parcours des lignes, l'écran **en direct** et les **choix** qu'un écran conserve pour chaque utilisateur.

Les vues se règlent dans le Concepteur d'écran, étape **Grille → Vues** — voir [Le Concepteur d'écran](./overview.md#designer).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 528" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="484" rx="14" fill="url(#vwr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions de paiement</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les conditions de paiement proposées aux clients : leur sens, qui les utilise.</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="106" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">6 lignes · 41 ms</text>
  <rect x="770" y="92" width="187" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="771" y="93" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="799.5" y="106.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="829" y1="97" x2="829" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="858.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="888" y1="97" x2="888" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="922.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="124" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="138.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕ Rechercher…</text>
  <rect x="396" y="124" width="72" height="22" rx="5" fill="url(#vwr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="432.0" y="138.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Exécuter</text>
  <rect x="888" y="124" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="924.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="821" y="124" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="852.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="759" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="787.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="697" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="650" y="124" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="671.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues</text>
  <rect x="240" y="158" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="264.0" y="170.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous 6</text>
  <rect x="294" y="158" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="328.0" y="170.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Standard 4</text>
  <rect x="368" y="158" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="402.0" y="170.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Escompte 2</text>
  <rect x="240" y="188" width="250" height="268" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="206" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Standard</text>
  <text x="478" y="206" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <rect x="248" y="216" width="234" height="40" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="256" y="228" width="34" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="273.0" y="239.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">30N</text>
  <text x="298" y="234" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">30N · 30 jours net</text>
  <text x="298" y="247" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">à compter de la date de facture</text>
  <rect x="248" y="262" width="234" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="274" width="34" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="273.0" y="285.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">45M</text>
  <text x="298" y="280" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">45M · 45 jours fin de mois</text>
  <text x="298" y="293" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">fin de mois</text>
  <rect x="248" y="308" width="234" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="320" width="34" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="273.0" y="331.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">60N</text>
  <text x="298" y="326" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">60N · 60 jours net</text>
  <text x="298" y="339" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">grands comptes</text>
  <text x="252" y="368" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Escompte</text>
  <text x="478" y="368" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <rect x="248" y="376" width="234" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="388" width="34" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="273.0" y="399.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">10C</text>
  <text x="298" y="394" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">10C · Comptant, 2 % d'escompte</text>
  <text x="298" y="407" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">sous 10 jours</text>
  <rect x="502" y="188" width="458" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="516" y="210" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">30N · 30 jours net</text>
  <rect x="672" y="198" width="53" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="698.5" y="209.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Standard</text>
  <rect x="881" y="196" width="69" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="915.5" y="209.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✎ Modifier</text>
  <rect x="820" y="196" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="850.0" y="209.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Copier</text>
  <line x1="502" y1="224" x2="960" y2="224" stroke="#1f2937" strokeWidth="1"/>
  <rect x="516" y="234" width="100" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOURS</text>
  <text x="526" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">30</text>
  <rect x="624" y="234" width="100" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="634" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODIFIÉ</text>
  <text x="634" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Hier</text>
  <rect x="732" y="234" width="100" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="742" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENTS</text>
  <text x="742" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="516" y="294" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUE CELA SIGNIFIE</text>
  <text x="516" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">La facture est réglée 30 jours après sa date, sans escompte.</text>
  <text x="516" y="328" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUI INTERVIENT</text>
  <text x="524" y="344" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">• le vendeur l'indique sur la facture</text>
  <text x="524" y="358" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">• l'acheteur paie à l'échéance</text>
  <rect x="516" y="368" width="430" height="22" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="526" y="383" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">La condition par défaut d'un nouveau client.</text>
  <text x="516" y="410" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CLIENTS CONCERNÉS</text>
  <rect x="516" y="418" width="430" height="18" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="430.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="666" y="430.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DEPUIS</text>
  <rect x="516" y="440" width="430" height="18" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="452.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="666" y="452.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">02/01/2026</text>
  <rect x="516" y="462" width="430" height="18" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="666" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">15/03/2026</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le choix de la vue</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Lecture d'abord, Tableau à un clic</text>
  <line x1="200" y1="113.0" x2="770" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La barre d'outils de la grille</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">recherche, filtres, vues, export</text>
  <line x1="200" y1="167.0" x2="240" y2="135" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pastilles avec effectifs</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une par valeur d'une colonne</text>
  <line x1="200" y1="217.0" x2="240" y2="167" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cartes regroupées</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">titre, 2e ligne, badge coloré</text>
  <line x1="200" y1="307.0" x2="256" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'enregistrement choisi</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">étiquettes, actions en boutons</text>
  <line x1="1000" y1="177.0" x2="900" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Valeurs courtes en tuiles</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un jour écrit en toutes lettres</text>
  <line x1="1000" y1="247.0" x2="834" y2="254" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Textes sous leur titre</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">paragraphes, listes, une note</text>
  <line x1="1000" y1="317.0" x2="940" y2="348" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Listes liées, allégées</text>
  <text x="1010" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans barre d'outils sous 15 lignes</text>
  <line x1="1000" y1="417.0" x2="946" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
</svg>

---

## Le choix de la vue \{#switch\}

Au-dessus de la grille, sur la ligne du nombre de lignes, un sélecteur propose les vues dont dispose l'écran, dans cet ordre :

| Bouton | Vue | Présent si |
|---|---|---|
| **Édition** | La vue Édition | L'écran a une *Vue Édition*. |
| **Liste** | La vue Liste | L'écran a une *Vue Liste*. |
| **Lecture** | La vue Lecture | L'écran a une *Vue Lecture*. |
| **Tableau** | La grille | Toujours. |
| **Graphique** | Le graphique | Toujours. |
| **Arbre** | L'arbre | L'écran a une *Vue Arbre*. |
| **Résumé** | Le résumé | L'écran a une [vue Résumé](../../saved-views.md#summary). |

L'écran s'ouvre sur la première des vues Édition, Liste, Lecture et Résumé dont il dispose, sinon sur le Tableau. Les trois nouvelles vues sont dessinées **par la grille elle-même** : sa barre d'outils reste au-dessus et s'y applique — recherche, **Exécuter**, le nombre de lignes maximal, les boutons de l'écran, **Vues**, **Filtres**, **Grouper**, **Colonnes**, **Exporter** —, de même que [la période et les choix du haut](./columns.md) et les filtres. Chacune présente toutes les lignes lues, pas seulement la page affichée.

Dans le concepteur, une vue est conservée dès que son premier champ — le titre de la carte ou de la ligne — est renseigné ; le vider supprime la vue.

---

## La vue Lecture \{#reader\}

La vue Lecture convient aux lignes que personne ne parcourt dans une grille mais que tout le monde lit : un référentiel de statuts, un ensemble de règles de gestion, un catalogue. **Grille → Vues → Vue Lecture** :

| Champ | Rôle |
|---|---|
| **Titre de la carte** *(obligatoire)* | Ce que la carte affiche en premier : une colonne, ou un texte avec des colonnes entre accolades (`{CODE} · {NAME}`). C'est aussi le titre de l'enregistrement choisi. |
| **Deuxième ligne de la carte** | Une colonne ou un texte avec des colonnes entre accolades, sous le titre. |
| **Badge** | Une colonne affichée en étiquette colorée sur chaque carte, dans la couleur que donne sa liste de valeurs. |
| **Couleur du badge** | Une colonne des lignes qui donne la couleur du badge (blue, green, orange, red, purple, yellow, neutral) quand sa liste n'en donne pas. |
| **Groupé sous** | La colonne dont les valeurs servent d'en-têtes aux groupes de cartes, chacun avec son effectif. |
| **Pastilles** | Les colonnes proposées en pastilles au-dessus de la liste, avec leurs effectifs : une pastille par valeur pour une colonne codée, une seule pour une colonne oui / non. **Tous** vient en premier. |
| **Étiquettes** | Les colonnes affichées en étiquettes à côté du titre de l'enregistrement choisi (une colonne oui / non seulement quand elle vaut oui). |
| **Valeurs courtes** | Les colonnes affichées en tuiles sous le titre — une version, une date, un nombre ; une valeur vide est omise. |
| **Textes lus** | Les colonnes lues sur l'enregistrement choisi, chacune sous son libellé, dans cet ordre ; une valeur vide est omise. |
| **Note** | Une colonne affichée en dernier, sous forme de note mise en évidence. |
| **Au choix d’un enregistrement** | Une action du menu de ligne exécutée sans message au choix d'une carte — un message marqué comme lu dès son ouverture. |

### Ce que voit le lecteur \{#reader-page\}

L'écran s'ouvre sans enregistrement choisi : *Choisissez un enregistrement pour le lire.* Un clic sur une carte présente l'enregistrement à droite :

- son titre, ses **étiquettes**, et les **actions de ligne** proposées sur cet enregistrement sous forme de boutons — avec l'icône de l'action quand elle en a une (un bouton qui [interroge l'assistant](./actions-and-lifecycle.md#ask-assistant) affiche la marque de l'assistant ✦ quand il n'en désigne aucune), uniquement celles dont les conditions sont remplies ;
- ses **valeurs courtes** en tuiles ;
- chaque **texte** sous son titre, mis en forme tel qu'il est écrit : paragraphes conservés, lignes commençant par `-` ou `•` en liste, colonne au format `pairs` en une étiquette suivie de son texte sur chaque ligne ; une colonne codée affiche son libellé ;
- la **note**, en dernier ;
- puis les **listes de lignes liées** de la fiche (ses [onglets de table imbriquée](./nested-tabs.md#nested-table)), chacune sous le titre de son onglet.

Une pastille restreint les cartes aux lignes qui portent sa valeur ; **Tous** les affiche de nouveau.

*Au choix d’un enregistrement* n'exécute son action que sur une ligne où elle est proposée (ses conditions sont remplies) et pour un lecteur autorisé à l'exécuter : une action interdite à l'utilisateur ne lui est pas proposée, donc pas exécutée.

### Listes allégées sous un enregistrement \{#light-lists\}

Sous l'enregistrement choisi, une liste liée d'**au plus 15 lignes** est dessinée en version allégée : ni barre d'outils, ni pagination, une hauteur ajustée à ses lignes. Une liste plus longue garde la grille complète — recherche, filtres, export — dans un cadre à part. Dans la vue Lecture, ces listes sont en lecture seule.

---

## La vue Édition \{#editor\}

<svg viewBox="0 0 1200 448" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwe-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwe-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwe-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwe-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="404" rx="14" fill="url(#vwe-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Règles d'alerte</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Qui est prévenu de quoi, et quand.</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="106" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">3 lignes · 22 ms</text>
  <rect x="790" y="92" width="187" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="791" y="93" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="819.5" y="106.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Édition</text>
  <line x1="849" y1="97" x2="849" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="878.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="908" y1="97" x2="908" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="942.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="124" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="138.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕ Rechercher…</text>
  <rect x="396" y="124" width="72" height="22" rx="5" fill="url(#vwe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="432.0" y="138.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Exécuter</text>
  <rect x="888" y="124" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="924.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="821" y="124" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="852.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="759" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="787.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="697" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="650" y="124" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="671.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues</text>
  <rect x="240" y="158" width="200" height="196" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="168" width="180" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="340.0" y="182.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <rect x="248" y="200" width="184" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="217" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Facture échue</text>
  <text x="258" y="231" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">chaque jour · 08:00</text>
  <rect x="376" y="213" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="396.0" y="224.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Actif</text>
  <rect x="248" y="248" width="184" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="265" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Encours dépassé</text>
  <text x="258" y="279" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">à chaque commande</text>
  <rect x="376" y="261" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="396.0" y="272.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Actif</text>
  <rect x="248" y="296" width="184" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="313" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Nouveau client</text>
  <text x="258" y="327" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">à la création</text>
  <rect x="367" y="309" width="49" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="391.5" y="320.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Inactif</text>
  <rect x="452" y="158" width="508" height="250" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="180" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Facture échue</text>
  <line x1="452" y1="192" x2="960" y2="192" stroke="#1f2937" strokeWidth="1"/>
  <rect x="466" y="202" width="152" height="44" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="476" y="219" fill="#4a9eff" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉCLENCHEUR</text>
  <text x="476" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Facture échue</text>
  <line x1="618.0" y1="224" x2="630.0" y2="224" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#vwe-flow)"/>
  <rect x="630" y="202" width="152" height="44" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="640.0" y="219" fill="#4ade80" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESTINATAIRES</text>
  <text x="640.0" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">2 rôles</text>
  <line x1="782.0" y1="224" x2="794.0" y2="224" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#vwe-flow)"/>
  <rect x="794" y="202" width="152" height="44" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="804.0" y="219" fill="#c084fc" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <text x="804.0" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">ACME est en retard</text>
  <text x="466" y="268" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT DÉCLENCHEUR</text>
  <rect x="466" y="274" width="480" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="476" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Échue ▾</text>
  <text x="466" y="314" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOURS DE RETARD</text>
  <rect x="466" y="320" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="476" y="334.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <line x1="452" y1="364" x2="960" y2="364" stroke="#1f2937" strokeWidth="1"/>
  <rect x="869" y="374" width="77" height="22" rx="5" fill="url(#vwe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="907.5" y="388.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="796" y="374" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="829.5" y="388.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Annuler</text>
  <rect x="723" y="374" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="756.5" y="388.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Dupliquer</text>
  <rect x="466" y="374" width="67" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="499.5" y="388.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">S'ouvre sur la vue Édition</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Tableau à un clic</text>
  <line x1="200" y1="113.0" x2="790" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nouveau, si l'ajout est permis</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un formulaire vide à droite</text>
  <line x1="200" y1="187.0" x2="250" y2="179" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les enregistrements en cartes</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">titre, 2e ligne, badge</text>
  <line x1="200" y1="277.0" x2="256" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Changer de carte</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmation si non enregistré</text>
  <line x1="200" y1="357.0" x2="256" y2="318" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Onglets en étapes</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">icône, titre, ligne d'étape</text>
  <line x1="1000" y1="167.0" x2="920" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le formulaire, sur place</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les champs de l'étape choisie</text>
  <line x1="1000" y1="277.0" x2="946" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="1000" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer, Annuler…</text>
  <text x="1010" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Annuler rétablit le formulaire</text>
  <line x1="1000" y1="367.0" x2="930" y2="397" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
</svg>

La vue Édition permet de modifier les enregistrements **à côté de leur liste**, comme dans les éditeurs de Liberty. **Grille → Vues → Vue Édition** :

| Champ | Rôle |
|---|---|
| **Titre de la carte** *(obligatoire)* | Ce que la carte affiche en premier : une colonne ou un texte avec des colonnes entre accolades. C'est aussi le titre du formulaire. |
| **Deuxième ligne de la carte** | Une colonne ou un texte avec des colonnes entre accolades ; vide, aucune ligne. |
| **Badge** | Une colonne affichée en étiquette colorée sur chaque carte (un état). |
| **Groupé sous** | La colonne dont les valeurs servent d'en-têtes aux groupes de cartes. |

L'écran s'ouvre sans enregistrement choisi : *Choisissez un enregistrement, ou ajoutez-en un.* Un clic sur une carte affiche **la fiche de l'enregistrement à droite, sur place** — le même formulaire que le dialogue, avec **Enregistrer**, **Annuler**, **Supprimer** et **Dupliquer**. **Annuler** rétablit le formulaire tel qu'il a été lu ; un enregistrement relit la liste. **＋ Nouveau**, en tête de liste, ouvre un formulaire vide ; il n'est proposé que si l'écran autorise l'ajout (une requête d'insertion, ni *Pas de nouvel enregistrement* ni *Lecture seule*).

Choisir une autre carte, ou **Nouveau**, alors que le formulaire contient des modifications non enregistrées demande d'abord confirmation (*Modifications non enregistrées*).

### Onglets en étapes \{#stages\}

Une fiche à plusieurs onglets peut les présenter en **étapes**, à la manière des éditeurs de Liberty : une carte par onglet, dans l'ordre, chacune avec son icône, son titre et une ligne qui résume ce que l'onglet contient pour cet enregistrement ; les champs de l'étape choisie s'affichent en dessous. C'est adapté à un enregistrement qui se paramètre pas à pas — un déclencheur, ses destinataires, son message.

Dans le Concepteur d'écran, étape **Fiche**, ouvrir les **Paramètres de l'onglet** :

| Champ | Rôle |
|---|---|
| **Onglets en étapes (une carte chacun)** | Un réglage de tout le formulaire : ses onglets deviennent des étapes. |
| **Ligne de l'étape (champs entre accolades)** | Ce qu'affiche la carte de l'onglet, avec des champs entre accolades — `{TRIGGER_STATUS}`. Une valeur codée affiche son libellé, une date sa forme lisible. |
| **Icône de l'étape** | L'icône de la carte de l'onglet. |

Les étapes s'affichent dans la vue Édition, dans le dialogue de la fiche et sur un écran à enregistrement unique. Les paramètres d'onglet sont décrits dans [Constructeur de dialogue → Paramètres de l'onglet](./dialog-builder.md#tab-settings).

---

## La vue Liste \{#rows\}

<svg viewBox="0 0 1200 354" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="310" rx="14" fill="url(#vwl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Chargements</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les chargements de nuit : quand chacun s'exécute, où il en est.</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="106" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">5 lignes · 18 ms</text>
  <rect x="330" y="97" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M332.5,102.5 L334.8,104.8 L338.8,100" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="347" y="106" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">En direct (toutes les 10 s)</text>
  <rect x="800" y="92" width="177" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="801" y="93" width="47" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="824.5" y="106.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Liste</text>
  <line x1="849" y1="97" x2="849" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="878.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="908" y1="97" x2="908" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="942.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="124" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="138.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕ Rechercher…</text>
  <rect x="396" y="124" width="72" height="22" rx="5" fill="url(#vwl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="432.0" y="138.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Exécuter</text>
  <rect x="888" y="124" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="924.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="821" y="124" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="852.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="759" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="787.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="697" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="650" y="124" width="42" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="671.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues</text>
  <rect x="240" y="158" width="720" height="90" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="158" width="720" height="26" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="175" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾  Clients</text>
  <text x="323.24" y="175" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <line x1="240" y1="184" x2="960" y2="184" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="198" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Import des clients</text>
  <text x="266" y="210" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.customers_load</text>
  <text x="520" y="204" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">chaque jour · 02:00</text>
  <rect x="690" y="192" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="710.0" y="203.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Actif</text>
  <text x="944" y="204" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="922" y="204" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙</text>
  <text x="900" y="204" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">▷</text>
  <line x1="240" y1="216" x2="960" y2="216" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôle des adresses</text>
  <text x="266" y="242" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.address_check</text>
  <text x="520" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">toutes les heures</text>
  <rect x="690" y="224" width="49" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="714.5" y="235.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Inactif</text>
  <text x="944" y="236" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="922" y="236" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙</text>
  <text x="900" y="236" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">▷</text>
  <rect x="240" y="256" width="720" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="256" width="720" height="26" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="273" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾  Commandes</text>
  <text x="333.88" y="273" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <line x1="240" y1="282" x2="960" y2="282" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="296" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Import des commandes</text>
  <text x="266" y="308" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.orders_load</text>
  <text x="520" y="302" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">toutes les 15 min</text>
  <rect x="690" y="290" width="53" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="716.5" y="301.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En cours</text>
  <text x="944" y="302" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="922" y="302" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙</text>
  <text x="900" y="302" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">▷</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En direct</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">relit seul · décocher pour arrêter</text>
  <line x1="200" y1="87.0" x2="332" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupes repliables</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ou deux colonnes, effectifs</text>
  <line x1="200" y1="177.0" x2="241" y2="171" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Titre sur une ligne mono</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre l'enregistrement</text>
  <line x1="200" y1="257.0" x2="266" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">S'ouvre sur la vue Liste</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Tableau à un clic</text>
  <line x1="1000" y1="113.0" x2="820" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Colonnes choisies</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">texte ou étiquette colorée</text>
  <line x1="1000" y1="177.0" x2="732" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions avec une icône</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">boutons · les autres dans ⋯</text>
  <line x1="1000" y1="297.0" x2="950" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
</svg>

La vue Liste présente les lignes comme la page des tâches de Nomaflow — pour une liste que l'on surveille et sur laquelle on agit. **Grille → Vues → Vue Liste** :

| Champ | Rôle |
|---|---|
| **Titre de la ligne** *(obligatoire)* | Ce que la ligne affiche en premier : une colonne ou un texte avec des colonnes entre accolades. |
| **Deuxième ligne** | Une ligne sous le titre, en police à chasse fixe (un identifiant) : une colonne ou un texte avec des colonnes entre accolades. |
| **Groupé sous** | Une ou deux colonnes dont les valeurs servent d'en-têtes à des groupes repliables, chacun avec son effectif. |
| **Colonnes affichées** | Les colonnes affichées sur chaque ligne après le titre : une colonne codée en étiquette colorée (une colonne oui / non en étiquette quand elle vaut oui), un texte long coupé à une ligne. |

Sur chaque ligne, les **actions de ligne dotées d'une icône** sont des boutons placés en bout de ligne — uniquement celles proposées sur cette ligne —, et **⋯** ouvre le menu de la ligne pour les autres. Un clic sur le titre ouvre l'enregistrement. L'icône d'une action se règle dans le concepteur d'actions (**Icône** : *Une action de ligne avec une icône devient un bouton sur chaque ligne de la vue Liste.*) — voir [Actions et cycle de vie](./actions-and-lifecycle.md).

### Dates en toutes lettres \{#dates\}

Dans les vues Lecture et Liste, une date s'affiche comme on la lit : **Aujourd'hui** et **Hier** en toutes lettres, un autre jour sous la forme d'usage dans la langue du lecteur (*24 oct. 2026*), avec l'heure quand la colonne en porte une, dans le fuseau horaire du lecteur. La grille conserve sa forme triable.

---

## Un écran à enregistrement unique \{#single-record\}

Un paramétrage — quelques valeurs qu'une application conserve une seule fois — n'a pas besoin d'une grille pour une seule ligne. Un écran dont la case **Un seul enregistrement** est cochée (**Grille → Vues**, enregistrée sous `single_record`) s'ouvre directement sur **le formulaire** de cet enregistrement : ni barre d'exécution, ni liste, ni barre d'outils de grille ; le formulaire porte le titre de l'écran et s'enregistre sur place avec **Enregistrer** et **Annuler** en dessous. **Annuler** rétablit le formulaire tel qu'il a été lu ; après un enregistrement, l'enregistrement est relu.

Si la lecture ne renvoie aucune ligne, l'écran affiche sa grille comme n'importe quel autre.

---

## Plusieurs écrans en onglets d'une même page \{#screen-tabs\}

Une entrée de menu peut ouvrir plusieurs écrans d'une même application comme **les onglets d'une seule page** — les comptes et les rôles sous une entrée *Sécurité*. Dans le constructeur de menus :

| Champ | Valeur |
|---|---|
| **Ce qu’elle ouvre** | *page* |
| **Ouvre** | `/screens/<app>/<entry>` — `<entry>` est l'**Id** de cette entrée de menu |
| **Écrans utilisés par la page** *(Advanced)* | Les écrans, dans l'ordre des onglets |

La page reprend le libellé et l'icône de l'entrée comme titre ; un sélecteur placé au-dessus nomme chaque écran par son libellé. Chaque onglet présente son écran comme une page le fait — sa grille, ses vues, sa fiche, sans en-tête propre — et le conserve en l'état (lignes, filtres, formulaire en cours de saisie) quand un autre onglet est choisi.

L'entrée est visible pour qui peut lire l'un de ses écrans, ou à qui l'entrée est attribuée ; attribuer l'entrée donne accès à ses écrans. Voir [Types d'éléments](../menus/item-types.md#app-page) pour les autres entrées de type page.

---

## Une page ouverte depuis une ligne \{#row-page\}

<svg viewBox="0 0 1200 334" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="94" width="760" height="216" rx="14" fill="url(#vwd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="220" y="34" width="760" height="28" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="234" y="52" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">← Retour</text>
  <text x="300" y="52" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="350.56" y="52" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="364.56" y="52" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Facture FA-2026-0142</text>
  <rect x="550" y="38" width="96" height="20" rx="10" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="564" y="52" fill="#4a9eff" fontSize="11" fontFamily="system-ui, sans-serif">‹</text>
  <text x="598" y="52" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">3 / 50</text>
  <text x="630" y="52" fill="#4a9eff" fontSize="11" fontFamily="system-ui, sans-serif">›</text>
  <text x="240" y="120" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Facture FA-2026-0142</text>
  <rect x="420" y="108" width="49" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="444.5" y="119.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyée</text>
  <line x1="220" y1="134" x2="980" y2="134" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="250" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="412" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="422" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉMISE LE</text>
  <text x="422" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">16/11/2026</text>
  <rect x="584" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="594" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TTC</text>
  <text x="594" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">1 250,00 €</text>
  <rect x="756" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="766" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="766" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <text x="240" y="220" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">La page de l'application, ouverte sur place, par-dessus l'écran</text>
  <rect x="240" y="230" width="720" height="60" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="264" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">…la page telle que l'application la dessine…</text>
  <rect x="20" y="26" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="41" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Retour</text>
  <text x="30" y="54" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à l'écran tel qu'on l'a laissé</text>
  <line x1="200" y1="43.0" x2="234" y2="48" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">D'où l'on vient</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'écran › la page</text>
  <line x1="200" y1="87.0" x2="320" y2="60" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
  <rect x="1000" y="26" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="41" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Où l'on se trouve</text>
  <text x="1010" y="54" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'ordre de la grille</text>
  <line x1="1000" y1="43.0" x2="646" y2="48" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Précédent / suivant</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou les flèches ← →</text>
  <line x1="1000" y1="107.0" x2="630" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
</svg>

Dans l'étape *Ce qu'il est*, **Au clic sur une ligne** → **Comportement** *Ouvrir une route de page…*, avec la **Route de page** — enregistrée sous `row_click_route`, les champs `{COLONNE}` remplis à partir de la ligne cliquée —, fait ouvrir une page au clic sur une ligne au lieu de la fiche. Quand cette adresse est une page d'application (`/app/<app>/<page>?…`) ou un écran (`/screen/<app>/<id>?…`), elle s'ouvre **sur place, par-dessus l'écran**, dans le même onglet :

- la barre au-dessus indique **Retour · l'écran › la page** ;
- **Retour** ramène à l'écran tel qu'il a été laissé — ses lignes, l'enregistrement choisi, ses filtres ;
- toute autre adresse s'ouvre dans l'onglet du navigateur.

Une action qui ouvre une adresse de l'application dans le même onglet (une étape *Ouvrir un lien* dont **Dans un nouvel onglet** est décochée) se comporte de la même façon — voir [Actions et cycle de vie](./actions-and-lifecycle.md).

### Revenir à la page d'origine \{#back\}

Toute page atteinte depuis une autre — depuis une carte de tableau de bord, une ligne, un lien ou un bouton, dans un onglet à elle — affiche **Retour** au-dessus de son contenu : un clic ramène à la page d'où elle a été ouverte et ferme l'onglet qu'elle occupait. Une page ouverte depuis le menu, depuis la barre d'onglets ou par une adresse saisie dans le navigateur n'a pas de **Retour** : elle n'a pas de page d'origine.

### Parcourir les lignes \{#step\}

Une page ouverte depuis une ligne **parcourt les lignes** de la grille. À côté du fil d'Ariane, la barre indique la position — *3 / 50*, dans l'ordre de la grille (ses filtres et son tri, toutes pages confondues) — avec **‹ précédent** et **suivant ›** ; les touches **←** et **→** font de même, sauf pendant une saisie dans un champ. Une facture ouverte depuis la liste passe ainsi à la suivante sans revenir à la liste.

### La page pour certaines lignes seulement \{#route-when\}

**La page seulement si** (sous la **Route de page**, enregistré sous `row_click_route_when`) donne les règles qu'une ligne doit remplir pour que la page s'ouvre — chacune un **Champ** et les valeurs qu'il doit prendre (**Est l’une de**), toutes devant être remplies. Toute autre ligne ouvre **la fiche de l'écran**. Un événement qui désigne une facture ouvre la facture ; un événement qui n'en désigne aucune ouvre son détail. Le parcours ne passe que par les lignes concernées par la page.

---

## Un écran en direct \{#live\}

Un écran peut relire sa liste de lui-même toutes les N secondes — **Relire toutes les (secondes)** à l'étape *Ce qu'il est* (`refresh_seconds`, de 5 à 3600), vide pour une lecture à la demande — pour un ordonnanceur, une file d'attente, un écran de supervision. À côté du nombre de lignes, la case **En direct (toutes les 10 s)** est cochée ; la décocher suspend la relecture jusqu'à ce qu'elle soit cochée de nouveau.

La liste n'est pas relue pendant une lecture en cours, quand une fenêtre est ouverte par-dessus l'écran (un enregistrement en cours de modification n'est jamais relu sous les yeux de l'utilisateur), quand l'onglet du navigateur est masqué ou quand un autre onglet de l'espace de travail est affiché.

---

## Un écran retient les choix de son lecteur \{#choices\}

La **période** du haut, la date à laquelle elle s'applique et les **choix** placés à côté sont conservés pour chaque utilisateur et chaque écran, côté serveur — ils suivent l'utilisateur sur un autre navigateur —, et l'écran les reprend à la prochaine ouverture. Une période choisie comme *30 derniers jours* reste les 30 derniers jours, et non les dates du jour où elle a été choisie.

Un écran ouvert depuis un lien qui précise ce qu'il faut afficher (filtres, période) s'ouvre sur les valeurs du lien, sans modifier les choix propres à l'utilisateur. Une vue de grille enregistrée conserve ces choix avec la disposition — voir [Vues de grille enregistrées](../../saved-views.md).

---

## L'en-tête de l'écran \{#header\}

Un écran a pour titre son **libellé**, dans la langue du lecteur. En dessous, sa **Description** (étape *Ce qu'il est*, aussi dans les autres langues) indique à quoi sert l'écran, quand elle apporte plus que le libellé ; son info-bulle donne le connecteur et la requête de lecture. L'onglet de l'espace de travail nomme l'écran et son application par le nom de l'application.

---

## Accès

Les vues suivent les permissions de l'écran : un utilisateur autorisé à exécuter sa requête de lecture voit l'écran dans toutes ses vues ; enregistrer dans la vue Édition ou dans un formulaire à enregistrement unique demande les mêmes permissions d'écriture qu'un dialogue. Voir [Permissions — pilotées par la requête de lecture](./overview.md#permissions). Les actions proposées sur un enregistrement, dans les vues Lecture et Liste, sont celles que l'utilisateur peut exécuter.

---

## Conseils & bonnes pratiques

- **Choisir la vue selon l'usage.** Consulter un référentiel → vue Lecture ; modifier quelques enregistrements → vue Édition ; suivre des tâches ou des chargements → vue Liste avec relecture en direct. Garder la vue Tableau pour les exports et les traitements en masse.
- **Composer les titres de carte avec deux colonnes.** `{CODE} · {NAME}` se lit mieux qu'un code seul, et la recherche trouve les deux.
- **Donner une icône aux actions de ligne** sur un écran en vue Liste : elles deviennent des boutons accessibles en un clic sur chaque ligne.
- **Utiliser les étapes pour les enregistrements paramétrés pas à pas.** Une ligne d'étape comme `{TRIGGER_STATUS}` indique ce que contient l'onglet avant même de l'ouvrir.
- **Restreindre une route de page avec *La page seulement si*** quand seules certaines lignes ont une page : les autres ouvrent toujours leur fiche.
- **Garder les écrans en direct légers.** Un intervalle court relit la liste pour chaque utilisateur qui l'a ouverte ; 10 à 60 secondes conviennent à la plupart des écrans de supervision.
