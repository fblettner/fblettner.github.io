---
title: Vues enregistrées
description: "Les vues enregistrées de NomaUBL : chaque liste s'ouvre sur la mise en page réglée dans les vues de liste de NomaUBL (colonnes, ordre, titres, largeurs, tri, plafond de lignes) ; le menu Vues enregistre l'affichage courant sous un nom (colonnes, largeurs, tri, filtres, regroupement, choix au-dessus de la liste), rappelle une vue partagée ou personnelle, et rétablit la mise en page livrée."
keywords: [NomaUBL, vues enregistrées, vues de liste, vues partagées, la vue de l'application, rétablir la version livrée, largeur de colonne, factures, documents, tâches planifiées, e-reporting, diagnostic, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Vues enregistrées

Chaque liste de NomaUBL — E-Invoicing, E-Documents, l'e-reporting, le diagnostic, les tâches planifiées et les autres grilles — dispose d'un menu **Vues** dans sa barre d'outils. Il enregistre l'affichage courant de la liste sous un nom et le rappelle d'un clic. Les vues de chaque utilisateur sont conservées sur le serveur : elles le suivent d'un navigateur ou d'un poste à l'autre.

Les listes des factures, des documents et des tâches planifiées s'ouvrent sur **la vue de l'application** : la mise en page réglée dans les [Vues de liste](../configuration/list-views.md) de NomaUBL.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 300" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nsvw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nsvw-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nsvw-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nsvw-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="262" rx="14" fill="url(#nsvw-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-Invoicing</text>
  <rect x="240" y="62" width="52" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="266.0" y="76.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues ▾</text>
  <rect x="298" y="62" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="326.5" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filtres</text>
  <rect x="361" y="62" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="389.5" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Grouper</text>
  <rect x="424" y="62" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="455.0" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <rect x="492" y="62" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="523.0" y="76.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <text x="960" y="77" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 240 lignes</text>
  <rect x="240" y="96" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="370" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="500" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE D'ÉMISSION</text>
  <text x="620" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MONTANT</text>
  <text x="730" y="111.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <rect x="240" y="124" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="370" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="500" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">02/12/2026</text>
  <text x="620" y="139.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">1 250,00</text>
  <rect x="730" y="128.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="755.5" y="139.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refusée</text>
  <rect x="240" y="152" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00124</text>
  <text x="370" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="500" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">03/12/2026</text>
  <text x="620" y="167.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">890,00</text>
  <rect x="730" y="156.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="760.0" y="167.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Approuvée</text>
  <rect x="240" y="180" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00125</text>
  <text x="370" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <text x="500" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">03/12/2026</text>
  <text x="620" y="195.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">4 300,00</text>
  <rect x="730" y="184.0" width="79" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="769.5" y="195.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En attente PA</text>
  <rect x="240" y="88" width="285" height="176" rx="8" fill="#0d1220" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="250" y="96" width="102" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="301.0" y="109.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer sous…</text>
  <rect x="358" y="96" width="145" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="430.5" y="109.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rétablir la version livrée</text>
  <line x1="240" y1="124" x2="525" y2="124" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="140" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTAGÉES</text>
  <text x="252" y="158" fill="#4a9eff" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">✓ La vue de l'application</text>
  <rect x="465" y="147" width="44" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="487.0" y="157.2" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">défaut</text>
  <text x="264" y="171" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">comme la vue de liste de NomaUBL la règle</text>
  <text x="252" y="190" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Refusées, par client</text>
  <text x="252" y="212" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MES VUES</text>
  <text x="252" y="230" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">À corriger cette semaine</text>
  <text x="252" y="248" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Magasins, mois dernier</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu Vues</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">enregistrer, rétablir</text>
  <line x1="200" y1="77.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La vue de l'application</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vue de liste de NomaUBL</text>
  <line x1="200" y1="187.0" x2="252" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une vue retient</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colonnes, largeurs, tri, filtres</text>
  <line x1="1000" y1="117.0" x2="780" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mes vues</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par utilisateur, sur tout poste</text>
  <line x1="1000" y1="247.0" x2="440" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nsvw-arrow)"/>
</svg>

---

## La vue de l'application \{#app-view\}

**E-Invoicing**, **E-Documents** et **Tâches planifiées** prennent leur mise en page par défaut dans les [Vues de liste](../configuration/list-views.md) de NomaUBL : les colonnes affichées et leur ordre, leurs titres dans la langue du lecteur, leurs largeurs, le retour à la ligne et l'alignement, le tri et un plafond de lignes. Une modification faite là apparaît à la prochaine ouverture de la liste.

- Dans le menu **Vues**, cette mise en page est la vue partagée par défaut, nommée *La vue de l'application* ; **Rétablir la version livrée** y revient.
- La vue personnelle d'un utilisateur reste prioritaire.
- Les colonnes qu'elle ne cite pas sont masquées, mais restent proposées dans le choix des colonnes.
- Son plafond de lignes s'applique quand le lecteur n'en saisit aucun dans **Lignes max**.

La mise en page est lue à l'ouverture de la liste, au nom de l'utilisateur connecté et dans l'environnement choisi. Quand NomaUBL ne répond pas, la liste garde sa propre mise en page et l'indique à côté du nombre de lignes.

---

## Ce que retient une vue \{#content\}

| Élément | Enregistré |
|---|---|
| **Colonnes** | Celles qui sont affichées, leur ordre et les largeurs réglées à la main. |
| **Tri** | La colonne de tri et son sens. |
| **Filtres** | Le filtre de chaque colonne. |
| **Regroupement** | Les colonnes de regroupement de la liste. |
| **Lignes par page** | La taille de page. |
| **Choix au-dessus de la liste** | La période et la date sur laquelle elle porte, les choix et les groupes comptés cochés, quand la liste en propose. |

Les règles complètes figurent sur la page [Vues de grille enregistrées](../../liberty/framework/saved-views.md) de Liberty Next.

---

## Le menu Vues \{#menu\}

| Entrée | Effet |
|---|---|
| **Partagées** | Les vues lues par tous : *La vue de l'application* (marquée *défaut*) et les vues partagées publiées par un administrateur. |
| **Mes vues** | Les vues enregistrées par l'utilisateur, une ou plusieurs par liste. |
| **Enregistrer** | Remplace la vue personnelle active. |
| **Enregistrer sous…** | Nomme l'affichage courant comme une nouvelle vue personnelle ; un nom déjà utilisé remplace cette vue. |
| **Rétablir la version livrée** | Revient à la mise en page livrée avec la liste — *La vue de l'application* sur les listes qui en ont une. |

Une vue choisie applique sa mise en page et ses choix, puis relit la liste ; la corbeille supprime une vue personnelle. La liste retient aussi, sur chaque poste, la dernière vue ouverte.

---

## Largeur des colonnes \{#column-widths\}

Les colonnes s'ajustent d'abord à leur contenu. Pour élargir ou rétrécir une colonne, faire glisser le **bord droit** de son en-tête : un trait pointillé montre où le bord va se placer, et la largeur s'applique au relâchement de la souris (60 pixels au minimum). **Enregistrer** conserve les largeurs avec la vue — voir [Largeur des colonnes](../../liberty/framework/saved-views.md#widths).

---

## Accès \{#access\}

Tout utilisateur qui ouvre une liste dispose de son menu **Vues** et conserve ses propres vues. Les vues partagées sont publiées par un administrateur, dans le paramétrage de l'écran ; la vue de l'application se règle dans les [Vues de liste](../configuration/list-views.md) de NomaUBL.

---

## Conseils & bonnes pratiques

- **Régler la mise en page une fois pour tous dans les [Vues de liste](../configuration/list-views.md)** plutôt que de demander à chacun de ranger ses colonnes : elle devient *La vue de l'application* des factures, des documents et des tâches planifiées.
- **Enregistrer une vue par tâche récurrente** — *À corriger cette semaine*, *Magasins, mois dernier* — au lieu de refaire les filtres à chaque fois.
- **Rétablir la version livrée** après une modification des Vues de liste, quand une ancienne vue personnelle masque les nouvelles colonnes.
