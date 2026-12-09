---
title: NomaUBL dans Liberty
description: "L'application NomaUBL de Liberty : ce qu'elle est, ce que Liberty ajoute à NomaUBL (facturation vers l'ERP, propre à Liberty — données de référence synchronisées depuis JD Edwards, modèles de facture, factures clients et fournisseurs saisies dans JD Edwards ou un autre ERP —, éditeurs de paramétrage refondus — éditeur de documents, éditeur XSL, PDF vers XML, modèles PDF —, Explorateur de données croisant les factures avec les données de l'application source, en standard pour JD Edwards, tableaux de bord, fenêtre de facture, assistant qui connaît la facturation électronique, chaque appel fait au nom de l'utilisateur connecté, comptes NomaUBL des utilisateurs de Liberty, tâches nomaflow), la version de NomaUBL requise et la correspondance entre chaque entrée du menu Liberty et la page NomaUBL qui documente la fonction."
keywords: [NomaUBL, Liberty, Liberty Next, facturation électronique, facturation vers l'ERP, intégration ERP, e-invoicing, application NomaUBL, menu, tableaux de bord, Explorateur de données, nomaflow, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# NomaUBL dans Liberty

**NomaUBL** existe aussi sous la forme d'une application **Liberty** : la même facturation électronique, ouverte depuis le sélecteur d'applications de Liberty (groupe *Facturation électronique*), à côté des autres applications de l'installation. Liberty dessine les écrans ; **NomaUBL conserve son API, ses données, son paramétrage et sa logique de traitement**. Chaque lecture de facture, chaque renvoi, chaque réglage enregistré passe par l'API de NomaUBL, au nom de l'utilisateur connecté et avec ses droits NomaUBL : validation, échanges avec la plateforme, numérotation et notifications se déroulent exactement comme sur ses propres écrans, quel que soit le système source (JD Edwards, SAP, NetSuite ou un ERP spécifique).

Cette section décrit **uniquement ce que Liberty ajoute ou fait autrement**. Pour les fonctions elles-mêmes, chaque page renvoie à la page NomaUBL qui les documente. Les apports majeurs ouvrent la liste de [ce qu'apporte Liberty](#what-liberty-brings) : [la facturation vers l'ERP](#erp-invoicing) — que seul Liberty propose —, [des éditeurs de paramétrage refondus](#editors) et [les factures croisées avec les données de l'application source](#source-data).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlo-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlo-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlo-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlo-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="372" rx="14" fill="url(#nlo-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL dans Liberty</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Liberty dessine les écrans ; NomaUBL garde les données, le paramétrage et les traitements.</text>
  <rect x="240" y="84" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="101" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Au quotidien</text>
  <rect x="240" y="117" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="134" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Données de référence</text>
  <rect x="240" y="150" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="167" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Synchronisation</text>
  <rect x="240" y="183" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="200" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Traitement</text>
  <rect x="240" y="216" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="233" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IT</text>
  <rect x="240" y="249" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="266" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rapports</text>
  <rect x="240" y="282" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="299" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Documentation</text>
  <rect x="240" y="315" width="170" height="26" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="325.0" y="332" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Paramétrage</text>
  <rect x="480" y="140" width="190" height="52" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="575.0" y="163.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">connecteur nomaubl</text>
  <text x="575.0" y="178.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">son compte · nomme l'utilisateur</text>
  <rect x="480" y="262" width="190" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="575.0" y="285.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">pool nomaubl_db</text>
  <text x="575.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Explorateur · tables de facturation</text>
  <rect x="740" y="104" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="124.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · prod</text>
  <text x="850.0" y="139.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">API · paramétrage · traitements</text>
  <rect x="740" y="164" width="220" height="46" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="184.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL · test</text>
  <text x="850.0" y="199.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">un pool serveur chacun</text>
  <rect x="740" y="262" width="220" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="850.0" y="285.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tables de NomaUBL</text>
  <text x="850.0" y="300.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ JD Edwards F0101 · F03B11 · F0411</text>
  <line x1="410" y1="196" x2="478" y2="166" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="97" x2="478" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="410" y1="97" x2="478" y2="284" stroke="#64748b" strokeWidth="1.4" strokeDasharray="4 3" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="160" x2="738" y2="128" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="172" x2="738" y2="186" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="670" y1="288" x2="738" y2="288" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#nlo-flow)"/>
  <line x1="240" y1="344" x2="960" y2="344" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="368" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Liberty ajoute</text>
  <rect x="320" y="357" width="41" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="340.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">rôles</text>
  <rect x="367" y="357" width="137" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="435.5" y="369.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">un compte par utilisateur</text>
  <rect x="510" y="357" width="89" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="554.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">tâches nomaflow</text>
  <rect x="605" y="357" width="70" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="640.0" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Explorateur</text>
  <rect x="681" y="357" width="60" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="711.0" y="369.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">assistant</text>
  <rect x="747" y="357" width="117" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="805.5" y="369.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">choix d'environnement</text>
  <rect x="870" y="357" width="89" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="914.5" y="369.2" fill="#c084fc" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">facturation ERP</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le menu de l'application</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ceux de NomaUBL, données de référence</text>
  <line x1="200" y1="101.0" x2="240" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'ajoute Liberty</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">autour de NomaUBL</text>
  <line x1="200" y1="317.0" x2="240" y2="362" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramétrage dans NomaUBL</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modifié depuis Liberty</text>
  <line x1="1000" y1="97.0" x2="962" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque appel</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par l'API de NomaUBL</text>
  <line x1="1000" y1="157.0" x2="672" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un environnement choisi</text>
  <text x="1010" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par chaque utilisateur</text>
  <line x1="1000" y1="213.0" x2="962" y2="192" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Explorateur de données</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lit les tables sur place</text>
  <line x1="1000" y1="297.0" x2="962" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlo-arrow)"/>
</svg>

---

## Ce qu'apporte Liberty \{#what-liberty-brings\}

Trois apports se détachent : la **facturation vers l'ERP**, que seul Liberty propose, des **éditeurs de paramétrage refondus** pour ceux qui configurent NomaUBL, et un **Explorateur de données qui croise les factures avec les données de l'application source**. Le reste est présenté par usage : travailler sur les factures, interroger l'assistant, être prévenu, exploiter plusieurs NomaUBL, automatiser, adapter et contrôler.

### La facturation vers l'ERP, propre à Liberty \{#erp-invoicing\}

Avec Liberty, les factures sont **établies et saisies dans l'ERP**, et pas seulement transmises à la plateforme : la facture client en comptabilité clients, la facture fournisseur sous forme de pièce en comptabilité fournisseurs, sous le même numéro dans NomaUBL et dans l'ERP. **Cette facturation n'existe que dans Liberty** : les écrans de NomaUBL lui-même ne la proposent pas, et NomaUBL conserve l'UBL, son contrôle et la plateforme, comme pour toute facture.

<svg viewBox="0 0 1200 268" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="loinv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="loinv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="loinv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="loinv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="234" rx="14" fill="url(#loinv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">La facturation vers l'ERP</text>
  <rect x="852" y="34" width="108" height="18" rx="9.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="906.0" y="46.2" fill="#c084fc" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Liberty seulement</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Une facture saisie dans Liberty, transmise par NomaUBL et saisie dans l'ERP</text>
  <rect x="240" y="88" width="150" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="315.0" y="111.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Données de référence</text>
  <text x="315.0" y="126.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">articles · carnet</text>
  <rect x="240" y="158" width="150" height="52" rx="8" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1.2"/>
  <text x="315.0" y="181.0" fill="#fb923c" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Modèles de facture</text>
  <text x="315.0" y="196.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">client · fournisseur</text>
  <rect x="450" y="122" width="160" height="56" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="530.0" y="147.0" fill="#4a9eff" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Éditeur de facture</text>
  <text x="530.0" y="162.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">lignes, comptes, codes fiscaux</text>
  <rect x="670" y="88" width="150" height="52" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="745.0" y="111.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <text x="745.0" y="126.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL · plateforme</text>
  <rect x="670" y="158" width="150" height="52" rx="8" fill="rgba(168,85,247,0.10)" stroke="rgba(168,85,247,0.50)" strokeWidth="1.2"/>
  <text x="745.0" y="181.0" fill="#c084fc" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Intégrations ERP</text>
  <text x="745.0" y="196.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">services · contrôles</text>
  <rect x="860" y="158" width="100" height="52" rx="8" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="910.0" y="181.0" fill="#4ade80" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">L'ERP</text>
  <text x="910.0" y="196.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">JD Edwards…</text>
  <rect x="860" y="88" width="100" height="52" rx="8" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1.2"/>
  <text x="910.0" y="111.0" fill="#e2e8f0" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">La plateforme</text>
  <text x="910.0" y="126.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">PA</text>
  <line x1="390" y1="114" x2="448" y2="140" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="390" y1="184" x2="448" y2="160" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="610" y1="140" x2="668" y2="114" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="610" y1="160" x2="668" y2="184" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="820" y1="114" x2="858" y2="114" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <line x1="820" y1="184" x2="858" y2="184" stroke="#64748b" strokeWidth="1.4" markerEnd="url(#loinv-flow)"/>
  <text x="240" y="238" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Chaque envoi dans IT → Diagnostic → Journal des intégrations · une facture refusée renvoyée, jamais en double</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Synchronisées depuis JDE</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou saisies à la main</text>
  <line x1="200" y1="113.0" x2="240" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
  <rect x="20" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Partie d'un modèle</text>
  <text x="30" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">facture client ou fournisseur</text>
  <line x1="200" y1="189.0" x2="240" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL comme toujours</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">contrôle · plateforme · statuts</text>
  <line x1="1000" y1="113.0" x2="960" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
  <rect x="1000" y="172" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="187" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Saisie dans l'ERP</text>
  <text x="1010" y="200" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son numéro donné par l'ERP</text>
  <line x1="1000" y1="189.0" x2="960" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#loinv-arrow)"/>
</svg>

| Quoi | Dans Liberty |
|---|---|
| **[Données de référence](./reference-data.md)** | Un menu à part entière : articles, carnet d'adresses (clients et fournisseurs), centres de coûts, comptes et codes TVA — copiés depuis JD Edwards par une tâche nomaflow, ou saisis à la main. |
| **[Factures issues d'un modèle](./invoicing.md#templates)** | *Nouvelle facture* part d'une page vierge ou d'un modèle — *Facture client*, *Facture fournisseur*, ou un modèle personnel — ; une ligne commence par son article, le client vient du carnet d'adresses, la société et le type de document de listes. |
| **[Factures ERP](./invoicing.md#erp-lines)** | Chaque ligne porte le code fiscal et le compte de l'ERP, la facture son centre de coûts et son compte de produit : l'UBL et l'ERP concordent toujours. |
| **[Factures fournisseurs à la main](./invoicing.md#supplier-invoices)** | Une facture fournisseur reçue sur papier ou par courriel, saisie dans l'éditeur, conservée comme reçue dans NomaUBL et saisie comme pièce dans l'ERP. |
| **[Un seul numéro dans les deux systèmes](./invoicing.md#erp-number)** | Le numéro suivant de l'ERP, pris à l'enregistrement de la facture et jamais avant : aucun trou dans la série. |
| **[Intégrations ERP](./erp-integrations.md)** | La facture saisie dans l'ERP par un service — comptabilités clients et fournisseurs de JD Edwards livrées, un autre ERP sans code —, contrôlée avant l'appel à l'ERP, renvoyée une fois corrigée mais jamais en double, chaque envoi dans le [journal des intégrations](./erp-integrations.md#log). |

### Des éditeurs de paramétrage refondus \{#editors\}

Les éditeurs écrivent exactement ce qu'écrivent les pages de NomaUBL — même API, mêmes fichiers —, mais chacun est redessiné autour de la tâche, avec l'exemple, le PDF ou le résultat sous les yeux pendant le réglage.

| Éditeur | Ce qui change dans Liberty |
|---|---|
| **[Éditeur de documents](./setup-editors.md#document-editor)** | Les documents en liste (ce que chacun lit, son sens, son mapping, sa clé de découpage et ce qu'il ajoute), puis les sept étapes de NomaUBL en bandeau, chacune indiquant ce qu'elle contient. **L'identification en un seul tableau** — une ligne par champ, lu dans le document ou fixe, la règle PDF qui l'alimente, les éléments d'un exemple choisis d'un clic. **Les règles en tables de décision**, dans l'ordre où NomaUBL les essaie, réordonnées par glisser-déposer, **essayées sur un exemple** qui signale la règle retenue. Un **Essai à blanc** de l'enrichissement sur un exemple avec les connecteurs réels ; **Proposer** / **Tester** pour le modèle d'identifiant UBL. |
| **[Éditeur XSL](./setup-editors.md#xsl-editor)** | Trois étapes — **Modifier**, **Valider**, **Résultat**. Chaque champ montre ce que son chemin lit dans l'exemple ; un clic dans l'arborescence de l'exemple écrit le chemin. **ƒx** décompose une valeur en parties ; les valeurs répétées se modifient sous forme de cartes. Le **jeu de règles** indique combien de champs obligatoires sont mappés et filtre ceux qui manquent. **Mapper avec l'IA** propose les chemins d'après l'exemple. Un exemple issu de quatre sources — un fichier, le serveur NomaUBL, un PDF lu avec les règles de son document, la réponse d'un connecteur —, contrôlé **facture par facture** avec la pré-transformation du document. **Résultat** présente l'UBL comme une facture, ses termes métier à côté. |
| **[PDF vers XML](./setup-editors.md#pdf-to-xml)** | Un réglage par étapes, un paramètre à la fois : choisir *En-tête du tableau*, *Fin des lignes*, *Lignes à ignorer*… puis cliquer sur les lignes du PDF — sans saisir d'expression régulière. Chaque ligne affiche, en couleur, ce que les réglages en font, essayé immédiatement ; **Résultat** rapproche les lignes de chaque facture de son total. |
| **[Modèles PDF](./setup-editors.md#pdf-templates)** | Le concepteur de documents de Liberty : **le vrai PDF au centre** — la facture d'exemple, une vraie facture ou un UBL fourni —, une section choisie d'un clic sur le PDF, ses options à côté. Des blocs modifiés tels qu'ils s'impriment, en langage courant ou à partir des blocs prêts à l'emploi de NomaUBL, glissés à leur place ; les **textes imprimés** en français et en anglais dans un onglet dédié. |
| **[Valeurs UBL par défaut](./setup-editors.md#ubl-defaults)** | Les treize sections côte à côte, les règles en table de décision, la surcharge d'un document signalée face à la valeur commune — et, **avant l'enregistrement**, la liste de ce que NomaUBL ignorerait ou refuserait, les sections concernées en rouge. |

Les vues ci-dessous montrent chaque éditeur tel qu'il se présente dans Liberty, avec ses apports signalés.

#### L'éditeur de documents \{#view-document-editor\}

*L'Éditeur de documents sur l'étape Identification — une ligne par champ, lu dans le document, fixe ou aucun, la règle PDF qui l'alimente, et un échantillon à côté du tableau dont les éléments se choisissent d'un clic.*

<svg viewBox="0 0 1320 624" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldif-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldif-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldif-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldif-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="590" rx="14" fill="url(#ldif-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="176" width="840" height="418" rx="10" fill="rgba(255,255,255,0.015)" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur de documents</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment chaque type de document est lu et transformé en UBL.</text>
  <rect x="930" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="960.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#ldif-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="80" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="283.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="339" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Modèles de document  ›  </text>
  <text x="473.4" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="886" y="80" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="958" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="985.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="1019" y="80" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1049.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Spool XML → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 champs</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.3"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 sur 12 renseignés</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHISSEMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichissement</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 règle(s) · 1 trai…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 champs</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PDF lisible</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 champs</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVANCÉ</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="198" fill="#e2e8f0" fontSize="10.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370" y="198" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">choisissez un élément dans la liste d'un champ, ou cliquez la ligne du champ puis un élément de l'échantillon</text>
  <rect x="920" y="186" width="146" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="993.0" y="200.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⇄ Le régler depuis un PDF</text>
  <text x="254" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CHAMP</text>
  <text x="366" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LU DEPUIS</text>
  <text x="554" y="240" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉLÉMENT OU VALEUR</text>
  <text x="712" y="235" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÈGLE QUI LE LIT</text>
  <text x="712" y="245" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DANS LE PDF</text>
  <line x1="248" y1="252" x2="846" y2="252" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="271" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="254" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">activite</text>
  <rect x="366" y="262" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="396.5" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <rect x="428" y="263" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="457.5" y="275.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="266" x2="488" y2="278" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="275.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="262" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="275.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="554" y="292" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 règle(s) le décident ›</text>
  <line x1="248" y1="296" x2="846" y2="296" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="311" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Type</text>
  <text x="254" y="323" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typePiece</text>
  <rect x="366" y="302" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="396.5" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <rect x="428" y="303" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="457.5" y="315.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="306" x2="488" y2="318" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="315.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="302" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="562" y="315.5" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">FAC</text>
  <text x="554" y="332" fill="#4a9eff" fontSize="8" fontFamily="system-ui, sans-serif">3 règle(s) le décident ›</text>
  <line x1="248" y1="336" x2="846" y2="336" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="351" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">ID du document</text>
  <text x="254" y="363" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">docID</text>
  <rect x="366" y="342" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="343" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="355.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="346" x2="427" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="346" x2="488" y2="358" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="355.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="342" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="355.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Number — 10452</text>
  <text x="690" y="355.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="373" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 10452</text>
  <rect x="554" y="377" width="152" height="16" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="630.0" y="388.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">+ une valeur s'il ne donne rien</text>
  <text x="712" y="355.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">règle: Facture N° (\d+)</text>
  <line x1="248" y1="396" x2="846" y2="396" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="411" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Type de document (JDE)</text>
  <text x="254" y="423" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">typeJDE</text>
  <rect x="366" y="402" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="403" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="415.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="406" x2="427" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="406" x2="488" y2="418" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="415.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="402" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="415.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">DocType — RI</text>
  <text x="690" y="415.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="433" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= RI</text>
  <text x="712" y="415.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">règle: Type ([A-Z]+)</text>
  <line x1="248" y1="440" x2="846" y2="440" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="455" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Société (JDE)</text>
  <text x="254" y="467" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">societeJDE</text>
  <rect x="366" y="446" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="447" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="459.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="450" x2="427" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="450" x2="488" y2="462" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="459.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="446" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="459.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Company — 00001</text>
  <text x="690" y="459.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="477" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 00001</text>
  <text x="712" y="459.5" fill="#94a3b8" fontSize="7.5" fontFamily="ui-monospace, monospace">règle: Société (\d+)</text>
  <line x1="248" y1="484" x2="846" y2="484" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="484" width="598" height="44" rx="4" fill="rgba(74,158,255,0.10)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <rect x="248" y="484" width="3" height="44" fill="#4a9eff"/>
  <text x="254" y="499" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Numéro de client</text>
  <text x="254" y="511" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">numClient</text>
  <rect x="366" y="490" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="491" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="503.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="494" x2="427" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="494" x2="488" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="503.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="490" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="503.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Customer — ACME</text>
  <text x="690" y="503.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="521" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= ACME</text>
  <line x1="248" y1="528" x2="846" y2="528" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="543" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Montant</text>
  <text x="254" y="555" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">montant</text>
  <rect x="366" y="534" width="156" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="367" y="535" width="59" height="18" rx="4" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="396.5" y="547.0" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Le document</text>
  <line x1="427" y1="538" x2="427" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="457.5" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeur fixe</text>
  <line x1="488" y1="538" x2="488" y2="550" stroke="#334155" strokeWidth="1"/>
  <text x="505.0" y="547.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Aucun</text>
  <rect x="554" y="534" width="148" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="563" y="547.2" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Total — 1 440,00</text>
  <text x="690" y="547.2" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">▾</text>
  <text x="554" y="565" fill="#4ade80" fontSize="8" fontFamily="ui-monospace, monospace">= 1 440,00</text>
  <line x1="248" y1="572" x2="846" y2="572" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="588" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Date du document · Date d'échéance · Code de routage · Établissement · Type de traitement…</text>
  <rect x="858" y="216" width="208" height="310" rx="8" fill="#0d1220" stroke="#334155" strokeWidth="1"/>
  <text x="868" y="234" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉCHANTILLON</text>
  <rect x="940" y="224" width="94" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="987.0" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Un autre exemple ▾</text>
  <rect x="1038" y="224" width="18" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="236.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="868" y="256" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <rect x="866" y="264" width="192" height="22" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="874" y="278.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Un clic écrit dans Numéro de client</text>
  <rect x="866" y="292" width="192" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="876" y="305.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Chercher un élément…</text>
  <text x="870" y="330" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Document</text>
  <text x="880" y="344" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Number</text>
  <text x="917.62" y="344" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">10452</text>
  <text x="880" y="358" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DocType</text>
  <text x="922.89" y="358" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="880" y="372" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Company</text>
  <text x="922.89" y="372" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="864" y="375" width="196" height="15" rx="3" fill="rgba(74,158,255,0.16)" stroke="rgba(74,158,255,0.0)" strokeWidth="0"/>
  <text x="880" y="386" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Customer</text>
  <text x="928.16" y="386" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="880" y="400" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Total</text>
  <text x="912.35" y="400" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 440,00</text>
  <text x="880" y="414" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">InvoiceDate</text>
  <text x="943.97" y="414" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-11-30</text>
  <text x="880" y="428" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">DueDate</text>
  <text x="922.89" y="428" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-12-30</text>
  <text x="880" y="442" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Routing</text>
  <text x="922.89" y="442" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2B</text>
  <text x="880" y="456" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Lines</text>
  <text x="890" y="470" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Line</text>
  <text x="917.08" y="470" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">× 2</text>
  <text x="900" y="484" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Item</text>
  <text x="927.08" y="484" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">A-100</text>
  <text x="900" y="498" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="ui-monospace, monospace">Amount</text>
  <text x="937.62" y="498" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">600,00</text>
  <rect x="16" y="121" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="136" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les étapes en bandeau</text>
  <text x="26" y="149" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume son contenu</text>
  <line x1="206" y1="137.0" x2="240" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="16" y="210" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par champ</text>
  <text x="26" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lu dans le document, fixe</text>
  <text x="26" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou aucun</text>
  <line x1="206" y1="232.0" x2="368" y2="262" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="16" y="267" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="282" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les règles le décident</text>
  <text x="26" y="295" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'étape Règles fixe la valeur ;</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic l'ouvre</text>
  <line x1="206" y1="289.0" x2="551" y2="289" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="16" y="348" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="363" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que donne l'élément</text>
  <text x="26" y="376" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la valeur de l'échantillon, lue</text>
  <text x="26" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comme NomaUBL lit le champ</text>
  <line x1="206" y1="370.0" x2="551" y2="370" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="1114" y="170" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le régler depuis un PDF</text>
  <text x="1124" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre PDF vers XML sur ce document ;</text>
  <text x="1124" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque ligne nomme sa règle PDF</text>
  <line x1="1114" y1="192.0" x2="1066" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
  <rect x="1114" y="360" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un échantillon à côté du tableau</text>
  <text x="1124" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cliquer la ligne d'un champ, puis</text>
  <text x="1124" y="400" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un élément : son nom est écrit</text>
  <line x1="1114" y1="382.0" x2="1066" y2="382" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldif-arrow)"/>
</svg>

*L'Éditeur de documents sur l'étape Règles — deux tables de décision dans l'ordre où NomaUBL les essaie, les conditions en pastilles, et un exemple essayé qui signale la règle gagnante.*

<svg viewBox="0 0 1320 686" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="ldrf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="ldrf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="ldrf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="ldrf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="16" width="880" height="592" rx="14" fill="url(#ldrf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Éditeur de documents</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Comment chaque type de document est lu et transformé en UBL.</text>
  <rect x="930" y="30" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="960.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="997" y="30" width="83" height="22" rx="5" fill="url(#ldrf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="44.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="240" y="80" width="87" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="283.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="339" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Modèles de document  ›  </text>
  <text x="473.4" y="95" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="886" y="80" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="919.0" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Exporter</text>
  <rect x="958" y="80" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="985.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <rect x="1019" y="80" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1049.5" y="94.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="240.0" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="249.0" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOURCE</text>
  <text x="249.0" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Spool XML → XSL → U…</text>
  <text x="249.0" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">13 champs</text>
  <line x1="354.1428571428571" y1="137" x2="360.1428571428571" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="361.1428571428571" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="370.1428571428571" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFICATION</text>
  <text x="370.1428571428571" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">10 sur 12 renseignés</text>
  <line x1="475.2857142857142" y1="137" x2="481.2857142857142" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="482.2857142857143" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="491.2857142857143" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENRICHISSEMENT</text>
  <text x="491.2857142857143" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">1 enrichissement</text>
  <line x1="596.4285714285714" y1="137" x2="602.4285714285714" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="603.4285714285714" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,159,10,0.10)" stroke="#fb923c" strokeWidth="1.3"/>
  <text x="612.4285714285714" y="129" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLES</text>
  <text x="612.4285714285714" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">3 règle(s) · 1 trai…</text>
  <line x1="717.5714285714286" y1="137" x2="723.5714285714286" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="724.5714285714286" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="733.5714285714286" y="129" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="733.5714285714286" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices.xsl</text>
  <text x="733.5714285714286" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">11 champs</text>
  <line x1="838.7142857142857" y1="137" x2="844.7142857142857" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="845.7142857142857" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854.7142857142857" y="129" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="854.7142857142857" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PDF lisible</text>
  <text x="854.7142857142857" y="154" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">8 champs</text>
  <line x1="959.8571428571428" y1="137" x2="965.8571428571428" y2="137" stroke="#334155" strokeWidth="1"/>
  <rect x="966.8571428571429" y="114" width="113.14285714285714" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="975.8571428571429" y="129" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AVANCÉ</text>
  <text x="975.8571428571429" y="143" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2</text>
  <text x="254" y="197" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ACTIVITÉ ET TYPE</text>
  <text x="380.0" y="197" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">fixés par la première règle qui s'applique ; sinon ce que lit l'Identification</text>
  <rect x="953" y="185" width="113" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1009.5" y="199.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une règle</text>
  <text x="254" y="226" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Essayer sur un exemple</text>
  <rect x="374.88" y="214" width="103" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="426.38" y="227.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Un autre exemple ▾</text>
  <rect x="485.88" y="216" width="103" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="537.38" y="227.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">invoices_sample.xml</text>
  <text x="254" y="252" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">donne</text>
  <rect x="289.2" y="241" width="228" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="403.2" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Activité MAGASINS · règle « Factures magasins »</text>
  <rect x="523.2" y="241" width="188" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="617.2" y="252.2" fill="#4ade80" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Type FAC · règle « Factures magasins »</text>
  <rect x="240" y="266" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="450" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">QUAND (TOUTES VRAIES)</text>
  <text x="796" y="280.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ALORS</text>
  <text x="252" y="304" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="304" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="304" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Avoirs magasins</text>
  <rect x="450" y="294" width="153.36" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type JDE</text>
  <text x="501.4" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">dans la liste</text>
  <text x="563.64" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RM, RC</text>
  <rect x="607.36" y="294" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="615.36" y="306" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Société</text>
  <text x="653.96" y="306" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="662.96" y="306" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="304" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="304" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="796" y="316" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="316" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">AV</text>
  <text x="1030" y="304" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="304" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="328" x2="1080" y2="328" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="328" width="840" height="40" rx="0" fill="rgba(50,215,75,0.09)" stroke="rgba(50,215,75,0.0)" strokeWidth="0"/>
  <rect x="240" y="328" width="3" height="40" fill="#4ade80"/>
  <text x="252" y="344" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="344" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="292" y="344" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Factures magasins</text>
  <rect x="292" y="351" width="101" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="342.5" y="361.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">gagne sur l'exemple</text>
  <rect x="450" y="334" width="132.88" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type JDE</text>
  <text x="501.4" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">dans la liste</text>
  <text x="563.64" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">RI</text>
  <rect x="586.88" y="334" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="594.88" y="346" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Société</text>
  <text x="633.48" y="346" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="642.48" y="346" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00001</text>
  <text x="796" y="344" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="344" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">MAGASINS</text>
  <text x="796" y="356" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="356" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">FAC</text>
  <text x="1030" y="344" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="368" x2="1080" y2="368" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="384" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="384" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="292" y="384" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Centrale</text>
  <rect x="450" y="374" width="90.20000000000005" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="386" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Société</text>
  <text x="496.6" y="386" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">=</text>
  <text x="505.6" y="386" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">00002</text>
  <text x="796" y="384" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="384" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">CENTRALE</text>
  <text x="796" y="396" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="396" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">FAC</text>
  <text x="1030" y="384" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="384" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="408" x2="1080" y2="408" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="450" y="424" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">aucune règle ne s'applique</text>
  <text x="796" y="424" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Activité</text>
  <text x="837.84" y="424" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">MAGASINS (fixe)</text>
  <text x="796" y="436" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Type</text>
  <text x="819.92" y="436" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">FAC (fixe)</text>
  <rect x="240" y="176" width="840" height="268" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="479" fill="#4a9eff" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRAITEMENT</text>
  <text x="338.0" y="479" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">traiter comme un autre type de document, ou exclure — la première règle qui s'applique</text>
  <rect x="953" y="467" width="113" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1009.5" y="481.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une règle</text>
  <rect x="240" y="492" width="840" height="22" rx="0" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">#</text>
  <text x="292" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="450" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">QUAND (TOUTES VRAIES)</text>
  <text x="796" y="506.5" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ALORS</text>
  <text x="252" y="530" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="266" y="530" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="292" y="530" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Clients internes</text>
  <rect x="450" y="520" width="138.64" height="17" rx="8.5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="458" y="532" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Client</text>
  <text x="491.8" y="532" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">dans la liste</text>
  <text x="554.04" y="532" fill="#e2e8f0" fontSize="8" fontWeight="700" fontFamily="ui-monospace, monospace">99999</text>
  <text x="796" y="530" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">Exclure (enregistré seulement,</text>
  <text x="796" y="542" fill="#fb923c" fontSize="8.5" fontFamily="ui-monospace, monospace">jamais envoyé)</text>
  <text x="1030" y="530" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="1050" y="530" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="240" y1="554" x2="1080" y2="554" stroke="#1f2937" strokeWidth="1"/>
  <text x="292" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="450" y="570" fill="#94a3b8" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">aucune règle ne s'applique</text>
  <text x="796" y="570" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">→ Traiter comme le type de traitement</text>
  <text x="796" y="582" fill="#e2e8f0" fontSize="8.5" fontFamily="ui-monospace, monospace">lu (Routing)</text>
  <rect x="240" y="458" width="840" height="132" rx="10" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <rect x="16" y="279" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="294" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Table de décision</text>
  <text x="26" y="307" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la première qui s'applique l'emporte ;</text>
  <text x="26" y="319" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ligne se déplace en la glissant</text>
  <line x1="206" y1="301.0" x2="249" y2="301" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="16" y="342.5" width="190" height="32" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="357.5" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La règle gagnante signalée</text>
  <text x="26" y="370.5" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">celle qui l'emporte sur l'exemple</text>
  <line x1="206" y1="358.5" x2="289" y2="358.5" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="16" y="454" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="26" y="469" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Traitement</text>
  <text x="26" y="482" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">traiter comme un autre type, ou</text>
  <text x="26" y="494" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">exclure (enregistré, jamais envoyé)</text>
  <line x1="206" y1="476.0" x2="240" y2="476" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="1114" y="214" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="229" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Essayer sur un exemple</text>
  <text x="1124" y="242" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">XML, fichier du serveur ou PDF ;</text>
  <text x="1124" y="254" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL essaie les règles modifiées</text>
  <line x1="1114" y1="236.0" x2="590.88" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="1114" y="399" width="190" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1124" y="414" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sinon</text>
  <text x="1124" y="427" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucune règle ne s'applique : ce</text>
  <text x="1124" y="439" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">que lit l'Identification</text>
  <line x1="1114" y1="421.0" x2="946" y2="421" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
  <rect x="640" y="624" width="220" height="44" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="650" y="639" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions en pastilles</text>
  <text x="650" y="652" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un champ, un opérateur, une valeur —</text>
  <text x="650" y="664" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">toutes doivent être vraies</text>
  <line x1="750.0" y1="624" x2="574.64" y2="537" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#ldrf-arrow)"/>
</svg>

#### L'éditeur XSL \{#view-xsl-editor\}

*L'Éditeur XSL à l'étape Modifier — les groupes du mapping, chaque champ avec ce que son chemin lit dans l'exemple, l'arbre de l'exemple pour choisir un chemin, le compteur du jeu de règles, ƒx et Mapper avec l'IA.*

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

*L'Éditeur XSL à l'étape Résultat — l'UBL produit par l'exemple, présenté comme une facture, avec ses termes métier à côté ; un terme cliqué est encadré sur la facture.*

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

#### PDF vers XML \{#view-pdf-to-xml\}

*PDF vers XML dans Liberty : le tableau des lignes se configure un réglage à la fois, directement sur les lignes du PDF, chacune colorée selon ce qu’en font les réglages ; les lignes de chaque facture sont comparées à son total, sans saisir d’expression régulière.*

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

#### Les modèles PDF \{#view-pdf-templates\}

*Modèles PDF dans Liberty : les réglages de la page sur une bande, les sections dans l’ordre d’impression, le vrai PDF au centre où un clic choisit une section, ses options à côté ; un bloc composé d’éléments prêts à l’emploi déposés sur « + ajouter ici », et les textes imprimés en anglais et en français.*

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

### Les factures croisées avec les données sources \{#source-data\}

L'[Explorateur de données](./dashboards.md#data-explorer) lit les tables de NomaUBL **sur place** et place à côté les **données propres à l'application source**, dans un même modèle à filtrer, regrouper et représenter en graphique sans écrire de requête : les factures déposées sur la plateforme mais encore ouvertes en comptabilité clients, les rejets par catégorie de client, le délai entre émission et dépôt, la TVA par taux et par mois.

- **JD Edwards, en standard** : le modèle est livré avec le carnet d'adresses, les comptes clients et les comptes fournisseurs de JD Edwards (F0101, F03B11, F0411) reliés aux factures de NomaUBL, huit analyses et le tableau de bord *Vue d'ensemble de la facturation électronique*. Quand la base de NomaUBL n'atteint pas celle de JD Edwards, une tâche nomaflow copie ces tables à côté de celles de NomaUBL — voir [La base de l'Explorateur de données](./setup.md#explorer-database).
- **Une autre application source** (SAP, NetSuite, un ERP spécifique) : ses tables s'ajoutent au modèle par un connecteur, dans l'[éditeur de modèle](../../liberty/framework/explorer/model.md) de Liberty.
- **Enregistré, partagé, exporté** : les analyses et le tableau de bord sont enregistrés et partagés, avec tableaux croisés, graphiques et export Excel et PDF.
- **Quand les bases sont séparées**, des tâches nomaflow copient chaque nuit les tables de JD Edwards à côté de celles de NomaUBL — les comptes clients et fournisseurs en delta sur leur date de mise à jour, les tables complètes une fois par semaine —, ce qui rend l'Explorateur utilisable dans les deux configurations.
- **Interrogé en langage courant** : l'[assistant](../../liberty/framework/ai-assistant.md) de Liberty interroge le modèle avec les droits de l'utilisateur ; les mêmes outils sont proposés par [MCP](../../liberty/framework/mcp.md) (Claude Desktop, claude.ai).

### Travailler sur les factures \{#work\}

- **Des actions sur les factures cochées, suivies dans une fenêtre** : renvoyer ou retraiter une sélection, avec la progression, les décomptes, **Annuler** et **Exécuter en arrière-plan** ; l'exécution reste visible sur sa carte de tableau de bord — voir [Factures et documents](./invoices.md#selection-actions).
- **Parcourir les factures depuis la liste** : précédente / suivante dans l'ordre de la liste (*3 / 50*), aux touches fléchées — voir [Parcourir les factures](./invoices.md#stepping).
- **Une fenêtre de facture plus complète** : document et type JD Edwards, marque de revue, codes motif et action, profil, commande client, remises et frais, détail des lignes, le PDF à côté de la facture — voir [La fenêtre de facture](./invoices.md#invoice).
- **Les grilles de Liberty** : des listes paginées par NomaUBL sur l'ensemble de ses données (le total affiché), ouvertes sur les vues de liste réglées dans NomaUBL — colonnes, ordre, largeurs, tri —, des [vues enregistrées](../../liberty/framework/saved-views.md) personnelles ou partagées, regroupement, filtres, choix des colonnes, export Excel ; les statuts en couleur d'après les groupes de NomaUBL ; une vue de lecture pour les notifications, les échecs et les références.
- **Seulement les actions permises** : chaque bouton suit le rôle NomaUBL de l'utilisateur ; ce que ce rôle n'accorde pas n'est pas proposé — voir [Les actions suivent le rôle NomaUBL](./setup.md#nomaubl-rights).
- **Des cartes de tableau de bord qui agissent** : une carte lance ses actions sur ce qu'elle compte — *Tout renvoyer*, *Tout retraiter*, *Ouvrir les factures*, *Suspendre les relèves* sur le tableau de bord IT — voir [Reprises](./dashboards.md#recoveries). Chaque chiffre est comparé à la période précédente, chaque barre ou ligne ouvre les factures qu'elle compte.
- **Un diagnostic qui suit l'erreur** : d'un événement ou d'un échec, on passe à sa facture, au détail de l'erreur, au journal de traitement de son fichier, à son exécution dans les tâches planifiées ou aux autres événements de sa règle ; les événements regroupés par facture, le journal de traitement par exécution ou à plat — voir [Diagnostic](./diagnostics-and-reports.md#diagnostics).
- **Le fichier de TVA du comptable** : la déclaration de TVA exportée vers Excel avec une ligne par zone, taux et type d'opération, des sous-totaux et la TVA nette signée, et la même déclaration en PDF — voir [Déclaration de TVA](./diagnostics-and-reports.md#vat-declaration).

### Interroger l'assistant \{#assistant\}

L'[assistant](../../liberty/framework/ai-assistant.md) de Liberty connaît la facturation électronique et l'application :

- **Des questions de départ**, par thème — reste à traiter, période, statuts et erreurs, TVA et e-reporting, technique, paramétrage — et sur les principaux écrans : factures, e-documents, e-reporting, tâches planifiées, diagnostic, journal du serveur, intégrité des statuts, déclaration de TVA, e-annuaire, documents à traiter.
- **Des procédures suivies pas à pas**, qui citent les menus et les boutons de l'application : corriger et renvoyer une facture en erreur, répondre à un refus, un litige ou une suspension, débloquer une facture arrêtée dans un statut, traiter un destinataire introuvable, voir ce qui attend une action, préparer la déclaration de TVA, mener le cycle du e-reporting, corriger un document qui ne se convertit pas, retrouver une facture jamais arrivée dans NomaUBL, suivre une facture vers l'ERP, saisir une facture fournisseur à la main, tenir le carnet d'adresses, suivre les tâches planifiées de NomaUBL, donner un accès à un utilisateur, ajouter un environnement.
- **Les chiffres de NomaUBL** : une facture complète (statut, motif, cycle de vie, constats, parties, totaux, et ce que NomaUBL accepterait d'en faire maintenant), les chiffres de la page Statistiques, ceux de la déclaration de TVA, un destinataire recherché dans l'e-annuaire — en lecture seule, au nom de l'utilisateur connecté, dans l'environnement choisi, chacun soumis au droit de la page dont il provient.
- **La facture ouverte** : son numéro et ses clés JD Edwards, son statut et son motif, l'action attendue, le client, les dates, les montants et les constats sont transmis à l'assistant ; une question sur « cette facture » n'a donc pas besoin de numéro.
- **Demander à l'assistant** termine le menu de ligne des quatre écrans du diagnostic : la question reprend les valeurs de la ligne, dans la langue de l'utilisateur.

L'assistant est proposé aux utilisateurs dont le rôle autorise la conversation.

### Être prévenu \{#be-told\}

- **Une seule cloche pour tout** : les avis de NomaUBL à côté de ceux de Liberty, marqués *NomaUBL* — un clic marque l'avis lu dans NomaUBL et ouvre sa facture ; chaque utilisateur lit la boîte de son propre compte NomaUBL — voir [La cloche de Liberty](./notifications.md#bell).
- **Des règles de notification lisibles et testables** : chaque règle écrite comme une phrase et modifiée une partie à la fois ; un essai à blanc indique si elle se déclencherait et pourquoi, pour qui et avec quels appels, avant tout envoi réel — voir [Règles de notification](./notifications.md#rules).

### Exploiter plusieurs NomaUBL \{#several\}

- **NomaHub** : tous les environnements NomaUBL d'un serveur sur une seule page — créer, démarrer, arrêter, redémarrer, tout mettre à jour, les rattacher à Liberty —, avec ce qui demande attention — voir [NomaHub](../../liberty/nomahub/overview.md).
- **Un seul Liberty pour plusieurs environnements NomaUBL** : l'utilisateur choisit l'environnement, et chaque écran et chaque tâche le suivent — voir [Plusieurs environnements](./setup.md#environments).

### Automatiser \{#automate\}

- **Planification** : les tâches de NomaUBL lancées par le planificateur de Liberty, avec reprises, alertes en cas d'échec, détection des exécutions manquées, et un historique avec ses journaux et ses fichiers — voir [Synchronisation et tâches](./sync-and-jobs.md#nomaflow-jobs).
- **Données de référence depuis JD Edwards** : articles, carnet d'adresses, centres de coûts, comptes et codes TVA copiés par la tâche *Articles et carnet d'adresses depuis JD Edwards* — voir [Données de référence](./reference-data.md#sync).
- **Interfaces** : les données de JD Edwards (ou d'un autre système) copiées dans la base de NomaUBL, en complet ou en delta, sous forme de flux dessiné — voir [Interfaces](../../liberty/framework/interfaces.md).

### Adapter et contrôler \{#control\}

- **Modifié sans code** : le [Studio](../../liberty/framework/studio.md) présente l'application entière ; une grille modifiée, un écran ajouté sur JD Edwards, une entrée de menu ajoutée — conservés lors des mises à jour.
- **Droits et périmètre** : les rôles de Liberty avec un périmètre de données (un utilisateur ne voit que les lignes d'une société — voir [Accès par ligne](../../liberty/framework/cookbook/row-level-access.md)) ; des rôles prédéfinis — lecteur, opérateur, administrateur, développeur — qui se cumulent ([Rôles](./setup.md#roles)) ; l'authentification unique ([OIDC](../../liberty/framework/cookbook/oidc-sso.md)) ; chaque appel à NomaUBL fait au nom de l'utilisateur connecté, si bien que son rôle NomaUBL décide de ce qu'il voit et fait ([Chaque appel au nom de l'utilisateur connecté](./setup.md#acting-user)).
- **Des comptes NomaUBL tenus à jour** : les utilisateurs de Liberty qui ont NomaUBL reçoivent leur compte NomaUBL, avec le rôle qui correspond à leurs rôles Liberty — par une tâche de nuit, ou utilisateur par utilisateur depuis *Comptes* ; les rôles standard *operator* et *developer* de NomaUBL sont créés là où ils manquent — voir [Les comptes NomaUBL des utilisateurs de Liberty](./setup.md#users-sync).
- **Livraison et contrôles** : l'[historique](../../liberty/framework/configuration/config-history.md) de chaque modification de configuration ; des [packages](../../liberty/framework/build/packages.md) promus du test à la production ; un contrôle d'intégrité qui repère ce qui n'est plus accessible ; des [tests de non-régression](../../liberty/framework/build/tests.md) sur l'API de NomaUBL.
- **Bilingue et adaptatif** : anglais et français partout — étapes, champs et aides de l'éditeur de documents compris —, utilisable sur tablette ou téléphone ([Mobile](../../liberty/framework/mobile.md)).

---

## Version de NomaUBL requise \{#release\}

L'application est construite sur **NomaUBL 2026.12.02.1** : utiliser cette version ou une version ultérieure. C'est elle qui exécute chaque appel avec les droits de l'utilisateur connecté et qui indique ces droits à Liberty. Avec un NomaUBL plus ancien, les actions qui suivent le rôle NomaUBL de l'utilisateur sont masquées, les autres fonctions qui demandent une version plus récente l'indiquent à l'écran (par exemple l'éditeur de facture ou le résultat de l'éditeur XSL), et le reste fonctionne normalement. La facturation depuis Liberty demande **NomaUBL 2026.12.09.1** : cette version enregistre comme reçue une facture fournisseur saisie à la main, et classe chaque facture sous l'activité et le type de son modèle. La version de NomaUBL de chaque environnement est affichée dans **NomaHub** — voir [Environnements NomaUBL](../../liberty/nomahub/nomaubl-environments.md).

---

## Correspondance du menu \{#menu-map\}

Le menu Liberty reprend les groupes de NomaUBL, auxquels s'ajoutent les *Données de référence*. Pour chaque entrée, le tableau donne la page NomaUBL qui documente la fonction et la page de cette section qui décrit les différences dans Liberty.

### Au quotidien \{#menu-daily\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Synthèse de la facturation** | [Synthèse](../application/billing-overview.md) | [Tableaux de bord](./dashboards.md#billing-overview) |
| **Exploitation** | [Exploitation](../application/dashboard.md) | [Tableaux de bord](./dashboards.md#operations) |
| **Statistiques** | [Statistiques](../application/statistics.md) | [Tableaux de bord](./dashboards.md#statistics) |
| **Explorateur de données** | [Explorateur](../application/explorer.md) | [Explorateur de données](./dashboards.md#data-explorer) |
| **E-Invoicing** | [E-Invoicing](../application/invoices.md), [Détail d'une facture](../application/invoice-detail.md), [Actions sur une facture](../application/invoice-actions.md) | [Factures et documents](./invoices.md) |
| **E-Documents** | [E-Documents](../application/edocuments.md) | [E-Documents](./invoices.md#e-documents) |
| **E-Annuaire** | [E-Directory](../application/edirectory.md) | [E-Annuaire](./diagnostics-and-reports.md#e-directory) |
| **Déclaration de TVA** | [Déclaration de TVA](../application/vat-declaration.md) | [Déclaration de TVA](./diagnostics-and-reports.md#vat-declaration) |
| **E-reporting** | [E-Reporting](../application/ereporting.md) | [E-reporting](./diagnostics-and-reports.md#e-reporting) |
| **Notifications** | [Notifications](../application/notifications.md) | [Boîte de notifications](./notifications.md#inbox), [La cloche de Liberty](./notifications.md#bell) |

### Données de référence \{#menu-reference\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Articles** | — (propre à Liberty) | [Données de référence](./reference-data.md#items) |
| **Carnet d'adresses** | — (propre à Liberty) | [Données de référence](./reference-data.md#address-book) |
| **Centres de coûts** | — (propre à Liberty) | [Données de référence](./reference-data.md#business-units) |
| **Comptes** | — (propre à Liberty) | [Données de référence](./reference-data.md#accounts) |
| **Codes TVA** | — (propre à Liberty) | [Données de référence](./reference-data.md#tax-codes) |

### Synchronisation \{#menu-sync\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Tâches planifiées** | [Tâches planifiées](../sync/scheduled-jobs/overview.md) | [Synchronisation et tâches](./sync-and-jobs.md#scheduled-jobs) |
| **Import plateforme** | [Import](../sync/import.md) | [Synchronisation et tâches](./sync-and-jobs.md#nomaflow-jobs) |
| **Récupération des statuts** | [Récupération des statuts](../sync/retrieve-statuses.md) | [Synchronisation et tâches](./sync-and-jobs.md#nomaflow-jobs) |
| **Intégrité des statuts**, **Ordre du cycle de vie** | [Contrôles du cycle de vie](../sync/scheduled-jobs/lifecycle-checks.md) | [Intégrité des statuts](./sync-and-jobs.md#status-integrity), [Ordre du cycle de vie](./sync-and-jobs.md#lifecycle-order) |
| **Documents à traiter** | [Récupération des entrées](../sync/fetch-input.md), [Dossiers surveillés](../management/watched-folders.md) | [Synchronisation et tâches](./sync-and-jobs.md#documents-to-process) |

### Traitement \{#menu-processing\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Traiter** | [Traiter un document](../processing/document.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |
| **Extraire et traiter** | [Extraire et traiter](../processing/extract-and-process.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |
| **Valider uniquement** | [Validation](../ubl-tools/validate.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |
| **Extraction → Archive**, **Serveur JDE**, **BI Publisher** | [Extraction de l'archive](../extract/extract-archive.md), [Extraction FTP](../extract/extract-ftp.md), [Extraction BIP](../extract/extract-bip.md) | [Éditeurs de paramétrage](./setup-editors.md#processing) |

### IT \{#menu-it\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Tableau de bord IT** | [Tableau de bord IT](../application/tech-dashboard.md) | [Tableaux de bord](./dashboards.md#it-dashboard) |
| **Diagnostic → Règles en échec**, **Événements d'intégration** | [Erreurs d'intégration](../application/diagnostics/integration-errors.md) | [Diagnostic](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostic → Échecs** | [Échecs](../application/diagnostics/failures.md) | [Diagnostic](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostic → Journal de traitement** | [Journal de traitement](../application/diagnostics/processing-log.md) | [Diagnostic](./diagnostics-and-reports.md#diagnostics) |
| **Diagnostic → Journal des intégrations** | — (propre à Liberty) | [Intégrations ERP](./erp-integrations.md#log) |
| **Journal du serveur** | [Journal du serveur](../application/diagnostics/server-log.md) | [Diagnostic](./diagnostics-and-reports.md#server-log) |
| **Règles de notification** | [Règles de notification](../management/notification-rules.md) | [Règles de notification](./notifications.md#rules) |

### Rapports et Documentation \{#menu-reports\}

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Rapports → Contrôles d'intégrité** | [Rapports](../application/reports/overview.md#integrite) | [Rapports](./diagnostics-and-reports.md#reports) |
| **Rapports → Rapport d'audit**, **Rapport d'implémentation**, **Rapport technique** | [Audit](../application/reports/audit-report.md), [Implémentation](../application/reports/implementation-report.md), [Technique](../application/reports/technical-report.md) | [Rapports](./diagnostics-and-reports.md#reports) |
| **Documentation → Site de documentation** | — (ouvre cette section dans un nouvel onglet) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Versions** (Notes de version, Mises à jour) | [Notes de version](../release-notes.md), [Mise à jour](../installation/upgrade.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Facturation électronique** (Référence des statuts, Codes motif, Référence UBL, Règles de gestion, Repères des règles de gestion, Jeux de règles, Schematrons) | [Référence des statuts](../references/status-reference.mdx), [Codes motifs](../references/reason-codes.mdx), [Référence UBL](../references/ubl-reference.mdx), [Règles métier](../references/business-rules.mdx), [Jeux de règles](../ubl-tools/rule-sets.md), [Schematrons](../references/schematrons.md) | [Documentation](./diagnostics-and-reports.md#documentation) |
| **Documentation → Développeur** (Tables, Clés de configuration, Flux, API) | [Tables de la base](../references/database-tables.md), [Référence développeur](../references/developer.md), [Référence de l'API](/nomaubl/api-reference/) | [Documentation](./diagnostics-and-reports.md#documentation) |

### Paramétrage \{#menu-setup\}

Le *Paramétrage* est regroupé par usage : *Documents*, *Intégrations*, *Utilisateurs et sécurité*, *Administration*.

| Entrée du menu Liberty | Documentation NomaUBL | Différences dans Liberty |
|---|---|---|
| **Documents → Éditeur de documents** | [Documents](../management/documents.md) | [Éditeurs de paramétrage](./setup-editors.md#document-editor) |
| **Documents → Éditeur XSL** | [Éditeur XSL](../ubl-tools/xsl-editor.md) | [Éditeurs de paramétrage](./setup-editors.md#xsl-editor) |
| **Documents → Valeurs UBL par défaut** | [Valeurs UBL par défaut](../ubl-tools/ubl-defaults/overview.md) | [Éditeurs de paramétrage](./setup-editors.md#ubl-defaults) |
| **Documents → Modèles PDF** | [Modèles PDF](../management/pdf-templates.md) | [Éditeurs de paramétrage](./setup-editors.md#pdf-templates) |
| **Documents → PDF vers XML** | [PDF vers XML](../processing/pdf-to-xml.md) | [Éditeurs de paramétrage](./setup-editors.md#pdf-to-xml) |
| **Intégrations → Intégrations ERP** | — (propre à Liberty) | [Intégrations ERP](./erp-integrations.md) |
| **Intégrations → Modèles de facture** | — (propre à Liberty) | [Facturer depuis Liberty](./invoicing.md#templates) |
| **Intégrations → Actions** | [Liaisons d'actions](../management/actions.md) | [Éditeurs de paramétrage](./setup-editors.md#actions) |
| **Utilisateurs et sécurité → Sécurité** | [Utilisateurs](../configuration/security/users.md), [Rôles](../configuration/security/roles.md) | [Paramètres et sécurité](./settings-and-security.md#security) |
| **Utilisateurs et sécurité → Utilisateurs Liberty vers NomaUBL** | [Utilisateurs](../configuration/security/users.md) | [Les comptes NomaUBL des utilisateurs de Liberty](./setup.md#users-sync) |
| **Administration → Paramètres** | [Vue d'ensemble des paramètres](../configuration/settings-overview.md) | [Paramètres et sécurité](./settings-and-security.md#settings-home) |
| **Administration → Promotion** | [Promotion](../management/promotion.md) | [Éditeurs de paramétrage](./setup-editors.md#promotion) |
| **Administration → Versions des fichiers** | [Versions des fichiers](../management/file-versions.md) | [Éditeurs de paramétrage](./setup-editors.md#file-versions) |
| **Administration → Corpus de démonstration** | [Corpus de démonstration](../installation/demo-corpus.md) | [Synchronisation et tâches](./sync-and-jobs.md#demo-corpus) |

---

## Accès

L'application apparaît dans le sélecteur dès que la licence Liberty couvre NomaUBL et que l'utilisateur possède l'un de ses rôles. Sa carte, **NomaUBL**, dans **Liberty → Vue d'ensemble**, ouvre sa page, qui indique ce qu'elle apporte et ce qu'elle demande, et permet de l'installer — voir [Vue d'ensemble](../../liberty/framework/studio.md#overview). Sa mise en place — le serveur, le compte avec lequel Liberty se connecte, les environnements, les comptes NomaUBL des utilisateurs — est décrite dans [Connecter Liberty à NomaUBL](./setup.md).

---

## Conseils & bonnes pratiques

- **Garder les écrans de NomaUBL pour ce qu'ils sont seuls à faire.** Liberty passe par l'API de NomaUBL : une fonction sans écran Liberty reste disponible dans NomaUBL.
- **Mettre NomaUBL à jour en premier.** Une fonction qui demande une version plus récente l'indique ; aligner tous les environnements sur la version attendue par l'application fait disparaître ces messages.
- **Mettre en place l'utilisateur représenté, puis donner leurs comptes aux utilisateurs.** Sans secret partagé, chaque appel est fait au nom du compte de Liberty ; avec lui, un utilisateur sans compte NomaUBL est refusé — lancer *Utilisateurs Liberty vers NomaUBL* ; les administrateurs et les super-utilisateurs agissent au nom du compte de Liberty et n'en ont pas besoin — voir [Chaque appel au nom de l'utilisateur connecté](./setup.md#acting-user).
