---
title: Règles de notification
description: "Règles de notification de NomaUBL : quels changements de statut d'une facture préviennent quelqu'un (cloche et boîte de réception du portail, e-mail avec le PDF de la facture) et quels appels de connecteurs suivent — chaque règle lue en une phrase, modifiée en quatre étapes (Quand, Qui, Message, Puis appeler) et essayée sur une vraie facture sans rien envoyer."
keywords: [NomaUBL, règles de notification, notification-rule, déclencheur, statut, motif de rejet, portail, cloche, boîte de réception, e-mail, appel de connecteur, essayer une règle, envoyer pour de vrai, call.N, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Règles de notification

La page **Règles de notification** est le côté **écriture** du système de notifications. Chaque règle définit :

- **quand** elle se déclenche — les statuts atteints par une facture, les motifs, les factures émises ou reçues ;
- **qui** est prévenu — dans le portail (tout le monde, un utilisateur, un rôle) et / ou par e-mail, avec le PDF de la facture en pièce jointe ;
- **ce que dit** le message — un objet et un texte, ou ceux de NomaUBL par défaut ;
- **quels appels** suivent — des connecteurs API ou SQL, dans l'ordre.

Une règle est évaluée après chaque changement de statut écrit en base : par le traitement, par un statut posé à la main, par les tâches de synchronisation et par la ligne de commande (`-process`, `-fetch-import`, `-fetch-status`, `-fetch-single`, `-fetch-all`). Un échec d'envoi n'annule jamais la mise à jour du statut.

Le côté **lecture** — la boîte de réception où chacun lit ses notifications, et la cloche — est décrit sur la page [Notifications](../application/notifications.md).

La page s'applique quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé. Les déclencheurs s'appuient sur le catalogue des statuts et les codes de motif de rejet standard, jamais sur des codes propres au système source.

Accès : **IT → Règles de notification**.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nrl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nrl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nrl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nrl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="880" height="448" rx="14" fill="url(#nrl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Règles de notification</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ce que fait NomaUBL quand une facture atteint un statut : prévenir quelqu'un, appeler un connecteur.</text>
  <rect x="997" y="32" width="83" height="22" rx="5" fill="url(#nrl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.5" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="928" y="32" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="958.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="848" y="32" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="884.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="785" y="32" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="812.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <line x1="220" y1="80" x2="1100" y2="80" stroke="#1f2937" strokeWidth="1"/>
  <rect x="236" y="94" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="246" y="109.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Trouver une règle, un statut…</text>
  <rect x="236" y="128" width="200" height="42" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="246" y="145" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">alerts-ar</text>
  <text x="246" y="160" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">210, 213 · portail + e-mail · déclenchée 12×</text>
  <rect x="388" y="134" width="40" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="408.0" y="144.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="236" y="176" width="200" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="246" y="193" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">disputes-ap</text>
  <text x="246" y="208" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">207 · portail + 1 appel(s)</text>
  <rect x="316" y="182" width="112" height="15" rx="7.5" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="372.0" y="192.7" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">dernier appel en échec</text>
  <rect x="236" y="224" width="200" height="42" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="246" y="241" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">ops-webhook</text>
  <text x="246" y="256" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">9904 · 1 appel(s)</text>
  <rect x="379" y="230" width="49" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="403.5" y="240.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Inactive</text>
  <rect x="236" y="272" width="200" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="336.0" y="286.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvelle règle</text>
  <rect x="452" y="94" width="410" height="92" rx="10" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="464" y="114" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUAND</text>
  <text x="501.9" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">une facture</text>
  <rect x="561.24" y="102" width="37" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="567.24" y="114" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">émise</text>
  <text x="603.415" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">passe en</text>
  <rect x="647.935" y="102" width="67" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="653.935" y="114" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">210 Refusée</text>
  <text x="720.3199999999999" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">ou</text>
  <rect x="735.1999999999999" y="102" width="67" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="741.1999999999999" y="114" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">213 Rejetée</text>
  <text x="807.5849999999999" y="114" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">pour</text>
  <rect x="464" y="124" width="62" height="17" rx="5" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.45)" strokeWidth="1"/>
  <text x="470" y="136" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">tout motif</text>
  <text x="527.35" y="136" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">,</text>
  <text x="537.2900000000001" y="136" fill="#4ade80" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PRÉVENIR</text>
  <rect x="592.5300000000001" y="124" width="77" height="17" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="598.5300000000001" y="136" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">tout le monde</text>
  <text x="674.9850000000001" y="136" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">dans le portail</text>
  <text x="754.0850000000002" y="136" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">et</text>
  <rect x="464" y="146" width="128" height="17" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.45)" strokeWidth="1"/>
  <text x="470" y="158" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">comptabilite@societe.fr</text>
  <text x="596.8050000000001" y="158" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">par e-mail (PDF joint)</text>
  <text x="706.4850000000001" y="158" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">,</text>
  <text x="716.4250000000002" y="158" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PUIS</text>
  <rect x="748.5450000000002" y="146" width="72" height="17" rx="5" fill="rgba(168,85,247,0.12)" stroke="rgba(168,85,247,0.45)" strokeWidth="1"/>
  <text x="754.5450000000002" y="158" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">crm · ticket</text>
  <rect x="452.0" y="196" width="98.0" height="38" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="461.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quand</text>
  <text x="461.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">2 statut(s)</text>
  <rect x="556.0" y="196" width="98.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="565.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Qui</text>
  <text x="565.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">portail + e-mail</text>
  <rect x="660.0" y="196" width="98.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="669.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Message</text>
  <text x="669.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">son propre texte</text>
  <rect x="764.0" y="196" width="98.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="773.0" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Puis appeler</text>
  <text x="773.0" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">1 appel(s)</text>
  <text x="456" y="264" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Statuts</text>
  <text x="456" y="277" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">quand une facture atteint l'un d'eux</text>
  <line x1="452" y1="288" x2="862" y2="288" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="256" width="89" height="17" rx="8.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="696.5" y="267.7" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">210 – Refusée ×</text>
  <rect x="747" y="256" width="89" height="17" rx="8.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="791.5" y="267.7" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">213 – Rejetée ×</text>
  <text x="456" y="306" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Motifs</text>
  <text x="456" y="319" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">aucun choisi : tout motif</text>
  <line x1="452" y1="330" x2="862" y2="330" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="296" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="662" y="310.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">tout motif ▾</text>
  <text x="456" y="348" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="456" y="361" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">d'après le modèle du document</text>
  <line x1="452" y1="372" x2="862" y2="372" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="338" width="147" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676.5" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">toute</text>
  <rect x="702" y="339" width="47" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="725.5" y="352.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">émise</text>
  <line x1="750" y1="343" x2="750" y2="355" stroke="#334155" strokeWidth="1"/>
  <text x="774.5" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">reçue</text>
  <text x="456" y="390" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Description</text>
  <line x1="452" y1="414" x2="862" y2="414" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="380" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="662" y="394.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Factures rejetées à la comptabilité</text>
  <text x="456" y="432" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="652" y="422" width="118" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="653" y="423" width="52" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="679.0" y="436.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <line x1="706" y1="427" x2="706" y2="439" stroke="#334155" strokeWidth="1"/>
  <text x="738.0" y="436.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Inactive</text>
  <rect x="874" y="94" width="210" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="884" y="112" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ESSAI</text>
  <text x="884" y="126" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">sur une vraie facture — rien n'est envoyé</text>
  <line x1="874" y1="136" x2="1084" y2="136" stroke="#1f2937" strokeWidth="1"/>
  <text x="884" y="156" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Facture</text>
  <rect x="884" y="164" width="88" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="894" y="178.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">123</text>
  <rect x="976" y="164" width="40" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="986" y="178.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">RI</text>
  <rect x="1020" y="164" width="54" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="1030" y="178.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">00001</text>
  <text x="884" y="206" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Comme si elle passait en</text>
  <rect x="884" y="214" width="190" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="894" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">210 – Refusée ▾</text>
  <rect x="884" y="248" width="132" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="950.0" y="262.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyer pour de vrai…</text>
  <rect x="1024" y="248" width="50" height="22" rx="5" fill="url(#nrl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1049.0" y="262.5" fill="#e2e8f0" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Essayer</text>
  <line x1="874" y1="282" x2="1084" y2="282" stroke="#1f2937" strokeWidth="1"/>
  <rect x="884" y="292" width="75" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="921.5" y="303.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">se déclenche</text>
  <text x="884" y="326" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">À  comptabilite@societe.fr</text>
  <text x="884" y="341" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Objet  Facture 123 RI 00001 — Refusée</text>
  <text x="884" y="356" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Pièce jointe  PDF</text>
  <text x="884" y="378" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Portail : tout le monde</text>
  <text x="884" y="400" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Appel 1 · crm · ticket</text>
  <text x="884" y="413" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">invoice=&#123;doc&#125;  status=210</text>
  <rect x="20" y="94" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="109" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trouver une règle</text>
  <text x="30" y="122" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom, description ou statut</text>
  <line x1="200" y1="111.0" x2="236" y2="106" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque règle et son bilan</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statuts · canaux · déclenchée</text>
  <line x1="200" y1="167.0" x2="236" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="232" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="247" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État</text>
  <text x="30" y="260" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Active · Inactive · appel en échec</text>
  <line x1="200" y1="249.0" x2="396" y2="205" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ Nouvelle règle</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">demande un nom, l'ouvre</text>
  <line x1="200" y1="317.0" x2="276" y2="283" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="20" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'étape Quand</text>
  <text x="30" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">statuts · motifs · factures</text>
  <line x1="200" y1="417.0" x2="456" y2="264" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="32" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="47" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer · Annuler</text>
  <text x="1130" y="60" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Copier et Supprimer par nom</text>
  <line x1="1120" y1="49.0" x2="1080" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La règle en une phrase</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qui manque encadré en rouge</text>
  <line x1="1120" y1="127.0" x2="862" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quatre étapes</text>
  <text x="1130" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résumée en quelques mots</text>
  <line x1="1120" y1="213.0" x2="862" y2="215" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Essai — rien n'est envoyé</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la règle enregistrée, vraie facture</text>
  <line x1="1120" y1="307.0" x2="1070" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qu'elle ferait</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">déclenchement, e-mail, appels</text>
  <line x1="1120" y1="397.0" x2="1084" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nrl-arrow)"/>
</svg>

Les règles sont listées à gauche ; la règle choisie se lit en une phrase, se modifie en quatre étapes et s'essaie dans le panneau **Essai**, à droite. Une installation neuve ne contient aucune règle : rien n'est envoyé tant que la première n'est pas enregistrée.

---

## La liste des règles \{#rules\}

Chaque règle affiche son nom, puis ce qu'elle fait et son bilan : ses statuts, ses canaux (*portail*, *e-mail*, *n appel(s)*) et le nombre de déclenchements (*déclenchée 12×*). À droite, *Active* ou *Inactive*, ou *dernier appel en échec* en rouge quand le dernier appel de la règle a échoué.

- **Trouver une règle, un statut…** filtre la liste sur le nom, la description ou un code de statut.
- Rien n'est sélectionné à l'ouverture : un clic sur une règle l'ouvre ; **+ Nouvelle règle** demande un nom, puis ouvre une règle active, qui prévient tout le monde dans le portail et joint le PDF quand l'e-mail est activé.
- Quitter une règle modifiée et non enregistrée demande une confirmation (*Les modifications de cette règle ne sont pas enregistrées. Les abandonner ?*).

Le nom d'une règle se compose de lettres, chiffres, point, tiret et souligné, 80 caractères au plus.

---

## La règle lue comme une phrase \{#sentence\}

La règle choisie se lit d'abord en **une phrase**, chaque valeur encadrée :

> *QUAND une facture émise passe en 210 Refusée ou 213 Rejetée pour tout motif, PRÉVENIR tout le monde dans le portail et comptabilite@societe.fr par e-mail (PDF joint), PUIS crm · ticket*

Une règle sans statut affiche *aucun statut : elle ne se déclenche jamais*, encadré en rouge ; une règle qui ne prévient personne affiche *personne n'est prévenu* ; une règle désactivée se termine par *désactivée*. Sous la phrase, quatre étapes, chacune résumée en quelques mots — *2 statut(s)*, *portail + e-mail*, *son propre texte* ou *le texte par défaut de NomaUBL*, *1 appel(s)* ou *aucun appel*. Un clic sur une étape ouvre ses champs.

---

## Quand \{#when\}

| Champ | Description |
|---|---|
| **Statuts** | Les statuts qui déclenchent la règle — elle se déclenche quand une facture atteint l'un d'eux. Choisis dans le catalogue des statuts (`210 – Refusée`) ; un code saisi à la main est accepté. |
| **Motifs** | Les codes de motif de rejet ; aucun choisi : tout motif. |
| **Factures** | *toute (émise ou reçue)*, *émise* ou *reçue* — le sens de la facture, donné par le modèle de son document (voir [Factures → Sens](../application/invoices.md#direction-chip)). |
| **Description** | Texte libre, par exemple *Factures rejetées à l'équipe comptable*. |
| **Active** | *Active* ou *Inactive*. Une règle inactive reste dans la liste et n'est pas évaluée à l'envoi. |

Quand plusieurs champs sont renseignés, tous doivent correspondre pour que la règle se déclenche : une règle *207* sur les factures *reçues* prévient ainsi le côté acheteur d'un litige sans interférer avec la règle *207* des factures émises.

Une règle active demande au moins un statut : sans statut, elle n'enverrait rien, et elle n'est pas enregistrée.

---

## Qui \{#who\}

| Champ | Description |
|---|---|
| **Dans le portail** | *Personne*, *Tout le monde*, *Un utilisateur* ou *Un rôle* — la cloche et la boîte de réception des utilisateurs de NomaUBL. *Un utilisateur* et *Un rôle* ouvrent la liste des comptes ou des rôles de NomaUBL. *Tout le monde* écrit une seule notification, visible dans chaque boîte ; chacun la lit ou l'écarte pour lui seul (voir [Notifications](../application/notifications.md)). |
| **Par e-mail** | *Non* / *Oui*. Ensuite une adresse par ligne ; aucune : l'e-mail de l'utilisateur ou du rôle choisi au-dessus. Chaque adresse reçoit son propre e-mail. |
| **Joindre le PDF de la facture** | Proposé quand l'e-mail est actif : *Oui* / *Non* — le PDF lisible, sinon le PDF reçu. Il est produit une seule fois par envoi et réutilisé pour chaque destinataire ; un échec de production est journalisé et n'empêche jamais l'e-mail. |

Une règle peut ne prévenir personne et seulement appeler : ses appels s'exécutent dès qu'elle se déclenche. Une règle qui ne prévient ni n'appelle ne fait rien et n'est pas enregistrée ; un e-mail demande des adresses, ou un utilisateur ou un rôle dont NomaUBL connaît l'e-mail.

---

## Message \{#message\}

| Champ | Si vide | Description |
|---|---|---|
| **Objet** | `Invoice {doc} {dct} {kco} — {statusLabel}` | Objet de l'e-mail et de la notification du portail. |
| **Texte** | `Status: {statusLabel}`, puis le motif et l'action | Texte brut, sur plusieurs lignes. |

Vide, la valeur par défaut de NomaUBL s'applique, et l'étape indique *le texte par défaut de NomaUBL*. Quand l'e-mail est désactivé, une ligne le rappelle : l'objet et le texte sont gardés pour quand il sera actif. Dans le portail, l'objet par défaut se limite au libellé du statut — la boîte affiche déjà la référence de la facture à côté.

Le bouton **`{ }`** à côté de chaque champ présente les noms utilisables, avec leur libellé ; le nom choisi est inséré à l'emplacement du curseur. Ce sont les champs propres à la notification — `{doc}`, `{dct}`, `{kco}`, `{statusCode}`, `{statusLabel}`, `{statusMessage}`, `{reasonCode}`, `{reasonLabel}`, `{actionCode}`, `{actionLabel}`, `{ruleName}`, `{message}` — et toutes les colonnes de la liste des [Factures](../application/invoices.md) — `{customerName}`, `{contractRef}`, `{totalHT}`, `{currency}`, `{logBusinessUnit}`, `{logPaUuid}`… — lues avec la facture. Les montants ont deux décimales, les dates juliennes de JD Edwards sont écrites au format ISO, les colonnes texte sont débarrassées de leurs espaces. Quand une colonne porte le nom d'un champ de la notification, c'est ce dernier qui l'emporte : `{doc}` et `{status}` gardent leur sens habituel. Les réponses des appels précédents se nomment `{call.N.champ}` (voir plus bas).

---

## Puis appeler \{#onglet-actions\}

Les appels s'exécutent **dans l'ordre** ; chacun est listé avec son numéro, sa description (ou *connecteur · point d'accès*) et une étiquette **API** ou **SQL** ; **Monter**, **Descendre** et **Retirer l'appel** figurent sur sa ligne, et un clic le déplie. **+ appel** en ajoute un.

| Champ | Description |
|---|---|
| **Description** | Un libellé court, par exemple *Mettre à jour le statut client du CRM* — le titre de l'appel dans la liste. |
| **Connecteur** | Un des [connecteurs API](../configuration/api-connectors.md) ou [connecteurs SQL](../configuration/sql-connectors.md) de NomaUBL, présenté sous la forme *nom · API* ou *nom · SQL* avec sa description. |
| **Point d'accès** / **Requête** | Le point d'accès d'un connecteur API, ou la requête d'un connecteur SQL. |
| **Paramètres** | Les paramètres de la cible, remplis de leurs valeurs par défaut au moment du choix ; **+ paramètre** en ajoute un autre. Une valeur peut citer les champs de la notification et `{call.N.champ}` — `{ }` insère un nom à l'emplacement du curseur. |
| **En cas d'échec** | *Arrêter les appels suivants* ou *Continuer avec l'appel suivant* (par défaut). Un arrêt est inscrit dans la trace de la notification, avec le nombre d'appels sautés. |

Chaque appel demande un connecteur et son point d'accès ou sa requête avant l'enregistrement de la règle.

### Chaînage des réponses

Les sorties de chaque appel sont versées dans le contexte de dispatch sous des clés `call.N.*`, où `N` est l'index 1-basé de l'appel dans la règle. Les appels suivants y accèdent via `{call.N.fieldName}` dans leurs valeurs de paramètres.

| Champ | Source — appel API | Source — appel SQL |
|---|---|---|
| `call.N.success` | `true` quand le statut HTTP est inférieur à 400. | `true` quand l'instruction s'est exécutée sans erreur. |
| `call.N.statusCode` | Code de statut HTTP renvoyé par l'endpoint. | — |
| `call.N.statementType` | — | `SELECT` / `INSERT` / `UPDATE` / `DELETE` / `MERGE`. |
| `call.N.rowCount` | — | Pour `SELECT` — nombre de lignes renvoyées. |
| `call.N.updateCount` | — | Pour les non-`SELECT` — nombre de lignes affectées. |
| `call.N.error` | Message d'erreur quand `success` vaut `false`. | Idem. |
| `call.N.<nom>` | Tout mapping `endpoint.N.response.<nom>` que le connecteur définit. | Chaque colonne de la **première ligne** du résultat, par son nom. |

Exemple : une règle qui commence par lire l'e-mail du client via une requête SQL puis envoie un webhook HTTP de suivi peut définir le paramètre `to` du webhook à `{call.1.EMAIL}` (la colonne `EMAIL` de la première ligne de l'appel #1).

### Les appels d'action partent avant l'e-mail

Les appels d'action sont exécutés **avant** le canal e-mail : un `transport.close()` SMTP bloqué ne peut donc pas les empêcher. L'écriture portail passe en premier ; les e-mails partent une fois la chaîne d'actions terminée.

---

## Enregistrer, copier, supprimer \{#save\}

L'en-tête de la page porte les boutons de la règle :

| Bouton | Effet |
|---|---|
| **Enregistrer** | Enregistre la règle — rien n'est enregistré tant qu'un contrôle échoue, et la page en donne la raison (*Non enregistré : …*). Le prochain changement de statut l'utilise. |
| **Annuler** | Abandonne les modifications (une nouvelle règle est fermée). *modifié, non enregistré* s'affiche à côté tant que la règle diffère de ce qui est enregistré. |
| **Copier** | Demande un nouveau nom (`<règle>-copy` proposé) et ouvre la copie, à enregistrer — pratique pour dériver une règle des factures reçues d'une règle des factures émises. |
| **Supprimer** | *Supprimer la règle … ? Elle ne se déclenche plus.* |

Seuls les champs modifiés sont écrits : les autres réglages de la règle restent tels quels.

---

## Essayer une règle \{#try\}

À côté de la règle, **Essai** joue la règle **enregistrée** sur une vraie facture — *rien n'est envoyé*. Une règle modifiée ou nouvelle doit d'abord être enregistrée (*Enregistrez d'abord la règle : l'essai joue la règle enregistrée.*).

1. **Facture** : le numéro du document, son type (`RI`) et sa société (`00001`).
2. **Comme si elle passait en** : un des statuts de la règle, ou *— le premier statut de la règle —*.
3. **Essayer**.

La réponse indique si la règle **se déclenche** ou **ne se déclenche pas**, et pourquoi (*facture introuvable* quand la facture est inconnue) ; puis l'e-mail tel qu'il partirait — **À**, **Objet**, **Pièce jointe** PDF et le texte —, les utilisateurs du portail qu'elle atteindrait (*Portail : …*) et chaque appel (*Appel 1 · connecteur · point d'accès*) avec les valeurs qu'il enverrait, ou son erreur.

**Envoyer pour de vrai…** déclenche la règle sur cette facture après confirmation (*Déclencher cette règle pour de vrai sur cette facture ? Les e-mails partent et les appels sont faits.*) : la notification du portail est écrite, les e-mails partent et les appels sont effectués ; la réponse porte l'étiquette *envoyé pour de vrai*.

---

## Déroulement d'une notification

Quand une transition de statut est appliquée (toute écriture en base qui touche `F564231.UHK74RSCD`), le dispatcher parcourt le catalogue en trois temps.

```text
StatusTransition.apply()
   ↓
NotificationDispatcher.fire(doc, dct, kco, status, reason, action, message)
   ↓ — pour chaque règle où enabled = Y
   ↓     correspondance trigger.status (CSV) ∋ status
   ↓     ET  correspondance trigger.reason (CSV) ∋ reason   (ou trigger.reason = '')
   ↓ → résolution du destinataire (cible portail + liste e-mails)
   ↓ → rendu du PDF de la facture une seule fois si attachPdf = Y
   ↓ → exécution de la chaîne d'actions (avant l'e-mail, pour qu'un SMTP bloqué ne la stoppe pas)
   ↓     pour chaque appel N dans l'ordre de déclaration :
   ↓        api-action  → appel HTTP vers connecteur.endpoint avec paramètres résolus
   ↓        sql-action  → appel JDBC vers connecteur.requête avec :params liés
   ↓        sorties versées dans le contexte sous call.N.*
   ↓        si l'appel a échoué ET stopOnFailure → STOP · saute le reste
   ↓        sinon continue (continue-on-error par défaut)
   ↓     ajout du pied d'audit par appel à NTK74MSG2
   ↓ → portal → INSERT dans F564253 (avec pied d'audit)
   ↓ → email  → un message SMTP par destinataire (transport.close borné à 5 s)
   ↓ toutes les exceptions sont capturées — un échec n'annule jamais la mise à jour
```

Le dispatcher utilise un singleton avec un pool asynchrone de 2 threads ; le code appelant retourne immédiatement. Un hook d'arrêt JVM vide le pool avec un délai de 2 secondes avant l'arrêt du processus, pour que les flux CLI qui se terminent juste après une mise à jour de statut envoient quand même leurs notifications.

Chaque dispatch émet des lignes `INFO` structurées sur stdout : `dispatch rule=X status=Y channels=… actions=N`, puis `dispatching N action call(s)`, puis `call #N → connecteur/endpoint`, puis `api-action … HTTP 200` / `sql-action … ok (N row(s))`. Les lignes `WARN` marquent les arrêts sur échec et les fermetures SMTP lentes ; les lignes `ERROR` portent le motif d'échec. Les mêmes lignes d'audit alimentent les pastilles colorées dans la boîte [Notifications](../application/notifications.md).

---

## API REST

Les règles sont des paramètres de NomaUBL de type `notification-rule`, lus et écrits par les points d'accès de configuration ; trois routes sont propres aux règles. Voir la [référence de l'API](/nomaubl/api-reference/).

| Méthode + chemin | Rôle |
|---|---|
| `GET /api/config/templates` | Liste les paramètres ; les règles sont ceux de type `notification-rule`. |
| `GET` / `POST` / `PUT` / `PATCH` / `DELETE` `/api/config/template` | Lit, crée, remplace, modifie certaines propriétés d'une règle, ou la supprime. |
| `POST /api/config/template/copy` | Copie une règle. |
| `GET /api/notification-rules` | Chaque règle avec son état : dernier déclenchement, nombre de déclenchements, dernière erreur. |
| `GET /api/notification-rules/placeholders` | Les noms utilisables dans un objet, un texte ou un paramètre d'appel, avec leur libellé. |
| `POST /api/notification-rules/{name}/test` | Joue une règle sur une facture — avec `dryRun`, rien n'est envoyé ; sans, elle se déclenche pour de vrai. Demande l'accès à la page Règles de notification ou aux paramètres. |

---

## Accès

**IT → Règles de notification** est réservé au rôle *Administrateur de la facturation électronique*. Chaque appel est fait au nom de l'utilisateur connecté : NomaUBL applique en plus ses propres droits, et essayer une règle ou l'envoyer pour de vrai demande l'accès à la page Règles de notification de NomaUBL ou aux paramètres. La lecture des notifications est attribuée aux rôles lecteur, opérateur et administrateur — voir [Notifications](../application/notifications.md).

---

## Conseils & bonnes pratiques

- **Commencer étroit, élargir ensuite.** Un déclencheur `9904` avec un seul motif est plus simple à vérifier qu'une règle fourre-tout, et le bruit reste limité tant que les destinataires et le texte ne sont pas réglés.
- **Essayer une règle avant de l'activer.** L'essai joue la règle enregistrée : enregistrer, essayer sur une vraie facture, puis passer *Active*. Il fait apparaître un appel mal configuré que l'envoi réel ignorerait sans bruit.
- **Une règle par *finalité*, pas par code de statut.** Regrouper plusieurs statuts derrière une seule règle quand le texte est identique (`9904, 9907`) ; ne séparer que si les destinataires ou le texte diffèrent.
- **Les PDF sont coûteux.** Le PDF est produit à chaque envoi — acceptable pour une règle à faible volume, coûteux pour une alerte sur tout le parc. Le laisser de côté sur les règles déclenchées en `9900` (créée) ou `9901` (validée).
- **Préférer un rôle à un utilisateur.** Un rôle survit aux changements d'effectif ; un utilisateur demande une modification à chaque départ.
- **Désactiver plutôt que supprimer.** En cours de mise au point, passer la règle *Inactive* : elle reste dans la liste, n'est plus évaluée, et l'*Essai* reste disponible.
- **Surveiller *dernier appel en échec*.** La liste signale une règle dont le dernier appel a échoué ; la pastille *Une action en échec* de la boîte de réception montre les notifications concernées.
