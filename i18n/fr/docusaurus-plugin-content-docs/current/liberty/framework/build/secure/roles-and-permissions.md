---
title: Rôles et permissions
description: "Les rôles de Liberty Next dans Accès → Rôles : les rôles regroupés par application, chacun sur quatre onglets — Menus (Masqué / Lecture / Lecture et modification par dossier ou entrée, une page cochée fonctionnant avec ses fonctions), Autres accès, Périmètre de données, Personnes —, Dupliquer et Supprimer, les rôles prédéfinis qui suivent la livraison, et le périmètre de données qui limite les lignes visibles par un rôle — par société, par tout élément du dictionnaire, à partir d'un attribut de l'utilisateur."
keywords: [Liberty Next, rôles, permissions, Accès, arborescence des menus, lecture, lecture et modification, masqué, autres accès, rôles prédéfinis, suivre la livraison, dupliquer un rôle, supprimer un rôle, liberty:develop, lecteur, liberty_reader, périmètre de données, sécurité par ligne, dd_prefix, attributs utilisateur, "#USER", auth.toml]
---

# Rôles et permissions

Un rôle répond à deux questions : **ce que** ses titulaires peuvent ouvrir (menus, pages, requêtes, tableaux de bord, assistant) et **quelles lignes** ils voient. Les utilisateurs reçoivent des rôles ; un utilisateur qui a plusieurs rôles en cumule les droits. Un rôle se résume le plus souvent à quelques choix sur le menu d'une application — un dossier en lecture, un autre en lecture et modification — ; les applications fournissent en outre des rôles prêts à l'emploi.

Accès : **Liberty Next → Administrer → Accès → Rôles**. Les rôles sont listés à gauche, regroupés par l'application qui les livre ; le rôle choisi s'ouvre à côté, sur quatre onglets : **Menus**, **Autres accès**, **Périmètre de données** et **Personnes**. Ce qu'une personne peut réellement utiliser se lit dans la troisième vue de la page, [Vérifier un utilisateur](./check-a-user.md).

:::info[Rôles JD Edwards]
Cette page traite des rôles de Liberty Next lui-même. Les rôles de JD Edwards EnterpriseOne et leur sécurité se gèrent dans NomaJDE.
:::

---

## Vue d'ensemble

<svg viewBox="0 0 1320 676" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accr-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accr-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accr-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="640" rx="14" fill="url(#accr-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Accès</text>
  <rect x="941" y="32" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1010.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⟳ Recharger la config</text>
  <rect x="850" y="32" width="83" height="22" rx="5" fill="url(#accr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="891.5" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="781" y="32" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="811.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="240.0" y="66" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250.0" y="75" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="83" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Utilisateurs</text>
  <text x="278.0" y="96" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les comptes, leurs rôles et attributs</text>
  <rect x="523.3333333333333" y="66" width="273.3333333333333" height="38" rx="8" fill="rgba(168,85,247,0.10)" stroke="#a855f7" strokeWidth="1.2"/>
  <rect x="533.3333333333333" y="75" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#a855f7" strokeWidth="1"/>
  <text x="561.3333333333333" y="83" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rôles</text>
  <text x="561.3333333333333" y="96" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce que chaque rôle peut ouvrir et les données qu'il voit</text>
  <rect x="806.6666666666666" y="66" width="273.3333333333333" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="816.6666666666666" y="75" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="844.6666666666666" y="83" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier un utilisateur</text>
  <text x="844.6666666666666" y="96" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce qu'une personne peut utiliser, entrée par entrée</text>
  <rect x="240" y="116" width="140" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="130.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">⌕ Chercher un rôle…</text>
  <rect x="388" y="116" width="82" height="22" rx="5" fill="url(#accr-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="429.0" y="130.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un rôle</text>
  <rect x="240" y="146" width="230" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="160.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ajouter un rôle prédéfini…  ▾</text>
  <rect x="240" y="176" width="230" height="340" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="196" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIBERTY NEXT</text>
  <text x="460" y="196" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="248" y="204" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="219" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Développeur Liberty</text>
  <text x="256" y="233" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Construit les applications dans …</text>
  <text x="456" y="227" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 personne</text>
  <text x="250" y="260" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">NOMASX1</text>
  <text x="460" y="260" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">2</text>
  <rect x="248" y="268" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="283" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Auditeur</text>
  <text x="256" y="297" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Lit les revues et les licences</text>
  <text x="456" y="291" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">3 personnes</text>
  <rect x="248" y="312" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="327" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Responsable sécurité</text>
  <text x="256" y="341" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Revoit la sécurité</text>
  <text x="456" y="335" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 personne</text>
  <text x="250" y="368" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">VOS PROPRES RÔLES</text>
  <text x="460" y="368" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="376" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="391" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">admin</text>
  <text x="256" y="405" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Accès complet · Accès complet (j…</text>
  <text x="456" y="399" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">2 personnes</text>
  <rect x="248" y="420" width="214" height="38" rx="7" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="256" y="435" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">sales_manager</text>
  <text x="256" y="449" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Commandes et clients : lecture e…</text>
  <text x="456" y="443" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">4 personnes</text>
  <rect x="248" y="464" width="214" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="479" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">reader</text>
  <text x="256" y="493" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Utilisateurs en lecture seule</text>
  <text x="456" y="487" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">—</text>
  <rect x="484" y="116" width="596" height="530" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="140" fill="#4a9eff" fontSize="12" fontFamily="system-ui, sans-serif">◈</text>
  <text x="516" y="140" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">sales_manager</text>
  <rect x="997" y="126" width="67" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1030.5" y="140.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="912" y="126" width="77" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="950.5" y="140.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Dupliquer</text>
  <text x="500" y="166" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="500" y="172" width="564" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="510" y="186.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Commandes et clients : lecture et modification</text>
  <line x1="484" y1="206" x2="1080" y2="206" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="224" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Menus</text>
  <line x1="500" y1="232" x2="525.2" y2="232" stroke="#4a9eff" strokeWidth="2"/>
  <text x="541.2" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Autres accès · 2</text>
  <text x="637.84" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Périmètre de données · 1</text>
  <text x="774.8000000000001" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Personnes · 4</text>
  <text x="1064" y="224" fill="#94a3b8" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">Cochez une entrée : elle fonctionne. plus</text>
  <line x1="484" y1="233" x2="1080" y2="233" stroke="#1f2937" strokeWidth="1"/>
  <text x="500" y="258" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Base</text>
  <rect x="548" y="246" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="549" y="247" width="73" height="18" rx="4" fill="rgba(255,69,58,0.18)" stroke="#f87171" strokeWidth="1"/>
  <text x="585.5" y="259.0" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⊘ Aucun accès</text>
  <line x1="623" y1="250" x2="623" y2="262" stroke="#334155" strokeWidth="1"/>
  <text x="665.5" y="259.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ Accès complet</text>
  <text x="718" y="259" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">rien, plus ce que vous autorisez ci-dessous</text>
  <rect x="500" y="276" width="564" height="302" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="500" y="276" width="564" height="28" rx="7" fill="#1e293b" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="294" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="522" y="294" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">crm</text>
  <text x="546" y="294" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">· toute l'application · 5 visibles sur 7</text>
  <rect x="808" y="281" width="248" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="836.0" y="293.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Par entrée</text>
  <line x1="864" y1="285" x2="864" y2="295" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="293.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <rect x="904" y="282" width="41" height="16" rx="4" fill="rgba(50,215,75,0.18)" stroke="#4ade80" strokeWidth="1"/>
  <text x="924.5" y="293.0" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="285" x2="946" y2="295" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="293.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="306" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="336" x2="1064" y2="336" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="325" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="524" y="325" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ventes</text>
  <text x="798" y="325" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">3 visibles sur 3</text>
  <rect x="808" y="312" width="248" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="836.0" y="324.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Par entrée</text>
  <line x1="864" y1="316" x2="864" y2="326" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="324.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="316" x2="903" y2="326" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="324.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <rect x="947" y="313" width="108" height="16" rx="4" fill="rgba(74,158,255,0.20)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1001.0" y="324.0" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="336" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="366" x2="1064" y2="366" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="355" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Clients</text>
  <rect x="715" y="343" width="62" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="746.0" y="354.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne</text>
  <rect x="779" y="342" width="277" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="780" y="343" width="83" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="821.5" y="354.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <line x1="864" y1="346" x2="864" y2="356" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="354.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="346" x2="903" y2="356" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="354.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="346" x2="946" y2="356" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="354.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="366" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="396" x2="1064" y2="396" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="385" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Commandes</text>
  <rect x="715" y="373" width="62" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="746.0" y="384.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne</text>
  <rect x="779" y="372" width="277" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="780" y="373" width="83" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="821.5" y="384.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <line x1="864" y1="376" x2="864" y2="386" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="384.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="376" x2="903" y2="386" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="384.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="376" x2="946" y2="386" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="384.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="396" width="562" height="30" fill="rgba(74,158,255,0.07)"/>
  <line x1="500" y1="426" x2="1064" y2="426" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="415" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Synthèse des ventes</text>
  <rect x="715" y="403" width="62" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="746.0" y="414.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne</text>
  <rect x="779" y="402" width="277" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="780" y="403" width="83" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="821.5" y="414.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <line x1="864" y1="406" x2="864" y2="416" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="414.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="406" x2="903" y2="416" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="414.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="406" x2="946" y2="416" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="414.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="426" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="456" x2="1064" y2="456" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="445" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="524" y="445" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Paramétrage</text>
  <text x="798" y="445" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">1 visible sur 2</text>
  <rect x="808" y="432" width="248" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="809" y="433" width="54" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="836.0" y="444.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Par entrée</text>
  <line x1="864" y1="436" x2="864" y2="446" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="444.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="436" x2="903" y2="446" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="444.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="436" x2="946" y2="446" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="444.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="456" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="486" x2="1064" y2="486" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="475" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Commerciaux</text>
  <rect x="715" y="463" width="62" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="746.0" y="474.2" fill="#4ade80" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">✓ fonctionne</text>
  <rect x="779" y="462" width="277" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="780" y="463" width="83" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="821.5" y="474.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <line x1="864" y1="466" x2="864" y2="476" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="474.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="466" x2="903" y2="476" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="474.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="466" x2="946" y2="476" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="474.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="486" width="562" height="30" fill="rgba(255,69,58,0.08)"/>
  <line x1="500" y1="516" x2="1064" y2="516" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="505" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Listes de prix</text>
  <rect x="779" y="492" width="277" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="821.5" y="504.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <rect x="865" y="493" width="37" height="16" rx="4" fill="rgba(255,69,58,0.18)" stroke="#f87171" strokeWidth="1"/>
  <text x="883.5" y="504.0" fill="#f87171" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="496" x2="903" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="504.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="496" x2="946" y2="506" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="504.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="516" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="546" x2="1064" y2="546" stroke="#1f2937" strokeWidth="1"/>
  <text x="510" y="535" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="524" y="535" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tâches</text>
  <text x="798" y="535" fill="#94a3b8" fontSize="7.5" textAnchor="end" fontFamily="system-ui, sans-serif">0 visible sur 2</text>
  <rect x="808" y="522" width="248" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="809" y="523" width="54" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="836.0" y="534.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Par entrée</text>
  <line x1="864" y1="526" x2="864" y2="536" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="534.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="526" x2="903" y2="536" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="534.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="526" x2="946" y2="536" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="534.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <rect x="501" y="546" width="562" height="30" fill="rgba(50,215,75,0.06)"/>
  <line x1="500" y1="576" x2="1064" y2="576" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="565" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Clôture mensuelle</text>
  <rect x="779" y="552" width="277" height="18" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="780" y="553" width="83" height="16" rx="4" fill="rgba(255,255,255,0.08)" stroke="#64748b" strokeWidth="1"/>
  <text x="821.5" y="564.0" fill="#e2e8f0" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <line x1="864" y1="556" x2="864" y2="566" stroke="#334155" strokeWidth="1"/>
  <text x="883.5" y="564.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Masqué</text>
  <line x1="903" y1="556" x2="903" y2="566" stroke="#334155" strokeWidth="1"/>
  <text x="924.5" y="564.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="946" y1="556" x2="946" y2="566" stroke="#334155" strokeWidth="1"/>
  <text x="1001.0" y="564.0" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture et modification</text>
  <text x="500" y="602" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Voir les 7 permission(s) qu'il écrit</text>
  <line x1="500" y1="604" x2="671.36" y2="604" stroke="#64748b" strokeWidth="0.8"/>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rôles prédéfinis</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pas encore ajoutés, par application</text>
  <line x1="200" y1="127.0" x2="240" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupés par application</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Liberty Next en tête, les vôtres en fin</text>
  <line x1="200" y1="217.0" x2="250" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Combien le détiennent</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">en détail : l'onglet Personnes</text>
  <line x1="200" y1="397.0" x2="456" y2="443" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fonctionne</text>
  <text x="1130" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'elle donne, au survol</text>
  <line x1="1120" y1="487.0" x2="745" y2="479" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="530" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="545" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Masqué</text>
  <text x="30" y="558" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">retirée d'un dossier autorisé</text>
  <line x1="200" y1="547.0" x2="560" y2="501" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="20" y="600" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="615" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lancer une tâche</text>
  <text x="30" y="628" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">demande Lecture et modification</text>
  <line x1="200" y1="617.0" x2="580" y2="561" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer · Annuler</text>
  <text x="1130" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'en-tête de la page</text>
  <line x1="1120" y1="77.0" x2="811" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dupliquer · Supprimer</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">suppression refusée si détenu</text>
  <line x1="1120" y1="147.0" x2="1064" y2="137" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quatre onglets</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">menus, autres, périmètre, personnes</text>
  <line x1="1120" y1="217.0" x2="677.84" y2="214" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Toute l'application</text>
  <text x="1130" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que suit chaque dossier</text>
  <line x1="1120" y1="307.0" x2="1050" y2="290" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un dossier en modification</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses entrées le suivent</text>
  <line x1="1120" y1="397.0" x2="1050" y2="321" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
  <rect x="1120" y="560" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="575" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comme son dossier</text>
  <text x="1130" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rien en propre</text>
  <line x1="1120" y1="577.0" x2="839" y2="567" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accr-arrow)"/>
</svg>

---

## La liste des rôles \{#list\}

| Élément | Usage |
|---|---|
| **Chercher un rôle…** | Garde les rôles dont le nom, le libellé, la description ou l'application contiennent tous les mots saisis. |
| **Ajouter un rôle** | Ouvre un rôle vide : son **Nom du rôle** est demandé une fois et ne change plus ensuite. |
| **Ajouter un rôle prédéfini…** | Les rôles livrés par les applications installées et pas encore ajoutés, par application — voir [Rôles prédéfinis](#predefined). Absent une fois tous ajoutés. |
| Les groupes | D'abord les rôles propres à Liberty Next, puis ceux de chaque application (`nomasx1`, `nomafile · Files`…), enfin **Vos propres rôles**, chacun avec son nombre de rôles. |
| Un rôle | Son libellé — celui d'un rôle prédéfini, dans la langue du lecteur —, sa description, précédée d'*Accès complet* pour un rôle qui autorise tout, et le nombre de personnes qui le détiennent (*2 personnes*, ou *—*). |

Ouvrir un autre rôle, en ajouter un ou passer à une autre vue avec des modifications non enregistrées demande d'abord confirmation : *Ce rôle contient des modifications non enregistrées. Le quitter et les perdre ?*

---

## Un rôle \{#role\}

Le panneau affiche le libellé du rôle (et son nom à côté pour un rôle prédéfini), la mention *De la livraison · suit chaque mise à jour* sur un rôle prédéfini qui suit la livraison, puis la **Description**, seul champ modifiable une fois le rôle créé. **Enregistrer** et **Annuler** se trouvent dans l'en-tête de la page, comme dans tous les éditeurs ; *modifications non enregistrées* s'affiche à côté tant que le rôle en contient.

| Bouton | Effet |
|---|---|
| **Dupliquer** | Un nouveau rôle avec les mêmes droits et le même périmètre de données, intitulé *Copie de …*, le nom du rôle restant à saisir. Inactif tant que le rôle a des modifications non enregistrées. |
| **Supprimer** | Retire le rôle après confirmation (*Le rôle … est supprimé.*). Refusé tant qu'une personne le détient, avec son nom : *Détenu par … : donnez-leur d'abord un autre rôle.* |

| Onglet | Contenu |
|---|---|
| **Menus** | La base et les menus des applications — [ci-dessous](#access). |
| **Autres accès** · n | Ce que les menus ne disent pas — [ci-dessous](#other). |
| **Périmètre de données** · n | Les règles qui limitent les lignes — [Périmètre de données](#data-scope). |
| **Personnes** · n | Qui détient le rôle. On le donne ou le retire dans **Utilisateurs**. |

---

## L'onglet Menus \{#access\}

### Base

| Choix | Signification |
|---|---|
| **Aucun accès** | Rien, plus ce qu'autorisent les menus et les autres accès. |
| **Accès complet** | Tout : *Avec l'accès complet tout est déjà autorisé : ici, seul « Masqué » change quelque chose.* Le rôle porte *Accès complet* dans la liste. |

### L'arborescence des menus

Un bloc par application — `crm · toute l'application · 5 visibles sur 7` —, avec les mêmes dossiers et entrées que son menu latéral. Applications et dossiers s'affichent repliés ; l'application à laquelle est destiné un rôle prédéfini vient en tête. Chaque ligne porte son choix en toutes lettres :

| Choix | Sur une entrée | Sur un dossier, ou toute l'application |
|---|---|---|
| **Comme son dossier** / **Par entrée** | **Comme son dossier** : rien en propre, l'entrée reprend le choix de son dossier (l'info-bulle le précise). | **Par entrée** : rien en propre, chaque entrée du dossier décide. |
| **Masqué** | L'entrée est retirée, même à un rôle en accès complet. | Le dossier et tout ce qu'il contient. |
| **Lecture** | L'écran s'ouvre avec tout ce qu'il lit : sa requête de lecture, les listes de ses menus déroulants, les onglets de sa fiche, les requêtes de ses tableaux de bord. Une page et les actions de l'écran reçoivent les fonctions que leur application déclare en lecture seule — un téléchargement, un aperçu, un contrôle. | Toutes les entrées du dossier sans choix propre. |
| **Lecture et modification** | La lecture, plus tout ce qui écrit ou agit : la mise à jour, la création et la suppression de l'écran, les requêtes et points d'accès d'écriture que lancent ses actions, les autres fonctions qu'elles appellent, toutes les fonctions d'une page — et **le lancement des tâches**. | Toutes les entrées du dossier sans choix propre. |

**fonctionne.** Une entrée que verront les titulaires du rôle porte l'étiquette verte *fonctionne* ; son survol détaille ce que donne le choix — *La lecture donne :* …, *La modification ajoute :* …. Un dossier indique combien de ses entrées sont visibles (`3 visibles sur 3`).

La ligne de l'onglet, *Cochez une entrée : elle fonctionne.*, déplie le reste de l'aide avec **plus**. Sous l'arborescence, **Voir les N permission(s) qu'il écrit** liste ce avec quoi le rôle est enregistré.

Le rôle n'enregistre rien d'autre : le nœud en lecture, ou en lecture et modification. Un rôle tient donc en quelques lignes quelle que soit la taille de l'application, et **il suit ses dossiers** : un écran ajouté par une mise à niveau dans un dossier autorisé est couvert sans toucher au rôle.

Combinaison des choix :

- **Le choix le plus proche l'emporte.** Une entrée en **Lecture** dans un dossier en **Lecture et modification** reste en lecture seule ; une entrée **Masqué** est retirée d'un dossier autorisé.
- **Un refus nominatif prime sur tout le reste** : une règle *Refuser* sur une requête, dans **Autres accès**, bloque cette requête quoi que donnent les menus.
- **Un clic sur une ligne qui ouvre un autre écran donne cet écran en lecture seule** : le modifier demande sa propre entrée en **Lecture et modification**.
- **Lancer une tâche demande Lecture et modification** : la lecture ne déclenche jamais rien. Une entrée de tâche n'apparaît qu'à qui peut la lancer.

Rôles types :

- *Tout sauf le dossier Sécurité* : **Accès complet**, puis **Masqué** sur le dossier Sécurité.
- *Seulement le dossier Rapports* : **Aucun accès**, puis **Lecture** sur le dossier Rapports.
- *Commandes et clients en modification, le reste en lecture* : **Lecture** sur toute l'application, **Lecture et modification** sur le dossier Ventes.

Un rôle écrit avec une permission par entrée et par requête — à la main ou avec la CLI — se lit avec les mêmes choix ; enregistré depuis l'éditeur, il prend la forme courte.

### Une page livrée par une application \{#pages\}

Cocher une page suffit à la faire fonctionner. Une page lit et agit par les fonctions de son application, et son entrée de menu les donne, relevées dans la page elle-même : en **Lecture**, les fonctions que l'application déclare en lecture seule ; en **Lecture et modification**, toutes. Une fonction que l'application ne déclare pas en lecture seule demande **Lecture et modification** : une page en **Lecture** n'agit jamais. Les actions d'un écran suivent la même règle : une fonction appelée par l'une d'elles qui ne fait que lire — télécharger un fichier, afficher l'aperçu d'un document, lancer un contrôle — est accordée par la **Lecture**, si bien qu'un lecteur peut télécharger, prévisualiser ou ouvrir ce que l'écran propose ; ses autres fonctions demandent **Lecture et modification**. Une page du framework demande sa propre permission, que l'entrée donne de la même façon — l'Explorateur sur un modèle `explorer:<app>:<model>`, les pages des tâches `nomaflow:view`, celles des tests `tests:view`.

---

## Autres accès \{#other\}

*Ce que les menus ne disent pas : un connecteur entier, une requête, un point d'accès, l'assistant, les traitements, la construction des applications.* Choisir **Autoriser** ou **Refuser**, le type, l'élément, puis **Ajouter** : chaque règle s'affiche en pastille verte (autorisation) ou rouge (refus), retirée par sa croix.

| Type | Accorde |
|---|---|
| Connecteur (toutes les requêtes) | Toutes les requêtes d'un connecteur. |
| Requête | Une requête — pour un écran ouvert depuis un bouton ou un lien plutôt que depuis le menu. |
| Point d'accès API | Un point d'accès d'un connecteur API. En tête de sa liste, **Appeler les routes /api depuis un autre système — créer un jeton d'API** (`token:api`) : voir [Un jeton pour un autre système](./sign-in.md#api-token). |
| Tableau de bord | Un tableau de bord. |
| Explorateur de données | Un modèle de l'explorateur, ou tous les modèles d'une application — voir [Explorateur de données](../../explorer/overview.md#access). |
| Tâche | Une tâche Nomaflow, ou **Toutes les tâches (lancer)** (`job:*`), pour une tâche qu'aucune entrée de menu en **Lecture et modification** ne couvre : son entrée de menu et sa page — fichiers, paramètres, lancement, annulation, journaux de toutes les exécutions. Voir [Lancer une tâche depuis le menu d'une application](../../../nomaflow/jobs/run-from-menu.md#access). |
| nomaflow | **Suivre les tâches** (`nomaflow:view`) — les pages Tâches, Planning et Exécutions, les exécutions et leurs journaux ; **Créer et modifier les tâches** (`nomaflow:edit`) — créer, modifier, suspendre et reprendre des tâches ; exécute SQL et Python sans restriction de lignes. Voir [Administration de Nomaflow](../../../nomaflow/administration.md#permissions). |
| Tests | **Voir les suites de tests et leurs résultats** (`tests:view`), **Jouer les tests (et les voir)** (`tests:run`), **Écrire les tests : suites, cas, étapes (et les jouer)** (`tests:edit`) — chacune inclut la précédente. Voir [Tests](../tests.md#access). |
| Assistant IA | **Assistant IA** (`ai:chat`) : l'assistant, et les boutons *Demander à l'assistant* — sur les lignes d'un écran, une carte de tableau de bord, une exécution de tâche en échec. **Outils IA depuis un client externe (MCP) — créer un jeton d'accès personnel** (`mcp:use`) : voir [Connecter Claude (MCP)](../../mcp.md). **Assistant IA — ajouter, modifier ou supprimer un enregistrement par son écran, lancer une de ses actions, lancer une tâche (avec les permissions de l'écran ou de la tâche)** (`ai:write`) : voir [Écrire par un écran](../../ai-assistant.md#write). Ce que l'assistant atteint ensuite dépend des autres règles du rôle — voir [Assistant IA](../../ai-assistant.md#access). |
| Liberty Next | **Construire les applications dans Liberty Next (connecteurs, écrans, menus, actions, Studio, paquets) — pas Administrer** (`liberty:develop`) : voir [Développeurs](./developers.md). |
| Motif (expert) | Une permission écrite à la main, comme `sql:sales:report_*`. |

---

## Rôles prédéfinis \{#predefined\}

Les applications livrent des rôles prêts à l'emploi — NomaSX1 un *Auditeur*, un *Responsable sécurité*, un *Gestionnaire des licences*, un *Administrateur* ; NomaJDE un *Gestionnaire des données de base*, un *Administrateur de la sécurité*, un *Développeur*, un *Exploitant de la plateforme*, un *Responsable de bascule*, un *Lecteur*, un *Administrateur* ; NomaUBL, NomaHub et Fichiers les leurs —, un lecteur de toutes les applications, *Lecteur – toutes applications*, et Liberty Next un rôle à lui, le *Développeur Liberty* (voir [Développeurs](./developers.md#role)). **Ajouter un rôle prédéfini…** présente ceux qui ne sont pas encore ajoutés, par application ; en choisir un l'ouvre comme un nouveau rôle, nom, description et droits renseignés, prêt à **Enregistrer**. La liste suit les applications installées et couvertes par la licence : une installation ou une mise à niveau apporte leurs nouveaux rôles prédéfinis.

Un rôle prédéfini désigne des dossiers du menu en **Lecture** ou en **Lecture et modification** — qui donnent ce dont leurs écrans et leurs pages ont besoin —, plus les quelques droits qu'aucune entrée ne donne, comme la cloche des notifications ou les fichiers d'un rapport. Il ne retire jamais rien : une même personne peut détenir plusieurs rôles — un responsable sécurité qui gère aussi les licences — et **leurs droits s'additionnent**.

### Les lecteurs \{#readers\}

**Lecteur – toutes applications** (`liberty_reader`) consulte NomaSX1, NomaJDE, NomaUBL et les tâches : tous les écrans, pages et tableaux de bord, l'explorateur de données, l'actualisation des lectures des pages, les rapports — ceux de la page **Rapports** et les tâches qui ne font que produire un rapport. Il ne modifie rien : aucune instance JD Edwards redémarrée, aucun INI lu, aucun projet OMW, aucun plan de sécurité appliqué, aucun échantillonnage de la base, aucun statut NomaUBL demandé à la plateforme. NomaHub et Fichiers n'en font pas partie : ils ont leurs propres droits. Le *Lecteur* de NomaJDE fait de même sur NomaJDE seule, et l'*Auditeur* de NomaSX1 en est le lecteur, *Revue des licences* comprise. Pour qu'un lecteur fasse une chose de plus — lancer l'échantillonnage de la base —, **Dupliquer** le rôle et ajouter ce droit à la copie.

### Un rôle prédéfini suit la livraison \{#follow\}

Enregistré depuis la liste, un rôle prédéfini porte la mention *De la livraison · suit chaque mise à jour* : ce qu'une mise à jour ultérieure lui ajoute ou lui retire parvient à ses titulaires, et ce qui a été modifié ici — un dossier ajouté, une entrée masquée — est conservé.

Un rôle prédéfini qui ne suit pas la livraison indique à la place ce que la suivre ajouterait et retirerait — **plus** détaille les permissions — et propose le bouton **Suivre la livraison**. Après confirmation, le rôle devient celui que fournit la livraison du moment et suit chaque mise à jour ; ce qui y avait été ajouté est retiré.

Une application retirée de l'installation laisse ses rôles prédéfinis, et les rôles des autres applications qui la citent, tels que livrés : leurs droits sur elle ne donnent rien pendant son absence et s'appliquent de nouveau à son retour.

---

## Périmètre de données — quelles lignes \{#data-scope\}

L'onglet **Périmètre de données** limite les lignes vues par un rôle, sur chaque écran, export, tableau de bord, rapport et réponse de l'assistant qui lit un connecteur SQL. Un rôle sans règle voit toutes les lignes.

<svg viewBox="0 0 1200 408" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="368" rx="14" fill="url(#accs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="236" y="34" width="12" height="14" rx="3" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="256" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">sales</text>
  <line x1="220" y1="60" x2="980" y2="60" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="78" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Menus</text>
  <text x="320" y="78" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Périmètre de données · 2</text>
  <line x1="306" y1="86" x2="460" y2="86" stroke="#4a9eff" strokeWidth="2"/>
  <line x1="220" y1="87" x2="980" y2="87" stroke="#1f2937" strokeWidth="1"/>
  <rect x="236" y="100" width="728" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="248" y="119" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Société (CO) = user.company</text>
  <rect x="790" y="107" width="94" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="837.0" y="118.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">refuser si absent</text>
  <rect x="890" y="107" width="31" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="905.5" y="118.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">crm</text>
  <rect x="236" y="136" width="728" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="248" y="155" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">et MCU not in 00099</text>
  <text x="250" y="200" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle règle</text>
  <rect x="345.928" y="186" width="233" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="346.928" y="187" width="137" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="415.428" y="200.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Élément du dictionnaire</text>
  <line x1="484.928" y1="191" x2="484.928" y2="203" stroke="#334155" strokeWidth="1"/>
  <text x="531.928" y="200.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Nom de colonne</text>
  <text x="250" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉLÉMENT DU DICTIONNAIRE</text>
  <rect x="250" y="228" width="344.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="242.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">CO — Société</text>
  <text x="582.0" y="242.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="606.0" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTEUR</text>
  <rect x="606.0" y="228" width="344.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="242.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">Tout connecteur</text>
  <text x="938.0" y="242.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="250" y="262" width="284" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="251" y="263" width="87" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="294.5" y="276.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valeurs fixes</text>
  <line x1="339" y1="267" x2="339" y2="279" stroke="#334155" strokeWidth="1"/>
  <text x="436.5" y="276.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Depuis l'attribut de l'utilisateur</text>
  <rect x="606.0" y="268" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="623.0" y="277" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Exclure ces valeurs au lieu de les garder</text>
  <text x="250" y="296" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALEURS</text>
  <rect x="250" y="302" width="700" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="317.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <rect x="258" y="306" width="49" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="282.5" y="317.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">00001 ×</text>
  <rect x="313" y="306" width="49" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="337.5" y="317.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">00050 ×</text>
  <text x="250" y="353" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Une requête sans cet élément :</text>
  <rect x="411.20000000000005" y="338" width="223" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="412.20000000000005" y="339" width="122" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="473.20000000000005" y="352.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">n'est pas restreinte</text>
  <line x1="535.2" y1="343" x2="535.2" y2="355" stroke="#334155" strokeWidth="1"/>
  <text x="584.7" y="352.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">ne renvoie rien</text>
  <rect x="890" y="338" width="60" height="22" rx="5" fill="url(#accs-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="920.0" y="352.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter</text>
  <rect x="236" y="180" width="728" height="192" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par règle</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les règles d'un rôle se cumulent</text>
  <line x1="200" y1="77.0" x2="236" y2="115" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Élément ou colonne</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un élément couvre chaque colonne</text>
  <line x1="200" y1="187.0" x2="345.928" y2="197" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Valeurs ou attribut</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">#USER.company# par utilisateur</text>
  <line x1="200" y1="277.0" x2="250" y2="273" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étiquettes</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mode si absent · connecteur</text>
  <line x1="1000" y1="77.0" x2="964" y2="115" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Élément absent</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pas restreinte, ou rien</text>
  <line x1="1000" y1="347.0" x2="561.2" y2="360" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accs-arrow)"/>
</svg>

### Une règle

| Champ | Choix |
|---|---|
| **Élément du dictionnaire** ou **Nom de colonne** | Ce qui est restreint. Un élément du dictionnaire (`CO — Société`) atteint chaque colonne qui le porte, dans chaque requête ; un nom de colonne ne restreint que cette colonne. |
| **Connecteur** | *Tout connecteur*, ou un seul connecteur — la règle ne dit alors rien des autres. |
| **Valeurs fixes** ou **Depuis l'attribut de l'utilisateur** | Les valeurs autorisées, choisies dans la liste de l'élément quand il en a une ; ou un attribut de l'utilisateur (`company`), pour qu'un seul rôle serve toutes les sociétés — chaque utilisateur porte ses propres valeurs (voir [Utilisateurs](./users.md#attributes)). |
| **Exclure ces valeurs au lieu de les garder** | Transforme la liste en exclusions : `SY not in 00`. Les valeurs vides restent visibles. |
| **Une requête sans cet élément** | *n'est pas restreinte* : une requête sans cette colonne n'est pas limitée par la règle. *ne renvoie rien* : une telle requête ne renvoie aucune ligne pour ce rôle (étiquette **refuser si absent**). |

Chaque règle s'affiche sur une ligne : `Company (CO) in 00001, 00050`, `SY not in 00`, `Company (CO) = user.company`. Un clic sur une ligne la charge dans le formulaire ; la corbeille la supprime. Les règles s'enregistrent avec le rôle.

### Combinaison des règles

- Dans un rôle, les règles se cumulent : *société 00001* **et** *SY différent de 00*.
- Entre les rôles d'un utilisateur, le plus ouvert l'emporte : un utilisateur titulaire de *subsidiary* et de *group* voit ce que voit *group*.
- Un rôle sans règle lève toute restriction pour ses titulaires.
- Les superutilisateurs ne sont jamais restreints.

### Où le périmètre s'applique

- **Lectures** : chaque requête d'un connecteur SQL est filtrée sur le serveur, quel que soit l'appelant — écrans, exports, tableaux de bord, rapports, assistant.
- **Écritures** : créer, modifier ou supprimer une ligne hors périmètre est refusé (*403*).
- Non filtrés : les connecteurs API et les tâches Nomaflow, qui s'exécutent sans utilisateur.

### Retrouver la colonne d'un élément

Une colonne de requête porte un élément du dictionnaire quand l'écran l'indique, quand elle porte le nom de l'élément, ou — sur un connecteur doté d'un **Dd Prefix** (JD Edwards : `2`) — quand son nom sans le préfixe de table est l'élément : `ABCO`, `MCCO` et `SDCO` portent tous `CO`. Une jointure de deux tables restreint les deux colonnes. Sur un pool qui supprime les espaces des textes de longueur fixe (JD Edwards), les valeurs sont comparées sans espaces.

### Prise d'effet d'une modification

Le périmètre est calculé à la connexion et accompagne la session. Un changement de rôle ou d'attribut s'applique au renouvellement de la session — dans l'heure, ou aussitôt après une déconnexion et une reconnexion. La fenêtre **Profil** montre à chaque utilisateur ses attributs et son périmètre de données en clair.

### Sans l'éditeur

Les mêmes règles se définissent avec `liberty-admin set-scope` et `set-attributes` ([CLI](../../../references/cli.md#liberty-admin)), ou dans `auth.toml` :

```toml title="auth.toml"
[roles.subsidiary]
permissions = ["menu:sales:*", "sql:sales:*"]
scope = [
  { dd = "CO", source = "#USER.company#", mode = "deny" },
  { dd = "SY", values = ["00"], exclude = true },
]
```

---

## Contrôle des permissions \{#resolution\}

Chaque permission est une chaîne séparée par des deux-points — `menu:sales:orders`, `sql:sales:orders_get`, `dashboard:sales_overview`, `ai:chat` — et l'éditeur les écrit de lui-même. Un choix sur le menu s'enregistre en `menu:<app>:<id>` (lecture) et `edit:<app>:<id>` (lecture et modification), sur le dossier ou l'entrée choisis ; `menu:<app>:*` et `edit:<app>:*` désignent toute l'application. Pour une requête, Liberty Next prend toutes les permissions de tous les rôles de l'utilisateur, puis :

1. un superutilisateur est toujours autorisé ;
2. un **refus** correspondant bloque — un refus dans un rôle l'emporte sur une autorisation dans un autre ;
3. une **autorisation** correspondante accorde ;
4. sinon, un choix sur le menu accorde la permission quand les écrans ou les pages d'un dossier ou d'une entrée autorisés en ont besoin — au niveau choisi sur le nœud le plus proche qui porte un choix ; un choix sur toute l'application ne compte que si aucun nœud du chemin n'en porte ;
5. sinon, refusé.

`*` remplace un segment, ou tout le reste quand il termine la chaîne (`sql:sales:*`). `liberty:develop` fait exception : il ne se détient que par son nom, jamais par `*` — voir [Développeurs](./developers.md).

---

## Pièges fréquents \{#pitfalls\}

| Situation | Explication |
|---|---|
| Un utilisateur voit encore un menu après la modification de son rôle | La session porte les droits : se déconnecter et se reconnecter, ou attendre le renouvellement (dans l'heure). |
| Un refus prévu pour un rôle en bloque un autre | Les refus s'appliquent à tous les rôles de l'utilisateur. Préférer *Aucun accès* plus des autorisations pour les rôles restreints. |
| Un utilisateur ouvre un écran mais ne peut pas y enregistrer | L'entrée de l'écran ou son dossier est en **Lecture** : la passer, ou passer son dossier, en **Lecture et modification**. |
| Un écran ouvert par un clic sur une ligne est en lecture seule | Un clic sur une ligne donne l'écran suivant en lecture seule. Passer l'entrée propre de cet écran en **Lecture et modification**. |
| Une entrée de tâche manque dans le menu d'un utilisateur | L'entrée est en **Lecture** : lancer une tâche demande **Lecture et modification** sur l'entrée ou son dossier, ou une règle **Tâche** dans **Autres accès**. |
| La page d'une application s'ouvre mais une de ses actions est refusée | L'entrée de la page est en **Lecture**, qui ne donne que les fonctions déclarées en lecture : passer l'entrée, ou son dossier, en **Lecture et modification**. |
| Doute sur ce qu'une personne peut utiliser | [Vérifier un utilisateur](./check-a-user.md) présente son menu entrée par entrée, ce qui manque et quel rôle donne quoi. |
| Une requête du rôle ne renvoie rien | Une règle en mode *ne renvoie rien*, et la requête n'a pas de colonne portant l'élément. Choisir *n'est pas restreinte* ou ajouter la colonne. |
| Un utilisateur soumis à une règle par attribut ne voit rien | L'utilisateur n'a pas de valeur pour cet attribut — voir [Utilisateurs](./users.md#attributes). |
| **Supprimer** refuse un rôle | Quelqu'un le détient : le refus le nomme. Retirer d'abord le rôle à ces personnes dans **Utilisateurs**. |
