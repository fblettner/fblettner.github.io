---
title: E-directory
description: "Look up a French company in the INSEE registry by name, SIREN or SIRET, read the electronic addresses the PPF directory holds for it, enabled or not, and its Peppol participants with the platform that operates them."
keywords: [NomaUBL, e-directory, INSEE, SIREN, SIRET, PPF, recherche-entreprises, directory check, reachable, electronic address, JD Edwards, SAP, NetSuite, custom ERP]
---

# E-directory

The **E-directory** screen is the search tool for finding a French company in the **INSEE registry** (`recherche-entreprises.api.gouv.fr`), reading the **electronic addresses the PPF directory** holds for each SIREN and whether they are enabled for electronic invoice delivery, and its **Peppol** participants. Access: **Daily → E-directory**. Opened from an invoice's buyer, the page searches at once. It only reads: nothing is changed from it.

Use this page when:

- you need to look up a customer's exact SIREN / SIRET before issuing an invoice;
- you want to confirm a buyer is registered on the Plateforme Publique de Facturation (PPF) and ready to receive an electronic invoice;
- you are debugging an addressing rejection (e.g. `REJ_ADR`) and need to verify the directory state for a specific identifier.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP.

The two underlying lookups are independent and have different roles:

- **INSEE search** — verifies that the company exists and pulls its name, address, administrative state. Free public API, no credentials needed.
- **PPF directory check** — verifies that the SIREN / SIRET is registered as a recipient on the Plateforme Publique de Facturation. Uses the credentials configured in *Configuration → System → e-directory*.

See the [Configuration → System → e-directory](../configuration/system/edirectory.md) page for the broader context — credentials, search roles and the PPF / INSEE distinction.

---

## At a glance

<svg viewBox="0 0 1200 508" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="edl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="edl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="edl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="458" rx="14" fill="url(#edl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-directory</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">French companies at INSEE, their electronic addresses in the PPF directory and on Peppol.</text>
  <rect x="240" y="82" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="868" y="82" width="92" height="26" rx="5" fill="url(#edl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="914.0" y="98.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Search</text>
  <text x="240" y="126" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">12 companies found · the first 10 shown</text>
  <rect x="240" y="136" width="720" height="284" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="156" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">›</text>
  <text x="266" y="156" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="340" y="156" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="380" y="156" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">12 RUE DE LA PAIX 75002 PARIS</text>
  <rect x="868" y="146" width="80" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="908.0" y="157.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 of 3 enabled</text>
  <rect x="818" y="146" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="840.0" y="157.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <line x1="240" y1="166" x2="960" y2="166" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="186" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ELECTRONIC ADDRESSES · PPF DIRECTORY</text>
  <rect x="270" y="194" width="678" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ELECTRONIC ADDRESS</text>
  <text x="430" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHEME</text>
  <text x="490" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIRET</text>
  <text x="610" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUFFIX</text>
  <text x="680" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROUTING</text>
  <text x="750" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUS</text>
  <rect x="270" y="220" width="678" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="430" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225</text>
  <text x="490" y="234.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="610" y="234.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="680" y="234.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="750" y="223.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="775.5" y="234.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">enabled</text>
  <rect x="270" y="246" width="678" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="260.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">12345678900012</text>
  <text x="430" y="260.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225</text>
  <text x="490" y="260.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">12345678900012</text>
  <text x="610" y="260.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="680" y="260.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="750" y="249.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="775.5" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">enabled</text>
  <rect x="270" y="272" width="678" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="286.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">123456789_FGX</text>
  <text x="430" y="286.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225</text>
  <text x="490" y="286.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="610" y="286.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">FGX</text>
  <text x="680" y="286.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="750" y="275.0" width="79" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="789.5" y="286.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">not reachable</text>
  <text x="270" y="310" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">›  ESTABLISHMENTS · INSEE</text>
  <text x="470" y="310" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">2 · 2 active</text>
  <text x="270" y="332" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PEPPOL</text>
  <rect x="270" y="340" width="678" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTICIPANT</text>
  <text x="450" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <text x="590" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLATFORM (ACCESS POINT)</text>
  <text x="760" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REGISTERED</text>
  <rect x="270" y="366" width="678" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225:123456789</text>
  <text x="450" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="590" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Platform A · PFR000123</text>
  <text x="760" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-03-02</text>
  <rect x="270" y="392" width="678" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="406.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0009:12345678900012</text>
  <text x="450" y="406.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="590" y="406.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">smp.example.com</text>
  <text x="760" y="406.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">no business card</text>
  <rect x="240" y="428" width="720" height="30" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="447" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">›</text>
  <text x="266" y="447" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">987654321</text>
  <text x="340" y="447" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME SERVICES</text>
  <rect x="841" y="435" width="107" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="894.5" y="446.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not in the directory</text>
  <rect x="791" y="435" width="44" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="813.0" y="446.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Closed</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One search field</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name, SIREN or SIRET</text>
  <line x1="200" y1="97.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A company per SIREN</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens it</text>
  <line x1="200" y1="157.0" x2="252" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">PPF directory</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">every address, enabled or not</text>
  <line x1="200" y1="237.0" x2="270" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="312" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="327" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Establishments</text>
  <text x="30" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">INSEE, filter by SIRET</text>
  <line x1="200" y1="329.0" x2="270" y2="306" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Opened from an invoice</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">searches at once</text>
  <line x1="1000" y1="97.0" x2="960" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">State and directory</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">INSEE state · addresses enabled</text>
  <line x1="1000" y1="157.0" x2="948" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="332" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="347" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Peppol participants</text>
  <text x="1010" y="360" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">asked when a company opens</text>
  <line x1="1000" y1="349.0" x2="948" y2="372" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
</svg>

---

## How a search runs

The lookups happen in sequence: INSEE first to find the companies, then **one PPF directory call per company** to list its registered identifiers. Opening a company card then runs the [Peppol lookup](#peppol-directory) for that company.

---

## Search section

A single field and a button at the top of the page; before a search, a line recalls what to type: *Type a company name, a SIREN (9 digits) or a SIRET (14 digits).*

| Element | Behaviour |
|---|---|
| **Search field** | *Company name, SIREN or SIRET…* — a name, part of a name, a SIREN or a SIRET. Press **Enter** or click **Search** to submit. |
| **Search** button | Triggers the INSEE lookup. Disabled while a search is in progress and when the field is empty. |

The query is sent to `recherche-entreprises.api.gouv.fr` server-side; the API returns matching companies with their full establishment data.

---

## Results

Results are grouped **by company**: one collapsed card per **SIREN**, showing the SIREN, the legal name, the head-office address, the INSEE state (*Active* or *Closed*) and an **electronic-address summary** — *n electronic address(es)* when all are enabled, *e of n enabled* otherwise, *Not in the directory* when the PPF holds none, *Directory unreadable* or *Directory not set up in NomaUBL* when it could not be asked. A single company found, or the one whose SIREN was searched, opens at once. An open card shows three groups: the electronic addresses, the establishments and Peppol.

### Establishments (INSEE)

*Establishments · INSEE*, folded, gives their count and how many are active; unfolded, each **SIRET** with its address and state, and a field to *Filter by SIRET or address…*. Searching by SIREN or SIRET lists **all** establishments of the company (a second INSEE lookup by company name fills what the numeric search omits).

### Electronic addresses

*Electronic addresses · PPF directory* lists every identifier registered for the SIREN on the PPF, **whatever its form** — a SIREN, a SIREN + SIRET, a routing code or a suffix, such as `123456789_FGX` — with its *Electronic address*, *Scheme*, *SIRET*, *Suffix*, *Routing* and *Status* (*enabled* or *not reachable*).

The listing goes through the connector's `directory-check-siren` endpoint, which returns the full lines with per-endpoint response mappings (ATGP, Yooz and Esker shapes are supported — including numeric reachability flags such as Esker’s `HasAssignedPlatform` 1/0 alongside true/false). When that endpoint isn't configured, the page **says so** rather than guessing — set it under [Configuration → System → e-directory](../configuration/system/edirectory.md). The directory check made during processing uses its own endpoint.

### Peppol directory \{#peppol-directory\}

Opening a company card also queries the **public Peppol network** — no account needed; the group says *Asking Peppol…* meanwhile. The *Peppol* group lists each registered **participant** of the company, with its name, its **registration date** and the **service provider that operates it** — the PA with its Peppol seat id, resolved through the official **SML/SMP** discovery. The access-point and SMP URLs sit in the provider's tooltip. A company with none says *Not registered on Peppol.*

Participants are found in two ways:

- **Business cards** of the [Peppol Directory](https://directory.peppol.eu) matching the SIREN.
- **Direct SML probes** of every identifier a French company can hold — publishing a business card is optional, and some providers do not. The probes cover the SIREN under schemes `0225` and `0002`, every address registered in the PPF directory (bare, suffixed, SIRET, routed) under `0225`, and the SIRET of each establishment under `0009`. A participant found this way shows **no business card** in place of its registration date.

| Column | Content |
|---|---|
| **Participant** | The Peppol participant identifier (ICD + value, e.g. `0225:12345678900012`). |
| **Name** | The participant's name, from its business card. |
| **Platform (access point)** | The service provider operating the participant, with its seat id. When the SMP certificate cannot be read, the SMP host followed by *SMP non joignable*, the reason in the tooltip; `non résolu` with the reason when the SML gave no SMP. With *Resolve platform via SMP* = `N`, the SMP host. |
| **Registered** | The participant's Peppol registration date — *no business card* for a participant found through the SML only. |

The lookup runs once for every open company card — including a card left open from a previous search — and is also available as `POST /api/peppol-lookup` for integrations (see the [API reference](/nomaubl/api-reference)). A participant with no reachable provider still lists its registration and name. The server log lists each unresolved participant with its reason. An outage of the Peppol Directory does not hide the participants found through the SML.

The whole page is also available as a single call: `GET /api/e-directory/search?q=…` (or `POST` with `{q, peppol}`) returns the INSEE companies matching a name, SIREN or SIRET with head office and establishments, the PPF directory lines of each company and, with `peppol=true`, its Peppol participants.

---

## Network flows (firewall) \{#network-flows\}

Every E-Directory external call is made **server-side** — from the NomaUBL server, not the user's browser — so the firewall rules apply to the server's outbound traffic. Besides the PA connector, the destinations are:

<svg viewBox="0 0 1000 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edir-fw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
  </defs>
  <rect x="20" y="150" width="200" height="100" rx="12" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="120" y="190" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL server</text>
  <text x="120" y="212" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">outbound traffic only</text>
  <line x1="300" y1="20" x2="300" y2="380" stroke="#f87171" strokeWidth="1.4" strokeDasharray="6 4"/>
  <text x="300" y="396" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">firewall</text>
  <line x1="222" y1="200" x2="372" y2="52" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="30" width="604" height="44" rx="9" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="392" y="48" fill="#4a9eff" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Company search (INSEE)</text>
  <text x="392" y="65" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">recherche-entreprises.api.gouv.fr</text>
  <text x="966" y="57" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">HTTPS 443</text>
  <line x1="222" y1="200" x2="372" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="88" width="604" height="44" rx="9" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="392" y="106" fill="#4a9eff" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Peppol Directory — business cards</text>
  <text x="392" y="123" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">directory.peppol.eu</text>
  <text x="966" y="115" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">HTTPS 443</text>
  <line x1="222" y1="200" x2="372" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="146" width="604" height="44" rx="9" fill="#0d1220" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="392" y="164" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">SML — primary zone (OpenPeppol)</text>
  <text x="392" y="181" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">*.participant.sml.prod.tech.peppol.org</text>
  <text x="966" y="173" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">DNS 53 · NAPTR</text>
  <line x1="222" y1="200" x2="372" y2="226" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="204" width="604" height="44" rx="9" fill="#0d1220" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="392" y="222" fill="#94a3b8" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">SML — fallback zone (former EC SML)</text>
  <text x="392" y="239" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">*.edelivery.tech.ec.europa.eu</text>
  <text x="966" y="231" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">DNS 53 · NAPTR</text>
  <line x1="222" y1="200" x2="372" y2="284" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="262" width="604" height="44" rx="9" fill="#0d1220" stroke="#fb923c" strokeWidth="1.2"/>
  <text x="392" y="280" fill="#fb923c" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Public resolvers — opt-in (Public DNS fallback = Y)</text>
  <text x="392" y="297" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">8.8.8.8 · 1.1.1.1</text>
  <text x="966" y="289" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">DNS 53 · UDP/TCP</text>
  <line x1="222" y1="200" x2="372" y2="342" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="320" width="604" height="44" rx="9" fill="#0d1220" stroke="#a78bfa" strokeWidth="1.2"/>
  <text x="392" y="338" fill="#a78bfa" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">SMP of each participant's platform — Resolve platform via SMP = Y</text>
  <text x="392" y="355" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">dynamic host, e.g. smp.pennylane.com</text>
  <text x="966" y="347" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">HTTPS 443</text>
</svg>

| Purpose | Destination | Port / Protocol |
|---|---|---|
| Company search (INSEE) | `recherche-entreprises.api.gouv.fr` | HTTPS 443 |
| Peppol directory (business cards) | `directory.peppol.eu` | HTTPS 443 |
| Peppol SML resolution — **primary zone** (OpenPeppol) | DNS NAPTR queries on `*.iso6523-actorid-upis.participant.sml.prod.tech.peppol.org` | DNS 53 via the server's resolver |
| Peppol SML resolution — **fallback zone** (former European Commission SML) | DNS NAPTR queries on `*.iso6523-actorid-upis.edelivery.tech.ec.europa.eu` | DNS 53 via the server's resolver |
| Public DNS resolvers — only with *Public DNS fallback* = `Y`, when the server's resolver answers nothing | `8.8.8.8`, `1.1.1.1` | DNS 53 (UDP and TCP) |
| Peppol SMP (provider resolution) — only with *Resolve platform via SMP* = `Y` | dynamic — the SMP host of each participant's platform (e.g. `smp.pennylane.com`) | HTTPS 443 |

What matters for the rules:

- **INSEE and `directory.peppol.eu` are fixed hostnames** — easy to whitelist. The INSEE entry also covers the invoice modal's client search and the [Fix buyer](./invoice-detail.md#fix-buyer) search (same API).
- **Two SML zones.** OpenPeppol runs the Service Metadata Locator, whose participant records live in the `participant.sml.prod.tech.peppol.org` zone. NomaUBL queries it first and keeps the former `edelivery.tech.ec.europa.eu` zone as fallback. A DNS policy that allows only the former zone must add the new one — otherwise most participants are not found.
- **The SML step is DNS only** — no HTTP. If the server already resolves public DNS through the corporate resolver, there is nothing to open. Some corporate resolvers drop or mangle NAPTR queries: let the corporate resolver forward NAPTR queries for both zones, or set **Public DNS fallback** to `Y` in the [e-directory settings](../configuration/system/edirectory.md#peppol-lookup) and allow outbound DNS (port 53, UDP and TCP) to `8.8.8.8` and `1.1.1.1`. The fallback is **off by default**. A *no such name* answer from the server's resolver is final — an unregistered identifier is not retried elsewhere — and a failing public resolver is dropped for the rest of the lookup.
- **The SMP host can't be whitelisted in advance** — it's whatever domain each buyer's platform uses (Pennylane, Esker, Yooz… one per participant), so provider resolution needs a broad *HTTPS 443 outbound* allowance to work generally. If that isn't acceptable, set **Resolve platform via SMP** to `N`: the lookup stops at the SML answer and the *Platform (access point)* column shows the SMP host (`smp.pennylane.com`), which already names the provider — only its official name and seat are missing.
- **Diagnosis.** When `directory.peppol.eu` is unreachable, the participants found by the SML probes are still listed. When nothing is found at all, the Peppol section shows *Peppol Directory unreachable (directory.peppol.eu) — check outbound HTTPS/firewall*.

---

## Result count

Above the results, a line gives the number of companies INSEE returned for the query, and how many are shown when there are more (*12 companies found · the first 10 shown*). A search that finds none says *No company found for “…”.*

---

## Access

The e-invoicing reader, operator and administrator roles open the e-directory. See [Roles](../configuration/security/roles.md).

---

## Tips & best practices

- **Search by name first, then narrow down.** INSEE returns the legal entity (SIREN) and its establishments (SIRET) — picking the right SIRET avoids the common "right SIREN, wrong establishment" mistake when issuing invoices.
- **A disabled line is not always permanent.** A buyer may not yet be registered, or a specific identifier not yet enabled; ask them to register before re-trying. The directory state changes daily as more companies subscribe to the PPF.
- **Match the exact identifier, not just the SIREN.** The electronic-address lines show which form is actually reachable — a plain SIREN, a SIREN + SIRET, or a suffixed code. Address the invoice to an **enabled** line; a company can have several, only some enabled.
- **Cross-check the establishment state.** A ceased establishment cannot receive an invoice even if the company appears in the directory. Check the INSEE state on the establishment before trusting an electronic-address mapping.
- **If the lines don't appear, wire the endpoint.** An empty directory list with a "not configured" note means the connector has no `directory-check-siren` endpoint — set it under *Configuration → System → e-directory*, with the response mappings for your platform (ATGP, Yooz, Esker). The listing reads its array from the endpoint's **Response field** (`records` for Esker, `results`…).
