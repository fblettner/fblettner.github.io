---
title: Types de documents
description: "Configurer les sept codes de type de document NomaUBL qui structurent la réforme française de la facturation électronique / e-reporting : description, type par défaut, politique de transmission à la plateforme, mode de sortie, Schematron, Ghostscript, fichiers conservés et factures envoyées à l'acheteur par e-mail."
keywords: [NomaUBL, types de documents, facture par e-mail, B2B, B2G, B2C, B2BINT, OUTOFSCOPE, ARCHIVEONLY, e-invoicing, e-reporting, Chorus Pro, réforme facture électronique, JD Edwards, SAP, NetSuite]
---

# Types de documents

Le paramètre **Types de document** définit les sept codes de type de document utilisés dans l'ensemble de NomaUBL pour piloter la **Réforme française de la facturation électronique / e-reporting**.

## Rôle de la page

Lors du traitement d'un spool d'entrée, NomaUBL applique par défaut les **arguments d'exécution** passés au job (`Send to PA`, `Mode`, `Keep UBL`, etc.). Cette page permet de **surcharger ces arguments par défaut en fonction du code de type de document** détecté par NomaUBL dans le spool.

Le mécanisme est utile car **un même spool peut contenir plusieurs types de documents**. Exemple typique : un spool contient une facture **B2B** et une facture **B2C**. Sans surcharge par type, les deux factures héritent des mêmes arguments d'exécution ; avec cette page, il est possible — par exemple — de forcer l'envoi de la facture B2B vers la PA tout en conservant la facture B2C en local pour l'e-reporting uniquement.

Les sept codes sont fixés par la réglementation ; il n'est pas possible d'en ajouter ni d'en renommer. Ce qui est paramétrable ici est la **politique appliquée à chaque code** quand il apparaît dans un spool.

Cette page s'applique à des documents issus de n'importe quel système source — JD Edwards, SAP, NetSuite, ERP personnalisé — tant que la source est mappée vers UBL.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 454" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nldt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nldt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nldt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nldt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="408" rx="14" fill="url(#nldt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="62" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Facturation électronique</text>
  <text x="488.12" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="500.12" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Types de document</text>
  <rect x="899" y="62" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="108" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B, B2BINT, B2C, B2G, OUTOFSCOPE : libellés, transmission, défauts</text>
  <rect x="240" y="118" width="106" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="293.0" y="132.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <rect x="240" y="152" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="332" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <text x="482" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉFAUT</text>
  <text x="534" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLATEFORME</text>
  <text x="616" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODE</text>
  <text x="678" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GARDER UBL</text>
  <text x="744" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GARDER PDF</text>
  <text x="810" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHEMATRON</text>
  <text x="884" y="169.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <rect x="240" y="184" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">B2B</text>
  <text x="332" y="200.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Relève du e-invoicing</text>
  <rect x="482" y="189.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="493.0" y="200.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="534" y="189.0" width="56" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="562.0" y="200.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Transmis</text>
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
  <text x="332" y="230.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">e-invoicing — public</text>
  <rect x="482" y="219.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="230.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="219.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="571.5" y="230.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non transmis</text>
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
  <text x="332" y="260.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">B2B international</text>
  <rect x="482" y="249.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="260.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="249.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="571.5" y="260.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non transmis</text>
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
  <text x="332" y="290.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Ventes B2C</text>
  <rect x="482" y="279.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="290.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="279.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="571.5" y="290.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non transmis</text>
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
  <text x="332" y="320.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Hors réforme</text>
  <rect x="482" y="309.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="309.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="571.5" y="320.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non transmis</text>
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
  <text x="332" y="350.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Avoir interne</text>
  <rect x="482" y="339.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="339.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="571.5" y="350.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non transmis</text>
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
  <text x="332" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Hors facturation</text>
  <rect x="482" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="534" y="369.0" width="75" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="571.5" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non transmis</text>
  <text x="616" y="380.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Éclatement</text>
  <rect x="678" y="369.0" width="22" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="689.0" y="380.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">●</text>
  <rect x="744" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="755.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="810" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="821.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <rect x="884" y="369.0" width="22" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="380.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">○</text>
  <text x="240" y="410" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Une ligne ouvre sa fiche · Ce qu'il couvre : lecture seule</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sept codes</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modifiés, jamais ajoutés</text>
  <line x1="200" y1="117.0" x2="250" y2="170" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Par défaut</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le type d'un nouveau modèle</text>
  <line x1="200" y1="267.0" x2="480" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="1000" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier en lot</text>
  <text x="1010" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">plusieurs lignes d'un coup</text>
  <line x1="1000" y1="117.0" x2="346" y2="129" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Plateforme</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Transmis · Non transmis · Forcé…</text>
  <line x1="1000" y1="207.0" x2="565" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">E-mail</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">facture validée à l'acheteur</text>
  <line x1="1000" y1="287.0" x2="920" y2="266" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nldt-arrow)"/>
</svg>

---

## Les sept codes de type de document

| Code | Portée réglementaire |
|---|---|
| **B2B** | Concerne l'**e-invoicing**. |
| **B2G** | Concerne l'**e-invoicing — secteur public** (Chorus Pro). |
| **B2BINT** | Concerne l'**e-reporting** des ventes B2B internationales. |
| **B2C** | Concerne l'**e-reporting — Ventes B2C**. |
| **OUTOFSCOPE** | Hors périmètre de la Réforme française de la facturation électronique. |
| **ARCHIVEONLY** | Avoir interne (annulation REJETÉE/REFUSÉE) — pas de flux 1, pas de transmission (règle réglementaire **BR-FR-20**). |
| **DOCUMENT** | Document hors facturation. |

---

## La grille et la fiche \{#per-row-settings\}

Accès : **Paramétrage → Administration → Paramètres → Facturation électronique → Types de document**. La grille présente une ligne par code — aucun code ne s'ajoute ni ne se supprime —, **Modifier en lot** change plusieurs lignes d'un coup, et une ligne ouvre sa fiche (*Type de document*). Chaque champ, hors le code, agit comme une **surcharge de l'argument d'exécution correspondant** pour les documents qui portent ce code.

| Champ | Valeurs | Description |
|---|---|---|
| **Type de document** | fixe | L'un des sept codes réglementaires ci-dessus. En lecture seule. |
| **Description** | texte | Libellé affiché dans les documents et les écrans. Par défaut, la description réglementaire ci-dessus. |
| **Ce qu'il couvre** | lecture seule | La signification réglementaire du code. |
| **Par défaut** | case à cocher | Le type par lequel commence un nouveau modèle de document. **Un seul type est par défaut** : le cocher sur un autre type remplace l'ancien. |
| **Plateforme** | *Transmis* · *Non transmis* · *Forcé* · *En attente de revue* | Surcharge, par type, de l'argument d'exécution *envoi à la Plateforme Agréée* : *Transmis* = envoi ; *Non transmis* = pas d'envoi ; *Forcé* = **envoi** même quand l'argument d'exécution l'écarte ; *En attente de revue* = la facture est produite et validée, puis **retenue pour revue** au lieu d'être envoyée, et libérée depuis la carte *En attente de revue* du [tableau de bord IT](../../application/tech-dashboard.md). Par défaut : *Transmis* pour B2B, *Non transmis* pour tous les autres codes. Un type *Non transmis* est réellement non transmissible : **Renvoyer** n'est pas proposé sur ses factures et tout envoi manuel ou en masse est refusé. |
| **Mode** | *(défaut)* · *UBL* · *Éclatement* | Surcharge, par type, de l'argument d'exécution *Mode* : vide = **aucune surcharge** (le mode d'exécution est conservé) ; *UBL* = sortie UBL seule pour ce type ; *Éclatement* = sortie éclatée pour ce type. |
| **Schematron** | case à cocher | Applique les règles Schematron EN 16931 / CTC-FR aux factures de ce type. Activé par défaut pour B2B et B2G ; désactivé là où les règles françaises ne s'appliquent pas (B2C, B2BINT, hors champ…). |
| **Ghostscript** | case à cocher | Applique un **post-traitement Ghostscript** au PDF produit pour ce type (compression, linéarisation…), quel que soit l'argument d'exécution. Désactivé par défaut. |
| **Garder l'UBL** | case à cocher | Conserve le **fichier UBL** produit dans le répertoire de sortie après traitement. Activé par défaut. |
| **Garder le PDF** | case à cocher | Conserve le **fichier PDF** produit dans le répertoire de sortie après traitement. Désactivé par défaut. Pour un type traité en **mode UBL** (l'e-reporting B2C par exemple), la case **produit** aussi le PDF lisible et son XML d'index — comme le mode éclatement — et les copie dans le répertoire de sortie. |
| **E-mail** | case à cocher | Envoie chaque **facture validée** de ce type à son acheteur par e-mail, avec son PDF lisible — voir [Factures envoyées par e-mail](#email). Désactivé par défaut. |

Une modification part du type tel qu'il est enregistré : les champs non modifiés gardent leur valeur.

---

## Factures envoyées par e-mail \{#email\}

Quand **E-mail** est coché sur un type, chaque facture validée de ce type est envoyée à son acheteur par e-mail, avec son PDF lisible, indépendamment de l'envoi à la plateforme — typiquement pour les factures B2C et B2B internationales.

- **Destinataire** : l'e-mail de contact de l'acheteur (BT-58), sinon son adresse électronique de schéma `EM`. Une facture sans l'un ni l'autre n'est pas envoyée.
- **Objet et corps** : en français et en anglais, avec des variables (numéro, dates, montant, émetteur, client), réglés sous [Facturation électronique › Email](./einvoicing.md#email) ; un modèle de document peut définir les siens.
- **Statut** : une facture non transmise à la plateforme prend *Envoyée par e-mail* — ou *Echec d'envoi par e-mail* — comme statut final ; une facture également transmise à la plateforme garde le statut de la plateforme, l'e-mail étant inscrit dans son historique.
- **Une seule fois** : une facture déjà envoyée par e-mail n'est jamais renvoyée par une nouvelle exécution. **Envoyer par e-mail**, dans la fenêtre de la facture et sur E-Documents, la renvoie à la demande (action `invoice.email`).
- **Environnement de test** : [Redirect invoice emails to](./global.md#invoice-email-redirect) envoie tous les e-mails de factures vers une seule adresse.

Les e-mails passent par les réglages [E-mail](./global.md#email) (SMTP). Rien n'est envoyé tant qu'aucun type n'est coché.

---

## Conseils & bonnes pratiques

- **Traiter chaque champ hors Type de document / Description / Par défaut comme une surcharge d'argument d'exécution.** Quand aucune surcharge n'est nécessaire, laisser la valeur vide ou décochée — l'argument d'exécution s'applique alors par défaut.
- **Choisir comme type par défaut celui du flux dominant.** La plupart des installations retiennent `B2B` : un nouveau modèle de document commence alors en B2B.
- **Utiliser *Forcé* avec parcimonie.** Cette valeur surcharge l'argument d'exécution d'envoi et peut provoquer la transmission de factures dans des environnements supposés rester hors-ligne.
- **`ARCHIVEONLY` ne doit jamais atteindre la PA.** Ce code couvre les avoirs internes liés aux annulations (règle BR-FR-20) ; garder *Plateforme* sur *Non transmis*.
- **`OUTOFSCOPE` désigne les documents hors réforme.** Les conserver dans NomaUBL pour la traçabilité, mais ne pas les transmettre à une PA.
- **Laisser *Garder le PDF* désactivé**, sauf si un outillage aval consomme le PDF éclaté — son activation alourdit le répertoire de bursting et ralentit les opérations de purge.
- **N'activer Ghostscript qu'en cas de besoin.** Cette option ajoute une étape de post-traitement sur chaque document du type concerné, ce qui peut représenter une charge significative sur les spools volumineux.
- **Rediriger les e-mails avant de cocher E-mail sur un environnement de test** — [Redirect invoice emails to](./global.md#invoice-email-redirect).
