---
title: Composants des pages
description: "Ce dont dispose une page livrée par une application dans Liberty Next — les composants partagés qui lui sont remis (PageLayout, HeaderActions, Panel, NavList, StageStrip, Stats, Chips, Findings, PickCards, TickCards, FieldGrid, DropZone, FileViewer, EnvironmentsEditor…) et les vues du framework (sdk.Screen, sdk.Chart, sdk.Kpi, sdk.Pivot, sdk.Markdown, sdk.CodeEditor, sdk.PdfView), avec les icônes qu'une page peut désigner."
keywords: [Liberty Next, page d'application, sdk, composants des pages, composants partagés, StageStrip, NavList, Stats, Findings, TickCards, EnvironmentsEditor, sdk.Screen, sdk.Chart, sdk.Kpi, sdk.CodeEditor, sdk.PdfView, icônes]
---

# Composants des pages

Une page livrée par une application se construit avec ce que le framework lui remet : les **composants partagés** (`sdk.ui.*`), ceux-là mêmes dont sont faits les éditeurs de Liberty, et quelques **vues** du framework (`sdk.Screen`, `sdk.Chart`, `sdk.CodeEditor`…). Une page bâtie avec eux a l'apparence du reste de Liberty, suit les thèmes sombre et clair comme la langue du lecteur, et n'a rien à maintenir elle-même pour une liste, un chiffre ou un formulaire.

Cette page en est le catalogue. La livraison d'une page, son ouverture, ses droits et la liste complète de ce qu'elle reçoit, avec les versions du contrat, sont décrits dans [Plugins → Les pages d'une application](./plugins.md#pages).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 500" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pk-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pk-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pk-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pk-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="460" rx="14" fill="url(#pk-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="244" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Opérations de facturation</text>
  <text x="244" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ce qui attend, ce qui a échoué, ce qu'il reste à faire.</text>
  <rect x="800" y="36" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="813.0" y="50.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="834" y="51" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mis à jour à 10:11</text>
  <rect x="940" y="36" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="973.0" y="50.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="1014" y="36" width="70" height="22" rx="5" fill="url(#pk-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1049.0" y="50.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <line x1="221" y1="78" x2="1099" y2="78" stroke="#1f2937" strokeWidth="1"/>
  <rect x="244.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256.0" y="114" fill="#4a9eff" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">1 284</text>
  <text x="256.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES</text>
  <rect x="454.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466.0" y="114" fill="#4ade80" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">1 190</text>
  <text x="466.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVOYÉES</text>
  <rect x="664.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="676.0" y="114" fill="#fb923c" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">26</text>
  <text x="676.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">À CORRIGER</text>
  <rect x="874.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="886.0" y="114" fill="#f87171" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="886.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REJETÉES</text>
  <rect x="244" y="156" width="210" height="48" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="256" y="175" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="256" y="192" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">crm · invoices</text>
  <rect x="476" y="156" width="210" height="48" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.2"/>
  <text x="488" y="175" fill="#c084fc" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONTRÔLE</text>
  <text x="488" y="192" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 règles</text>
  <line x1="454" y1="180" x2="476" y2="180" stroke="#334155" strokeWidth="2"/>
  <rect x="708" y="156" width="210" height="48" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.2"/>
  <text x="720" y="175" fill="#4ade80" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ENVOI</text>
  <text x="720" y="192" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">pas encore exécuté</text>
  <line x1="686" y1="180" x2="708" y2="180" stroke="#334155" strokeWidth="2"/>
  <rect x="936" y="169" width="80" height="22" rx="5" fill="url(#pk-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="976.0" y="183.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécuter</text>
  <rect x="244" y="220" width="300" height="240" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="254" y="230" width="57" height="22" rx="11" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="264" y="245" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Tout</text>
  <text x="301" y="245" fill="#64748b" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">29</text>
  <rect x="317" y="230" width="72" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="327" y="245" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Non lus</text>
  <text x="379" y="245" fill="#64748b" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">12</text>
  <rect x="395" y="230" width="67" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="405" y="245" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Erreurs</text>
  <text x="452" y="245" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <text x="256" y="272" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">À CORRIGER · 2</text>
  <rect x="254" y="280" width="280" height="40" rx="7" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <circle cx="266" cy="295" r="3" fill="#4a9eff"/>
  <text x="276" y="298" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">F-2026-0412</text>
  <text x="276" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME · numéro de TVA absent</text>
  <rect x="466" y="291" width="38" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="485.0" y="302.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <rect x="254" y="326" width="280" height="40" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="266" cy="341" r="3" fill="#4a9eff"/>
  <text x="276" y="344" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">F-2026-0418</text>
  <text x="276" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Beta SARL · adresse</text>
  <rect x="466" y="337" width="38" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="485.0" y="348.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="256" y="386" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ENVOYÉES · 27</text>
  <text x="524" y="386" fill="#64748b" fontSize="10" textAnchor="end" fontFamily="system-ui, sans-serif">▸</text>
  <rect x="558" y="220" width="518" height="240" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="558" y="220" width="518" height="36" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="572" y="243" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">F-2026-0412</text>
  <rect x="972" y="229" width="90" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="1017.0" y="241.2" fill="#fb923c" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">à corriger</text>
  <rect x="572" y="270" width="490" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="572" y="270" width="4" height="40" rx="2" fill="#f87171"/>
  <text x="586" y="287" fill="#f87171" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ERREUR</text>
  <text x="658" y="287" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Acheteur</text>
  <text x="586" y="302" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Le numéro de TVA est absent.</text>
  <rect x="572" y="318" width="490" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="572" y="318" width="4" height="40" rx="2" fill="#fb923c"/>
  <text x="586" y="335" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ALERTE</text>
  <text x="658" y="335" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Lignes</text>
  <text x="586" y="350" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">La ligne 3 n'a pas de code d'unité.</text>
  <rect x="572" y="366" width="490" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="572" y="366" width="4" height="40" rx="2" fill="#4ade80"/>
  <text x="586" y="383" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONFORME</text>
  <text x="658" y="383" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Totaux</text>
  <text x="586" y="398" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Les totaux correspondent aux lignes.</text>
  <rect x="572" y="420" width="117" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.5" y="434.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir la facture</text>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">PageLayout</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">icône, titre, description</text>
  <line x1="200" y1="51.0" x2="244" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stats / Stat</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chiffres clés en tuiles</text>
  <line x1="200" y1="117.0" x2="244" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">StageStrip</text>
  <text x="30" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une tâche par étapes</text>
  <line x1="200" y1="181.0" x2="244" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="226" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="241" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chips / Chip</text>
  <text x="30" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un filtre et son effectif</text>
  <line x1="200" y1="243.0" x2="254" y2="241" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="310" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="325" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NavList</text>
  <text x="30" y="338" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lignes groupées, point si non lu</text>
  <line x1="200" y1="327.0" x2="254" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NavSplit</text>
  <text x="30" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la liste à côté de son panneau</text>
  <line x1="200" y1="437.0" x2="244" y2="440" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">HeaderActions</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Annuler / Enregistrer de la page</text>
  <line x1="1120" y1="51.0" x2="1084" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refresh</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">heure de lecture des données</text>
  <line x1="1120" y1="113.0" x2="800" y2="60" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fin de la StageStrip (end)</text>
  <text x="1130" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'action de la tâche</text>
  <line x1="1120" y1="181.0" x2="1016" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="236" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NavPanel</text>
  <text x="1130" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la ligne choisie, son en-tête</text>
  <line x1="1120" y1="253.0" x2="1070" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings / Finding</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'un contrôle a trouvé</text>
  <line x1="1120" y1="347.0" x2="1070" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Button</text>
  <text x="1130" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une action sur la ligne choisie</text>
  <line x1="1120" y1="437.0" x2="698" y2="446" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
</svg>

---

## Écrire une page \{#writing\}

Une application écrit chaque page en TypeScript et JSX (`plugins/<app>/pages/<page>.tsx`), puis la compile en module servi par le framework (`<page>.js`). La page n'importe rien à l'exécution : le JSX devient des appels à `h`, que la page prend dans le React du framework.

```tsx
export default function page(sdk) {
  const { React, ui } = sdk
  const h = React.createElement          // ce que produit la compilation du JSX
  const Fragment = React.Fragment
  const { PageLayout, Panel, Stats, Stat } = ui

  return function Overview() {
    const t = sdk.useTexts('overview')   // les textes de l'application
    const [data, setData] = React.useState(null)
    React.useEffect(() => { sdk.call('billing.overview:j_figures', {}).then(setData) }, [])
    return (
      <PageLayout icon={h(sdk.icon('receipt'), { size: 18 })} title={t.title} description={t.description}>
        <Stats>
          <Stat value={data?.count ?? '—'} label={t.invoices} />
          <Stat value={data?.errors ?? '—'} label={t.rejected} tone="red" />
        </Stats>
        <Panel title={t.queue} fill>{/* … */}</Panel>
      </PageLayout>
    )
  }
}
```

Avant de s'appuyer sur un composant récent, la page vérifie sa présence (`ui.TickCards`, `sdk.upload`) : elle s'ouvre ainsi sur un framework plus ancien et indique ce qui lui manque.

---

## Le cadre d'une page \{#frame\}

| Composant | Rôle |
|---|---|
| `PageLayout` | L'en-tête de la page — `icon`, `title`, `description`, `headerRight` — au-dessus de son contenu défilant. `embedded` : à l'intérieur d'une autre page, sans en-tête ; `bare` : l'en-tête seul, chaque enfant apportant sa propre surface. |
| `HeaderActions` | Les boutons propres à la page, placés dans son en-tête à côté de ce qu'il contient déjà : une page d'édition y met **Annuler** / **Enregistrer**, comme les éditeurs de Liberty. Dans une fenêtre ou dans une autre page, les mêmes boutons forment une ligne en haut. |
| `EditorModalShell` | La boîte de dialogue des éditeurs : le titre (avec un badge *non enregistré*), ✕ en haut à droite, une barre d'onglets facultative, le corps seul à défiler, **Annuler** / **Enregistrer** en bas à droite, le reste (un bouton **Supprimer**) en bas à gauche. Un clic à l'extérieur ne la ferme pas. |
| `Panel` | Une carte avec son bandeau de titre : `icon`, `title`, `badge` (son contenu, ses actions), `step` (1, 2, 3… pour une page qui se lit par étapes), `toolbar` sous le titre, `footer` sous le corps. `plain` : un titre simple, `sub` en dessous. `wide` / `flush` : le corps sur toute la largeur ou jusqu'aux bords (une grille, un schéma). Sans titre, badge, étape ni icône, aucun bandeau n'est dessiné. |
| `Panel fill` | Le panneau occupe la hauteur disponible — à côté d'une liste, jusqu'au bas de la page — et son corps défile (un journal, une grille). Un panneau parmi d'autres garde sa propre hauteur. |
| `Toolbar`, `Row`, `Stack` | Une barre de commandes ; des commandes sur une ligne ; une colonne espacée. |
| `SectionTitle`, `Section`, `Hint` | Le titre en capitales d'une partie de page (bleu dans un panneau), une partie titrée, la ligne grisée qui explique. |
| `useToasts`, `useModals` | Une notification en bas à droite ; les boîtes de confirmation, de saisie et de choix. |

La règle des boutons suit celle des éditeurs de Liberty : une page qui modifie quelque chose porte **Annuler** / **Enregistrer** dans son en-tête (`HeaderActions`) ; un formulaire affiché dans une autre page a ses propres **Annuler** / **Enregistrer**.

---

## Choisir dans une liste \{#pick\}

### NavList, NavPanel, NavSplit \{#navlist\}

La liste et son panneau côte à côte, comme dans **Liberty Next → Administrer → App** : des lignes groupées à gauche, la ligne choisie à droite avec son en-tête.

```tsx
<NavSplit>
  <NavList value={picked} onPick={setPicked} header={<Chips>…</Chips>}
    groups={[{ id: 'todo', title: t.toCorrect, count: 2, items: rows.map((r) => ({ id: r.DOC, title: r.DOC, mono: true, sub: r.REASON, dot: !r.READ, aside: <Tag>UBL</Tag> })) }]} />
  <NavPanel title={picked} badge={<Tag>…</Tag>} fill>{/* la ligne choisie */}</NavPanel>
</NavSplit>
```

| Élément | Réglages |
|---|---|
| Une ligne (`NavItem`) | `id`, `title`, `sub` (son contenu, son état), `icon`, `aside` (un nombre, une étiquette, une heure en fin de ligne), `dot` (non lu), `hint` (info-bulle), `mono` (titre en police à chasse fixe), `data` (attributs `data-`). |
| Un groupe (`NavGroup`) | `id`, `title`, `items`, `count` en fin de titre, `after` (une indication, « 12 de plus », un bouton après ses lignes), `fold` (`{ open, onToggle }` : le groupe se replie, son titre et son nombre restent visibles). |
| La liste | `width` (300 px par défaut, un tiers au plus), `header` fixé en haut (une recherche, des pastilles — opaque, les lignes ne transparaissent pas), `footer`, `empty`. |

### Chips, Segmented \{#chips\}

| Composant | Rôle |
|---|---|
| `Chips` / `Chip` | La pastille d'un filtre avec son effectif (*Tout 29 · Non lus 12 · Erreurs 3*) : `on` quand elle est choisie, `count` dans la couleur `tone` de la pastille, `icon` ; `onRemove` ajoute un × pour une valeur qui peut être retirée. |
| `Segmented` / `Segment` | Deux choix ou plus côte à côte, un seul retenu (une vue, un mode, autoriser / refuser), dans sa couleur `tone`. Hauteur d'un champ par défaut, pour s'aligner sur une saisie ou un bouton ; `small` pour des segments de la taille d'une icône, `tall` pour une barre de filtres. |
| `FilterOp` | L'opérateur d'un champ de filtre — contient, égal à, commence par…, une liste incluse ou exclue, *est vide* / *n'est pas vide* — pour une page qui filtre par sa propre API. |

### PickCards, TickCards \{#cards\}

| Composant | Rôle |
|---|---|
| `PickCards` | Des cartes pour choisir un élément — un modèle, une source, un connecteur : `title`, `tag`, `sub` (la ligne du dessous), `icon`, `mono`, `disabled`, `search` (d'autres mots consultés par le filtre). Un filtre apparaît au-delà de huit cartes (`filterFrom`) ; `min` fixe la largeur minimale d'une carte, `maxHeight` les fait défiler. |
| `TickCards` | Les mêmes cartes, à cocher à plusieurs — les sections d'un rapport, les parties d'un export : une case sur chacune, « n sur m cochée(s) », **Tout** / **Aucune** ; `values` porte les identifiants cochés, `onChange` reçoit les nouveaux dans l'ordre des cartes. Une carte cochée le signale par sa case, son cadre à peine plus marqué. |
| `ViewCards` | Les vues d'une page en rangée de cartes — une icône, le nom, une ligne sur l'usage de la vue —, celle retenue teintée de sa couleur ; `compact` réduit la rangée, `cols` fixe son nombre de colonnes. |

---

## Dire ce qu'est un objet \{#show\}

### StageStrip \{#stagestrip\}

Une tâche présentée par étapes — l'apparence du Concepteur d'écran et de l'éditeur de pools : des cartes alignées et reliées, chacune avec sa couleur, son icône, son titre et son contenu ; un clic ouvre l'étape.

```tsx
<StageStrip current={stage} onPick={setStage} end={<Button $variant="primary" onClick={run}>{t.run}</Button>}
  stages={[
    { id: 'source', tone: 'blue', icon: h(sdk.icon('database'), { size: 14 }), title: t.source, what: 'crm · invoices' },
    { id: 'check', tone: 'purple', icon: h(sdk.icon('shieldcheck'), { size: 14 }), title: t.check, what: t.rules, warn: !rules.length },
  ]} />
```

Une étape porte `id`, `tone` (`blue`, `green`, `purple`, `orange`), `icon`, `title`, `what` (sa ligne principale), `more` (une seconde ligne) et `warn` (la ligne en orange : un élément manque). `end` termine la rangée — l'action de la tâche (**Exécuter**, **Traiter**). `compact` resserre les cartes d'une rangée placée dans un panneau à côté d'une liste ; `dense` garde une ligne par carte, la seconde en info-bulle.

### Chiffres \{#figures\}

| Composant | Rôle |
|---|---|
| `Stats` / `Stat` | Les chiffres clés d'une page en tuiles : `value` en grand dans sa couleur `tone`, `label`, `note` ; `onClick` fait ouvrir à la tuile ce qu'elle compte, `on` la met en évidence quand c'est ce que la page affiche. `Stats` place autant de tuiles que la largeur le permet (`min`, 150 px) ou `cols` tuiles. |
| `sdk.Kpi` | La carte chiffrée des tableaux de bord : `label`, `value`, son évolution par rapport à `previous` (favorable ou non selon `lowerIsBetter`, grisée avec `neutral`), `format` (nombre, entier, montant, pourcentage, ou une fonction), `hint` en dessous, un bord coloré (`tone`), `onClick`. `changeIn="points"` exprime l'évolution d'un taux en points (de 80 % à 90 % : « +10 pts », et non « +12,5 % ») ; `shown` remplace la valeur affichée (un solde sans son signe) tandis que l'évolution se calcule sur `value`. `small` dessine une carte compacte — un chiffre plus petit à sa hauteur naturelle, des boutons petits eux aussi —, comme la carte statistique compacte d'un tableau de bord : une rangée de ces cartes garde sa hauteur. |
| `Meter`, `StackedMeter` | Un taux de remplissage en barre fine (`value` en pourcentage, `warn` en orange, `alarm` en rouge, ou une couleur `tone`) ; les parts d'un total sur une seule barre, chacune à sa proportion, avec une légende (`legend`). |
| `Refresh` | L'icône d'actualisation en fin de barre, avec « Mis à jour à 10:11 » : l'heure de lecture des données de la page (`data`), ou `at`, l'heure de calcul d'une réponse conservée côté serveur. Avec `busy`, pendant que la page lit, l'icône s'anime et « Lecture… » s'affiche à côté de l'heure de la réponse encore affichée : une longue lecture lancée par *Relire* apparaît ainsi comme en cours. |

### Faits, constats, lignes \{#facts\}

| Composant | Rôle |
|---|---|
| `Facts` | Libellé → valeur, en liste (`list`), en grille (`grid`), en tuiles (`tiles`) ou sur une ligne (`inline`) ; un fait peut être `mono`, prendre une couleur `tone` qui attire l'attention, une info-bulle `hint`. Un fait `null` est omis. |
| `Findings` / `Finding` | Ce qu'un contrôle a trouvé, une ligne par constat : la couleur du niveau (`tone`) en pastille ou, avec `card`, en bord coloré ; `label` (le mot du niveau), `area` (le domaine concerné), la phrase. |
| `LineButton` | Une ligne de carte qui ouvre ce qu'elle annonce : `main`, `sub`, `value` en fin de ligne. |
| `EventLine` | Une ligne d'historique : une étiquette `tag`, l'événement (`what`), sa date (`when`), le message (`message`) en dessous. |
| `TreeRows` / `TreeRow` | Une arborescence en lignes : la page l'aplatit, chaque ligne avec sa profondeur (`depth`), `folder` / `open` pour le repère de dépliage, `label`, `sub`, `aside`. |
| `SimpleTable` | Un petit tableau en lecture seule avec son total — une synthèse, pas la grille de données. |

### Formulaires \{#forms\}

`FieldGrid` / `GridField` disposent les champs d'un formulaire sur une même grille, comme **Liberty Next → Administrer → App** : libellés, commandes et explications alignés, quelle que soit leur longueur. L'explication d'un champ (`help`) tient sur une ligne, tronquée par des points de suspension : le texte entier apparaît au survol et se déplie d'un clic ; `brief={false}` l'affiche en entier. `wide` couvre deux colonnes, ou toute la ligne avec `'full'`. Un champ isolé, hors grille, est un `Field`.

---

## Listes, graphiques et texte \{#views\}

| Vue | Rôle |
|---|---|
| `sdk.Grid` | La grille partagée — recherche, filtres, tri, regroupement, colonnes, export, vues enregistrées de l'utilisateur. `detail` déplie une ligne ; `selection` (`{ key, selected, onChange, selectable? }`) ajoute une case par ligne et une dans l'en-tête pour toutes les lignes retenues par la recherche et les filtres, la sélection résistant à un tri ou à un filtre. |
| `sdk.Chart` | Des lignes en barres (`bar`, `stacked`, verticales ou `horizontal`), courbe (`line`), aires (`area`), secteurs (`pie`) ou anneau (`donut`), avec l'apparence des graphiques des tableaux de bord : `data`, `x` (la catégorie), `series` (`key`, `label`, `color` — une couleur du thème par son nom ou toute couleur CSS), `height`, `format`, `legend`, `onPick` (la ligne cliquée), `empty`. La bibliothèque de graphiques n'est chargée qu'au premier graphique dessiné. |
| `sdk.Pivot` | Des lignes présentées comme le tableau croisé de l'Explorateur de données : les dimensions (`dimensions`) choisies par le lecteur en hiérarchie repliable avec sous-totaux, une dimension en colonnes (`column`), les mesures (`measures`) au choix, la part de chaque valeur (`percent` : du niveau supérieur, du total, ou aucune), les totaux, l'export Excel (`exportName`). |
| `sdk.Markdown` | Un texte Markdown rendu comme le fait le framework (notes de version, description d'un flux) ; `compact` pour un panneau latéral. |

---

## Un écran dans une page \{#screen\}

`<sdk.Screen app="billing" screen="value_lists" values={{ LIST_NAME: 'countries' }} />` affiche un écran du framework dans la page, ouvert sur les valeurs fournies (ses paramètres et ses filtres, par nom) : sa grille ou sa vue de lecture, sa fiche, ses enregistrements et ses actions. La page garde son propre cadre (un catalogue, une liste à côté d'un panneau) et n'a plus à refaire listes et formulaires. L'écran n'y a pas d'en-tête propre, et les valeurs fournies par la page ne sont pas reproposées en haut de l'écran ; de nouvelles valeurs le rouvrent sur elles.

`light` l'affiche de façon épurée : une seule ligne de barre d'outils — les boutons de l'écran (ajout, modification en masse, ses actions) et la recherche —, les outils de la grille (relancer, lignes lues, vues, filtres, regroupement, colonnes, export, changement de vue) regroupés derrière un bouton **⋯**, la ligne « n lignes · ms » omise sauf avertissement. Toutes les grilles de l'écran suivent, y compris la grille imbriquée d'une fiche.

`sdk.Record` ouvre la fiche d'un écran seule, et `sdk.Import` sa boîte d'import — voir [Plugins](./plugins.md#page-record).

---

## Code et documents \{#code\}

### sdk.CodeEditor \{#codeeditor\}

`<sdk.CodeEditor value={xsl} onChange={setXsl} language="xml" height={560} />` — l'éditeur de code de Liberty, aux couleurs du thème, avec numéros de ligne et repli, pour un XML, une feuille de style, un JSON ; `readOnly` pour un affichage seul. Il n'est chargé qu'au premier éditeur dessiné par une page.

- `caretRef={ref}` remet le curseur de l'éditeur sous la forme de celui d'un champ texte : `<ui.PlaceholderPicker targetRef={ref} options={…} value={…} onChange={…} />` insère alors un nom à l'emplacement du curseur, dans une requête ou un corps JSON, comme dans une zone de texte.
- `original={text}` affiche deux textes côte à côte, l'original à gauche et `value` à droite, différences signalées (lecture seule) — comme la comparaison des versions de la configuration de Liberty.

### Un concepteur de documents \{#designer\}

| Composant | Rôle |
|---|---|
| `sdk.PdfView` | Un PDF page par page — `data` en octets, en Blob ou en base64 — avec, superposées, les zones que le serveur indique avoir dessinées : `regions`, `picked`, `onPick` (un clic choisit une zone), `scale` (sans valeur, la page s'ajuste à son cadre), `loading` (le PDF affiché reste visible, estompé, en attendant le suivant). La bibliothèque PDF n'est chargée qu'au premier PDF dessiné. |
| `sdk.parseRegions` | Lit les zones qu'un serveur envoie en JSON base64 dans un en-tête — le `X-Pdf-Regions` de NomaUBL — dans la forme attendue par `PdfView`. |
| `ui.DocDesigner` | Le cadre d'un concepteur pour un document fait de sections ordonnées : les réglages du document entier dans un bandeau (`strip`) en haut, les sections (`sections`) dans l'ordre d'impression à gauche (choisies, déplacées avec `onMove`, retirées avec `onRemove`, ajoutées depuis une palette `palette`), l'aperçu (`preview`) au centre — souvent un `PdfView` —, les réglages de la section choisie à droite (`inspector`, `inspectorTitle`, `inspectorSub`). |
| `ui.BlockTree` | Le plan de parties imbriquées — une colonne contenant des rangées contenant des textes et des champs : chaque partie sur sa ligne sous son parent, son type en étiquette, une seule retenue. |

Le concepteur ne fait que dessiner : ce qu'est une section et la façon dont le document évolue sont l'affaire de la page et de son serveur.

---

## Fichiers \{#files\}

| Composant | Rôle |
|---|---|
| `ui.DropZone` | Une zone de dépôt de fichiers — des fichiers ou des dossiers entiers depuis le poste, sur toute la partie de page qu'elle entoure : un contour avec son libellé (`label`, « Déposer pour les placer dans Sortants ») pendant le survol, une indication (`hint`) en dessous ; chaque fichier arrive avec son chemin dans le dossier déposé. `disabled` les refuse. |
| `ui.pickFiles({ folder?, accept? })` | Le sélecteur de fichiers du poste, pour plusieurs fichiers ou un dossier et son contenu — le bouton placé à côté de la zone de dépôt. |
| `ui.FileViewer` | Un fichier affiché selon sa nature : un PDF dessiné, une image, un texte — XML, JSON, CSV, journal, code — dans l'éditeur de code en lecture seule, XML et JSON mis en forme (**Tel quel** à un clic) ; tout autre fichier indique qu'il n'a pas d'aperçu, et la page propose le téléchargement. |
| `sdk.upload`, `sdk.fetchFile`, `sdk.downloadFile` | L'envoi de fichiers à une fonction, avec la progression des octets envoyés et un `AbortSignal` pour l'interrompre ; un fichier renvoyé par une fonction, à afficher (`{ blob, name, type }`) ou à enregistrer — voir [Plugins → Fichiers reçus et renvoyés par une fonction](./plugins.md#files). |
| `sdk.fileKind`, `sdk.sizeText` | La nature d'un fichier d'après son nom et son type (`pdf`, `image`, `text`, `other` — ce que `FileViewer` affiche) ; une taille en clair (840 KB, 2.4 MB). |

---

## Environnements \{#environments\}

`<ui.EnvironmentsEditor app="billing" />` est le formulaire de configuration des environnements d'une application, celui qu'utilise Liberty — voir [Environnements](../environments.md). Pour chaque application, ses environnements ; pour celui qui est choisi, ses composants (sa base, les serveurs qu'il appelle) en étapes, et le pool du composant choisi en entier, dans le formulaire même de l'éditeur de pools (base, compte, schémas, liens de base de données, réglages, **Tester la connexion**). Réservé aux superutilisateurs : le serveur refuse tout autre compte.

| Réglage | Effet |
|---|---|
| `app` | Une seule application. |
| `prefill` | Ouvre un nouvel environnement prérempli : son nom et les adresses de ses composants (`{ app, name, parts: { db: { url } } }`). |
| `formOnly` | Le seul formulaire de cet environnement, sans liste — pour une page qui en rattache un sur place. |
| `onSaved`, `onCancel` | Avertis de l'enregistrement de l'environnement, ou de l'abandon du formulaire. |

En page, l'éditeur place **Annuler** / **Enregistrer** dans l'en-tête de la page ; affiché dans une autre page (`onCancel` fourni), il a ses propres **Annuler** / **Enregistrer**.

---

## Icônes \{#icons\}

`sdk.icon(name)` renvoie une icône de menu par son nom (ou `null`), à dessiner comme un composant : `h(sdk.icon('receipt'), { size: 14 })`. Les noms se comparent sans tenir compte de la casse ni de la ponctuation ; ce sont les icônes des menus :

`activity`, `alert`, `arrowdown`, `arrowup`, `barchart`, `bell`, `belloff`, `bellring`, `book`, `briefcase`, `building`, `calendar`, `check`, `clock`, `code`, `compass`, `database`, `download`, `externallink`, `eye`, `file`, `filebarchart`, `filetext`, `filter`, `filterx`, `folder`, `folderplus`, `folderup`, `gitcompare`, `globe`, `grid`, `harddrive`, `history`, `key`, `layers`, `layoutdashboard`, `link`, `lock`, `mail`, `mailopen`, `messagesquare`, `network`, `package`, `palette`, `pause`, `play`, `plus`, `receipt`, `refreshcw`, `rocket`, `search`, `send`, `settings`, `shield`, `shieldalert`, `shieldcheck`, `sparkles`, `table`, `tag`, `trash`, `trendingup`, `upload`, `user`, `usercheck`, `users`, `wand`, `workflow`, `wrench`, `zap`.

---

## Conseils & bonnes pratiques

- **Prendre le composant avant d'en dessiner un.** Une liste à côté d'un panneau, c'est `NavSplit` ; des chiffres, `Stats` ou `sdk.Kpi` ; le résultat d'un contrôle, `Findings` : la page se lit alors comme les éditeurs de Liberty et suit leurs évolutions.
- **Afficher un écran plutôt que le refaire.** Une liste avec sa fiche, c'est `sdk.Screen` (souvent en `light`) : ses règles, ses enregistrements et ses actions suivent.
- **Garder les textes dans les fichiers de langue de l'application** (`sdk.useTexts`), jamais dans le code de la page — voir [Internationalisation](./i18n.md#applications).
- **Vérifier la présence d'un composant récent** et indiquer ce dont la page a besoin quand il manque.

---

## Pour aller plus loin

- [Plugins → Les pages d'une application](./plugins.md#pages) — le contrat, ses versions, l'ouverture d'une page sur un objet.
- [Internationalisation](./i18n.md) — les langues et les textes des applications.
- [Environnements](../environments.md) — les environnements d'une application, configurés depuis un seul formulaire.
