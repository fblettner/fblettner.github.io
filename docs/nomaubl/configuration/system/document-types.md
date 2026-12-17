---
title: Document Types
description: "Configure the seven NomaUBL document type codes that anchor the French e-invoicing / e-reporting reform: per-type description, default selection, platform send policy, output mode, Schematron, Ghostscript, files kept and invoices sent to the buyer by email."
keywords: [NomaUBL, document types, invoice by email, B2B, B2G, B2C, B2BINT, OUTOFSCOPE, ARCHIVEONLY, e-invoicing, e-reporting, Chorus Pro, réforme facture électronique, JD Edwards, SAP, NetSuite]
---

# Document Types

The **Document types** setting pins down the seven document-type codes used throughout NomaUBL to drive the **French e-invoicing / e-reporting reform**.

## How the page is used

When NomaUBL processes an input spool, it normally applies the **runtime arguments** passed to the job (`Send to PA`, `Mode`, `Keep UBL`, etc.). This page lets you **override those runtime defaults per document type code** that NomaUBL detects inside the spool.

This matters because **a single spool can mix several document types**. A typical example: a spool contains one **B2B** invoice and one **B2C** invoice. Without per-type overrides, both would inherit the same runtime args; with this page you can — for example — force the B2B invoice to be sent to the PA while keeping the B2C invoice local for e-reporting only.

The seven codes themselves are fixed by the regulation; you cannot add or rename them. What you can configure here is the **policy applied to each code** when it appears in a spool.

This page applies to documents from any source system — JD Edwards, SAP, NetSuite, custom ERP — once the source is mapped to UBL.

---

## At a glance

<svg viewBox="0 0 1200 454" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nldt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nldt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nldt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nldt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="408" rx="14" fill="url(#nldt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Settings</text>
  <rect x="240" y="62" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">E-invoicing</text>
  <text x="400.68" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="412.68" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Document types</text>
  <rect x="905" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Remove</text>
  <rect x="853" y="62" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="875.0" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B, B2BINT, B2C, B2G, OUTOFSCOPE: labels, sending, defaults</text>
  <rect x="240" y="118" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <rect x="240" y="152" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="332" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="482" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DEFAULT</text>
  <text x="534" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLATFORM</text>
  <text x="616" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODE</text>
  <text x="678" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KEEP UBL</text>
  <text x="744" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KEEP PDF</text>
  <text x="810" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHEMATRON</text>
  <text x="884" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">B2B</text>
  <text x="332" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">E-invoicing</text>
  <rect x="482" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="493.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="534" y="189.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="552.5" y="200.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sent</text>
  <text x="616" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="678" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="189.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="755.0" y="200.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="810" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="821.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="884" y="189.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="200.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="240" y="214" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">B2G</text>
  <text x="332" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">E-invoicing — public</text>
  <rect x="482" y="219.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="230.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="219.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="230.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not sent</text>
  <text x="616" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="678" y="219.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="230.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="219.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="755.0" y="230.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="810" y="219.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="821.0" y="230.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="884" y="219.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="230.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="240" y="244" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">B2BINT</text>
  <text x="332" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">International B2B</text>
  <rect x="482" y="249.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="260.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="249.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="260.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not sent</text>
  <text x="616" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="678" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="755.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="810" y="249.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="260.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="884" y="249.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="274" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">B2C</text>
  <text x="332" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">B2C sales</text>
  <rect x="482" y="279.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="290.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="279.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="290.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not sent</text>
  <text x="616" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="678" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="755.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="810" y="279.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="290.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="884" y="279.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="290.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="240" y="304" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">OUTOFSCOPE</text>
  <text x="332" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Out of scope</text>
  <rect x="482" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="309.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not sent</text>
  <text x="616" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="678" y="309.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="320.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="755.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="810" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="884" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="240" y="334" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="350.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ARCHIVEONLY</text>
  <text x="332" y="350.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Internal credit note</text>
  <rect x="482" y="339.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="339.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not sent</text>
  <text x="616" y="350.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="678" y="339.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="350.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="339.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="755.0" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="810" y="339.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="884" y="339.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="240" y="364" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">DOCUMENT</text>
  <text x="332" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Not an invoice</text>
  <rect x="482" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="369.0" width="56" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="562.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Not sent</text>
  <text x="616" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Burst</text>
  <rect x="678" y="369.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="380.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="755.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="810" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="884" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <text x="240" y="410" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A row opens its form · What it covers: read only</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Seven codes</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">changed, never added</text>
  <line x1="200" y1="117.0" x2="250" y2="170" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Default</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the type a template starts with</text>
  <line x1="200" y1="267.0" x2="480" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Bulk edit</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">several rows at once</text>
  <line x1="1000" y1="117.0" x2="312" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Platform</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Sent · Not sent · Forced · Review</text>
  <line x1="1000" y1="207.0" x2="565" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Email</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">validated invoice to the buyer</text>
  <line x1="1000" y1="287.0" x2="920" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
</svg>

---

## The seven document type codes

| Code | Regulatory meaning |
|---|---|
| **B2B** | Subject to **e-invoicing**. |
| **B2G** | Subject to **e-invoicing — public sector** (Chorus Pro). |
| **B2BINT** | Subject to **e-reporting** of international B2B sales. |
| **B2C** | Subject to **e-reporting — B2C sales**. |
| **OUTOFSCOPE** | Out of scope of the French e-invoicing reform. |
| **ARCHIVEONLY** | Internal credit note (cancellation REJECTED/REFUSED) — no flux 1, no transmission (regulatory rule **BR-FR-20**). |
| **DOCUMENT** | Non-invoicing document. |

---

## The grid and the form \{#per-row-settings\}

Access: **Setup → Administration → Settings → E-invoicing → Document types**. The grid shows one line per code — no code is added or removed —, **Bulk edit** changes several lines at once, and a line opens its form (*Document type*). Every field but the code acts as an **override of the corresponding runtime argument** for the documents carrying this code.

| Field | Values | Description |
|---|---|---|
| **Document type** | fixed | One of the seven regulatory codes above. Read only. |
| **Description** | text | Label shown in documents and screens. Defaults to the regulatory description above. |
| **What it covers** | read only | The regulatory meaning of the code. |
| **Default** | checkbox | The type a new document template starts with. **Only one type is the default**: ticking it on another type replaces the former default. |
| **Platform** | *Sent* · *Not sent* · *Forced* · *Held for review* | Per-type override of the runtime *send to the Plateforme Agréée* argument: *Sent* = send; *Not sent* = do not send; *Forced* = **send** even when the runtime argument says skip; *Held for review* = the invoice is generated and validated but **held for review** instead of being sent, then released from the *Waiting for review* card of the [IT dashboard](../../application/tech-dashboard.md). Default: *Sent* for B2B, *Not sent* for every other code. A type set to *Not sent* is truly non-transmissible: **Resend** is not offered on its invoices and any manual or bulk send is refused. |
| **Mode** | *(default)* · *UBL* · *Burst* | Per-type override of the runtime *Mode* argument: empty = **no override** (the runtime mode is kept); *UBL* = UBL-only output for this type; *Burst* = bursted output for this type. |
| **Schematron** | checkbox | Runs the EN 16931 / CTC-FR Schematron rules on the invoices of this type. On by default for B2B and B2G; off where the French rules do not apply (B2C, B2BINT, out of scope…). |
| **Ghostscript** | checkbox | Runs **Ghostscript** post-processing on the produced PDF for this type (e.g. compression / linearisation), regardless of the runtime argument. Off by default. |
| **Keep the UBL** | checkbox | Keeps the generated **UBL file** in the output directory after processing. On by default. |
| **Keep the PDF** | checkbox | Keeps the generated **PDF file** in the output directory after processing. Off by default. For a type processed in **UBL mode** (e.g. B2C e-reporting), ticking it also **produces** the readable PDF and its index XML — as bursting mode does — and copies them to the output directory. |
| **Email** | checkbox | Sends each **validated invoice** of this type to its buyer by e-mail with its readable PDF — see [Invoices sent by email](#email). Off by default. |

A change starts from the type as it stands: the fields not changed keep their value.

---

## Invoices sent by email \{#email\}

With **Email** ticked on a type, each validated invoice of that type is sent to its buyer by e-mail, with its readable PDF, independently of the platform send — typically for B2C and B2B international invoices.

- **Recipient**: the buyer's contact e-mail (BT-58), else the buyer's electronic address with the `EM` scheme. An invoice with neither is not sent.
- **Subject and body**: in French and English, with placeholders (number, dates, amount, issuer, customer), set under [E-invoicing › Email](./einvoicing.md#email); a document template can set its own.
- **Status**: an invoice not sent to the platform takes *Envoyée par e-mail* — or *Echec d'envoi par e-mail* — as its final status; an invoice also sent to the platform keeps the platform's status, the e-mail being recorded in its history.
- **Once only**: an invoice already sent by e-mail is never sent again by a new run. **Send by email**, in the invoice window and on E-Documents, sends it again on demand (action `invoice.email`).
- **Test environment**: [Redirect invoice emails to](./global.md#invoice-email-redirect) sends every invoice e-mail to one address.

The e-mails go through the [Email](./global.md#email) settings (SMTP). Nothing is sent until a type is ticked.

---

## Tips & best practices

- **Think of every field except Document type / Description / Default as an override of a runtime argument.** Leave a value empty / unchecked when no override is needed and let the runtime argument win.
- **Set one Default type that matches the dominant flow.** Most setups make `B2B` the default — a new document template then starts as B2B.
- **Use *Forced* sparingly.** It overrides the runtime send argument and can cause invoices to be transmitted in environments where you intended to stay offline.
- **`ARCHIVEONLY` must never reach the PA.** It exists for internally-cancelled credit notes (rule BR-FR-20); leave *Platform* at *Not sent*.
- **`OUTOFSCOPE` is for documents the reform does not apply to.** Keep them in NomaUBL for traceability but do not send them to a PA.
- **Keep the PDF off** unless downstream tooling consumes the bursted PDF — keeping it inflates the bursting directory and slows down housekeeping.
- **Run Ghostscript only when needed.** Ghostscript adds a post-processing step on every document of the type and can be a significant overhead on large spools.
- **Redirect the e-mails before ticking Email on a test environment** — [Redirect invoice emails to](./global.md#invoice-email-redirect).
