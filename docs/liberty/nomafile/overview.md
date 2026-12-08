---
title: Files
description: "Files (NomaFile) offers folders of the server — a drive or a share mounted for the files — to the people who use them, inside Liberty: an overview of links, a personal folder for each user, drag and drop, preview, download, e-mail, signal, share, send to another system through an API endpoint, comments, versions, activity; folders picked by name and access per role or user, a deposit by API for another system."
keywords: [Files, NomaFile, nomafile, file sharing, server folders, personal folder, Share, overview, drag and drop, preview, versions, comments, access rights, Send to, API endpoint, deposit by API, NomaUBL input, Liberty]
---

# Files

**Files** puts folders of the server — a disk or a share mounted for the files, a Docker volume — in front of the people who use them, inside Liberty. Users open the folders they are given and, when the personal folders are on, a folder of their own; they drop files or whole folders into them, open a PDF, an image or an XML in place, download, e-mail, signal a file to colleagues or send it to another system. Each file keeps its comments, its versions and its activity; a deleted file can be put back.

The files stay on the disk as they are: a program that reads the folder — NomaUBL's input, an interface — sees what users and other systems put there, and never half a file.

Files is a licensed application. Open it from the application switcher, under **Files**. A superuser installs it from **Liberty Next → Overview**: its card, **NomaFile**, under *Available applications* opens its page — what it brings, what it needs — and **Install** adds it, with its database (see [An application's page](../framework/studio.md#app-page)).

---

## At a glance

<svg viewBox="0 0 1200 280" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfov-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfov-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfov-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfov-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="10" y="14" width="1180" height="250" rx="14" fill="url(#nfov-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="30" y="42" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Files — the server's folders, for the people who use them</text>
  <rect x="30" y="70" width="200" height="70" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="130.0" y="102.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1 · A drive on the server</text>
  <text x="130.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">a Docker volume, a share</text>
  <rect x="270" y="70" width="200" height="70" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="370.0" y="102.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 · Settings</text>
  <text x="370.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">each server folder by name</text>
  <rect x="510" y="70" width="200" height="70" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="610.0" y="102.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">3 · Folders</text>
  <text x="610.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">offered, who may do what</text>
  <rect x="750" y="70" width="200" height="70" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="850.0" y="102.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">4 · Files</text>
  <text x="850.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">drop, open, share</text>
  <line x1="230" y1="105.0" x2="270" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <line x1="470" y1="105.0" x2="510" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <line x1="710" y1="105.0" x2="750" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <rect x="990" y="70" width="180" height="70" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="1080.0" y="102.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Destinations</text>
  <text x="1080.0" y="117.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Send to… an API endpoint</text>
  <line x1="950" y1="105.0" x2="990" y2="105.0" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nfov-flow)"/>
  <rect x="835" y="196" width="200" height="50" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="935.0" y="218.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Deposit by API</text>
  <text x="935.0" y="233.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">another system, a token</text>
  <line x1="935" y1="196" x2="935" y2="140" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nfov-flow)"/>
  <text x="270" y="160" fill="#c084fc" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Superuser · Settings tab</text>
  <text x="510" y="160" fill="#fb923c" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Files — administrator</text>
  <text x="510" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Folders &amp; access</text>
  <text x="30" y="160" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">mounted for the files</text>
  <text x="990" y="160" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">whoever may call the endpoint</text>
  <text x="750" y="160" fill="#4a9eff" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Files — user</text>
  <text x="750" y="174" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">each folder's rights</text>
</svg>

---

## The three pages \{#pages\}

| Page | For | What it does |
|---|---|---|
| **[Overview](./home.md)** | Every user of Files | The first entry of the menu: the web addresses to know, then the user's folders — **Files**, his own folder, the folders an administrator points to. |
| **[Files](./files.md)** | Every user of Files | The folders the user may open, as cards — his own folder first —, then a folder's tree and content: upload, preview, download, e-mail, signal, send, move, rename, delete; comments, versions, activity; *Notify me*; **Share** on a folder he manages. |
| **[Folders & access](./folders-and-access.md)** | Administrators | The server's folders as a tree, each one offered or not; who may do what in an offered folder and its sub-folders; who is told when a file arrives; everyone's activity; the settings: the overview's links (an administrator's), then a superuser's — the server folders by name, where versions are kept, the largest e-mail, the personal folders, the destinations of *Send to…*, the deposit by API. |

---

## Setting Files up \{#setup\}

1. **Mount the drive** for the files. With Docker, add it as a volume of the Liberty container — for example `- /srv/files:/files`; the container writes as uid 1000.
2. **Allow the server folder** — **Folders & access → Settings → The server**: one line per drive, a **Name** and **Where on the server** (`/files`). Its state says *found · writable*, *found · read only* or *not found*.
3. **Offer a folder** — **Folders & access → Folders**: pick the server folder, or a folder under it, by its name, then **Offer this folder**.
4. **Give access** to the roles or users who should see it, and say who is told when a file arrives.
5. Optionally, **turn the personal folders on** — **Folders & access → Settings → Personal folders** — and **set the overview's links** — **Overview links**, in the same tab.

Users then find the folder among their cards in **Files**. Until a folder is offered, the Files page says so, and offers **Offer a folder** to an administrator.

---

## Rights \{#rights\}

Inside an offered folder, a role or a user is given one level, at any place:

| Level | What it allows |
|---|---|
| **Read** | Browse, open, download, comment, signal, e-mail, send to a destination, *Notify me*. |
| **Read & write** | Also upload, make a folder, rename, move, delete, restore a version. |
| **Manage** | Also who may do what in that folder and who is told of new files — from **Folders & access**, with the **Files — folder manager** role. |
| **No access** | Takes the access away at that place and below. |

The nearest setting above a place applies; rights add up across a user's roles. A user given access only to a sub-folder passes through the folders above it to reach it, without seeing their content. Every right is checked on the server, and a path never leaves its folder.

In **his personal folder** a user holds **Manage**: he does everything there and decides, with **Share**, who else may use it — see [Personal folders](./files.md#personal).

### Folders kept inside the server folders \{#safety\}

Every folder of Files lies inside a server folder allowed in the settings, and this is checked **each time a folder is used**, not only when it is offered:

- a path holding `..` is refused when a folder is offered;
- a user whose name could lead elsewhere — blank, `..`, a separator, a control character, an account named so by a directory or a single sign-on — gets no folder of his own;
- a folder offered earlier that no longer lies inside an allowed server folder — the settings changed since — is refused with its reason: *the folder of … is outside the server folders allowed (Settings)*. An administrator moves it back inside, or allows its server folder again.

---

## Its database \{#database\}

What Files records — the folders offered, the rights, the versions' index, the comments, the activity — is kept in its own database, like the other applications: the `nomafile` pool, on the framework's PostgreSQL server, created with the applications' databases; its tables are made at first use. Another database is set in **Liberty → Pools**. The earlier versions and the deleted files are kept on disk, in the versions store (see [Settings](./folders-and-access.md#settings)).

---

## Access \{#access\}

| Predefined role | What it gives |
|---|---|
| **Files — user** | The **Overview** and **Files** pages: the folders the user is given access to — each folder's rights decide what he may do there —, his personal folder and **Share** on the folders he manages, and *Send to…* where he may call the destination's endpoint. |
| **Files — administrator** | Every page: every folder, offering folders, access, notices, the whole activity, the overview's links. He keeps his access to every personal folder. |
| **Files — folder manager** | Given with **Files — user** to the people an administrator makes managers of a folder, with the **Manage** level on it: **Folders & access** shows them those folders only, where they set who has access and who is told when a file arrives. Offering a folder, its settings, the activity and the settings stay the administrators'. |
| **Files — deposit by API** | For another system: an API token to put files in the folders it is given **Read & write** on, and list them. See [Deposit by API](./folders-and-access.md#api). |

In the **Settings** tab of Folders & access, the overview's links are an administrator's; everything else is a superuser's.

A role built by hand opens a page through its menu entry: in **Read**, the **Files** page lists the folders and the files, their comments, versions and activity, but **opens no file** — a preview, a download, an earlier version each write an entry of the activity log; in **Read and change**, it does everything the folder's rights allow. The predefined roles hold every function of the page.

---

## Tips & best practices \{#tips\}

- **Offer the narrowest folder** that serves a team, and give access to roles rather than to users: people come and go, roles stay.
- **Keep the versions store out of a folder another program reads** (NomaUBL's input, an interface's drop folder): set it elsewhere in the settings.
- **Turn the personal folders on** for personal drops: each user gets his own, nobody else sees it until he shares it.
- **Ask users to click Notify me** on the folders they wait on, instead of checking them.

---

## See also

- [Overview](./home.md)
- [Files](./files.md)
- [Folders & access](./folders-and-access.md)
