---
title: NomaUBL — la plateforme de facturation électronique unifiée
description: "NomaUBL relie n'importe quel ERP à la Réforme de la Facturation Électronique — génération UBL, validation amont, routage vers la Plateforme Agréée, suivi du cycle de vie et opérations dans une seule plateforme. Indépendante de la source, indépendante de la PA, prête pour la vague RFE 2026."
keywords: [NomaUBL, e-invoicing, e-reporting, Réforme de la Facturation Électronique, RFE, UBL, Plateforme Agréée, Plateforme de Dématérialisation Partenaire, PDP, JD Edwards, SAP, NetSuite, ERP personnalisé, Schematron, EN 16931, extended-ctc-fr, B2B, B2G, B2C, démarrer]
hide_table_of_contents: false
---

import Link from '@docusaurus/Link';

# NomaUBL

<div style={{padding: '36px 32px', borderRadius: '18px', margin: '8px 0 36px', background: 'linear-gradient(135deg, rgba(74,158,255,0.18) 0%, rgba(109,40,217,0.18) 100%)', border: '1px solid rgba(74,158,255,0.35)', position: 'relative', overflow: 'hidden'}}>
  <div style={{display: 'inline-block', padding: '4px 12px', borderRadius: '999px', background: 'rgba(74,158,255,0.2)', border: '1px solid rgba(74,158,255,0.4)', color: '#4a9eff', fontSize: '11px', fontWeight: 700, letterSpacing: '0.07em', textTransform: 'uppercase', marginBottom: '14px'}}>Réforme de la Facturation Électronique · vague 2026</div>
  <h2 style={{fontSize: '34px', lineHeight: '1.15', fontWeight: 800, margin: '0 0 14px', letterSpacing: '-0.02em'}}>Reliez n'importe quel ERP à la<br/><span style={{background: 'linear-gradient(135deg, #4a9eff, #c084fc)', WebkitBackgroundClip: 'text', WebkitTextFillColor: 'transparent', backgroundClip: 'text'}}>Réforme de la Facturation Électronique.</span></h2>
  <p style={{fontSize: '16px', lineHeight: '1.6', maxWidth: '740px', margin: '0 0 24px', opacity: 0.92}}>NomaUBL est la plateforme unifiée qui s'intercale entre votre système comptable et la Plateforme Agréée. Elle génère un UBL conforme depuis <b>n'importe quel ERP</b>, valide chaque facture en amont via XSD, Schematron et l'extension CTC française, transmet à <b>n'importe quelle plateforme agréée</b>, et suit chaque facture sur l'intégralité de son cycle de vie — dépôt, litige, paiement, annulation.</p>
  <div style={{display: 'flex', flexWrap: 'wrap', gap: '10px', marginBottom: '24px'}}>
    <span style={{padding: '7px 14px', borderRadius: '999px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.12)', fontSize: '12px', fontWeight: 600}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '6px', opacity: 0.8}}><path d="M21 8l-9-5-9 5v8l9 5 9-5z"/><path d="M3 8l9 5 9-5"/><path d="M12 13v9"/></svg>JD Edwards · SAP · NetSuite · ERP personnalisé</span>
    <span style={{padding: '7px 14px', borderRadius: '999px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.12)', fontSize: '12px', fontWeight: 600}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '6px', opacity: 0.8}}><circle cx="12" cy="12" r="9"/><path d="M8 12.5l2.5 2.5 5.5-6"/></svg>EN 16931 + extended-ctc-fr</span>
    <span style={{padding: '7px 14px', borderRadius: '999px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.12)', fontSize: '12px', fontWeight: 600}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '6px', opacity: 0.8}}><path d="M9 2v6M15 2v6"/><path d="M7 8h10v2a5 5 0 0 1-10 0z"/><path d="M12 15v7"/></svg>Plateforme Agréée enfichable</span>
    <span style={{padding: '7px 14px', borderRadius: '999px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.12)', fontSize: '12px', fontWeight: 600}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '6px', opacity: 0.8}}><path d="M14.6 6.6a3.6 3.6 0 0 0-4.8 4.8L4 17.2V20h2.8l5.8-5.8a3.6 3.6 0 0 0 4.8-4.8l-2.4 2.4-2-2z"/></svg>Opérations en libre-service</span>
  </div>
  <div style={{display: 'flex', flexWrap: 'wrap', gap: '10px'}}>
    <Link to="/nomaubl/configuration" style={{padding: '11px 22px', borderRadius: '8px', background: 'linear-gradient(135deg, #4a9eff, #2b8cff)', color: '#fff', fontSize: '13px', fontWeight: 700, textDecoration: 'none', boxShadow: '0 4px 16px rgba(74,158,255,0.3)'}}>Configurer un environnement →</Link>
    <Link to="/nomaubl/application" style={{padding: '11px 22px', borderRadius: '8px', background: 'transparent', color: 'inherit', border: '1px solid rgba(255,255,255,0.18)', fontSize: '13px', fontWeight: 600, textDecoration: 'none'}}>Découvrir l'application</Link>
  </div>
</div>

---

## Le défi — et pourquoi une PA seule ne suffit pas

La *Réforme de la Facturation Électronique* (RFE) rend la facturation électronique structurée **obligatoire** pour toutes les transactions B2B. Les entreprises doivent :

- **Générer** des documents UBL structurés conformes à EN 16931 + l'extension CTC française.
- **Transmettre** ces documents à la Plateforme Agréée du destinataire — la nouvelle voie supervisée par l'État.
- **Déclarer** les transactions B2C, intra-UE et hors champ via le flux d'e-reporting pour la TVA.
- **Suivre** le cycle de vie de chaque facture jusqu'au paiement, au litige, au refus ou à l'annulation.

La Plateforme Agréée gère la **voie de transmission** — mais pas le pipeline en amont. La comptabilité doit toujours **produire un UBL conforme à partir d'une sortie ERP qui ne l'est pas**, **détecter les rejets avant le dépôt**, **router par type de document**, et **opérer** litiges, redépôts, accusés de paiement et pistes d'audit.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '14px', margin: '24px 0'}}>
  <div style={{padding: '18px', borderRadius: '12px', border: '1px solid rgba(255,69,58,0.3)', background: 'rgba(255,69,58,0.04)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#f87171', fontWeight: 700, marginBottom: '8px'}}>Sans validation amont</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Cycles de rejet — facturés malgré tout</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55'}}>Une Plateforme Agréée facture chaque facture <i>transmise</i> — acceptée <b>ou</b> rejetée. Toute erreur Schematron détectée en aval signifie une facture rejetée, une correction manuelle, un redépôt, un retard d'encaissement — et un coût de transmission. La validation amont supprime l'aller-retour et son coût.</div>
  </div>
  <div style={{padding: '18px', borderRadius: '12px', border: '1px solid rgba(255,159,10,0.3)', background: 'rgba(255,159,10,0.04)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#fb923c', fontWeight: 700, marginBottom: '8px'}}>Sans couche d'opérations</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Angles morts du cycle de vie</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55'}}>Refus, litiges et codes de recouvrement appellent une action côté finance. La PA les enregistre — vos opérations ne les voient pas.</div>
  </div>
  <div style={{padding: '18px', borderRadius: '12px', border: '1px solid rgba(0,122,255,0.3)', background: 'rgba(0,122,255,0.04)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#60a5fa', fontWeight: 700, marginBottom: '8px'}}>Sans flexibilité source</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Verrouillage fournisseur</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55'}}>Un module spécifique à un ERP vous lie à un éditeur. Un développement maison vous lie à une équipe. Les deux échouent dès que la réglementation évolue.</div>
  </div>
</div>

---

## Ce qu'est NomaUBL

NomaUBL est une **plateforme mono-tenant, on-premise** qui couvre l'intégralité du pipeline entre votre système comptable et la Plateforme Agréée. C'est la couche où les factures sont **générées, validées, déposées, suivies et reprises** — indépendamment de l'ERP qui les a produites et de la PA qui les reçoit.

<div style={{margin: '32px 0', padding: '24px', borderRadius: '18px', border: '1px solid rgba(255,255,255,0.08)', background: 'linear-gradient(165deg, rgba(74,158,255,0.04), rgba(109,40,217,0.025))', display: 'grid', gridTemplateColumns: 'minmax(160px, 1fr) minmax(220px, 1.35fr) minmax(170px, 1fr)', gap: '22px', alignItems: 'center'}}>

  <div>
    <div style={{fontSize: '10px', textTransform: 'uppercase', letterSpacing: '0.1em', fontWeight: 800, opacity: 0.65, marginBottom: '12px', display: 'flex', alignItems: 'center', gap: '6px'}}>
      <span style={{display: 'inline-flex', verticalAlign: '-2px', marginRight: '2px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M20 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-4"/><path d="M12 3v11"/><path d="M8 10l4 4 4-4"/></svg></span> Systèmes sources
    </div>
    <div style={{display: 'flex', flexDirection: 'column', gap: '8px'}}>
      <div style={{padding: '10px 12px', borderRadius: '8px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.06)'}}>
        <div style={{fontSize: '12px', fontWeight: 700, color: '#4a9eff'}}>JD Edwards</div>
        <div style={{fontSize: '10px', opacity: 0.7, marginTop: '2px'}}>BIP · archive · FTP</div>
      </div>
      <div style={{padding: '10px 12px', borderRadius: '8px', border: '1px solid rgba(50,215,75,0.35)', background: 'rgba(50,215,75,0.06)'}}>
        <div style={{fontSize: '12px', fontWeight: 700, color: '#4ade80'}}>SAP</div>
        <div style={{fontSize: '10px', opacity: 0.7, marginTop: '2px'}}>IDoc · spool · fichier</div>
      </div>
      <div style={{padding: '10px 12px', borderRadius: '8px', border: '1px solid rgba(255,159,10,0.35)', background: 'rgba(255,159,10,0.06)'}}>
        <div style={{fontSize: '12px', fontWeight: 700, color: '#fb923c'}}>NetSuite</div>
        <div style={{fontSize: '10px', opacity: 0.7, marginTop: '2px'}}>SuiteScript · fichier</div>
      </div>
      <div style={{padding: '10px 12px', borderRadius: '8px', border: '1px solid rgba(192,132,252,0.35)', background: 'rgba(192,132,252,0.06)'}}>
        <div style={{fontSize: '12px', fontWeight: 700, color: '#c084fc'}}>ERP personnalisé</div>
        <div style={{fontSize: '10px', opacity: 0.7, marginTop: '2px'}}>fichier · API · BD</div>
      </div>
    </div>
  </div>

  <div style={{position: 'relative', padding: '26px 22px', borderRadius: '18px', border: '1px solid rgba(74,158,255,0.5)', background: 'linear-gradient(160deg, rgba(74,158,255,0.22), rgba(109,40,217,0.18))', boxShadow: '0 12px 40px rgba(74,158,255,0.18), inset 0 1px 0 rgba(255,255,255,0.08)', textAlign: 'center'}}>
    <div style={{position: 'absolute', left: '-14px', top: '50%', transform: 'translateY(-50%)', fontSize: '22px', color: '#4a9eff', fontWeight: 800, lineHeight: 1, textShadow: '0 0 8px rgba(74,158,255,0.5)'}}>→</div>
    <div style={{position: 'absolute', right: '-14px', top: '50%', transform: 'translateY(-50%)', fontSize: '22px', color: '#4a9eff', fontWeight: 800, lineHeight: 1, textShadow: '0 0 8px rgba(74,158,255,0.5)'}}>→</div>
    <div style={{marginBottom: '6px', lineHeight: 1}}><svg width="30" height="30" viewBox="0 0 24 24" fill="#9db8ff" stroke="none"><path d="M12 3l1.6 5a3 3 0 0 0 1.9 1.9L20.5 11l-5 1.6a3 3 0 0 0-1.9 1.9L12 19.5l-1.6-5a3 3 0 0 0-1.9-1.9L3.5 11l5-1.6A3 3 0 0 0 10.4 7.5z"/></svg></div>
    <div style={{fontSize: '22px', fontWeight: 800, marginBottom: '2px', letterSpacing: '-0.01em', background: 'linear-gradient(135deg, #4a9eff, #c084fc)', WebkitBackgroundClip: 'text', WebkitTextFillColor: 'transparent', backgroundClip: 'text'}}>NomaUBL</div>
    <div style={{fontSize: '10px', textTransform: 'uppercase', letterSpacing: '0.12em', opacity: 0.72, marginBottom: '16px', fontWeight: 600}}>La couche e-invoicing unifiée</div>
    <div style={{display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '6px', fontSize: '11px'}}>
      <div style={{padding: '8px 6px', borderRadius: '8px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.1)', textAlign: 'center'}}>
        <div style={{marginBottom: '4px', lineHeight: 1}}><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#cbd5e1" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z"/><path d="M14 3v5h5"/><path d="M9 13h6"/><path d="M9 17h4"/></svg></div>
        <div style={{fontSize: '10px', fontWeight: 700}}>Génère l'UBL</div>
      </div>
      <div style={{padding: '8px 6px', borderRadius: '8px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.1)', textAlign: 'center'}}>
        <div style={{marginBottom: '4px', lineHeight: 1}}><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#cbd5e1" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="9"/><path d="M8 12.5l2.5 2.5 5.5-6"/></svg></div>
        <div style={{fontSize: '10px', fontWeight: 700}}>Valide en amont</div>
      </div>
      <div style={{padding: '8px 6px', borderRadius: '8px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.1)', textAlign: 'center'}}>
        <div style={{marginBottom: '4px', lineHeight: 1}}><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#cbd5e1" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M4 20h16"/><rect x="6" y="11" width="3" height="7" rx="0.5"/><rect x="11" y="6" width="3" height="12" rx="0.5"/><rect x="16" y="9" width="3" height="9" rx="0.5"/></svg></div>
        <div style={{fontSize: '10px', fontWeight: 700}}>Suit le cycle de vie</div>
      </div>
      <div style={{padding: '8px 6px', borderRadius: '8px', background: 'rgba(255,255,255,0.06)', border: '1px solid rgba(255,255,255,0.1)', textAlign: 'center'}}>
        <div style={{marginBottom: '4px', lineHeight: 1}}><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#cbd5e1" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14.6 6.6a3.6 3.6 0 0 0-4.8 4.8L4 17.2V20h2.8l5.8-5.8a3.6 3.6 0 0 0 4.8-4.8l-2.4 2.4-2-2z"/></svg></div>
        <div style={{fontSize: '10px', fontWeight: 700}}>Opère</div>
      </div>
    </div>
  </div>

  <div>
    <div style={{fontSize: '10px', textTransform: 'uppercase', letterSpacing: '0.1em', fontWeight: 800, opacity: 0.65, marginBottom: '12px', display: 'flex', alignItems: 'center', gap: '6px'}}>
      <span style={{display: 'inline-flex', verticalAlign: '-2px', marginRight: '2px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="2"/><path d="M8.5 8.5a5 5 0 0 0 0 7"/><path d="M15.5 8.5a5 5 0 0 1 0 7"/><path d="M6 6a9 9 0 0 0 0 12"/><path d="M18 6a9 9 0 0 1 0 12"/></svg></span> Plateforme Agréée
    </div>
    <div style={{padding: '12px 14px', borderRadius: '10px', border: '1px solid rgba(192,132,252,0.45)', background: 'rgba(192,132,252,0.07)', marginBottom: '14px', boxShadow: '0 2px 10px rgba(192,132,252,0.06)'}}>
      <div style={{fontSize: '13px', fontWeight: 800, color: '#c084fc', marginBottom: '3px'}}>PA / PDP</div>
      <div style={{fontSize: '10px', opacity: 0.78, lineHeight: '1.45'}}>Backend configurable — toute PA agréée</div>
    </div>
    <div style={{display: 'flex', flexDirection: 'column', gap: '8px'}}>
      <div style={{padding: '10px 12px', borderRadius: '8px', background: 'rgba(74,158,255,0.05)', border: '1px solid rgba(74,158,255,0.3)', position: 'relative'}}>
        <div style={{fontSize: '9px', textTransform: 'uppercase', color: '#4a9eff', fontWeight: 800, letterSpacing: '0.1em', marginBottom: '4px'}}>→ E-invoicing</div>
        <div style={{display: 'flex', alignItems: 'center', gap: '6px'}}>
          <span style={{display: 'inline-flex', verticalAlign: '-3px'}}><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="6" y="3" width="12" height="18" rx="1"/><path d="M9.5 7h1M13.5 7h1M9.5 11h1M13.5 11h1M9.5 15h1M13.5 15h1"/></svg></span>
          <div style={{fontSize: '12px', fontWeight: 700}}>Acheteur</div>
        </div>
        <div style={{fontSize: '10px', opacity: 0.7, marginTop: '2px'}}>via la PA du destinataire</div>
      </div>
      <div style={{padding: '10px 12px', borderRadius: '8px', background: 'rgba(255,159,10,0.04)', border: '1px dashed rgba(255,159,10,0.45)', position: 'relative'}}>
        <div style={{fontSize: '9px', textTransform: 'uppercase', color: '#fb923c', fontWeight: 800, letterSpacing: '0.1em', marginBottom: '4px'}}>⇢ E-reporting</div>
        <div style={{display: 'flex', alignItems: 'center', gap: '6px'}}>
          <span style={{display: 'inline-flex', verticalAlign: '-3px'}}><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#fb923c" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M4 10l8-5 8 5"/><path d="M4 10h16"/><path d="M6 10v8M10 10v8M14 10v8M18 10v8"/><path d="M3 21h18"/></svg></span>
          <div style={{fontSize: '12px', fontWeight: 700}}>Administration fiscale</div>
        </div>
        <div style={{fontSize: '10px', opacity: 0.7, marginTop: '2px'}}>via la PA</div>
      </div>
    </div>
  </div>

</div>

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(190px, 1fr))', gap: '12px', margin: '20px 0 8px'}}>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.05)'}}>
    <div style={{marginBottom: '8px', lineHeight: 1}}><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M9 2v6M15 2v6"/><path d="M7 8h10v2a5 5 0 0 1-10 0z"/><path d="M12 15v7"/></svg></div>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}>Indépendant de la PA</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.5'}}>Changer de Plateforme Agréée sans reconstruire la chaîne — le connecteur est de la configuration, pas du code.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.05)'}}>
    <div style={{marginBottom: '8px', lineHeight: 1}}><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M21 8l-9-5-9 5v8l9 5 9-5z"/><path d="M3 8l9 5 9-5"/><path d="M12 13v9"/></svg></div>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}>Indépendant de l'ERP</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.5'}}>JDE aujourd'hui, SAP demain, une cession l'an prochain — un nouveau template s'intègre sans toucher au reste.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.05)'}}>
    <div style={{marginBottom: '8px', lineHeight: 1}}><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><rect x="4" y="6.5" width="16" height="11" rx="2" stroke="rgba(255,255,255,0.25)" strokeWidth="1"/><rect x="5" y="7.5" width="4.6" height="9" fill="#4a9eff"/><rect x="9.7" y="7.5" width="4.6" height="9" fill="#e5e7eb"/><rect x="14.4" y="7.5" width="4.6" height="9" fill="#f87171"/></svg></div>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}>CTC français prêt</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.5'}}>EN 16931 + profil <code>extended-ctc-fr</code>, routage BAR, tracks d'e-reporting et Cadre de facturation embarqués.</div>
  </div>
  <div style={{padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(74,158,255,0.35)', background: 'rgba(74,158,255,0.05)'}}>
    <div style={{marginBottom: '8px', lineHeight: 1}}><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M4 11l8-7 8 7"/><path d="M6 10v9a1 1 0 0 0 1 1h10a1 1 0 0 0 1-1v-9"/><path d="M10 20v-6h4v6"/></svg></div>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}>On-premise</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.5'}}>Déploiement mono-tenant. UBL, historique et identifiants restent dans votre périmètre — et survivent à une indisponibilité PA.</div>
  </div>
</div>

NomaUBL s'ouvre depuis le sélecteur d'applications, dans le groupe *Facturation électronique* : les écrans passent par l'API de NomaUBL au nom de l'utilisateur connecté, et le serveur conserve les données, le paramétrage et les traitements — voir [L'application en un coup d'œil](#at-a-glance) et la [carte du menu](#menu-map).

---

## Le pipeline complet, sur une seule plateforme

Un déploiement NomaUBL couvre chaque étape, de la sortie ERP brute à la facture suivie et payée :

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(155px, 1fr))', gap: '10px', margin: '28px 0 12px'}}>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>01</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M20 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-4"/><path d="M12 3v11"/><path d="M8 10l4 4 4-4"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Extraire</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>archive · FTP/SFTP · BIP</div>
  </div>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>02</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M3 11a9 9 0 0 1 15-5l3 3"/><path d="M21 13a9 9 0 0 1-15 5l-3-3"/><path d="M21 3v6h-6"/><path d="M3 21v-6h6"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Transformer</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>XSLT · BIP RTF→XSL · burst</div>
  </div>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>03</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z"/><path d="M14 3v5h5"/><path d="M9 13h6"/><path d="M9 17h4"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Générer l'UBL</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>EN 16931 + CTC-FR</div>
  </div>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>04</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="9"/><path d="M8 12.5l2.5 2.5 5.5-6"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Valider</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>XSD · Schematron · règles</div>
  </div>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>05</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M20 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-4"/><path d="M12 14V3"/><path d="M8 7l4-4 4 4"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Déposer</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>toute Plateforme Agréée</div>
  </div>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>06</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M4 20h16"/><rect x="6" y="11" width="3" height="7" rx="0.5"/><rect x="11" y="6" width="3" height="12" rx="0.5"/><rect x="16" y="9" width="3" height="9" rx="0.5"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Suivre</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>cycle de vie · litiges · paiements</div>
  </div>

  <div style={{padding: '20px 14px 18px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.14), rgba(74,158,255,0.02))', textAlign: 'center', position: 'relative', boxShadow: '0 2px 10px rgba(74,158,255,0.06)'}}>
    <div style={{position: 'absolute', top: '8px', left: '12px', fontSize: '10px', fontWeight: 800, color: '#4a9eff', letterSpacing: '0.1em'}}>07</div>
    <div style={{marginBottom: '10px', lineHeight: 1}}><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14.6 6.6a3.6 3.6 0 0 0-4.8 4.8L4 17.2V20h2.8l5.8-5.8a3.6 3.6 0 0 0 4.8-4.8l-2.4 2.4-2-2z"/></svg></div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '4px', color: '#4a9eff'}}>Opérer</div>
    <div style={{fontSize: '11px', opacity: 0.78, lineHeight: '1.45'}}>set status · resend · e-mail · avoir</div>
  </div>

</div>

| Étape | Rôle de NomaUBL |
|---|---|
| **Extraire** | Récupère les documents source depuis la BIP Print Queue de JDE, les répertoires d'archive JDE, les serveurs FTP/SFTP ou le système de fichiers local. Polling automatique ou à la demande. |
| **Transformer** | Applique un pré-traitement XSLT, convertit les templates BI Publisher RTF en XSL, et éclate les spools multi-documents par clé de burst configurable. |
| **Générer l'UBL** | Produit des documents UBL 2.1 structurés en s'appuyant sur les valeurs par défaut par template : parties, schemeID, routage BAR, types de processus métier, catégories d'allowance / charge, mentions légales françaises. |
| **Valider** | Exécute XSD + Schematron + l'extension CTC française avant qu'aucun document ne quitte votre périmètre. Affiche chaque erreur, avertissement et indication de reprise en ligne. |
| **Déposer** | Transmet à la Plateforme Agréée configurée via un connecteur enfichable. Le connecteur PA est un paramètre de configuration — on le change sans toucher au code. |
| **Suivre** | Interroge la PA pour récupérer les mises à jour de statut et enregistre le cycle de vie complet : déposée, reçue, payée, en litige, refusée, rejetée — avec motifs, actions attendues et horodatages. |
| **Opérer** | Présente la bonne action à la bonne étape : redéposer, envoyer le PDF par e-mail, marquer paiement reçu, émettre un avoir, mettre à jour un statut, annuler en compta — pilotée par des connecteurs API configurables. |

---

## Une plateforme, tous les systèmes sources

NomaUBL repose sur un **modèle de templates** : chaque source produit du XML, NomaUBL le projette via un template, et tous les autres modules opèrent sur l'UBL résultant — quel que soit l'ERP qui l'a alimenté. Ajouter une nouvelle source est une tâche de configuration, pas une refonte d'architecture.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(240px, 1fr))', gap: '14px', margin: '24px 0'}}>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.4)', background: 'linear-gradient(160deg, rgba(74,158,255,0.08), transparent)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '10px', marginBottom: '12px'}}>
      <div style={{width: '36px', height: '36px', borderRadius: '8px', background: 'rgba(74,158,255,0.18)', display: 'flex', alignItems: 'center', justifyContent: 'center', fontSize: '18px', fontWeight: 800, color: '#4a9eff'}}>J</div>
      <div style={{fontWeight: 700, fontSize: '15px'}}>JD Edwards</div>
    </div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Intégration native avec la BIP Print Queue JDE (<code>F9563110</code> / <code>F95630</code> / <code>F95631</code>), le répertoire d'archive et les téléchargements FTP/SFTP.</div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px'}}>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(74,158,255,0.12)', fontSize: '10px', fontWeight: 600, color: '#4a9eff'}}>BIP extract</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(74,158,255,0.12)', fontSize: '10px', fontWeight: 600, color: '#4a9eff'}}>Archive</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(74,158,255,0.12)', fontSize: '10px', fontWeight: 600, color: '#4a9eff'}}>FTP/SFTP</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(74,158,255,0.12)', fontSize: '10px', fontWeight: 600, color: '#4a9eff'}}>Templates RTF</span>
    </div>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(50,215,75,0.4)', background: 'linear-gradient(160deg, rgba(50,215,75,0.08), transparent)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '10px', marginBottom: '12px'}}>
      <div style={{width: '36px', height: '36px', borderRadius: '8px', background: 'rgba(50,215,75,0.18)', display: 'flex', alignItems: 'center', justifyContent: 'center', fontSize: '18px', fontWeight: 800, color: '#4ade80'}}>S</div>
      <div style={{fontWeight: 700, fontSize: '15px'}}>SAP</div>
    </div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Extractions IDoc, spool ou fichier alimentent NomaUBL via les canaux directory ou FTP. Les templates projettent les champs SAP vers la sémantique UBL.</div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px'}}>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(50,215,75,0.12)', fontSize: '10px', fontWeight: 600, color: '#4ade80'}}>Directory</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(50,215,75,0.12)', fontSize: '10px', fontWeight: 600, color: '#4ade80'}}>FTP/SFTP</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(50,215,75,0.12)', fontSize: '10px', fontWeight: 600, color: '#4ade80'}}>Mapping Bukrs</span>
    </div>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(255,159,10,0.4)', background: 'linear-gradient(160deg, rgba(255,159,10,0.08), transparent)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '10px', marginBottom: '12px'}}>
      <div style={{width: '36px', height: '36px', borderRadius: '8px', background: 'rgba(255,159,10,0.18)', display: 'flex', alignItems: 'center', justifyContent: 'center', fontSize: '18px', fontWeight: 800, color: '#fb923c'}}>N</div>
      <div style={{fontWeight: 700, fontSize: '15px'}}>NetSuite</div>
    </div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Les exports SuiteScript déposent un XML dans le répertoire surveillé ; les templates gèrent le mapping subsidiary, code de TVA et devise.</div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px'}}>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(255,159,10,0.12)', fontSize: '10px', fontWeight: 600, color: '#fb923c'}}>Directory</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(255,159,10,0.12)', fontSize: '10px', fontWeight: 600, color: '#fb923c'}}>FTP/SFTP</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(255,159,10,0.12)', fontSize: '10px', fontWeight: 600, color: '#fb923c'}}>Mapping subsidiary</span>
    </div>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(192,132,252,0.4)', background: 'linear-gradient(160deg, rgba(192,132,252,0.08), transparent)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '10px', marginBottom: '12px'}}>
      <div style={{width: '36px', height: '36px', borderRadius: '8px', background: 'rgba(192,132,252,0.2)', display: 'flex', alignItems: 'center', justifyContent: 'center', fontSize: '18px', fontWeight: 800, color: '#c084fc'}}>C</div>
      <div style={{fontWeight: 700, fontSize: '15px'}}>ERP personnalisé</div>
    </div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Tout système qui produit du XML, poste du JSON sur l'API ou écrit un CSV dans un répertoire surveillé devient une source par l'ajout d'un template.</div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px'}}>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(192,132,252,0.14)', fontSize: '10px', fontWeight: 600, color: '#c084fc'}}>API HTTP</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(192,132,252,0.14)', fontSize: '10px', fontWeight: 600, color: '#c084fc'}}>Directory</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(192,132,252,0.14)', fontSize: '10px', fontWeight: 600, color: '#c084fc'}}>FTP/SFTP</span>
      <span style={{padding: '2px 8px', borderRadius: '4px', background: 'rgba(192,132,252,0.14)', fontSize: '10px', fontWeight: 600, color: '#c084fc'}}>UBL passthrough</span>
    </div>
  </div>
</div>

---

## Six piliers, un produit

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(280px, 1fr))', gap: '14px', margin: '24px 0'}}>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'linear-gradient(160deg, rgba(74,158,255,0.06), rgba(74,158,255,0.01))'}}>
    <div style={{marginBottom: '12px', lineHeight: 1}}><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M20 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-4"/><path d="M12 3v11"/><path d="M8 10l4 4 4-4"/></svg></div>
    <div style={{fontSize: '15px', fontWeight: 700, marginBottom: '6px', color: '#4a9eff'}}>Extraire depuis n'importe où</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Connexion à n'importe quel ERP via surveillance de répertoire, polling FTP/SFTP, BIP Print Queue JDE ou point d'entrée HTTP JSON. Ordonnancement de lots, lancement à la demande ou flux facture par facture.</div>
    <div style={{fontSize: '11px', opacity: 0.7}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '5px', opacity: 0.7}}><path d="M7 17L16 8"/><path d="M9 7h8v8"/></svg><Link to="/nomaubl/extract">Module Extract</Link> · <Link to="/nomaubl/sync/fetch-input">Fetch Input</Link></div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'linear-gradient(160deg, rgba(50,215,75,0.06), rgba(50,215,75,0.01))'}}>
    <div style={{marginBottom: '12px', lineHeight: 1}}><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#4ade80" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z"/><path d="M14 3v5h5"/><path d="M9 13h6"/><path d="M9 17h4"/></svg></div>
    <div style={{fontSize: '15px', fontWeight: 700, marginBottom: '6px', color: '#4ade80'}}>Générer un UBL conforme</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Les templates projettent les champs source vers UBL 2.1, alimentent l'extension CTC française, appliquent les schemeID, le routage BAR, les codes de processus métier, les remises et le Cadre de facturation. Le mode AUTO résout la voie correcte par type de document.</div>
    <div style={{fontSize: '11px', opacity: 0.7}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '5px', opacity: 0.7}}><path d="M7 17L16 8"/><path d="M9 7h8v8"/></svg><Link to="/nomaubl/processing/document">Traitement de document</Link> · <Link to="/nomaubl/ubl-tools/ubl-defaults/overview">UBL Defaults</Link></div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'linear-gradient(160deg, rgba(192,132,252,0.06), rgba(192,132,252,0.01))'}}>
    <div style={{marginBottom: '12px', lineHeight: 1}}><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#c084fc" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="9"/><path d="M8 12.5l2.5 2.5 5.5-6"/></svg></div>
    <div style={{fontSize: '15px', fontWeight: 700, marginBottom: '6px', color: '#c084fc'}}>Valider en amont, avant la PA</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>XSD + Schematron + le profil CTC français s'exécutent à l'intérieur de NomaUBL. Chaque erreur, avertissement et indication de reprise s'affiche en ligne — la PA ne voit jamais un document sciemment cassé, et les cycles de rejet cessent de coûter des journées.</div>
    <div style={{fontSize: '11px', opacity: 0.7}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '5px', opacity: 0.7}}><path d="M7 17L16 8"/><path d="M9 7h8v8"/></svg><Link to="/nomaubl/ubl-tools/validate">Validate</Link> · <Link to="/nomaubl/processing/document">Traitement de document</Link></div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'linear-gradient(160deg, rgba(255,159,10,0.06), rgba(255,159,10,0.01))'}}>
    <div style={{marginBottom: '12px', lineHeight: 1}}><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#fb923c" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M20 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-4"/><path d="M12 14V3"/><path d="M8 7l4-4 4 4"/></svg></div>
    <div style={{fontSize: '15px', fontWeight: 700, marginBottom: '6px', color: '#fb923c'}}>Déposer & suivre sur toute PA</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Le backend PA est de la configuration. Dépôt, récupération du cycle de vie, enregistrement des litiges, refus et accusés de paiement. Changer de Plateforme Agréée sans reconstruire le reste de la chaîne.</div>
    <div style={{fontSize: '11px', opacity: 0.7}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '5px', opacity: 0.7}}><path d="M7 17L16 8"/><path d="M9 7h8v8"/></svg><Link to="/nomaubl/sync/import">Import</Link> · <Link to="/nomaubl/sync/retrieve-statuses">Retrieve Statuses</Link></div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'linear-gradient(160deg, rgba(255,69,58,0.06), rgba(255,69,58,0.01))'}}>
    <div style={{marginBottom: '12px', lineHeight: 1}}><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#f87171" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14.6 6.6a3.6 3.6 0 0 0-4.8 4.8L4 17.2V20h2.8l5.8-5.8a3.6 3.6 0 0 0 4.8-4.8l-2.4 2.4-2-2z"/></svg></div>
    <div style={{fontSize: '15px', fontWeight: 700, marginBottom: '6px', color: '#f87171'}}>Opérer le cycle de vie</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Redéposer, mettre à jour un statut, envoyer le PDF par e-mail, marquer paiement reçu, émettre un avoir, annuler en compta — la bonne action est proposée à la bonne étape. Chaque événement est journalisé, append-only, prêt pour l'audit.</div>
    <div style={{fontSize: '11px', opacity: 0.7}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '5px', opacity: 0.7}}><path d="M7 17L16 8"/><path d="M9 7h8v8"/></svg><Link to="/nomaubl/application/invoices">E-Invoicing</Link> · <Link to="/nomaubl/application/diagnostics/integration-errors">Integration Errors</Link></div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'linear-gradient(160deg, rgba(0,122,255,0.06), rgba(0,122,255,0.01))'}}>
    <div style={{marginBottom: '12px', lineHeight: 1}}><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#60a5fa" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="3.2"/><path d="M12 2.5v3M12 18.5v3M2.5 12h3M18.5 12h3M5.2 5.2l2.1 2.1M16.7 16.7l2.1 2.1M18.8 5.2l-2.1 2.1M7.3 16.7l-2.1 2.1"/></svg></div>
    <div style={{fontSize: '15px', fontWeight: 700, marginBottom: '6px', color: '#60a5fa'}}>Gouverner en libre-service</div>
    <div style={{fontSize: '12px', opacity: 0.85, lineHeight: '1.6', marginBottom: '10px'}}>Listes de référence, types de document, fournisseurs, routage BAR, codes de paiement, catégories TVA, mappings de devise — tout se maintient depuis l'interface. La finance porte les règles, l'IT porte la plateforme.</div>
    <div style={{fontSize: '11px', opacity: 0.7}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-1px', marginRight: '5px', opacity: 0.7}}><path d="M7 17L16 8"/><path d="M9 7h8v8"/></svg><Link to="/nomaubl/configuration">Configuration</Link> · <Link to="/nomaubl/management/file-versions">File Versions</Link></div>
  </div>

</div>

---

## NomaUBL face aux alternatives

Une Plateforme Agréée est imposée par la réglementation — mais elle ne résout pas le problème dans son ensemble. Le tableau ci-dessous montre pourquoi NomaUBL est le complément naturel.

<div style={{margin: '24px 0', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.12)', overflow: 'hidden'}}>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', background: 'rgba(255,255,255,0.03)', padding: '14px 18px', fontSize: '12px', fontWeight: 700, textTransform: 'uppercase', letterSpacing: '0.06em', borderBottom: '1px solid rgba(255,255,255,0.1)'}}>
    <div>Capacité</div>
    <div style={{textAlign: 'center', opacity: 0.75}}>PA seule</div>
    <div style={{textAlign: 'center', opacity: 0.75}}>Développement maison</div>
    <div style={{textAlign: 'center', color: '#4a9eff'}}>NomaUBL</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Génération UBL depuis tout ERP</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>—</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>1 ERP à la fois</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ JDE · SAP · NS · custom</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Validation amont (XSD + Schematron + CTC-FR)</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>—</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>Règles à écrire</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ Intégrée, mise à jour</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Suivi du cycle de vie + actions de reprise</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>Lecture seule</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>À développer</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ UI d'opérations</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Routage BAR &amp; tracks d'e-reporting</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>Par PA</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>À développer</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ Configuration</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Opérations en libre-service (fournisseurs, BAR, defaults)</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>—</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>Côté IT</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ Côté finance</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Portabilité PA (changement sans refonte)</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>Verrouillé</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>Réécriture</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ Échange de connecteur</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', borderBottom: '1px solid rgba(255,255,255,0.05)', fontSize: '13px', alignItems: 'center'}}>
    <div>Délai jusqu'à la première facture conforme</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>+ pipeline</div>
    <div style={{textAlign: 'center', color: '#f87171', fontWeight: 700}}>6–12 mois</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ Jours–semaines</div>
  </div>
  <div style={{display: 'grid', gridTemplateColumns: '2fr 1fr 1fr 1fr', padding: '12px 18px', fontSize: '13px', alignItems: 'center'}}>
    <div>Piste d'audit (cycle de vie append-only)</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>Côté PA</div>
    <div style={{textAlign: 'center', color: '#fb923c', fontWeight: 700}}>À développer</div>
    <div style={{textAlign: 'center', color: '#4ade80', fontWeight: 700}}>✓ Locale + signée</div>
  </div>
</div>

L'association pertinente est **NomaUBL + Plateforme Agréée** — pas l'un ou l'autre. NomaUBL prend en charge tout l'amont et le périmètre opérationnel autour de la PA ; la PA gère la voie de transmission régulée. Ensemble, ils couvrent la réglementation de bout en bout.

---

## Une journée type

Différentes équipes utilisent la plateforme pour des raisons différentes. NomaUBL est conçu pour donner à chaque profil un périmètre clair et resserré.

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(290px, 1fr))', gap: '16px', margin: '24px 0'}}>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(74,158,255,0.35)', background: 'linear-gradient(165deg, rgba(74,158,255,0.08), rgba(74,158,255,0.01))', boxShadow: '0 4px 16px rgba(74,158,255,0.05)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '12px', marginBottom: '16px', paddingBottom: '14px', borderBottom: '1px solid rgba(74,158,255,0.2)'}}>
      <div style={{lineHeight: 1}}><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#4a9eff" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="8" width="18" height="12" rx="2"/><path d="M9 8V6a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2v2"/><path d="M3 13h18"/></svg></div>
      <div>
        <div style={{fontSize: '15px', fontWeight: 700, color: '#4a9eff'}}>Finance & Comptabilité</div>
        <div style={{fontSize: '11px', opacity: 0.65, marginTop: '2px'}}>Opérations facture au quotidien</div>
      </div>
    </div>
    <div style={{display: 'flex', flexDirection: 'column', gap: '8px'}}>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M4 7l8 6 8-6"/></svg>Émettre les factures</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>Edit UBL · Resend · E-mail PDF</div>
      </div>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M12 4v17"/><path d="M7 21h10"/><path d="M5 7l7-2 7 2"/><path d="M5 7l-2.5 5.5a3 3 0 0 0 5 0z"/><path d="M19 7l-2.5 5.5a3 3 0 0 0 5 0z"/></svg>Traiter les litiges</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>207 → avoir · 213 → réémission</div>
      </div>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><circle cx="12" cy="12" r="9"/><path d="M15.5 9.3a4 4 0 1 0 0 5.4"/><path d="M7.5 11h6M7.5 13h6"/></svg>Marquer les paiements</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>Statut 205 · connecteurs API</div>
      </div>
    </div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(50,215,75,0.35)', background: 'linear-gradient(165deg, rgba(50,215,75,0.08), rgba(50,215,75,0.01))', boxShadow: '0 4px 16px rgba(50,215,75,0.05)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '12px', marginBottom: '16px', paddingBottom: '14px', borderBottom: '1px solid rgba(50,215,75,0.2)'}}>
      <div style={{lineHeight: 1}}><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#4ade80" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14.6 6.6a3.6 3.6 0 0 0-4.8 4.8L4 17.2V20h2.8l5.8-5.8a3.6 3.6 0 0 0 4.8-4.8l-2.4 2.4-2-2z"/></svg></div>
      <div>
        <div style={{fontSize: '15px', fontWeight: 700, color: '#4ade80'}}>IT & Intégration</div>
        <div style={{fontSize: '11px', opacity: 0.65, marginTop: '2px'}}>Traitements par lots fiables</div>
      </div>
    </div>
    <div style={{display: 'flex', flexDirection: 'column', gap: '8px'}}>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M13 2L4 14h7l-2 8 9-12h-7z"/></svg>Lancer les passes ordonnancées</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>fetch-all · cron · ordonnanceur -serve</div>
      </div>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M12 3l9.5 16.5a1 1 0 0 1-.9 1.5H3.4a1 1 0 0 1-.9-1.5z"/><path d="M12 9v5"/><path d="M12 17.4h.01"/></svg>Surveiller les erreurs</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>Integration Errors · logs</div>
      </div>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M21 8l-9-5-9 5v8l9 5 9-5z"/><path d="M3 8l9 5 9-5"/><path d="M12 13v9"/></svg>Promouvoir les configurations</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>File Versions · package · import</div>
      </div>
    </div>
  </div>

  <div style={{padding: '22px', borderRadius: '14px', border: '1px solid rgba(192,132,252,0.35)', background: 'linear-gradient(165deg, rgba(192,132,252,0.08), rgba(192,132,252,0.01))', boxShadow: '0 4px 16px rgba(192,132,252,0.05)'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: '12px', marginBottom: '16px', paddingBottom: '14px', borderBottom: '1px solid rgba(192,132,252,0.2)'}}>
      <div style={{lineHeight: 1}}><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#c084fc" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M4 10l8-5 8 5"/><path d="M4 10h16"/><path d="M6 10v8M10 10v8M14 10v8M18 10v8"/><path d="M3 21h18"/></svg></div>
      <div>
        <div style={{fontSize: '15px', fontWeight: 700, color: '#c084fc'}}>Conformité & Audit</div>
        <div style={{fontSize: '11px', opacity: 0.65, marginTop: '2px'}}>Piste d'audit append-only</div>
      </div>
    </div>
    <div style={{display: 'flex', flexDirection: 'column', gap: '8px'}}>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.5-4.5"/></svg>Inspecter le cycle de vie</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>Onglet History · append-only</div>
      </div>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><circle cx="12" cy="12" r="9"/><path d="M15.6 8.4l-2 5.2-5.2 2 2-5.2z"/></svg>Tracer toute facture</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>UBL Reference · codes de statut</div>
      </div>
      <div style={{padding: '11px 13px', borderRadius: '8px', background: 'rgba(255,255,255,0.03)', border: '1px solid rgba(255,255,255,0.07)'}}>
        <div style={{fontSize: '12px', fontWeight: 600, marginBottom: '3px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M4 4h6a2 2 0 0 1 2 2v14a2.5 2.5 0 0 0-2.5-2H4z"/><path d="M20 4h-6a2 2 0 0 0-2 2v14a2.5 2.5 0 0 1 2.5-2H20z"/></svg>Gouverner les référentiels</div>
        <div style={{fontSize: '11px', opacity: 0.7, fontStyle: 'italic'}}>Statuts · motifs · règles BAR</div>
      </div>
    </div>
  </div>

</div>

| Profil | Surface principale | Bénéfice |
|---|---|---|
| **Finance & Comptabilité** | *Au quotidien* — Synthèse de la facturation, E-Invoicing, E-reporting, Déclaration de TVA | Opérations facture au quotidien sans sortir de NomaUBL : émettre, instruire, reprendre, relancer. |
| **IT & Intégration** | *Synchronisation*, *Intégrité*, *Traitement*, *IT*, *Paramétrage* — et la CLI | Passes par lots fiables, erreurs observables, configurations déployables. |
| **Conformité & Audit** | *Documentation*, *Rapports* + l'*Historique* de chaque facture | Une trace d'audit complète et signée de chaque état et décision — locale, requêtable, append-only. |

---

## Pourquoi les équipes choisissent NomaUBL

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '14px', margin: '24px 0'}}>
  <div style={{padding: '20px', borderRadius: '14px', background: 'linear-gradient(160deg, rgba(74,158,255,0.1), rgba(74,158,255,0.02))', border: '1px solid rgba(74,158,255,0.3)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '8px'}}>Mise en conformité plus rapide</div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '6px'}}>Des jours, pas des trimestres</div>
    <div style={{fontSize: '12px', opacity: 0.82, lineHeight: '1.55'}}>Templates, valeurs par défaut, routage BAR et règles de validation livrés clés en main. Un nouvel ERP est à un template près — pas à six mois de projet.</div>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', background: 'linear-gradient(160deg, rgba(50,215,75,0.1), rgba(50,215,75,0.02))', border: '1px solid rgba(50,215,75,0.3)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4ade80', fontWeight: 700, marginBottom: '8px'}}>Moins de rejets</div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '6px'}}>Erreurs détectées avant la PA</div>
    <div style={{fontSize: '12px', opacity: 0.82, lineHeight: '1.55'}}>La validation amont supprime l'aller-retour : une facture passe sans accroc ou échoue tôt, de manière visible et corrigible, avant qu'aucun système externe ne la voie.</div>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', background: 'linear-gradient(160deg, rgba(192,132,252,0.1), rgba(192,132,252,0.02))', border: '1px solid rgba(192,132,252,0.3)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#c084fc', fontWeight: 700, marginBottom: '8px'}}>TCO réduit</div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '6px'}}>Une plateforme, toutes les entités</div>
    <div style={{fontSize: '12px', opacity: 0.82, lineHeight: '1.55'}}>Une seule licence couvre JDE + SAP + NetSuite + custom — pas de module par ERP, pas de compétences en double, pas de pipelines parallèles à maintenir.</div>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', background: 'linear-gradient(160deg, rgba(255,159,10,0.1), rgba(255,159,10,0.02))', border: '1px solid rgba(255,159,10,0.3)'}}>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#fb923c', fontWeight: 700, marginBottom: '8px'}}>Sans verrou</div>
    <div style={{fontSize: '14px', fontWeight: 700, marginBottom: '6px'}}>Votre PA, votre choix</div>
    <div style={{fontSize: '12px', opacity: 0.82, lineHeight: '1.55'}}>Le connecteur Plateforme Agréée est de la configuration, pas du code. Renégociation, changement, multi-source — votre chaîne e-invoicing évolue avec vous.</div>
  </div>
</div>

---

## Démarrer en quatre étapes

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '14px', margin: '24px 0'}}>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', position: 'relative'}}>
    <div style={{position: 'absolute', top: '14px', right: '14px', fontSize: '32px', fontWeight: 800, opacity: 0.12}}>1</div>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '8px'}}>Installer</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Installer le serveur et l'application</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55', marginBottom: '10px'}}>Lancer <code>nomaubl.sh install /opt/nomaubl/demo</code> pour créer l'arborescence, le framework XSL embarqué et la configuration de départ, puis installer l'application NomaUBL dans Liberty Next.</div>
    <Link to="/nomaubl/installation/overview" style={{fontSize: '11px', color: '#4a9eff', fontWeight: 600, textDecoration: 'none'}}>→ Installation</Link>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', position: 'relative'}}>
    <div style={{position: 'absolute', top: '14px', right: '14px', fontSize: '32px', fontWeight: 800, opacity: 0.12}}>2</div>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '8px'}}>Configurer</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Connecter vos données</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55', marginBottom: '10px'}}>Renseigner la base de NomaUBL, la source ERP, la Plateforme Agréée et le serveur SMTP depuis <em>Paramétrage → Administration → Paramètres</em>, puis initialiser la base.</div>
    <Link to="/nomaubl/installation/configure" style={{fontSize: '11px', color: '#4a9eff', fontWeight: 600, textDecoration: 'none'}}>→ Configuration</Link>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', position: 'relative'}}>
    <div style={{position: 'absolute', top: '14px', right: '14px', fontSize: '32px', fontWeight: 800, opacity: 0.12}}>3</div>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '8px'}}>Cartographier</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Defaults &amp; routage</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55', marginBottom: '10px'}}>Fournisseurs, schemeID, routage BAR, codes de paiement, catégories TVA, types de document — une fois configurés, chaque UBL est généré correctement sans correction par facture.</div>
    <Link to="/nomaubl/ubl-tools/ubl-defaults/overview" style={{fontSize: '11px', color: '#4a9eff', fontWeight: 600, textDecoration: 'none'}}>→ UBL Defaults</Link>
  </div>
  <div style={{padding: '20px', borderRadius: '14px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', position: 'relative'}}>
    <div style={{position: 'absolute', top: '14px', right: '14px', fontSize: '32px', fontWeight: 800, opacity: 0.12}}>4</div>
    <div style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', color: '#4a9eff', fontWeight: 700, marginBottom: '8px'}}>Lancer</div>
    <div style={{fontSize: '14px', fontWeight: 600, marginBottom: '6px'}}>Traiter &amp; suivre</div>
    <div style={{fontSize: '12px', opacity: 0.78, lineHeight: '1.55', marginBottom: '10px'}}>Démarrer <code>nomaubl.sh start &lt;env&gt;</code>, déposer une facture témoin dans <code>input/</code>, la suivre dans <em>Au quotidien → E-Invoicing</em>, de l'extraction au suivi en passant par l'UBL, la validation et le dépôt.</div>
    <Link to="/nomaubl/application/dashboard" style={{fontSize: '11px', color: '#4a9eff', fontWeight: 600, textDecoration: 'none'}}>→ Application</Link>
  </div>
</div>

---

## L'application en un coup d'œil \{#at-a-glance\}

NomaUBL s'ouvre depuis le sélecteur d'applications, dans le groupe *Facturation électronique*, à côté des autres applications de l'installation. Ses écrans lisent et écrivent par l'API de NomaUBL **au nom de l'utilisateur connecté, avec ses droits NomaUBL** : validation, échanges avec la plateforme, numérotation et notifications sont assurés par le serveur, quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP spécifique. Chaque utilisateur choisit l'**environnement NomaUBL** — production, test, formation — sous la liste des applications, et tous les écrans, tableaux de bord et actions suivent ce choix.

<svg viewBox="0 0 1200 408" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="gsa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="gsa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="gsa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="gsa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="376" rx="14" fill="url(#gsa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">L'application NomaUBL</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ouverte depuis le sélecteur d'applications ; le serveur conserve les données, le paramétrage et les traitements.</text>
  <rect x="240" y="82" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="98.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Au quotidien</text>
  <rect x="240" y="112" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="128.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Données de référence</text>
  <rect x="240" y="142" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="158.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Synchronisation</text>
  <rect x="240" y="172" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="188.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégrité</text>
  <rect x="240" y="202" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="218.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Traitement</text>
  <rect x="240" y="232" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="248.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="240" y="262" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="278.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rapports</text>
  <rect x="240" y="292" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="308.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Documentation</text>
  <rect x="240" y="322" width="170" height="24" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="338.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paramétrage</text>
  <rect x="480" y="140" width="190" height="52" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="575.0" y="163.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">API de NomaUBL</text>
  <text x="575.0" y="178.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">au nom de l'utilisateur connecté</text>
  <rect x="480" y="262" width="190" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="575.0" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Base de NomaUBL</text>
  <text x="575.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Explorateur · tables de facturation</text>
  <rect x="740" y="104" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="124.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · prod</text>
  <text x="850.0" y="139.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">API · paramétrage · traitements</text>
  <rect x="740" y="164" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="184.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · test</text>
  <text x="850.0" y="199.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">un serveur par environnement</text>
  <rect x="740" y="262" width="220" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="285.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tables de NomaUBL</text>
  <text x="850.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ JD Edwards F0101 · F03B11 · F0411</text>
  <line x1="410" y1="94" x2="478" y2="158" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#gsa-flow)"/>
  <line x1="410" y1="214" x2="478" y2="168" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#gsa-flow)"/>
  <line x1="410" y1="94" x2="478" y2="282" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#gsa-flow)"/>
  <line x1="670" y1="160" x2="738" y2="128" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#gsa-flow)"/>
  <line x1="670" y1="172" x2="738" y2="186" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#gsa-flow)"/>
  <line x1="670" y1="288" x2="738" y2="288" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#gsa-flow)"/>
  <line x1="240" y1="358" x2="960" y2="358" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="365" width="41" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="260.5" y="377.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">rôles</text>
  <rect x="287" y="365" width="137" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="355.5" y="377.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">un compte par utilisateur</text>
  <rect x="430" y="365" width="89" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="474.5" y="377.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">tâches Nomaflow</text>
  <rect x="525" y="365" width="70" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="560.0" y="377.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Explorateur</text>
  <rect x="601" y="365" width="60" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="631.0" y="377.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">assistant</text>
  <rect x="667" y="365" width="117" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="725.5" y="377.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">choix d'environnement</text>
  <rect x="790" y="365" width="89" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="834.5" y="377.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">facturation ERP</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le menu de l'application</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">neuf groupes, par usage</text>
  <line x1="200" y1="99.0" x2="240" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#gsa-arrow)"/>
  <rect x="20" y="324" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="339" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Autour des factures</text>
  <text x="30" y="352" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">droits, tâches, assistant</text>
  <line x1="200" y1="341.0" x2="240" y2="374" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#gsa-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramétrage sur le serveur</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modifié depuis Paramétrage</text>
  <line x1="1000" y1="97.0" x2="962" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#gsa-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque appel</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par l'API de NomaUBL</text>
  <line x1="1000" y1="157.0" x2="672" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#gsa-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un environnement choisi</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par chaque utilisateur</text>
  <line x1="1000" y1="213.0" x2="962" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#gsa-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Explorateur de données</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lit les tables sur place</text>
  <line x1="1000" y1="297.0" x2="962" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#gsa-arrow)"/>
</svg>

| Élément | Rôle |
|---|---|
| **Le menu** | Neuf groupes, par usage — la [carte du menu](#menu-map) ci-dessous indique la page de chaque entrée. |
| **L'API de NomaUBL** | Chaque lecture, chaque renvoi, chaque réglage enregistré y passe au nom de l'utilisateur qui agit ; une action n'est proposée que si ses rôles l'autorisent — voir [Rôles](./configuration/security/roles.md). |
| **La base de NomaUBL** | Lue sur place par l'[Explorateur de données](./application/explorer.md), à côté des données de l'application source — en standard, le carnet d'adresses, les comptes clients et les comptes fournisseurs de JD Edwards ; elle contient aussi les tables de la [facturation vers l'ERP](./application/invoicing.md). |
| **Autour des factures** | [Rôles](./configuration/security/roles.md) prédéfinis et un [compte NomaUBL par utilisateur](./configuration/security/users.md), [tâches](./sync/scheduled-jobs/overview.md) de NomaUBL planifiées par [Nomaflow](../liberty/nomaflow/overview.md), [assistant](./application/ai-capabilities.md), [notifications](./application/notifications.md) dans la cloche, [choix de l'environnement](./installation/application.md#environments), factures [saisies dans l'ERP](./management/erp-integrations.md). |

Installer l'application et la relier au serveur : [Installer l'application](./installation/application.md).

---

## Carte du menu \{#menu-map\}

Le menu regroupe les entrées par usage. Chaque entrée ci-dessous ouvre la page qui la documente.

### Au quotidien \{#menu-daily\}

| Entrée | Usage |
|---|---|
| [Synthèse de la facturation](./application/billing-overview.md) | Les factures de la période en montants, comparées à la période précédente. |
| [Exploitation](./application/dashboard.md) | Ce que l'équipe doit traiter sur la période : files de travail, factures bloquées depuis le plus longtemps. |
| [Statistiques](./application/statistics.md) | Où en sont les factures, comment elles ont circulé, depuis quand les factures ouvertes attendent. |
| [Explorateur de données](./application/explorer.md) | Analyses des factures, avec les données de l'application source, sans SQL. |
| [E-Invoicing](./application/invoices.md) | Les factures émises et reçues : recherche, ouverture, action sur une facture ou une sélection — la [fenêtre d'une facture](./application/invoice-detail.md) et ses [actions](./application/invoice-actions.md). |
| [E-Documents](./application/edocuments.md) | Tous les documents capturés, avec leur source et leur UBL. |
| [E-Annuaire](./application/edirectory.md) | Une société recherchée par nom, SIREN ou SIRET, et si l'annuaire permet de la joindre. |
| [Déclaration de TVA](./application/vat-declaration.md) | La TVA d'une période sur les lignes de la déclaration, jusqu'aux factures. |
| [E-reporting](./application/ereporting.md) | Les déclarations d'e-reporting : génération, suivi, renvoi. |
| [Statuts transmis](./sync/statuses-sent.md) | Les statuts du cycle de vie envoyés à la plateforme, et son accusé de réception. |
| [Notifications](./application/notifications.md) | La boîte de l'utilisateur pour les avis de NomaUBL. |

### Données de référence \{#menu-reference\}

| Entrée | Usage |
|---|---|
| [Articles](./application/reference-data.md#items) | Les articles d'où part une ligne de facture. |
| [Carnet d'adresses](./application/reference-data.md#address-book) | Les clients et les fournisseurs. |
| [Centres de coûts](./application/reference-data.md#business-units) | Les centres de coûts sous lesquels une facture est comptabilisée. |
| [Comptes](./application/reference-data.md#accounts) | Les comptes généraux des lignes. |
| [Codes TVA](./application/reference-data.md#tax-codes) | Les codes TVA de l'ERP et leurs taux, en lecture seule. |

Copiées depuis JD Edwards par une tâche — les articles, le carnet d'adresses, les centres de coûts et les comptes peuvent aussi être saisis à la main ; voir [Données de référence](./application/reference-data.md#sync).

### Synchronisation \{#menu-sync\}

| Entrée | Usage |
|---|---|
| [Tâches planifiées](./sync/scheduled-jobs/overview.md) | Les tâches de fond de NomaUBL : état, intervalle, dernières exécutions. |
| [Import plateforme](./sync/import.md) | La tâche qui confirme l'import par la plateforme des factures envoyées. |
| [Récupération des statuts](./sync/retrieve-statuses.md) | La tâche qui applique aux factures les statuts du cycle de vie renvoyés par la plateforme. |
| [Documents à traiter](./sync/fetch-input.md) | Les documents en attente dans un dossier ou dans la file d'impression, traités à la demande ; les [dossiers surveillés](./management/watched-folders.md). |

### Intégrité \{#menu-integrity\}

| Entrée | Usage |
|---|---|
| [Intégrité des statuts](./sync/retrieve-statuses.md#integrity-checks) | Les événements de la plateforme comparés à ceux de NomaUBL, les manquants enregistrés. |
| [Ordre du cycle de vie](./sync/retrieve-statuses.md#integrity-checks) | Les événements hors d'ordre ou en contradiction avec leur facture, corrigés. |
| [UUID plateforme](./sync/retrieve-statuses.md) | Les factures envoyées sans identifiant de plateforme, recherchées sur la plateforme. |
| [Contrôles d'intégrité](./application/reports/overview.md) | Contrôles SQL qui comparent le système source et NomaUBL. |

Les mêmes contrôles s'exécutent chaque jour sous forme de [contrôles du cycle de vie](./sync/scheduled-jobs/lifecycle-checks.md).

### Traitement \{#menu-processing\}

| Entrée | Usage |
|---|---|
| [Traiter](./processing/document.md) | Un document traité à la demande. |
| [Extraire et traiter](./processing/extract-and-process.md) | Des documents extraits, puis traités. |
| [Valider uniquement](./ubl-tools/validate.md) | Un UBL contrôlé sans être envoyé. |
| Extraction → [Archive](./extract/extract-archive.md), [Serveur JDE](./extract/extract-ftp.md), [BI Publisher](./extract/extract-bip.md) | Les documents source pris dans l'archive, sur le serveur JD Edwards ou dans la file d'impression de BI Publisher. |

### IT \{#menu-it\}

| Entrée | Usage |
|---|---|
| [Tableau de bord IT](./application/tech-dashboard.md) | La santé du serveur, les reprises, les traitements des derniers jours. |
| Diagnostic → [Règles en échec](./application/diagnostics/integration-errors.md), [Événements d'intégration](./application/diagnostics/integration-errors.md) | Les anomalies de validation, par règle ou par événement. |
| Diagnostic → [Échecs](./application/diagnostics/failures.md) | Tous les échecs dans une seule liste, les non résolus en premier. |
| Diagnostic → [Journal de traitement](./application/diagnostics/processing-log.md) | Chaque exécution, étape par étape. |
| Diagnostic → [Journal des intégrations](./management/erp-integrations.md#log) | Chaque facture envoyée à l'ERP. |
| [Journal du serveur](./application/diagnostics/server-log.md) | La fin du journal du serveur, filtrée par niveau et par module. |
| [Règles de notification](./management/notification-rules.md) | Les changements de statut qui déclenchent un avis, leurs destinataires et leurs canaux. |

### Rapports \{#menu-reports\}

| Entrée | Usage |
|---|---|
| [Rapport d'audit](./application/reports/audit-report.md) | L'audit de la facturation électronique d'une période, en PDF ou en Markdown. |
| [Rapport d'implémentation](./application/reports/implementation-report.md) | La documentation du paramétrage de l'environnement, en PDF ou en Markdown. |
| [Rapport technique](./application/reports/technical-report.md) | La documentation développeur de la version, en PDF ou en Markdown. |

### Documentation \{#menu-documentation\}

| Entrée | Usage |
|---|---|
| Site de documentation | Cette documentation, dans un nouvel onglet. |
| Versions → [Notes de version](./release-notes.md), [Mises à jour](./installation/upgrade.md#upgrade-history) | Ce que chaque version a apporté ; les installations et mises à jour de l'environnement, avec leur rapport. |
| Facturation électronique → [Référence des statuts](./references/status-reference.mdx), [Codes motif](./references/reason-codes.mdx), [Référence UBL](./references/ubl-reference.mdx), [Règles de gestion](./references/business-rules.mdx), Repères des règles de gestion, [Jeux de règles](./ubl-tools/rule-sets.md), [Schematrons](./references/schematrons.md) | Les statuts, codes, champs et règles de la facturation électronique. |
| Développeur → [Tables](./references/database-tables.md), [Clés de configuration](./references/developer.md), Flux, [API](/nomaubl/api-reference/) | La référence de NomaUBL pour l'IT. |

### Paramétrage \{#menu-setup\}

*Paramétrage* est regroupé par usage : *Documents*, *Intégrations*, *Utilisateurs et sécurité*, *Administration*.

| Entrée | Usage |
|---|---|
| Documents → [Éditeur de documents](./management/documents.md) | Comment chaque document source devient une facture. |
| Documents → [Éditeur XSL](./ubl-tools/xsl-editor.md) | Le mapping d'une source vers l'UBL. |
| Documents → [Valeurs UBL par défaut](./ubl-tools/ubl-defaults/overview.md) | Les valeurs que prend l'UBL quand la source ne les fournit pas. |
| Documents → [Modèles PDF](./management/pdf-templates.md) | La mise en page du PDF lisible. |
| Documents → [PDF vers XML](./processing/pdf-to-xml.md) | La lecture d'une facture PDF. |
| Intégrations → [Intégrations ERP](./management/erp-integrations.md) | La saisie d'une facture dans l'ERP. |
| Intégrations → [Modèles de facture](./application/invoicing.md#templates) | Les modèles d'où part une nouvelle facture. |
| Intégrations → [Actions](./management/actions.md) | Les appels de connecteur derrière les actions du vendeur. |
| Utilisateurs et sécurité → [Sécurité](./configuration/security/users.md) | Les comptes de NomaUBL et leurs [rôles](./configuration/security/roles.md). |
| Utilisateurs et sécurité → Utilisateurs Liberty vers NomaUBL | La tâche qui donne à chaque utilisateur son compte NomaUBL — voir [Utilisateurs](./configuration/security/users.md). |
| Administration → [Paramètres](./configuration/settings-overview.md) | Les paramètres de NomaUBL, regroupés par domaine. |
| Administration → [Promotion](./management/promotion.md) | Le paramétrage transféré d'un environnement à un autre. |
| Administration → [Versions des fichiers](./management/file-versions.md) | Les fichiers de l'environnement, leurs versions et leurs paquets. |
| Administration → [Corpus de démonstration](./installation/demo-corpus.md) | Un environnement de démonstration rempli de factures fictives. |

---

## La suite

<div style={{display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '12px', margin: '24px 0'}}>
  <Link to="/nomaubl/application" style={{display: 'block', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', textDecoration: 'none', color: 'inherit'}}>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M4 20h16"/><rect x="6" y="11" width="3" height="7" rx="0.5"/><rect x="11" y="6" width="3" height="12" rx="0.5"/><rect x="16" y="9" width="3" height="9" rx="0.5"/></svg>Application →</div>
    <div style={{fontSize: '11px', opacity: 0.7}}>Dashboard, E-Invoicing, E-Reporting, E-Directory, Integration Errors.</div>
  </Link>
  <Link to="/nomaubl/processing/document" style={{display: 'block', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', textDecoration: 'none', color: 'inherit'}}>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M3 11a9 9 0 0 1 15-5l3 3"/><path d="M21 13a9 9 0 0 1-15 5l-3-3"/><path d="M21 3v6h-6"/><path d="M3 21v-6h6"/></svg>Processing →</div>
    <div style={{fontSize: '11px', opacity: 0.7}}>Traitement de document, Extract and Process, Process API.</div>
  </Link>
  <Link to="/nomaubl/ubl-tools/validate" style={{display: 'block', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', textDecoration: 'none', color: 'inherit'}}>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><circle cx="12" cy="12" r="9"/><path d="M8 12.5l2.5 2.5 5.5-6"/></svg>UBL Tools →</div>
    <div style={{fontSize: '11px', opacity: 0.7}}>Validate, XML Viewer, XSL Editor et l'ensemble UBL Defaults.</div>
  </Link>
  <Link to="/nomaubl/configuration" style={{display: 'block', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', textDecoration: 'none', color: 'inherit'}}>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><circle cx="12" cy="12" r="3.2"/><path d="M12 2.5v3M12 18.5v3M2.5 12h3M18.5 12h3M5.2 5.2l2.1 2.1M16.7 16.7l2.1 2.1M18.8 5.2l-2.1 2.1M7.3 16.7l-2.1 2.1"/></svg>Configuration →</div>
    <div style={{fontSize: '11px', opacity: 0.7}}>Documents, paramètres système, connecteurs, sécurité et listes de référence.</div>
  </Link>
  <Link to="/nomaubl/management/command-line" style={{display: 'block', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', textDecoration: 'none', color: 'inherit'}}>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M7 9l3 3-3 3"/><path d="M13 15h4"/></svg>Ligne de commande →</div>
    <div style={{fontSize: '11px', opacity: 0.7}}>Contrôle de service, traitements par lots et référence complète des modes du JAR.</div>
  </Link>
  <Link to="/nomaubl/references/status-reference" style={{display: 'block', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.1)', background: 'rgba(255,255,255,0.02)', textDecoration: 'none', color: 'inherit'}}>
    <div style={{fontSize: '13px', fontWeight: 700, marginBottom: '4px'}}><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round" style={{verticalAlign: '-2px', marginRight: '6px', opacity: 0.85}}><path d="M4 4h6a2 2 0 0 1 2 2v14a2.5 2.5 0 0 0-2.5-2H4z"/><path d="M20 4h-6a2 2 0 0 0-2 2v14a2.5 2.5 0 0 1 2.5-2H20z"/></svg>References →</div>
    <div style={{fontSize: '11px', opacity: 0.7}}>Codes de statut, codes de motif, sémantique UBL, API HTTP.</div>
  </Link>
</div>
