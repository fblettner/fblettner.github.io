---
title: Folders & access
description: "Files → Folders & access: the server's folders as a tree, picked by name; a folder offered in one click, its label, kind (shared or a folder per user) and versions; who may do what per role or user down the sub-folders; who is told when a file arrives; everyone's activity; the settings — overview links, server folders by name, versions store, largest e-mail, personal folders, destinations of Send to…, deposit by API."
keywords: [Files, NomaFile, nomafile, folders, personal folders, overview links, access rights, Read, Read & write, Manage, No access, offer a folder, versions, watchers, activity, destinations, API endpoint, deposit by API, Docker volume]
---

# Folders & access

**Files → Folders & access** decides which folders of the server people see in Files and what they may do there. Nobody types a path: the server's folders are picked by their name, in a tree. The page has three tabs — **Folders**, **Activity** and **Settings**, the last two for administrators. Nothing opens by itself: a folder is picked.

---

## At a glance

<svg viewBox="0 0 1200 430" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfadm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfadm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfadm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfadm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="396" rx="14" fill="url(#nfadm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Folders &amp; access</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The server's folders offered to people, who may do what in each, who is told when a file arrives; the activity.</text>
  <rect x="240" y="74" width="187" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="75" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="269.5" y="88.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Folders</text>
  <line x1="299" y1="79" x2="299" y2="91" stroke="#334155" strokeWidth="1"/>
  <text x="331.0" y="88.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Activity</text>
  <line x1="363" y1="79" x2="363" y2="91" stroke="#334155" strokeWidth="1"/>
  <text x="395.0" y="88.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="104" width="220" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="122" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">THE SERVER'S FOLDERS</text>
  <text x="252" y="144" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾ Documents</text>
  <rect x="246" y="154" width="208" height="21" rx="5" fill="rgba(74,158,255,0.14)"/>
  <text x="266" y="168" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">▸ Invoices</text>
  <rect x="360.4" y="157" width="91.60000000000001" height="14" rx="7.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="406.2" y="167.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">offered · 3 access</text>
  <text x="266" y="192" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▸ Inbound</text>
  <text x="266" y="216" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▸ Contracts</text>
  <rect x="470" y="104" width="490" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="482" y="122" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DOCUMENTS › INVOICES</text>
  <rect x="755" y="110" width="93" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="801.5" y="122.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Stop offering it</text>
  <rect x="852" y="110" width="53" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="878.5" y="122.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="909" y="110" width="39" height="18" rx="5" fill="url(#nfadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.5" y="122.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <text x="482" y="150" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Label</text>
  <rect x="580" y="137" width="368" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="590" y="150.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoices</text>
  <text x="482" y="176" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <rect x="580" y="163" width="368" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="590" y="176.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoices to send and received</text>
  <text x="482" y="202" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Kind</text>
  <rect x="580" y="189" width="156" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="581" y="190" width="50" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="606.0" y="202.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shared</text>
  <line x1="632" y1="194" x2="632" y2="204" stroke="#334155" strokeWidth="1"/>
  <text x="684.0" y="202.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">A folder per user</text>
  <text x="482" y="228" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Versions</text>
  <text x="580" y="228" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10  kept, for  90  days</text>
  <line x1="470" y1="240" x2="960" y2="240" stroke="#1f2937" strokeWidth="1"/>
  <text x="482" y="258" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHO HAS ACCESS</text>
  <text x="482" y="284" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Role · Accounting</text>
  <rect x="600" y="270" width="232" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="601" y="271" width="39" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="620.5" y="283.5" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <line x1="641" y1="275" x2="641" y2="285" stroke="#334155" strokeWidth="1"/>
  <text x="679.5" y="283.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Read &amp; write</text>
  <line x1="718" y1="275" x2="718" y2="285" stroke="#334155" strokeWidth="1"/>
  <text x="743.0" y="283.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Manage</text>
  <line x1="768" y1="275" x2="768" y2="285" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="283.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">No access</text>
  <rect x="840" y="272" width="35" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="857.5" y="283.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">here</text>
  <text x="482" y="310" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">JSMITH</text>
  <rect x="600" y="296" width="232" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.5" y="309.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Read</text>
  <rect x="642" y="297" width="75" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="679.5" y="309.5" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Read &amp; write</text>
  <line x1="718" y1="301" x2="718" y2="311" stroke="#334155" strokeWidth="1"/>
  <text x="743.0" y="309.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Manage</text>
  <line x1="768" y1="301" x2="768" y2="311" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="309.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">No access</text>
  <rect x="840" y="298" width="35" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="857.5" y="309.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">here</text>
  <rect x="482" y="330" width="230" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="492" y="343.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Give access to a role or a user…</text>
  <rect x="720" y="330" width="71" height="20" rx="5" fill="url(#nfadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="755.5" y="343.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Give access</text>
  <text x="482" y="370" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">WHEN A FILE ARRIVES</text>
  <text x="482" y="388" fill="#cbd5e1" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Role · Accounting</text>
  <rect x="600" y="376" width="159" height="18" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="601" y="377" width="66" height="16" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="634.0" y="388.5" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">In Liberty</text>
  <line x1="668" y1="381" x2="668" y2="389" stroke="#334155" strokeWidth="1"/>
  <text x="693.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">E-mail</text>
  <line x1="718" y1="381" x2="718" y2="389" stroke="#334155" strokeWidth="1"/>
  <text x="738.5" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Both</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Three tabs</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Settings for a superuser</text>
  <line x1="200" y1="87.0" x2="240" y2="85" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The server's folders</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">by name, never a path</text>
  <line x1="200" y1="167.0" x2="252" y2="144" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Offered ones marked</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">with their access</text>
  <line x1="200" y1="267.0" x2="410" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The folder's settings</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">label, kind, versions</text>
  <line x1="1000" y1="137.0" x2="940" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Who may do what</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">per role or user, inherited below</text>
  <line x1="1000" y1="287.0" x2="880" y2="282" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Who is told</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">in Liberty, e-mail or both</text>
  <line x1="1000" y1="377.0" x2="770" y2="385" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfadm-arrow)"/>
</svg>

---

## Folders \{#folders\}

**The server's folders** on the left shows each server folder allowed in the [settings](#settings) by its name, the folders under it read as they are unfolded. An offered folder is marked with its access (*offered · 3 access*, *offered · a folder per user*, *personal folders*). A folder offered outside the server folders is listed apart, flagged *not on the server*.

What the right part shows depends on the folder picked:

| Folder picked | Right part |
|---|---|
| **Not offered** | *Nobody sees this folder in Files* and **Offer this folder**: one click offers it as a shared folder, under its own name. |
| **Offered** | Its settings, then who may do what in it, and who is told when a file arrives. |
| **Inside an offered folder** | Who may do what at that place: set here, an access replaces the one the offered folder gives, for that role or user. |

### An offered folder's settings \{#folder-settings\}

| Field | Content |
|---|---|
| **Label** | What people see in Files. |
| **Description** | Shown under the label on the user's card. |
| **Kind** | **Shared** — everyone given access sees the same files —, or **A folder per user** — each user gets a folder of his own under it, manages it and shares it as he wishes (**Share**, in Files); nobody else sees it otherwise (an administrator excepted). |
| **Versions** | How many earlier contents are kept when a file is replaced or deleted, and for how many days (10 and 90 by default). |

**Stop offering it**, **Discard** and **Save** sit above the form. Stopping asks first: the folder's access and notices are removed, its files stay on the server, untouched. A folder offered but missing on the disk is flagged: create it, or check the volume.

### Who has access \{#access-rights\}

One line per role or user with access at that place: **Who**, **Access** — **Read**, **Read & write**, **Manage**, **No access**, changed with one click —, and **Set on**: *here*, or the folder it comes from. **Remove** takes away what is set here, and what comes from above applies again.

To add one: **Give access to a role or a user…**, a level, **Give access**. Rights add up across a user's roles. Set on a sub-folder, an access replaces the one from above for that role or user — **No access** takes it away there. What each level allows: [Rights](./overview.md#rights).

### When a file arrives \{#watchers\}

The roles, users or e-mail addresses told when a file arrives at that place or below, each one **In Liberty**, **E-mail** or **Both** (an address, by e-mail). **Tell a role or a user…** or an address, the channel, **Add**. Users may also ask for it themselves, with [Notify me](./files.md#notify).

---

## Activity \{#activity\}

**Activity** lists everything done in Files: **When**, **Who**, **Did** (put, downloaded, opened, renamed, moved, deleted, restored, commented, signalled, sent by e-mail, sent to a destination, made a folder, changed an access, a folder, the settings or a destination), **Folder**, **File**, **To / from**, **Size**, **Detail**. It is filtered by folder, by who, by action and by a few letters of a file, a recipient or a detail, and exported like any list.

---

## Settings \{#settings\}

The **Settings** tab shows an administrator the **Overview links**; a superuser sees every section: the server, the personal folders, the overview links, the destinations and the deposit by API.

<svg viewBox="0 0 1200 544" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="494" rx="14" fill="url(#nfst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="34" width="199" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="271.5" y="49.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Folders</text>
  <line x1="303" y1="39" x2="303" y2="53" stroke="#334155" strokeWidth="1"/>
  <text x="337.0" y="49.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Activity</text>
  <rect x="372" y="35" width="66" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="405.0" y="49.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Settings</text>
  <text x="240" y="80" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PERSONAL FOLDERS</text>
  <rect x="916" y="65" width="44" height="22" rx="5" fill="url(#nfst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="938.0" y="79.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="847" y="65" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="877.5" y="79.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <text x="240" y="100" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">A folder of his own for each user, one sub-folder named after him under the place picked, made when he first opens it.</text>
  <text x="240" y="130" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Personal folders</text>
  <rect x="440" y="116" width="73" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="459.5" y="130.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Off</text>
  <rect x="480" y="117" width="32" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="496.0" y="130.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">On</text>
  <text x="240" y="162" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Server folder</text>
  <rect x="440" y="148" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="450" y="162.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Documents ▾</text>
  <text x="240" y="194" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Place in it</text>
  <rect x="440" y="180" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="450" y="194.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">personal</text>
  <text x="440" y="218" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Each user's folder: /files/personal/&lt;user name&gt;</text>
  <line x1="240" y1="232" x2="960" y2="232" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="250" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">OVERVIEW LINKS</text>
  <rect x="916" y="235" width="44" height="22" rx="5" fill="url(#nfst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="938.0" y="249.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="847" y="235" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="877.5" y="249.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <text x="240" y="270" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">In this order, after the user's own folder: a folder offered or an address.</text>
  <rect x="240" y="284" width="720" height="176" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="306" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Supplier portal</text>
  <rect x="891" y="292" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="918.5" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="292" width="30" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="868.0" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↓</text>
  <rect x="815" y="292" width="30" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="830.0" y="306.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↑</text>
  <text x="254" y="338" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Label</text>
  <rect x="400" y="324" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410" y="338.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Supplier portal</text>
  <rect x="650" y="324" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="660" y="338.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Portail fournisseurs</text>
  <text x="254" y="368" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Description</text>
  <rect x="400" y="354" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410" y="368.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">In English</text>
  <rect x="650" y="354" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="660" y="368.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">In French</text>
  <text x="254" y="398" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Icon</text>
  <rect x="400" y="384" width="160" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="410" y="398.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">globe ▾</text>
  <text x="254" y="428" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Opens</text>
  <rect x="400" y="414" width="143" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="433.0" y="428.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">A folder</text>
  <rect x="467" y="415" width="75" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="504.5" y="428.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">An address</text>
  <rect x="555" y="414" width="250" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="565" y="428.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">https://portal.example.com</text>
  <rect x="240" y="474" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="488.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a link</text>
  <rect x="20" y="106" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="121" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">On or off</text>
  <text x="30" y="134" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a superuser's choice</text>
  <line x1="200" y1="123.0" x2="236" y2="127" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where they lie</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a server folder, a place in it</text>
  <line x1="200" y1="193.0" x2="236" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Label and its French</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">then a description</text>
  <line x1="200" y1="347.0" x2="250" y2="335" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
  <rect x="20" y="430" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A folder or an address</text>
  <text x="30" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">folder: offered, a place in it</text>
  <line x1="200" y1="447.0" x2="250" y2="425" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Each user's folder</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a sub-folder named after him</text>
  <line x1="1000" y1="167.0" x2="682.88" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Order</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the overview shows them so</text>
  <line x1="1000" y1="317.0" x2="883" y2="312" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
  <rect x="1000" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Address</text>
  <text x="1010" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">https:// or mailto:</text>
  <line x1="1000" y1="437.0" x2="805" y2="425" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfst-arrow)"/>
</svg>

### The server \{#server\}

| Setting | Content |
|---|---|
| **Name** · **Where on the server** · **State** | One line per drive mounted for the files (with Docker, a volume of the container): the name picked in **Folders**, its place on the server (`/files`), and *found · writable*, *found · read only* or *not found*. **Add a server folder** adds a line. |
| **Versions store** | Where earlier versions and deleted files are kept. Blank: `.nomafile-store` in the first allowed folder, which Files hides — never listed, zipped, moved nor reachable. A folder another program reads should keep it elsewhere. |
| **Largest e-mail (MB)** | The files attached to one e-mail, together (20 by default). |

With Docker, mount the drive as a volume of the Liberty container (for example `- /srv/files:/files`) and allow `/files` here; the container writes as uid 1000. **Save** / **Discard** below. Saved with nothing offered yet, the page points to the next step, **Offer a folder**.

A folder is offered only inside a server folder listed here, by a path without `..`; a folder whose server folder is taken off this list is refused at its next use — see [Folders kept inside the server folders](./overview.md#safety).

### Personal folders \{#personal\}

A folder of his own for each user, his alone unless he shares it — off until a superuser turns it on:

| Setting | Content |
|---|---|
| **Personal folders** | **Off** or **On**. |
| **Server folder** | One of the server folders above, picked by its name. |
| **Place in it** | The folder that holds them (`personal` by default), made when missing. Below, the page says where each user's folder will be: *Each user's folder:* `/files/personal/<user name>`. |

Each user's folder is a sub-folder named after him, made the first time he opens it; a user whose name could lead elsewhere gets none. Turned **On**, each user finds **My folder** in Files — see [Personal folders and sharing](./files.md#personal). Turned **Off**, the personal folders are hidden, their files kept on the server; turned on again, they come back as they were. In the tree of **Folders**, their folder is tagged *personal folders*.

### Overview links \{#links\}

The links of the [Overview](./home.md), in their order — an administrator's. **+ Add a link** adds one; each link has **↑** / **↓** to move it and **Remove**:

| Field | Content |
|---|---|
| **Label** | In English, and in French beside it. |
| **Description** | Under the label, in English and in French. |
| **Icon** | One of a short list (folder, globe, book, mail…); blank, its kind's. |
| **Opens** | **A folder** — a folder offered, picked by its name, and a place in it (blank: its top) — or **An address** — `https://…` or `mailto:…`. |

A folder link shows in the **Folders** card to who may open that folder, and opens Files on it; an address shows in the **Links** card to everyone who sees the overview. **Save** / **Discard** above the list.

### Destinations \{#destinations\}

A **destination** is where users may send files from the Files page (**Send to…**): an API endpoint of Liberty — its connector, its server — and what each of its parameters takes. The list on the left, **Add a destination**; the destination picked on the right:

| Field | Content |
|---|---|
| **Label** | What people pick in *Send to…*. |
| **Endpoint** | An API endpoint of Liberty (*multipart* said for one that sends a file part). |
| **Answer said** | The field of its answer shown after sending; blank, the endpoint's own. |
| **Its parameters** | Each parameter of the endpoint, with its value. |

A parameter takes **The file** (a file part, always), **The file's name**, **Its content, as text**, **Its content, in base64**, **The folder**, **The user**, **A fixed value**, or **Asked when sending** (with a default, which may be blank). A destination whose endpoint is gone is flagged *endpoint missing*.

A destination is offered to whoever may call its endpoint (the permission `api:<connector>:<endpoint>`), on the files they may read. The file reaches the endpoint as Files reads it on the server, after the user's right on it was checked: the user never gives a path. **Remove** stops offering the destination; the endpoint itself stays as it is. How an API endpoint is defined: [API connectors](../framework/connectors.md).

### Deposit by API \{#api\}

Another system — a customer's, an interface — can put files in a folder with an API token: an account with the role **Files — deposit by API** and **Read & write** on the folder. Each file is written in one step, so a program reading the folder (NomaUBL's input) never reads half a file. The tab shows the call, ready to adapt:

```bash
curl -X POST https://liberty.example.com/api/plugins/upload \
  -H "Authorization: Bearer <API token>" \
  -F callable=nomafile.files:j_upload \
  -F 'params={"space": "<folder id>", "path": "<sub-folder>"}' \
  -F files=@invoice.xml
```

---

## Access \{#access\}

The page is given by the **Files — administrator** role, which sees every folder and the whole activity. The **Files — folder manager** role, given with **Files — user**, opens it on the folders its holder has the **Manage** level on, and on those only: their access and who is told when a file arrives — not the folder's own settings, nor where the folders lie on the server, nor the **Activity** and **Settings** tabs. Where folders lie, the server folders' paths and the versions store are an administrator's; in **Settings**, the overview links are an administrator's, everything else a superuser's.

---

## Tips & best practices \{#tips\}

- **Name the server folders as people know them** (*Documents*, *Exchange*): the name is all an administrator sees in the tree.
- **Set access on the offered folder, refine below**: a sub-folder's access replaces the one from above only for the role or user set there.
- **Give No access rather than leaving a gap**: it says, in the list, that the place is closed on purpose.
- **Point a destination's answer at a readable field** (a message, a reference): it is what users see after *Send to…*.

---

## See also

- [Files](./overview.md)
- [The Files page](./files.md)
