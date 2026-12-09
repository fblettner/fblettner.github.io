---
title: Vues de grille enregistrées
description: "Enregistrer les colonnes, le tri, les filtres et le regroupement d'une grille sous forme de vue nommée — les vues personnelles suivent l'utilisateur sur tous ses appareils, et un administrateur peut publier des vues partagées dont une par défaut, des vues qui changent la lecture de la liste (proposées en boutons au-dessus de la grille), et la vue par défaut qu'un écran reçoit de son application. Couvre aussi la vue Résumé de l'écran — lignes parents comptées par la base, lignes de détail chargées à la demande — et le filtre à la journée sur les colonnes horodatées."
keywords: [Liberty Framework, vues de grille, vues enregistrées, vues en boutons, views_switch, paramètres d'une vue, view_from, vue de l'application, table view, vue Résumé, colonnes, filtres, tri, regroupement, vue par défaut, vues partagées, filtre à la journée, filtre horodatage, chargement paresseux, largeur des colonnes, redimensionner une colonne, Largeurs auto]
---

# Vues de grille enregistrées

Toute grille de données — la table d'un écran ou une Table View ad hoc — peut mémoriser sa mise en page. Une **vue** enregistre toute la présentation de la grille et la rétablit en un clic :

- quelles **colonnes** sont visibles, leur **ordre** et les **largeurs** réglées à la main ;
- le **tri** ;
- les **filtres** par colonne ;
- le **regroupement** ;
- la **taille de page** ;
- sur un écran, les choix faits au-dessus de la liste : la [période en haut](build/screens/columns.md#period-at-the-top) et la date sur laquelle elle porte, les [choix en haut](build/screens/columns.md#choices-at-the-top) et les [groupes comptés](build/screens/columns.md#counted-groups) cochés.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 354" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="314" rx="14" fill="url(#svw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#4a9eff" fontSize="12" fontFamily="system-ui, sans-serif">▦</text>
  <text x="260" y="46" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
  <rect x="317.45" y="35" width="40" height="15" rx="4" fill="rgba(74,158,255,0.15)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="337.45" y="45.8" fill="#4a9eff" fontSize="7.6" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">SELECT</text>
  <text x="260" y="60" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">crm.customers_get</text>
  <line x1="220" y1="70" x2="1100" y2="70" stroke="#1f2937" strokeWidth="1"/>
  <rect x="882" y="78" width="202" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="883" y="79" width="64" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="915.0" y="92.5" fill="#4a9eff" fontSize="8.4" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Tableau</text>
  <line x1="948" y1="83" x2="948" y2="95" stroke="#334155" strokeWidth="1"/>
  <text x="985.5" y="92.5" fill="#94a3b8" fontSize="8.4" textAnchor="middle" fontFamily="system-ui, sans-serif">▥ Graphique</text>
  <line x1="1023" y1="83" x2="1023" y2="95" stroke="#334155" strokeWidth="1"/>
  <text x="1053.5" y="92.5" fill="#94a3b8" fontSize="8.4" textAnchor="middle" fontFamily="system-ui, sans-serif">≡ Résumé</text>
  <rect x="238" y="110" width="109" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="292.5" y="124.5" fill="#4a9eff" fontSize="8.6" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="352" y="110" width="99" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="401.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">✎ Modifier en lot</text>
  <rect x="460" y="110" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="469" y="124.3" fill="#475569" fontSize="8.6" fontFamily="system-ui, sans-serif">⌕ Rechercher…</text>
  <rect x="638" y="110" width="62" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="669.0" y="124.5" fill="#4a9eff" fontSize="8.6" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Exécuter</text>
  <rect x="722" y="110" width="46" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="745.0" y="124.5" fill="#4a9eff" fontSize="8.6" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Vues</text>
  <rect x="773" y="110" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="803.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">⏷ Filtres</text>
  <rect x="839" y="110" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="869.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">⊞ Grouper</text>
  <rect x="905" y="110" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="938.0" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">▥ Colonnes</text>
  <rect x="976" y="110" width="75" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1013.5" y="124.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Exporter ▾</text>
  <rect x="238" y="142" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">CLIENT</text>
  <text x="360" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">NOM DU CLIENT</text>
  <text x="620" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">PAYS</text>
  <text x="740" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">STATUT</text>
  <text x="890" y="159" fill="#cbd5e1" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">MODIFIÉ LE</text>
  <rect x="238" y="172" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="360" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">ACME</text>
  <text x="620" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">FR</text>
  <text x="740" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Actif</text>
  <text x="890" y="189" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">27/10/2026</text>
  <rect x="238" y="202" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00002</text>
  <text x="360" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Beta SARL</text>
  <text x="620" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">FR</text>
  <text x="740" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Actif</text>
  <text x="890" y="219" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">25/10/2026</text>
  <rect x="238" y="232" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00003</text>
  <text x="360" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Gamma SA</text>
  <text x="620" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">BE</text>
  <text x="740" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Prospect</text>
  <text x="890" y="249" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">12/10/2026</text>
  <rect x="238" y="262" width="844" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">00004</text>
  <text x="360" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Delta GmbH</text>
  <text x="620" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">DE</text>
  <text x="740" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">Actif</text>
  <text x="890" y="279" fill="#cbd5e1" fontSize="8.8" fontFamily="ui-monospace, monospace">02/10/2026</text>
  <rect x="548" y="138" width="280" height="176" rx="8" fill="#111827" stroke="#475569" strokeWidth="1"/>
  <text x="560" y="156" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VUES</text>
  <text x="697.32672" y="156" fill="#4a9eff" fontSize="7.4" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉTABLIR LA VERSION LIVRÉE</text>
  <text x="608.42496" y="156" fill="#4a9eff" fontSize="7.4" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENREGISTRER SOUS…</text>
  <text x="547.37088" y="156" fill="#4a9eff" fontSize="7.4" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENREGISTRER</text>
  <line x1="556" y1="166" x2="820" y2="166" stroke="#1f2937" strokeWidth="1"/>
  <text x="560" y="184" fill="#64748b" fontSize="7.6" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PARTAGÉES</text>
  <rect x="562" y="195" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M564.5,200.5 L566.8,202.8 L570.8,198" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="579" y="204" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Standard · défaut</text>
  <rect x="562" y="217" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="579" y="226" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Fin de mois</text>
  <text x="560" y="250" fill="#64748b" fontSize="7.6" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">MES VUES</text>
  <rect x="562" y="261" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="579" y="270" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Mes clients français</text>
  <text x="812" y="270" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="562" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="579" y="292" fill="#cbd5e1" fontSize="8.8" fontFamily="system-ui, sans-serif">Contrôle de fin de mois</text>
  <text x="812" y="292" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu Vues</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vues partagées et personnelles</text>
  <line x1="200" y1="117.0" x2="732" y2="121" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="20" y="178" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="193" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Partagées</text>
  <text x="30" y="206" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">publiées dans le Concepteur d'écran</text>
  <line x1="200" y1="195.0" x2="562" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="20" y="258" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="273" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mes vues</text>
  <text x="30" y="286" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par utilisateur, sur tout appareil</text>
  <line x1="200" y1="275.0" x2="562" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tableau · Graphique · Résumé</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Résumé si l'écran en a un</text>
  <line x1="1120" y1="51.0" x2="1072" y2="90" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="1120" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer sous… · Rétablir</text>
  <text x="1130" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Enregistrer : sur une de vos vues</text>
  <line x1="1120" y1="145.0" x2="818" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
  <rect x="1120" y="258" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="273" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Supprimer la vue</text>
  <text x="1130" y="286" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">uniquement vos vues</text>
  <line x1="1120" y1="275.0" x2="812" y2="268" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svw-arrow)"/>
</svg>

---

## Vues personnelles et vues partagées

Le menu **Vues** de la barre d'outils de la grille liste deux groupes :

- **Partagées** — des vues publiées, en lecture seule, disponibles pour tous sur cet écran, chacune nommée dans la langue du lecteur. Un administrateur les crée dans le [Concepteur d'écran](build/screens/overview.md) (étape *Grille*, section *Vues*), et peut en marquer une par **défaut** — la disposition avec laquelle la grille s'ouvre.
- **Mes vues** — les vues enregistrées par l'utilisateur lui-même. Elles sont stockées par utilisateur sur le serveur : elles **le suivent sur tous ses appareils et toutes ses sessions**, sans limite de nombre par grille.

Un utilisateur lit les vues partagées et gère les siennes ; publier une vue pour tous est une action d'administrateur dans le Concepteur. L'en-tête du menu porte **Enregistrer** (sur l'une de ses vues), **Enregistrer sous…** et **Rétablir la version livrée** ; la vue partagée par défaut s'affiche *Standard · défaut*, une coche signale la vue en cours et le bouton prend le nom de la vue active.

---

## Travailler avec les vues

| Action | Ce qu'elle fait |
|---|---|
| **Enregistrer sous…** | Nomme les colonnes, le tri, les filtres et le regroupement actuels — ainsi que les choix de l'écran au-dessus de la liste — comme une nouvelle vue personnelle. Réutiliser un nom écrase cette vue. |
| **Enregistrer** | Écrase sur place la vue personnelle active (visible seulement quand la vue active est l'une des vôtres). |
| Sélectionner une vue | Applique une vue partagée ou personnelle : sa mise en page et ses choix, puis relit la liste. |
| **Supprimer la vue** | Retire l'une de ses vues (l'icône corbeille). |
| **Rétablir la version livrée** | Dans le menu des vues : revient à la mise en page livrée avec l'écran — sa vue partagée par défaut, sinon sa mise en page de base. |
| **Réinit.** | Revient à la vue partagée par défaut de l'écran, ou à sa disposition de colonnes de base s'il n'y en a pas. Pratique quand un état enregistré plus ancien entre en conflit avec une colonne désormais masquée sous condition. *Réinit.* se trouve dans le menu Colonnes. |

La grille mémorise aussi, **par appareil**, la dernière vue ouverte sur chaque table — l'utilisateur retrouve donc la grille dans l'état où il l'avait laissée — tandis que les vues elles-mêmes restent sur le serveur.

### Largeur des colonnes \{#widths\}

À l'ouverture, les colonnes s'ajustent à leur contenu. Pour élargir ou rétrécir une colonne, faire glisser le **bord droit** de son en-tête : une ligne pointillée indique où le bord arrivera, et la largeur s'applique au relâchement de la souris (60 pixels au minimum).

<svg viewBox="0 0 1200 330" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="grz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="grz-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="grz-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="grz-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="290" rx="14" fill="url(#grz-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Clients</text>
  <line x1="220" y1="60" x2="980" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="70" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="84.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Rechercher…</text>
  <rect x="428" y="70" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="455.5" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Vues</text>
  <rect x="489" y="70" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="525.0" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⏷ Filtres</text>
  <rect x="567" y="70" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="608.5" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⊞ Regrouper</text>
  <rect x="656" y="70" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="695.0" y="84.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▥ Colonnes</text>
  <rect x="740" y="70" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="784.5" y="84.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤓ Exporter ▾</text>
  <rect x="240" y="104" width="490" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <line x1="330" y1="109" x2="330" y2="125" stroke="#334155" strokeWidth="1"/>
  <text x="340" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM DU CLIENT</text>
  <line x1="540" y1="109" x2="540" y2="125" stroke="#334155" strokeWidth="1"/>
  <text x="550" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAYS</text>
  <line x1="630" y1="109" x2="630" y2="125" stroke="#334155" strokeWidth="1"/>
  <text x="640" y="121" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <line x1="730" y1="109" x2="730" y2="125" stroke="#334155" strokeWidth="1"/>
  <line x1="540" y1="107" x2="540" y2="127" stroke="#4a9eff" strokeWidth="2.4"/>
  <line x1="610" y1="100" x2="610" y2="256" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="4 3"/>
  <text x="575" y="97" fill="#4a9eff" fontSize="12" textAnchor="middle" fontFamily="system-ui, sans-serif">⟷</text>
  <rect x="240" y="134" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00001</text>
  <text x="340" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ACME</text>
  <text x="550" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">FR</text>
  <text x="640" y="151" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Actif</text>
  <rect x="240" y="164" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00002</text>
  <text x="340" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Beta SARL</text>
  <text x="550" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">FR</text>
  <text x="640" y="181" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Actif</text>
  <rect x="240" y="194" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00003</text>
  <text x="340" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Gamma SAS</text>
  <text x="550" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">BE</text>
  <text x="640" y="211" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Prospect</text>
  <rect x="240" y="224" width="490" height="26" rx="4" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">00004</text>
  <text x="340" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Delta GmbH</text>
  <text x="550" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">DE</text>
  <text x="640" y="241" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Actif</text>
  <rect x="750" y="100" width="210" height="176" rx="8" fill="#111827" stroke="#475569" strokeWidth="1"/>
  <text x="762" y="118" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">COLONNES</text>
  <line x1="758" y1="128" x2="952" y2="128" stroke="#1f2937" strokeWidth="1"/>
  <rect x="764" y="137" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,142.5 L768.8,144.8 L772.8,140" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="146" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Client</text>
  <rect x="764" y="157" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,162.5 L768.8,164.8 L772.8,160" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="166" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Nom du client</text>
  <rect x="764" y="177" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,182.5 L768.8,184.8 L772.8,180" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="186" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Pays</text>
  <rect x="764" y="197" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M766.5,202.5 L768.8,204.8 L772.8,200" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="781" y="206" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Statut</text>
  <rect x="764" y="217" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="781" y="226" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">E-mail</text>
  <line x1="758" y1="240" x2="952" y2="240" stroke="#1f2937" strokeWidth="1"/>
  <text x="762" y="256" fill="#4a9eff" fontSize="8.2" fontFamily="system-ui, sans-serif">Tout sélectionner</text>
  <text x="850.064" y="256" fill="#4a9eff" fontSize="8.2" fontFamily="system-ui, sans-serif">Réinit.</text>
  <text x="762" y="272" fill="#4a9eff" fontSize="8.6" fontWeight="700" fontFamily="system-ui, sans-serif">Largeurs auto</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Glisser le bord droit</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">d'un en-tête</text>
  <line x1="200" y1="99.0" x2="538" y2="108" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ligne pointillée</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">où le bord arrivera</text>
  <line x1="200" y1="227.0" x2="610" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
  <rect x="1000" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu Colonnes</text>
  <text x="1010" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colonnes affichées, masquées</text>
  <line x1="1000" y1="57.0" x2="696" y2="69" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Largeurs auto</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ajustées au contenu</text>
  <line x1="1000" y1="267.0" x2="830" y2="268" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#grz-arrow)"/>
</svg>

- Le premier redimensionnement fige les autres colonnes à la largeur qu'elles avaient à l'écran : élargir une colonne ne réduit pas les autres. Quand les colonnes dépassent la largeur de la page, la grille défile horizontalement.
- Un clic sur l'en-tête trie toujours la colonne, et un glisser de l'en-tête la déplace toujours ; le bord ne fait ni l'un ni l'autre.
- Une vue enregistrée après un redimensionnement conserve les largeurs, que son ouverture rétablit.
- **Colonnes → Largeurs auto**, proposé dès qu'une colonne a été redimensionnée, rend aux colonnes la largeur de leur contenu. **Réinit.** rétablit la vue par défaut de l'écran avec ses propres largeurs, ou la disposition de base ajustée au contenu.

### Ce qu'un écran retient \{#screen-choices\}

Même sans vue enregistrée, un écran retient les derniers choix de son lecteur au-dessus de la liste — la période en haut, la date sur laquelle elle porte, les choix à côté —, pour chaque utilisateur et chaque écran, sur le serveur : ces choix suivent l'utilisateur sur un autre navigateur, et l'écran s'ouvre dessus la fois suivante. Une période choisie comme *30 derniers jours* reste les 30 derniers jours, quel que soit le jour. Un écran ouvert depuis un lien affiche plutôt ce que dit le lien.

---

## Des vues qui changent la lecture de la liste \{#views-params\}

Une vue partagée peut faire plus que présenter les lignes autrement : elle peut fixer des **paramètres de lecture de l'écran** — **Paramètres qu’elle fixe**, dans le formulaire de la vue (*Grille → Vues*, une vue choisie dans **Vues enregistrées**). Une liste d'événements lue à raison d'une ligne par événement, ou bien tous les événements des factures trouvées, regroupés sous leur facture ; un journal de traitement lu par exécution, ou à plat, une ligne par événement.

- Choisir la vue relit la liste avec ces valeurs — seulement si l'une d'elles change : la vue d'ouverture de la grille ne relit donc pas la liste deux fois.
- Un paramètre fixé par une vue n'est pas proposé en saisie au-dessus de la liste : la vue le donne. Une valeur vide l'efface.
- Une vue qui ne fixe aucun paramètre ne change que la présentation des lignes, comme avant.

Une vue partagée se nomme par langue : le bloc **Dans les autres langues** de son formulaire donne son **Nom** dans chacune des autres langues, affiché dans le menu Vues et dans les boutons décrits ci-dessous. Le nom tel qu'écrit reste celui sous lequel la vue est connue (la dernière vue d'un utilisateur, la vue par défaut).

### Les vues en boutons \{#views-switch\}

Avec **Vues en boutons** coché (*Grille → Vues*), l'écran propose ses vues partagées sous forme de boutons à gauche de la barre d'outils de la grille, un clic chacune — *Événements / Par facture*, *Étapes / À plat* — pour un écran dont les vues sont des façons de lire la liste. Le menu **Vues** reste à côté des autres outils, avec les vues de l'utilisateur ; son bouton nomme la vue en cours.

<svg viewBox="0 0 1320 392" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="346" rx="14" fill="url(#svs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Événements d’intégration</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les constats de la période, les plus récents d’abord.</text>
  <rect x="240" y="84" width="128" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30 derniers jours ▾</text>
  <rect x="378" y="83" width="171" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="379" y="84" width="44" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="401.0" y="98.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <line x1="424" y1="88" x2="424" y2="102" stroke="#334155" strokeWidth="1"/>
  <text x="444.0" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <line x1="464" y1="88" x2="464" y2="102" stroke="#334155" strokeWidth="1"/>
  <text x="506.5" y="98.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégration</text>
  <text x="240" y="128" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">10 lignes · 66 ms</text>
  <rect x="930" y="114" width="128" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="931" y="115" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="959.5" y="128.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="989" y1="119" x2="989" y2="131" stroke="#334155" strokeWidth="1"/>
  <text x="1023.5" y="128.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="142" width="165" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="280.0" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Événements</text>
  <rect x="321" y="143" width="83" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="362.5" y="157.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Par facture</text>
  <rect x="415" y="143" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="425" y="157.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="595" y="143" width="78" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="634.0" y="157.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Exécuter</text>
  <rect x="1002" y="143" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1041.0" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter ▾</text>
  <rect x="928" y="143" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="961.0" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="859" y="143" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="889.5" y="157.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="757" y="143" width="94" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="804.0" y="157.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▦ Par facture</text>
  <rect x="240" y="180" width="840" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NIVEAU</text>
  <text x="360" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LE</text>
  <text x="510" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="680" y="197.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="212" width="840" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="227.5" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">▾ Facture 00001 · ACME (2)</text>
  <text x="360" y="227.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="510" y="227.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="680" y="227.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="240" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="244.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="255.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="360" y="255.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">2026-11-24 08:07</text>
  <text x="510" y="255.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-10_BT-30</text>
  <text x="680" y="255.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Le SIREN du vendeur est absent.</text>
  <rect x="240" y="268" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="272.0" width="79" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="289.5" y="283.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Avertissement</text>
  <text x="360" y="283.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">2026-11-24 08:09</text>
  <text x="510" y="283.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">DUPLICATE_DOC</text>
  <text x="680" y="283.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Document déjà traité.</text>
  <rect x="240" y="296" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="311.5" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">▾ Facture 00002 · Beta SARL (1)</text>
  <text x="360" y="311.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="510" y="311.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="680" y="311.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="324" width="840" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="328.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="270.5" y="339.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fatal</text>
  <text x="360" y="339.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">2026-11-30 09:20</text>
  <text x="510" y="339.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">BR-FR-09_BT-29</text>
  <text x="680" y="339.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Le SIRET doit compter 14 chiffres.</text>
  <rect x="20" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vues en boutons</text>
  <text x="30" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic par vue partagée</text>
  <line x1="200" y1="145.0" x2="240" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
  <rect x="20" y="214" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Relue</text>
  <text x="30" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec les paramètres de la vue</text>
  <line x1="200" y1="231.0" x2="250" y2="250" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
  <rect x="1120" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu Vues</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">avec les vues de l’utilisateur</text>
  <line x1="1120" y1="127.0" x2="804.0" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
  <rect x="1120" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupe par facture</text>
  <text x="1130" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le regroupement de la vue</text>
  <line x1="1120" y1="247.0" x2="1070" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svs-arrow)"/>
</svg>

Les boutons apparaissent dès que l'écran compte au moins deux vues partagées ; un écran affiché à l'intérieur d'un autre (un onglet de fiche) ne les présente pas.

---

## La vue de l'application \{#app-view\}

Un écran peut recevoir sa vue par défaut de son application (**Vue par défaut depuis**, à l'étape *Ce qu'il est* — voir [Depuis l'application](build/screens/overview.md#from-the-application)). L'application indique quelles colonnes elle affiche et dans quel ordre, leurs titres dans la langue du lecteur, leurs largeurs, le retour à la ligne et l'alignement, le tri et un plafond de lignes — tels qu'un administrateur a paramétré la même liste dans l'application elle-même : une modification faite là-bas apparaît dans Liberty Next à la prochaine ouverture de l'écran.

- Cette vue remplace la vue partagée par défaut de l'écran : dans le menu Vues, elle porte le nom de la vue par défaut (sinon *La vue de l'application*), et **Rétablir la version livrée** y ramène.
- La vue propre d'un utilisateur l'emporte toujours.
- Les colonnes qu'elle ne cite pas sont masquées, toujours proposées dans le choix des colonnes ; les règles du dictionnaire, les listes, les filtres et les clés restent ceux de l'écran.
- Son plafond de lignes s'applique quand le lecteur n'en saisit aucun dans **Lignes max**.

Elle est lue à l'ouverture de l'écran, au nom de l'utilisateur connecté et dans l'environnement choisi pour l'application. Si l'application ne répond pas, l'écran garde sa propre vue et le signale discrètement à côté du nombre de lignes — *la vue de l'application n'a pas pu être lue : celle de l'écran est affichée*, la raison au survol.

---

## Vue Résumé \{#summary\}

La vue **Résumé** se règle sur l'écran, pas dans les vues de l'utilisateur : dès que la section **Résumé** de l'étape *Grille* du Concepteur d'écran liste des colonnes de regroupement, la grille reçoit un bouton **Résumé** à côté de **Tableau** et **Graphique**.

Dans ce mode, la grille affiche une ligne parent par combinaison des colonnes de regroupement, avec le nombre de lignes correspondantes (l'en-tête de la colonne de comptage se règle dans le même onglet). Le comptage est calculé par la base sur l'ensemble du résultat : il reste exact même quand la grille plafonne le nombre de lignes chargées. Un chevron sur chaque ligne parent charge ses lignes de détail — la requête de l'écran, restreinte à ce groupe — uniquement à l'ouverture.

Une colonne de regroupement de type date ou horodatage peut être découpée par **jour**, **mois** ou **année** : la ligne parent affiche alors la période, et les lignes de détail sont les enregistrements de cette période.

---

## Filtre à la journée sur les colonnes horodatées

Filtrer une colonne horodatée n'oblige pas à saisir une borne complète `YYYY-MM-DD HH:MM:SS`. Le filtre d'en-tête de colonne laisse choisir une **journée** et retient toutes les lignes dont l'horodatage tombe dans cette journée (borne basse / borne haute côté serveur). 

---

## Conseils et bonnes pratiques

- **Enregistrer les dispositions réutilisées.** Une vue « fin de mois » avec les bonnes colonnes, le bon filtre et le bon tri est à un clic, à chaque fois.
- **Publier le standard de l'équipe comme vue partagée par défaut.** La créer une fois dans le Concepteur (*Grille → Vues*) et la marquer par défaut, pour que tout le monde ouvre la grille sur la disposition convenue.
- **Proposer en boutons les façons de lire la liste.** Deux ou trois vues partagées qui fixent des paramètres de lecture (*Événements / Par facture*) se prêtent à **Vues en boutons** : un clic, sans menu.
- **Pensez à *Réinit.* quand une grille semble fausse après une mise à niveau.** Si une colonne est devenue masquée sous condition, un ancien état enregistré peut contrarier la nouvelle règle — *Réinit.* le ramène à la vue par défaut de l'écran.
