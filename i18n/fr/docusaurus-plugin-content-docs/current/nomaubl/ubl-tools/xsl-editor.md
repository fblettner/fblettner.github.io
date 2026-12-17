---
title: Éditeur XSL
description: "Éditeur XSL de NomaUBL : mapper les champs d'un spool XML source vers les termes métier UBL 2.1 (codes BT) sur un exemple — sans rédiger de XSLT à la main —, valider le mapping comme le ferait un traitement du document et lire l'UBL produit sous forme de facture. Mapping assisté par IA inclus."
keywords: [NomaUBL, XSL, XSLT, éditeur, UBL, mapping, BT, BG, EN 16931, IA, auto-map, JD Edwards, SAP, NetSuite, ERP personnalisé, ubl-template, TAG_ROOT, TAG_VAT_LINE, TAG_LINE_ITEM]
---

# Éditeur XSL

L'**Éditeur XSL** est l'outil central de NomaUBL pour le mapping source → UBL. Il transforme la rédaction d'une transformation UBL — un travail habituellement long — en un **mapping par formulaire** entre les champs d'un spool XML source et les termes métier (codes BT) d'une facture UBL 2.1.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé. Le même éditeur s'applique à tout spool XML bien formé qui transporte des données de facture.

Accès : **Paramétrage → Documents → Éditeur XSL**. L'éditeur travaille en trois étapes — **Modifier**, **Valider**, **Résultat** — sur un exemple des documents lus par le mapping.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 670" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lxef-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lxef-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lxef-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lxef-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="584" rx="14" fill="url(#lxef-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur XSL</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment le XML d'un document devient une facture UBL : chaque champ UBL lu depuis un chemin de la source.</text>
  <rect x="930" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="960.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#lxef-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="80" width="840" height="66" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mapping</text>
  <rect x="295.28" y="89" width="140" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.28" y="102.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="423.28" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="443.28" y="89" width="135" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="510.78" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle transformation</text>
  <text x="592.28" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Exemple</text>
  <rect x="635.56" y="89" width="101" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="686.06" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Un autre exemple ▾</text>
  <rect x="742.56" y="91" width="174" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="750.56" y="102.5" fill="#4ade80" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">invoices_sample.xml · 67 chemins</text>
  <rect x="922.56" y="89" width="20" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.56" y="102.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="252" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Traité comme</text>
  <rect x="320.48" y="117" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="329.48" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices · sans pré-transformation</text>
  <text x="488.48" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="514.48" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Jeu de règles</text>
  <rect x="588.0" y="117" width="90" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597.0" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EN 16931</text>
  <text x="666.0" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="686.0" y="119" width="163" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="694.0" y="130.5" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Obligatoires 13 / 13 renseignés</text>
  <rect x="963" y="117" width="105" height="20" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.60)" strokeWidth="1"/>
  <text x="1015.5" y="130.5" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Mapper avec l'IA</text>
  <rect x="240.0" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="250.0" y="172" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MODIFIER</text>
  <text x="250.0" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Obligatoires 13 / 13 renseignés</text>
  <line x1="512.6666666666667" y1="179" x2="522.6666666666667" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxef-flow)"/>
  <rect x="524.6666666666667" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="534.6666666666667" y="172" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VALIDER</text>
  <text x="534.6666666666667" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">pas encore lancé</text>
  <text x="534.6666666666667" y="195" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">EN 16931</text>
  <line x1="797.3333333333335" y1="179" x2="807.3333333333335" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxef-flow)"/>
  <rect x="809.3333333333334" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="819.3333333333334" y="172" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="819.3333333333334" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="240" y="212" width="178" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="220" width="162" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="233.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Chercher un champ, un BT, un chemin…</text>
  <rect x="246" y="248" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="261" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Document Root</text>
  <text x="254" y="273" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">1 sur 1 renseignés</text>
  <rect x="386" y="256" width="18" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="395.0" y="266.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <rect x="246" y="284" width="166" height="32" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="254" y="297" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="254" y="309" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 sur 20 renseignés</text>
  <rect x="246" y="320" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="333" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Billing References</text>
  <text x="254" y="345" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">2 sur 5 renseignés</text>
  <rect x="246" y="356" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="369" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Seller / Supplier</text>
  <text x="254" y="381" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 sur 17 renseignés</text>
  <rect x="246" y="392" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="405" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Buyer / Customer</text>
  <text x="254" y="417" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">10 sur 18 renseignés</text>
  <rect x="246" y="428" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="441" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Delivery</text>
  <text x="254" y="453" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">6 sur 11 renseignés</text>
  <rect x="246" y="464" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="477" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="254" y="489" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">4 sur 6 renseignés</text>
  <rect x="246" y="500" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="513" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="254" y="525" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">9 sur 14 renseignés</text>
  <rect x="246" y="536" width="166" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="549" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">VAT Breakdown</text>
  <text x="254" y="561" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">5 sur 5 renseignés</text>
  <rect x="386" y="544" width="18" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="395.0" y="554.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <rect x="426" y="212" width="446" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="438" y="231" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">INVOICE HEADER</text>
  <rect x="737" y="219" width="125" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="738" y="220" width="38" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="757.0" y="232.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Champs</text>
  <line x1="777" y1="223" x2="777" y2="235" stroke="#334155" strokeWidth="1"/>
  <text x="819.5" y="232.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Feuille de style</text>
  <text x="729" y="232" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">12 sur 20 renseignés</text>
  <line x1="426" y1="246" x2="872" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <rect x="436" y="254" width="286" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="437" y="255" width="29" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="451.5" y="267.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <line x1="467" y1="258" x2="467" y2="270" stroke="#334155" strokeWidth="1"/>
  <text x="538.5" y="267.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Obligatoires et conditionnels</text>
  <line x1="610" y1="258" x2="610" y2="270" stroke="#334155" strokeWidth="1"/>
  <text x="666.0" y="267.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Obligatoires manquants</text>
  <rect x="438" y="283" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="455" y="292" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Montrer les champs hors du jeu</text>
  <text x="438" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Invoice document number</text>
  <rect x="553.48" y="307" width="34" height="13" rx="6.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="570.48" y="316.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">BT-1</text>
  <rect x="591.48" y="307" width="64" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="623.48" y="316.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">obligatoire</text>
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
  <rect x="562.92" y="353" width="64" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="594.92" y="362.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">obligatoire</text>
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
  <rect x="567.6800000000001" y="399" width="64" height="13" rx="6.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="599.6800000000001" y="408.7" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">obligatoire</text>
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
  <rect x="558.16" y="445" width="68" height="13" rx="6.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="592.16" y="454.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">conditionnel</text>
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
  <rect x="558.4" y="491" width="68" height="13" rx="6.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="592.4" y="500.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">conditionnel</text>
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
  <text x="670" y="567" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= PO-7781 · le premier de 2</text>
  <rect x="880" y="212" width="200" height="372" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="890" y="231" fill="#e2e8f0" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CHOISIR UN CHEMIN</text>
  <text x="1070" y="231" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">67 chemins</text>
  <line x1="880" y1="242" x2="1080" y2="242" stroke="#1f2937" strokeWidth="1"/>
  <rect x="888" y="250" width="184" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="898" y="263.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Filtrer chemins ou valeurs…</text>
  <text x="890" y="286" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">écrit dans : Payment due date</text>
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
  <text x="26" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Compteur du jeu de règles</text>
  <text x="26" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">obligatoires renseignés ; un filtre</text>
  <text x="26" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affiche ceux qui manquent</text>
  <path d="M206,152.0 L767.5,152.0 L767.5,136" fill="none" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
  <rect x="16" y="180" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier · Valider · Résultat</text>
  <text x="26" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque étape indique où elle en est</text>
  <line x1="206" y1="196.0" x2="240.0" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
  <rect x="16" y="300" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les groupes du mapping</text>
  <text x="26" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacun avec sa part renseignée ;</text>
  <text x="26" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre ses champs</text>
  <line x1="206" y1="322.0" x2="246" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
  <rect x="1114" y="112" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mapper avec l'IA</text>
  <text x="1124" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">propose des chemins tirés de</text>
  <text x="1124" y="152" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'exemple, à cocher puis accepter</text>
  <line x1="1114" y1="134.0" x2="1068" y2="127" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
  <rect x="1114" y="330" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'arbre de l'exemple</text>
  <text x="1124" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic écrit le chemin dans le</text>
  <text x="1124" y="370" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">champ choisi ; ✓ = déjà utilisé</text>
  <line x1="1114" y1="352.0" x2="1080" y2="378" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
  <rect x="350" y="618" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="360" y="633" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que lit le chemin</text>
  <text x="360" y="646" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'exemple, sous chaque champ —</text>
  <text x="360" y="658" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le premier de n s'il se répète</text>
  <line x1="460.0" y1="618" x2="730" y2="571" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
  <rect x="690" y="618" width="230" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="700" y="633" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ƒx : la valeur partie par partie</text>
  <text x="700" y="646" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un élément, un texte fixe, une somme</text>
  <text x="700" y="658" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">de montants — déplacés en glissant</text>
  <line x1="805.0" y1="618" x2="849" y2="555" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxef-arrow)"/>
</svg>

---

## Rôle de l'éditeur

Une transformation NomaUBL est un fichier XSLT qui dérive des variables `TAG_*` à partir du XML source ; tout le reste — espaces de noms, ordre des éléments, conformité EN 16931, extensions françaises — est délégué à un fichier `ubl-template.xsl` partagé fourni par NomaUBL. Personnaliser une transformation revient donc à **mapper des chemins XML vers les variables TAG_**, ce que l'éditeur propose sous forme de formulaire.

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
  <text x="105" y="130" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📄 Spool XML</text>
  <text x="105" y="150" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">JDE / SAP / NS</text>
  <text x="105" y="166" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">ERP personnalisé</text>
  <rect x="220" y="20" width="170" height="60" rx="10" fill="url(#xsl-g-purple)" stroke="#c084fc" strokeWidth="1.3" strokeDasharray="4 3"/>
  <text x="305" y="44" fill="#c084fc" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📑 Échantillon PDF</text>
  <text x="305" y="62" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">(facultatif)</text>
  <rect x="220" y="100" width="200" height="80" rx="12" fill="url(#xsl-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="320" y="130" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="system-ui, sans-serif">✏️ Éditeur XSL</text>
  <text x="320" y="152" fill="currentColor" fontSize="11" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">Formulaire de mapping</text>
  <rect x="450" y="100" width="200" height="80" rx="12" fill="url(#xsl-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="550" y="130" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">📜 XSLT personnalisé</text>
  <text x="550" y="150" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="ui-monospace, monospace" opacity="0.7">variables TAG_*</text>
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
  <text x="205" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Charger</text>
  <path d="M 305 80 L 305 100" stroke="#c084fc" strokeWidth="1.3" strokeDasharray="3 3" markerEnd="url(#xsl-arrow-purple)"/>
  <text x="365" y="92" fontSize="9" fill="#c084fc" textAnchor="start" fontFamily="ui-monospace, monospace" fontWeight="700">Mapper avec l’IA</text>
  <line x1="420" y1="140" x2="450" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="435" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Enregistrer</text>
  <line x1="650" y1="140" x2="680" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="665" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Exécuter</text>
  <line x1="880" y1="140" x2="910" y2="140" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-arrow)"/>
  <text x="895" y="133" fontSize="9" fill="#4a9eff" textAnchor="middle" fontFamily="ui-monospace, monospace" fontWeight="700">Dépôt</text>
</svg>

L'éditeur ne touche jamais directement à la sortie UBL — cela reviendrait à réimplémenter EN 16931 à chaque transformation. Il édite le **mapping** que le template UBL consommera ; le template, lui, reste inchangé.

---

## Barre d'outils \{#toolbar\}

**Annuler** et **Enregistrer** se trouvent dans l'en-tête de la page ; un mapping modifié et non enregistré est signalé, et ouvrir un autre mapping ou quitter la page demande confirmation. La barre en dessous propose :

| Élément | Description |
|---|---|
| **Mapping** | La feuille de style modifiée, parmi les fichiers `.xsl` du dossier des feuilles de style de NomaUBL (*e-invoicing › UBL XSLT* dans les paramètres). Les fichiers partagés `ubl-common.xsl`, `ubl-template.xsl` et `ubl-defaults.xsl` ne sont pas proposés : ils portent la mécanique UBL commune. |
| **+ Nouvelle transformation** | Un nouveau mapping créé à partir du modèle de NomaUBL — voir [Nouvelle transformation](#new-transform). |
| **Exemple** | Charge un exemple des documents lus par le mapping — voir [Exemple et « Traité comme »](#sample). |

Une fois l'exemple chargé, une seconde ligne ajoute **Traité comme** (le document dont le contrôle reproduit le traitement), le **Jeu de règles** avec son *Obligatoires m / n renseignés*, et **Mapper avec l'IA**. Les trois étapes — **Modifier**, **Valider**, **Résultat** — indiquent chacune où elles en sont (*modifié, non enregistré*, *pas encore lancé*, *m manquants · e erreurs · w avertissements*, *facture n · numéro*).

---

## Modifier \{#edit\}

L'étape **Modifier** présente le mapping sur trois colonnes :

- à gauche, les **groupes** du mapping, chacun avec sa part déjà renseignée (*m sur n renseignés*) ;
- au centre, les **champs** du groupe choisi : ce que contient chacun, son terme métier (BT), son chemin et ce que ce chemin lit dans l'exemple — *le premier de n* quand l'élément se répète, *ne lit rien dans l'exemple* quand il ne trouve rien ;
- à droite, l'**arbre de l'exemple** : un clic écrit son chemin dans le champ choisi ; hors du groupe du champ, le chemin remonte avec `../`, un élément répété en dessous est pris avec `//` ; un chemin déjà utilisé par un champ est marqué ✓.

*Chercher un champ, un BT, un chemin…* restreint les champs. **Champs** ou **Feuille de style** bascule entre le formulaire et la feuille de style entière dans l'éditeur de code — voir [Feuille de style](#stylesheet).

### Les champs et leurs valeurs \{#variable-mapping\}

Une transformation NomaUBL est un ensemble de variables `TAG_*` ; chaque champ du formulaire en est une. Sa valeur est un chemin de la source, une expression ou une constante (voir [Combiner et filtrer les valeurs source](#combining-and-matching-source-values)).

**ƒx**, à côté d'un champ, ouvre sa valeur **partie par partie** (*La valeur, partie par partie*) : un élément (**+ élément**), un texte fixe (**+ texte**), une somme de montants (**+ somme de montants**), assemblés comme NomaUBL les assemble — deux éléments côte à côte séparés par une espace, un texte placé entre eux la remplaçant —, chaque partie indiquant ce qu'elle lit dans l'exemple et se déplaçant par glisser-déposer. Un clic dans l'exemple renseigne la partie choisie ou ajoute un élément. Une valeur que NomaUBL lirait d'un seul tenant plutôt qu'en parties est signalée (*NomaUBL lit cette valeur d'un seul tenant*), et ƒx la réécrit en parties. Une apostrophe, `<` et `&` ne peuvent pas être écrits dans une valeur.

Les valeurs répétées — identifiants et leur schéma, pièces jointes, propriétés d'article, classifications, champs d'extension, notes — sont des **valeurs structurées** présentées en cartes (*n sur m utilisés*), chacune avec ses conditions (*Seulement si*, voir [Conditions d'émission](#emit-conditions)).

#### Jeux de règles \{#rule-sets\}

Le **Jeu de règles** de la seconde ligne — un [jeu de règles](./rule-sets.md) : *EN 16931 basique*, *EN 16931* ou *France étendu (CTC)* — affiche *Obligatoires m / n renseignés* (et combien en remplissent les valeurs UBL par défaut) et donne à chaque champ son statut : **obligatoire**, **conditionnel**, **facultatif**, **par défaut** (renseigné par les valeurs UBL par défaut), **hors du jeu**. Choisir un autre jeu ne modifie pas le fichier : le mapping est simplement présenté selon ce jeu.

| Contrôle | Effet |
|---|---|
| **Tous** / **Obligatoires et conditionnels** / **Obligatoires manquants** | Restreignent le formulaire aux champs exigés par le jeu, ou aux obligatoires encore sans source. |
| **Montrer les champs hors du jeu** | Affiche les champs que le jeu ne connaît pas, masqués par défaut — les champs de l'extension française n'apparaissent que sous le jeu étendu. |
| *m sur n renseignés*, par groupe | Les champs obligatoires dotés d'une source, d'une constante ou d'une valeur UBL par défaut. |

L'étape [Valider](#validate) contrôle le mapping selon le jeu.

#### Sections

Le formulaire est organisé par zone du document UBL. Chaque section n'apparaît que si au moins une de ses variables `TAG_*` est présente dans le XSLT chargé — les sections absentes du template sous-jacent ne sont pas affichées.

##### En-tête et références \{#sections-header\}

| Section | Zone UBL | Variables principales |
|---|---|---|
| **Document Root** | Élément racine de la facture | `TAG_ROOT` — l'élément XML englobant une facture. |
| **Custom Extension Fields** | `ext:UBLExtensions` | Issue de secours pour des données sans équivalent EN 16931 — voir [Champs d'extension](#custom-extension-fields) plus bas. |
| **Invoice Header** | BT-1, BT-2, BT-3, BT-9, BT-10, BT-12, BT-13, BT-14, BT-19 | Numéro, dates, références. La référence de commande porte à la fois le bon de commande de l'acheteur (BT-13) et la **référence de commande du vendeur** (BT-14, `cac:OrderReference/cbc:SalesOrderID`) avec sa propre date de référence — les deux se règlent côte à côte, chacun depuis un champ source. L'**avis d'expédition** (BT-16, `cac:DespatchDocumentReference`) se mappe avec `TAG_DESPATCH_REF` et `TAG_DESPATCH_DATE`, la date n'étant émise qu'avec une référence. |
| **Billing References** | BT-11, BT-14 à BT-18, BT-122 à BT-124 | Projet, contrat, expédition, justificatifs. UBL 2.1 ne prévoit pas de référence de projet sur un avoir : la référence de projet (BT-11) y est émise comme référence de document complémentaire de type `50`, comme le prévoit la correspondance EN 16931 — les factures gardent `cac:ProjectReference`. La fenêtre facture et le PDF lisent les deux formes. |
| **Preceding Invoices — répété** *(BG-3, 0..n)* | BT-25, BT-26 | Parcourt un groupe source répétitif et génère un `cac:BillingReference` par facture antérieure (avec une date d'émission facultative), en complément de la référence unique BT-25/BT-26 déjà gérée dans *Billing References*. |
| **Supporting Documents** *(BG-24 · BT-122 / BT-123 / BT-125)* | `cac:AdditionalDocumentReference` | Références de documents justificatifs — une référence (BT-122) avec une description facultative (BT-123), et éventuellement un fichier intégré (BT-125) encodé en base64 dans le spool source. Jusqu'à quatre par facture. Voir [Documents justificatifs](#supporting-documents) plus bas. |
| **Invoiced Object Identifiers** *(BT-18)* | `cac:AdditionalDocumentReference` *(DocumentTypeCode 130)* | Jusqu'à quatre identifiants de l'objet auquel se rapporte la facture (abonnement, compteur, actif…), chacun avec un schéma issu de la liste *document-reference-codes*. Voir [Identifiants d'objet facturé](#invoiced-object-identifiers) plus bas. |

##### Parties, livraison et paiement \{#sections-parties\}

| Section | Zone UBL | Variables principales |
|---|---|---|
| **Seller / Supplier** | BT-27 à BT-43 | Identification, adresse et contact du vendeur — plus, dans le panneau *Seller Identifiers*, jusqu'à quatre identifiants supplémentaires avec un schéma (BT-29), chacun un champ source + un code de la liste *Scheme IDs*. La variable *Seller additional legal information (full text)* (`TAG_SUPPLIER_LEGAL_FORM`, BT-33) donne au document ses propres mentions légales, prioritaires sur le texte de la société saisi dans [Sociétés fournisseur](./ubl-defaults/suppliers-companies.md#legal-information). |
| **Buyer / Customer** | BT-44 à BT-58, BT-163 | Identification, adresse et contact de l'acheteur — plus, dans le panneau *Buyer Identifiers*, jusqu'à quatre identifiants supplémentaires avec un schéma (BT-46), chacun un champ source + un code de la liste *Scheme IDs*. |
| **Buyer agent** *(EXT-FR-FE-BG-01)* | EXT-FR-FE-03 à EXT-FR-FE-25 | Tiers qui agit pour le compte de l'acheteur : nom commercial et raison sociale (une raison sociale vide reprend le nom commercial), SIREN, numéro de TVA, adresse électronique (schéma `0225` par défaut, comme pour le vendeur et l'acheteur), code de rôle, adresse complète et contact ; jusqu'à quatre identifiants supplémentaires avec leur schéma dans *Agent identifiers (0..n)*. Le bloc est écrit dès qu'un nom, un SIREN, un numéro de TVA, une adresse électronique ou un identifiant est renseigné. |
| **Delivery** | BT-70 à BT-80 | Date et adresse de livraison. |
| **Payment** | BT-20, BT-81 à BT-91 | Moyen, IBAN, BIC, mandat, conditions. |
| **Payer / Direct-debit mandate** *(EXT-FR-FE-BG-02)* | BT-89, BT-91 | Payeur en prélèvement SEPA — la partie débitrice, la référence de mandat (BT-89) et le compte débité (IBAN, BT-91). Voir [Payeur / mandat de prélèvement](#payer-mandate) ci-dessous. |
| **VAT** | BT-110, BT-116 à BT-121 | Détail TVA — voir [scoping](#scoping) ci-dessous. |

##### Lignes de facture \{#sections-lines\}

| Section | Zone UBL | Variables principales |
|---|---|---|
| **Invoice Lines** | BT-126 à BT-161 | Lignes de facture, avec le pays d'origine (BT-159), le code de classification (BT-158, groupe répétable jusqu'à quatre codes), la version de schéma (BT-158-2), l'**identifiant article normalisé** (BT-157, `cac:Item/cac:StandardItemIdentification/cbc:ID`) — un code enregistré comme un GTIN, sa valeur depuis un champ source et son schéma choisi dans la liste ISO 6523 (par ex. `0160` pour un GTIN), et le **prix brut** (`TAG_LINE_GROSS_PRICE` → BT-148) avec la **quantité de base** (`TAG_LINE_PRICE_BASE_QTY` → BT-149). Un spool portant brut + remise mappe les deux et le prix net est déduit (brut − remise) ; un spool portant net + remise émet son brut égal à net + remise ; un spool portant net + brut sans montant de remise — le cas courant d'un spool JDE — reçoit une remise sur prix (BT-147) déduite comme brut − net, le brut servant de base (aucune remise quand le brut n'excède pas le net). Les champs de ligne sont regroupés par thème (identification, quantités, prix, TVA, références, classification) — voir [scoping](#scoping) ci-dessous. Les numéros de ligne (BT-126) se suivent d'un groupe de livraison à l'autre et restent donc uniques dans la facture. L'**avis d'expédition** de la ligne (EXT-FR-FE-BG-07, `cac:DespatchLineReference`) se mappe avec `TAG_LINE_DESPATCH_REF` (EXT-FR-FE-140), `TAG_LINE_DESPATCH_DATE` (EXT-FR-FE-201) et `TAG_LINE_DESPATCH_LINE_ID` — le numéro de ligne de l'avis, à défaut le numéro de ligne de la facture. |
| **Item Properties** *(BG-32)* | BG-32 | Attributs produit attachés à une ligne. |

##### Remises et frais \{#sections-allowances-charges\}

| Section | Zone UBL | Variables principales |
|---|---|---|
| **Document Allowances/Charges** *(BG-20 / BG-21)* | BT-92 à BT-98, BT-99 à BT-105 | Remises et frais au niveau du document. *Repeating AC element within invoice* désigne l'élément source répété (vide ou `.` : une seule remise ou un seul frais lu sur la facture elle-même) ; viennent ensuite l'*indicateur de frais* (`true` / `1` / `Y` = frais, non mappé = remise), le *code motif* et le *motif*, le *montant* (valeur absolue), le *montant de base*, le *pourcentage*, le *taux de TVA* et la *catégorie de TVA* (vides : ceux du document). Avec un pourcentage compris entre 0 et 100, un montant absent est calculé à partir de la base, ou une base absente à partir du montant ; un montant nul n'écrit rien. Codes et motifs suivent les valeurs par défaut [Remises / charges](./ubl-defaults/allowances-charges.md). Les totaux suivent : total des remises (BT-107), total des frais (BT-108) et somme des lignes (BT-106 = BT-109 + remises − frais). |
| **Line Allowances/Charges** *(BG-27 / BG-28)* | BG-27 / BG-28 | Remise ou charge par ligne. Pointer le TAG *Item AC* sur `.` (ou le laisser vide) quand les champs de remise se trouvent directement sur la ligne, sans élément parent — le moteur itère alors la ligne elle-même. Quand la source ne porte que le pourcentage, le montant et la base sont déduits du net de la ligne ; pourcentage + base déduit le montant, pourcentage + montant déduit la base. Chaque champ n'apparaît que si la feuille de style déclare sa variable : une feuille de style ancienne peut donc en afficher moins. |

##### Références et notes \{#sections-references-notes\}

| Section | Zone UBL | Variables principales |
|---|---|---|
| **Line Document References** *(BT-128, BT-132)* | BT-128, BT-132, EXT-FR-FE-135, EXT-FR-FE-144 | Références de document par ligne — pièces justificatives (BT-128, schéma UNTDID 1153) et trois références de commande dans le même groupe `cac:OrderLineReference` (EXT-FR-FE-BG-09, placé entre InvoicePeriod et DocumentReference selon la séquence UBL 2.1) : `TAG_LINE_ORDER_REF` → *Customer Order Reference*, numéro de commande de l'acheteur (EXT-FR-FE-135, `cac:OrderReference/cbc:ID`), qui sert au regroupement des lignes sur le PDF ; `TAG_LINE_SALES_ORDER_REF` → *Sales order*, numéro de commande du vendeur (EXT-FR-FE-144, `cbc:SalesOrderID`) ; `TAG_LINE_ORDER_LINE_REF` → *Order line reference*, numéro de la ligne dans la commande de l'acheteur (BT-132, `cbc:LineID`). Si seul le numéro de commande du vendeur est mappé, l'identifiant de commande obligatoire reprend la commande d'achat de l'en-tête (BT-13). |
| **Line Preceding Invoice** *(EXT-FR-FE-136)* | `cac:BillingReference` par ligne | Référence à une facture antérieure au niveau ligne — utile pour un avoir en ligne. Écrit `cac:BillingReference / cac:InvoiceDocumentReference / cbc:ID` (avec une date d'émission facultative) à l'intérieur de la ligne, à la bonne position dans le schéma. |
| **Line Delivery** *(EXT-FR-FE-BG-10)* | Extension française | Groupe livraison par ligne. |
| **Line Notes** *(BT-127)* | BT-127 | Notes libres attachées à une ligne. |
| **Invoice Notes** *(BT-22)* | BT-22 | Notes libres au niveau document. |
| **Loop Notes** | BT-22 | Groupes de notes répétés au niveau document. |

##### Affichage et couverture des champs \{#sections-field-display\}

Chaque champ affiche le libellé du BT, son code BT en badge, la valeur courante (chemin XML ou expression) et ce qu'elle lit dans l'exemple ; l'[arbre de l'exemple](#xml-browser-drawer), à droite, y écrit un chemin.

:::info[Couverture complète des champs]
La référence de champs liste chaque groupe (BG) et terme (BT) que le Schematron étendu (BR-FR / CTC-FR 1.3.1) contrôle et que l'éditeur sait mapper — BG-3 à BG-32 et les termes qu'ils encadrent (facture précédente BT-25/26, devise de comptabilisation TVA BT-6 / BT-111, date du fait générateur BT-7, identifiant fiscal vendeur BT-32, subdivisions acheteur / livraison BT-54 / BT-79, contact acheteur BT-56, lieu de livraison BT-71, numéro de carte tronqué BT-87, code unité de quantité BT-130, assiette et motif des charges de ligne BT-142/145, ligne 3 d'adresse de livraison BT-165, et d'autres). Les champs mappables ici correspondent exactement à ce que le [validateur](./validate.md) contrôle.
:::

:::info[Autres champs mappables]
L'éditeur propose un mappage **Buyer trading name** (BT-45 → `cac:PartyName/cbc:Name` sur la partie client, à l'image du nom commercial vendeur BT-28), et trois mappages de totaux document — **Sum of charges** (BT-108), **Amount already paid** (BT-113) et **Rounding amount** (BT-114). Quand un montant déjà payé ou un arrondi est mappé, le montant dû (BT-115) est calculé comme *total avec TVA − déjà payé + arrondi*. Un mappage ajouté à un modèle apparaît toujours dans sa section, même quand la liste de champs intégrée ne le prévoyait pas.
:::

#### Combiner et filtrer les valeurs source \{#combining-and-matching-source-values\}

Un select `TAG_*` ne se limite pas à un seul chemin XML :

- **Concaténation (`+`).** Assemblez plusieurs tags source en une seule valeur UBL avec l'opérateur ` + ` — `'FirstName + LastName'` les joint par une espace, `'First + ", " + Last'` choisit le séparateur, et les chaînes entre guillemets sont rendues telles quelles. Plus besoin d'une étape de pré-traitement XSL quand un champ UBL agrège plusieurs colonnes source.
- **Liste de valeurs conditionnelle.** Le paramètre `cond_value` des helpers `ubl:emit-item-prop` / `ubl:emit-note` accepte une valeur unique (comme avant) ou une liste séparée par des virgules — `'KWH,M3,LTR'` correspond quand la source vaut l'un des trois. Les espaces autour de chaque élément sont supprimés.
- **Axe parent (`..`).** Un chemin peut remonter à l'élément parent : `../FIELD` atteint un voisin de l'élément ligne courant, `../../FIELD/Sub` deux niveaux plus haut. Cela débloque les XML sources où les lignes sont imbriquées sous un parent qui porte aussi les références de ligne (par exemple la commande client référencée, BT-132) ; les chemins sans `..` se résolvent exactement comme avant.
- **Valeurs constantes (accents graves).** Une valeur encadrée par des accents graves — par exemple `` `EDI` `` — est écrite telle quelle au lieu d'être lue dans la source. Valable pour toutes les variables de mappage ainsi que les champs d'extension, les notes et les attributs d'article — par exemple `TAG_COMPANY_CODE` = `` `00009` `` donne à une source mono-société sa société dans le numéro UBL et le bloc vendeur. Constantes et champs se combinent avec ` + ` (`` `Ref-` + DocNumber ``).
- **Le document lui-même (`.`).** Une variable de groupe répété (`TAG_VAT_LINE`, `TAG_LINE_ITEM`…) peut désigner le document avec `.` — pour une source à plat dont l'unique récapitulatif TVA est imprimé sur le document et non dans un groupe.
- **Chemins d'éléments dans les conditions.** Dans les définitions à séparateur « | » des champs d'extension personnalisés, des notes et des attributs d'article, les colonnes **condition** et **non-vide** acceptent un chemin avec « / » — par ex. `Facture_Entete_S4/CLI_TYPE_ID242` — en plus d'un simple nom d'élément, nécessaire quand le champ source se trouve sous un groupe intermédiaire. Un nom simple se comporte comme avant : les modèles existants ne changent pas ; la colonne valeur acceptait déjà les chemins.
- **Somme (`sum(a, b, …)`).** Additionne les montants trouvés à plusieurs chemins — `sum(Vat/Amount)` totalise tous les montants de TVA du bloc, `sum(Net, Charges)` additionne deux champs.
- **N'importe où (`//Champ`).** Trouve un champ n'importe où dans le bloc de la facture, quelle que soit sa profondeur — `//OrderNumber`.
- **Saut de ligne (`"\n"`).** Dans une concaténation, `"\n"` insère un saut de ligne — `Terms1 + "\n" + Terms2` pour des conditions de paiement imprimées sur deux lignes.

La section **Document Root** rappelle ces syntaxes au-dessus de ses champs : *Chemins : élément, parent/élément, ../élément, //élément (n'importe où), sum(a, b), a + " " + b, "\n" saut de ligne*. Les mappings existants produisent le même résultat qu'avant.

#### Conditions d'émission \{#emit-conditions\}

Un champ d'extension, un attribut d'article ou une note — du document ou de la ligne — peut n'être écrit que si la source remplit une condition. La cellule de condition contient l'élément testé (un nom ou un chemin avec « / »), un bouton d'opérateur et la valeur :

| Opérateur | Ligne écrite quand |
|---|---|
| `=` *(par défaut)* | La valeur de l'élément fait partie des valeurs indiquées (séparées par des virgules : `KWH,M3,LTR`). |
| `≠` | La valeur de l'élément ne fait partie d'aucune des valeurs indiquées. Un élément absent ou vide est considéré comme différent. Sans valeur, `≠` signifie « élément non vide ». |

Un clic sur le bouton fait passer de `=` à `≠` et inversement (infobulle *égal à — cliquer pour différent de*). **+ condition** ajoute une condition, chacune avec son propre `=` / `≠` ; la ligne est écrite quand **toutes** sont remplies. Pour une règle du type « l'un ou l'autre » — telle valeur, ou tel autre élément — écrire deux lignes pour la même cible, chacune avec ses conditions.

Exemple : un attribut d'article écrit seulement pour les lignes dont `LineType` ne vaut ni `RI` ni `RM` et dont `Country` vaut `FR` — première condition `LineType` `≠` `RI,RM`, seconde condition `Country` `=` `FR`.

Les conditions d'une carte se lisent *Seulement si* : l'**Élément**, l'opérateur et les **Valeur(s), séparées par des virgules** ; *Seulement si non vide* désigne un élément qui doit porter une valeur.

#### Scoping

`TAG_ROOT`, `TAG_VAT_LINE` et `TAG_LINE_ITEM` sont des **contextes de portée** : toutes les autres variables s'y rattachent et leurs chemins se résolvent *relativement* au chemin défini par le contexte.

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
  <text x="500" y="143" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">par ex. Invoices</text>
  <line x1="500" y1="70" x2="500" y2="100" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#xsl-sc-arrow-blue)"/>
  <rect x="40" y="200" width="240" height="80" rx="10" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="160" y="226" fill="currentColor" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Header / Seller / Buyer</text>
  <text x="160" y="244" fill="currentColor" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Delivery / Payment / Notes</text>
  <text x="160" y="266" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.75">relatif à TAG_ROOT</text>
  <rect x="320" y="200" width="240" height="80" rx="10" fill="url(#xsl-sc-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="440" y="228" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_VAT_LINE</text>
  <text x="440" y="252" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">par ex. Tax_Summary/Tax_Line</text>
  <rect x="600" y="200" width="240" height="80" rx="10" fill="url(#xsl-sc-g-blue-strong)" stroke="#4a9eff" strokeWidth="2"/>
  <text x="720" y="228" fill="#4a9eff" fontSize="13" fontWeight="800" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_LINE_ITEM</text>
  <text x="720" y="252" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">par ex. Lines_Group/Line_Item</text>
  <path d="M 500 160 L 500 180 L 160 180 L 160 200" stroke="#64748b" strokeWidth="1.4" fill="none" markerEnd="url(#xsl-sc-arrow)"/>
  <path d="M 500 160 L 500 180 L 440 180 L 440 200" stroke="#64748b" strokeWidth="1.4" fill="none" markerEnd="url(#xsl-sc-arrow)"/>
  <path d="M 500 160 L 500 180 L 720 180 L 720 200" stroke="#64748b" strokeWidth="1.4" fill="none" markerEnd="url(#xsl-sc-arrow)"/>
  <rect x="320" y="320" width="240" height="50" rx="9" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="440" y="340" fill="currentColor" fontSize="11" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">TAG_VAT_*</text>
  <text x="440" y="358" fill="currentColor" fontSize="9" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.7">relatif à la ligne TVA</text>
  <line x1="440" y1="280" x2="440" y2="320" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#xsl-sc-arrow)"/>
  <rect x="600" y="320" width="170" height="36" rx="8" fill="url(#xsl-sc-g-slate)" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="615" y="335" fill="currentColor" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">TAG_LINE_*</text>
  <text x="755" y="335" fill="currentColor" fontSize="9" fontStyle="italic" textAnchor="end" fontFamily="system-ui, sans-serif" opacity="0.7">scope ligne</text>
  <text x="615" y="350" fill="currentColor" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif" opacity="0.7">champs de la ligne</text>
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

Un champ placé dans un scope indique d'où son chemin est lu (*écrit dans : champ — lu depuis Scope/*) ; un clic dans l'arbre de l'exemple hors du scope écrit le chemin avec `../`.

#### L'arbre de l'exemple \{#xml-browser-drawer\}

Une fois l'[exemple](#sample) chargé, la colonne de droite présente chaque élément de l'exemple avec sa valeur, filtrable par quelques lettres (*Filtrer chemins ou valeurs…*). Choisir un champ, puis cliquer un élément : son chemin est écrit dans le champ, relativement au scope du champ. Un chemin déjà utilisé par un champ est marqué ✓.

#### Champs d'extension \{#custom-extension-fields\}

Pour des données attendues par un partenaire mais sans équivalent standard EN 16931 — un mode d'acheminement, une adresse de copie de livraison, un identifiant partenaire — la section *Champs d'extension* mappe jusqu'à huit valeurs source dans un bloc `ext:UBLExtensions` en tête de facture. Chaque ligne porte :

| Champ | Effet |
|---|---|
| **Nom d'élément** | Le nom de balise écrit à l'intérieur de `ext:ExtensionContent`. Émis sous forme d'élément simple sans préfixe ni `xmlns`, dans l'espace de noms du document — la forme qu'attendent les plateformes agréées. |
| **Valeur** | Un chemin source, une expression combinant plusieurs chemins, un appel de `{template}` ou une constante entre accents graves (voir [Combiner et filtrer les valeurs source](#combining-and-matching-source-values) plus haut). |
| **Condition d'émission** | Une ou plusieurs [conditions](#emit-conditions), `=` ou `≠`, comme pour les attributs d'article et les notes — la ligne est ignorée si elles ne sont pas toutes remplies. |

Sur la facture, l'[éditeur de facture](../application/invoicing.md) présente ces champs dans sa section *Extensions*. Chaque champ configuré est émis dans son propre bloc `ext:UBLExtension` / `ext:ExtensionContent` (UBL n'admet qu'un seul élément enfant par contenu d'extension), et le bloc complet est omis si aucun champ ne se résout. Vide par défaut : les factures existantes restent inchangées.

Les données placées ici sortent du **modèle EN 16931** — privilégier le champ standard quand il existe (référence comptable BT-19, référence acheteur BT-10…) et vérifier que la plateforme destinataire lit bien l'extension.

#### Factures antérieures — répétées et par ligne \{#preceding-invoices\}

Pour les factures qui référencent un **document précédent** — typiquement un avoir qui pointe sur la facture qu'il corrige — deux mappages viennent compléter la référence unique BT-25 / BT-26 déjà présente dans la section *Billing References* :

**Au niveau document, répété (BG-3, 0..n).** La section *Preceding Invoices — répété* parcourt un groupe source répétitif et émet un `cac:BillingReference` par facture antérieure trouvée. Deux champs :

| Champ | Effet |
|---|---|
| **TAG itérateur** | Chemin du groupe répétitif dans le XML source (par exemple `Header/PriorInvoices/Item`). Un `cac:BillingReference / cac:InvoiceDocumentReference / cbc:ID` est émis par nœud que l'itérateur capture. |
| **TAG date d'émission** *(facultatif)* | Chemin (relatif à l'itérateur) vers la date d'émission de la facture antérieure. Renseigné, il alimente `cbc:IssueDate` ; laissé vide, la référence est émise sans date. |

Le bloc répété et la référence unique BT-25 / BT-26 peuvent coexister — retenir celle qui colle à la source, ou les deux quand la source porte une référence de tête plus une liste répétitive.

**Au niveau ligne (EXT-FR-FE-136).** Utile pour les avoirs en ligne qui pointent sur une ligne de facture précise. Un nouveau mappage sous la section *Invoice Lines* émet `cac:BillingReference / cac:InvoiceDocumentReference / cbc:ID` à l'intérieur de la ligne — avec une date d'émission facultative — à la bonne position dans le schéma. Sur le PDF généré, une ligne dont la référence de facturation porte le statut `INFORMATION` — le marqueur de sous-type d'une ligne à montant nul — s'imprime comme **Ligne d'information** et non comme une référence de facture antérieure.

Le XPath de ligne est contrôlé par le [schematron Extended-CTC-FR](./validate.md) aligné sur la publication FNFE V1.4.0 du 30 juin 2026, donc la structure émise correspond à ce que la PA attend.

#### Documents justificatifs \{#supporting-documents\}

La section *Supporting Documents* (groupe BG-24) joint ou référence des documents justificatifs sur la facture UBL — jusqu'à quatre par facture. Chaque ligne mappe :

| Champ | Effet |
|---|---|
| **Référence** *(BT-122)* | La référence du document justificatif (`cbc:ID`). Sert aussi de code de pièce jointe quand un fichier est intégré — un code de la liste de référence de la plateforme (`PJA`, `RIB`, `BON_LIVRAISON`, …) ; vide, la valeur `PJA` s'applique par défaut si un fichier est présent. |
| **Description** *(BT-123)* | Texte fixe ou espace réservé `{Champ}` / `{Groupe/Champ}` — par ex. `{DocNumber}`. Vide, la référence est reprise. |
| **Chemin source base64** *(facultatif, BT-125)* | Le chemin XML qui porte une charge base64 dans le spool. À renseigner pour intégrer le fichier ; laissé vide, la ligne reste une **référence seule**. |
| **Nom de fichier** | Nom du fichier intégré — texte fixe ou espace réservé `{Champ}` (par ex. `{DocNumber}.pdf`). |
| **Type MIME** | Le type de média déclaré du fichier intégré (`application/pdf`, `image/png`, …). |

Chaque ligne est émise sous forme de `cac:AdditionalDocumentReference` à la bonne position dans le schéma. Quand le chemin base64 est renseigné, la référence porte un `EmbeddedDocumentBinaryObject` inline (BT-125) — le fichier peut venir d'un champ base64 du spool, aux côtés des autres sources de pièces jointes (fichiers sur disque, PDF lisible généré). Laissé vide, la ligne n'émet que la référence (BT-122) et sa description (BT-123) — une facture peut ainsi renvoyer à un document sans l'embarquer.

#### Identifiants d'objet facturé \{#invoiced-object-identifiers\}

La section *Invoiced Object Identifiers* enregistre ce à quoi **se rapporte** la facture (BT-18) — un abonnement, un compteur, un actif, une ligne de contrat… — avec jusqu'à quatre identifiants. Chaque ligne est une valeur source plus un **schéma** choisi dans la liste *document-reference-codes*, et est émise sous forme de `cac:AdditionalDocumentReference` avec un `DocumentTypeCode` `130`. L'identifiant apparaît aussi sur le bloc facture du PDF lisible, avec le libellé de son schéma.

#### Payeur / mandat de prélèvement \{#payer-mandate\}

Pour les factures réglées par **prélèvement SEPA**, le payeur n'est pas toujours l'acheteur — la section *Payer / Direct-debit mandate* mappe le bloc débiteur complet (groupe d'extension française EXT-FR-FE-BG-02). Elle porte la partie payeur — nom commercial et raison sociale, SIREN, TVA, adresse, contact, adresse électronique et code de rôle — plus les deux champs de mandat :

| Champ | Effet |
|---|---|
| **Référence de mandat** *(BT-89)* | L'identifiant du mandat SEPA, émis en `cac:PaymentMeans/cac:PaymentMandate/cbc:ID`. |
| **Compte débité (IBAN)** *(BT-91)* | Le compte du débiteur sur lequel le montant est prélevé, émis en `cac:PaymentMandate/cac:PayerFinancialAccount/cbc:ID`. |

Les identifiants payeur supplémentaires (0..n) vont dans le panneau *Payer Identifiers* associé, chacun un champ source et un schéma de la liste *Scheme IDs*. Le bloc entier n'est émis **que si un champ payeur est renseigné**, de sorte que les factures ordinaires restent inchangées ; quand il est présent, le PDF lisible affiche le payeur et le compte débité aux côtés des informations de paiement.

### Feuille de style \{#stylesheet\}

**Feuille de style** présente le fichier entier dans l'éditeur de code, avec coloration syntaxique XML et numéros de ligne. À utiliser quand le formulaire ne couvre pas un besoin :

- Expressions XPath personnalisées en dehors des variables TAG_.
- Logique conditionnelle via `<xsl:if>` / `<xsl:choose>`.
- Appel de templates définis dans `ubl-common.xsl`.
- Inspection de la sérialisation finale du mapping issu du formulaire.

Une valeur modifiée à cet endroit est enregistrée telle quelle. L'enregistrement n'écrit que les valeurs : une feuille de style alignée à la main garde sa mise en forme, et un enregistrement sans modification laisse le fichier tel quel.

---

## Exemple et « Traité comme » \{#sample\}

**Exemple** propose quatre sources :

| Source | Ce qui est chargé |
|---|---|
| **Un fichier XML de cet ordinateur** | Envoyé et lu dans le navigateur. |
| **Un fichier du serveur de NomaUBL** | Un XML choisi dans les dossiers propres à NomaUBL — voir [Les fichiers des serveurs de NomaUBL](../processing/document.md#server-files). |
| **Un PDF, lu avec les règles de son document** | Un PDF texte, ou un PDF JD Edwards lu par le convertisseur de NomaUBL avec le manifeste du dossier surveillé par le document et sa clé de facture. Le PDF est aussi transmis à [Mapper avec l'IA](#ai-auto-map). |
| **La réponse d'un connecteur** | L'appel source d'un document connecteur, avec ses paramètres : NomaUBL appelle le connecteur comme le ferait un traitement et renvoie sa réponse en XML ; rien n'est traité ni enregistré. |

Un même mapping peut servir plusieurs documents, chacun avec sa pré-transformation, sa clé d'éclatement et son enrichissement. **Traité comme** désigne le document dont le contrôle reproduit le traitement — par défaut le document de l'exemple, ou le seul qui utilise le mapping ; quand plusieurs l'utilisent, la page demande d'en choisir un. *— le mapping seul —* contrôle sans document. Avec une pré-transformation, les chemins choisis et les valeurs affichées proviennent de l'exemple après celle-ci (*XML lu*).

Un exemple qui contient **plusieurs factures** est découpé comme le ferait un traitement — par la clé d'éclatement du document, à défaut par l'élément racine du mapping — et les étapes Valider et Résultat portent sur une facture à la fois (*Facture n sur N*).

---

## Valider et Résultat \{#validate\}

**Valider** lance le contrôle de NomaUBL sur les valeurs en cours de modification, avant enregistrement : d'abord les champs obligatoires du jeu de règles sans source, puis — avec un exemple — l'exemple transformé et validé. Avec un document dans *Traité comme*, le contrôle voit la facture comme la voit un traitement de ce document : la facture prise à la clé d'éclatement du document, la pré-transformation et l'enrichissement du document appliqués avant le mapping, puis les contrôles standard du jeu et les contrôles propres au document. Un exemple tiré directement d'un PDF, ou un spool JD Edwards complet, donne donc les anomalies que donnerait un traitement, sans plus. Rien n'est écrit en base et rien n'est envoyé.

<svg viewBox="0 0 1320 698" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lxrf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lxrf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lxrf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lxrf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="612" rx="14" fill="url(#lxrf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur XSL</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment le XML d'un document devient une facture UBL : chaque champ UBL lu depuis un chemin de la source.</text>
  <rect x="930" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="960.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#lxrf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="80" width="840" height="66" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Mapping</text>
  <rect x="295.28" y="89" width="140" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="304.28" y="102.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="423.28" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="443.28" y="89" width="135" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="510.78" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle transformation</text>
  <text x="592.28" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Exemple</text>
  <rect x="635.56" y="89" width="101" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="686.06" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Un autre exemple ▾</text>
  <rect x="742.56" y="91" width="174" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="750.56" y="102.5" fill="#4ade80" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">invoices_sample.xml · 67 chemins</text>
  <rect x="922.56" y="89" width="20" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="932.56" y="102.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="252" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Traité comme</text>
  <rect x="320.48" y="117" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="329.48" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices · sans pré-transformation</text>
  <text x="488.48" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="514.48" y="131" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Jeu de règles</text>
  <rect x="588.0" y="117" width="90" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597.0" y="130.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EN 16931</text>
  <text x="666.0" y="130.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="686.0" y="119" width="163" height="16" rx="4" fill="rgba(50,215,75,0.12)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="694.0" y="130.5" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Obligatoires 13 / 13 renseignés</text>
  <rect x="963" y="117" width="105" height="20" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.60)" strokeWidth="1"/>
  <text x="1015.5" y="130.5" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✦ Mapper avec l'IA</text>
  <rect x="240.0" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="172" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">MODIFIER</text>
  <text x="250.0" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Obligatoires 13 / 13 renseignés</text>
  <line x1="512.6666666666667" y1="179" x2="522.6666666666667" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxrf-flow)"/>
  <rect x="524.6666666666667" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="534.6666666666667" y="172" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VALIDER</text>
  <text x="534.6666666666667" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">valide — EN 16931</text>
  <text x="534.6666666666667" y="195" fill="#64748b" fontSize="7" fontFamily="system-ui, sans-serif">EN 16931</text>
  <line x1="797.3333333333335" y1="179" x2="807.3333333333335" y2="179" stroke="#475569" strokeWidth="1" markerEnd="url(#lxrf-flow)"/>
  <rect x="809.3333333333334" y="158" width="270.6666666666667" height="42" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(74,222,128,0.7)" strokeWidth="1.3"/>
  <text x="819.3333333333334" y="172" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="819.3333333333334" y="185" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">facture 380 · F2026-10452</text>
  <rect x="240" y="212" width="840" height="400" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="231" fill="#e2e8f0" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">L'UBL DE F2026-10452</text>
  <rect x="972" y="219" width="98" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1021.0" y="232.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger l'UBL</text>
  <rect x="885" y="219" width="79" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="886" y="220" width="47" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="909.5" y="232.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Facture</text>
  <line x1="934" y1="223" x2="934" y2="235" stroke="#334155" strokeWidth="1"/>
  <text x="949.0" y="232.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML</text>
  <line x1="240" y1="246" x2="1080" y2="246" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="256" width="560" height="346" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="266" y="276" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VENDEUR</text>
  <text x="266" y="291" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fournisseur SAS</text>
  <text x="266" y="304" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 rue de la Paix · 75002 Paris · FR</text>
  <text x="266" y="317" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">SIREN 123456789 · TVA FR12123456789</text>
  <text x="794" y="284" fill="#e2e8f0" fontSize="17" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">Facture</text>
  <text x="794" y="300" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="end" fontFamily="ui-monospace, monospace">F2026-10452</text>
  <text x="794" y="313" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">type 380</text>
  <text x="794" y="325" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Émise le 2026-11-30</text>
  <rect x="699.56" y="328" width="98.44000000000001" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="794" y="338" fill="#e2e8f0" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Échéance 2026-12-30</text>
  <text x="794" y="352" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="266" y="364" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">RÉFÉRENCES</text>
  <text x="266" y="378" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Référence acheteur PO-7781</text>
  <text x="266" y="391" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Commande PO-7781</text>
  <text x="266" y="404" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Contrat CT-2026-04</text>
  <rect x="550" y="352" width="244" height="58" rx="6" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="560" y="366" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACHETEUR</text>
  <text x="560" y="380" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="560" y="393" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">69002 Lyon · FR</text>
  <text x="560" y="405" fill="#cbd5e1" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN 987654321 · TVA FR45987654321</text>
  <text x="266" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="290" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ARTICLE</text>
  <text x="566" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">QTÉ</text>
  <text x="636" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">PRIX</text>
  <text x="650" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="794" y="428" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" textAnchor="end" fontFamily="system-ui, sans-serif">NET</text>
  <line x1="266" y1="433" x2="794" y2="433" stroke="#94a3b8" strokeWidth="1"/>
  <text x="266" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="290" y="448" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Service A</text>
  <text x="338.84000000000003" y="448" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="566" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">2 C62</text>
  <text x="636" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">300,00</text>
  <text x="650" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">S 20 %</text>
  <text x="794" y="448" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600,00</text>
  <line x1="266" y1="455" x2="794" y2="455" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="468" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="290" y="468" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Service B</text>
  <text x="338.84000000000003" y="468" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">A-200</text>
  <text x="566" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 C62</text>
  <text x="636" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600,00</text>
  <text x="650" y="468" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">S 20 %</text>
  <text x="794" y="468" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">600,00</text>
  <line x1="266" y1="475" x2="794" y2="475" stroke="#1f2937" strokeWidth="1"/>
  <text x="266" y="500" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VENTILATION DE LA TVA</text>
  <text x="266" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">CAT.</text>
  <text x="356" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">TAUX</text>
  <text x="436" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">BASE</text>
  <text x="496" y="516" fill="#94a3b8" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">TVA</text>
  <line x1="266" y1="521" x2="498" y2="521" stroke="#94a3b8" strokeWidth="1"/>
  <text x="266" y="535" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">S</text>
  <text x="356" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">20 %</text>
  <text x="436" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 200,00</text>
  <text x="496" y="535" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">240,00</text>
  <text x="266" y="562" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PAIEMENT</text>
  <text x="266" y="576" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">(58) Paiement à 30 jours</text>
  <text x="266" y="589" fill="#cbd5e1" fontSize="8" fontFamily="ui-monospace, monospace">FR76 3000 1007 9412 3456 7890 185</text>
  <text x="580" y="502" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Somme des lignes</text>
  <text x="794" y="502" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 200,00</text>
  <text x="580" y="517" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Total HT</text>
  <text x="794" y="517" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 200,00</text>
  <text x="580" y="532" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="794" y="532" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">240,00</text>
  <text x="580" y="547" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Total TTC</text>
  <text x="794" y="547" fill="#cbd5e1" fontSize="8.5" textAnchor="end" fontFamily="ui-monospace, monospace">1 440,00</text>
  <line x1="580" y1="557" x2="794" y2="557" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="580" y="572" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Net à payer</text>
  <text x="794" y="572" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="end" fontFamily="ui-monospace, monospace">1 440,00 EUR</text>
  <rect x="820" y="256" width="250" height="346" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="274" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TERMES MÉTIER · 91</text>
  <rect x="828" y="282" width="234" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="838" y="294.5" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Chercher un terme, une valeur…</text>
  <text x="830" y="314" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-1</text>
  <text x="878" y="314" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">F2026-10452</text>
  <text x="878" y="326" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Numéro de facture</text>
  <text x="830" y="347" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-2</text>
  <text x="878" y="347" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="878" y="359" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Date d'émission de la facture</text>
  <text x="830" y="380" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-3</text>
  <text x="878" y="380" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">380</text>
  <text x="878" y="392" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Type de facture en code</text>
  <text x="830" y="413" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-5</text>
  <text x="878" y="413" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">EUR</text>
  <text x="878" y="425" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Code de devise de facturation</text>
  <rect x="825" y="434" width="240" height="30" rx="5" fill="rgba(74,158,255,0.14)" stroke="rgba(0,0,0,0)" strokeWidth="0"/>
  <text x="830" y="446" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-9</text>
  <text x="878" y="446" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="878" y="458" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Date d'échéance</text>
  <text x="830" y="479" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-10</text>
  <text x="878" y="479" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">PO-7781</text>
  <text x="878" y="491" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Référence de l'acheteur</text>
  <text x="830" y="512" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-12</text>
  <text x="878" y="512" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">CT-2026-04</text>
  <text x="878" y="524" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Identifiant de contrat</text>
  <text x="830" y="545" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-13</text>
  <text x="878" y="545" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">PO-7781</text>
  <text x="878" y="557" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Identifiant de bon de commande</text>
  <text x="830" y="578" fill="#4a9eff" fontSize="8" fontFamily="ui-monospace, monospace">BT-27</text>
  <text x="878" y="578" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Fournisseur SAS</text>
  <text x="878" y="590" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Raison sociale du vendeur</text>
  <line x1="825" y1="448" x2="800" y2="335" stroke="#4a9eff" strokeWidth="1" strokeDasharray="3 3" opacity="0.8"/>
  <rect x="16" y="184" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="199" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Valider, puis Résultat</text>
  <text x="26" y="212" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le contrôle de NomaUBL sur les valeurs</text>
  <text x="26" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">en cours, avant enregistrement</text>
  <path d="M206,206.0 L564.6666666666667,206.0 L564.6666666666667,201" fill="none" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxrf-arrow)"/>
  <rect x="16" y="290" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'UBL lu comme une facture</text>
  <text x="26" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vendeur, dates, références, acheteur,</text>
  <text x="26" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lignes, TVA, paiement, totaux</text>
  <line x1="206" y1="312.0" x2="250" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxrf-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Facture · XML · Télécharger</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le même UBL en facture ou en XML,</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">téléchargé d'un clic</text>
  <line x1="1114" y1="192.0" x2="1070" y2="229" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxrf-arrow)"/>
  <rect x="1114" y="290" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les termes métier à côté</text>
  <text x="1124" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">recherche possible ; les anomalies</text>
  <text x="1124" y="330" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">du contrôle en premier, en rouge</text>
  <line x1="1114" y1="312.0" x2="1070" y2="291" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxrf-arrow)"/>
  <rect x="1114" y="420" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un terme cliqué</text>
  <text x="1124" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">est encadré sur la facture</text>
  <line x1="1114" y1="436.0" x2="1070" y2="448" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxrf-arrow)"/>
  <rect x="550" y="646" width="230" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="560" y="661" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les totaux tels que l'UBL les porte</text>
  <text x="560" y="674" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les montants que le contrôle valide,</text>
  <text x="560" y="686" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans recalcul</text>
  <line x1="665.0" y1="646" x2="640" y2="578" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lxrf-arrow)"/>
</svg>

Chaque anomalie porte son BT, les champs qui l'alimentent et ce qu'ils lisent dans l'exemple ; **Ouvrir le champ ›** revient à l'étape Modifier sur ce champ, encadré. *Par groupe du mapping* compte les anomalies par groupe, un clic ouvrant le groupe. Quand les valeurs, le jeu de règles ou l'exemple changent, l'étape le signale et propose **Relancer** ; un exemple chargé pendant que Valider ou Résultat est affiché est contrôlé aussitôt.

**Résultat** présente l'UBL produit par l'exemple **sous forme de facture** — vendeur, numéro et dates, références, acheteur, lignes, TVA et paiement, totaux, mentions — avec, à côté, les termes métier que contient l'UBL, consultables par recherche, les anomalies du contrôle en premier et en rouge ; un terme cliqué est encadré sur la facture. La vue XML (et *XML lu*, l'exemple après la pré-transformation) et **Télécharger l'UBL** sont à portée de clic.

Par l'API : `POST /api/xsl/check` avec `template` et `usePreTransformOf`.

---

## Mapper avec l'IA \{#ai-auto-map\}

**Mapper avec l'IA** lit l'exemple chargé (et son PDF, s'il en provient) avec la liste des variables `TAG_*`, leur contexte BT / BG et les indications de format, et propose des chemins. Rien n'est appliqué directement : les propositions sont présentées par groupe (*ce groupe n*, *Dans d'autres groupes*, *Valeurs structurées*), chacune marquée :

| Marque | Sens |
|---|---|
| *nouveau* | Le champ est vide : le chemin le renseigne. |
| *modifié* | Le champ lit déjà quelque chose dans l'exemple : le chemin le modifie. |
| *remplace* | Le champ a une valeur qui ne lit rien dans l'exemple (une valeur du modèle) : le chemin la remplace. |
| *absent de l'exemple* | Le chemin ne lit rien dans l'exemple. |
| *expression* | Une valeur calculée, pas un simple chemin. |

*Obligatoires ensuite : m / n* indique combien de champs obligatoires seraient renseignés une fois les propositions cochées appliquées, et *Les remarques de l'IA* reprend ses observations. Cocher les propositions à garder, puis **Accepter les n cochées** : elles sont reportées dans le formulaire — les vérifier, puis **Enregistrer**.

Pour un exemple lu depuis un **PDF**, l'IA peut aussi proposer des **Champs PDF à ajouter aux règles** du document — valeurs fusionnées ou absentes dans le XML converti, chacune avec sa règle (expression régulière). **Les ajouter et relire le PDF** les enregistre sur le document comme champs d'extraction, reconvertit le PDF et relance le mapping. La page [PDF vers XML](../processing/pdf-to-xml.md) montre le résultat de ces règles.

L'IA reste prudente — elle omet toute variable dont elle n'est pas certaine plutôt que de proposer une supposition. Une revue manuelle reste nécessaire ; l'éditeur accélère le travail, il ne remplace pas l'expertise.

---

## Nouvelle transformation \{#new-transform\}

**+ Nouvelle transformation** demande un nom pour le nouveau mapping : il part d'une copie du modèle de NomaUBL `ubl-template.xsl`, dans le dossier des feuilles de style, et s'ouvre aussitôt — prêt pour le mapping. Sans dossier des feuilles de style dans les paramètres de NomaUBL, ou sans le modèle dans ce dossier, la page le signale.

---

## Accès

- Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent la page ; *Lecteur – toutes applications* l'ouvre sans rien modifier.
- NomaUBL applique aussi ses propres droits, chaque appel étant fait au nom de l'utilisateur connecté : enregistrer une feuille de style ou en créer une demande la page **Éditeur XSL** ou la fonctionnalité *Accès aux paramètres* des [rôles](../configuration/security/roles.md) ; le serveur le contrôle (voir [Droits contrôlés par le serveur](../configuration/security/roles.md#server-checks)). L'éditeur n'accède qu'aux dossiers de l'environnement et à ceux que ses paramètres désignent, et n'écrit que des feuilles de style et des fichiers de données (`xsl`, `xslt`, `xml`, `sch`, `json`, `txt`, `csv`).

---

## Conseils & bonnes pratiques

- **Démarrer avec Mapper avec l'IA sur un exemple représentatif.** L'IA couvre généralement 70 à 90 % du mapping d'un coup ; le reste est affaire de revue et de cas particuliers.
- **Charger un exemple avant de mapper.** Chaque champ indique alors ce qu'il lit, et un clic dans l'arbre de l'exemple écrit le chemin sans coquille.
- **Renseigner « Traité comme ».** Quand un mapping sert plusieurs documents, le contrôler pour chacun : leurs pré-transformations, clés d'éclatement, enrichissements et jeux de règles diffèrent.
- **Valider avant d'enregistrer.** L'étape Valider contrôle les valeurs en cours de modification ; enregistrer ensuite.
- **Renseigner TAG_ROOT, TAG_VAT_LINE et TAG_LINE_ITEM en premier.** Tous les autres champs se résolvent relativement à ces scopes ; les renseigner d'abord garantit que les sélecteurs suivants ouvrent le bon contexte.
- **Une transformation par layout source.** Différents systèmes sources — ou différents types de documents pour un même système — méritent généralement leur propre `.xsl`. Préférer **+ Nouvelle transformation** à un copier-coller dans le système de fichiers.
- **Ne pas modifier les fichiers partagés.** `ubl-common.xsl`, `ubl-template.xsl` et `ubl-defaults.xsl` sont absents de la liste **Mapping** pour une raison : toute modification y touche toutes les transformations et risque de ne pas survivre à une montée de version NomaUBL.
- **Utiliser Feuille de style pour ce que le formulaire ne couvre pas.** Logique conditionnelle, XPath personnalisé, templates nommés — l'éditeur de code donne toute la puissance de XSLT en complément du mapping du formulaire.
- **Essayer toute la chaîne sur de vrais fichiers.** [Traitement → Valider uniquement](./validate.md) avec *Un XML source* exécute la transformation et les règles Schematron sur un fichier entier, facture par facture.
