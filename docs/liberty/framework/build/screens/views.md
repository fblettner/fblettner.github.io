---
title: Screen views
description: "The views of a Liberty Next screen besides its grid — the reader view (cards and the picked record as a page), the editor view (records edited beside their list, tabs drawn as stages), the rows view (a grouped list with icon buttons), a screen that holds one record, several screens as the tabs of one page, a page opened from a row that steps through the rows, a live screen and the choices a screen remembers."
keywords: [Liberty Framework, screen, reader view, editor view, rows view, single record, stages, row click, page, live, refresh, Screen Designer]
---

# Screen views

A screen shows its rows as a grid — the **Table** view — with its chart, and its tree or summary when it has one. Three more views draw the same rows for what the reader does with them:

- the **reader view** for rows that are **read** — references, catalogues, rules: cards on the left, the picked record laid out as a page on the right;
- the **editor view** for records that are **edited** one by one: cards on the left, the picked record's form on the right, drawn in place;
- the **rows view** for a list **watched and acted on** — jobs, loads, a queue: folding groups, one line per row, its actions as icon buttons.

A screen with one of them opens on it; the Table view stays one click away. This page also covers a screen that holds **one record**, **several screens as the tabs of one page**, a **page opened from a row** and how it steps through the rows, a **live** screen and the **choices** a screen keeps for each user.

The views are set in the Screen Designer, stage **Grid → Views** — see [The Screen Designer](./overview.md#designer).

---

## At a glance

<svg viewBox="0 0 1200 528" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="484" rx="14" fill="url(#vwr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Payment terms</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The payment terms offered to customers: what each means, who uses it.</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="106" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">6 rows · 41 ms</text>
  <rect x="770" y="92" width="152" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="771" y="93" width="52" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="797.0" y="106.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reader</text>
  <line x1="824" y1="97" x2="824" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="848.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="873" y1="97" x2="873" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="897.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="124" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="138.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕ Search…</text>
  <rect x="396" y="124" width="47" height="22" rx="5" fill="url(#vwr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="419.5" y="138.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Run</text>
  <rect x="898" y="124" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export ▾</text>
  <rect x="836" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="864.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="784" y="124" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="807.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="722" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="750.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="670" y="124" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="693.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Views</text>
  <rect x="240" y="158" width="43" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="261.5" y="170.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All 6</text>
  <rect x="289" y="158" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="323.0" y="170.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Standard 4</text>
  <rect x="363" y="158" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="397.0" y="170.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Discount 2</text>
  <rect x="240" y="188" width="250" height="268" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="206" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Standard</text>
  <text x="478" y="206" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <rect x="248" y="216" width="234" height="40" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="256" y="228" width="34" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="273.0" y="239.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">30N</text>
  <text x="298" y="234" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">30N · Net 30 days</text>
  <text x="298" y="247" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">from the invoice date</text>
  <rect x="248" y="262" width="234" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="274" width="34" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="273.0" y="285.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">45M</text>
  <text x="298" y="280" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">45M · 45 days end of month</text>
  <text x="298" y="293" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">end of month</text>
  <rect x="248" y="308" width="234" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="320" width="34" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="273.0" y="331.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">60N</text>
  <text x="298" y="326" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">60N · Net 60 days</text>
  <text x="298" y="339" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">large accounts</text>
  <text x="252" y="368" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Discount</text>
  <text x="478" y="368" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <rect x="248" y="376" width="234" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="388" width="34" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="273.0" y="399.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">10C</text>
  <text x="298" y="394" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">10C · Cash, 2% off</text>
  <text x="298" y="407" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">within 10 days</text>
  <rect x="502" y="188" width="458" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="516" y="210" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">30N · Net 30 days</text>
  <rect x="662" y="198" width="53" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="688.5" y="209.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Standard</text>
  <rect x="871" y="196" width="79" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="910.5" y="209.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✎ Edit terms</text>
  <rect x="820" y="196" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="845.0" y="209.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Copy</text>
  <line x1="502" y1="224" x2="960" y2="224" stroke="#1f2937" strokeWidth="1"/>
  <rect x="516" y="234" width="100" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DAYS</text>
  <text x="526" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">30</text>
  <rect x="624" y="234" width="100" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="634" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UPDATED</text>
  <text x="634" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Yesterday</text>
  <rect x="732" y="234" width="100" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="742" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMERS</text>
  <text x="742" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="516" y="294" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHAT IT MEANS</text>
  <text x="516" y="310" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">The invoice is paid 30 days after its date, with no discount.</text>
  <text x="516" y="328" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHO ACTS</text>
  <text x="524" y="344" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">• the seller states it on the invoice</text>
  <text x="524" y="358" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">• the buyer pays on the due date</text>
  <rect x="516" y="368" width="430" height="22" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="526" y="383" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">The default for a new customer.</text>
  <text x="516" y="410" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CUSTOMERS USING IT</text>
  <rect x="516" y="418" width="430" height="18" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="430.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="666" y="430.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SINCE</text>
  <rect x="516" y="440" width="430" height="18" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="452.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="666" y="452.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Jan 2, 2026</text>
  <rect x="516" y="462" width="430" height="18" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="526" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="666" y="474.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Mar 15, 2026</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The view switch</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Reader first, Table a click away</text>
  <line x1="200" y1="113.0" x2="770" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The grid's own toolbar</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">search, filters, views, export</text>
  <line x1="200" y1="167.0" x2="240" y2="135" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chips with counts</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one per value of a column</text>
  <line x1="200" y1="217.0" x2="240" y2="167" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cards, grouped</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">title, second line, coloured badge</text>
  <line x1="200" y1="307.0" x2="256" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The picked record</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tags and row actions as buttons</text>
  <line x1="1000" y1="177.0" x2="900" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Short values as tiles</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a day read as a word</text>
  <line x1="1000" y1="247.0" x2="834" y2="254" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Texts under their heading</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">paragraphs, lists, a note last</text>
  <line x1="1000" y1="317.0" x2="940" y2="348" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
  <rect x="1000" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Related lists, light</text>
  <text x="1010" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no toolbar under 15 rows</text>
  <line x1="1000" y1="417.0" x2="946" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwr-arrow)"/>
</svg>

---

## The view switch \{#switch\}

Above the grid, on the line of the row count, a switch offers the views the screen has, in this order:

| Button | View | Shown when |
|---|---|---|
| **Edit** | The editor view | The screen has an *Editor view*. |
| **List** | The rows view | The screen has a *Rows view*. |
| **Reader** | The reader view | The screen has a *Reader view*. |
| **Table** | The grid | Always. |
| **Chart** | The chart | Always. |
| **Tree** | The tree | The screen has a *Tree view*. |
| **Summary** | The summary | The screen has a [Summary view](../../saved-views.md#summary). |

The screen opens on the first of the editor, rows, reader and summary views it has, else on the Table. The three new views are drawn **by the grid itself**: its toolbar stays above them — search, **Run**, the row limit, the screen's buttons, **Views**, **Filters**, **Group**, **Columns**, **Export** — and applies to them, as do the [period and the choices at the top](./columns.md) and the filters. Each lists every row read (not only the page in view).

In the designer, each view is kept once its first field — the card's or the row's title — is filled; clearing it removes the view.

---

## The reader view \{#reader\}

The reader view is for rows nobody scans in a grid but everybody reads: a status reference, a set of business rules, a catalogue. **Grid → Views → Reader view**:

| Field | What it does |
|---|---|
| **Card title** *(required)* | What a card says first: a column, or a text with columns in braces (`{CODE} · {NAME}`). It is also the picked record's title. |
| **Card second line** | A column or a text with columns in braces, under the title. |
| **Badge** | A column shown as a coloured tag on each card — the colour its list of values gives. |
| **Badge colour** | A column of the rows giving the badge's colour (blue, green, orange, red, purple, yellow, neutral) when its list gives none. |
| **Grouped under** | The column whose values head the groups of cards, each with its count. |
| **Chips** | Columns offered as chips above the list, with their counts: a coded column gives one chip per value, a yes / no column one chip. **All** comes first. |
| **Tags** | Columns shown as tags beside the picked record's title (a yes / no column only when yes). |
| **Short values** | Columns shown as tiles under the title — a version, a date, a count; an empty one is left out. |
| **Texts read** | The columns read on the picked record, each under its label, in this order; an empty one is left out. |
| **Note** | A column shown last, as a highlighted note. |
| **When a record is picked** | A row-menu action run without a word when a card is picked — a message marked read as it is opened. |

### What the reader sees \{#reader-page\}

The screen opens with nothing picked: *Pick a record to read it.* A click on a card lays the record out on the right:

- its title, its **tags**, and the **row actions** offered on it as buttons — with the action's icon when it has one (a button that [asks the assistant](./actions-and-lifecycle.md#ask-assistant) shows the assistant's mark ✦ when it names none), only those whose conditions hold on that row;
- its **short values** as tiles;
- each **text** under its heading, laid out as it is written: paragraphs kept, lines starting with `-` or `•` as a list, a column in the `pairs` format as a tag and its text on each line; a coded column says its label;
- the **note**, last;
- then the record form's **lists of related rows** (its [nested-table tabs](./nested-tabs.md#nested-table)), each under its tab's title.

A chip narrows the cards to the rows holding its value; **All** shows them all again.

*When a record is picked* runs its action only on a row where the action is offered (its conditions hold) and for a reader allowed to run it — an action he may not run is not offered, so not run.

### Light lists under a record \{#light-lists\}

Under a picked record, a related list of **at most 15 rows** is drawn light: no toolbar, no pager, as tall as its rows. A longer list keeps the whole grid — search, filters, export — in a box of its own. These lists are read only in the reader view.

---

## The editor view \{#editor\}

<svg viewBox="0 0 1200 448" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwe-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwe-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwe-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwe-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="404" rx="14" fill="url(#vwe-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Alert rules</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Who is told what, and when.</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="106" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">3 rows · 22 ms</text>
  <rect x="790" y="92" width="142" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="791" y="93" width="42" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="812.0" y="106.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Edit</text>
  <line x1="834" y1="97" x2="834" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="858.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="883" y1="97" x2="883" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="907.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="124" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="138.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕ Search…</text>
  <rect x="396" y="124" width="47" height="22" rx="5" fill="url(#vwe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="419.5" y="138.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Run</text>
  <rect x="898" y="124" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export ▾</text>
  <rect x="836" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="864.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="784" y="124" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="807.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="722" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="750.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="670" y="124" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="693.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Views</text>
  <rect x="240" y="158" width="200" height="196" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="168" width="180" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="340.0" y="182.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New</text>
  <rect x="248" y="200" width="184" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="217" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Overdue invoice</text>
  <text x="258" y="231" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">every day · 08:00</text>
  <rect x="390" y="213" width="26" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="403.0" y="224.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <rect x="248" y="248" width="184" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="265" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Credit limit reached</text>
  <text x="258" y="279" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">on each order</text>
  <rect x="390" y="261" width="26" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="403.0" y="272.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <rect x="248" y="296" width="184" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="313" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">New customer</text>
  <text x="258" y="327" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">on creation</text>
  <rect x="385" y="309" width="31" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="400.5" y="320.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Off</text>
  <rect x="452" y="158" width="508" height="250" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="180" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Overdue invoice</text>
  <line x1="452" y1="192" x2="960" y2="192" stroke="#1f2937" strokeWidth="1"/>
  <rect x="466" y="202" width="152" height="44" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="476" y="219" fill="#4a9eff" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRIGGER</text>
  <text x="476" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Invoice overdue</text>
  <line x1="618.0" y1="224" x2="630.0" y2="224" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#vwe-flow)"/>
  <rect x="630" y="202" width="152" height="44" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="640.0" y="219" fill="#4ade80" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RECIPIENTS</text>
  <text x="640.0" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">2 roles</text>
  <line x1="782.0" y1="224" x2="794.0" y2="224" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#vwe-flow)"/>
  <rect x="794" y="202" width="152" height="44" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="804.0" y="219" fill="#c084fc" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <text x="804.0" y="236" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">ACME is late</text>
  <text x="466" y="268" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS THAT TRIGGERS</text>
  <rect x="466" y="274" width="480" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="476" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Overdue ▾</text>
  <text x="466" y="314" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DAYS LATE</text>
  <rect x="466" y="320" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="476" y="334.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <line x1="452" y1="364" x2="960" y2="364" stroke="#1f2937" strokeWidth="1"/>
  <rect x="904" y="374" width="42" height="22" rx="5" fill="url(#vwe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="925.0" y="388.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="836" y="374" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="867.0" y="388.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Cancel</text>
  <rect x="763" y="374" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="796.5" y="388.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Duplicate</text>
  <rect x="466" y="374" width="52" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="492.0" y="388.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Opens on the Edit view</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Table stays one click away</text>
  <line x1="200" y1="113.0" x2="790" y2="103" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">New, when it may add</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an empty form on the right</text>
  <line x1="200" y1="187.0" x2="250" y2="179" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The records as cards</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">title, second line, badge</text>
  <line x1="200" y1="277.0" x2="256" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Another card</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asks first if edits are unsaved</text>
  <line x1="200" y1="357.0" x2="256" y2="318" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tabs drawn as stages</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">icon, title, stage line</text>
  <line x1="1000" y1="167.0" x2="920" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="1000" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The form, in place</text>
  <text x="1010" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the picked stage's fields</text>
  <line x1="1000" y1="277.0" x2="946" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
  <rect x="1000" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Save, Cancel, Delete…</text>
  <text x="1010" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Cancel puts the form back</text>
  <line x1="1000" y1="367.0" x2="930" y2="397" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwe-arrow)"/>
</svg>

The editor view edits records **beside their list**, the way Liberty's own editors work. **Grid → Views → Editor view**:

| Field | What it does |
|---|---|
| **Card title** *(required)* | What a card says first: a column or a text with columns in braces. It is also the form's heading. |
| **Card second line** | A column or a text with columns in braces; blank shows none. |
| **Badge** | A column shown as a coloured tag on each card (a state). |
| **Grouped under** | The column whose values head the groups of cards. |

The screen opens with nothing picked: *Pick a record, or add one.* A click on a card draws its **record form on the right, in place** — the same form as the dialog, with **Save**, **Cancel**, **Delete** and **Duplicate**. **Cancel** puts the form back as it was read; a save reads the list again. **＋ New** at the top of the list opens an empty form, offered when the screen can add (an insert query, neither *No new record* nor *Read only*).

Picking another card, or **New**, while the form holds changes not saved asks first (*Unsaved changes*).

### Tabs drawn as stages \{#stages\}

A record form with several tabs can draw them as **stages**, the look of Liberty's own editors: a card per tab, in order, each with its icon, its title and a line saying what the tab holds for this record; the picked stage's fields below. It suits a record that is set up step by step — a trigger, its recipients, its message.

In the Screen Designer, stage **Record form**, open a tab's **Tab settings**:

| Field | What it does |
|---|---|
| **Tabs drawn as stages (a card each)** | A setting of the whole form: its tabs become stages. |
| **Stage line (`{FIELD}` placeholders)** | What the tab's card says, with fields in braces — `{TRIGGER_STATUS}`. A coded value reads as its label, a day as it reads. |
| **Stage icon** | The tab card's icon. |

Stages show in the editor view, in the record dialog and on a screen that holds one record. Tab settings are described on [Dialog builder → Tab settings](./dialog-builder.md#tab-settings).

---

## The rows view \{#rows\}

<svg viewBox="0 0 1200 354" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="310" rx="14" fill="url(#vwl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Data loads</text>
  <text x="240" y="64" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The nightly loads: when each runs, how it stands.</text>
  <line x1="220" y1="76" x2="980" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="106" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">5 rows · 18 ms</text>
  <rect x="330" y="97" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M332.5,102.5 L334.8,104.8 L338.8,100" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="347" y="106" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Live (every 10 s)</text>
  <rect x="800" y="92" width="142" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="801" y="93" width="42" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="822.0" y="106.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">List</text>
  <line x1="844" y1="97" x2="844" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="868.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Table</text>
  <line x1="893" y1="97" x2="893" y2="109" stroke="#334155" strokeWidth="1"/>
  <text x="917.5" y="106.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Chart</text>
  <rect x="240" y="124" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="138.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">⌕ Search…</text>
  <rect x="396" y="124" width="47" height="22" rx="5" fill="url(#vwl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="419.5" y="138.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Run</text>
  <rect x="898" y="124" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Export ▾</text>
  <rect x="836" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="864.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Columns</text>
  <rect x="784" y="124" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="807.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Group</text>
  <rect x="722" y="124" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="750.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filters</text>
  <rect x="670" y="124" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="693.5" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Views</text>
  <rect x="240" y="158" width="720" height="90" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="158" width="720" height="26" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="175" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾  Customers</text>
  <text x="333.88" y="175" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <line x1="240" y1="184" x2="960" y2="184" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="198" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Customer import</text>
  <text x="266" y="210" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.customers_load</text>
  <text x="520" y="204" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">every day · 02:00</text>
  <rect x="690" y="192" width="26" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="703.0" y="203.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <text x="944" y="204" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="922" y="204" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙</text>
  <text x="900" y="204" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">▷</text>
  <line x1="240" y1="216" x2="960" y2="216" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="230" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Address check</text>
  <text x="266" y="242" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.address_check</text>
  <text x="520" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">every hour</text>
  <rect x="690" y="224" width="31" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="705.5" y="235.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Off</text>
  <text x="944" y="236" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="922" y="236" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙</text>
  <text x="900" y="236" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">▷</text>
  <rect x="240" y="256" width="720" height="58" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="256" width="720" height="26" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="273" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">▾  Orders</text>
  <text x="317.92" y="273" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <line x1="240" y1="282" x2="960" y2="282" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="296" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Order import</text>
  <text x="266" y="308" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">crm.orders_load</text>
  <text x="520" y="302" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">every 15 min</text>
  <rect x="690" y="290" width="49" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="714.5" y="301.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Running</text>
  <text x="944" y="302" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⋯</text>
  <text x="922" y="302" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">⚙</text>
  <text x="900" y="302" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">▷</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Live</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">reads again on its own · untick to stop</text>
  <line x1="200" y1="87.0" x2="332" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Folding groups</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one or two columns, with counts</text>
  <line x1="200" y1="177.0" x2="241" y2="171" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="20" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Title over a mono line</text>
  <text x="30" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens the record</text>
  <line x1="200" y1="257.0" x2="266" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Opens on the List view</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Table one click away</text>
  <line x1="1000" y1="113.0" x2="820" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chosen columns</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">text, or a coloured tag</text>
  <line x1="1000" y1="177.0" x2="732" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Row actions with an icon</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">buttons · the others in ⋯</text>
  <line x1="1000" y1="297.0" x2="950" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwl-arrow)"/>
</svg>

The rows view draws a list the way the Nomaflow jobs page draws its jobs — for a list people watch and act on. **Grid → Views → Rows view**:

| Field | What it does |
|---|---|
| **Row title** *(required)* | What a row says first: a column or a text with columns in braces. |
| **Second line** | A line under the title in a fixed-width font (an id): a column or a text with columns in braces. |
| **Grouped under** | One or two columns whose values head groups that fold, each with its count. |
| **Columns shown** | The columns shown on each row after the title: a coded one as a coloured tag (a yes / no column as a tag when yes), a long text cut to one line. |

On each row, the **row actions that have an icon** are buttons at its end — only those offered on that row —, and **⋯** opens the row's menu for the others. A click on the title opens the record. An action's icon is set in the action designer (**Icon**: *A row action with an icon is a button on each row of the rows view*) — see [Actions and lifecycle](./actions-and-lifecycle.md).

### Dates as words \{#dates\}

In the reader and rows views, a date reads as a person reads it: **Today** and **Yesterday** by their word, another day as the reader's language writes it (*24 Oct 2026*), with the time when the column has one, in the reader's time zone. The grid keeps its sortable form.

---

## A screen that holds one record \{#single-record\}

A setting — a few values an application keeps once — needs no grid for a single row. A screen with **One record** ticked (**Grid → Views**, saved as `single_record`) opens on that record's **form alone**: no run bar, no list, no grid toolbar, the form titled by the screen and saved in place with **Save** and **Cancel** under it. **Cancel** puts the form back as it was read; after a save the record is read again.

When the read returns no row, the screen shows its grid as any other.

---

## Several screens as the tabs of one page \{#screen-tabs\}

A menu entry can open several screens of one application as the **tabs of one page** — accounts and roles under one *Security* entry. In the menu builder:

| Field | Value |
|---|---|
| **What it opens** | *page* |
| **Opens** | `/screens/<app>/<entry>` — `<entry>` is this menu entry's own **Id** |
| **Screens the page works through** *(Advanced)* | The screens, in the order of the tabs |

The page takes the entry's label and icon as its title; a switch above it names each screen by its label. Each tab draws its screen as a page draws one — its grid, its views, its form, without a header of its own — and keeps it as it was left (rows, filters, a form being changed) when another tab is picked.

The entry is shown to whoever may read one of its screens, or is given the entry; giving the entry gives its screens. See [Item types](../menus/item-types.md#app-page) for the other page entries.

---

## A page opened from a row \{#row-page\}

<svg viewBox="0 0 1200 334" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="vwd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="vwd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="vwd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="vwd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="94" width="760" height="216" rx="14" fill="url(#vwd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="220" y="34" width="760" height="28" rx="6" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="234" y="52" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">← Back</text>
  <text x="300" y="52" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="350.56" y="52" fill="#64748b" fontSize="9.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="364.56" y="52" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice FA-2026-0142</text>
  <rect x="550" y="38" width="96" height="20" rx="10" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="564" y="52" fill="#4a9eff" fontSize="11" fontFamily="system-ui, sans-serif">‹</text>
  <text x="598" y="52" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">3 / 50</text>
  <text x="630" y="52" fill="#4a9eff" fontSize="11" fontFamily="system-ui, sans-serif">›</text>
  <text x="240" y="120" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice FA-2026-0142</text>
  <rect x="420" y="108" width="35" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="437.5" y="119.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent</text>
  <line x1="220" y1="134" x2="980" y2="134" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="250" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="412" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="422" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ISSUED ON</text>
  <text x="422" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">11/16/2026</text>
  <rect x="584" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="594" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INCL. VAT</text>
  <text x="594" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">€1,250.00</text>
  <rect x="756" y="146" width="160" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="766" y="162" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="766" y="180" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <text x="240" y="220" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">The application's page, opened in place over the screen</text>
  <rect x="240" y="230" width="720" height="60" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="264" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">…the page as the application draws it…</text>
  <rect x="20" y="26" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="41" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Back</text>
  <text x="30" y="54" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">to the screen as it was left</text>
  <line x1="200" y1="43.0" x2="234" y2="48" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where it comes from</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the screen › the page</text>
  <line x1="200" y1="87.0" x2="320" y2="60" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
  <rect x="1000" y="26" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="41" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where it stands</text>
  <text x="1010" y="54" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in the grid's order</text>
  <line x1="1000" y1="43.0" x2="646" y2="48" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
  <rect x="1000" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Previous / next</text>
  <text x="1010" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or the ← → arrow keys</text>
  <line x1="1000" y1="107.0" x2="630" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#vwd-arrow)"/>
</svg>

On the *What it is* stage, **When a row is clicked** → **Behavior** *Open a page route…* with **Page route** — saved as `row_click_route`, with `{COLUMN}` placeholders filled from the clicked row — makes a click on a row open a page instead of the record's form. When that address is a page of an application (`/app/<app>/<page>?…`) or a screen (`/screen/<app>/<id>?…`), it opens **in place, over the screen**, in the same tab:

- the bar above it says **Back · the screen › the page**;
- **Back** returns to the screen as it was left — its rows, its picked record, its filters;
- another address opens in the browser's tab.

An action that opens an address of the application in the same tab (an *Open a link* step with **In a new tab** unticked) does the same — see [Actions and lifecycle](./actions-and-lifecycle.md).

### Back to where it came from \{#back\}

Any page reached from another one — from a dashboard card, a row, a link or a button, in a tab of its own — shows **Back** above its content: a click returns to the page it was opened from and closes the tab the page took. A page opened from the menu, from the tab strip or from an address typed in the browser has no **Back**: it was opened from nowhere.

### Stepping through the rows \{#step\}

A page opened from a row **steps through the rows** of the grid. Beside the crumbs, the bar says where it stands — *3 / 50*, in the grid's order (its filters and sort, every page) — with **‹ previous** and **next ›**; the **←** and **→** keys step too, except while typing in a field. An invoice opened from the list goes to the next one without going back.

### The page only for some rows \{#route-when\}

**The page only when** (under **Page route**, saved as `row_click_route_when`) lists the rules a row must meet for the page to open — each a **Field** and the values it **Is one of**, all of them holding. Any other row opens the screen's **own record** instead. An event that names an invoice opens the invoice; one that names none opens its detail. Stepping goes through the rows the page is for.

---

## A screen that stays live \{#live\}

A screen can read its list again on its own every so many seconds — **Read again every (seconds)** on the *What it is* stage (`refresh_seconds`, from 5 to 3600), blank to read it on demand — for a scheduler, a queue, a monitor. Beside the row count, the box **Live (every 10 s)** is ticked; unticking it stops the reading until it is ticked again.

The list is not read again while a read is under way, while a window is open over the screen (a record being changed is never read again under its user), while the browser tab is hidden, or while another tab of the workspace is shown.

---

## A screen remembers its reader's choices \{#choices\}

The **period** at the top, the date it applies to and the **choices** beside it are kept for each user and each screen, on the server — they follow the user to another browser — and the screen opens on them the next time. A period picked as *last 30 days* stays the last 30 days, not the dates of that day.

A screen opened from a link that says what to show (its filters, its period) opens on the link's values, and keeps the user's own choices as they were. A saved grid view keeps these choices with the layout — see [Saved grid views](../../saved-views.md).

---

## The screen's header \{#header\}

A screen is titled by its **label**, in the reader's language. Under it, its **Description** (*What it is* stage, in the other languages too) says what the screen is for, when it says more than the label; its tooltip gives the connector and the read query. The workspace tab names the screen and its application by the application's name.

---

## Access

The views follow the screen's permissions — a user who may run its read query sees the screen in every view; saving in the editor view or in a one-record form needs the write permissions of a dialog. See [Permissions — gated by the read query](./overview.md#permissions). The actions offered on a record, in the reader and rows views, are those the user may run.

---

## Tips & best practices

- **Pick the view by what people do.** Reading a reference → reader view; changing a handful of records → editor view; watching jobs or loads → rows view with a live refresh. Keep the Table view for exports and bulk work.
- **Write card titles with two columns.** `{CODE} · {NAME}` reads better than a bare code, and the search finds both.
- **Give the row actions an icon** on a rows-view screen: they become one-click buttons on each row.
- **Use stages for records set up in steps.** A stage line such as `{TRIGGER_STATUS}` tells, before opening a tab, what it holds.
- **Narrow a page route with *The page only when*** when only some rows have a page — the others still open their record.
- **Keep live screens light.** A short interval reads the list again for every user who has it open; 10 to 60 seconds suits most monitors.
