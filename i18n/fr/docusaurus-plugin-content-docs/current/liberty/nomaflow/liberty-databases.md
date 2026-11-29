---
title: Bases de Liberty
description: "Nomaflow → Bases de Liberty : chaque base PostgreSQL de l'installation Liberty (liberty, nomasx1, nomajde…) lue dans les statistiques de Postgres — taille et croissance, plus grosses tables, lignes mortes, dernier vacuum et dernière analyse, connexions, lectures servies par la mémoire — avec les constats en tête et les tâches des 30 derniers jours ; la tâche de relevé quotidien qui conserve la croissance."
keywords: [Nomaflow, Liberty Next, PostgreSQL, bases de données, taille des bases, croissance, autovacuum, vacuum, analyse, lignes mortes, connexions, max_connections, taux de lecture en mémoire, relevé, supervision]
---

# Bases de Liberty

**Nomaflow → Bases de Liberty** présente les bases propres à la plateforme telles que PostgreSQL les voit au moment de la lecture : toutes les bases utilisées par l'installation — la base `liberty` du framework, qui contient l'historique des tâches, et les bases des applications comme `nomasx1` et `nomajde`. Ce que désignent les chiffres vient en premier — autovacuum arrêté ou en retard, table jamais analysée, transaction restée ouverte, connexions proches de la limite, base qui grossit vite —, puis la taille et la croissance de chaque base, ses plus grosses tables et les tâches des 30 derniers jours.

La page ne fait que lire. Postgres fait lui-même le vacuum et l'analyse de chaque table (autovacuum) ; rien n'est donc planifié pour le faire : la page montre s'il suit.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 532" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfldb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfldb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfldb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfldb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="468" rx="14" fill="url(#nfldb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="14" fontFamily="system-ui, sans-serif">⛁</text>
  <text x="260" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Bases de Liberty</text>
  <text x="260" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les bases propres à la plateforme telles que PostgreSQL les voit maintenant, et ce que les chiffres désignent.</text>
  <rect x="1025" y="34" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1052.5" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Relire</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="86" width="274.6666666666667" height="40" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="250.0" y="96" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="102" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="278.0" y="117" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les bases, leur taille et leur croissance</text>
  <rect x="522.6666666666667" y="86" width="274.6666666666667" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="532.6666666666667" y="96" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="560.6666666666667" y="102" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tables</text>
  <text x="560.6666666666667" y="117" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les plus grosses tables, vacuum et analyse</text>
  <rect x="805.3333333333334" y="86" width="274.6666666666667" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="815.3333333333334" y="96" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#c084fc" strokeWidth="1"/>
  <text x="843.3333333333334" y="102" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches</text>
  <text x="843.3333333333334" y="117" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les exécutions des 30 derniers jours · 1 à revoir</text>
  <rect x="240.0" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="159" fill="#4ade80" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">3 / 3</text>
  <text x="250.0" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">BASES</text>
  <rect x="409.6" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="419.6" y="159" fill="#4a9eff" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">1,4 Go</text>
  <text x="419.6" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">AU TOTAL</text>
  <rect x="579.2" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="589.2" y="159" fill="#4a9eff" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">212</text>
  <text x="589.2" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TABLES</text>
  <rect x="748.8" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="758.8" y="159" fill="#c084fc" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">31 / 100</text>
  <text x="758.8" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONNEXIONS (SERVEUR)</text>
  <rect x="918.4" y="136" width="161.6" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="928.4" y="159" fill="#4ade80" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">64</text>
  <text x="928.4" y="174" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">JOURS D'HISTORIQUE</text>
  <rect x="240" y="192" width="840" height="104" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="208" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUE DISENT LES CHIFFRES</text>
  <line x1="240" y1="216" x2="1080" y2="216" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="256" cy="233" r="4" fill="#fb923c"/>
  <text x="268" y="236" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MAINTENANCE</text>
  <text x="360" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">nomasx1 : audit_rows a 48 210 lignes mortes pour 120 400 vivantes — autovacuum est en retard (dernier vacuum 2026-10-02 03:10).</text>
  <circle cx="256" cy="253" r="4" fill="#4a9eff"/>
  <text x="268" y="256" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TAILLE</text>
  <text x="360" y="256" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">nomasx1 a grossi de 62 % en 30 jours (632 Mo → 1,0 Go).</text>
  <circle cx="256" cy="273" r="4" fill="#4ade80"/>
  <text x="268" y="276" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">BASES</text>
  <text x="360" y="276" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">liberty : rien à signaler.</text>
  <rect x="240" y="306" width="840" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="322" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BASES</text>
  <text x="301.5" y="322" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Postgres fait lui-même le vacuum et l'analyse de chaque table (autovacuum) : rien n'est planifié ici pour le faire.</text>
  <rect x="252" y="332" width="816" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE</text>
  <text x="324" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">POOLS</text>
  <text x="382" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAILLE</text>
  <text x="438" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CROISSANCE (JUSQU'À 30 JOURS)</text>
  <text x="614" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAILLE, 90 DERNIERS JOURS</text>
  <text x="762" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES MORTES</text>
  <text x="846" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNEXIONS</text>
  <text x="924" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LU EN MÉMOIRE</text>
  <text x="1010" y="349.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <rect x="252" y="364" width="816" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">liberty</text>
  <text x="324" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">default</text>
  <text x="382" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">64 Mo</text>
  <text x="438" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">+4 %</text>
  <text x="614" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="762" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">1 240</text>
  <text x="846" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">9</text>
  <text x="924" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">99,9 %</text>
  <text x="1010" y="380.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <rect x="252" y="394" width="816" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">nomajde</text>
  <text x="324" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">nomajde</text>
  <text x="382" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">292 Mo</text>
  <text x="438" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">+3 %</text>
  <text x="614" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="762" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">3 870</text>
  <text x="846" y="410.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="924" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">99,6 %</text>
  <text x="1010" y="410.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <rect x="252" y="424" width="816" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">nomasx1</text>
  <text x="324" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">nomasx1</text>
  <text x="382" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1,0 Go</text>
  <rect x="438" y="429.0" width="41" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="458.5" y="440.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+62 %</text>
  <text x="614" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="762" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">48 900</text>
  <text x="846" y="440.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">18</text>
  <text x="924" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">98,7 %</text>
  <text x="1010" y="440.5" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">16.4</text>
  <polyline points="614,384 631,380 647,380 664,377 681,374 697,374 714,370" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <polyline points="614,414 631,414 647,407 664,407 681,407 697,400 714,400" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <polyline points="614,444 631,443 647,440 664,438 681,436 697,433 714,430" fill="none" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="252" y="472" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Tables : les 15 plus grosses de chaque base, lignes mortes, modifiées depuis l'analyse, dernier vacuum, dernière analyse. Tâches : exécutions par état, en échec.</text>
  <rect x="20" y="86" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="101" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois onglets</text>
  <text x="30" y="114" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">alertes comptées sur chacun</text>
  <line x1="200" y1="103.0" x2="240" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chiffres clés</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange près de la limite</text>
  <line x1="200" y1="167.0" x2="240" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="238" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Constats d'abord</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange alerte · bleu info · vert ok</text>
  <line x1="200" y1="255.0" x2="254" y2="233" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par base</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les pools qui la partagent</text>
  <line x1="200" y1="347.0" x2="280" y2="388" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Relire</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les chiffres de Postgres, à l'instant</text>
  <line x1="1120" y1="51.0" x2="1078" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="20" y="494" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="509" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Croissance, jusqu'à 30 jours</text>
  <text x="30" y="522" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">d'après le relevé quotidien</text>
  <line x1="200" y1="511.0" x2="456" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lu en mémoire</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">part des lectures en cache</text>
  <line x1="1120" y1="317.0" x2="948" y2="352" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfldb-arrow)"/>
</svg>

---

## Les bases lues \{#databases\}

La page liste chaque base PostgreSQL vers laquelle pointent les pools de l'installation — ceux de **Liberty Next → Données → Connecteurs** (voir [Pools](../framework/connectors.md#pools)). Une base n'apparaît qu'une fois : les pools qui y mènent sont regroupés dans la colonne **Pools**, et le premier d'entre eux qui répond sert à la lire. Les pools d'un autre moteur de base de données, les serveurs HTTP et les annuaires LDAP sont écartés.

Une base illisible est signalée dans les constats, avec ses pools et l'erreur ; les autres sont lues malgré tout.

Chaque chiffre est celui de Postgres au moment de la lecture. **Relire**, en haut à droite, les relit.

---

## Les trois onglets \{#tabs\}

| Onglet | Contenu |
|---|---|
| **Vue d'ensemble** — les bases, leur taille et leur croissance | Les chiffres clés, les constats sur les bases et une ligne par base. |
| **Tables** — les plus grosses tables, vacuum et analyse | Les constats sur le vacuum et l'analyse, et les plus grosses tables de chaque base. |
| **Tâches** — les exécutions des 30 derniers jours | Les constats sur les tâches, les exécutions par état et les tâches en échec, sous leur nom. |

La carte de chaque onglet compte ses alertes (*N à revoir*). La page retient, dans le navigateur, le dernier onglet ouvert.

### Vue d'ensemble \{#overview\}

Les chiffres clés :

| Chiffre | Valeur |
|---|---|
| **Bases** | Les bases lues sur celles qui sont listées — en orange si l'une n'a pas pu être lue. |
| **Au total** | La taille cumulée des bases lues. |
| **Tables** | Leur nombre de tables. |
| **Connexions (serveur)** | Les connexions ouvertes sur le serveur Postgres, rapportées à son `max_connections` — en orange à partir de 80 %. |
| **Jours d'historique** | Les jours conservés par la [tâche de relevé](#snapshot) sur les 90 derniers jours. |

Puis une ligne par base :

| Colonne | Contenu |
|---|---|
| **Base**, **Pools** | Le nom de la base et les pools qui y mènent. |
| **Taille** | Sa taille actuelle. |
| **Croissance (jusqu'à 30 jours)** | Sa taille actuelle comparée au premier relevé des 30 derniers jours — en orange à partir de +50 %. Tant que l'historique couvre moins de 30 jours, le plus ancien relevé sert de référence et la cellule précise sur combien de jours (*en 12 jours*). Un tiret faute de relevé antérieur à aujourd'hui. |
| **Taille, 90 derniers jours** | Une courbe tracée à partir des relevés ; *pas encore d'instantané* tant que la tâche n'a pas été exécutée deux fois. |
| **Lignes mortes** | Les lignes supprimées ou modifiées que le vacuum n'a pas encore nettoyées, toutes tables confondues. |
| **Connexions** | Les connexions ouvertes sur cette base. |
| **Lu en mémoire** | La part des blocs lus trouvés dans la mémoire de Postgres. |
| **Version** | La version de Postgres du serveur. |

### Tables \{#tables\}

Un bloc par base, avec en titre sa taille et son nombre de tables, liste ses 15 plus grosses tables (index compris) : **Table** (précédée de son schéma s'il n'est pas `public`), **Taille**, **Lignes**, **Lignes mortes** (en orange quand autovacuum est en retard sur la table), **Modifiées depuis** — les lignes modifiées depuis la dernière analyse —, **Dernier vacuum** et **Dernière analyse**, en retenant le plus récent du manuel et de l'automatique.

### Tâches \{#jobs\}

Les exécutions des tâches Nomaflow sur les 30 derniers jours : un chiffre par état d'exécution (*réussies*, *en échec*, *manquées*…), puis les tâches en échec, sous leur nom, de la plus touchée à la moins touchée, avec leurs exécutions en échec sur leur total. Le détail de chaque exécution se trouve dans **Exploitation → Exécutions** — voir [Historique des exécutions](./runs/history.md).

---

## Ce que disent les chiffres \{#findings\}

Chaque constat a un niveau — orange à revoir, bleu pour information, vert quand une base ou les tâches n'ont rien à signaler — et un domaine ; les alertes viennent en premier.

| Domaine | Constat | Condition |
|---|---|---|
| Bases | *n'a pas pu être lue* | Aucun pool de la base ne répond ; l'erreur est indiquée. |
| Maintenance | *autovacuum est arrêté* | Le paramètre `autovacuum` du serveur est désactivé : les lignes mortes ne sont jamais nettoyées et les statistiques vieillissent. |
| Maintenance | *autovacuum est en retard* | Une table compte au moins 10 000 lignes mortes, soit plus de 20 % de ses lignes vivantes. |
| Maintenance | *n'a jamais été analysée* (information) | Une table d'au moins 10 000 lignes n'a jamais été analysée : ses plans de requête sont devinés. |
| Maintenance | *transactions depuis le dernier gel* | La plus ancienne transaction non gelée de la base date d'un milliard de transactions — à mi-chemin de la limite où Postgres s'arrête pour se protéger. |
| Activité | *une transaction est ouverte depuis N minutes* | Une transaction est ouverte depuis une heure ou plus : le vacuum ne peut pas nettoyer ce qu'elle peut encore voir. |
| Activité | *requête(s) en cours depuis plus de 5 minutes* (information) | Une requête s'exécute depuis plus de 5 minutes. |
| Activité | *connexions sur les N que leur serveur permet* | Les connexions du serveur atteignent 80 % de `max_connections`. Le constat est donné une fois par serveur, avec les bases qu'il héberge (*liberty, nomajde : 85 connexions sur les 100 que leur serveur permet.*). |
| Activité | *session(s) d'autres comptes que le compte du pool ne voit pas* (information) | Postgres masque au compte du pool l'activité des sessions des autres comptes : une transaction ouverte ou une requête longue dans ces sessions échappe au contrôle. Accorder `pg_read_all_stats` à ce compte permet à la page de les voir. |
| Activité | *% des lectures viennent de la mémoire* (information) | Moins de 95 % des lectures sont servies par la mémoire, sur au moins 100 000 blocs lus : le serveur manque peut-être de mémoire pour ses données. |
| Taille | *a grossi de N % en N jours* (information) | Une base a grossi de 50 % ou plus en 30 jours — ou sur les jours d'historique conservés, s'il y en a moins —, d'après les relevés. |
| Jobs | *a échoué N fois* | Une tâche, désignée par son nom, a échoué au moins une fois sur les 30 derniers jours. |
| Jobs | *exécution(s) planifiée(s) n'ont pas eu lieu* | Des exécutions planifiées ont été manquées sur les 30 derniers jours — voir [Planifications manquées](./jobs/schedules.md#missed). |

---

## La tâche de relevé \{#snapshot\}

La croissance provient de la tâche **Relevé des bases de Liberty** (`nomaflow-databases-snapshot`, catégorie *Supervision*). Une fois par jour, elle conserve pour chaque base sa taille, son nombre de tables, de lignes et de lignes mortes, et ses connexions — une ligne par base et par jour, à côté de l'historique des tâches. Relancée le même jour, elle remplace la ligne du jour. Elle ne fait que lire et conserve 400 jours.

| | |
|---|---|
| Planification livrée | Chaque jour à 02:30 (Europe/Paris), active. |
| Étape | Une étape Python, `snapshot`, interrompue au bout de 5 minutes. |
| Conservation | 400 jours ; la tâche supprime elle-même les lignes plus anciennes. |

Sa planification se modifie, se suspend ou se reprend comme toute autre — voir [Planifications](./jobs/schedules.md). Sans elle, la page lit toujours chaque base ; seules **Croissance (jusqu'à 30 jours)**, **Taille, 90 derniers jours** et **Jours d'historique** restent vides.

---

## Ce que la page ne fait pas \{#limits\}

- Elle ne modifie rien : ni vacuum, ni analyse, ni paramètre, ni session interrompue. Ce qu'appelle un constat se fait sur le serveur Postgres.
- Elle ne planifie aucune maintenance : l'autovacuum de Postgres traite chaque table au fil de ses modifications, et la page montre s'il suit.
- Elle ne lit pas la base JD Edwards : c'est le rôle de l'[Audit de la base de données](../nomajde/monitoring/database-audit.md) de Nomajde.
- Elle ne montre pas les pools de connexions du processus serveur : c'est le panneau **Pools de base de données** de [la page Surveillance](../monitoring/dashboard.md#pools).

---

## Accès \{#access\}

Les superutilisateurs voient la page. Pour un autre rôle, l'entrée **Bases de Liberty** du menu Nomaflow donne accès à la page (`page:nomaflow:databases`) ; les chiffres sont lus par une fonction de Nomaflow, qui demande une règle **Motif (expert)** `plugin:nomaflow.databases:*` dans *Au-delà des menus* — voir [Rôles et permissions](../framework/build/secure/roles-and-permissions.md#access).

---

## Conseils & bonnes pratiques \{#tips\}

- **Commencer par les alertes.** Une table sur laquelle autovacuum est en retard, ou une transaction ouverte depuis des heures, ralentit chaque écran qui la lit bien avant que le disque ne se remplisse.
- **Une transaction restée ouverte** vient souvent d'une session laissée inactive en cours de transaction par un outil ou un script : l'interrompre sur le serveur Postgres, puis vérifier que les lignes mortes diminuent au vacuum suivant.
- **Voir toutes les sessions.** Postgres ne montre le début de transaction d'un autre compte qu'à ce compte, à un superutilisateur ou à un membre de `pg_read_all_stats` : la page indique combien de sessions lui échappent, et accorder `pg_read_all_stats` au compte des pools lui permet de contrôler chaque transaction ouverte.
- **Garder la tâche de relevé active** : la croissance sur 30 jours demande 30 jours de relevés ; d'ici là, elle se mesure sur les jours conservés.

---

## Voir aussi

- [Tableau de bord Vue d'ensemble](./dashboard.md) — l'état de l'ordonnanceur.
- [Tâches livrées](./bundled-jobs.md#shipped-reports) — les tâches de supervision.
- [Surveillance — vue d'ensemble](../monitoring/overview.md) — la surveillance propre au serveur.
- [Rétention](../monitoring/retention.md) — ce que le serveur conserve et la place que cela prend.
