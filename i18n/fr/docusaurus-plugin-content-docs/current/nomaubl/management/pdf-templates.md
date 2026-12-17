---
title: Modèles PDF
description: "Modèles PDF de NomaUBL : la bibliothèque des mises en page réutilisables du PDF lisible, chacune désignée par son nom depuis les documents. Une mise en page se modifie sur le vrai PDF — les réglages de la page dans un bandeau, les sections dans l'ordre d'impression, une section choisie d'un clic sur le PDF, des blocs composés d'éléments prêts à l'emploi — et ses textes imprimés se remplacent en français et en anglais."
keywords: [NomaUBL, modèles PDF, pdf-template, mise en page, defaultPdfTemplate, built-in, built-in-modern, style classique, style moderne, éditeur visuel, section block, field, repeat, table, XPath, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Modèles PDF

La page **Modèles PDF** est la bibliothèque des **mises en page PDF réutilisables** qu'applique NomaUBL pour produire le PDF lisible d'une facture. Chaque mise en page est une ressource `pdf-template` enregistrée dans `config-pdf.json` ; les documents désignent une mise en page par **nom** via leur propriété `pdfTemplate` — une même mise en page peut donc être partagée entre plusieurs documents.

Accès : **Paramétrage → Documents → Modèles PDF**. La page modifie **un modèle à la fois**, sur le vrai PDF, en deux onglets — **Mise en page** et **Textes imprimés** —, et désigne le modèle utilisé par défaut par les documents.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé. L'entrée utilisée est l'UBL 2.1 généré, et non le XML source.

---

## Choisir un modèle

- **Choisir un modèle…** ouvre l'un des modèles du catalogue. **`built-in`** et **`built-in-modern`** sont les modèles propres à NomaUBL (*celui de NomaUBL*) — les mêmes sections dessinées dans le [style classique et le style moderne](#style) ; ils sont en lecture seule (*Copiez-le pour le modifier*), toujours présents, et `built-in` sert de valeur de repli.
- Le modèle utilisé par défaut par les documents porte la mention *par défaut*.
- La page et ses textes suivent la langue de l'interface ; les noms des sections et de leurs options aussi.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 924" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lptf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lptf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lptf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lptf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
    <marker id="lptf-drag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="888" rx="14" fill="url(#lptf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Modèles PDF</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les mises en page du PDF lisible que NomaUBL dessine depuis un UBL : ses sections, son style, ses textes.</text>
  <rect x="1006" y="37" width="74" height="20" rx="5" fill="url(#lptf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1043.0" y="50.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="943" y="37" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="970.5" y="50.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="808" y="38" width="127" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="871.5" y="50.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié, non enregistré</text>
  <line x1="220" y1="76" x2="1100" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="249" y="102.2" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">invoices-modern ★</text>
  <text x="398" y="102.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="420" y="88" width="156" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="421" y="89" width="69" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="455.5" y="102.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Mise en page</text>
  <line x1="491" y1="92" x2="491" y2="106" stroke="#334155" strokeWidth="1"/>
  <text x="533.5" y="102.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Textes imprimés</text>
  <rect x="586" y="90" width="75" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="623.5" y="102.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">★ par défaut</text>
  <rect x="671" y="88" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="680" y="102.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">Mise en page moderne avec notre logo</text>
  <rect x="1016" y="89" width="64" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1048.0" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="958" y="89" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="983.0" y="102.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="240" y="120" width="840" height="54" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Style</text>
  <rect x="279.8" y="126" width="103" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="307.8" y="140.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Classique</text>
  <rect x="336.8" y="127" width="45" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="359.3" y="140.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Moderne</text>
  <text x="392.8" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Couleur</text>
  <rect x="432.12" y="129" width="18" height="16" rx="3" fill="#1a56db" stroke="#334155" strokeWidth="1"/>
  <text x="456.12" y="140.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">bleu par défaut</text>
  <text x="547.17" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Logo</text>
  <rect x="572.2099999999999" y="126" width="89" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="573.2099999999999" y="127" width="45" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="595.7099999999999" y="140.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affiché</text>
  <line x1="619.2099999999999" y1="130" x2="619.2099999999999" y2="144" stroke="#334155" strokeWidth="1"/>
  <text x="640.2099999999999" y="140.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <text x="671.2099999999999" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Dates</text>
  <rect x="701.0099999999999" y="126" width="80" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="710.0099999999999" y="140.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">dd/MM/yyyy</text>
  <text x="769.0099999999999" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="791.0099999999999" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Décimales</text>
  <text x="839.8499999999999" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">montants</text>
  <rect x="883.93" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="892.93" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="913.93" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="930.93" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">prix</text>
  <rect x="955.9699999999999" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="964.9699999999999" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="985.9699999999999" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="1002.9699999999999" y="140.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">qté</text>
  <rect x="1023.2499999999999" y="126" width="42" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1032.25" y="140.2" fill="#e2e8f0" fontSize="8" fontFamily="system-ui, sans-serif">auto</text>
  <text x="1053.25" y="140.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="252" y="155" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="164" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Supprimer les zéros inutiles</text>
  <rect x="240" y="186" width="210" height="420" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SECTIONS, DANS L’ORDRE D’IMPRESSION</text>
  <rect x="248" y="214" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="237" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="230" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête</text>
  <text x="274" y="243" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">22 sur 22 affichés</text>
  <text x="428" y="237" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="258" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="281" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="274" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Client + Livraison</text>
  <text x="274" y="287" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">11 sur 11 affichés</text>
  <text x="428" y="281" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="302" width="194" height="38" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="325" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="318" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tableau des lignes</text>
  <text x="274" y="331" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">26 sur 27 affichés</text>
  <text x="428" y="325" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="346" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="369" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="362" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Détail de la TVA</text>
  <text x="274" y="375" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">4 sur 4 affichés</text>
  <text x="428" y="369" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="390" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="413" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="406" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Bloc des totaux</text>
  <text x="274" y="419" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">10 sur 10 affichés</text>
  <text x="428" y="413" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="434" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="457" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="450" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Paiement</text>
  <text x="274" y="463" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9 sur 9 affichés</text>
  <text x="428" y="457" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="248" y="478" width="194" height="38" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="501" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⋮⋮</text>
  <text x="274" y="494" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Notes</text>
  <text x="274" y="507" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">1 sur 1 affichés</text>
  <text x="428" y="501" fill="#64748b" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <text x="252" y="536" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AJOUTER UNE SECTION</text>
  <rect x="250" y="544" width="110" height="22" rx="6" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="260" y="558.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">+ Bloc libre</text>
  <rect x="460" y="186" width="380" height="420" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="470" y="194" width="203" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="471" y="195" width="83" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="512.5" y="208.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Facture exemple</text>
  <line x1="555" y1="198" x2="555" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="588.0" y="208.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Une facture</text>
  <line x1="621" y1="198" x2="621" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="647.0" y="208.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Mon UBL…</text>
  <rect x="790" y="194" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="791" y="195" width="18" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="800.0" y="208.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">FR</text>
  <line x1="810" y1="198" x2="810" y2="212" stroke="#334155" strokeWidth="1"/>
  <text x="820.0" y="208.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">EN</text>
  <line x1="460" y1="224" x2="840" y2="224" stroke="#1f2937" strokeWidth="1"/>
  <rect x="486" y="236" width="328" height="362" fill="#ffffff" stroke="#cbd5e1" strokeWidth="0.6"/>
  <rect x="502" y="252" width="38" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" strokeWidth="1"/>
  <text x="521" y="268" fill="#1a56db" fontSize="6.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">LOGO</text>
  <text x="548" y="261" fill="#1f2937" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME Industries</text>
  <text x="548" y="272" fill="#9ca3af" fontSize="6.5" fontFamily="system-ui, sans-serif">12 rue des Lilas, 75011 Paris</text>
  <text x="548" y="281" fill="#9ca3af" fontSize="6.5" fontFamily="system-ui, sans-serif">TVA FR12345678901</text>
  <text x="798" y="262" fill="#1a56db" fontSize="11" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="736" y="274" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">N° facture</text>
  <text x="798" y="274" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">FA2026-0142</text>
  <text x="736" y="283" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Date d’émission</text>
  <text x="798" y="283" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">15/11/2026</text>
  <text x="736" y="292" fill="#9ca3af" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">Date d’échéance</text>
  <text x="798" y="292" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">15/12/2026</text>
  <rect x="502.0" y="310" width="143.0" height="40" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="510.0" y="322" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="510.0" y="334" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <text x="510.0" y="344" fill="#9ca3af" fontSize="6.2" fontFamily="system-ui, sans-serif">8 avenue Foch, 69006 Lyon</text>
  <rect x="655.0" y="310" width="143.0" height="40" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="663.0" y="322" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIVRAISON</text>
  <text x="663.0" y="334" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Beta SARL — site 2</text>
  <text x="663.0" y="344" fill="#9ca3af" fontSize="6.2" fontFamily="system-ui, sans-serif">ZI Nord, 69120 Vaulx-en-Velin</text>
  <rect x="502" y="366" width="296" height="14" fill="#1a56db"/>
  <text x="507" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">#</text>
  <text x="523" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Désignation</text>
  <text x="635" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Qté</text>
  <text x="665" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Prix unit.</text>
  <text x="719" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">Montant</text>
  <text x="769" y="376" fill="#ffffff" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="507" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="523" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Équerre acier</text>
  <text x="635" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">10</text>
  <text x="665" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">12,50</text>
  <text x="719" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">125,00</text>
  <text x="769" y="390" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="502" y="394" width="296" height="14" fill="#f3f4f6"/>
  <text x="507" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="523" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Jeu de charnières</text>
  <text x="635" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="665" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">30,00</text>
  <text x="719" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">120,00</text>
  <text x="769" y="404" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <text x="507" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">3</text>
  <text x="523" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Installation</text>
  <text x="635" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="665" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">180,00</text>
  <text x="719" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">180,00</text>
  <text x="769" y="418" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="502" y="422" width="296" height="14" fill="#f3f4f6"/>
  <text x="507" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">4</text>
  <text x="523" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Déplacement</text>
  <text x="635" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">1</text>
  <text x="665" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">45,00</text>
  <text x="719" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">45,00</text>
  <text x="769" y="432" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 %</text>
  <rect x="497" y="360" width="306" height="82" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.4"/>
  <rect x="497" y="351" width="82.56" height="12" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1"/>
  <text x="503" y="359.5" fill="#ffffff" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Tableau des lignes</text>
  <text x="502" y="456" fill="#1a56db" fontSize="6.5" fontWeight="700" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="502" y="467" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">20 % · base 470,00 · TVA 94,00</text>
  <rect x="668" y="447" width="130" height="50" rx="3" fill="#f8fafc" stroke="#e5e7eb" strokeWidth="1"/>
  <text x="676" y="459" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">Total HT</text>
  <text x="790" y="459" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">470,00</text>
  <text x="676" y="472" fill="#1f2937" fontSize="6.5" fontFamily="system-ui, sans-serif">TVA</text>
  <text x="790" y="472" fill="#1f2937" fontSize="6.5" textAnchor="end" fontFamily="system-ui, sans-serif">94,00</text>
  <text x="676" y="485" fill="#1f2937" fontSize="7" fontWeight="700" fontFamily="system-ui, sans-serif">Total TTC</text>
  <text x="790" y="485" fill="#1a56db" fontSize="7" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">564,00 EUR</text>
  <text x="502" y="514" fill="#1a56db" fontSize="6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAIEMENT</text>
  <text x="502" y="525" fill="#1f2937" fontSize="6.3" fontFamily="system-ui, sans-serif">Virement — IBAN FR76 0000 0000 0000 0000 · BIC ABCDFRPP</text>
  <text x="502" y="535" fill="#9ca3af" fontSize="6.3" fontFamily="system-ui, sans-serif">À régler le 15/12/2026</text>
  <rect x="502" y="550" width="296" height="3" fill="#e5e7eb"/>
  <rect x="502" y="559" width="236" height="3" fill="#e5e7eb"/>
  <rect x="502" y="568" width="176" height="3" fill="#e5e7eb"/>
  <rect x="850" y="186" width="230" height="420" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="205" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TABLEAU DES LIGNES</text>
  <text x="862" y="219" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Tableau principal des lignes — jusqu’à 7 colonnes.</text>
  <text x="862" y="230" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">En option : bandeaux par livraison ou par référence</text>
  <text x="862" y="241" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">de document, détail article de chaque ligne.</text>
  <line x1="850" y1="249" x2="1080" y2="249" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="266" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">REGROUPEMENT</text>
  <text x="1068" y="266" fill="#4a9eff" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">tout · rien</text>
  <rect x="864" y="274" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,279.5 L868.8,281.8 L872.8,277" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="283" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Regrouper par livraison</text>
  <rect x="864" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,296.5 L868.8,298.8 L872.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="300" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Regrouper par référence de document</text>
  <rect x="864" y="308" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,313.5 L868.8,315.8 L872.8,311" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="317" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Regrouper par commande</text>
  <rect x="864" y="325" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="881" y="334" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Saut de page par livraison</text>
  <text x="1068" y="334" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">masqué par défaut</text>
  <line x1="850" y1="345" x2="1080" y2="345" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="363" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COLONNES</text>
  <text x="1068" y="363" fill="#4a9eff" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">tout · rien</text>
  <rect x="864" y="371" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,376.5 L868.8,378.8 L872.8,374" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="380" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">N° de ligne</text>
  <rect x="864" y="388" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,393.5 L868.8,395.8 L872.8,391" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="397" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Désignation</text>
  <rect x="864" y="405" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,410.5 L868.8,412.8 L872.8,408" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="414" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Quantité</text>
  <rect x="864" y="422" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,427.5 L868.8,429.8 L872.8,425" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="431" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Unité</text>
  <rect x="864" y="439" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,444.5 L868.8,446.8 L872.8,442" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="448" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Prix unitaire</text>
  <rect x="864" y="456" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="881" y="465" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Prix unitaire net</text>
  <text x="1068" y="465" fill="#64748b" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">masqué par défaut</text>
  <rect x="864" y="473" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,478.5 L868.8,480.8 L872.8,476" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="482" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Montant</text>
  <rect x="864" y="490" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,495.5 L868.8,497.8 L872.8,493" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="499" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">TVA</text>
  <line x1="850" y1="510" x2="1080" y2="510" stroke="#1f2937" strokeWidth="1"/>
  <text x="862" y="528" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉTAIL DE CHAQUE LIGNE</text>
  <rect x="864" y="536" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,541.5 L868.8,543.8 L872.8,539" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="545" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Description de l’article</text>
  <rect x="864" y="553" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M866.5,558.5 L868.8,560.8 L872.8,556" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="881" y="562" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Période de facturation</text>
  <text x="240" y="630" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODIFIER LE BLOC — UN BLOC LIBRE</text>
  <rect x="240" y="640" width="470" height="250" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="660" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Bloc paiement</text>
  <rect x="336.8" y="647" width="179" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="337.8" y="648" width="38" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="356.8" y="661.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Simple</text>
  <line x1="376.8" y1="651" x2="376.8" y2="665" stroke="#334155" strokeWidth="1"/>
  <text x="446.3" y="661.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Avancé (éléments et chemins)</text>
  <rect x="591" y="648" width="107" height="20" rx="5" fill="url(#lptf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="644.5" y="661.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Appliquer au modèle</text>
  <line x1="240" y1="676" x2="710" y2="676" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="692" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AJOUTER AU BLOC</text>
  <text x="252" y="703" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">ou glissez-le sur « + ajouter ici »</text>
  <rect x="250" y="710" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="714" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="724" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">Aa</text>
  <text x="276" y="724.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Un libellé et une valeur</text>
  <rect x="250" y="736" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="740" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="750" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">¶</text>
  <text x="276" y="750.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Un texte</text>
  <rect x="250" y="762" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="766" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="776" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">▤</text>
  <text x="276" y="776.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Une liste</text>
  <rect x="250" y="788" width="178" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="792" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="802" fill="#4a9eff" fontSize="7" textAnchor="middle" fontFamily="system-ui, sans-serif">§</text>
  <text x="276" y="802.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Une mention légale</text>
  <text x="252" y="824" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRÊTS À L’EMPLOI</text>
  <rect x="250" y="830" width="178" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <rect x="255" y="838" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="848" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">★</text>
  <text x="276" y="843" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Coordonnées bancaires</text>
  <text x="276" y="854" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">IBAN, BIC et titulaire du compte</text>
  <rect x="250" y="864" width="178" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="255" y="872" width="14" height="14" rx="3" fill="rgba(74,158,255,0.15)" stroke="none" strokeWidth="1"/>
  <text x="262" y="882" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">★</text>
  <text x="276" y="877" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions de paiement</text>
  <text x="276" y="888" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">seulement s’il y en a</text>
  <rect x="438" y="684" width="166" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="439" y="685" width="74" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="476.0" y="698.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tel qu’imprimé</text>
  <line x1="514" y1="688" x2="514" y2="702" stroke="#334155" strokeWidth="1"/>
  <text x="559.0" y="698.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Sur la page (PDF)</text>
  <rect x="438" y="714" width="262" height="166" rx="4" fill="#ffffff"/>
  <rect x="448" y="726" width="242" height="14" rx="3" fill="none" stroke="#cbd5e1" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="569.0" y="736" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ ajouter ici</text>
  <rect x="448" y="746" width="242" height="50" rx="3" fill="none" stroke="#c4b5fd" strokeWidth="1"/>
  <text x="454" y="756" fill="#7c3aed" fontSize="6.5" fontFamily="system-ui, sans-serif">seulement quand l’IBAN a une valeur</text>
  <text x="454" y="769" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">IBAN FR76 0000 0000 0000 0000</text>
  <text x="454" y="780" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">BIC ABCDFRPP</text>
  <text x="454" y="791" fill="#1f2937" fontSize="7.5" fontFamily="system-ui, sans-serif">ACME Industries</text>
  <rect x="448" y="804" width="242" height="18" rx="3" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2" strokeDasharray="3 2"/>
  <text x="569.0" y="816.5" fill="#1a56db" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">déposez-le ici</text>
  <rect x="448" y="832" width="242" height="14" rx="3" fill="none" stroke="#cbd5e1" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="569.0" y="842" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ ajouter ici</text>
  <path d="M422,879 C468,874 458,844 478,820" fill="none" stroke="#4a9eff" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#lptf-drag)"/>
  <text x="722" y="630" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ONGLET TEXTES IMPRIMÉS</text>
  <rect x="722" y="640" width="358" height="250" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="734" y="648" width="148" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="767.5" y="662.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Mise en page</text>
  <rect x="802" y="649" width="79" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="841.5" y="662.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Textes imprimés</text>
  <line x1="722" y1="676" x2="1080" y2="676" stroke="#1f2937" strokeWidth="1"/>
  <rect x="732" y="686" width="98" height="28" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="740" y="698" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête</text>
  <text x="740" y="709" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">15 textes</text>
  <rect x="808" y="693" width="16" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="816.0" y="703.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="732" y="718" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="730" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Parties</text>
  <text x="740" y="741" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">11 textes</text>
  <rect x="732" y="750" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="762" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes</text>
  <text x="740" y="773" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">8 textes</text>
  <rect x="732" y="782" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="794" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Totaux</text>
  <text x="740" y="805" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">10 textes</text>
  <rect x="732" y="814" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="826" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Paiement</text>
  <text x="740" y="837" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">9 textes</text>
  <rect x="732" y="846" width="98" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="740" y="858" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="system-ui, sans-serif">Seulement les mo…</text>
  <text x="740" y="869" fill="#94a3b8" fontSize="7" fontFamily="system-ui, sans-serif">1</text>
  <rect x="840" y="686" width="230" height="20" rx="4" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="846" y="699.5" fill="#cbd5e1" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEXTE</text>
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
  <text x="26" y="129" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Toute la page sur une bande</text>
  <text x="26" y="142" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">style, couleur, logo, dates,</text>
  <text x="26" y="154" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">décimales</text>
  <line x1="206" y1="136.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lptf-arrow)"/>
  <rect x="16" y="262" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sections, ordre d’impression</text>
  <text x="26" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune dit ce qu’elle affiche ;</text>
  <text x="26" y="302" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">glissées, ajoutées, retirées</text>
  <line x1="206" y1="284.0" x2="254" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lptf-arrow)"/>
  <rect x="16" y="760" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="775" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Blocs prêts à l’emploi</text>
  <text x="26" y="788" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ceux de NomaUBL, ou des éléments</text>
  <text x="26" y="800" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">simples, glissés sur « + ajouter ici »</text>
  <line x1="206" y1="782.0" x2="250" y2="879" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lptf-arrow)"/>
  <rect x="1114" y="158" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="173" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le vrai PDF au centre</text>
  <text x="1124" y="186" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la facture exemple, une vraie</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">facture ou son propre UBL · FR / EN</text>
  <line x1="1114" y1="180.0" x2="750" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lptf-arrow)"/>
  <rect x="1114" y="336" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="351" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un clic sur la page choisit</text>
  <text x="1124" y="364" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la section ; ses options à côté,</text>
  <text x="1124" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune affichée ou masquée</text>
  <line x1="1114" y1="358.0" x2="1080" y2="346" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lptf-arrow)"/>
  <rect x="1114" y="750" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="765" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Textes imprimés, EN et FR</text>
  <text x="1124" y="778" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le texte par défaut affiché, une</text>
  <text x="1124" y="790" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modification signalée et annulable</text>
  <line x1="1114" y1="772.0" x2="1070" y2="799" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lptf-arrow)"/>
</svg>

L'onglet **Mise en page** présente les réglages de la page dans un bandeau, les sections dans l'ordre d'impression à gauche, **le vrai PDF au centre** et les options de la section choisie à côté — voir [Mise en page](#visual-builder). L'onglet **Textes imprimés** remplace les mots imprimés par le PDF — voir [Textes imprimés](#libelles).

---

## Résolution d'une mise en page

Au moment du rendu PDF d'une facture, NomaUBL parcourt une chaîne en trois temps pour choisir la mise en page :

1. Le **document** de la facture (lu depuis `F564231.UHTMPL`) a une propriété `pdfTemplate` — si elle est renseignée, c'est ce nom qui s'applique.
2. À défaut, c'est la propriété `defaultPdfTemplate` du modèle **`global`** qui s'applique — réglée sur cette page avec **En faire celui par défaut**.
3. À défaut, la mise en page intégrée **`built-in`** s'applique — toujours présente, jamais supprimable.

Cette troisième étape sert de valeur de repli. Une nouvelle installation renseigne `defaultPdfTemplate` avec **`built-in-modern`** : ses PDF sortent dans le style moderne avant même la création d'une mise en page.

---

## Actions de la barre supérieure

| Action | Effet |
|---|---|
| **Choisir un modèle…** | Ouvre un modèle du catalogue. |
| **Copier** | Duplique le modèle sous un nouveau nom (lettres, chiffres, « . », « - » et « _ »). C'est ainsi qu'on dérive une mise en page modifiable de `built-in` ou de `built-in-modern`, ou une variante d'un modèle existant. |
| **En faire celui par défaut** | Écrit le nom du modèle dans `global.defaultPdfTemplate` : les documents sans `pdfTemplate` explicite l'utilisent alors. |
| **Supprimer** | Supprime le modèle après confirmation ; un document qui l'utilise prend celui par défaut. Non proposé sur les modèles propres à NomaUBL. |
| **Annuler** / **Enregistrer** | Dans l'en-tête de la page ; un modèle *modifié, non enregistré* est signalé, et quitter la page ou ouvrir un autre modèle demande confirmation. |

---

## Le catalogue

Le catalogue réunit toutes les mises en page enregistrées et les deux mises en page propres à NomaUBL.

- **`built-in`** et **`built-in-modern`** — en lecture seule, décrites par *Bundled default PDF template* et *Bundled modern PDF template*. *Copier* est la seule manière d'en dériver une mise en page modifiable.
- **par défaut** — la mise en page utilisée par les documents sans `pdfTemplate` explicite. Une seule mise en page porte cette mention à un instant donné.
- **Description** — l'usage de la mise en page, affiché avec son nom et dans le sélecteur *Modèle PDF* d'un document.

---

## Style — classique ou moderne \{#style\}

Une mise en page est dessinée dans l'un des deux styles, au choix de **Style** (*Classique* / *Moderne*) dans les [réglages de la page](#template-settings). Le style ne modifie que le dessin : sections, options, libellés, couleur d'accent, logo et formats des nombres et des dates restent identiques, si bien qu'un modèle passe d'un style à l'autre sans rien perdre. Les modèles existants conservent la mise en page classique ; la mise en page livrée **`built-in-modern`** est l'équivalent moderne de `built-in`, avec des dates au format `dd/MM/yyyy`.

<svg viewBox="0 0 1000 620" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs><marker id="pdfmod-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker></defs>
  <rect x="300" y="20" width="400" height="580" rx="6" fill="#ffffff" stroke="#cbd5e1" strokeWidth="1"/>
  <rect x="318" y="40" width="64" height="26" rx="4" fill="#e2e8f0" stroke="none" strokeWidth="1"/>
  <text x="350" y="57" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="middle">LOGO</text>
  <text x="682" y="48" fill="#0f766e" fontSize="8" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">FACTURE</text>
  <text x="682" y="70" fill="#0f172a" fontSize="17" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">FA-2026-001234</text>
  <rect x="318" y="84" width="364" height="40" rx="5" fill="#0f766e" stroke="none" strokeWidth="1"/>
  <text x="328" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Date d'émission</text>
  <text x="328" y="115" fill="#ffffff" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">24/05/2026</text>
  <text x="419" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Date d'échéance</text>
  <text x="419" y="115" fill="#ffffff" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">23/06/2026</text>
  <text x="510" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Période</text>
  <text x="510" y="115" fill="#ffffff" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">05/2026</text>
  <text x="601" y="99" fill="#ccfbf1" fontSize="7" fontFamily="system-ui, sans-serif">Net à payer</text>
  <text x="601" y="115" fill="#ffffff" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">1 500,00 €</text>
  <rect x="318" y="136" width="178" height="82" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="151" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">VENDEUR</text>
  <text x="328" y="166" fill="#0f172a" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">ACME Industries SA</text>
  <text x="328" y="179" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 rue de Rivoli, 75001 Paris</text>
  <text x="328" y="195" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN  123 456 789</text>
  <text x="328" y="207" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">N° TVA  FR12 123456789</text>
  <rect x="504" y="136" width="178" height="82" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="514" y="151" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">CLIENT</text>
  <text x="514" y="166" fill="#0f172a" fontSize="10" fontFamily="system-ui, sans-serif" fontWeight="700">Beta SARL</text>
  <text x="514" y="179" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">12 rue de Rivoli, 75001 Paris</text>
  <text x="514" y="195" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">SIREN  987 654 321</text>
  <text x="514" y="207" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">N° TVA  FR98 987654321</text>
  <text x="318" y="234" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Commande 4500012 · Réf. acheteur ACH-77</text>
  <rect x="318" y="244" width="364" height="18" rx="3" fill="#f1f5f9" stroke="none" strokeWidth="1"/>
  <text x="326" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700">Description</text>
  <text x="520" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Qté</text>
  <text x="580" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Prix unitaire</text>
  <text x="632" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">Montant</text>
  <text x="676" y="256" fill="#334155" fontSize="7.5" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">TVA</text>
  <text x="326" y="278" fill="#0f172a" fontSize="9" fontFamily="system-ui, sans-serif" fontWeight="600">Caisses de transport</text>
  <text x="520" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">20</text>
  <text x="580" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">50,00</text>
  <text x="632" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">950,00</text>
  <text x="676" y="278" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">20 %</text>
  <text x="326" y="292" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">Code article CR-20 · Origine France · N° ligne client 10</text>
  <rect x="326" y="298" width="70" height="13" rx="6" fill="#ccfbf1" stroke="none" strokeWidth="1"/>
  <text x="361" y="308" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="600" textAnchor="middle">Remise −5 %</text>
  <line x1="318" y1="318" x2="682" y2="318" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="326" y="334" fill="#0f172a" fontSize="9" fontFamily="system-ui, sans-serif" fontWeight="600">Livraison express</text>
  <text x="520" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">1</text>
  <text x="580" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">300,00</text>
  <text x="632" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">300,00</text>
  <text x="676" y="334" fill="#334155" fontSize="8.5" fontFamily="system-ui, sans-serif" textAnchor="end">20 %</text>
  <text x="326" y="348" fill="#64748b" fontSize="7.2" fontFamily="system-ui, sans-serif">Période 01/05/2026 – 31/05/2026</text>
  <line x1="318" y1="358" x2="682" y2="358" stroke="#e2e8f0" strokeWidth="1"/>
  <rect x="318" y="372" width="190" height="46" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="386" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">Détail de la TVA</text>
  <text x="328" y="400" fill="#475569" fontSize="7.5" fontFamily="ui-monospace, monospace">S · 20 %   1 250,00   250,00</text>
  <rect x="318" y="424" width="190" height="46" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="438" fill="#0f766e" fontSize="7" fontFamily="system-ui, sans-serif" fontWeight="700">PAIEMENT</text>
  <text x="328" y="452" fill="#475569" fontSize="7.5" fontFamily="system-ui, sans-serif">Mode  Virement</text>
  <text x="328" y="464" fill="#475569" fontSize="7" fontFamily="ui-monospace, monospace">IBAN  FR76 3000 1007 9412 3456 7890 185</text>
  <rect x="520" y="372" width="162" height="98" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="530" y="390" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Total HT</text>
  <text x="672" y="390" fill="#334155" fontSize="8" fontFamily="system-ui, sans-serif" textAnchor="end">1 250,00</text>
  <text x="530" y="405" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Total TVA</text>
  <text x="672" y="405" fill="#334155" fontSize="8" fontFamily="system-ui, sans-serif" textAnchor="end">250,00</text>
  <text x="530" y="420" fill="#475569" fontSize="8" fontFamily="system-ui, sans-serif">Total TTC</text>
  <text x="672" y="420" fill="#334155" fontSize="8" fontFamily="system-ui, sans-serif" textAnchor="end">1 500,00</text>
  <rect x="526" y="440" width="150" height="22" rx="4" fill="#0f766e" stroke="none" strokeWidth="1"/>
  <text x="534" y="455" fill="#ffffff" fontSize="8" fontFamily="system-ui, sans-serif" fontWeight="700">Net à payer</text>
  <text x="670" y="455" fill="#ffffff" fontSize="9" fontFamily="system-ui, sans-serif" fontWeight="700" textAnchor="end">1 500,00 €</text>
  <rect x="318" y="482" width="364" height="30" rx="5" fill="#f8fafc" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="328" y="501" fill="#475569" fontSize="7.2" fontFamily="system-ui, sans-serif">Conditions de paiement : 30 jours net. Pénalités de retard : 3 fois le taux légal.</text>
  <line x1="318" y1="570" x2="682" y2="570" stroke="#e2e8f0" strokeWidth="1"/>
  <text x="318" y="584" fill="#94a3b8" fontSize="6.5" fontFamily="system-ui, sans-serif">ACME Industries SA  ·  SA  ·  SIREN 123456789  ·  N° TVA FR12 123456789</text>
  <text x="682" y="584" fill="#94a3b8" fontSize="6.5" fontFamily="system-ui, sans-serif" textAnchor="end">FA-2026-001234  ·  Page 1 / 1</text>
  <rect x="20" y="36" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="52" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">En-tête</text>
  <text x="30" y="66" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">logo du vendeur · numéro</text>
  <line x1="240" y1="55" x2="316" y2="53" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="20" y="86" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="102" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Bandeau des repères</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dates, période, net à payer</text>
  <line x1="240" y1="105" x2="316" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="20" y="158" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="174" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Cartes vendeur et client</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">identifiants alignés</text>
  <line x1="240" y1="177" x2="316" y2="177" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="20" y="478" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="494" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Notes</text>
  <text x="30" y="508" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sur toute la largeur</text>
  <line x1="240" y1="497" x2="316" y2="497" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="262" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="278" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Lignes entières</text>
  <text x="770" y="292" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">jamais coupées entre deux pages</text>
  <line x1="760" y1="281" x2="684" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="312" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="328" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Détails sous l'article</text>
  <text x="770" y="342" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pleine largeur · remises en étiquettes</text>
  <line x1="760" y1="331" x2="600" y2="306" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="400" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="416" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">TVA et paiement</text>
  <text x="770" y="430" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à côté des totaux</text>
  <line x1="760" y1="419" x2="684" y2="420" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
  <rect x="760" y="558" width="220" height="38" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="770" y="574" fill="currentColor" fontSize="11" fontFamily="system-ui, sans-serif" fontWeight="700">Pied de page</text>
  <text x="770" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mentions légales · page n / N</text>
  <line x1="760" y1="577" x2="684" y2="578" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pdfmod-arrow)"/>
</svg>

Dans le style moderne :

- **En-tête** — le logo, puis la nature et le numéro du document en haut ; le nom et l'adresse du vendeur figurent dans sa carte, plus bas, sans répétition. En l'absence de section *Parties*, l'en-tête les imprime lui-même, avec les identifiants du vendeur.
- **Bandeau des repères** — date d'émission, date d'échéance, période et net à payer, sur la couleur d'accent.
- **Cartes vendeur et client** — côte à côte, identifiants alignés (SIREN, n° de TVA, adresse électronique, n° fiscal), contact et e-mail ; les autres références (commande, référence acheteur…) suivent sous les cartes.
- **Lignes** — une ligne n'est jamais coupée entre deux pages ; son détail (code article, origine, ligne client, période…) court sous l'article sur toute la largeur, et les remises et frais de ligne s'affichent en étiquettes.
- **TVA et paiement** — un *Détail de la TVA* placé juste avant les *Totaux* et un *Paiement* placé juste après s'impriment à gauche d'un encadré des totaux qui se termine par le net à payer ; placés ailleurs, chacun s'imprime seul.
- **Notes** — sur toute la largeur.
- **Pied de page** — sur chaque page : la mention légale du vendeur (nom, forme juridique, SIREN, n° de TVA) à gauche, le numéro du document et *Page n / N* à droite.

Les sections libres [`block`](#sections-block--composition-libre-pilotée-par-xpath) gardent le même dessin dans les deux styles. Sur une couleur d'accent claire, le texte imprimé dessus passe en foncé pour rester lisible. Chaque mot ajouté par le style moderne fait partie des [textes imprimés](#libelles) du modèle.

---

## Mise en page \{#visual-builder\}

L'onglet **Mise en page** est l'endroit où un modèle se modifie, le PDF toujours sous les yeux.

:::info[Le PDF lisible affiche les libellés, pas les codes]
Les champs codifiés n'affichent que leur libellé lisible — type de facture, profil, mode de paiement, catégories de note, références de document et identifiants d'article ne portent plus le code brut (*Paiement : Virement*, pas *Paiement : 30 — Virement* ; une note affiche *Informations de paiement —*, pas *[PMD] Informations de paiement —*). Les codes restent dans l'UBL pour le traitement automatique.
:::

| Zone | Contenu |
|---|---|
| **Le bandeau du haut** | Les réglages de toute la page : **Style**, **Couleur**, **Logo**, **Dates**, **Décimales** des montants, prix et quantités, *Supprimer les zéros inutiles* — voir [Réglages de la page](#template-settings). |
| **À gauche — les sections** | Les sections du modèle dans l'ordre d'impression, chacune indiquant ce qu'elle affiche ; déplacées par glisser-déposer, retirées, ou ajoutées par *Ajouter une section* (les types de section que le modèle n'utilise pas encore) et un bloc libre. |
| **Au centre — le vrai PDF** | Le PDF que NomaUBL dessine avec le modèle en cours de modification, un instant après chaque changement. Un clic sur une section du PDF la choisit. |
| **À droite — les options** | Les options de la section choisie, *Affiché* ou *Masqué*, regroupées comme le PDF les imprime, celles *masquées par défaut* signalées. Un bloc libre, ou l'option de bloc d'une section, ouvre l'[éditeur de bloc](#block-editor) par **Modifier le bloc**. |

### Le PDF au centre

Le PDF est dessiné à partir de la **Facture exemple**, d'**Une facture** de la base, ou de **Mon UBL…** — un fichier UBL à soi —, en français ou en anglais. Avec un UBL à soi, l'éditeur de bloc propose aussi les chemins de cet UBL. Rien de l'exemple n'est conservé avec le modèle.

### Enregistrer et annuler

**Enregistrer**, dans l'en-tête de la page, écrit le modèle ; **Annuler** écarte toutes les modifications depuis le dernier enregistrement. Un modèle aux modifications non enregistrées est signalé *modifié, non enregistré*, et ouvrir un autre modèle ou quitter la page demande confirmation.

---

## Deux types de sections

Une mise en page est une suite de sections. Deux familles cohabitent dans un même modèle.

### Sections prédéfinies — éléments de mise en page éprouvés

Neuf sections prédéfinies réordonnables couvrent la forme standard d'un PDF de facture : **Header**, **Parties**, **Agent**, **Line Table**, **Document Allowances**, **VAT Breakdown**, **Totals**, **Payment**, **Notes**. Chacune dessine la partie correspondante d'une facture EN 16931 ; ses options, à côté du PDF, règlent ce qu'elle affiche intégré.

Les options sont regroupées comme le PDF les imprime — *Header* en ses informations du document et son bloc fournisseur, *Line Table* en ses en-têtes de groupe, ses colonnes et ses détails de ligne.

#### Options de chaque section prédéfinie

Liste complète des options par section prédéfinie :

- **Header** — neuf options d'informations du document (numéro de facture, date d'émission, date d'échéance, références contrat / avis d'expédition (BT-16) / commande / acheteur, type de facture, profil ID), plus six options du fournisseur (adresse, SIREN, forme légale, TVA, téléphone, e-mail).
- **Parties** — boîtes Client et Livraison, avec bascules séparées pour SIREN, TVA, adresse, identifiant de localisation et un switch principal *Show Delivery box* (désactivé, la mise en page rend un bloc Client en colonne unique). La boîte Livraison affiche le nom du destinataire (repli sur `ID: …` si seul l'identifiant de site est renseigné), la rue complète, le code postal + ville et le pays — comme la boîte Client ; son identifiant est libellé d'après son schéma (SIRET, GLN…), *Identifiant* quand le schéma est inconnu. La boîte Client imprime aussi le contact de l'acheteur — *Contact name*, *Phone*, *Email*, chacun avec son option, actives par défaut — quand la facture le porte ; sur une facture d'autofacturation, c'est là qu'apparaît le contact de la société émettrice.
- **Line Table** — bascules d'en-tête de groupe (*Delivery group*, *Page break per delivery*, *Document Reference group* et *Group by order* — un troisième bandeau sous ceux de la livraison et de la référence de document, qui réunit sur une ligne les numéros de commande de l'acheteur et du vendeur : *Référence Cde Client : … Numéro de commande : …*), deux options par ligne, actives par défaut — *Order line number* imprime le numéro de ligne client (*N° ligne client*) sous chaque ligne, *Customer Order Reference* imprime la référence de commande client avec la commande de vente sous chaque ligne quand *Group by order* est désactivé (sinon le bandeau de commande la porte ; un modèle enregistré avant cette option la considère comme active), des bascules de colonnes (`Line #`, `Description`, `Quantity`, `Unit`, `Unit Price`, `Net unit price`, `Amount`, `Tax`) — la colonne *Unit price* (BT-146) affiche la quantité de base quand elle diffère de 1 (`40,49 / 100`) ; la colonne **Net unit price** (montant de ligne ÷ quantité, soit le prix une fois les remises et charges de ligne intégrées) est **désactivée par défaut**, le prix de l'article seul restant la mise en page standard ; les sous-lignes couvrent le nombre réel de colonnes, masquer ou ajouter une colonne ne les décale donc jamais — et dix bascules de sous-détail pour les métadonnées de ligne (BT-127, BT-134/135, **avis d'expédition de la ligne** (EXT-FR-FE-BG-07), **BT-155 — Code article vendeur**, BT-156, BT-157, BT-158, **BT-159 — Pays d'origine** *(imprime le nom complet du pays résolu depuis la liste des pays partagée — pas le code ISO)*, remises / charges, propriétés additionnelles d'article). Le bandeau de commande suit les mêmes règles de réinitialisation que les autres : un changement de livraison réimprime les deux fils internes, un changement de référence de document réimprime le bandeau de commande.
- **Document Allowances** — bascules de colonnes pour type, motif, montant, taxe.
- **VAT Breakdown** — bascules de colonnes pour catégorie, taux, base imposable, montant de TVA (une colonne d'exemption apparaît automatiquement quand elle est présente).
- **Totals** — sept bascules de lignes couvrant la pile complète (Total HT, Allowances, Charges, Tax Exclusive, Total Tax, Total TTC, Amount Payable).
- **Payment** — bascules pour moyen de paiement / IBAN / BIC / mention de conditions de paiement.
- **Notes** — bascule unique pour développer les préfixes `[PMD]` / `[PMT]` à partir du catalogue *note-types*.

### Sections block — composition libre pilotée par XPath

La nouvelle section **`block`** est une primitive pilotée par XPath qui permet de composer toute mise en page non couverte par les sections prédéfinies. Un block est un arbre de nœuds typés :

| Type | Usage |
|---|---|
| `text` | Chaîne littérale. |
| `field` | Rend une valeur XPath, avec libellé inline optionnel et sélecteur de format — `date`, `currency`, `number`, `percent`. |
| `image` | Insère une image (logo, filigrane, signature). |
| `spacer` / `hr` | Espace vertical ou filet horizontal. |
| `row` / `column` | Conteneur avec contrôles `align` (`start` / `center` / `end`) et `gap`. `align: end` et `align: center` réduisent la ligne à environ 50 % pour qu'une paire *libellé + valeur* reste groupée plutôt qu'étirée sur toute la page. |
| `repeat` | XPath retournant une NodeList ; le `child` du block est rendu une fois par occurrence. |
| `if` | XPath retournant un booléen ; le `child` du block est rendu si vrai, masqué sinon. |
| `table` | Grille `lignes × colonnes` avec bordures de cellules optionnelles et ligne d'en-tête stylée. Définir `xpath` la fait itérer (une ligne par occurrence), les enfants servant de modèle à chaque ligne. |
| `note` | Un bloc **Note (par code)** — choisissez un code dans la liste de référence `note-types` ; le rendu repère le `cbc:Note` qui porte le marqueur `#CODE#` correspondant et affiche son corps sur place. Permet de désactiver la section Notes globale et de poser chaque note exactement où elle doit aller (en-tête, entre les parties, près des totaux, dans une colonne). |

Plusieurs blocks peuvent coexister dans un même modèle — par exemple un pour des mentions légales françaises, un pour une table structurée de conditions de paiement, un pour un filigrane image. Chaque block a un `name` utilisateur affiché à côté de la ligne de section dans l'éditeur ; un modèle qui contient trois blocks se lit ainsi `Block · payment-terms`, `Block · legal-mentions`, `Block · watermark`.

#### Conventions XPath dans un block

- Le **sélecteur** garde les préfixes de namespace `cbc:` / `cac:` — requis par le moteur namespace-aware ; un XPath saisi à la main sans préfixe ne correspondra à rien.
- Les sélections sont émises en **`/*/<chemin-complet>`** pour être indépendantes de la racine du document (le même chemin s'applique à `Invoice` comme à `CreditNote`).
- À l'intérieur d'un ancêtre itérant (un `repeat` ou une `table` munie d'un `xpath`), le sélecteur supprime en plus le chemin de l'itérateur pour que les cellules enfants démarrent en XPath **relatif** (`cbc:TaxAmount` plutôt que `/*/cac:TaxTotal/cac:TaxSubtotal/cbc:TaxAmount`). Les modèles de ligne restent ainsi portables quand l'itérateur change.

---

## L'éditeur de bloc \{#block-editor\}

Un bloc libre, ou l'option de bloc d'une section (voir [Slots de section](#section-slots)), ouvre l'**éditeur de bloc** par **Modifier le bloc** ; **Appliquer au modèle** reporte le bloc dans le modèle.

Le bloc se modifie **tel qu'imprimé**, avec les valeurs de la facture (une liste montre son premier élément), ou **sur la page (PDF)**, dessiné par NomaUBL un instant après chaque changement. Les éléments s'ajoutent en langage courant :

| Élément | Ce qu'il imprime |
|---|---|
| **Un libellé et une valeur** | « Lot : L2026-0412 » — une valeur de la facture avec son nom. |
| **Un texte** | Une phrase à soi qui peut contenir des valeurs : « Livré le `{date}` », imprimée avec les formats de date et de nombre du modèle. |
| **Côte à côte** | Quelques éléments sur une ligne. |
| **Une liste** | Une par élément : les lignes, les lignes de TVA, les attributs d'une ligne… |
| **Une mention légale** | Une des notes de la facture, par son type. |
| **Une image** | Un logo, un tampon, une signature. |
| **Un trait de séparation** / **Un espace** | Un trait fin sur la largeur, un espace vide. |

**Prêts à l'emploi** propose les blocs de NomaUBL — coordonnées bancaires, conditions de paiement, livraison, attributs d'article. Un élément se place là où un **+ ajouter ici** est choisi, après l'élément choisi, ou à la fin ; un glisser-déposer sur un *+ ajouter ici* le déplace. L'élément choisi présente son **Libellé**, sa **Valeur** (choisie dans la facture par son nom — *Chercher une valeur : nom, BT-…, exemple*), quand il est **Affiché** (*Toujours*, *Seulement quand il y a une valeur*), son **Aspect** (taille, gras, italique, couleur d'accent) et comment il est **Écrit** (date, montant, nombre, pourcentage, tel quel).

**Avancé (éléments et chemins)** garde le bloc sous forme d'arbre d'éléments avec leurs chemins — les types des [sections block](#sections-block--composition-libre-pilotée-par-xpath) (text, field, image, row, column, table, repeat, if, spacer, trait, note). Chaque élément se déplace vers le haut ou le bas, se met dans une ligne ou une colonne, sort de son conteneur ou se retire ; **Lu sous** fixe un chemin sous lequel tout le bloc est lu (vide : la facture).

---

## Réglages de la page \{#template-settings\}

Le bandeau en haut de l'onglet **Mise en page** porte les réglages appliqués à toute la mise en page :

| Réglage | Effet |
|---|---|
| **Style** | *Classique* ou *Moderne* — le dessin des sections ; voir [Style](#style). Un modèle sans choix explicite reste en *Classique*. |
| **Couleur** | La couleur d'accent des titres de section (CLIENT / LIVRAISON), du total mis en évidence, du soulignement de l'en-tête du tableau de lignes et du fond des lignes surlignées. Un hexa à 6 chiffres avec ou sans `#` ; la teinte de fond est dérivée automatiquement. Vide = bleu par défaut. |
| **Logo** | Dessine le logo de la société en haut du bloc vendeur, en page 1. Le fichier vient du *Logo path* de [Paramètres → Global → Traitement → PDF](../configuration/system/global.md), où un *Logo offset X (pt)* le décale aussi horizontalement et où *Logo width / height (pt)* fixent le cadre de mise à l'échelle (proportions conservées ; vide = 200 × 80 points au plus). PNG, JPG et GIF sont acceptés. |
| **Dates** | Le format de date appliqué dans tout le PDF — dates d'émission, d'échéance, de période et de livraison par ligne : `yyyy-MM-dd` (défaut), `dd/MM/yyyy`, `dd-MM-yyyy`, `MM/dd/yyyy`, `dd MMM yyyy`, `dd MMMM yyyy`. |
| **Décimales** — *montants* / *prix* / *qté* | Nombre de décimales imprimées par nature de nombre, chacune `auto` ou `0` à `6`. *Montants* couvre les montants de ligne, remises, lignes de TVA et totaux ; *prix* le prix de l'article, le prix unitaire net et la remise sur prix ; *qté* les quantités facturées. `auto` garde l'affichage standard (montants à 2 décimales, prix et quantités tels que dans l'UBL). Un nombre fixe est arrondi au plus proche, la moitié s'éloignant de zéro, comme l'exige l'AFNOR. |
| *Supprimer les zéros inutiles* | Supprime les zéros décimaux de fin sur les montants, prix unitaires et quantités — un montant rond s'imprime `23` au lieu de `23.00`. Désactivé par défaut. S'applique en plus de *Décimales*, au tableau de lignes, au bloc des totaux et aux PDF lisible et à l'écran. |

---

## Textes imprimés \{#libelles\}

Tous les textes imprimés par le générateur PDF — en-tête du document, parties, tableau des lignes, détail des lignes, récapitulatif TVA, totaux, paiement et pied de page, y compris les mots propres au style moderne (vendeur, contact, e-mail, lignes du paiement, détail de la TVA, page…) — peuvent être remplacés **par modèle PDF et par langue**, dans l'onglet **Textes imprimés** :

- le PDF reste à côté des textes, regroupés par partie (*En-tête*, *Parties*, *Lignes*, *Détail des lignes*, *TVA*, *Totaux*, *Paiement*, *Pied de page*, *Autres*), chacun avec son texte anglais et son texte français, le texte par défaut affiché ;
- *Seulement les modifiés* restreint la liste ; un texte modifié est signalé, et **Revenir au texte par défaut** le rétablit ;
- **Copier les textes de…** reprend les textes remplacés d'un autre modèle PDF.

Un client qui préfère *N° de facture* à *N° facture UBL* l'obtient sur son seul modèle ; les autres modèles gardent le texte par défaut. Le catalogue complet, avec le texte EN / FR par défaut de chaque clé, est disponible via `GET /api/pdf-templates/labels`.

---

## Slots de section \{#section-slots\}

Au-delà des bascules de préréglage, trois sections proposent des **slots nommés**, chacun contenant un arbre de blocs complet (texte, champ, ligne, colonne, tableau, répéter, si, note, …) édité sur place avec le même constructeur. Un slot place un bloc là où, sinon, aucun point d'ancrage n'existe, sans intercaler une section *Bloc* autonome entre deux sections natives :

| Section | Slots |
|---|---|
| **En-tête** | *Pied gauche* (sous le bloc fournisseur) et *Pied droit* (sous Profile ID) — par ex. une ligne TVA intra-UE sous l'adresse fournisseur, une mention de conditions de paiement sous Profile ID. |
| **Parties** | *Pied client* et *Pied livraison*, placés à l'intérieur de chaque encart (qui partagent sa largeur de cellule et sa police). |
| **Boîte des totaux** | *Avant totaux* (au-dessus du tableau des totaux) et *Après totaux* (en dessous). |

Comme la section `block` racine, un slot s'affiche parmi les options de la section avec **Modifier le bloc**, qui ouvre l'[éditeur de bloc](#block-editor) sur lui.

---

## API REST

La page lit et écrit via les endpoints de templates standards — mêmes routes que les autres types de ressources.

| Méthode + chemin | Rôle |
|---|---|
| `GET /api/templates` | Liste tous les modèles ; la page filtre par `type = pdf-template`. |
| `GET /api/templates/{nom}` | Charge une mise en page (le JSON figure dans la propriété `template`). |
| `POST /api/templates` | Crée une mise en page. |
| `POST /api/templates/{from}/copy/{to}` | Duplique (Copier). |
| `PUT /api/templates/{nom}` | Enregistre les modifications. |
| `DELETE /api/templates/{nom}` | Supprime une mise en page. Les noms réservés `built-in` et `built-in-modern` sont rejetés. |
| `POST /api/pdf-templates/preview` | Rend un JSON `pdfTemplate` arbitraire face à une facture d'exemple — le PDF dessiné au centre de la page. |
| `PUT /api/templates/global` (avec `defaultPdfTemplate`) | Derrière *En faire celui par défaut*. |

---

## Conseils & bonnes pratiques

- **Partir d'une mise en page livrée via Copier.** `built-in` (classique) et `built-in-modern` sont des bases solides — préférer les dériver par copie et ajustement des options plutôt que de partir d'un modèle vide.
- **Un seul modèle, plusieurs documents.** Pour chaque variante de facture (standard, avoir, reçu destinataire …), privilégier un modèle partagé plutôt qu'un JSON inline par document. Le bénéfice : un point d'édition unique quand les mentions légales ou le jeu de colonnes évoluent.
- **Désigner un défaut tôt.** Marquer une mise en page comme défaut avant le branchement des documents spécifiques aux clients — chaque nouveau document utilise alors ce défaut implicitement, et la propriété `pdfTemplate` explicite reste réservée aux vraies variantes.
- **Utiliser `block` pour ce que les sections prédéfinies ne couvrent pas.** Mentions légales personnalisées, pieds de page spécifiques à un pays, blocs de signature structurés, filigranes — autant de cas mieux traités par un `block` que par une section prédéfinie.
- **Travailler sur le PDF.** Cliquer une section sur le PDF, changer ses options et voir le PDF redessiné est le moyen le plus rapide d'arriver à une mise en page.
- **Vérifier sur une vraie facture.** *Une facture* ou *Mon UBL…* dessine le modèle avec de vraies données — noms longs, nombreuses lignes, plusieurs taux de TVA — avant de l'utiliser.
- **Laisser telles quelles les mises en page propres à NomaUBL.** Elles sont en lecture seule pour cette raison — `built-in` est la valeur de repli au bout de la chaîne de résolution.
