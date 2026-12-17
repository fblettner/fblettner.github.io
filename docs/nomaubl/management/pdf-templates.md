---
title: PDF templates
description: "NomaUBL PDF templates: the library of reusable readable-PDF layouts, each referenced by documents by name. Edit a layout on the real PDF — the page settings in one strip, the sections in print order, a section picked by a click on the PDF, blocks built from ready-made parts — and override the printed texts in English and French."
keywords: [NomaUBL, PDF templates, pdf-template, layout, defaultPdfTemplate, built-in, built-in-modern, classic style, modern style, visual builder, block section, field, repeat, table, XPath, JD Edwards, SAP, NetSuite, custom ERP]
---

# PDF templates

The **PDF templates** page is the library of **reusable PDF layouts** that NomaUBL applies when rendering the readable PDF of an invoice. Every layout is a `pdf-template` resource saved in `config-pdf.json`; documents pick a layout by **name** via their `pdfTemplate` property — so a single layout can be shared across many documents.

Access: **Setup → Documents → PDF templates**. The page edits **one template at a time**, on the real PDF, in two tabs — **Layout** and **Printed texts** —, and marks the template the documents fall back on.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP — since the input it consumes is the generated UBL 2.1, not the source XML.

---

## Picking a template

- **Pick a template…** opens one of the catalogue. **`built-in`** and **`built-in-modern`** are NomaUBL's own templates (*NomaUBL's own*) — the same sections drawn in the [classic and the modern style](#style); they are read only (*Copy it to change it*), always present, and `built-in` is the safety fallback.
- The template the documents fall back on is tagged *default*.
- The page and its texts follow the interface language; the names of the sections and of their options follow it too.

---

## At a glance

<svg viewBox="0 0 1320 924" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lpt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lpt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lpt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lpt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
    <marker id="lpt-drag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="888" rx="14" fill="url(#lpt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">PDF templates</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The layouts of the readable PDF NomaUBL draws from a UBL: its sections, its style, its texts.</text>
  <rect x="1039" y="37" width="41" height="20" rx="5" fill="url(#lpt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1059.5" y="50.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="976" y="37" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1003.5" y="50.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="865" y="38" width="103" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="916.5" y="50.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">changed, not saved</text>
  <line x1="220" y1="76" x2="1100" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="249" y="102.2" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">invoices-modern ★</text>
  <text x="398" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="420" y="88" width="117" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="421" y="89" width="40" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="441.0" y="102.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Layout</text>
  <line x1="462" y1="92" x2="462" y2="106" stroke="#334155" strokeWidth="1"/>
  <text x="499.5" y="102.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Printed texts</text>
  <rect x="547" y="90" width="60" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="577.0" y="102.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">★ default</text>
  <rect x="617" y="88" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="626" y="102.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Modern layout with our logo</text>
  <rect x="1030" y="89" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1055.0" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Delete</text>
  <rect x="981" y="89" width="41" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1001.5" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Copy</text>
  <rect x="240" y="120" width="840" height="54" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Style</text>
  <rect x="279.8" y="126" width="89" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="303.3" y="140.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Classic</text>
  <rect x="327.8" y="127" width="40" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="347.8" y="140.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Modern</text>
  <text x="378.8" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Accent</text>
  <rect x="413.36" y="129" width="18" height="16" rx="3" fill="#1a56db" stroke="#334155" strokeWidth="1"/>
  <text x="437.36" y="140.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">default blue</text>
  <text x="512.6" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Logo</text>
  <rect x="537.64" y="126" width="79" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="538.64" y="127" width="35" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="556.14" y="140.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Shown</text>
  <line x1="574.64" y1="130" x2="574.64" y2="144" stroke="#334155" strokeWidth="1"/>
  <text x="595.64" y="140.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Hidden</text>
  <text x="626.64" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Dates</text>
  <rect x="656.4399999999999" y="126" width="80" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="665.4399999999999" y="140.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">dd/MM/yyyy</text>
  <text x="724.4399999999999" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="746.4399999999999" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Decimals</text>
  <text x="790.52" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">amounts</text>
  <rect x="829.84" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="838.84" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="859.84" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="876.84" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">prices</text>
  <rect x="911.4000000000001" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="920.4000000000001" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="941.4000000000001" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="958.4000000000001" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">qty</text>
  <rect x="978.6800000000001" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="987.6800000000001" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="1008.6800000000001" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="252" y="155" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="164" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Trim trailing zeros</text>
  <rect x="240" y="186" width="210" height="420" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SECTIONS, IN PRINT ORDER</text>
  <rect x="248" y="214" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="237" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="230" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Header</text>
  <text x="274" y="243" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">22 of 22 shown</text>
  <text x="428" y="237" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="258" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="281" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="274" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer + Delivery</text>
  <text x="274" y="287" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 of 11 shown</text>
  <text x="428" y="281" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="302" width="194" height="38" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="325" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="318" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice line table</text>
  <text x="274" y="331" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">26 of 27 shown</text>
  <text x="428" y="325" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="346" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="369" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="362" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT breakdown</text>
  <text x="274" y="375" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">4 of 4 shown</text>
  <text x="428" y="369" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="390" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="413" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="406" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Totals box</text>
  <text x="274" y="419" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">10 of 10 shown</text>
  <text x="428" y="413" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="434" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="457" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="450" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="274" y="463" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9 of 9 shown</text>
  <text x="428" y="457" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="478" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="501" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="494" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Notes</text>
  <text x="274" y="507" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">1 of 1 shown</text>
  <text x="428" y="501" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <text x="252" y="536" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADD A SECTION</text>
  <rect x="250" y="544" width="110" height="22" rx="6" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="260" y="558.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">+ Custom block</text>
  <rect x="460" y="186" width="380" height="420" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="470" y="194" width="188" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="471" y="195" width="78" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="510.0" y="208.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Sample invoice</text>
  <line x1="550" y1="198" x2="550" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="580.5" y="208.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">An invoice</text>
  <line x1="611" y1="198" x2="611" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="634.5" y="208.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">My UBL…</text>
  <rect x="790" y="194" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="208.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">FR</text>
  <rect x="811" y="195" width="18" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="820.0" y="208.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">EN</text>
  <line x1="460" y1="224" x2="840" y2="224" stroke="#1f2937" strokeWidth="1"/>
  <rect x="486" y="236" width="328" height="362" fill="#ffffff" stroke="#cbd5e1" strokeWidth="0.6"/>
  <rect x="502" y="252" width="38" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" strokeWidth="1"/>
  <text x="521" y="268" fill="#1a56db" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">LOGO</text>
  <text x="548" y="261" fill="#1f2937" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME Industries</text>
  <text x="548" y="272" fill="#9ca3af" fontSize="6.5" fontFamily="system-ui, sans-serif">12 rue des Lilas, 75011 Paris</text>
  <text x="548" y="281" fill="#9ca3af" fontSize="6.5" fontFamily="system-ui, sans-serif">VAT FR12345678901</text>
  <text x="798" y="262" fill="#1a56db" fontSize="11" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">INVOICE</text>
  <text x="736" y="274" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Invoice No.</text>
  <text x="798" y="274" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">FA2026-0142</text>
  <text x="736" y="283" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Issue Date</text>
  <text x="798" y="283" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <text x="736" y="292" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Due Date</text>
  <text x="798" y="292" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">15/12/2026</text>
  <rect x="502.0" y="310" width="143.0" height="40" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="510.0" y="322" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CUSTOMER</text>
  <text x="510.0" y="334" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="510.0" y="344" fill="#9ca3af" fontSize="6.2" fontFamily="system-ui, sans-serif">8 avenue Foch, 69006 Lyon</text>
  <rect x="655.0" y="310" width="143.0" height="40" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="663.0" y="322" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DELIVERY</text>
  <text x="663.0" y="334" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL — site 2</text>
  <text x="663.0" y="344" fill="#9ca3af" fontSize="6.2" fontFamily="system-ui, sans-serif">ZI Nord, 69120 Vaulx-en-Velin</text>
  <rect x="502" y="366" width="296" height="14" fill="#1a56db"/>
  <text x="507" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">#</text>
  <text x="523" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <text x="635" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Qty</text>
  <text x="665" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Unit price</text>
  <text x="719" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Amount</text>
  <text x="769" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="507" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="523" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Steel bracket</text>
  <text x="635" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">10</text>
  <text x="665" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">12.50</text>
  <text x="719" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">125.00</text>
  <text x="769" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="502" y="394" width="296" height="14" fill="#f3f4f6"/>
  <text x="507" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="523" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Hinge set</text>
  <text x="635" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="665" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">30.00</text>
  <text x="719" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">120.00</text>
  <text x="769" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <text x="507" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">3</text>
  <text x="523" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Installation</text>
  <text x="635" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="665" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">180.00</text>
  <text x="719" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">180.00</text>
  <text x="769" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="502" y="422" width="296" height="14" fill="#f3f4f6"/>
  <text x="507" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="523" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Travel</text>
  <text x="635" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="665" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">45.00</text>
  <text x="719" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">45.00</text>
  <text x="769" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="497" y="360" width="306" height="82" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <rect x="497" y="351" width="82.56" height="12" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1"/>
  <text x="503" y="359.5" fill="#ffffff" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice line table</text>
  <text x="502" y="456" fill="#1a56db" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="502" y="467" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 % · base 470.00 · VAT 94.00</text>
  <rect x="668" y="447" width="130" height="50" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="676" y="459" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Total excl. VAT</text>
  <text x="790" y="459" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">470.00</text>
  <text x="676" y="472" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="790" y="472" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">94.00</text>
  <text x="676" y="485" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Total incl. VAT</text>
  <text x="790" y="485" fill="#1a56db" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">564.00 EUR</text>
  <text x="502" y="514" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAYMENT</text>
  <text x="502" y="525" fill="#1f2937" fontSize="6.3" fontFamily="system-ui, sans-serif">By transfer — IBAN FR76 0000 0000 0000 0000 · BIC ABCDFRPP</text>
  <text x="502" y="535" fill="#9ca3af" fontSize="6.3" fontFamily="system-ui, sans-serif">Due on 15/12/2026</text>
  <rect x="502" y="550" width="296" height="3" fill="#e5e7eb"/>
  <rect x="502" y="559" width="236" height="3" fill="#e5e7eb"/>
  <rect x="502" y="568" width="176" height="3" fill="#e5e7eb"/>
  <rect x="850" y="186" width="230" height="420" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="205" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INVOICE LINE TABLE</text>
  <text x="862" y="219" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Main line table — up to 7 columns. Optional</text>
  <text x="862" y="230" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">delivery / document-reference band headers</text>
  <text x="862" y="241" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">and per-line item details.</text>
  <line x1="850" y1="249" x2="1080" y2="249" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="266" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GROUPING</text>
  <text x="1068" y="266" fill="#4a9eff" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">all · none</text>
  <rect x="864" y="274" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,279.5 L868.8,281.8 L872.8,277" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="283" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Group lines by delivery</text>
  <rect x="864" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,296.5 L868.8,298.8 L872.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="300" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Group by document reference</text>
  <rect x="864" y="308" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,313.5 L868.8,315.8 L872.8,311" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="317" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Group by order</text>
  <rect x="864" y="325" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="881" y="334" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Page break between deliveries</text>
  <text x="1068" y="334" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">off by default</text>
  <line x1="850" y1="345" x2="1080" y2="345" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="363" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLUMNS</text>
  <text x="1068" y="363" fill="#4a9eff" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">all · none</text>
  <rect x="864" y="371" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,376.5 L868.8,378.8 L872.8,374" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="380" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Line #</text>
  <rect x="864" y="388" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,393.5 L868.8,395.8 L872.8,391" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="397" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Description</text>
  <rect x="864" y="405" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,410.5 L868.8,412.8 L872.8,408" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="414" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Quantity</text>
  <rect x="864" y="422" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,427.5 L868.8,429.8 L872.8,425" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="431" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Unit</text>
  <rect x="864" y="439" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,444.5 L868.8,446.8 L872.8,442" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Unit price</text>
  <rect x="864" y="456" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="881" y="465" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Net unit price</text>
  <text x="1068" y="465" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">off by default</text>
  <rect x="864" y="473" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,478.5 L868.8,480.8 L872.8,476" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="482" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Amount</text>
  <rect x="864" y="490" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,495.5 L868.8,497.8 L872.8,493" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="499" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Tax</text>
  <line x1="850" y1="510" x2="1080" y2="510" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="528" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PER-LINE DETAIL</text>
  <rect x="864" y="536" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,541.5 L868.8,543.8 L872.8,539" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="545" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Item description</text>
  <rect x="864" y="553" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,558.5 L868.8,560.8 L872.8,556" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="562" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Billing period</text>
  <text x="240" y="630" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EDIT THE BLOCK — A CUSTOM BLOCK</text>
  <rect x="240" y="640" width="470" height="250" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="660" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Payment block</text>
  <rect x="336.8" y="647" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="337.8" y="648" width="38" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="356.8" y="661.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Simple</text>
  <line x1="376.8" y1="651" x2="376.8" y2="665" stroke="#334155" strokeWidth="1"/>
  <text x="441.8" y="661.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Advanced (parts and paths)</text>
  <rect x="582" y="648" width="116" height="20" rx="5" fill="url(#lpt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="640.0" y="661.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Apply to the template</text>
  <line x1="240" y1="676" x2="710" y2="676" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="692" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADD TO THE BLOCK</text>
  <text x="252" y="703" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">or drag it to a “+ add here”</text>
  <rect x="250" y="710" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="714" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="724" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">Aa</text>
  <text x="276" y="724.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A label and a value</text>
  <rect x="250" y="736" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="740" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="750" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">¶</text>
  <text x="276" y="750.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A text</text>
  <rect x="250" y="762" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="766" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="776" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">▤</text>
  <text x="276" y="776.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A list</text>
  <rect x="250" y="788" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="792" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="802" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">§</text>
  <text x="276" y="802.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">A legal mention</text>
  <text x="252" y="824" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">READY-MADE</text>
  <rect x="250" y="830" width="178" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="838" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="848" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">★</text>
  <text x="276" y="843" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Bank details</text>
  <text x="276" y="854" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">IBAN, BIC and account holder</text>
  <rect x="250" y="864" width="178" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="255" y="872" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="882" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">★</text>
  <text x="276" y="877" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment terms</text>
  <text x="276" y="888" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">only when the invoice gives them</text>
  <rect x="438" y="684" width="157" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="439" y="685" width="65" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="471.5" y="698.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">As it prints</text>
  <line x1="505" y1="688" x2="505" y2="702" stroke="#334155" strokeWidth="1"/>
  <text x="550.0" y="698.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">On the page (PDF)</text>
  <rect x="438" y="714" width="262" height="166" rx="4" fill="#ffffff"/>
  <rect x="448" y="726" width="242" height="14" rx="3" fill="none" stroke="#cbd5e1" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="569.0" y="736" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add here</text>
  <rect x="448" y="746" width="242" height="50" rx="3" fill="none" stroke="#c4b5fd" strokeWidth="1"/>
  <text x="454" y="756" fill="#7c3aed" fontSize="6.5" fontFamily="system-ui, sans-serif">only when IBAN has a value</text>
  <text x="454" y="769" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">IBAN FR76 0000 0000 0000 0000</text>
  <text x="454" y="780" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">BIC ABCDFRPP</text>
  <text x="454" y="791" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">ACME Industries</text>
  <rect x="448" y="804" width="242" height="18" rx="3" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="3 2"/>
  <text x="569.0" y="816.5" fill="#1a56db" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">drop it here</text>
  <rect x="448" y="832" width="242" height="14" rx="3" fill="none" stroke="#cbd5e1" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="569.0" y="842" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add here</text>
  <path d="M422,879 C468,874 458,844 478,820" fill="none" stroke="#4a9eff" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#lpt-drag)"/>
  <text x="722" y="630" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRINTED TEXTS TAB</text>
  <rect x="722" y="640" width="358" height="250" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="734" y="648" width="112" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="754.0" y="662.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Layout</text>
  <rect x="775" y="649" width="70" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="810.0" y="662.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Printed texts</text>
  <line x1="722" y1="676" x2="1080" y2="676" stroke="#1f2937" strokeWidth="1"/>
  <rect x="732" y="686" width="98" height="28" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="740" y="698" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Header</text>
  <text x="740" y="709" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">15 texts</text>
  <rect x="808" y="693" width="16" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="816.0" y="703.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="732" y="718" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="730" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Parties</text>
  <text x="740" y="741" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">11 texts</text>
  <rect x="732" y="750" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="762" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Lines</text>
  <text x="740" y="773" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">8 texts</text>
  <rect x="732" y="782" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="794" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Totals</text>
  <text x="740" y="805" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">10 texts</text>
  <rect x="732" y="814" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="826" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="740" y="837" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">9 texts</text>
  <rect x="732" y="846" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="858" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Only the changed…</text>
  <text x="740" y="869" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">1</text>
  <rect x="840" y="686" width="230" height="20" rx="4" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="846" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEXT</text>
  <text x="898" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENGLISH</text>
  <text x="977.0" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FRANÇAIS</text>
  <text x="846" y="723" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">invoiceNo</text>
  <rect x="898.0" y="712" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="724" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Invoice No.</text>
  <rect x="977.0" y="712" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="724" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">N° facture</text>
  <text x="846" y="749" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">issueDate</text>
  <rect x="898.0" y="738" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="750" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Issue Date</text>
  <rect x="977.0" y="738" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="750" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Date d’émission</text>
  <text x="846" y="775" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">dueDate</text>
  <rect x="898.0" y="764" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="776" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Due Date</text>
  <rect x="977.0" y="764" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="776" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Date d’échéance</text>
  <text x="846" y="801" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">orderRef</text>
  <rect x="898.0" y="790" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#fb923c" strokeWidth="1"/>
  <text x="904.0" y="802" fill="#e2e8f0" fontSize="7" fontFamily="system-ui, sans-serif">Purchase order</text>
  <rect x="977.0" y="790" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#fb923c" strokeWidth="1"/>
  <text x="983.0" y="802" fill="#e2e8f0" fontSize="7" fontFamily="system-ui, sans-serif">Bon de commande</text>
  <text x="1062" y="802" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↺</text>
  <text x="846" y="827" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">buyerRef</text>
  <rect x="898.0" y="816" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="828" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Buyer Ref.</text>
  <rect x="977.0" y="816" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="828" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Réf. acheteur</text>
  <text x="846" y="853" fill="#64748b" fontSize="7" fontFamily="ui-monospace, monospace">projectRef</text>
  <rect x="898.0" y="842" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="904.0" y="854" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Project</text>
  <rect x="977.0" y="842" width="73.0" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="854" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">Projet</text>
  <rect x="16" y="114" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="129" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The whole page in one strip</text>
  <text x="26" y="142" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">style, accent, logo, dates,</text>
  <text x="26" y="154" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">decimals</text>
  <line x1="206" y1="136.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="16" y="262" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections in print order</text>
  <text x="26" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each says what it shows;</text>
  <text x="26" y="302" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dragged, added, removed</text>
  <line x1="206" y1="284.0" x2="254" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="16" y="760" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="775" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ready-made blocks</text>
  <text x="26" y="788" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL’s own, or parts in plain</text>
  <text x="26" y="800" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">words, dragged onto “+ add here”</text>
  <line x1="206" y1="782.0" x2="250" y2="879" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="1114" y="158" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="173" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The real PDF in the middle</text>
  <text x="1124" y="186" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the sample, a real invoice or</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a UBL of one’s own · FR / EN</text>
  <line x1="1114" y1="180.0" x2="750" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="1114" y="336" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A click on the page picks</text>
  <text x="1124" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the section; its options beside,</text>
  <text x="1124" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each shown or hidden</text>
  <line x1="1114" y1="358.0" x2="1080" y2="346" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
  <rect x="1114" y="750" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="765" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Printed texts, EN and FR</text>
  <text x="1124" y="778" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the default shown, a change</text>
  <text x="1124" y="790" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marked and reset</text>
  <line x1="1114" y1="772.0" x2="1070" y2="799" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpt-arrow)"/>
</svg>

The **Layout** tab shows the page settings in one strip, the sections in print order on the left, **the real PDF in the middle** and the picked section's options beside it — see [Layout](#visual-builder). The **Printed texts** tab overrides the words the PDF prints — see [Printed texts](#labels).

---

## How a layout is resolved

When NomaUBL renders a PDF for an invoice, it walks a three-step chain to choose the layout:

1. The **document** of that invoice (read from `F564231.UHTMPL`) carries a `pdfTemplate` property — if set, that name is used.
2. Otherwise, the `defaultPdfTemplate` property on the **`global`** template is used — set from this page with **Make it the default**.
3. Otherwise, the bundled **`built-in`** layout is used — always present, never deletable.

The third step is the safety net. A new installation sets `defaultPdfTemplate` to **`built-in-modern`**, so its PDFs come out in the modern style before any layout is created.

---

## Toolbar actions

| Action | Effect |
|---|---|
| **Pick a template…** | Opens a template of the catalogue. |
| **Copy** | Duplicates the template under a new name (letters, digits, `.`, `-` and `_`). The way to derive an editable layout from `built-in` or `built-in-modern`, or a variant from an existing template. |
| **Make it the default** | Writes the template's name into `global.defaultPdfTemplate`: documents without an explicit `pdfTemplate` then resolve to it. |
| **Delete** | Deletes the template after a confirmation; a document that uses it falls back on the default. Not offered on NomaUBL's own templates. |
| **Discard** / **Save** | In the page header; a template *changed, not saved* is marked, and leaving the page or opening another template asks first. |

---

## The catalogue

The catalogue holds every saved layout plus NomaUBL's two own layouts.

- **`built-in`** and **`built-in-modern`** — read only, described as *Bundled default PDF template* and *Bundled modern PDF template*. *Copy* is the only way to derive an editable layout from them.
- **default** — the layout used by documents with no explicit `pdfTemplate`. Exactly one layout carries it at any time.
- **Description** — what the layout is for, shown with its name and in the *PDF Template* selector of a document.

---

## Style — classic or modern \{#style\}

A layout is drawn in one of two styles, chosen with **Style** (*Classic* / *Modern*) in the [page settings](#template-settings). The style changes the drawing only: the sections, their options, the labels, the accent colour, the logo and the number and date formats stay the same, so a template switches back and forth without losing anything. Existing templates keep the classic layout; the factory layout **`built-in-modern`** is the modern counterpart of `built-in`, with dates as `dd/MM/yyyy`.

<svg viewBox="0 0 1000 620" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs><marker id="pdfmod-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker></defs>
  <rect x="300" y="20" width="400" height="580" rx="6" fill="#ffffff" stroke="#cbd5e1" strokeWidth="1"/>
  <rect x="318" y="40" width="64" height="26" rx="4" fill="#e2e8f0" stroke="none" strokeWidth="1"/>
  <text x="350" y="57" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="middle">LOGO</text>
  <text x="682" y="48" fill="#0f766e" fontSize="8" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">INVOICE</text>
  <text x="682" y="70" fill="#0f172a" fontSize="17" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">FA-2026-001234</text>
  <rect x="318" y="84" width="364" height="40" rx="5" fill="#0f766e" stroke="none" strokeWidth="1"/>
  <text x="328" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Issue Date</text>
  <text x="328" y="115" fill="#ffffff" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">24/05/2026</text>
  <text x="419" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Due Date</text>
  <text x="419" y="115" fill="#ffffff" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">23/06/2026</text>
  <text x="510" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Period</text>
  <text x="510" y="115" fill="#ffffff" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">05/2026</text>
  <text x="601" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Amount Payable</text>
  <text x="601" y="115" fill="#ffffff" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">1 500,00 €</text>
  <rect x="318" y="136" width="178" height="82" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="151" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">SELLER</text>
  <text x="328" y="166" fill="#0f172a" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">ACME Industries SA</text>
  <text x="328" y="179" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 rue de Rivoli, 75001 Paris</text>
  <text x="328" y="195" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN  123 456 789</text>
  <text x="328" y="207" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">VAT number  FR12 123456789</text>
  <rect x="504" y="136" width="178" height="82" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="514" y="151" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">CUSTOMER</text>
  <text x="514" y="166" fill="#0f172a" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">Beta SARL</text>
  <text x="514" y="179" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 rue de Rivoli, 75001 Paris</text>
  <text x="514" y="195" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN  987 654 321</text>
  <text x="514" y="207" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">VAT number  FR98 987654321</text>
  <text x="318" y="234" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Order 4500012 · Buyer Ref. ACH-77</text>
  <rect x="318" y="244" width="364" height="18" rx="3" fill="#f1f5f9" stroke="none" strokeWidth="1"/>
  <text x="326" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700">Description</text>
  <text x="520" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Qty</text>
  <text x="580" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Unit price</text>
  <text x="632" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Amount</text>
  <text x="676" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Tax</text>
  <text x="326" y="278" fill="#0f172a" fontSize="9" fontFamily="system-ui, sans-serif" fontWeight="600">Cargo crates</text>
  <text x="520" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">20</text>
  <text x="580" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">50,00</text>
  <text x="632" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">950,00</text>
  <text x="676" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">20 %</text>
  <text x="326" y="292" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">Item code CR-20 · Origin France · Customer line no. 10</text>
  <rect x="326" y="298" width="70" height="13" rx="6" fill="#ccfbf1" stroke="none" strokeWidth="1"/>
  <text x="361" y="308" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="600" textAnchor="middle">Discount −5 %</text>
  <line x1="318" y1="318" x2="682" y2="318" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="326" y="334" fill="#0f172a" fontSize="9" fontFamily="system-ui, sans-serif" fontWeight="600">Express shipping</text>
  <text x="520" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">1</text>
  <text x="580" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">300,00</text>
  <text x="632" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">300,00</text>
  <text x="676" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">20 %</text>
  <text x="326" y="348" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">Period 01/05/2026 – 31/05/2026</text>
  <line x1="318" y1="358" x2="682" y2="358" stroke="#e2e8f0" strokeWidth="1"/>
  <rect x="318" y="372" width="190" height="46" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="386" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">VAT breakdown</text>
  <text x="328" y="400" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">S · 20 %   1 250,00   250,00</text>
  <rect x="318" y="424" width="190" height="46" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="438" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">PAYMENT</text>
  <text x="328" y="452" fill="#475569" fontSize="7.5" fontFamily="system-ui, sans-serif">Means  Credit transfer</text>
  <text x="328" y="464" fill="#475569" fontSize="7" fontFamily="ui-monospace, monospace">IBAN  FR76 3000 1007 9412 3456 7890 185</text>
  <rect x="520" y="372" width="162" height="98" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="530" y="390" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Total HT</text>
  <text x="672" y="390" fill="#334155" fontSize="8" fontFamily="system-ui, sans-serif" textAnchor="end">1 250,00</text>
  <text x="530" y="405" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Total Tax</text>
  <text x="672" y="405" fill="#334155" fontSize="8" fontFamily="system-ui, sans-serif" textAnchor="end">250,00</text>
  <text x="530" y="420" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Total TTC</text>
  <text x="672" y="420" fill="#334155" fontSize="8" fontFamily="system-ui, sans-serif" textAnchor="end">1 500,00</text>
  <rect x="526" y="440" width="150" height="22" rx="4" fill="#0f766e" stroke="none" strokeWidth="1"/>
  <text x="534" y="455" fill="#ffffff" fontSize="8" fontFamily="system-ui, sans-serif" fontWeight="700">Amount Payable</text>
  <text x="670" y="455" fill="#ffffff" fontSize="9" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">1 500,00 €</text>
  <rect x="318" y="482" width="364" height="30" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="501" fill="#475569" fontSize="7.2" fontFamily="system-ui, sans-serif">Payment terms: 30 days net. Late payment penalty: 3 × the legal interest rate.</text>
  <line x1="318" y1="570" x2="682" y2="570" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="318" y="584" fill="#94a3b8" fontSize="6.5" fontFamily="system-ui, sans-serif">ACME Industries SA  ·  SA  ·  SIREN 123456789  ·  VAT number FR12 123456789</text>
  <text x="682" y="584" fill="#94a3b8" fontSize="6.5" fontFamily="system-ui, sans-serif" textAnchor="end">FA-2026-001234  ·  Page 1 / 1</text>
  <rect x="20" y="36" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="52" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Header</text>
  <text x="30" y="66" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seller logo · document number</text>
  <line x1="240" y1="55" x2="316" y2="53" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="20" y="86" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="102" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Key facts strip</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dates, period, amount to pay</text>
  <line x1="240" y1="105" x2="316" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="20" y="158" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="174" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Seller and buyer cards</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">identifiers aligned</text>
  <line x1="240" y1="177" x2="316" y2="177" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="20" y="478" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="494" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Notes</text>
  <text x="30" y="508" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">full width</text>
  <line x1="240" y1="497" x2="316" y2="497" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="262" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="278" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Lines kept whole</text>
  <text x="770" y="292" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">never split across pages</text>
  <line x1="760" y1="281" x2="684" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="312" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="328" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Details under the item</text>
  <text x="770" y="342" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">full width · allowances as tags</text>
  <line x1="760" y1="331" x2="600" y2="306" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="400" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="416" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">VAT and payment</text>
  <text x="770" y="430" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">beside the totals card</text>
  <line x1="760" y1="419" x2="684" y2="420" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="558" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="574" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Page footer</text>
  <text x="770" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">legal line · page n / N</text>
  <line x1="760" y1="577" x2="684" y2="578" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
</svg>

In the modern style:

- **Header** — the logo and the document kind and number at the top; the seller's name and address are printed in the seller card below, not repeated here. With no *Parties* section, the header prints them itself, with the seller's identifiers.
- **Key facts strip** — issue date, due date, period and amount to pay, on the accent colour.
- **Seller and buyer cards** — side by side, identifiers aligned (SIREN, VAT number, electronic address, tax ID), contact and email; the other references (order, buyer reference…) follow under the cards.
- **Lines** — a line is never split across two pages; its details (item code, origin, customer line, period…) run under the item across the full width, and line allowances and charges show as tags.
- **VAT and payment** — a *VAT breakdown* placed just before *Totals* and a *Payment* placed just after it are drawn on the left of a totals card that ends with the amount payable; placed elsewhere, each is drawn on its own.
- **Notes** — on the full width.
- **Page footer** — on every page: the seller's legal line (name, legal form, SIREN, VAT number) on the left, the document number and *Page n / N* on the right.

The free-form [`block`](#block-sections--xpath-driven-free-form-composition) sections keep the same drawing in both styles. With a pale accent colour, the text printed on it switches to dark so it stays readable. Every word the modern style adds is one of the template's [printed texts](#labels).

---

## Layout \{#visual-builder\}

The **Layout** tab is where a template is edited, with the PDF always in view.

:::info[The readable PDF shows labels, not codes]
Coded fields render only their human label — invoice type, profile, payment method, note categories, document references and item identifiers no longer carry the raw code (*Payment: Bank transfer*, not *Payment: 30 — Bank transfer*; a note reads *Payment information —*, not *[PMD] Payment information —*). The codes stay in the UBL for machine processing.
:::

| Area | What it carries |
|---|---|
| **The strip on top** | The whole page's settings: **Style**, **Accent**, **Logo**, **Dates**, **Decimals** of amounts, prices and quantities, *Trim trailing zeros* — see [Page settings](#template-settings). |
| **Left — the sections** | The template's sections in print order, each saying what it shows; dragged to reorder, removed, or added with **Add a section** (the section types the template does not use yet) and **+ Custom block**. |
| **Centre — the real PDF** | The PDF NomaUBL draws with the template as edited, a moment after each change. A click on a section of the PDF picks it. |
| **Right — the options** | The picked section's options, *Shown* or *Hidden*, grouped as the PDF prints them, those *off by default* said so. A custom block, or a section's block option, opens the [block editor](#block-editor) with **Edit the block**. |

### The PDF in the middle

The PDF is drawn from the **Sample invoice**, from **An invoice** of the database, or from **My UBL…** — a UBL file of one's own —, in French or in English. With a UBL of one's own, the block editor also offers the paths of that UBL. Nothing of the sample is kept with the template.

### Save and discard

**Save**, in the page header, writes the template; **Discard** drops every change since the last save. A template with unsaved changes is marked *changed, not saved*, and opening another template or leaving the page asks first.

---

## Two kinds of sections

A layout is a list of sections. Two flavours can be mixed in the same template.

### Preset sections — the curated layout building blocks

Nine reorderable preset sections cover the canonical shape of an invoice PDF: **Header**, **Parties**, **Agent**, **Line Table**, **Document Allowances**, **VAT Breakdown**, **Totals**, **Payment**, **Notes**. Each one draws the matching part of an EN 16931 invoice; its options, beside the PDF, say what it shows.

The options are grouped as the PDF prints them — *Header* as its document facts and its supplier block, *Line Table* as its group headers, its columns and its sub-details.

#### Options of each preset section

The full list of options per preset section:

- **Header** — nine document-fact options (invoice number, issue date, due date, contract / despatch advice (BT-16) / order / buyer references, invoice type, profile ID) plus six supplier options (address, SIREN, legal form, VAT, phone, email).
- **Parties** — Customer and Delivery boxes, with separate toggles for SIREN, VAT, address, location ID and a *Show Delivery box* master switch (when off, the layout renders a single-column Customer block). The Delivery box shows the delivery party name (falling back to `ID: …` when only the location ID is set), the full street, postal code + city and country code — matching the Customer box; its identifier is labelled after its scheme (SIRET, GLN…), *ID* when the scheme is unknown. The Customer box also prints the buyer contact — *Contact name*, *Phone*, *Email*, each with its own option, on by default — when the invoice carries it; on a self-billed invoice, this is where the issuing company's contact appears.
- **Line Table** — group-header toggles (*Delivery group*, *Page break per delivery*, *Document Reference group* and *Group by order* — a third band below the delivery and document-reference bands, carrying the buyer's and the seller's order numbers on one line: *Customer Order Reference: … Order number: …*), two per-line options, on by default — *Order line number* prints the customer line number (*Customer line no.*) under each line, *Customer Order Reference* prints the customer order reference with the sales order under each line when *Group by order* is off (the order band carries it otherwise; a template saved before this option counts it as on), column toggles (`Line #`, `Description`, `Quantity`, `Unit`, `Unit Price`, `Net unit price`, `Amount`, `Tax`) — the *Unit price* column (BT-146) shows the price base quantity when it differs from 1 (`40,49 / 100`); the **Net unit price** column (line amount ÷ quantity, i.e. the price once line allowances and charges are folded in) is **off by default**, so the item price alone stays the standard layout. Sub-rows span the real column count, so hiding or adding columns never misaligns them. The line table also carries ten sub-detail toggles for line metadata (BT-127, BT-134/135, **line despatch advice** (EXT-FR-FE-BG-07), **BT-155 — Seller's item code**, BT-156, BT-157, BT-158, **BT-159 — Country of origin** *(prints the country's full name resolved from the shared countries list — not the ISO code)*, allowances / charges, additional item properties). The order band follows the same reset rules as the others: a new delivery re-prints both inner breadcrumbs, a new document reference re-prints the order band.
- **Document Allowances** — column toggles for type, reason, amount, tax.
- **VAT Breakdown** — column toggles for category, rate, taxable, tax amount (an exemption column auto-appears when present).
- **Totals** — seven row toggles covering the full totals stack (Total HT, Allowances, Charges, Tax Exclusive, Total Tax, Total TTC, Amount Payable).
- **Payment** — payment means / IBAN / BIC / payment-terms note toggles.
- **Notes** — single toggle to expand `[PMD]` / `[PMT]` tag prefixes against the *note-types* catalogue.

### Block sections — XPath-driven free-form composition

The new **`block`** section is an XPath-driven primitive that composes any layout the preset sections don't cover. A single block holds a tree of typed nodes:

| Kind | Use |
|---|---|
| `text` | Literal string. |
| `field` | Renders an XPath value, with an optional inline label and a format selector — `date`, `currency`, `number`, `percent`. |
| `image` | Embed an image (logo, watermark, signature). |
| `spacer` / `hr` | Vertical breathing room or a horizontal rule. |
| `row` / `column` | Container with `align` (`start` / `center` / `end`) and `gap` controls. `align: end` and `align: center` shrink the row to ~50 % so a *label + value* pair stays grouped instead of stretching across the page. |
| `repeat` | XPath returning a NodeList; the block's `child` is rendered once per match. |
| `if` | XPath returning a boolean; the block's `child` is rendered when true, hidden otherwise. |
| `table` | A `rows × cols` grid with optional cell borders and a styled header row. Setting `xpath` makes it iterate (one row per match), with the children acting as the per-row cell template. |
| `note` | A **Note (by code)** block — pick a code from the `note-types` reference list; the renderer finds the `cbc:Note` carrying the matching `#CODE#` marker and prints its body in place. Lets you turn off the global Notes section and drop each note exactly where it belongs (header, between parties, near the totals, in a column). |

Several blocks can live in the same template — e.g. one for a French legal mention block, one for a structured payment-terms table, one for a watermark image. Each block carries a user-friendly `name` shown next to the section row in the editor, so a layout with three blocks reads as `Block · payment-terms`, `Block · legal-mentions`, `Block · watermark`.

#### XPath conventions inside a block

- The **picker** preserves the `cbc:` / `cac:` namespace prefixes — required by the namespace-aware backend; a manually-typed XPath without a prefix simply will not match.
- Picks are emitted as **`/*/<full-path>`** so they're independent of the document root (the same path applies to `Invoice` and `CreditNote`).
- Inside an iterating ancestor (a `repeat` or a `table` with an `xpath`), the picker further strips the iterator's path so child cells start with **relative** XPaths (`cbc:TaxAmount` instead of `/*/cac:TaxTotal/cac:TaxSubtotal/cbc:TaxAmount`). This keeps row templates portable when the iterator changes.

---

## The block editor \{#block-editor\}

A *Custom block*, or the block option of a section (see [Section slots](#section-slots)), opens the **block editor** with **Edit the block**; **Apply to the template** brings the block back into the template.

The block is edited **as it prints**, with the invoice's values (a list shows its first item), or **on the page (PDF)**, drawn by NomaUBL a moment after each change. Parts are added in plain words:

| Part | What it prints |
|---|---|
| **A label and a value** | “Lot: L2026-0412” — a value of the invoice with its name. |
| **A text** | A sentence of one's own that may hold values: “Delivered on `{date}`”, printed with the template's date and number formats. |
| **Side by side** | A few parts on one line. |
| **A list** | One per item: the lines, the VAT rows, a line's attributes… |
| **A legal mention** | One of the invoice's notes, by its kind. |
| **An image** | A logo, a stamp, a signature. |
| **A separator line** / **Some space** | A thin line across, an empty space. |

**Ready-made** offers NomaUBL's blocks — bank details, payment terms, delivery, item attributes. A part goes where a **+ add here** is picked, after the picked part, or at the end; parts are dragged onto a *+ add here* to move them. The picked part shows its **Label**, its **Value** (picked in the invoice by its name — *Search a value: name, BT-…, example*), when it is **Shown** (*Always*, *Only when it has a value*), its **Look** (size, bold, italic, accent colour) and how it is **Written as** (date, amount, number, percent, as it is).

**Advanced (parts and paths)** keeps the block as a tree of parts with their paths — the kinds of the [block sections](#block-sections--xpath-driven-free-form-composition) (text, field, image, row, column, table, repeat, if, spacer, line, note). Each part can be moved up or down, wrapped in a row or a column, unwrapped or removed; **Read from** sets a path the whole block reads under (blank: the invoice).

---

## Page settings \{#template-settings\}

The strip on top of the **Layout** tab carries the settings applied to the whole layout:

| Setting | What it does |
|---|---|
| **Style** | *Classic* or *Modern* — how the sections are drawn; see [Style](#style). A template that never chose keeps *Classic*. |
| **Accent** | The accent colour for the section titles (CUSTOMER / DELIVERY), the highlighted total, the line-table header underline and the row-highlight background. A 6-digit hex with or without `#`; the soft row-highlight tint is derived automatically. Empty keeps the default blue. |
| **Logo** | Draws the company logo at the top of the supplier block on page 1. The file comes from *Logo path* in [Settings → Global → Processing → PDF](../configuration/system/global.md), where a *Logo offset X (pt)* also shifts it horizontally and *Logo width / height (pt)* set the box it is scaled to (ratio kept; blank = 200 × 80 points at most). PNG, JPG and GIF are supported. |
| **Dates** | The date pattern applied across the PDF — issue, due, period and per-line delivery dates: `yyyy-MM-dd` (default), `dd/MM/yyyy`, `dd-MM-yyyy`, `MM/dd/yyyy`, `dd MMM yyyy`, `dd MMMM yyyy`. |
| **Decimals** — *amounts* / *prices* / *qty* | Decimals printed per kind of number, each `auto` or `0`–`6`. *Amounts* covers line amounts, allowances, VAT rows and totals; *prices* covers the item price, the net unit price and the price discount; *qty* covers invoiced quantities. `auto` keeps the standard display (amounts 2 decimals, prices and quantities as in the UBL). A fixed count is rounded half away from zero, as AFNOR requires. |
| *Trim trailing zeros* | Drops trailing zero decimals from amounts, unit prices and quantities — a whole amount prints as `23` instead of `23.00`. Off by default. Applies on top of *Decimals*, to the line table, the totals box, and both the readable and on-screen PDFs. |

---

## Printed texts \{#labels\}

Every text the PDF generator prints — the document header, parties, lines table, line details, VAT summary, totals, payment and page footer, including the words only the modern style prints (seller, contact, email, payment rows, VAT breakdown, page…) — can be overridden **per PDF template and per language**, in the **Printed texts** tab:

- the PDF stays beside the texts, grouped by part (*Header*, *Parties*, *Lines*, *Line details*, *VAT*, *Totals*, *Payment*, *Footer*, *Other*), each with its English and French text and the default shown;
- *Only the changed ones* narrows the list; a changed text is marked, and **Back to the default** resets it;
- **Copy the texts of…** loads the overrides of another PDF template.

A customer asking for *N° de facture* instead of *N° facture UBL* gets it on their template only; other templates keep the default wording. The full catalogue, with each key's default EN / FR text, is available from `GET /api/pdf-templates/labels`.

---

## Section slots \{#section-slots\}

Beyond the preset toggles, three preset sections expose **named slots**, each holding a full custom-block tree (text, field, row, column, table, repeat, if, note, …) edited in place with the same block builder. A slot drops a block exactly where you'd otherwise have no anchor, without inserting a standalone *Block* section between two built-ins:

| Section | Slots |
|---|---|
| **Header** | *Left footer* (under the supplier block) and *Right footer* (under Profile ID) — e.g. a TVA intra-UE line under the supplier address, or a payment-terms caption under Profile ID. |
| **Parties** | *Customer footer* and *Delivery footer*, embedded inside each party box (sharing its cell width and font). |
| **Totals box** | *Before totals* (above the totals table) and *After totals* (below). |

Slots, like the top-level `block` section, show among the section's options with **Edit the block**, which opens the [block editor](#block-editor) on them.

---

## REST API

The page reads and writes via the standard template endpoints — same routes used by every other resource type.

| Method + path | Purpose |
|---|---|
| `GET /api/templates` | Lists all templates; the page filters by `type = pdf-template`. |
| `GET /api/templates/{name}` | Loads one layout (the JSON sits in the `template` property). |
| `POST /api/templates` | Creates a new layout. |
| `POST /api/templates/{from}/copy/{to}` | Duplicates (Copy). |
| `PUT /api/templates/{name}` | Saves edits. |
| `DELETE /api/templates/{name}` | Removes a layout. The reserved `built-in` and `built-in-modern` are rejected. |
| `POST /api/pdf-templates/preview` | Renders an arbitrary `pdfTemplate` JSON against a sample invoice — the PDF drawn in the middle of the page. |
| `PUT /api/templates/global` (with `defaultPdfTemplate`) | Behind *Make it the default*. |

---

## Tips & best practices

- **Start from a factory layout via Copy.** `built-in` (classic) and `built-in-modern` are solid baselines — derive variants by copying and tuning the options instead of starting from an empty template.
- **One layout, many documents.** For each invoice variant (standard, credit note, recipient receipt …) prefer one shared layout over per-document inline JSON. The benefit is a single edit point when the legal mentions or the column set changes.
- **Set a default early.** Mark a layout as default before connecting customer-specific documents — every new document then resolves to it implicitly, and the explicit `pdfTemplate` property on a doc template stays reserved for genuine variants.
- **Use `block` for what presets don't cover.** Custom legal mentions, country-specific footers, structured signature blocks, watermarks — all best modelled as a `block` rather than asked of an existing preset.
- **Work on the PDF.** Clicking a section on the PDF, then changing its options and watching the PDF drawn again is the fastest way to converge on a layout.
- **Check on a real invoice.** *An invoice* or *My UBL…* draws the template with real data — long names, many lines, several VAT rates — before it is used.
- **Keep NomaUBL's own layouts as they are.** They are read only for that reason — `built-in` is the safety fallback at the end of the resolution chain.
