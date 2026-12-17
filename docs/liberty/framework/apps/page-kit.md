---
title: Page kit
description: "What a page an application ships draws with in Liberty Next — the shared components handed to it (PageLayout, HeaderActions, Panel, NavList, StageStrip, Stats, Chips, Findings, PickCards, TickCards, FieldGrid, DropZone, FileViewer, EnvironmentsEditor…) and the framework's own views (sdk.Screen, sdk.Chart, sdk.Kpi, sdk.Pivot, sdk.Markdown, sdk.CodeEditor, sdk.PdfView), with the icons a page may name."
keywords: [Liberty Next, application page, sdk, page kit, shared components, StageStrip, NavList, Stats, Findings, TickCards, EnvironmentsEditor, sdk.Screen, sdk.Chart, sdk.Kpi, sdk.CodeEditor, sdk.PdfView, icons]
---

# Page kit

A page an application ships draws with what the framework hands it: the **shared components** (`sdk.ui.*`) that Liberty's own editors are made of, and a few **views** of the framework (`sdk.Screen`, `sdk.Chart`, `sdk.CodeEditor`…). A page built from them looks like the rest of Liberty, follows the dark and light themes and the reader's language, and has nothing of its own to maintain for a list, a figure or a form.

This page is the catalogue. How a page is shipped, opened and granted, and the full list of what it receives with the contract's versions, are in [Plugins → Pages an application ships](./plugins.md#pages).

---

## At a glance

<svg viewBox="0 0 1320 500" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pk-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pk-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pk-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pk-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="460" rx="14" fill="url(#pk-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="244" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Billing operations</text>
  <text x="244" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">What is waiting, what failed, what to do next.</text>
  <rect x="800" y="36" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="813.0" y="50.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <text x="834" y="51" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Updated 10:11</text>
  <rect x="940" y="36" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="973.0" y="50.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1014" y="36" width="70" height="22" rx="5" fill="url(#pk-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1049.0" y="50.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <line x1="221" y1="78" x2="1099" y2="78" stroke="#1f2937" strokeWidth="1"/>
  <rect x="244.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256.0" y="114" fill="#4a9eff" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">1 284</text>
  <text x="256.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICES</text>
  <rect x="454.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466.0" y="114" fill="#4ade80" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">1 190</text>
  <text x="466.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SENT</text>
  <rect x="664.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="676.0" y="114" fill="#fb923c" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">26</text>
  <text x="676.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TO CORRECT</text>
  <rect x="874.0" y="92" width="202.0" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="886.0" y="114" fill="#f87171" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="886.0" y="130" fill="#94a3b8" fontSize="8.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REJECTED</text>
  <rect x="244" y="156" width="210" height="48" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="256" y="175" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="256" y="192" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">crm · invoices</text>
  <rect x="476" y="156" width="210" height="48" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.2"/>
  <text x="488" y="175" fill="#c084fc" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CHECK</text>
  <text x="488" y="192" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 rules</text>
  <line x1="454" y1="180" x2="476" y2="180" stroke="#334155" strokeWidth="2"/>
  <rect x="708" y="156" width="210" height="48" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.2"/>
  <text x="720" y="175" fill="#4ade80" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SEND</text>
  <text x="720" y="192" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">not run yet</text>
  <line x1="686" y1="180" x2="708" y2="180" stroke="#334155" strokeWidth="2"/>
  <rect x="936" y="169" width="80" height="22" rx="5" fill="url(#pk-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="976.0" y="183.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Run</text>
  <rect x="244" y="220" width="300" height="240" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="254" y="230" width="52" height="22" rx="11" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="264" y="245" fill="#4a9eff" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">All</text>
  <text x="296" y="245" fill="#64748b" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">29</text>
  <rect x="312" y="230" width="67" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="245" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Unread</text>
  <text x="369" y="245" fill="#64748b" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">12</text>
  <rect x="385" y="230" width="62" height="22" rx="11" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="395" y="245" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Errors</text>
  <text x="437" y="245" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <text x="256" y="272" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TO CORRECT · 2</text>
  <rect x="254" y="280" width="280" height="40" rx="7" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <circle cx="266" cy="295" r="3" fill="#4a9eff"/>
  <text x="276" y="298" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">F-2026-0412</text>
  <text x="276" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME · VAT number missing</text>
  <rect x="466" y="291" width="38" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="485.0" y="302.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <rect x="254" y="326" width="280" height="40" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="266" cy="341" r="3" fill="#4a9eff"/>
  <text x="276" y="344" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">F-2026-0418</text>
  <text x="276" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Beta SARL · address</text>
  <rect x="466" y="337" width="38" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="485.0" y="348.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="256" y="386" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SENT · 27</text>
  <text x="524" y="386" fill="#64748b" fontSize="10" textAnchor="end" fontFamily="system-ui, sans-serif">▸</text>
  <rect x="558" y="220" width="518" height="240" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="558" y="220" width="518" height="36" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="572" y="243" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">F-2026-0412</text>
  <rect x="972" y="229" width="90" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="1017.0" y="241.2" fill="#fb923c" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">to correct</text>
  <rect x="572" y="270" width="490" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="572" y="270" width="4" height="40" rx="2" fill="#f87171"/>
  <text x="586" y="287" fill="#f87171" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ERROR</text>
  <text x="658" y="287" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Buyer</text>
  <text x="586" y="302" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">The VAT number is missing.</text>
  <rect x="572" y="318" width="490" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="572" y="318" width="4" height="40" rx="2" fill="#fb923c"/>
  <text x="586" y="335" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">WARNING</text>
  <text x="658" y="335" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Lines</text>
  <text x="586" y="350" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Line 3 has no unit code.</text>
  <rect x="572" y="366" width="490" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="572" y="366" width="4" height="40" rx="2" fill="#4ade80"/>
  <text x="586" y="383" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FINE</text>
  <text x="658" y="383" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Totals</text>
  <text x="586" y="398" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Totals match the lines.</text>
  <rect x="572" y="420" width="111" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="627.5" y="434.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Open the invoice</text>
  <rect x="20" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">PageLayout</text>
  <text x="30" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">icon, title, description</text>
  <line x1="200" y1="51.0" x2="244" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Stats / Stat</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">key figures as tiles</text>
  <line x1="200" y1="117.0" x2="244" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">StageStrip</text>
  <text x="30" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a task as its stages</text>
  <line x1="200" y1="181.0" x2="244" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="226" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="241" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chips / Chip</text>
  <text x="30" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a filter with its count</text>
  <line x1="200" y1="243.0" x2="254" y2="241" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="310" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="325" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NavList</text>
  <text x="30" y="338" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">grouped lines, a dot for unread</text>
  <line x1="200" y1="327.0" x2="254" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="20" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NavSplit</text>
  <text x="30" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the list beside its panel</text>
  <line x1="200" y1="437.0" x2="244" y2="440" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">HeaderActions</text>
  <text x="1130" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the page's Discard / Save</text>
  <line x1="1120" y1="51.0" x2="1084" y2="47" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refresh</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">when the data was read</text>
  <line x1="1120" y1="113.0" x2="800" y2="60" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="164" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="179" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">StageStrip end</text>
  <text x="1130" y="192" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the task's action</text>
  <line x1="1120" y1="181.0" x2="1016" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="236" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="251" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NavPanel</text>
  <text x="1130" y="264" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the picked line, its heading</text>
  <line x1="1120" y1="253.0" x2="1070" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Findings / Finding</text>
  <text x="1130" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what a check found</text>
  <line x1="1120" y1="347.0" x2="1070" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
  <rect x="1120" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Button</text>
  <text x="1130" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an action on the picked line</text>
  <line x1="1120" y1="437.0" x2="698" y2="446" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pk-arrow)"/>
</svg>

---

## Writing a page \{#writing\}

An application writes each page in TypeScript and JSX (`plugins/<app>/pages/<page>.tsx`) and builds it into the module the framework serves (`<page>.js`). The page imports nothing at run time: JSX is compiled to calls of `h`, which the page takes from the framework's React.

```tsx
export default function page(sdk) {
  const { React, ui } = sdk
  const h = React.createElement          // what the JSX compiles to
  const Fragment = React.Fragment
  const { PageLayout, Panel, Stats, Stat } = ui

  return function Overview() {
    const t = sdk.useTexts('overview')   // the application's own texts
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

A component added recently is checked by its presence (`ui.TickCards`, `sdk.upload`) before the page relies on it, so the page still opens on an older framework and says what it needs.

---

## The frame of a page \{#frame\}

| Component | What it draws |
|---|---|
| `PageLayout` | The page's header — `icon`, `title`, `description`, `headerRight` — over its scrolling content. `embedded`: inside another page, no header; `bare`: the header only, the children bringing their own surface. |
| `HeaderActions` | The page's own buttons placed in its header, beside what the header already holds: an editing page puts its **Discard** / **Save** there, as Liberty's builders do. Shown inside a window or another page, the same buttons sit in a row at the top. |
| `EditorModalShell` | The editors' dialog: the title (with an *unsaved* badge), ✕ at the top right, an optional tab bar, the body as the only scrolling part, **Cancel** / **Save** at the bottom right, anything else (a **Delete**) at the bottom left. A stray click outside does not close it. |
| `Panel` | A card with its heading strip: `icon`, `title`, `badge` (what it holds, its actions), `step` (1, 2, 3… for a page read as steps), `toolbar` under the heading, `footer` under the body. `plain`: a plain heading with `sub` under it. `wide` / `flush`: the body to the panel's width or edges (a grid, a diagram). Without title, badge, step or icon, no heading strip is drawn. |
| `Panel fill` | The panel takes the height it is in — beside a list, down to the page's bottom — and its body scrolls (a log, a grid). A panel among others keeps its own height. |
| `Toolbar`, `Row`, `Stack` | A bar of controls; controls on one line; a column with a gap. |
| `SectionTitle`, `Section`, `Hint` | The uppercase heading over a part of a page (blue inside a panel), a titled part, the muted line that explains. |
| `useToasts`, `useModals` | A notice at the bottom right; the confirmation, prompt and choice dialogs. |

The rule for buttons follows Liberty's editors: a page that edits something has **Discard** / **Save** in its header (`HeaderActions`); a form shown inside another page has its own **Cancel** / **Save**.

---

## Picking from a list \{#pick\}

### NavList, NavPanel, NavSplit \{#navlist\}

The list beside its panel, as in **Liberty Next → Administer → App**: grouped lines on the left, the picked one on the right with its heading.

```tsx
<NavSplit>
  <NavList value={picked} onPick={setPicked} header={<Chips>…</Chips>}
    groups={[{ id: 'todo', title: t.toCorrect, count: 2, items: rows.map((r) => ({ id: r.DOC, title: r.DOC, mono: true, sub: r.REASON, dot: !r.READ, aside: <Tag>UBL</Tag> })) }]} />
  <NavPanel title={picked} badge={<Tag>…</Tag>} fill>{/* the picked line */}</NavPanel>
</NavSplit>
```

| Part | Settings |
|---|---|
| A line (`NavItem`) | `id`, `title`, `sub` (what it holds, its state), `icon`, `aside` (a count, a tag, a time at the end), `dot` (unread), `hint` (tooltip), `mono` (title in the code font), `data` (data attributes). |
| A group (`NavGroup`) | `id`, `title`, `items`, `count` at the end of its heading, `after` (a hint, "12 more", a button after its lines), `fold` (`{ open, onToggle }`: the group folds, its heading and count kept). |
| The list | `width` (300 px by default, at most a third), `header` kept at its top (a search, chips — opaque, the lines do not show through), `footer`, `empty`. |

### Chips, Segmented \{#chips\}

| Component | What it draws |
|---|---|
| `Chips` / `Chip` | The pill of a filter with its count (*All 29 · Unread 12 · Errors 3*): `on` when picked, `count` in the chip's `tone`, `icon`; `onRemove` adds a × for a value that may be taken out. |
| `Segmented` / `Segment` | Two to a few choices side by side, one picked (a view, a mode, allow / deny), in its `tone`. A field's height by default, so it lines up with an input or a button; `small` for icon-sized segments, `tall` for a filter bar. |
| `FilterOp` | The operator of a filter field — contains, equals, starts with…, a list included or excluded, *is empty* / *is not empty* — for a page that filters through its own API. |

### PickCards, TickCards \{#cards\}

| Component | What it draws |
|---|---|
| `PickCards` | Cards to pick one thing from — a template, a source, a connector: `title`, `tag`, `sub` (the line under it), `icon`, `mono`, `disabled`, `search` (more words the filter looks in). A filter is offered past eight cards (`filterFrom`); `min` sets a card's narrowest width, `maxHeight` makes them scroll. |
| `TickCards` | The same cards, several ticked — a report's sections, the parts of an export: a box on each, "n of m ticked", **All** / **None**; `values` the ticked ids, `onChange` the new ones in the cards' order. A ticked card says it by its box, its frame only a shade apart. |
| `ViewCards` | The views of a page as a row of cards — an icon, the name, one line on what the view is for —, the picked one tinted in its colour; `compact` keeps the row short, `cols` sets its number of columns. |

---

## Saying what a thing is \{#show\}

### StageStrip \{#stagestrip\}

A task drawn as its stages — the look of the screen designer and the Pools editor: cards in a row joined by lines, each with its tone, icon, title and what it holds; a click opens the stage.

```tsx
<StageStrip current={stage} onPick={setStage} end={<Button $variant="primary" onClick={run}>{t.run}</Button>}
  stages={[
    { id: 'source', tone: 'blue', icon: h(sdk.icon('database'), { size: 14 }), title: t.source, what: 'crm · invoices' },
    { id: 'check', tone: 'purple', icon: h(sdk.icon('shieldcheck'), { size: 14 }), title: t.check, what: t.rules, warn: !rules.length },
  ]} />
```

A stage takes `id`, `tone` (`blue`, `green`, `purple`, `orange`), `icon`, `title`, `what` (its main line), `more` (a second line) and `warn` (the line in orange: something is missing). `end` is what closes the line — the task's action (**Run**, **Process**). `compact` draws narrower cards for a strip in a panel beside a list; `dense` keeps one line per card, the second in its tooltip.

### Figures \{#figures\}

| Component | What it draws |
|---|---|
| `Stats` / `Stat` | A page's key figures as tiles: `value` large in its `tone`, `label`, `note`; `onClick` makes the tile open what it counts, `on` marks it when that is what the page shows. `Stats` fits as many tiles as the width allows (`min`, 150 px) or `cols` of them. |
| `sdk.Kpi` | The dashboards' figure card: `label`, `value`, its change against `previous` (good or bad as `lowerIsBetter` says, muted with `neutral`), `format` (number, integer, currency, percent, or a function), `hint` under it, a coloured edge (`tone`), `onClick`. `changeIn="points"` writes a rate's change in points (80 % → 90 % is "+10 pts", not "+12.5 %"); `shown` replaces the written value (a net without its sign) while the change is computed on `value`. `small` draws a compact card — a smaller figure at its natural height, its buttons small too —, as a dashboard's compact stat card: a strip of them keeps its height. |
| `Meter`, `StackedMeter` | How full something is, as a thin bar (`value` in percent, `warn` orange, `alarm` red, or a `tone`); parts of a whole on one bar, each its share, with a `legend`. |
| `Refresh` | The refresh icon at the end of a bar, with "Updated 10:11": the time the page's `data` was read, or `at`, the server's time of a kept answer. With `busy`, while the page reads, the icon turns and "Reading…" shows beside the time of the answer still on screen: a long reading started by *Read again* is seen to run. |

### Facts, findings, lines \{#facts\}

| Component | What it draws |
|---|---|
| `Facts` | Label → value, as a `list`, a `grid`, `tiles` or `inline`; a fact may be `mono`, take a `tone` that asks for attention, a `hint`. A fact that is `null` is left out. |
| `Findings` / `Finding` | What a check found, one line each: its level's colour (`tone`) as a dot or, with `card`, a coloured edge; `label` (the level's word), `area` (what it concerns), the sentence. |
| `LineButton` | A line of a card that opens what it says: `main`, `sub`, `value` at the end. |
| `EventLine` | A line of a history: a `tag`, `what` happened, `when`, the `message` under it. |
| `TreeRows` / `TreeRow` | A tree drawn as rows: the page flattens it, each row with its `depth`, `folder` / `open` for the fold mark, `label`, `sub`, `aside`. |
| `SimpleTable` | A small read-only table with its total — a summary, not the data grid. |

### Forms \{#forms\}

`FieldGrid` / `GridField` lay a form's fields on one grid, as **Liberty Next → Administer → App** does: labels, controls and explanations aligned whatever their length. A field's explanation (`help`) takes one line, cut with an ellipsis: the whole of it on hover, unfolded by a click; `brief={false}` writes it in full. `wide` spans two columns, or `'full'` the line. A field alone, outside a grid, is `Field`.

---

## Lists, charts and text \{#views\}

| View | What it draws |
|---|---|
| `sdk.Grid` | The shared grid — search, filters, sort, grouping, columns, export, the user's saved views. `detail` opens a row; `selection` (`{ key, selected, onChange, selectable? }`) adds a box per row and one in the heading for every row the search and filters leave, the selection kept through a sort or a filter. |
| `sdk.Chart` | Rows as bars (`bar`, `stacked`, upright or `horizontal`), `line`, `area`, `pie` or `donut`, with the look of the dashboards' charts: `data`, `x` (the category), `series` (`key`, `label`, `color` — a theme colour by name or any CSS colour), `height`, `format`, `legend`, `onPick` (the row clicked), `empty`. The chart library is loaded the first time a page draws one. |
| `sdk.Pivot` | Rows as the Data Explorer's pivot: the `dimensions` the reader picks as a foldable hierarchy with subtotals, a `column` spread across, the `measures` to choose among, each value's share (`percent`: of the level above, of the total, or none), totals, Excel (`exportName`). |
| `sdk.Markdown` | Markdown text drawn as the framework draws it (release notes, a flow's description); `compact` for a side panel. |

---

## A screen inside a page \{#screen\}

`<sdk.Screen app="billing" screen="value_lists" values={{ LIST_NAME: 'countries' }} />` shows a framework screen inside the page, opened on the values given (its parameters and filters by name): its grid or reader, its record form, saves and actions — the page keeps its own frame (a catalogue, a list beside a panel) and stops redrawing lists and forms. The screen has no header of its own there, and the values the page gives are not offered again at its top; changed values open it again on them.

`light` draws it quietly: one toolbar line — the screen's own buttons (add, bulk edit, its actions) and the search —, the grid's tools (run again, rows read, views, filters, group, columns, export, the view switch) folded behind one **⋯** button, the "n rows · ms" line left out unless it has a warning to give. Every grid inside follows, a form's nested grid too.

`sdk.Record` opens a screen's record form alone, and `sdk.Import` its import dialog — see [Plugins](./plugins.md#page-record).

---

## Code and documents \{#code\}

### sdk.CodeEditor \{#codeeditor\}

`<sdk.CodeEditor value={xsl} onChange={setXsl} language="xml" height={560} />` — Liberty's code editor, themed, with line numbers and folding, for an XML, a stylesheet, a JSON; `readOnly` to show it only. It is loaded the first time a page draws one.

- `caretRef={ref}` hands the editor's cursor in a text field's shape: `<ui.PlaceholderPicker targetRef={ref} options={…} value={…} onChange={…} />` then puts a name where the cursor is, in a query or a JSON body, as it does in a text box.
- `original={text}` shows two texts side by side, the original on the left and `value` on the right, the differences marked (read only) — as Liberty's configuration versions are compared.

### A document designer \{#designer\}

| Component | What it draws |
|---|---|
| `sdk.PdfView` | A PDF page by page — `data` as bytes, a Blob or base64 — with the regions a server says it drew laid over it: `regions`, `picked`, `onPick` (a click picks a region), `scale` (left out, the page fits its frame), `loading` (the PDF shown stays, dimmed, while the next one comes). The PDF library is loaded the first time a page draws one. |
| `sdk.parseRegions` | Reads the regions a server sends as base64 JSON in a header — NomaUBL's `X-Pdf-Regions` — as `PdfView` takes them. |
| `ui.DocDesigner` | A designer's frame for a document made of ordered sections: the whole document's settings in a `strip` above, the `sections` in print order on the left (picked, dragged with `onMove`, removed with `onRemove`, added from a `palette`), the `preview` in the middle — often a `PdfView` —, the picked section's settings on the right (`inspector`, `inspectorTitle`, `inspectorSub`). |
| `ui.BlockTree` | An outline of nested parts — a column holding rows holding texts and fields: each part on its line under its parent, its kind as a tag, one picked. |

The designer draws; what a section is, and how the document changes, belongs to the page and its server.

---

## Files \{#files\}

| Component | What it does |
|---|---|
| `ui.DropZone` | A place files are dropped on — files or whole folders from the computer, onto any part of the page it wraps: an outline with its `label` ("Drop to put them in Outbound") while they are dragged over, a `hint` under it; each file comes with its path inside the folder dropped. `disabled` refuses them. |
| `ui.pickFiles({ folder?, accept? })` | The computer's own picker, for several files or a folder with what it holds — the button beside the drop zone. |
| `ui.FileViewer` | A file shown by its kind: a PDF drawn, an image, a text — XML, JSON, CSV, a log, code — in the read-only code editor, XML and JSON laid out (**As it is** one click away); anything else says it has no preview, and the page offers the download. |
| `sdk.upload`, `sdk.fetchFile`, `sdk.downloadFile` | The files sent to a function, with the progress of the bytes sent and an `AbortSignal` to stop; a file a function answers, to show (`{ blob, name, type }`) or to save — see [Plugins → Files in and out of a function](./plugins.md#files). |
| `sdk.fileKind`, `sdk.sizeText` | What a file is by its name and type (`pdf`, `image`, `text`, `other` — what `FileViewer` shows); a size in words (840 KB, 2.4 MB). |

---

## Environments \{#environments\}

`<ui.EnvironmentsEditor app="billing" />` is the form that sets up an application's environments, the one Liberty itself uses — see [Environments](../environments.md). Per application, its environments; the picked one's parts (its database, the servers it calls) as stages, and the picked part's pool whole, in the Pools editor's own form (database, account, schemas, database links, tuning, **Test connection**). Superusers only: the server refuses anyone else.

| Setting | Effect |
|---|---|
| `app` | One application only. |
| `prefill` | Opens on a new environment, filled in: its name and its parts' addresses (`{ app, name, parts: { db: { url } } }`). |
| `formOnly` | Just the form of that environment, no list — a page attaching one in place. |
| `onSaved`, `onCancel` | Told the environment saved, or that the form is left. |

As a page, the editor has **Discard** / **Save** in the page header; shown inside another page (`onCancel` given), its own **Cancel** / **Save**.

---

## Icons \{#icons\}

`sdk.icon(name)` gives a menu icon by its name (or `null`), drawn as a component: `h(sdk.icon('receipt'), { size: 14 })`. Names are matched ignoring case and punctuation; they are the menus' own icons:

`activity`, `alert`, `arrowdown`, `arrowup`, `barchart`, `bell`, `belloff`, `bellring`, `book`, `briefcase`, `building`, `calendar`, `check`, `clock`, `code`, `compass`, `database`, `download`, `externallink`, `eye`, `file`, `filebarchart`, `filetext`, `filter`, `filterx`, `folder`, `folderplus`, `folderup`, `gitcompare`, `globe`, `grid`, `harddrive`, `history`, `key`, `layers`, `layoutdashboard`, `link`, `lock`, `mail`, `mailopen`, `messagesquare`, `network`, `package`, `palette`, `pause`, `play`, `plus`, `receipt`, `refreshcw`, `rocket`, `search`, `send`, `settings`, `shield`, `shieldalert`, `shieldcheck`, `sparkles`, `table`, `tag`, `trash`, `trendingup`, `upload`, `user`, `usercheck`, `users`, `wand`, `workflow`, `wrench`, `zap`.

---

## Good practices

- **Take the component before drawing one.** A list beside a panel is `NavSplit`, figures are `Stats` or `sdk.Kpi`, a check's result is `Findings`: the page then reads like Liberty's own editors and follows its changes.
- **Show a screen rather than redoing it.** A list with its record form is `sdk.Screen` (often `light`): its rules, saves and actions come with it.
- **Keep the texts in the application's locales** (`sdk.useTexts`), never in the page's code — see [i18n](./i18n.md#applications).
- **Check a recent component by its presence** and say what the page needs when it is missing.

---

## What's next

- [Plugins → Pages an application ships](./plugins.md#pages) — the contract, its versions, opening a page on something.
- [i18n](./i18n.md) — the languages and the applications' texts.
- [Environments](../environments.md) — an application's environments, set up from one form.
