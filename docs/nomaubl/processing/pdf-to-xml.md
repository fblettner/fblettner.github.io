---
title: PDF to XML
description: "NomaUBL PDF to XML: convert a text PDF or a JD Edwards tagged PDF in stages (Invoice and key, Identification, Lines, VAT summary, Result), set the document key, the identification, the table and the VAT summary by picking the rows — no regular expression typed —, check each invoice's lines against its total, and save the settings to a document."
keywords: [NomaUBL, PDF to XML, PDF source, text PDF, JD Edwards PDF, manifest, table header rows, VAT summary, invoice key, company lookup, SIRET, SIREN, VAT number, business-term codes, BT codes, result per invoice, mapping, SAP, NetSuite, custom ERP]
---

# PDF to XML

The **PDF to XML** page shows the XML a PDF produces, to start or adjust the mapping of a [PDF-source document](../management/documents.md#pdf-extraction). It converts a **text PDF** from any system — JD Edwards, SAP, NetSuite, a custom ERP or any invoicing tool — or a **JD Edwards tagged PDF**, with or without a document's settings, and saves to the document the settings tried on the page. Nothing is stored by a conversion: the page is a working tool.

The bar picks the PDF, its kind and the document whose settings apply; the work follows in **stages** shown as cards across the top — **Invoice and key**, **Identification**, **Lines**, **VAT summary**, **Result** — each saying what it found. The rows of the PDF sit on the left, coloured by what the settings make of them; the picked stage's settings sit beside them. Every pick is tried on the PDF at once.

Access: **Setup → Documents → PDF to XML**. A document also opens the page on itself from **Set it up from a PDF**, in the *Identification* step of the [Document editor](../management/documents.md#identification-table).

---

## At a glance

<svg viewBox="0 0 1320 626" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lpx-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lpx-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lpx-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lpx-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="592" rx="14" fill="url(#lpx-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">PDF to XML</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">How a PDF becomes the XML its mapping reads: the invoice, the company, the table of lines, the VAT summary.</text>
  <rect x="1035" y="37" width="45" height="20" rx="5" fill="url(#lpx-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1057.5" y="50.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save…</text>
  <rect x="948" y="37" width="79" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="987.5" y="50.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download XML</text>
  <rect x="889" y="38" width="51" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="914.5" y="50.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Unsaved</text>
  <line x1="220" y1="76" x2="1100" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="254.0" cy="103" r="7" fill="none" stroke="#c084fc" strokeWidth="1"/>
  <text x="267.0" y="106" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE AND KEY</text>
  <text x="250.0" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">FA2026-0142 · RI · 00001</text>
  <text x="250.0" y="132" fill="#fb923c" fontSize="7.5" fontFamily="system-ui, sans-serif">One invoice per PDF</text>
  <line x1="399.4" y1="113.0" x2="409.4" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="410.4" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="424.4" cy="103" r="7" fill="none" stroke="#c084fc" strokeWidth="1"/>
  <text x="437.4" y="106" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="420.4" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">7 of 9 fields set</text>
  <line x1="569.8" y1="113.0" x2="579.8" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="580.8" y="88" width="158.4" height="50" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <circle cx="594.8" cy="103" r="7" fill="none" stroke="#fb923c" strokeWidth="1"/>
  <text x="607.8" y="106" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LINES</text>
  <text x="590.8" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">4 line(s) found</text>
  <text x="590.8" y="132" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">5–6 · « Total excl. VAT »</text>
  <line x1="740.1999999999999" y1="113.0" x2="750.1999999999999" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="751.2" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="765.2" cy="103" r="7" fill="none" stroke="#fb923c" strokeWidth="1"/>
  <text x="778.2" y="106" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VAT SUMMARY</text>
  <text x="761.2" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">1 VAT rate(s) found</text>
  <line x1="910.6" y1="113.0" x2="920.6" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="921.6" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="935.6" cy="103" r="7" fill="none" stroke="#4ade80" strokeWidth="1"/>
  <text x="948.6" y="106" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="931.6" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">1 invoice(s) · 4 line(s)</text>
  <text x="931.6" y="132" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Lines agree with the total…</text>
  <rect x="240" y="150" width="840" height="34" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="157" width="83" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="291.5" y="170.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⤒ Another PDF</text>
  <text x="343" y="170.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">invoice-0142.pdf</text>
  <rect x="453" y="156" width="132" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="454" y="157" width="50" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="479.0" y="170.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Text PDF</text>
  <line x1="505" y1="160" x2="505" y2="174" stroke="#334155" strokeWidth="1"/>
  <text x="545.0" y="170.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">JD Edwards PDF</text>
  <rect x="920" y="156" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929" y="170.2" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">invoices</text>
  <text x="1058" y="170.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="912" y="170.5" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Settings from</text>
  <rect x="240" y="196" width="500" height="400" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="215" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ROWS OF THE PDF</text>
  <rect x="622" y="203" width="108" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="623" y="204" width="31" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="638.5" y="217.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rows</text>
  <line x1="655" y1="207" x2="655" y2="221" stroke="#334155" strokeWidth="1"/>
  <text x="678.5" y="217.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">The PDF</text>
  <line x1="702" y1="207" x2="702" y2="221" stroke="#334155" strokeWidth="1"/>
  <text x="716.0" y="217.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML</text>
  <text x="614" y="217" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">picking: Rows to ignore</text>
  <line x1="240" y1="228" x2="740" y2="228" stroke="#1f2937" strokeWidth="1"/>
  <text x="350" y="248.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">1</text>
  <text x="362" y="248.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">ACME Industries</text>
  <text x="680" y="248.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">INVOICE</text>
  <text x="350" y="265.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">2</text>
  <text x="362" y="265.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">12 rue des Lilas, 75011 Paris</text>
  <text x="350" y="283.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">3</text>
  <text x="362" y="283.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Invoice No: FA2026-0142</text>
  <text x="600" y="283.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Date: 15/11/2026</text>
  <text x="350" y="300.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">4</text>
  <text x="362" y="300.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Customer: Beta SARL</text>
  <text x="600" y="300.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Customer No: 4102</text>
  <rect x="356" y="306.0" width="372" height="17.5" fill="rgba(74,158,255,0.13)"/>
  <rect x="356" y="306.0" width="3" height="17.5" fill="#4a9eff"/>
  <text x="332" y="318.0" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">HEADER</text>
  <text x="350" y="318.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <text x="362" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Item</text>
  <text x="432" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Description</text>
  <text x="562" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Qty</text>
  <text x="600" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Unit price</text>
  <text x="680" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Amount</text>
  <rect x="356" y="323.5" width="372" height="17.5" fill="rgba(74,158,255,0.13)"/>
  <rect x="356" y="323.5" width="3" height="17.5" fill="#4a9eff"/>
  <text x="350" y="335.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">6</text>
  <text x="362" y="335.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">(EUR, excl. VAT)</text>
  <rect x="356" y="341.0" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="341.0" width="3" height="17.5" fill="#4ade80"/>
  <text x="332" y="353.0" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">LINE · 2</text>
  <text x="350" y="353.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">7</text>
  <text x="362" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">A-100</text>
  <text x="432" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Steel bracket</text>
  <text x="562" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">10</text>
  <text x="600" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">12.50</text>
  <text x="680" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">125.00</text>
  <rect x="356" y="358.5" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="358.5" width="3" height="17.5" fill="#4ade80"/>
  <text x="350" y="370.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">8</text>
  <text x="362" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">A-220</text>
  <text x="432" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Hinge set</text>
  <text x="562" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">4</text>
  <text x="600" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">30.00</text>
  <text x="680" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">120.00</text>
  <rect x="356" y="376.0" width="3" height="17.5" fill="#64748b"/>
  <text x="332" y="388.0" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">IGNORED</text>
  <text x="350" y="388.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">9</text>
  <text x="362" y="388.3" fill="#64748b" fontSize="9" fontFamily="ui-monospace, monospace">Subtotal parts</text>
  <line x1="362" y1="385.0" x2="440.12" y2="385.0" stroke="#64748b" strokeWidth="1"/>
  <text x="680" y="388.3" fill="#64748b" fontSize="9" fontFamily="ui-monospace, monospace">245.00</text>
  <line x1="680" y1="385.0" x2="713.48" y2="385.0" stroke="#64748b" strokeWidth="1"/>
  <rect x="356" y="393.5" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="393.5" width="3" height="17.5" fill="#4ade80"/>
  <text x="332" y="405.5" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">LINE · 2</text>
  <text x="350" y="405.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">10</text>
  <text x="362" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">S-010</text>
  <text x="432" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Installation</text>
  <text x="562" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">1</text>
  <text x="600" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">180.00</text>
  <text x="680" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">180.00</text>
  <rect x="356" y="411.0" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="411.0" width="3" height="17.5" fill="#4ade80"/>
  <text x="350" y="423.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">11</text>
  <text x="362" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">S-020</text>
  <text x="432" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Travel</text>
  <text x="562" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">1</text>
  <text x="600" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">45.00</text>
  <text x="680" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">45.00</text>
  <rect x="356" y="428.5" width="3" height="17.5" fill="#fb923c"/>
  <rect x="356" y="428.5" width="372" height="2" fill="#fb923c"/>
  <text x="332" y="440.5" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">END</text>
  <text x="350" y="440.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">12</text>
  <text x="362" y="440.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Total excl. VAT</text>
  <text x="680" y="440.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">470.00</text>
  <rect x="356" y="446.0" width="372" height="17.5" fill="rgba(168,85,247,0.12)"/>
  <rect x="356" y="446.0" width="3" height="17.5" fill="#c084fc"/>
  <text x="332" y="458.0" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">VAT HEADER</text>
  <text x="350" y="458.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">13</text>
  <text x="362" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">VAT rate</text>
  <text x="432" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Base</text>
  <text x="562" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">VAT</text>
  <rect x="356" y="463.5" width="372" height="17.5" fill="rgba(168,85,247,0.12)"/>
  <rect x="356" y="463.5" width="3" height="17.5" fill="#c084fc"/>
  <text x="332" y="475.5" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">VAT RATE</text>
  <text x="350" y="475.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">14</text>
  <text x="362" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">20.00</text>
  <text x="432" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">470.00</text>
  <text x="562" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">94.00</text>
  <rect x="356" y="481.0" width="3" height="17.5" fill="#c084fc"/>
  <rect x="356" y="481.0" width="372" height="2" fill="#c084fc"/>
  <text x="332" y="493.0" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">VAT END</text>
  <text x="350" y="493.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">15</text>
  <text x="362" y="493.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Total incl. VAT</text>
  <text x="680" y="493.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">564.00</text>
  <text x="350" y="510.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">16</text>
  <text x="362" y="510.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Payment by transfer</text>
  <rect x="356" y="376.0" width="372" height="17.5" rx="0" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 2"/>
  <rect x="660" y="377.5" width="60" height="14.5" rx="4" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="690.0" y="388.0" fill="#e2e8f0" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Keep row 9</text>
  <rect x="752" y="196" width="328" height="400" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="764" y="215" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LINES</text>
  <line x1="752" y1="228" x2="1080" y2="228" stroke="#1f2937" strokeWidth="1"/>
  <text x="764" y="244" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">The table of the invoice lines: pick each setting,</text>
  <text x="764" y="255" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">the rows show what it gives.</text>
  <rect x="762" y="268" width="308" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="776" cy="282" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="285" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="285.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Table header</text>
  <rect x="1014" y="274" width="48" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="286.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Change</text>
  <text x="772" y="300" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">rows 5–6 · starts at « Item »</text>
  <rect x="762" y="315" width="308" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="776" cy="329" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="332" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="332.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">End of the lines</text>
  <rect x="1014" y="321" width="48" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="333.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Change</text>
  <text x="772" y="347" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">row 12 « Total excl. VAT »</text>
  <rect x="762" y="362" width="308" height="58" rx="8" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="776" cy="376" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="379" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="379.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Rows to ignore</text>
  <text x="869.56" y="379.5" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">optional</text>
  <rect x="1023" y="368" width="39" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1042.5" y="380.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Done</text>
  <text x="772" y="395" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">Click the rows inside the table that are not lines</text>
  <text x="772" y="406" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">(a subtotal, a section title); click again to keep one.</text>
  <rect x="762" y="429" width="308" height="50" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="772" y="444" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 line(s) found</text>
  <text x="847.4" y="444" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· 1 row(s) ignored</text>
  <text x="772" y="457" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Sum of the lines 470.00 = Total_excl_VAT 470.00 ✓</text>
  <text x="772" y="470" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tried at once on this PDF — not saved yet.</text>
  <text x="762" y="497" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT THE SETTINGS SAY</text>
  <text x="762.0" y="513" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLE START</text>
  <rect x="762.0" y="518" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770.0" y="531.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Item</text>
  <text x="921.0" y="513" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HEADER ROWS</text>
  <rect x="921.0" y="518" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="531.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">2</text>
  <text x="762.0" y="551" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLE END</text>
  <rect x="762.0" y="556" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770.0" y="569.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Total excl\. VAT</text>
  <text x="921.0" y="551" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROWS IGNORED</text>
  <rect x="921.0" y="556" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="569.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Subtotal parts</text>
  <rect x="16" y="92" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Set up in stages</text>
  <text x="26" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each stage says what it found</text>
  <line x1="206" y1="108.0" x2="244.0" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="16" y="300.0" width="190" height="56" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="315.0" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Every row coloured</text>
  <text x="26" y="328.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Header · Line · Ignored · End,</text>
  <text x="26" y="340.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">VAT summary — as the settings</text>
  <text x="26" y="352.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">read the PDF</text>
  <line x1="206" y1="328.0" x2="270" y2="315.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="16" y="432.5" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="447.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Picked on the rows</text>
  <text x="26" y="460.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a drag over the header rows,</text>
  <text x="26" y="472.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click on the row after the lines</text>
  <line x1="206" y1="454.5" x2="402" y2="388.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="1114" y="92" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Result: lines vs total</text>
  <text x="1124" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each invoice’s lines checked</text>
  <text x="1124" y="132" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">against its total</text>
  <line x1="1114" y1="114.0" x2="1074.0" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="1114" y="311" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="326" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One setting at a time</text>
  <text x="1124" y="339" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Table header, End of the lines,</text>
  <text x="1124" y="351" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Rows to ignore — each tried at once</text>
  <line x1="1114" y1="333.0" x2="1070" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
  <rect x="1114" y="509" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="524" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No regular expression typed</text>
  <text x="1124" y="537" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">written from the rows picked</text>
  <line x1="1114" y1="525.0" x2="1070" y2="529" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpx-arrow)"/>
</svg>

---

## The bar and the stages \{#steps\}

| Control | Description |
|---|---|
| **Choose a PDF** / **Another PDF** | Picks the PDF on the computer and converts it at once; its name is shown beside the button. |
| **Text PDF** / **JD Edwards PDF** | The kind of PDF — see [Source](#source). |
| **Settings from** | **Default settings**, or the document whose settings are loaded and tried. |
| *Unsaved* | Shown as soon as a setting is changed on the page: it is tried at once but not saved yet. |
| **Download XML** | Saves the XML the PDF gives. |
| **Save…** | Keeps the settings in a document — see [Save to a document](#save). |

Each stage names itself and says what it found:

| Stage | The card says |
|---|---|
| **Invoice and key** | The document key read (number · type · company), *Number n · Type t* when the number splits, *n invoice(s)* when the PDF is cut into invoices, else *One invoice per PDF*. |
| **Identification** | *n of m fields set*. |
| **Lines** | *n line(s) found*, with the header rows and where the table starts. Text PDF only. |
| **VAT summary** | *n VAT rate(s) found*, or *Not set*. Text PDF only. |
| **Result** | *n invoice(s) · n line(s)*, *Lines agree with the total…* or *n invoice(s) to check*. |

The left pane shows the PDF as **Rows** (each row numbered, with what the settings make of it), **The PDF** (the page as printed, to compare) or **XML**; a JD Edwards PDF as **Elements**, **The PDF** or **XML**. While a setting is picked, the pane says so (*picking: Rows to ignore*) and the rows answer for it alone.

---

## Source \{#source\}

| Control | Description |
|---|---|
| **Kind of PDF** | **Text PDF** (a PDF whose text can be selected, from any generator) or **JD Edwards PDF** (a BI Publisher / JD Edwards print carrying its section and field tags). |
| **Settings from** | **Default settings**, or a document whose settings are loaded and tried. Picking a document also sets the kind: *Text PDF* for a PDF source, *JD Edwards PDF* otherwise, with the manifest of the [watched folder](../management/watched-folders.md) that uses the document. |

A scanned PDF (images without text) is refused with *no text found … (scanned or empty PDF?)*.

### JD Edwards PDF \{#jde-pdf\}

With **JD Edwards PDF**, the bar adds two controls, and the **Lines** and **VAT summary** stages are hidden — the sections and fields come from the tags:

| Control | Description |
|---|---|
| **Manifest** | Server path of the manifest that names the tags; empty = data dictionary names. **Browse** opens NomaUBL's server folders. |
| **Starter manifest** | Downloads a manifest built from the PDF, to complete. |

A PDF without JD Edwards tags shows *No JD Edwards tags in this PDF: it needs PDF compression turned off in the JDE INI.*

A JD Edwards PDF can also be processed directly from [Process](./document.md) on an XML-source document: it is converted with the document's invoice key and the manifest of its watched folder.

---

## Invoice and key \{#invoice\}

The first stage sets the **document key** — the invoice number (DOC), its type (DCT), its company (KCO) — then how the PDF is read.

### Text PDF

| Control | Description |
|---|---|
| **Invoice number** | Read from the PDF (an element of its XML), or *None*. A number such as `36834.FU` (number then letters) or `FU-36834` is split into **Number** and **Type**, both read from the label printed before the value. |
| **Document type** | *PDF* (an element), *From the number* (the letters of the number read), *Fixed* (e.g. `RI`) or *None*. When the number read holds no type, the page says so. |
| **Company** | *PDF*, *Fixed* or *None* — or searched, see [Company](#company). |
| **Several invoices** | For a PDF holding several invoices: the number that starts each one — **⌖** picks it on the rows, or **Split on this number** builds the rule from the label of the invoice number; the card then shows *n invoice(s)*. *One invoice per PDF* when empty. |
| **Only PDFs containing** | A text the PDFs of this document hold — a file without it is refused; **⌖** picks it on the rows. |
| **Pages read** | Only the pages holding this text are read (a print holding a statement and the invoice keeps the invoice pages); the page says how many of the PDF's pages hold it. |

### JD Edwards PDF

| Control | Description |
|---|---|
| **Invoice key** | For a report that does not follow the standard invoice layout: the `section:field` holding the invoice number, shown with the number of distinct values. Gives one `<Invoice>` per value (burst key `Invoice`). *None (standard sections)* keeps the standard layout; a report that prints totals or lines before its first header converts as well, those blocks staying at the root of the XML. |
| **Burst key**, **Document ID**, **Document type** | Picked among the elements of the XML. The card shows *n invoice(s)*. |

### Company \{#company\}

| Control | Description |
|---|---|
| **Find company by** | *Not searched*, *VAT number*, *SIRET* or *SIREN*. |
| **Identifier in the invoice** | Shown when the company is searched: the element holding the identifier. The page shows the company found among the [supplier companies](../ubl-tools/ubl-defaults/suppliers-companies.md) (`→ 00001`), or why none matches. |
| **Company** | When the company is not searched: a fixed company code, or an element of the XML. |

---

## Identification \{#identification\}

The **Identification** stage sets the rest of F564230 for each document — activity, type, customer number, amount, document and due dates, routing code, office, processing type: each field read from the PDF (an element of its XML) or a fixed value, with what it reads on this PDF beside it (*= value*, or *reads nothing on this PDF*).

**⌖** (*Pick its value on the rows*) beside a field picks its value on the PDF: click the value on its row, then say what it should read — *the date*, *the amount*, *its digits*, *its letters*, *the value*, *to the end of the row*, *this text*, *the text of its cell* — and **Read it so**. The pick is kept as a rule of the document (a PDF extraction field), its regular expression built from the row's label, and listed under **Rules read from the PDF**, where each can be changed (**Change its rule**) or removed. The rules that set the activity or the type by condition stay in the [Document editor](../management/documents.md#rules) (*+ n rule(s) by condition, in the Document editor*). The stage ends with the **Date format** of the dates read.

---

## Lines \{#lines\}

The table of the invoice lines of a text PDF is set **one setting at a time**: a card is picked, and the rows of the PDF answer for it alone.

| Card | How it is set |
|---|---|
| **Table header** | *Drag over the header rows of the table — or click it when it has one row.* |
| **End of the lines** | *Click the first row after the last line.* |
| **Rows to ignore** *(optional)* | *Click the rows inside the table that are not lines (a subtotal, a section title); click again to keep one.* |

Every row then shows what the settings make of it, in its colour — *Header*, *Line*, *Ignored*, *End* —, and the stage says *n line(s) found · n row(s) ignored* and checks the sum of the lines against the total (*Sum of the lines … = … ✓*). Each pick is *tried at once on this PDF — not saved yet*; **Change** picks a card again. No regular expression is typed: the page writes the shortest rule that finds the row, numbers turned into `\d+`. The rules written from the clicks stay readable and editable under **What the settings say** — **Table start**, **Header rows**, **Table end**, **Rows ignored**.

A table printed in several sections, each closed by a subtotal, needs **Rows ignored**: the rows inside the table that are not invoice lines (e.g. `^Sous total`). The table is then read to its end: set **End of the lines** on the row after the last section. The values printed on an ignored row stay available as fields of the document. When the header spans several rows (**Header rows** of 2 or more), each line also carries the title of its section, in `<Section>`.

---

## VAT summary \{#vat-summary\}

The card **Its header, its columns and its rates** sets the VAT summary in three clicks: *Click the header row of the VAT summary*, *Click its last column* (one button per header cell — useful when another block is printed beside the summary), *Click the first row after the rates*. The rows show *VAT header*, *VAT rate* and *VAT end*; the rates become `<Recap_TVA>/<Ligne_TVA>`, and the card shows *n VAT rate(s) found*. Under *What the settings say*: **VAT table start**, **Columns**, **VAT table end**.

---

## Result \{#result\}

The **Result** stage sums up what the document will process: *n invoice(s) · n line(s)* and the VAT rates found; **Download XML**, in the header, saves the XML.

For a text PDF, a table lists **each invoice** of the PDF:

<svg viewBox="0 0 1200 262" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="p2xr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="p2xr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="p2xr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="p2xr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="222" rx="14" fill="url(#p2xr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Result</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">The XML the document will process.</text>
  <text x="240" y="92" fill="#4ade80" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 invoice(s) · 5 line(s)</text>
  <text x="240" y="114" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">2 invoice(s) to check</text>
  <text x="240" y="136" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">Montant_HT of the lines against Total_HT</text>
  <rect x="470" y="80" width="470" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="576" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAGES</text>
  <text x="628" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LINES</text>
  <text x="680" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VAT RATES</text>
  <text x="764" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUM OF LINES</text>
  <text x="876" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TOTAL</text>
  <rect x="470" y="112" width="470" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="128.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">36834.FU</text>
  <text x="576" y="128.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="628" y="128.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">3</text>
  <text x="680" y="128.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="764" y="128.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1200</text>
  <text x="876" y="128.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1200</text>
  <rect x="470" y="142" width="470" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="158.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">36835.FU</text>
  <text x="576" y="158.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2-3</text>
  <text x="628" y="158.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="680" y="158.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="764" y="158.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="876" y="158.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="470" y="172" width="470" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="188.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">36836.FU</text>
  <text x="576" y="188.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="628" y="188.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="680" y="188.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="764" y="188.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="876" y="188.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">300</text>
  <text x="764" y="158.5" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">550</text>
  <text x="876" y="158.5" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">600</text>
  <text x="628" y="188.5" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="470" y="220" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A click on a row shows that invoice in the XML.</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Invoices to check</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">no lines, or not adding up</text>
  <line x1="200" y1="113.0" x2="240" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lines against total</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">column and total found alone</text>
  <line x1="200" y1="177.0" x2="240" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lines don't add up</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sum and total in red</text>
  <line x1="1000" y1="137.0" x2="800" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">No lines read</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">check the table anchors</text>
  <line x1="1000" y1="207.0" x2="642" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
</svg>

| Column | Description |
|---|---|
| **Invoice** | The first value of the invoice — usually its number. |
| **Pages** | The pages of the PDF the invoice covers (`2-3`); for a PDF holding one invoice, its number of pages. |
| **Lines** | The number of lines read; in red when none. |
| **VAT rates** | The number of rates read in its VAT summary. |
| **Sum of lines** | The sum of one amount column of the lines. |
| **Total** | The total of the invoice it is compared with. |

The column of the lines and the total are not settings: the page takes the pair that agrees on the most invoices — a column named like the total wins a tie — and names it above the table (*Montant_HT of the lines against Total_HT*). An invoice with no lines, or whose lines do not add up to its total, has its figures in red and is counted in *N invoice(s) to check*; *Lines agree with the total on every invoice* confirms the opposite. When no total matches the sum of the lines on any invoice, the page says so and only the invoices without lines are flagged.

A click on a row shows that invoice in the XML.

---

## Save to a document \{#save\}

**Save…** asks where to keep the settings (*Keep these settings*): **In an existing document** — the document picked in *Settings from* by default; when the settings were read from it, saving there replaces them — or **In a new document**, with a name (letters, digits, `-` and `_`) and a description, its UBL XSLT named after it (`<name>.xsl`, to create in the [XSL editor](../ubl-tools/xsl-editor.md#new-transform) if needed). Only what changed is written.

For a text PDF: table start, header rows, table end and rows ignored, VAT summary, invoice split, the pages and PDFs read, the document key and its company (or its lookup), the identification fields and the rules read from the PDF. A document without a burst key gets `Document`, one per invoice. For a JD Edwards PDF: the invoice key, burst key, document ID, type and company (or its lookup).

The *Unsaved* mark goes away once saved. The same settings can be edited afterwards in the [PDF extraction](../management/documents.md#pdf-extraction) group of the document.

---

## How a text PDF is read \{#text-pdf-reading\}

The conversion rebuilds the page layout and writes what it reads: labelled values, party blocks, the line table, the VAT summary and every printed row. The general rules are listed under [What the XML holds](../management/documents.md#pdf-extraction); the cases below complete them.

### Invoices printed with their business-term codes \{#business-term-codes\}

Some layouts print, beside each value, the code of its business term in the standard: `Date d'échéance (BT-9)`, `Total TVA (BT-110)`, `Type de facture (BT-3)`. Such a layout is read by its labels:

- **The code is taken out of the label.** A `(BT-…)`, `(BG-…)` or `(EXT-FR-FE-…)` code, at the end of the label or in a cell of its own, is removed and the field is named after the label: `Date d'échéance | (BT-9) | 31/01/2027` gives `<Date_d_échéance>`. A code printed just below its label, at the start of the next row, still belongs to that label.
- **Text values are kept.** A coded label takes the next cell as its value, whatever it holds — currency, invoice type, payment means. When the next cell is another label, the field is written empty.
- **A code in parentheses also comes out on its own.** A value ending on a short code gives a second element named `…_code`: `Type de facture (BT-3) | Facture (380)` gives `<Type_de_facture>Facture (380)</Type_de_facture>` and `<Type_de_facture_code>380</Type_de_facture_code>`; `Euro (EUR)` gives `EUR`. For an electronic address printed as `@dresse électronique | 400208435 (0225)`, the element `Adresse_électronique` keeps the identifier and `…_code` its scheme.
- **Values printed on several rows are joined.** A long value wrapped under itself is read as one; a long unbroken token cut by the width of the column (an identifier, a reference) goes on without a space.
- **A row of codes under a table header** (`TVA | (BT-118) | (BT-119) | …`) is removed: it names the columns, it holds no value.

A URL, a URN or a colon inside a sentence in parentheses (`(ou : …`) is not taken for a *Label : value* pair.

### Party blocks \{#party-blocks\}

A party box whose first line is a block heading — *Vendeur*, *Client*, *Acheteur*, *Fournisseur*, *Émetteur*, *Destinataire*, *Facturé à*, *Livraison*, *Livré à* — writes that heading in `<Titre>`; the next line is the party's `<Nom>`. A city followed by a country code, `CITY, FR`, gives `<Ville>` and `<Pays>`.

### Line tables \{#line-tables\}

- **One cell per column.** A row with as many cells as the header has columns is read one cell per column, in order: a text left-aligned under a centred header goes to its own column, not to the one before it.
- **Name printed on two rows.** In a table read by position (header on several rows, values stacked on their line), a value wrapped above and below its line — a long name — stays in its column; the other stacked values of the line keep theirs and are not read as section titles.
- **Table continued on the next page.** The footer of the page and the header of the next page — the rows both pages print at the same height, digits aside (`Page 1 / 2`) — are not read as invoice lines.
- **Header printed again on a following page.** On an invoice of several pages, the header fields a following page prints again are read once: no second set of fields ending in `_2`.
- **VAT summary with a two-row header.** The other rows of a header printed on several rows are skipped before the first rate.

---

## Access

- The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the page; *Reader, every application* opens it and changes nothing.
- NomaUBL applies its own rights too: the page follows the **Process Document** page grant on NomaUBL's [Roles](../configuration/security/roles.md).

---

## Tips & best practices

- **Start from a real PDF of each layout.** One sample per layout is enough to set the table, the VAT summary and the key. A PDF holding several invoices is better still: the **Result** stage checks them all at once.
- **Pick rather than type the anchors.** The page writes the shortest rule that finds the row, numbers turned into `\d+`, so the next PDF of the same layout matches too.
- **Check the Result stage before saving.** Every invoice should have lines that add up to its total; an invoice in red points to an anchor that misses rows or to a table that goes on over a page.
- **Switch to The PDF when a value looks wrong.** It shows the page as printed, beside the settings, to see whether a value is wrapped, stacked or printed in another block.
- **Search the company when one PDF layout serves several companies.** The lookup by SIRET, SIREN or VAT number avoids one document per company; an identifier missing from the supplier companies stops the invoice.
- **Use Map with AI for the values the converter merges.** Its [PDF fields](../ubl-tools/xsl-editor.md#ai-auto-map) are saved on the document and show up here, under *Rules read from the PDF*, on the next conversion.
