---
title: Translations and icons
description: "Menu labels per language with the l map (l.fr, l.de…), how the language is chosen, and the icon names the Liberty Next sidebar can draw."
keywords: [Liberty Next, menus, translation, l.fr, language, X-Liberty-Lang, Accept-Language, icon, sidebar]
---

# Translations and icons

Two fields of every menu item shape what the user reads in the sidebar: `l`, the label per language, and `icon`.

---

## At a glance

<svg viewBox="0 0 1320 360" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="tri-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="tri-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="tri-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="tri-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="320" rx="14" fill="url(#tri-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="50" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Security</text>
  <text x="302" y="50" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">security</text>
  <rect x="360" y="39" width="48" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="384.0" y="51.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">folder</text>
  <rect x="415" y="38" width="57" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="443.5" y="52.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Clone</text>
  <rect x="478" y="38" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="521.5" y="52.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⑂ Find usages</text>
  <rect x="240" y="74" width="123" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="75" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="269.5" y="88.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">General</text>
  <line x1="299" y1="79" x2="299" y2="91" stroke="#334155" strokeWidth="1"/>
  <text x="331.0" y="88.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Advanced</text>
  <text x="240" y="116" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="240" y="121" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="135.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Security</text>
  <text x="240" y="155" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">The name shown in the menu.</text>
  <text x="240" y="174" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ICON</text>
  <rect x="240" y="179" width="520" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="193.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">shield</text>
  <text x="240" y="213" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">The small picture shown before the label.</text>
  <text x="240" y="238" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">⋯</text>
  <rect x="240" y="250" width="520" height="72" rx="8" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="252" y="267" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IN THE OTHER LANGUAGES</text>
  <text x="391.7584" y="267" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Left blank, the text above is shown.</text>
  <text x="252" y="302" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">French</text>
  <text x="330" y="283" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Label</text>
  <rect x="330" y="288" width="418" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="340" y="302.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sécurité</text>
  <rect x="850" y="40" width="230" height="220" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="864" y="62" fill="#64748b" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CRM</text>
  <text x="866" y="88" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">◫</text>
  <text x="884" y="88" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Overview</text>
  <text x="866" y="114" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⛉</text>
  <text x="884" y="114" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Security</text>
  <text x="882" y="140" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">☺</text>
  <text x="900" y="140" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Users</text>
  <text x="882" y="166" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">⚿</text>
  <text x="900" y="166" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Roles</text>
  <text x="866" y="192" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">▤</text>
  <text x="884" y="192" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Sales</text>
  <text x="864" y="230" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">label in the interface language;</text>
  <text x="864" y="243" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">the label as written otherwise</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two tabs</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">General · Advanced</text>
  <line x1="200" y1="91.0" x2="240" y2="85" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tri-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Icon</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a name the sidebar draws</text>
  <line x1="200" y1="187.0" x2="240" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tri-arrow)"/>
  <rect x="20" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">In the other languages</text>
  <text x="30" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one line per language</text>
  <line x1="200" y1="287.0" x2="240" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tri-arrow)"/>
  <rect x="1120" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">In the sidebar</text>
  <text x="1130" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">icon + label of the user's language</text>
  <line x1="1120" y1="117.0" x2="1080" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tri-arrow)"/>
  <rect x="1120" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The label in French</text>
  <text x="1130" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the label as written</text>
  <line x1="1120" y1="287.0" x2="760" y2="299" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tri-arrow)"/>
</svg>

---

## Translations — the `l` map \{#translations\}

`label` is the default label; `l` adds one label per language:

```toml
[[menus.crm.items]]
id = "security"
label = "Security"
l = { fr = "Sécurité", de = "Sicherheit" }
icon = "shield"
```

On the picked entry's panel (**Liberty Next → Screens → Menus**), the **In the other languages** block under the fields of the **General** tab gives the label in each other language: one line per language, the label as written shown greyed in an empty box. The languages offered are those of the interface, plus any the entry already carries; with several, the block starts folded and its heading says how many labels are given (*3 of 8 given*). A box left blank is not saved, and the label as written is shown.

The application's own name and group, shown in the application switcher, are translated with the **In the other languages** block of the application's panel (**Application name**, **Group**): it offers the languages the interface holds, besides the configuration's own language, and those already set — see [i18n](../../apps/i18n.md#installed).

### Which language \{#language\}

For each request, the language is, in order:

1. the `X-Liberty-Lang` header — the web application sends the language chosen in its interface;
2. otherwise the first language of the browser's `Accept-Language`, without its region (`fr-CA` → `fr`);
3. otherwise the default language of **Liberty Next → Administer → App**.

When `l` has no entry for that language, `label` is used. Use lowercase codes (`fr`, not `FR`).

Translate folders too: their label is what the user sees first. The screens' titles and column labels are translated in the dictionary and the screens, not here — see [Dictionary](../../dictionary.md).

---

## Icons \{#icons\}

`icon` names one of the icons the sidebar draws. Names are matched ignoring case and punctuation (`Shield`, `shield`, `trending-up` all work):

| Name | Name | Name | Name |
|---|---|---|---|
| `activity` | `externallink` | `link` | `shield` |
| `alert` | `eye` | `lock` | `shieldalert` |
| `arrowdown` | `file` | `mail` | `shieldcheck` |
| `arrowup` | `filebarchart` | `mailopen` | `sparkles` |
| `barchart` | `filetext` | `messagesquare` | `table` |
| `bell` | `filter` | `network` | `tag` |
| `belloff` | `filterx` | `package` | `trash` |
| `bellring` | `folder` | `palette` | `trendingup` |
| `book` | `folderplus` | `pause` | `upload` |
| `briefcase` | `folderup` | `percent` | `user` |
| `building` | `gitcompare` | `play` | `usercheck` |
| `calendar` | `globe` | `plus` | `users` |
| `check` | `grid` | `receipt` | `wand` |
| `clock` | `harddrive` | `refreshcw` | `workflow` |
| `code` | `history` | `rocket` | `wrench` |
| `compass` | `key` | `search` | `zap` |
| `database` | `layers` | `send` |   |
| `download` | `layoutdashboard` | `settings` |   |

Any other name draws no icon, without error. The **Icon** field of the **General** tab is typed as text: type one of these names.

Common choices: `shield` for security, `users` / `user` for people, `key` for roles, `database` / `table` for data, `barchart` / `trendingup` for reports, `percent` for rates and taxes, `settings` for administration, `folder` for plain folders.
