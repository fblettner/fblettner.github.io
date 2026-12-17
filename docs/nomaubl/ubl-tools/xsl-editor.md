---
title: XSL editor
description: "NomaUBL XSL editor: map source XML spool fields to UBL 2.1 business terms (BT codes) on a sample — no hand-written XSLT required —, validate the mapping as a run of the document would and read the UBL it gives as an invoice. AI-assisted mapping included."
keywords: [NomaUBL, XSL, XSLT, editor, UBL, mapping, BT, BG, EN 16931, AI, auto-map, JD Edwards, SAP, NetSuite, custom ERP, ubl-template, TAG_ROOT, TAG_VAT_LINE, TAG_LINE_ITEM]
---

# XSL editor

The **XSL Editor** is the cornerstone of NomaUBL's source-to-UBL mapping. It turns the daunting task of writing a UBL transformation by hand into a guided, **form-based mapping** between the fields of a source XML spool and the business terms (BT codes) of a UBL 2.1 invoice.

The page applies regardless of source system — JD Edwards, SAP, NetSuite or a custom ERP. The same editor works against any well-formed XML spool that carries invoice data.

Open it from **Setup → Documents → XSL editor**. The editor works in three stages — **Edit**, **Validate**, **Result** — on a sample of the documents the mapping reads.

---

## At a glance

<svg viewBox="0 0 1320 670" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lxe-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lxe-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lxe-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lxe-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="584" rx="14" fill="url(#lxe-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">XSL editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How a document's XML becomes a UBL invoice: each UBL field read from a path of the source.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#lxe-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="840" height="66" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mapping</text>
  <rect x="295.28" y="89" width="140" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.28" y="102.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="423.28" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="443.28" y="89" width="87" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="486.78" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New transform</text>
  <text x="544.28" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sample</text>
  <rect x="582.52" y="89" width="92" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.52" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="680.52" y="91" width="164" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="688.52" y="102.5" fill="#4ade80" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">invoices_sample.xml · 67 paths</text>
  <rect x="850.52" y="89" width="20" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="860.52" y="102.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="252" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Processed as</text>
  <rect x="320.48" y="117" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="329.48" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices · no pre-transform</text>
  <text x="488.48" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="514.48" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Rule set</text>
  <rect x="562.8000000000001" y="117" width="90" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="571.8000000000001" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EN 16931</text>
  <text x="640.8000000000001" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="660.8000000000001" y="119" width="125" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="668.8000000000001" y="130.5" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <rect x="987" y="117" width="81" height="20" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.60)" strokeWidth="1"/>
  <text x="1027.5" y="130.5" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Map with AI</text>
  <rect x="240.0" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="250.0" y="172" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EDIT</text>
  <text x="250.0" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <line x1="512.6666666666667" y1="179" x2="522.6666666666667" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxe-flow)"/>
  <rect x="524.6666666666667" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="534.6666666666667" y="172" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VALIDATE</text>
  <text x="534.6666666666667" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">not run yet</text>
  <text x="534.6666666666667" y="195" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">EN 16931</text>
  <line x1="797.3333333333335" y1="179" x2="807.3333333333335" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxe-flow)"/>
  <rect x="809.3333333333334" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="819.3333333333334" y="172" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="819.3333333333334" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="240" y="212" width="178" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="220" width="162" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="233.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Find a field, a BT, a path…</text>
  <rect x="246" y="248" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="261" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Document Root</text>
  <text x="254" y="273" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">1 of 1 mapped</text>
  <rect x="386" y="256" width="18" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="395.0" y="266.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <rect x="246" y="284" width="166" height="32" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="254" y="297" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="254" y="309" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 of 20 mapped</text>
  <rect x="246" y="320" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="333" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Billing References</text>
  <text x="254" y="345" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">2 of 5 mapped</text>
  <rect x="246" y="356" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="369" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Seller / Supplier</text>
  <text x="254" y="381" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 of 17 mapped</text>
  <rect x="246" y="392" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="405" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Buyer / Customer</text>
  <text x="254" y="417" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">10 of 18 mapped</text>
  <rect x="246" y="428" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="441" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Delivery</text>
  <text x="254" y="453" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">6 of 11 mapped</text>
  <rect x="246" y="464" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="477" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="254" y="489" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">4 of 6 mapped</text>
  <rect x="246" y="500" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="513" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="254" y="525" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">9 of 14 mapped</text>
  <rect x="246" y="536" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="549" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT Breakdown</text>
  <text x="254" y="561" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">5 of 5 mapped</text>
  <rect x="386" y="544" width="18" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="395.0" y="554.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <rect x="426" y="212" width="446" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="231" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">INVOICE HEADER</text>
  <rect x="764" y="219" width="98" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="765" y="220" width="38" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="784.0" y="232.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fields</text>
  <line x1="804" y1="223" x2="804" y2="235" stroke="#334155" strokeWidth="1"/>
  <text x="833.0" y="232.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Stylesheet</text>
  <text x="756" y="232" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">12 of 20 mapped</text>
  <line x1="426" y1="246" x2="872" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <rect x="436" y="254" width="233" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="437" y="255" width="25" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="449.5" y="267.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All</text>
  <line x1="463" y1="258" x2="463" y2="270" stroke="#334155" strokeWidth="1"/>
  <text x="523.5" y="267.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Required and conditional</text>
  <line x1="584" y1="258" x2="584" y2="270" stroke="#334155" strokeWidth="1"/>
  <text x="626.5" y="267.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Missing required</text>
  <rect x="438" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="455" y="292" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Show fields outside the set</text>
  <text x="438" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice document number</text>
  <rect x="553.48" y="307" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="570.48" y="316.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-1</text>
  <rect x="591.48" y="307" width="51" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="616.98" y="316.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">required</text>
  <text x="438" y="329" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_DOCUMENT_ID</text>
  <rect x="670" y="305" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="318.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/DocNumber</text>
  <rect x="836" y="305" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="318.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="337" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 10452</text>
  <line x1="436" y1="345" x2="862" y2="345" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="362" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice type code</text>
  <rect x="524.92" y="353" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="541.92" y="362.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-3</text>
  <rect x="562.92" y="353" width="51" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="588.42" y="362.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">required</text>
  <text x="438" y="375" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_INVOICE_TYPE_CODE</text>
  <rect x="670" y="351" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="364.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/TypeCode</text>
  <rect x="836" y="351" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="364.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="383" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 380</text>
  <line x1="436" y1="391" x2="862" y2="391" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="408" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice issue date</text>
  <rect x="529.6800000000001" y="399" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="546.6800000000001" y="408.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-2</text>
  <rect x="567.6800000000001" y="399" width="51" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="593.1800000000001" y="408.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">required</text>
  <text x="438" y="421" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_ISSUE_DATE</text>
  <rect x="670" y="397" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="410.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/InvoiceDate</text>
  <rect x="836" y="397" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="410.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="429" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 2026-11-30</text>
  <line x1="436" y1="437" x2="862" y2="437" stroke="#1f2937" strokeWidth="1"/>
  <rect x="430" y="440" width="438" height="44" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="438" y="454" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Payment due date</text>
  <rect x="520.16" y="445" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="537.16" y="454.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-9</text>
  <rect x="558.16" y="445" width="64" height="13" rx="6.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="590.16" y="454.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">conditional</text>
  <text x="438" y="467" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_DUE_DATE</text>
  <rect x="670" y="443" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="456.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/DueDate</text>
  <rect x="836" y="443" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="456.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="475" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 2026-12-30</text>
  <line x1="436" y1="483" x2="862" y2="483" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="500" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Buyer reference</text>
  <rect x="515.4" y="491" width="39" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="534.9" y="500.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-10</text>
  <rect x="558.4" y="491" width="64" height="13" rx="6.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="590.4" y="500.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">conditional</text>
  <text x="438" y="513" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_BUYER_REF</text>
  <rect x="670" y="489" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="502.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">Header/BuyerRef</text>
  <rect x="836" y="489" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="502.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="521" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= PO-7781</text>
  <line x1="436" y1="529" x2="862" y2="529" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="546" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Purchase order reference</text>
  <rect x="558.24" y="537" width="39" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="577.74" y="546.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-13</text>
  <text x="438" y="559" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">TAG_ORDER_REF</text>
  <rect x="670" y="535" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="678" y="548.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">//OrderNumber</text>
  <rect x="836" y="535" width="26" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.0" y="548.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ƒx</text>
  <text x="670" y="567" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= PO-7781 · the first of 2</text>
  <rect x="880" y="212" width="200" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="890" y="231" fill="#e2e8f0" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PICK A PATH</text>
  <text x="1070" y="231" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">67 paths</text>
  <line x1="880" y1="242" x2="1080" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <rect x="888" y="250" width="184" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="898" y="263.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Filter paths or values…</text>
  <text x="890" y="286" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">writes into: Payment due date</text>
  <text x="890" y="306" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Header</text>
  <text x="900" y="321" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">DocNumber</text>
  <text x="949.64" y="321" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">10452</text>
  <text x="978.4399999999999" y="321" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="336" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">TypeCode</text>
  <text x="944.68" y="336" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">380</text>
  <text x="963.56" y="336" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="351" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Company</text>
  <text x="939.72" y="351" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="968.52" y="351" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="366" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">InvoiceDate</text>
  <text x="959.56" y="366" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">2026-11-30</text>
  <text x="1013.16" y="366" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <rect x="885" y="371" width="190" height="14" rx="3" fill="rgba(74,158,255,0.16)" stroke="rgba(0,0,0,0)" strokeWidth="0"/>
  <text x="900" y="381" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">DueDate</text>
  <text x="939.72" y="381" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">2026-12-30</text>
  <text x="993.32" y="381" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="396" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">BuyerRef</text>
  <text x="944.68" y="396" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">PO-7781</text>
  <text x="983.4" y="396" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="411" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Seller</text>
  <text x="910" y="426" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Name</text>
  <text x="934.84" y="426" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">Supplier SAS</text>
  <text x="910" y="441" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Siren</text>
  <text x="939.8" y="441" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="900" y="456" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Customer</text>
  <text x="910" y="471" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Name</text>
  <text x="934.84" y="471" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">ACME</text>
  <text x="890" y="486" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Line</text>
  <text x="914.84" y="486" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">× 2</text>
  <text x="900" y="501" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Description</text>
  <text x="959.56" y="501" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">Service A</text>
  <text x="900" y="516" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">OrderNumber</text>
  <text x="959.56" y="516" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">PO-7781</text>
  <text x="998.28" y="516" fill="#4ade80" fontSize="7.5" fontFamily="system-ui, sans-serif">· ✓</text>
  <text x="900" y="531" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Amount</text>
  <text x="934.76" y="531" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">600.00</text>
  <text x="890" y="546" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Vat</text>
  <text x="900" y="561" fill="#c4b5fd" fontSize="8" fontFamily="ui-monospace, monospace">Rate</text>
  <text x="924.84" y="561" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">20</text>
  <rect x="16" y="130" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rule set counter</text>
  <text x="26" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">required fields mapped; a filter</text>
  <text x="26" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">shows the missing ones</text>
  <path d="M206,152.0 L723.3000000000001,152.0 L723.3000000000001,136" fill="none" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="16" y="180" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Edit · Validate · Result</text>
  <text x="26" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each stage says where it stands</text>
  <line x1="206" y1="196.0" x2="240.0" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="16" y="300" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The mapping's groups</text>
  <text x="26" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">each with how much is mapped;</text>
  <text x="26" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens its fields</text>
  <line x1="206" y1="322.0" x2="246" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="1114" y="112" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Map with AI</text>
  <text x="1124" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">proposes paths from the sample:</text>
  <text x="1124" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ticked, accepted, then saved</text>
  <line x1="1114" y1="134.0" x2="1068" y2="127" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="1114" y="330" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The sample's tree</text>
  <text x="1124" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click writes the path into the</text>
  <text x="1124" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">field picked; ✓ = already used</text>
  <line x1="1114" y1="352.0" x2="1080" y2="378" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="350" y="618" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="360" y="633" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What the path reads</text>
  <text x="360" y="646" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">on the sample, under each field —</text>
  <text x="360" y="658" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the first of n when it repeats</text>
  <line x1="460.0" y1="618" x2="730" y2="571" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
  <rect x="690" y="618" width="230" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="700" y="633" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ƒx: the value part by part</text>
  <text x="700" y="646" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">an element, a fixed text, a sum</text>
  <text x="700" y="658" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">of amounts — moved by dragging</text>
  <line x1="805.0" y1="618" x2="849" y2="555" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxe-arrow)"/>
</svg>

---

## What the editor does

A NomaUBL transform is just an XSLT file that derives `TAG_*` variables from the source XML; the rest of the work — namespaces, element ordering, EN 16931 conformance, French extensions — is delegated to a shared `ubl-template.xsl` provided by NomaUBL. Customising a transform therefore boils down to **mapping XML paths to TAG_ variables**, which the editor surfaces as a form.

<svg viewBox="0 0 1000 240" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="xsl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <marker id="xsl-arrow-purple" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#c084fc"/></marker>
    <linearGradient id="xsl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/><stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="xsl-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
    <linearGradient id="xsl-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="xsl-g-purple" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#c084fc" stopOpacity="0.16"/><stop offset="100%" stopColor="#c084fc" stopOpacity="0.04"/></linearGradient>
  </defs>
  <rect x="20" y="100" width="170" height="80" rx="12" fill="url(#xsl-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="105" y="130" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Source XML</text>
  <text x="105" y="150" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">JDE / SAP / NS</text>
  <text x="105" y="166" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">custom ERP output</text>
  <rect x="220" y="20" width="170" height="60" rx="10" fill="url(#xsl-g-purple)" stroke="#c084fc" strokeWidth="1.3" strokeDasharray="4 3"/>
  <text x="305" y="44" fill="#c084fc" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📑 Sample PDF</text>
  <text x="305" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">(optional)</text>
  <rect x="220" y="100" width="200" height="80" rx="12" fill="url(#xsl-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="320" y="130" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">✏️ XSL Editor</text>
  <text x="320" y="152" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">Edit · Validate · Result</text>
  <rect x="450" y="100" width="200" height="80" rx="12" fill="url(#xsl-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="550" y="130" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">📜 Custom XSLT</text>
  <text x="550" y="150" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">TAG_* variables</text>
  <text x="550" y="166" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">+ ubl-template.xsl</text>
  <rect x="680" y="100" width="200" height="80" rx="12" fill="url(#xsl-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="780" y="124" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 UBL 2.1</text>
  <text x="780" y="143" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">EN 16931 / Factur-X</text>
  <text x="780" y="159" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">extended-ctc-fr</text>
  <rect x="910" y="100" width="80" height="80" rx="12" fill="url(#xsl-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="950" y="134" fill="currentColor" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📡 PA</text>
  <text x="950" y="152" fill="currentColor" fontSize="9" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">Plateforme</text>
  <text x="950" y="166" fill="currentColor" fontSize="9" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">Agréée</text>
  <line x1="190" y1="140" x2="220" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="205" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Load</text>
  <path d="M 305 80 L 305 100" stroke="#c084fc" strokeWidth="1.3" strokeDasharray="3 3" markerEnd="url(#xsl-arrow-purple)"/>
  <text x="365" y="92" fontSize="9" fill="#c084fc" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">Map with AI</text>
  <line x1="420" y1="140" x2="450" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="435" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Save</text>
  <line x1="650" y1="140" x2="680" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="665" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Run</text>
  <line x1="880" y1="140" x2="910" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="895" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Submit</text>
</svg>

The editor never edits the UBL output directly — that would mean re-implementing EN 16931 every time. Instead, it edits the **mapping** that the UBL template will read; the template stays untouched.

---

## Toolbar \{#toolbar\}

**Discard** and **Save** sit in the page header; a mapping changed and not saved is marked, and opening another mapping or leaving the page asks first. The bar below holds:

| Element | Description |
|---|---|
| **Mapping** | The stylesheet edited, among the `.xsl` files of NomaUBL's stylesheet folder (*e-invoicing › UBL XSLT* in the settings). The shared files `ubl-common.xsl`, `ubl-template.xsl` and `ubl-defaults.xsl` are not offered — they hold the core UBL plumbing. |
| **+ New transform** | A new mapping started from NomaUBL's template — see [New transform](#new-transform). |
| **Sample** | Loads a sample of the documents the mapping reads — see [Sample and Processed as](#sample). |

Once a sample is loaded, a second row adds **Processed as** (the document whose processing the check reproduces), the **Rule set** with its *Required m / n mapped*, and **Map with AI**. The three stages — **Edit**, **Validate**, **Result** — each say where they stand (*changed, not saved*, *not run yet*, *m missing · e errors · w warnings*, *invoice n · number*).

---

## Edit \{#edit\}

The **Edit** stage shows the mapping in three columns:

- the mapping's **groups** on the left, each with how much of it is mapped (*m of n mapped*);
- the picked group's **fields** in the middle: what each holds, its business term (BT), its path, and what that path reads on the sample — *the first of n* when it repeats, *reads nothing in the sample* when it finds nothing;
- the **sample's tree** on the right: a click writes its path into the field picked; outside the field's group the path goes up with `../`, an element repeated under it is taken with `//`; a path a field already uses is marked ✓.

*Find a field, a BT, a path…* narrows the fields. **Fields** or **Stylesheet** switches between the form and the whole stylesheet in the code editor — see [Stylesheet](#stylesheet).

### Fields and their values \{#variable-mapping\}

A NomaUBL transform is a set of `TAG_*` variables; each field of the form is one of them. Its value is a path of the source, an expression or a constant (see [Combining and matching source values](#combining-and-matching-source-values)).

**ƒx** beside a field opens its value **part by part** (*The value, part by part*): an element (**+ element**), a fixed text (**+ text**), a sum of amounts (**+ sum of amounts**), joined as NomaUBL joins them — two elements side by side by a space, a text between them replacing it —, each part saying what it reads on the sample, moved by dragging. A click in the sample fills the part picked or adds an element. A value NomaUBL would read as one piece rather than as its parts is flagged (*NomaUBL reads this value as one piece*), and written again as its parts by ƒx. A quote, `<` and `&` cannot be written in a value.

Repeating values — identifiers with their scheme, attachments, item properties, classifications, custom extension fields, notes — are **structured values** edited as cards (*n of m used*), each with its conditions (*Only when*, see [Emit conditions](#emit-conditions)).

#### Rule sets \{#rule-sets\}

The **Rule set** of the second row — a [rule set](./rule-sets.md): *EN 16931 basic*, *EN 16931* or *France extended (CTC)* — says *Required m / n mapped* (and how many the UBL defaults fill) and gives each field its status: **required**, **conditional**, **optional**, **by default** (filled by the UBL defaults), **outside the set**. Picking another set changes nothing in the file: it previews the mapping under that set.

| Control | Effect |
|---|---|
| **All** / **Required and conditional** / **Missing required** | Narrow the form to the fields the set requires, or to the required ones still without a source. |
| **Show fields outside the set** | Shows the fields the set does not know, hidden by default — the French extension fields appear only under the extended set. |
| *m of n mapped*, per group | The required fields with a source, a constant or a UBL default. |

The [Validate](#validate) stage checks the mapping against the set.

#### Sections

The form is organised by UBL document area. Each section appears only when at least one of its `TAG_*` variables is present in the loaded XSLT — sections are not shown if the underlying template has no slot for them.

##### Header and references \{#sections-header\}

| Section | UBL area | Notable variables |
|---|---|---|
| **Document Root** | Invoice group element name | `TAG_ROOT` — the XML element wrapping a single invoice. |
| **Custom Extension Fields** | `ext:UBLExtensions` | Escape hatch for data with no EN 16931 home — see [Custom Extension Fields](#custom-extension-fields) below. |
| **Invoice Header** | BT-1, BT-2, BT-3, BT-9, BT-10, BT-12, BT-13, BT-14, BT-19 | Document number, dates, references. The order reference carries both the buyer's purchase order (BT-13) and the seller's **sales order reference** (BT-14, `cac:OrderReference/cbc:SalesOrderID`) with its own reference date — set the two side by side, each from a source field. The **despatch advice** (BT-16, `cac:DespatchDocumentReference`) is mapped with `TAG_DESPATCH_REF` and `TAG_DESPATCH_DATE`, the date being emitted only with a reference. |
| **Billing References** | BT-11, BT-14 to BT-18, BT-122 to BT-124 | Project, contract, dispatch, supporting documents. UBL 2.1 has no project reference element on a credit note: there, the project reference (BT-11) is emitted as an additional document reference of type `50`, as the EN 16931 binding prescribes — invoices keep `cac:ProjectReference`. The invoice window and the PDF read both forms. |
| **Preceding Invoices — repeating** *(BG-3, 0..n)* | BT-25, BT-26 | Iterates a repeating source group and emits one `cac:BillingReference` per prior invoice (each with an optional issue date), alongside the single BT-25/BT-26 reference already handled in *Billing References*. |
| **Supporting Documents** *(BG-24 · BT-122 / BT-123 / BT-125)* | `cac:AdditionalDocumentReference` | Supporting-document references — a reference (BT-122) with an optional description (BT-123), and optionally an embedded file (BT-125) carried as base64 in the source spool. Up to four per invoice. See [Supporting documents](#supporting-documents) below. |
| **Invoiced Object Identifiers** *(BT-18)* | `cac:AdditionalDocumentReference` *(DocumentTypeCode 130)* | Up to four identifiers of the object the invoice relates to (subscription, meter, asset…), each with a scheme from the *document-reference-codes* list. See [Invoiced object identifiers](#invoiced-object-identifiers) below. |

##### Parties, delivery and payment \{#sections-parties\}

| Section | UBL area | Notable variables |
|---|---|---|
| **Seller / Supplier** | BT-27 to BT-43 | Seller party identification, address, contact — plus, in the *Seller Identifiers* panel, up to four extra identifiers with a scheme (BT-29), each a source field + a code from the *Scheme IDs* list. The variable *Seller additional legal information (full text)* (`TAG_SUPPLIER_LEGAL_FORM`, BT-33) gives the document its own legal information, ahead of the company's text set in [Supplier Companies](./ubl-defaults/suppliers-companies.md#legal-information). |
| **Buyer / Customer** | BT-44 to BT-58, BT-163 | Buyer party identification, address, contact — plus, in the *Buyer Identifiers* panel, up to four extra identifiers with a scheme (BT-46), each a source field + a code from the *Scheme IDs* list. |
| **Buyer agent** *(EXT-FR-FE-BG-01)* | EXT-FR-FE-03 to EXT-FR-FE-25 | Party acting for the buyer: trading and legal name (an empty legal name takes the trading name), SIREN, VAT number, electronic address (scheme `0225` by default, as for the seller and buyer), role code, full address and contact; up to four more identifiers with their scheme in *Agent identifiers (0..n)*. The block is written as soon as a name, SIREN, VAT number, electronic address or identifier resolves. |
| **Delivery** | BT-70 to BT-80 | Delivery date and address. |
| **Payment** | BT-20, BT-81 to BT-91 | Means, IBAN, BIC, mandate, terms. |
| **Payer / Direct-debit mandate** *(EXT-FR-FE-BG-02)* | BT-89, BT-91 | SEPA direct-debit payer — the debtor party plus the mandate reference (BT-89) and debited account IBAN (BT-91). See [Payer / direct-debit mandate](#payer-mandate) below. |
| **VAT** | BT-110, BT-116 to BT-121 | VAT breakdown rows — see [scoping](#scoping) below. |

##### Invoice lines \{#sections-lines\}

| Section | UBL area | Notable variables |
|---|---|---|
| **Invoice Lines** | BT-126 to BT-161 | Line item details, including the per-line country of origin (BT-159), commodity classification (BT-158, a repeatable group of up to four codes), classification scheme version (BT-158-2), the **standard item identifier** (BT-157, `cac:Item/cac:StandardItemIdentification/cbc:ID`) — a registered code such as a GTIN, its value from a source field and its scheme picked from the ISO 6523 list (e.g. `0160` for GTIN), and the **gross price** (`TAG_LINE_GROSS_PRICE` → BT-148) with the **price base quantity** (`TAG_LINE_PRICE_BASE_QTY` → BT-149). A spool carrying gross + discount maps both and the net price is derived as gross − discount; a spool carrying net + discount emits its gross as net + discount; a spool carrying net + gross but no discount amount — the usual JDE spool — gets the price discount (BT-147) derived as gross − net, with the gross as base (no discount when the gross is not above the net). Line fields are grouped by theme (identification, quantities, prices, VAT, references, classification) — see [scoping](#scoping) below. Line numbers (BT-126) run on continuously across delivery groups, so they stay unique within the invoice. The line's **despatch advice** (EXT-FR-FE-BG-07, `cac:DespatchLineReference`) takes `TAG_LINE_DESPATCH_REF` (EXT-FR-FE-140), `TAG_LINE_DESPATCH_DATE` (EXT-FR-FE-201) and `TAG_LINE_DESPATCH_LINE_ID` — the despatch line number, the invoice line number when empty. |
| **Item Properties** *(BG-32)* | BG-32 | Repeating product attributes attached to a line. |

##### Allowances and charges \{#sections-allowances-charges\}

| Section | UBL area | Notable variables |
|---|---|---|
| **Document Allowances/Charges** *(BG-20 / BG-21)* | BT-92 to BT-98, BT-99 to BT-105 | Document-level discounts and charges. *Repeating AC element within invoice* gives the repeated source element (empty or `.`: one allowance or charge read from the invoice itself); then the *Charge indicator* (`true` / `1` / `Y` = charge, not mapped = allowance), *reason code* and *reason text*, *amount* (absolute value), *base amount*, *percentage*, *VAT rate* and *VAT category* (empty: those of the document). With a percentage between 0 and 100, a missing amount is derived from the base, or a missing base from the amount; a zero amount writes nothing. Codes and texts follow the [Allowances / Charges](./ubl-defaults/allowances-charges.md) defaults. The totals follow: allowance total (BT-107), charge total (BT-108) and sum of lines (BT-106 = BT-109 + allowances − charges). |
| **Line Allowances/Charges** *(BG-27 / BG-28)* | BG-27 / BG-28 | Per-line discount or charge. Point the *Item AC* TAG at `.` (or leave it empty) when the allowance fields sit directly on the invoice line with no wrapper element — the framework then iterates the line itself. When the source carries only the percentage, the amount and base are derived from the line net amount; percentage + base derives the amount, percentage + amount derives the base. Each field appears only when the stylesheet declares its variable, so an older stylesheet may show fewer of them. |

##### References and notes \{#sections-references-notes\}

| Section | UBL area | Notable variables |
|---|---|---|
| **Line Document References** *(BT-128, BT-132)* | BT-128, BT-132, EXT-FR-FE-135, EXT-FR-FE-144 | Per-line document references — supporting documents (BT-128, UNTDID 1153 scheme) and three order references in the same `cac:OrderLineReference` group (EXT-FR-FE-BG-09, placed between InvoicePeriod and DocumentReference per the UBL 2.1 sequence): `TAG_LINE_ORDER_REF` → *Customer Order Reference*, the buyer's order number (EXT-FR-FE-135, `cac:OrderReference/cbc:ID`) that the PDF groups lines on; `TAG_LINE_SALES_ORDER_REF` → *Sales order*, the seller's order number (EXT-FR-FE-144, `cbc:SalesOrderID`); `TAG_LINE_ORDER_LINE_REF` → *Order line reference*, the line number inside the buyer's order (BT-132, `cbc:LineID`). When only the seller's order number is mapped, the mandatory order ID falls back to the header purchase order (BT-13). |
| **Line Preceding Invoice** *(EXT-FR-FE-136)* | Line-level `cac:BillingReference` | Reference to a prior invoice at the line level — useful for line-level credits. Emits `cac:BillingReference / cac:InvoiceDocumentReference / cbc:ID` (with an optional issue date) inside the line, at the correct schema position. |
| **Line Delivery** *(EXT-FR-FE-BG-10)* | French extension | Per-line delivery group. |
| **Line Notes** *(BT-127)* | BT-127 | Free-text notes attached to a line. |
| **Invoice Notes** *(BT-22)* | BT-22 | Document-level free-text notes. |
| **Loop Notes** | BT-22 | Repeating note groups at document level. |

##### Field display and coverage \{#sections-field-display\}

Each field shows the human-readable description of the BT, the BT code as a badge, the current value (an XML path or expression) and what it reads on the sample; the [sample's tree](#xml-browser-drawer) on the right writes a path into it.

:::info[Full field coverage]
The field reference lists every Business Group and Business Term that the extended Schematron (BR-FR / CTC-FR 1.3.1) checks and the editor can map — BG-3 through BG-32 and the Business Terms they wrap (preceding invoice BT-25/26, VAT accounting currency BT-6 / BT-111, tax point date BT-7, seller tax registration BT-32, buyer / deliver-to country subdivisions BT-54 / BT-79, buyer contact BT-56, deliver-to location BT-71, card PAN BT-87, invoiced-quantity unit BT-130, line charge base + reason BT-142/145, deliver-to address line 3 BT-165, and more). What you can map here matches exactly what the [validator](./validate.md) checks.
:::

:::info[More mappable fields]
The editor offers a **Buyer trading name** mapping (BT-45 → `cac:PartyName/cbc:Name` on the customer party, mirroring the seller trading name BT-28), and three document-totals mappings — **Sum of charges** (BT-108), **Amount already paid** (BT-113) and **Rounding amount** (BT-114). When a prepaid or rounding amount is mapped, the amount due (BT-115) is computed as *total with VAT − prepaid + rounding*. A mapping added to a template always shows in its section, even when the built-in field list didn't include it.
:::

#### Combining and matching source values

A `TAG_*` select isn't limited to a single XML path:

- **Concatenation (`+`).** Glue several source tags into one UBL value with a ` + ` operator — `'FirstName + LastName'` joins them with a single space, `'First + ", " + Last'` sets a custom joiner, and quoted literals are emitted verbatim. No more XSL preprocessing step when a UBL field combines several source columns.
- **Conditional value list.** The `cond_value` argument of the `ubl:emit-item-prop` / `ubl:emit-note` helpers accepts a single value (as before) or a comma-separated whitelist — `'KWH,M3,LTR'` matches when the source value is any of the three. Whitespace around each item is trimmed.
- **Parent axis (`..`).** A path may step up to the parent element: `../FIELD` reaches a sibling of the current line element, `../../FIELD/Sub` two levels up. It unblocks source XML that nests line items under a parent element which also carries the line-level references (for example the referenced customer order, BT-132); paths without `..` resolve exactly as before.
- **Constant values (backticks).** A value wrapped in backticks — for example `` `EDI` `` — is written as a fixed constant instead of being read from the source. Works on every mapping variable as well as custom extension fields, notes and item properties — e.g. `TAG_COMPANY_CODE` = `` `00009` `` gives a single-company source its company in the UBL number and the seller block. Constants and fields can be joined with ` + ` (`` `Ref-` + DocNumber ``).
- **The document itself (`.`).** A repeating-group variable (`TAG_VAT_LINE`, `TAG_LINE_ITEM`…) can point at the document with `.` — for a flat source whose single VAT recap is printed on the document rather than in a group.
- **Element paths in conditions.** In the pipe-separated specs for custom extension fields, notes and item properties, the **condition** and **non-empty** columns accept a slash path — e.g. `Facture_Entete_S4/CLI_TYPE_ID242` — in addition to a plain element name, needed when the source field sits below an intermediate group. Plain names behave exactly as before, so existing templates are unaffected; the value column already accepted paths.
- **Sum (`sum(a, b, …)`).** Adds the amounts found at several paths — `sum(Vat/Amount)` totals every VAT amount of the block, `sum(Net, Charges)` adds two fields.
- **Anywhere (`//Field`).** Finds a field anywhere in the invoice block, whatever its depth — `//OrderNumber`.
- **Line break (`"\n"`).** In a concatenation, `"\n"` inserts a line break — `Terms1 + "\n" + Terms2` for payment terms printed on two lines.

The **Document Root** section recalls these syntaxes above its fields: *Paths: element, parent/element, ../element, //element (anywhere), sum(a, b), a + " " + b, "\n" line break*. Existing mappings produce the same output as before.

#### Emit conditions \{#emit-conditions\}

A custom extension field, an item property or a note — document or line — can be written only when the source matches a condition. The condition cell holds the element tested (a name or a slash path), an operator button and the value:

| Operator | Row written when |
|---|---|
| `=` *(default)* | The element's value is one of the listed values (comma-separated: `KWH,M3,LTR`). |
| `≠` | The element's value is none of the listed values. An absent or empty element counts as different. With no value, `≠` means "element not empty". |

A click on the button switches between `=` and `≠` (*equal to — click for different from*). **+ condition** adds a condition, each with its own `=` / `≠`; the row is written when **all** of them hold. For an "either case" rule — this value, or that other element — write two rows for the same target, each with its own conditions.

Example: an item property written only for the lines whose `LineType` is neither `RI` nor `RM` and whose `Country` is `FR` — first condition `LineType` `≠` `RI,RM`, second condition `Country` `=` `FR`.

A card's conditions read *Only when*: the **Element**, the operator and the **Value(s), comma-separated**; *Only when not empty* names an element that must hold a value.

#### Scoping

`TAG_ROOT`, `TAG_VAT_LINE` and `TAG_LINE_ITEM` are **scope contexts**: every other variable below them resolves *relative* to the path they define.

<svg viewBox="0 0 1000 460" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="xsl-sc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
    <marker id="xsl-sc-arrow-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
    <linearGradient id="xsl-sc-g-slate" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/><stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/></linearGradient>
    <linearGradient id="xsl-sc-g-blue-strong" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.28"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.08"/></linearGradient>
  </defs>
  <rect x="400" y="20" width="200" height="50" rx="10" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="500" y="50" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Document</text>
  <rect x="400" y="100" width="200" height="60" rx="10" fill="url(#xsl-sc-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="500" y="124" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_ROOT</text>
  <text x="500" y="143" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">e.g. Invoices</text>
  <line x1="500" y1="70" x2="500" y2="100" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-sc-arrow-blue)"/>
  <rect x="40" y="200" width="240" height="80" rx="10" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="226" fill="currentColor" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Header / Seller / Buyer</text>
  <text x="160" y="244" fill="currentColor" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Delivery / Payment / Notes</text>
  <text x="160" y="266" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.75">relative to TAG_ROOT</text>
  <rect x="320" y="200" width="240" height="80" rx="10" fill="url(#xsl-sc-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="440" y="228" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_VAT_LINE</text>
  <text x="440" y="252" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">e.g. Tax_Summary/Tax_Line</text>
  <rect x="600" y="200" width="240" height="80" rx="10" fill="url(#xsl-sc-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="720" y="228" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_LINE_ITEM</text>
  <text x="720" y="252" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">e.g. Lines_Group/Line_Item</text>
  <path d="M 500 160 L 500 180 L 160 180 L 160 200" stroke="#64748b" strokeWidth="1.4" fill="none" markerEnd="url(#xsl-sc-arrow)"/>
  <path d="M 500 160 L 500 180 L 440 180 L 440 200" stroke="#64748b" strokeWidth="1.4" fill="none" markerEnd="url(#xsl-sc-arrow)"/>
  <path d="M 500 160 L 500 180 L 720 180 L 720 200" stroke="#64748b" strokeWidth="1.4" fill="none" markerEnd="url(#xsl-sc-arrow)"/>
  <rect x="320" y="320" width="240" height="50" rx="9" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="440" y="340" fill="currentColor" fontSize="11" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_VAT_*</text>
  <text x="440" y="358" fill="currentColor" fontSize="9" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">relative to VAT line</text>
  <line x1="440" y1="280" x2="440" y2="320" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#xsl-sc-arrow)"/>
  <rect x="600" y="320" width="170" height="36" rx="8" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="615" y="335" fill="currentColor" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">TAG_LINE_*</text>
  <text x="755" y="335" fill="currentColor" fontSize="9" fontStyle="italic" textAnchor="end" fontFamily="system-ui, sans-serif" opacity="0.7">line scope</text>
  <text x="615" y="350" fill="currentColor" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif" opacity="0.7">core line fields</text>
  <rect x="600" y="362" width="170" height="22" rx="6" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1"/>
  <text x="685" y="377" fill="currentColor" fontSize="10" fontWeight="600" textAnchor="middle" fontFamily="system-ui, sans-serif">Item Properties (BG-32)</text>
  <rect x="600" y="388" width="170" height="22" rx="6" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1"/>
  <text x="685" y="403" fill="currentColor" fontSize="10" fontWeight="600" textAnchor="middle" fontFamily="system-ui, sans-serif">Allow. / Charges (BG-27/28)</text>
  <rect x="780" y="362" width="170" height="22" rx="6" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1"/>
  <text x="865" y="377" fill="currentColor" fontSize="10" fontWeight="600" textAnchor="middle" fontFamily="system-ui, sans-serif">Line Notes (BT-127)</text>
  <rect x="780" y="388" width="170" height="22" rx="6" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1"/>
  <text x="865" y="403" fill="currentColor" fontSize="10" fontWeight="600" textAnchor="middle" fontFamily="system-ui, sans-serif">Doc References (BT-128)</text>
  <line x1="720" y1="280" x2="720" y2="320" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#xsl-sc-arrow)"/>
  <line x1="685" y1="356" x2="685" y2="362" stroke="#94a3b8" strokeWidth="1"/>
  <line x1="685" y1="384" x2="685" y2="388" stroke="#94a3b8" strokeWidth="1"/>
  <path d="M 720 280 L 865 280 L 865 362" stroke="#64748b" strokeOpacity="0.55" strokeWidth="1.2" fill="none"/>
  <line x1="865" y1="384" x2="865" y2="388" stroke="#94a3b8" strokeWidth="1"/>
</svg>

A field inside a scope says where its path is read from (*writes into: field — read from Scope/*); a click in the sample's tree outside the scope writes the path with `../`.

#### The sample's tree \{#xml-browser-drawer\}

With a [sample](#sample) loaded, the right column lists every element of the sample with its value, filtered by a few letters (*Filter paths or values…*). Pick a field, then click an element: its path is written into the field, relative to the field's scope. A path a field already uses is marked ✓.

#### Custom Extension Fields \{#custom-extension-fields\}

For data a trading partner needs but that has no standard EN 16931 home — a routing method, a delivery-copy address, a partner identifier — the *Custom Extension Fields* section maps up to eight source values into a `ext:UBLExtensions` block at the top of the invoice. Each row carries:

| Field | Effect |
|---|---|
| **Element name** | The tag written inside `ext:ExtensionContent`. Emitted as a plain unprefixed element in the document's own namespace (no `xmlns`) — the shape certified platforms accept. |
| **Value** | A source path, an expression combining paths, a `{template}` call or a constant enclosed in backticks (see [Combining and matching source values](#combining-and-matching-source-values) above). |
| **Emit condition** | One or more [conditions](#emit-conditions), `=` or `≠`, as for item properties and notes — the row is omitted when they do not all hold. |

On the invoice, the [invoice editor](../application/invoicing.md) shows these fields in its *Extensions* section. Every configured field is emitted in its own `ext:UBLExtension` / `ext:ExtensionContent` block (UBL admits a single child element per extension content), and the whole block is skipped when no field resolves. Empty by default, so existing invoices are unchanged.

Data placed here sits **outside** the EN 16931 model — prefer the standard field when one exists (BT-19 accounting reference, BT-10 buyer reference…), and confirm with the receiving platform that it actually reads the extension.

#### Preceding invoices — repeating and line-level \{#preceding-invoices\}

For invoices that reference a **prior document** — typically a credit note pointing back at the invoice it corrects — two mappings sit alongside the single-shot BT-25 / BT-26 pair already documented in the *Billing References* section:

**Document-level, repeating (BG-3, 0..n).** The *Preceding Invoices — repeating* section iterates a repeating source group and emits one `cac:BillingReference` per prior invoice found. Two fields:

| Field | Effect |
|---|---|
| **Iterator TAG** | Path to the repeating group in the source XML (for example `Header/PriorInvoices/Item`). One `cac:BillingReference / cac:InvoiceDocumentReference / cbc:ID` is emitted per node the iterator matches. |
| **Issue date TAG** *(optional)* | Path (relative to the iterator) to the prior invoice's issue date. When present it lands in `cbc:IssueDate`. Leaving it empty emits the reference without a date. |

Both the repeating block and the single BT-25 / BT-26 reference can coexist — pick the one that matches the source shape, or use both when the source carries a headline reference plus a repeating list.

**Line-level (EXT-FR-FE-136).** Useful for line-level credits that back-reference a specific invoice line. A new mapping under the *Invoice Lines* section emits `cac:BillingReference / cac:InvoiceDocumentReference / cbc:ID` inside the line — with an optional issue date — at the correct schema position. On the generated PDF, a line whose billing reference carries the `INFORMATION` status — the sub-type marker of a zero-amount line — is printed as **Information line** rather than as a preceding-invoice reference.

The line-level XPath is checked by the [Extended-CTC-FR schematron](./validate.md) refreshed to the 30 June 2026 FNFE V1.4.0 publication, so the emitted structure lines up with what the PA expects.

#### Supporting documents \{#supporting-documents\}

The *Supporting Documents* section (group BG-24) attaches or references supporting documents on the UBL invoice — up to four per invoice. Each row maps:

| Field | Effect |
|---|---|
| **Reference** *(BT-122)* | The supporting-document reference (`cbc:ID`). Also used as the attachment qualifier when a file is embedded — a code from the platform's reference list (`PJA`, `RIB`, `BON_LIVRAISON`, …); blank defaults to `PJA` when a file is present. |
| **Description** *(BT-123)* | Literal text or a `{Field}` / `{Group/Field}` placeholder — e.g. `{DocNumber}`. Blank falls back to the reference. |
| **Base64 source path** *(optional, BT-125)* | The XML path that carries a base64 payload in the spool. Fill it to embed the file; leave it empty to keep the row as a **reference only**. |
| **Filename** | Filename for the embedded part — literal or a `{Field}` placeholder (e.g. `{DocNumber}.pdf`). |
| **MIME type** | The declared media type of the embedded file (`application/pdf`, `image/png`, …). |

Each row is emitted as a `cac:AdditionalDocumentReference` at the correct schema position. When the base64 path is set, the reference carries an inline `EmbeddedDocumentBinaryObject` (BT-125) — the file can come from a base64 field inside the spool, alongside the other attachment sources (external files on disk, the generated readable PDF). When it is left empty, the row emits just the reference (BT-122) and its description (BT-123) — so an invoice can point to a document without embedding it.

#### Invoiced object identifiers \{#invoiced-object-identifiers\}

The *Invoiced Object Identifiers* section records what the invoice **relates to** (BT-18) — a subscription, a meter, an asset, a contract line… — with up to four identifiers. Each row is a source value plus a **scheme** picked from the *document-reference-codes* list, and is emitted as a `cac:AdditionalDocumentReference` with `DocumentTypeCode` `130`. The identifier is also shown on the readable PDF's invoice block, labelled by its scheme.

#### Payer / direct-debit mandate \{#payer-mandate\}

For invoices settled by **SEPA direct debit**, the payer is not always the buyer — the *Payer / Direct-debit mandate* section maps the full debtor block (French extension group EXT-FR-FE-BG-02). It carries the payer party — trading and legal name, SIREN, VAT, address, contact, electronic address (scheme `0225` by default, as for the seller and buyer) and role — plus the two mandate fields:

| Field | Effect |
|---|---|
| **Mandate reference** *(BT-89)* | The SEPA mandate identifier, emitted as `cac:PaymentMeans/cac:PaymentMandate/cbc:ID`. |
| **Debited account (IBAN)** *(BT-91)* | The debtor account the amount is drawn from, emitted as `cac:PaymentMandate/cac:PayerFinancialAccount/cbc:ID`. |

Extra payer identifiers (0..n) go in the companion *Payer Identifiers* panel, each a source field plus a scheme from the *Scheme IDs* list. The whole block is emitted **only when a payer field is set**, so ordinary invoices are unchanged; when present, the readable PDF shows the payer and the debited account next to the payment details.

### Stylesheet \{#stylesheet\}

**Stylesheet** shows the whole file in the code editor, with XML syntax highlighting and line numbers. Use it when the form does not cover what is needed:

- Custom XPath expressions outside of TAG_ variables.
- Conditional logic via `<xsl:if>` / `<xsl:choose>`.
- Calling templates defined in `ubl-common.xsl`.
- Inspecting how the form's mappings end up serialised.

A value changed there is saved as typed. Saving writes only the values: a stylesheet aligned by hand keeps its spacing, and a save with no change leaves the file as it was.

---

## Sample and Processed as \{#sample\}

**Sample** offers four sources:

| Source | What is loaded |
|---|---|
| **An XML file of this computer** | Uploaded, read in the browser. |
| **A file on NomaUBL's server** | An XML picked in NomaUBL's own folders — see [NomaUBL's server files](../processing/document.md#server-files). |
| **A PDF, read with its document's rules** | A text PDF, or a JD Edwards PDF read by NomaUBL's converter with the manifest of the folder the document watches and its invoice key. The PDF also goes to [Map with AI](#ai-auto-map). |
| **A connector's answer** | The source call of a connector document, with its parameters: NomaUBL calls the connector as a run would and gives its answer as XML; nothing is processed or stored. |

One mapping may serve several documents, each with its own pre-transform, burst key and enrichment. **Processed as** names the document whose processing the check reproduces — by default the sample's own document, or the only one using the mapping; with several, the page asks to pick one. *— the mapping alone —* checks without a document. With a pre-transform, the paths picked and the values shown come from the sample after it (*XML read*).

A sample holding **several invoices** is cut as a run cuts it — by the document's burst key, else the mapping's root element — and Validate and Result take one invoice at a time (*Invoice n of N*).

---

## Validate and Result \{#validate\}

**Validate** runs NomaUBL's check on the values being edited, not yet saved: first the required fields of the rule set without a source, then — with a sample — the sample transformed and validated. With a document in *Processed as*, the check sees the invoice as a run of that document does: the invoice at the document's burst key, the document's pre-transform and its enrichment applied before the mapping, then the standard packs of the set and the document's own custom packs. A sample taken straight from a PDF or a full JD Edwards spool therefore gives the findings a run would give, no more. Nothing is written to the database and nothing is sent.

<svg viewBox="0 0 1320 698" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lxr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lxr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lxr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lxr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="612" rx="14" fill="url(#lxr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">XSL editor</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">How a document's XML becomes a UBL invoice: each UBL field read from a path of the source.</text>
  <rect x="969" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="999.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Discard</text>
  <rect x="1036" y="30" width="44" height="22" rx="5" fill="url(#lxr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1058.0" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <rect x="240" y="80" width="840" height="66" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mapping</text>
  <rect x="295.28" y="89" width="140" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.28" y="102.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="423.28" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="443.28" y="89" width="87" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="486.78" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New transform</text>
  <text x="544.28" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Sample</text>
  <rect x="582.52" y="89" width="92" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.52" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Another sample ▾</text>
  <rect x="680.52" y="91" width="164" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="688.52" y="102.5" fill="#4ade80" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">invoices_sample.xml · 67 paths</text>
  <rect x="850.52" y="89" width="20" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="860.52" y="102.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="252" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Processed as</text>
  <rect x="320.48" y="117" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="329.48" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices · no pre-transform</text>
  <text x="488.48" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="514.48" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Rule set</text>
  <rect x="562.8000000000001" y="117" width="90" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="571.8000000000001" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EN 16931</text>
  <text x="640.8000000000001" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="660.8000000000001" y="119" width="125" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="668.8000000000001" y="130.5" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <rect x="987" y="117" width="81" height="20" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.60)" strokeWidth="1"/>
  <text x="1027.5" y="130.5" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Map with AI</text>
  <rect x="240.0" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="172" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EDIT</text>
  <text x="250.0" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Required 13 / 13 mapped</text>
  <line x1="512.6666666666667" y1="179" x2="522.6666666666667" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxr-flow)"/>
  <rect x="524.6666666666667" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="534.6666666666667" y="172" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VALIDATE</text>
  <text x="534.6666666666667" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">valid — EN 16931</text>
  <text x="534.6666666666667" y="195" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">EN 16931</text>
  <line x1="797.3333333333335" y1="179" x2="807.3333333333335" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxr-flow)"/>
  <rect x="809.3333333333334" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(74,222,128,0.7)" strokeWidth="1.3"/>
  <text x="819.3333333333334" y="172" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RESULT</text>
  <text x="819.3333333333334" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoice 380 · F2026-10452</text>
  <rect x="240" y="212" width="840" height="400" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="231" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">THE UBL OF F2026-10452</text>
  <rect x="976" y="219" width="94" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1023.0" y="232.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Download the UBL</text>
  <rect x="889" y="219" width="79" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="890" y="220" width="47" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="913.5" y="232.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Invoice</text>
  <line x1="938" y1="223" x2="938" y2="235" stroke="#334155" strokeWidth="1"/>
  <text x="953.0" y="232.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML</text>
  <line x1="240" y1="246" x2="1080" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="256" width="560" height="346" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="266" y="276" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SELLER</text>
  <text x="266" y="291" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Supplier SAS</text>
  <text x="266" y="304" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 rue de la Paix · 75002 Paris · FR</text>
  <text x="266" y="317" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">SIREN 123456789 · TVA FR12123456789</text>
  <text x="794" y="284" fill="#e2e8f0" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">Invoice</text>
  <text x="794" y="300" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="end" fontFamily="ui-monospace, monospace">F2026-10452</text>
  <text x="794" y="313" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">type 380</text>
  <text x="794" y="325" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Issued 2026-11-30</text>
  <rect x="723.36" y="328" width="74.64" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="794" y="338" fill="#e2e8f0" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Due 2026-12-30</text>
  <text x="794" y="352" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="266" y="364" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">REFERENCES</text>
  <text x="266" y="378" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Buyer reference PO-7781</text>
  <text x="266" y="391" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Order PO-7781</text>
  <text x="266" y="404" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Contract CT-2026-04</text>
  <rect x="550" y="352" width="244" height="58" rx="6" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="560" y="366" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUYER</text>
  <text x="560" y="380" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="560" y="393" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">69002 Lyon · FR</text>
  <text x="560" y="405" fill="#cbd5e1" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN 987654321 · TVA FR45987654321</text>
  <text x="266" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="290" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ITEM</text>
  <text x="566" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">QTY</text>
  <text x="636" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">PRICE</text>
  <text x="650" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="794" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">NET</text>
  <line x1="266" y1="433" x2="794" y2="433" stroke="#94a3b8" strokeWidth="1"/>
  <text x="266" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="290" y="448" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Service A</text>
  <text x="338.84000000000003" y="448" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="566" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">2 C62</text>
  <text x="636" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">300.00</text>
  <text x="650" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">S 20 %</text>
  <text x="794" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600.00</text>
  <line x1="266" y1="455" x2="794" y2="455" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="468" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="290" y="468" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Service B</text>
  <text x="338.84000000000003" y="468" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A-200</text>
  <text x="566" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 C62</text>
  <text x="636" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600.00</text>
  <text x="650" y="468" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">S 20 %</text>
  <text x="794" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600.00</text>
  <line x1="266" y1="475" x2="794" y2="475" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="500" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VAT BREAKDOWN</text>
  <text x="266" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">CAT.</text>
  <text x="356" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">RATE</text>
  <text x="436" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">TAXABLE</text>
  <text x="496" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">VAT</text>
  <line x1="266" y1="521" x2="498" y2="521" stroke="#94a3b8" strokeWidth="1"/>
  <text x="266" y="535" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">S</text>
  <text x="356" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">20 %</text>
  <text x="436" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,200.00</text>
  <text x="496" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">240.00</text>
  <text x="266" y="562" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PAYMENT</text>
  <text x="266" y="576" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">(58) Payment at 30 days</text>
  <text x="266" y="589" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">FR76 3000 1007 9412 3456 7890 185</text>
  <text x="580" y="502" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Sum of lines</text>
  <text x="794" y="502" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,200.00</text>
  <text x="580" y="517" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Total without VAT</text>
  <text x="794" y="517" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,200.00</text>
  <text x="580" y="532" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">VAT</text>
  <text x="794" y="532" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">240.00</text>
  <text x="580" y="547" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Total with VAT</text>
  <text x="794" y="547" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1,440.00</text>
  <line x1="580" y1="557" x2="794" y2="557" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="580" y="572" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Amount due</text>
  <text x="794" y="572" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="end" fontFamily="ui-monospace, monospace">1,440.00 EUR</text>
  <rect x="820" y="256" width="250" height="346" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="274" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">BUSINESS TERMS · 91</text>
  <rect x="828" y="282" width="234" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="838" y="294.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Find a term, a value…</text>
  <text x="830" y="314" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-1</text>
  <text x="878" y="314" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">F2026-10452</text>
  <text x="878" y="326" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice number</text>
  <text x="830" y="347" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-2</text>
  <text x="878" y="347" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="878" y="359" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice issue date</text>
  <text x="830" y="380" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-3</text>
  <text x="878" y="380" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">380</text>
  <text x="878" y="392" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice type code</text>
  <text x="830" y="413" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-5</text>
  <text x="878" y="413" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="878" y="425" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Invoice currency code</text>
  <rect x="825" y="434" width="240" height="30" rx="5" fill="rgba(74,158,255,0.14)" stroke="rgba(0,0,0,0)" strokeWidth="0"/>
  <text x="830" y="446" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-9</text>
  <text x="878" y="446" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="878" y="458" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Due date</text>
  <text x="830" y="479" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-10</text>
  <text x="878" y="479" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">PO-7781</text>
  <text x="878" y="491" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Buyer reference</text>
  <text x="830" y="512" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-12</text>
  <text x="878" y="512" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">CT-2026-04</text>
  <text x="878" y="524" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Contract reference</text>
  <text x="830" y="545" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-13</text>
  <text x="878" y="545" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">PO-7781</text>
  <text x="878" y="557" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Purchase order reference</text>
  <text x="830" y="578" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-27</text>
  <text x="878" y="578" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Supplier SAS</text>
  <text x="878" y="590" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Seller name</text>
  <line x1="825" y1="448" x2="800" y2="335" stroke="#4a9eff" strokeWidth="1" strokeDasharray="3 3" opacity="0.8"/>
  <rect x="16" y="184" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="199" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Validate, then Result</text>
  <text x="26" y="212" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL's check on the values</text>
  <text x="26" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">being edited, not yet saved</text>
  <path d="M206,206.0 L564.6666666666667,206.0 L564.6666666666667,201" fill="none" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="16" y="290" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The UBL read as an invoice</text>
  <text x="26" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seller, dates, references, buyer,</text>
  <text x="26" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lines, VAT, payment, totals</text>
  <line x1="206" y1="312.0" x2="250" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice · XML · Download</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the same UBL as a sheet or as XML,</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">downloaded in one click</text>
  <line x1="1114" y1="192.0" x2="1070" y2="229" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="1114" y="290" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Business terms beside</text>
  <text x="1124" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">searchable; the check's findings</text>
  <text x="1124" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">first, in red</text>
  <line x1="1114" y1="312.0" x2="1070" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="1114" y="420" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A term clicked</text>
  <text x="1124" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">is outlined on the sheet</text>
  <line x1="1114" y1="436.0" x2="1070" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
  <rect x="550" y="646" width="230" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="560" y="661" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Totals as the UBL holds them</text>
  <text x="560" y="674" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the figures the check validates,</text>
  <text x="560" y="686" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">not recomputed</text>
  <line x1="665.0" y1="646" x2="640" y2="578" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxr-arrow)"/>
</svg>

Each finding carries its BT, the fields that feed it and what they read on the sample; **Open the field ›** goes back to Edit on it, outlined. *By group of the mapping* counts the findings per group, a click opening the group. When the values, the rule set or the sample change, the stage says so and offers **Run again**; a sample loaded while Validate or Result shows is checked at once.

**Result** shows the UBL the sample gives, **as an invoice** — seller, number and dates, references, buyer, lines, VAT and payment, totals, notes — with, beside it, the business terms the UBL holds, searchable, the check's findings first and in red; a term clicked is outlined on the sheet. The XML view (and *XML read*, the sample after the pre-transform) and **Download the UBL** are one click away.

Through the API: `POST /api/xsl/check` with `template` and `usePreTransformOf`.

---

## Map with AI \{#ai-auto-map\}

**Map with AI** reads the loaded sample (and its PDF, when it came from one) with the list of `TAG_*` variables, their BT / BG context and the format hints, and proposes paths. Nothing is applied directly: the proposals are listed per group (*this group n*, *In other groups*, *Structured values*), each tagged:

| Tag | Meaning |
|---|---|
| *new* | The field is empty: the path fills it. |
| *change* | The field reads something in the sample: the path changes it. |
| *replaces* | The field holds a value that reads nothing in the sample (a template default): the path replaces it. |
| *not in the sample* | The path reads nothing in the sample. |
| *expression* | A computed value, not a plain path. |

*Required after: m / n* says how many required fields would be mapped once the ticked proposals are applied, and *The AI's notes* gives its remarks. Tick the proposals to keep, then **Accept the n ticked**: they are merged into the form — check them, then **Save**.

For a sample read from a **PDF**, the AI can also propose **PDF fields to add to the document's rules** — values merged or missing in the converted XML, each with its rule (regular expression). **Add them and read the PDF again** saves them on the document as extraction fields, converts the PDF again and maps it again. The [PDF to XML](../processing/pdf-to-xml.md) page shows the result of those rules.

The AI is conservative — it omits any variable it is not confident about rather than guessing. Manual review remains necessary; the editor speeds up the work, it does not replace expertise.

---

## New transform \{#new-transform\}

**+ New transform** asks a name for the new mapping: it starts as a copy of NomaUBL's template `ubl-template.xsl`, in the stylesheet folder, and is opened at once — ready for mapping. Without a stylesheet folder in NomaUBL's settings, or without the template in it, the page says so.

---

## Access

- The predefined roles *E-invoicing developer* and *E-invoicing administrator* give the page; *Reader, every application* opens it and changes nothing.
- NomaUBL applies its own rights too, each call being made as the signed-in user: saving a stylesheet and creating one need the **XSL Editor** page or the *Settings access* feature of [Roles](../configuration/security/roles.md), checked by the server ([Rights checked by the server](../configuration/security/roles.md#server-checks)). The editor reaches only the environment's folders and the folders its settings name, and writes only stylesheets and data files (`xsl`, `xslt`, `xml`, `sch`, `json`, `txt`, `csv`).

---

## Tips & best practices

- **Start with Map with AI on a representative sample.** It usually covers 70–90% of the mapping in one pass; the remaining work is review and edge cases.
- **Load a sample before mapping.** Each field then says what it reads, and a click in the sample's tree writes the path without a typo.
- **Pick Processed as.** When one mapping serves several documents, check it as each of them: their pre-transforms, burst keys, enrichments and rule sets differ.
- **Validate before saving.** The Validate stage checks the values being edited; Save afterwards.
- **Set TAG_ROOT, TAG_VAT_LINE and TAG_LINE_ITEM first.** All other fields resolve relative to those scopes; setting them first makes every subsequent picker correctly scoped.
- **One transform per source layout.** Different source systems — or different document types from the same system — usually warrant their own `.xsl`. Use **+ New transform** to bootstrap rather than copy-paste in the file system.
- **Do not edit the shared files.** `ubl-common.xsl`, `ubl-template.xsl` and `ubl-defaults.xsl` are left out of the **Mapping** list for a reason: changes there break every transform and may not survive a NomaUBL upgrade.
- **Use Stylesheet for what the form does not cover.** Conditional logic, custom XPath, named templates — the code editor gives the full power of XSLT alongside the form's mappings.
- **Try the whole chain on real files.** [Processing → Validate only](./validate.md) with *A source XML* runs the transformation and the Schematron rules on a whole file, invoice by invoice.
