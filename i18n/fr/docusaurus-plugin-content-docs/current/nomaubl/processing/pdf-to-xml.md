---
title: PDF vers XML
description: "PDF vers XML de NomaUBL : convertir un PDF texte ou un PDF JD Edwards balisé par étapes (Facture et clé, Identification, Lignes, Récap. TVA, Résultat), régler la clé du document, l'identification, le tableau et le récapitulatif TVA en choisissant les lignes du PDF — sans saisir d'expression régulière —, contrôler les lignes de chaque facture par rapport à son total, puis enregistrer les réglages dans un document."
keywords: [NomaUBL, PDF vers XML, source PDF, PDF texte, PDF JD Edwards, manifeste, lignes d'en-tête, récapitulatif TVA, clé de facture, recherche de société, SIRET, SIREN, numéro de TVA, codes BT, termes métier, résultat par facture, mapping, SAP, NetSuite, ERP sur mesure]
---

# PDF vers XML

La page **PDF vers XML** affiche le XML produit par un PDF, pour démarrer ou ajuster le mapping d'un [document à source PDF](../management/documents.md#extraction-pdf). Elle convertit un **PDF texte** issu de n'importe quel système — JD Edwards, SAP, NetSuite, ERP sur mesure ou outil de facturation — ou un **PDF JD Edwards balisé**, avec ou sans les réglages d'un document, et enregistre dans le document les réglages essayés sur la page. Une conversion n'enregistre rien : la page est un outil de mise au point.

La barre choisit le PDF, sa nature et le document dont les réglages s'appliquent ; le travail se fait ensuite par **étapes**, présentées en cartes en haut de la page — **Facture et clé**, **Identification**, **Lignes**, **Récap. TVA**, **Résultat** —, chacune indiquant ce qu'elle a trouvé. Les lignes du PDF s'affichent à gauche, colorées selon ce que les réglages en font ; les réglages de l'étape choisie se trouvent à côté. Chaque choix est essayé aussitôt sur le PDF.

Accès : **Paramétrage → Documents → PDF vers XML**. Un document ouvre aussi la page sur lui-même avec **Le régler depuis un PDF**, à l'étape *Identification* de l'[éditeur de documents](../management/documents.md#identification-table).

---

## Vue d'ensemble

<svg viewBox="0 0 1320 626" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lpxf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lpxf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lpxf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lpxf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="592" rx="14" fill="url(#lpxf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">PDF vers XML</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Comment un PDF devient le XML que lit son mapping : la facture, la société, le tableau des lignes, le récapitulatif de TVA.</text>
  <rect x="1001" y="37" width="79" height="20" rx="5" fill="url(#lpxf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1040.5" y="50.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer…</text>
  <rect x="886" y="37" width="107" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="939.5" y="50.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger le XML</text>
  <rect x="794" y="38" width="84" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="836.0" y="50.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non enregistré</text>
  <line x1="220" y1="76" x2="1100" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240.0" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="254.0" cy="103" r="7" fill="none" stroke="#c084fc" strokeWidth="1"/>
  <text x="267.0" y="106" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURE ET CLÉ</text>
  <text x="250.0" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">FA2026-0142 · RI · 00001</text>
  <text x="250.0" y="132" fill="#fb923c" fontSize="7.5" fontFamily="system-ui, sans-serif">Une facture par PDF</text>
  <line x1="399.4" y1="113.0" x2="409.4" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="410.4" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="424.4" cy="103" r="7" fill="none" stroke="#c084fc" strokeWidth="1"/>
  <text x="437.4" y="106" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="420.4" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">7 champs sur 9 renseignés</text>
  <line x1="569.8" y1="113.0" x2="579.8" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="580.8" y="88" width="158.4" height="50" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <circle cx="594.8" cy="103" r="7" fill="none" stroke="#fb923c" strokeWidth="1"/>
  <text x="607.8" y="106" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES</text>
  <text x="590.8" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">4 ligne(s) trouvée(s)</text>
  <text x="590.8" y="132" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">5–6 · « Total HT »</text>
  <line x1="740.1999999999999" y1="113.0" x2="750.1999999999999" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="751.2" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="765.2" cy="103" r="7" fill="none" stroke="#fb923c" strokeWidth="1"/>
  <text x="778.2" y="106" fill="#fb923c" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉCAP. TVA</text>
  <text x="761.2" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">1 taux de TVA trouvé(s)</text>
  <line x1="910.6" y1="113.0" x2="920.6" y2="113.0" stroke="#475569" strokeWidth="1"/>
  <rect x="921.6" y="88" width="158.4" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="935.6" cy="103" r="7" fill="none" stroke="#4ade80" strokeWidth="1"/>
  <text x="948.6" y="106" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉSULTAT</text>
  <text x="931.6" y="121" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">1 facture(s) · 4 ligne(s)</text>
  <text x="931.6" y="132" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Les lignes concordent avec…</text>
  <rect x="240" y="150" width="840" height="34" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="157" width="88" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="294.0" y="170.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⤒ Un autre PDF</text>
  <text x="348" y="170.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">invoice-0142.pdf</text>
  <rect x="458" y="156" width="136" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="459" y="157" width="54" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="486.0" y="170.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF texte</text>
  <line x1="514" y1="160" x2="514" y2="174" stroke="#334155" strokeWidth="1"/>
  <text x="554.0" y="170.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF JD Edwards</text>
  <rect x="920" y="156" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929" y="170.2" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">invoices</text>
  <text x="1058" y="170.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="912" y="170.5" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Réglages de</text>
  <rect x="240" y="196" width="500" height="400" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="215" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LIGNES DU PDF</text>
  <rect x="618" y="203" width="112" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="619" y="204" width="40" height="20" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="639.0" y="217.0" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lignes</text>
  <line x1="660" y1="207" x2="660" y2="221" stroke="#334155" strokeWidth="1"/>
  <text x="681.0" y="217.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Le PDF</text>
  <line x1="702" y1="207" x2="702" y2="221" stroke="#334155" strokeWidth="1"/>
  <text x="716.0" y="217.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML</text>
  <text x="610" y="217" fill="#4a9eff" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">choix : Lignes à ignorer</text>
  <line x1="240" y1="228" x2="740" y2="228" stroke="#1f2937" strokeWidth="1"/>
  <text x="350" y="248.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">1</text>
  <text x="362" y="248.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">ACME Industries</text>
  <text x="680" y="248.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">FACTURE</text>
  <text x="350" y="265.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">2</text>
  <text x="362" y="265.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">12 rue des Lilas, 75011 Paris</text>
  <text x="350" y="283.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">3</text>
  <text x="362" y="283.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Facture n° : FA2026-0142</text>
  <text x="600" y="283.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Date : 15/11/2026</text>
  <text x="350" y="300.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">4</text>
  <text x="362" y="300.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Client : Beta SARL</text>
  <text x="600" y="300.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">N° client : 4102</text>
  <rect x="356" y="306.0" width="372" height="17.5" fill="rgba(74,158,255,0.13)"/>
  <rect x="356" y="306.0" width="3" height="17.5" fill="#4a9eff"/>
  <text x="332" y="318.0" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">EN-TÊTE</text>
  <text x="350" y="318.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">5</text>
  <text x="362" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Article</text>
  <text x="432" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Désignation</text>
  <text x="562" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Qté</text>
  <text x="600" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Prix unit.</text>
  <text x="680" y="318.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Montant</text>
  <rect x="356" y="323.5" width="372" height="17.5" fill="rgba(74,158,255,0.13)"/>
  <rect x="356" y="323.5" width="3" height="17.5" fill="#4a9eff"/>
  <text x="350" y="335.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">6</text>
  <text x="362" y="335.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">(EUR, HT)</text>
  <rect x="356" y="341.0" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="341.0" width="3" height="17.5" fill="#4ade80"/>
  <text x="332" y="353.0" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">LIGNE · 2</text>
  <text x="350" y="353.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">7</text>
  <text x="362" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">A-100</text>
  <text x="432" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Équerre acier</text>
  <text x="562" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">10</text>
  <text x="600" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">12,50</text>
  <text x="680" y="353.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">125,00</text>
  <rect x="356" y="358.5" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="358.5" width="3" height="17.5" fill="#4ade80"/>
  <text x="350" y="370.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">8</text>
  <text x="362" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">A-220</text>
  <text x="432" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Jeu de charnières</text>
  <text x="562" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">4</text>
  <text x="600" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">30,00</text>
  <text x="680" y="370.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">120,00</text>
  <rect x="356" y="376.0" width="3" height="17.5" fill="#64748b"/>
  <text x="332" y="388.0" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">IGNORÉE</text>
  <text x="350" y="388.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">9</text>
  <text x="362" y="388.3" fill="#64748b" fontSize="9" fontFamily="ui-monospace, monospace">Sous-total pièces</text>
  <line x1="362" y1="385.0" x2="456.86" y2="385.0" stroke="#64748b" strokeWidth="1"/>
  <text x="680" y="388.3" fill="#64748b" fontSize="9" fontFamily="ui-monospace, monospace">245,00</text>
  <line x1="680" y1="385.0" x2="713.48" y2="385.0" stroke="#64748b" strokeWidth="1"/>
  <rect x="356" y="393.5" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="393.5" width="3" height="17.5" fill="#4ade80"/>
  <text x="332" y="405.5" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">LIGNE · 2</text>
  <text x="350" y="405.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">10</text>
  <text x="362" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">S-010</text>
  <text x="432" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Installation</text>
  <text x="562" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">1</text>
  <text x="600" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">180,00</text>
  <text x="680" y="405.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">180,00</text>
  <rect x="356" y="411.0" width="372" height="17.5" fill="rgba(50,215,75,0.09)"/>
  <rect x="356" y="411.0" width="3" height="17.5" fill="#4ade80"/>
  <text x="350" y="423.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">11</text>
  <text x="362" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">S-020</text>
  <text x="432" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Déplacement</text>
  <text x="562" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">1</text>
  <text x="600" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">45,00</text>
  <text x="680" y="423.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">45,00</text>
  <rect x="356" y="428.5" width="3" height="17.5" fill="#fb923c"/>
  <rect x="356" y="428.5" width="372" height="2" fill="#fb923c"/>
  <text x="332" y="440.5" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">FIN</text>
  <text x="350" y="440.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">12</text>
  <text x="362" y="440.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Total HT</text>
  <text x="680" y="440.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">470,00</text>
  <rect x="356" y="446.0" width="372" height="17.5" fill="rgba(168,85,247,0.12)"/>
  <rect x="356" y="446.0" width="3" height="17.5" fill="#c084fc"/>
  <text x="332" y="458.0" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">EN-TÊTE TVA</text>
  <text x="350" y="458.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">13</text>
  <text x="362" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Taux TVA</text>
  <text x="432" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Base</text>
  <text x="562" y="458.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">TVA</text>
  <rect x="356" y="463.5" width="372" height="17.5" fill="rgba(168,85,247,0.12)"/>
  <rect x="356" y="463.5" width="3" height="17.5" fill="#c084fc"/>
  <text x="332" y="475.5" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">TAUX TVA</text>
  <text x="350" y="475.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">14</text>
  <text x="362" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">20,00</text>
  <text x="432" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">470,00</text>
  <text x="562" y="475.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">94,00</text>
  <rect x="356" y="481.0" width="3" height="17.5" fill="#c084fc"/>
  <rect x="356" y="481.0" width="372" height="2" fill="#c084fc"/>
  <text x="332" y="493.0" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" textAnchor="end" fontFamily="system-ui, sans-serif">FIN TVA</text>
  <text x="350" y="493.0" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">15</text>
  <text x="362" y="493.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Total TTC</text>
  <text x="680" y="493.3" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">564,00</text>
  <text x="350" y="510.5" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="ui-monospace, monospace">16</text>
  <text x="362" y="510.8" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">Règlement par virement</text>
  <rect x="356" y="376.0" width="372" height="17.5" rx="0" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 2"/>
  <rect x="628" y="377.5" width="92" height="14.5" rx="4" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="674.0" y="388.0" fill="#e2e8f0" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Garder la ligne 9</text>
  <rect x="752" y="196" width="328" height="400" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="764" y="215" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LIGNES</text>
  <line x1="752" y1="228" x2="1080" y2="228" stroke="#1f2937" strokeWidth="1"/>
  <text x="764" y="244" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Le tableau des lignes : choisissez chaque réglage,</text>
  <text x="764" y="255" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">les lignes du PDF montrent ce qu’il donne.</text>
  <rect x="762" y="268" width="308" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="776" cy="282" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="285" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="285.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">En-tête du tableau</text>
  <rect x="1009" y="274" width="53" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1035.5" y="286.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Changer</text>
  <text x="772" y="300" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">lignes 5 à 6 · commence à « Article »</text>
  <rect x="762" y="315" width="308" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="776" cy="329" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="332" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="332.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Fin des lignes</text>
  <rect x="1009" y="321" width="53" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1035.5" y="333.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Changer</text>
  <text x="772" y="347" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ligne 12 « Total HT »</text>
  <rect x="762" y="362" width="308" height="58" rx="8" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="776" cy="376" r="6.5" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="776" y="379" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <text x="789" y="379.5" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes à ignorer</text>
  <text x="879.64" y="379.5" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">facultatif</text>
  <rect x="1009" y="368" width="53" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1035.5" y="380.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Terminé</text>
  <text x="772" y="395" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">Cliquez les lignes du tableau qui ne sont pas des lignes</text>
  <text x="772" y="406" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">de facture (un sous-total, un titre) ; un nouveau clic la garde.</text>
  <rect x="762" y="429" width="308" height="50" rx="8" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="772" y="444" fill="#4ade80" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">4 ligne(s) trouvée(s)</text>
  <text x="875.96" y="444" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">· 1 ligne(s) ignorée(s)</text>
  <text x="772" y="457" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Somme des lignes 470,00 = Total_HT 470,00 ✓</text>
  <text x="772" y="470" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Essayé tout de suite sur ce PDF — pas encore enregistré.</text>
  <text x="762" y="497" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QUE DISENT LES RÉGLAGES</text>
  <text x="762.0" y="513" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉBUT DU TABLEAU</text>
  <rect x="762.0" y="518" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770.0" y="531.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Article</text>
  <text x="921.0" y="513" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES D’EN-TÊTE</text>
  <rect x="921.0" y="518" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="531.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">2</text>
  <text x="762.0" y="551" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FIN DU TABLEAU</text>
  <rect x="762.0" y="556" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770.0" y="569.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Total HT</text>
  <text x="921.0" y="551" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES IGNORÉES</text>
  <rect x="921.0" y="556" width="149.0" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="929.0" y="569.5" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">^Sous-total pièces</text>
  <rect x="16" y="92" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Réglage par étapes</text>
  <text x="26" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque étape résume ce</text>
  <text x="26" y="132" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">qu’elle a trouvé</text>
  <line x1="206" y1="114.0" x2="244.0" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpxf-arrow)"/>
  <rect x="16" y="300.0" width="190" height="56" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="315.0" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque ligne en couleur</text>
  <text x="26" y="328.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">En-tête · Ligne · Ignorée · Fin,</text>
  <text x="26" y="340.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">récap. TVA — selon ce que les</text>
  <text x="26" y="352.0" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">réglages lisent du PDF</text>
  <line x1="206" y1="328.0" x2="270" y2="315.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpxf-arrow)"/>
  <rect x="16" y="432.5" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="447.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Choix sur les lignes mêmes</text>
  <text x="26" y="460.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un glisser sur l’en-tête, un clic</text>
  <text x="26" y="472.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sur la ligne qui suit les lignes</text>
  <line x1="206" y1="454.5" x2="402" y2="388.0" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpxf-arrow)"/>
  <rect x="1114" y="92" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="107" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Résultat : lignes et total</text>
  <text x="1124" y="120" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les lignes de chaque facture</text>
  <text x="1124" y="132" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comparées à son total</text>
  <line x1="1114" y1="114.0" x2="1074.0" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpxf-arrow)"/>
  <rect x="1114" y="311" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="326" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un réglage à la fois</text>
  <text x="1124" y="339" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">En-tête du tableau, Fin des lignes,</text>
  <text x="1124" y="351" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Lignes à ignorer : essai immédiat</text>
  <line x1="1114" y1="333.0" x2="1070" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpxf-arrow)"/>
  <rect x="1114" y="509" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="524" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aucune expression régulière</text>
  <text x="1124" y="537" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à saisir : elles s’écrivent</text>
  <text x="1124" y="549" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">d’après les lignes choisies</text>
  <line x1="1114" y1="531.0" x2="1070" y2="529" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lpxf-arrow)"/>
</svg>

---

## La barre et les étapes \{#steps\}

| Commande | Description |
|---|---|
| **Choisir un PDF** / **Un autre PDF** | Sélectionne le PDF sur le poste et le convertit aussitôt ; son nom s'affiche à côté du bouton. |
| **PDF texte** / **PDF JD Edwards** | La nature du PDF — voir [Source](#source). |
| **Réglages de** | **Réglages par défaut**, ou le document dont les réglages sont chargés et essayés. |
| *Non enregistré* | Affiché dès qu'un réglage est modifié sur la page : il est essayé aussitôt, mais pas encore enregistré. |
| **Télécharger le XML** | Enregistre le XML produit par le PDF. |
| **Enregistrer…** | Garde les réglages dans un document — voir [Enregistrer dans un document](#save). |

Chaque étape se nomme et indique ce qu'elle a trouvé :

| Étape | La carte affiche |
|---|---|
| **Facture et clé** | La clé du document lue (numéro · type · société), *Numéro n · Type t* quand le numéro se sépare, *n facture(s)* quand le PDF est découpé en factures, sinon *Une facture par PDF*. |
| **Identification** | *n champs sur m renseignés*. |
| **Lignes** | *n ligne(s) trouvée(s)*, avec les lignes d'en-tête et le début du tableau. PDF texte uniquement. |
| **Récap. TVA** | *n taux de TVA trouvé(s)*, ou *Non réglé*. PDF texte uniquement. |
| **Résultat** | *n facture(s) · n ligne(s)*, *Les lignes concordent avec le total…* ou *n facture(s) à vérifier*. |

Le volet de gauche présente le PDF en **Lignes** (chaque ligne numérotée, avec ce que les réglages en font), **Le PDF** (la page telle qu'imprimée, pour comparer) ou **XML** ; un PDF JD Edwards en **Éléments**, **Le PDF** ou **XML**. Pendant le choix d'un réglage, le volet l'indique (*choix : Lignes à ignorer*) et les lignes ne répondent que pour lui.

---

## Source \{#source\}

| Commande | Description |
|---|---|
| **Nature du PDF** | **PDF texte** (PDF dont le texte est sélectionnable, quel que soit l'outil qui l'a produit) ou **PDF JD Edwards** (impression BI Publisher / JD Edwards portant ses balises de sections et de champs). |
| **Réglages de** | **Réglages par défaut**, ou un document dont les réglages sont chargés et essayés. Le choix d'un document fixe aussi la nature du PDF : *PDF texte* pour une source PDF, *PDF JD Edwards* sinon, avec le manifeste du [dossier surveillé](../management/watched-folders.md) qui utilise le document. |

Un PDF numérisé (images sans texte) est refusé avec le message *no text found … (scanned or empty PDF?)*.

### PDF JD Edwards \{#jde-pdf\}

Avec **PDF JD Edwards**, la barre ajoute deux commandes, et les étapes **Lignes** et **Récap. TVA** sont masquées — les sections et les champs viennent des balises :

| Commande | Description |
|---|---|
| **Manifeste** | Chemin sur le serveur du manifeste qui nomme les balises ; vide = noms du dictionnaire de données. **Parcourir** ouvre les dossiers du serveur de NomaUBL. |
| **Manifeste de départ** | Télécharge un manifeste construit à partir du PDF, à compléter. |

Un PDF sans balises JD Edwards affiche *Aucune balise JD Edwards dans ce PDF : la compression PDF doit être désactivée dans l'INI JDE.*

Un PDF JD Edwards se traite aussi directement depuis [Traiter](./document.md) sur un document à source XML : il est converti avec la clé de facture du document et le manifeste de son dossier surveillé.

---

## Facture et clé \{#invoice\}

La première étape règle la **clé du document** — le numéro de facture (DOC), son type (DCT), sa société (KCO) — puis la façon dont le PDF est lu.

### PDF texte

| Commande | Description |
|---|---|
| **Numéro de facture** | Lu dans le PDF (un élément de son XML), ou *Aucun*. Un numéro tel que `36834.FU` (chiffres puis lettres) ou `FU-36834` est séparé en **Numéro** et **Type**, tous deux lus à partir du libellé imprimé avant la valeur. |
| **Type de document** | *PDF* (un élément), *Du numéro* (les lettres du numéro lu), *Fixe* (par ex. `RI`) ou *Aucun*. Quand le numéro lu ne contient pas de type, la page le signale. |
| **Société** | *PDF*, *Fixe* ou *Aucun* — ou recherchée, voir [Société](#company). |
| **Plusieurs factures** | Pour un PDF qui contient plusieurs factures : le numéro qui commence chacune — **⌖** le choisit sur les lignes, ou **Découper sur ce numéro** construit la règle à partir du libellé du numéro de facture ; la carte affiche alors *n facture(s)*. *Une facture par PDF* si vide. |
| **Seulement les PDF contenant** | Un texte que contiennent les PDF de ce document — un fichier qui ne le contient pas est refusé ; **⌖** le choisit sur les lignes. |
| **Pages lues** | Seules les pages qui contiennent ce texte sont lues (une impression qui contient un relevé et la facture ne garde que les pages de la facture) ; la page indique combien de pages du PDF le contiennent. |

### PDF JD Edwards

| Commande | Description |
|---|---|
| **Clé de facture** | Pour un état qui ne suit pas la présentation standard de la facture : la `section:champ` qui porte le numéro de facture, affichée avec le nombre de valeurs distinctes. Donne un `<Invoice>` par valeur (clé de découpage `Invoice`). *Aucune (sections standard)* garde la présentation standard ; un état qui imprime des totaux ou des lignes avant son premier en-tête se convertit aussi, ces blocs restant à la racine du XML. |
| **Clé de découpage**, **N° de document**, **Type de document** | Choisis parmi les éléments du XML. La carte affiche *n facture(s)*. |

### Société \{#company\}

| Commande | Description |
|---|---|
| **Trouver la société par** | *Non recherchée*, *Numéro de TVA*, *SIRET* ou *SIREN*. |
| **Identifiant dans la facture** | Affiché quand la société est recherchée : l'élément qui porte l'identifiant. La page affiche la société trouvée parmi les [sociétés fournisseur](../ubl-tools/ubl-defaults/suppliers-companies.md) (`→ 00001`), ou la raison de l'absence de correspondance. |
| **Société** | Quand la société n'est pas recherchée : un code société fixe, ou un élément du XML. |

---

## Identification \{#identification\}

L'étape **Identification** règle le reste de F564230 pour chaque document — activité, type, numéro client, montant, dates du document et d'échéance, code de routage, établissement, type de traitement : chaque champ lu dans le PDF (un élément de son XML) ou une valeur fixe, avec à côté ce qu'il lit dans ce PDF (*= valeur*, ou *ne lit rien dans ce PDF*).

**⌖** (*Choisir sa valeur sur les lignes*), à côté d'un champ, choisit sa valeur dans le PDF : cliquer la valeur sur sa ligne, puis indiquer ce qu'il faut lire — *la date*, *le montant*, *ses chiffres*, *ses lettres*, *la valeur*, *jusqu'à la fin de la ligne*, *ce texte*, *le texte de sa cellule* — et **Lire ainsi**. Le choix devient une règle du document (un champ d'extraction PDF), son expression régulière construite à partir du libellé de la ligne, et rejoint la liste **Règles lues dans le PDF**, où chacune se modifie (**Changer sa règle**) ou se retire. Les règles qui fixent l'activité ou le type selon une condition restent dans l'[éditeur de documents](../management/documents.md#rules) (*+ n règle(s) par condition, dans l'éditeur de documents*). L'étape se termine par le **Format des dates** lues.

---

## Lignes \{#lines\}

Le tableau des lignes de facture d'un PDF texte se règle **un réglage à la fois** : on choisit une carte, et les lignes du PDF répondent pour elle seule.

| Carte | Réglage |
|---|---|
| **En-tête du tableau** | *Glissez sur les lignes d'en-tête du tableau — ou cliquez-la quand il n'en a qu'une.* |
| **Fin des lignes** | *Cliquez la première ligne après la dernière ligne de facture.* |
| **Lignes à ignorer** *(facultatif)* | *Cliquez les lignes du tableau qui ne sont pas des lignes de facture (un sous-total, un titre) ; un nouveau clic la garde.* |

Chaque ligne affiche alors, dans sa couleur, ce que les réglages en font — *En-tête*, *Ligne*, *Ignorée*, *Fin* —, et l'étape indique *n ligne(s) trouvée(s) · n ligne(s) ignorée(s)* et rapproche la somme des lignes du total (*Somme des lignes … = … ✓*). Chaque choix est *essayé tout de suite sur ce PDF — pas encore enregistré* ; **Changer** reprend une carte. Aucune expression régulière n'est saisie : la page écrit la règle la plus courte qui trouve la ligne, chiffres remplacés par `\d+`. Les règles écrites à partir des clics restent lisibles et modifiables sous **Ce que disent les réglages** — **Début du tableau**, **Lignes d'en-tête**, **Fin du tableau**, **Lignes ignorées**.

Un tableau imprimé en plusieurs sections, chacune fermée par un sous-total, demande **Lignes ignorées** : les lignes du tableau qui ne sont pas des lignes de facture (par ex. `^Sous total`). Le tableau est alors lu jusqu'au bout : placer **Fin des lignes** sur la ligne qui suit la dernière section. Les valeurs imprimées sur une ligne ignorée restent disponibles comme champs du document. Quand l'en-tête occupe plusieurs lignes (**Lignes d'en-tête** à 2 ou plus), chaque ligne de facture porte aussi le titre de sa section, dans `<Section>`.

---

## Récapitulatif TVA \{#vat-summary\}

La carte **Son en-tête, ses colonnes et ses taux** règle le récapitulatif de TVA en trois clics : *Cliquez la ligne d'en-tête du récapitulatif de TVA*, *Cliquez sa dernière colonne* (un bouton par cellule d'en-tête — utile quand un autre bloc est imprimé à côté du récapitulatif), *Cliquez la première ligne après les taux*. Les lignes affichent *En-tête TVA*, *Taux TVA* et *Fin TVA* ; les taux deviennent `<Recap_TVA>/<Ligne_TVA>`, et la carte affiche *n taux de TVA trouvé(s)*. Sous *Ce que disent les réglages* : **Début du tableau TVA**, **Colonnes**, **Fin du tableau TVA**.

---

## Résultat \{#result\}

L'étape **Résultat** résume ce que le document traitera : *n facture(s) · n ligne(s)* et les taux de TVA trouvés ; **Télécharger le XML**, dans l'en-tête, enregistre le XML.

Pour un PDF texte, un tableau présente **chaque facture** du PDF :

<svg viewBox="0 0 1200 262" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="p2xr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="p2xr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="p2xr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="p2xr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="222" rx="14" fill="url(#p2xr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Résultat</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Le XML que le document traitera.</text>
  <text x="240" y="92" fill="#4ade80" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 facture(s) · 5 ligne(s)</text>
  <text x="240" y="114" fill="#f87171" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">2 facture(s) à vérifier</text>
  <text x="240" y="136" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">Montant_HT des lignes comparé à Total_HT</text>
  <rect x="470" y="80" width="470" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="480" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="576" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PAGES</text>
  <text x="628" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIGNES</text>
  <text x="680" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAUX DE TVA</text>
  <text x="764" y="97.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOMME DES LIGNES</text>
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
  <text x="470" y="220" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Un clic sur une ligne affiche cette facture dans le XML.</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Factures à vérifier</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans ligne ou sans concordance</text>
  <line x1="200" y1="113.0" x2="240" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes et total</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colonne et total trouvés seuls</text>
  <line x1="200" y1="177.0" x2="240" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Somme différente</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">somme et total en rouge</text>
  <line x1="1000" y1="137.0" x2="800" y2="158" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aucune ligne lue</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vérifier les repères du tableau</text>
  <line x1="1000" y1="207.0" x2="642" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#p2xr-arrow)"/>
</svg>

| Colonne | Description |
|---|---|
| **Facture** | La première valeur de la facture — en général son numéro. |
| **Pages** | Les pages du PDF occupées par la facture (`2-3`) ; pour un PDF d'une seule facture, son nombre de pages. |
| **Lignes** | Le nombre de lignes de facture lues ; en rouge quand il n'y en a aucune. |
| **Taux de TVA** | Le nombre de taux lus dans son récapitulatif TVA. |
| **Somme des lignes** | La somme d'une colonne de montant des lignes. |
| **Total** | Le total de la facture auquel cette somme est comparée. |

La colonne des lignes et le total ne sont pas des réglages : la page retient la paire qui concorde sur le plus grand nombre de factures — à égalité, la colonne qui porte le même nom que le total l'emporte — et l'indique au-dessus du tableau (*Montant_HT des lignes comparé à Total_HT*). Une facture sans ligne, ou dont les lignes ne donnent pas son total, a ses chiffres en rouge et entre dans le compte *N facture(s) à vérifier* ; dans le cas contraire, la page affiche *Les lignes concordent avec le total sur chaque facture*. Quand aucun total ne correspond à la somme des lignes, sur aucune facture, la page le signale et seules les factures sans ligne sont relevées.

Un clic sur une ligne du tableau affiche la facture correspondante dans le XML.

---

## Enregistrer dans un document \{#save\}

**Enregistrer…** demande où garder les réglages (*Garder ces réglages*) : **Dans un document existant** — par défaut celui choisi dans *Réglages de* ; quand les réglages y ont été lus, y enregistrer les remplace — ou **Dans un nouveau document**, avec un nom (lettres, chiffres, `-` et `_`) et une description, son XSLT UBL portant son nom (`<nom>.xsl`, à créer dans l'[éditeur XSL](../ubl-tools/xsl-editor.md#new-transform) si besoin). Seul ce qui a changé est écrit.

Pour un PDF texte : début, lignes d'en-tête, fin du tableau et lignes ignorées, récapitulatif TVA, découpage en factures, pages et PDF lus, clé du document et sa société (ou sa recherche), champs d'identification et règles lues dans le PDF. Un document sans clé de découpage reçoit `Document`, une par facture. Pour un PDF JD Edwards : la clé de facture, la clé de découpage, le n° de document, le type et la société (ou sa recherche).

L'indication *Non enregistré* disparaît après l'enregistrement. Les mêmes réglages se modifient ensuite dans le groupe [Extraction PDF](../management/documents.md#extraction-pdf) du document.

---

## Lecture d'un PDF texte \{#text-pdf-reading\}

La conversion reconstitue la mise en page et écrit ce qu'elle lit : valeurs libellées, blocs des parties, tableau des lignes, récapitulatif TVA et chaque ligne imprimée. Les règles générales sont décrites dans [Contenu du XML](../management/documents.md#extraction-pdf) ; les cas ci-dessous les complètent.

### Factures imprimées avec les codes des termes métier \{#business-term-codes\}

Certaines présentations impriment, à côté de chaque valeur, le code du terme métier de la norme : `Date d'échéance (BT-9)`, `Total TVA (BT-110)`, `Type de facture (BT-3)`. Une telle présentation est lue d'après ses libellés :

- **Le code est retiré du libellé.** Un code `(BT-…)`, `(BG-…)` ou `(EXT-FR-FE-…)`, en fin de libellé ou dans une cellule à part, est supprimé et le champ prend le nom du libellé : `Date d'échéance | (BT-9) | 31/01/2027` donne `<Date_d_échéance>`. Un code imprimé juste sous son libellé, en début de ligne suivante, est rattaché à ce libellé.
- **Les valeurs textuelles sont conservées.** Un libellé codé prend la cellule suivante comme valeur, quel que soit son contenu — devise, type de facture, moyen de paiement. Quand la cellule suivante est un autre libellé, le champ est écrit vide.
- **Le code entre parenthèses est aussi extrait seul.** Une valeur qui se termine par un code court donne un second élément nommé `…_code` : `Type de facture (BT-3) | Facture (380)` donne `<Type_de_facture>Facture (380)</Type_de_facture>` et `<Type_de_facture_code>380</Type_de_facture_code>` ; `Euro (EUR)` donne `EUR`. Pour une adresse électronique imprimée sous la forme `@dresse électronique | 400208435 (0225)`, l'élément `Adresse_électronique` garde l'identifiant et `…_code` son schéma.
- **Les valeurs imprimées sur plusieurs lignes sont réunies.** Une valeur longue renvoyée à la ligne est lue d'un seul tenant ; un long identifiant sans espace, coupé par la largeur de la colonne, est recollé sans espace.
- **Une ligne de codes sous un en-tête de tableau** (`TVA | (BT-118) | (BT-119) | …`) est supprimée : elle désigne les colonnes et ne porte aucune valeur.

Une URL, une URN ou un deux-points à l'intérieur d'une phrase entre parenthèses (`(ou : …`) n'est pas pris pour une paire *Libellé : valeur*.

### Blocs des parties \{#party-blocks\}

Un cadre de partie dont la première ligne est un titre de bloc — *Vendeur*, *Client*, *Acheteur*, *Fournisseur*, *Émetteur*, *Destinataire*, *Facturé à*, *Livraison*, *Livré à* — écrit ce titre dans `<Titre>` ; la ligne suivante est le `<Nom>` de la partie. Une ville suivie d'un code pays, `VILLE, FR`, donne `<Ville>` et `<Pays>`.

### Tableaux des lignes \{#line-tables\}

- **Une cellule par colonne.** Une ligne qui compte autant de cellules que l'en-tête compte de colonnes est lue cellule par cellule, dans l'ordre : un texte aligné à gauche sous un en-tête centré va dans sa propre colonne, et non dans la précédente.
- **Nom imprimé sur deux lignes.** Dans un tableau lu par position (en-tête sur plusieurs lignes, valeurs empilées sur leur ligne), une valeur répartie au-dessus et au-dessous de sa ligne — un nom long — reste dans sa colonne ; les autres valeurs empilées de la ligne gardent la leur et ne sont pas lues comme des titres de section.
- **Tableau poursuivi sur la page suivante.** Le pied de la page et l'en-tête de la page suivante — les lignes que les deux pages impriment à la même hauteur, chiffres mis à part (`Page 1 / 2`) — ne sont pas lus comme des lignes de facture.
- **En-tête réimprimé sur une page suivante.** Sur une facture de plusieurs pages, les champs d'en-tête qu'une page suivante imprime de nouveau ne sont lus qu'une fois : aucun second jeu de champs terminés par `_2`.
- **Récapitulatif TVA avec un en-tête sur deux lignes.** Les autres lignes d'un en-tête imprimé sur plusieurs lignes sont ignorées jusqu'au premier taux.

---

## Accès

- Les rôles prédéfinis *Développeur de la facturation électronique* et *Administrateur de la facturation électronique* donnent la page ; *Lecteur – toutes applications* l'ouvre sans rien modifier.
- NomaUBL applique aussi ses propres droits : la page suit le droit d'accès à la page **Process Document** des [rôles](../configuration/security/roles.md) de NomaUBL.

---

## Conseils & bonnes pratiques

- **Partir d'un vrai PDF de chaque présentation.** Un exemple par présentation suffit pour régler le tableau, le récapitulatif TVA et la clé. Un PDF de plusieurs factures est encore plus utile : l'étape **Résultat** les contrôle toutes d'un coup.
- **Choisir sur les lignes plutôt que saisir les ancres.** La page écrit la règle la plus courte qui trouve la ligne, chiffres remplacés par `\d+`, si bien que le PDF suivant de même présentation correspond aussi.
- **Contrôler l'étape Résultat avant d'enregistrer.** Les lignes de chaque facture doivent donner son total ; une facture en rouge signale une ancre qui manque des lignes ou un tableau qui se poursuit sur une autre page.
- **Passer à « Le PDF » quand une valeur semble fausse.** Il montre la page telle qu'imprimée, à côté des réglages, pour voir si une valeur est renvoyée à la ligne, empilée ou imprimée dans un autre bloc.
- **Rechercher la société quand une même présentation sert plusieurs sociétés.** La recherche par SIRET, SIREN ou numéro de TVA évite un document par société ; un identifiant absent des sociétés fournisseur arrête la facture.
- **Confier à « Mapper avec l'IA » les valeurs fusionnées par le convertisseur.** Ses [champs PDF](../ubl-tools/xsl-editor.md#ai-auto-map) sont enregistrés sur le document et apparaissent ici, sous *Règles lues dans le PDF*, à la conversion suivante.
