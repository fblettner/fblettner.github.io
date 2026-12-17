---
title: Créer une tâche
description: "L'éditeur de tâche de Nomaflow, un onglet par tâche : la section Tâche (identifiant, nom et ses traductions, catégorie, fuseau, étiquettes, applications, environnement, délai maximal, contenu du journal, position dans l'installation, conservation à la mise à jour), les planifications nommées de la tâche, les préréglages repliés sur une ligne et modifiés sur place, la politique de réessai, les alertes, les paramètres partagés, ce que l'utilisateur peut régler au lancement, la suite d'étapes — et la conservation des modifications non enregistrées."
keywords: [Nomaflow, créer une tâche, éditeur de tâche, nom de tâche, catégorie, environnement, planifications, fuseau horaire, délai maximal, niveau de journal, contrôles avant enregistrement, install_step, override, préréglages, politique de réessai, alertes, paramètres partagés, paramètres utilisateur, user_params, for_each, modifications non enregistrées, étapes, jobs.toml, Liberty Next]
---

# Créer une tâche

**Nouvelle tâche** dans la page des Tâches, ou **Modifier** sur la ligne d'une tâche, ouvre l'éditeur de tâche dans un onglet dédié — *Tâche · &lt;id&gt;*, un par tâche en cours de modification. **La tâche est dessinée par son flux** — **Début**, une carte par étape avec son type, son nom et ce qu'elle fait, **Fin** — et l'élément choisi se modifie à côté : la tâche elle-même au début, ou une étape. Un seul **Enregistrer**, en haut — actif dès qu'un élément change, avec *modifications non enregistrées* à côté —, écrit la tâche entière dans `jobs.toml`, recharge le planificateur et revient à la page des Tâches. Voir [Contrôles avant l'enregistrement](#checks).

Les modifications restent dans l'onglet quand l'utilisateur passe sur une autre page puis revient : l'onglet porte alors un point orange. **Retour aux tâches**, la fermeture de l'onglet ou de tous les onglets, le changement de langue et le rechargement du navigateur demandent d'abord confirmation — *Modifications non enregistrées*, avec **Perdre les modifications** ou **Rester**. Voir [Modifications non enregistrées](#unsaved).

Seules les tâches modifiées sont réécrites : les autres tâches de `jobs.toml` conservent leur texte à l'identique — commentaires, références `${…}`, `step_defaults` —, et la tâche enregistrée retrouve ses références `${…}` partout où la valeur correspond toujours.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 788" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfed-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfed-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfed-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfed-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="744" rx="14" fill="url(#nfed-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Tâche · nomasx1-collect-all</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Paramètres de la tâche + le pipeline d'étapes</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="128" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="304.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Retour aux tâches</text>
  <rect x="989" y="88" width="91" height="22" rx="5" fill="url(#nfed-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1034.5" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <text x="979" y="103" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">modifications non enregistrées</text>
  <rect x="240" y="124" width="380" height="624" rx="10" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="254" y="148" width="70" height="26" rx="13" fill="rgba(74,158,255,0.15)" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="289" y="165" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Début</text>
  <rect x="340" y="138" width="120" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="152" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="350" y="165" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">JDE_OBJECTS</text>
  <text x="350" y="177" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.security:j_jde_obj…</text>
  <rect x="476" y="138" width="130" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="486" y="152" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="486" y="165" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">JDE_SEC_OBJECTS</text>
  <text x="486" y="177" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.security:j_jde_sec…</text>
  <rect x="280" y="208" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="222" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="290" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">SECURITY_USERS</text>
  <text x="290" y="247" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.…</text>
  <rect x="446" y="208" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="222" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="456" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">SECURITY_ROLES</text>
  <text x="456" y="247" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">…</text>
  <rect x="280" y="274" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="288" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="290" y="301" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">SOD_CONFLICT_DETAILS</text>
  <text x="290" y="313" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.…</text>
  <rect x="446" y="274" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="288" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="456" y="301" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">LICENSE_JDE_OUT</text>
  <text x="456" y="313" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">…</text>
  <rect x="280" y="340" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="354" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="290" y="367" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">REFRESH_VIEWS</text>
  <text x="290" y="379" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.…</text>
  <rect x="446" y="340" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="354" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">EXÉCUTER UNE FONCTION</text>
  <text x="456" y="367" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">KEEP_SOD_REVIEW</text>
  <text x="456" y="379" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">…</text>
  <rect x="280" y="416" width="60" height="26" rx="13" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.5)" strokeWidth="1"/>
  <text x="310" y="433" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚑ Fin</text>
  <rect x="632" y="124" width="448" height="624" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="646" y="146" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">⛓ Tâche</text>
  <text x="646" y="164" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFIANT</text>
  <rect x="646" y="169" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="183.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="862" y="164" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <rect x="862" y="169" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="872" y="183.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Collect everything</text>
  <text x="646" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CATÉGORIE</text>
  <rect x="646" y="209" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="223.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Travail courant ▾</text>
  <text x="862" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DANS LES AUTRES LANGUES</text>
  <text x="862" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Français</text>
  <rect x="912" y="209" width="154" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="922" y="223.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Tout collecter</text>
  <text x="646" y="244" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="646" y="249" width="420" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Collect everything nomasx1 needs for one application…</text>
  <text x="646" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FUSEAU HORAIRE</text>
  <rect x="646" y="289" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="303.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Europe/Paris ▾</text>
  <text x="862" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTIQUETTES</text>
  <rect x="862" y="291" width="60" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="892.0" y="303.2" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">nomasx1 ×</text>
  <rect x="926" y="291" width="60" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="956.0" y="303.2" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">collect ×</text>
  <rect x="990" y="291" width="46" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="1013.0" y="303.2" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">main ×</text>
  <text x="646" y="324" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATIONS</text>
  <rect x="646" y="329" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="343.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">nomasx1 ×</text>
  <text x="862" y="324" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONNEMENT</text>
  <rect x="862" y="329" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="872" y="343.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">celui de la page, sinon la base principale</text>
  <text x="646" y="364" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉLAI MAXIMAL (SECONDES)</text>
  <rect x="646" y="369" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="383.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">14400</text>
  <text x="862" y="364" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QUE CONTIENT LE JOURNAL</text>
  <rect x="862" y="369" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="872" y="383.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les étapes et leurs chiffres ▾</text>
  <text x="646" y="404" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXÉCUTER À L'INSTALLATION, EN POSITION</text>
  <rect x="646" y="409" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="423.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="862" y="415" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="879" y="424" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Garder telle quelle à la mise à jour</text>
  <line x1="646" y1="442" x2="1066" y2="442" stroke="#1f2937" strokeWidth="1"/>
  <text x="646" y="460" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▦ Planifications</text>
  <rect x="646" y="470" width="420" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="486" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Production chaque nuit</text>
  <text x="786" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">chaque jour à 02:00 · Security and SoD · jde_prod</text>
  <text x="1054" y="486" fill="#4ade80" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="646" y="498" width="420" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="514" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Test chaque semaine</text>
  <text x="786" y="514" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">chaque dimanche à 04:00 · jde_test</text>
  <text x="1054" y="514" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">désactivée</text>
  <rect x="646" y="528" width="158" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="725.0" y="541.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une planification</text>
  <line x1="646" y1="562" x2="1066" y2="562" stroke="#1f2937" strokeWidth="1"/>
  <text x="646" y="580" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▤ Préréglages</text>
  <rect x="646" y="590" width="420" height="20" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="604" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="666" y="604" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Security and SoD</text>
  <text x="760.672" y="604" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">6 étapes sautées</text>
  <rect x="646" y="614" width="420" height="20" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="628" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="666" y="628" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Licences</text>
  <text x="718.336" y="628" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">21 étapes sautées</text>
  <rect x="646" y="638" width="420" height="20" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="652" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="666" y="652" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Everything</text>
  <text x="728.92" y="652" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">8 étapes lancées</text>
  <text x="646" y="668" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Politique de réessai</text>
  <text x="646" y="684" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Alertes</text>
  <text x="646" y="700" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres partagés</text>
  <text x="646" y="716" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que l'utilisateur peut régler au lancement</text>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Début = la tâche</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses réglages s'ouvrent à côté</text>
  <line x1="200" y1="147.0" x2="259" y2="161" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une carte d'étape</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre ses champs</text>
  <line x1="200" y1="317.0" x2="280" y2="234" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un seul Enregistrer</text>
  <text x="1130" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">enregistre, retour à la liste</text>
  <line x1="1120" y1="99.0" x2="1064.5" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom et catégorie</text>
  <text x="1130" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce que montrent les listes</text>
  <line x1="1120" y1="167.0" x2="1066" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environnement</text>
  <text x="1130" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le pool de ses étapes</text>
  <line x1="1120" y1="267.0" x2="1066" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Planifications</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom, horaire, préréglage, base</text>
  <line x1="1120" y1="397.0" x2="1066" y2="482" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="536" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="551" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter une planification</text>
  <text x="1130" y="564" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre Planifier une tâche</text>
  <line x1="1120" y1="553.0" x2="806" y2="538" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="610" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="625" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Préréglages repliés</text>
  <text x="1130" y="638" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom et ce que chacun change</text>
  <line x1="1120" y1="627.0" x2="1066" y2="626" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
</svg>

---

## Les sections \{#sections\}

### Tâche

| Champ | Remarques |
|---|---|
| **Identifiant** | Lettres, chiffres, `-` et `_`. Figé une fois la tâche créée — il indexe l'historique des exécutions. Pour renommer : **Cloner** sous le nouvel identifiant — la copie n'a pas de planification : les recréer —, puis supprimer l'ancienne tâche. |
| **Nom** | *Ce que les listes affichent à la place de l'identifiant : quelques mots.* — dans la page des Tâches, la page Planning, la carte des tâches des tableaux de bord et la page d'où un utilisateur lance la tâche. Vide : l'identifiant. |
| **Catégorie** | *Le groupe sous lequel la tâche est listée dans son application.* Choisie parmi celles du framework — *Travail courant*, *Chargements de données*, *Analyses*, *Rapports*, *Supervision*, *Outils*, *Installation et maintenance*, *Démonstration* — et celles que nomment déjà les autres tâches, ou saisie pour une catégorie propre. Vide : *Autres*. Voir [La page des Tâches](./catalog.md#groups). |
| **Dans les autres langues** | Le nom par langue — laissé vide, le nom ci-dessus s'affiche. |
| **Description** | Affichée sur la ligne de la tâche et sur sa page. |
| **Fuseau horaire** | Choisi dans la liste des fuseaux (`Europe/Paris`, `America/New_York`) : le fuseau des planifications de la tâche qui n'en précisent pas. |
| **Étiquettes** | Libellés libres, utilisés par le filtre de la page des Tâches. |
| **Applications** | Les applications sous licence dont la tâche fait partie, choisies parmi les connecteurs ou saisies : la tâche est affichée, planifiée et exécutée si la licence couvre l'une d'elles, et la page des Tâches la range sous la première. Vide : toujours proposée. Voir [Ce que couvre une clé](../../framework/build/secure/license-key.md#jobs). |
| **Environnement** | Affiché quand un connecteur s'exécute sur plusieurs bases ou plusieurs serveurs : le pool sur lequel travaille la tâche — voir [plus bas](#environment). Vide : *celui de la page, sinon la base principale*. |
| **Délai maximal (secondes)** | Une exécution encore en cours après ce délai est arrêtée. Vide : 4 heures. |
| **Ce que contient le journal** | *Les problèmes seulement*, *Les étapes et leurs chiffres (habituel)* ou *Tout, avec chaque instruction* — le niveau des exécutions planifiées. Une exécution lancée à la main peut en demander plus ou moins dans **Exécuter avec des paramètres**. |
| **Exécuter à l'installation, en position** | Vide : la tâche ne fait pas partie de l'installation. Avec un nombre, l'installation de l'application exécute cette tâche une fois, le plus petit nombre d'abord — les bases, puis le schéma, puis les données de référence. |
| **Garder cette tâche telle quelle à la mise à jour** | Une mise à jour de l'application laisse toute la tâche telle qu'enregistrée ici. Case décochée, ses étapes sont rafraîchies depuis le produit et seuls les réglages propres à l'installation sont conservés (planifications, préréglages, alertes…). |

#### Environnement \{#environment\}

L'**Environnement** d'une tâche est le pool sur lequel travaillent ses étapes — la base d'un connecteur qui s'exécute sur plusieurs, une par environnement, ou le serveur d'un connecteur API qui en a un par environnement : les connecteurs qu'appelle une étape *Exécuter une fonction* ou *Produire un rapport*, le connecteur d'une étape *Exécuter une requête* et chaque côté d'une étape *Copier une table*, à condition que ce connecteur dispose de cet environnement (sinon il garde sa base principale). Une étape qui précise son propre **Environnement** le garde ([Étapes → Champs communs](../steps.md#common)). Laissé vide, une exécution lancée depuis une page travaille sur le pool choisi sur cette page, et une exécution planifiée sur la base principale de chaque connecteur. Une tâche se duplique ainsi pour un second environnement en changeant ce seul champ. Une [planification](./schedules.md#schedule-a-job) peut désigner un autre environnement pour ses exécutions, et [Exécuter avec des paramètres](./catalog.md#run-with-parameters) un autre pour une seule exécution. Une [interface](../../framework/interfaces.md#environment) qui écrit `#ENVIRONMENT.<connecteur>#` le suit aussi : une seule tâche synchronise chaque environnement. L'historique indique l'environnement de chaque exécution.

### Planifications \{#schedules\}

*Quand la tâche se lance : chaque planification a son nom, le préréglage et les paramètres avec lesquels elle le lance, son environnement.* Une ligne par planification — son nom, son horaire en clair, son préréglage et son environnement, *Active* ou *désactivée* ; un clic l'ouvre dans [Planifier une tâche](./schedules.md#schedule-a-job). **Ajouter une planification** ouvre la même fenêtre sur une nouvelle. Ici, le bouton de la fenêtre s'intitule **Appliquer** : les planifications sont enregistrées avec la tâche par **Enregistrer**, qui refuse une planification active laissant vide un [paramètre obligatoire](./schedules.md#required). Une tâche sans planification ne s'exécute que lancée par quelqu'un.

### Préréglages \{#presets\}

*Un préréglage est un jeu de valeurs et d'étapes, choisi par son nom quand la tâche est lancée à la main, depuis une entrée de menu ou par une planification.* Les préréglages se créent depuis **Exécuter avec des paramètres → Enregistrer comme préréglage…**. Chacun est replié sur une ligne — son nom et ce qu'il change : *3 valeurs données*, *6 étapes sautées*, *8 étapes lancées*, *des valeurs pour 2 étapes*, le niveau de journal, ou *ne change rien pour l'instant* — ; un clic l'ouvre, pour le renommer, le modifier ou le supprimer :

| Champ | Remarques |
|---|---|
| **Nom du préréglage** | Le nom sous lequel il est choisi — dans **Exécuter avec des paramètres**, dans une entrée de menu, dans le champ **Le lancer avec** d'une planification. Deux préréglages d'une même tâche ne peuvent pas porter le même nom. |
| **Supprimer ce préréglage** | Demande confirmation. Les planifications qui se lancent avec lui sont supprimées en même temps, et la confirmation les nomme : *Supprimer le préréglage « Licences » ? Les planifications qui l'utilisent sont supprimées avec lui : Chaque dimanche.* Rien n'est écrit avant **Enregistrer**. |
| **Ce que contient le journal** | Le niveau d'une exécution lancée avec le préréglage ; *comme la tâche le dit* par défaut. |
| **Les valeurs qu'il donne** | Les valeurs qu'une exécution lancée avec ce préréglage utilise à la place de celles de la tâche (les paramètres partagés). |
| **Les étapes qu'il exécute** | Seules les étapes sur lesquelles le préréglage se prononce sont listées, chacune *s'exécute* ou *est ignorée* — les autres suivent le réglage de la tâche. **Décider pour une autre étape…** en ajoute une. Une étape encore nommée par le préréglage mais absente de la tâche est signalée *n'est plus une étape de cette tâche*, pour pouvoir la retirer. |

### Politique de réessai

**Réessayer les étapes en échec**, puis **Tentatives** (au total), **Délai** (`fixed` ou `exponential`) et **Secondes de base** entre deux tentatives. La politique s'applique à chaque étape. Un champ que la tâche laisse vide affiche la valeur appliquée par le serveur — 1 tentative, `fixed`, 60 secondes — et n'est écrit dans la tâche qu'une fois modifié.

### Alertes \{#alerts\}

**Envoyer des alertes** avec **En cas d'échec** prévient les **Destinataires** quand une exécution échoue, dans la cloche et par e-mail. Un destinataire se choisit : **Rôle**, **Utilisateur** ou **Adresse** à côté du champ, puis le rôle ou l'utilisateur dans la liste, ou une adresse saisie — chacun devient une pastille, retirée par sa ✕. Une ligne enregistrée sans son type (un ancien `ops` au lieu de `role:ops`) apparaît en orange avec *Ceux-ci ne recevraient rien — précisez pour chacun s'il s'agit d'un rôle, d'un utilisateur ou d'une adresse*. **Avertir si une exécution dépasse (minutes)** leur envoie en outre une notification dès qu'une exécution dure au moins ce temps, quelle que soit son issue. **Doit avoir réussi avant** fixe une échéance (`07:00`, dans le fuseau horaire de la tâche) : un jour où la tâche est planifiée, si aucune exécution n'a réussi à cette heure, les destinataires reçoivent *Job &lt;id&gt; is late* — encore en cours, en échec ou jamais démarrée. Pour plusieurs tâches à la fois ou d'autres événements, passer par une règle de notification : voir [Notifications](../notifications.md#job-alerts).

### Paramètres partagés

Des paires nom / valeur fusionnées dans les arguments de chaque étape `python` (la valeur propre d'une étape l'emporte). Elles apparaissent aussi, modifiables, dans **Exécuter avec des paramètres**.

### Ce que l'utilisateur peut régler au lancement \{#user-params\}

Les paramètres que la page de la tâche demande quand un utilisateur la lance [depuis le menu d'une application](./run-from-menu.md) — et les choix proposés pour eux dans **Exécuter avec des paramètres**. Un utilisateur ne peut rien régler d'autre. **Ajouter un paramètre** ajoute une carte :

<svg viewBox="0 0 1320 626" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfup-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfup-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfup-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfup-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="60" width="880" height="538" rx="14" fill="url(#nfup-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="220" y="20" width="104" height="34" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="234" y="34" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Nomaflow</text>
  <text x="234" y="46" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Tâches</text>
  <text x="312" y="42" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="332" y="20" width="174" height="34" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="346" y="41" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▤</text>
  <text x="362" y="41" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Tâche · sales-report</text>
  <circle cx="482.0" cy="37" r="3.5" fill="#fb923c"/>
  <text x="496.0" y="41" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="240" y="92" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que l'utilisateur peut régler au lancement</text>
  <text x="240" y="110" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Les paramètres que la page de la tâche demande quand un utilisateur la lance depuis le menu — et les choix proposés pour eux dans Exécuter avec paramètres. Un utilisateur ne</text>
  <text x="240" y="120.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">peut rien régler d'autre.</text>
  <rect x="240" y="138" width="840" height="268" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="158" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">company</text>
  <rect x="1046" y="146" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="1056.0" y="160" fill="#f87171" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <text x="254" y="180" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">NOM</text>
  <rect x="254" y="185" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="199.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">company</text>
  <text x="528" y="180" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LIBELLÉ</text>
  <rect x="528" y="185" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="199.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Company</text>
  <text x="802" y="180" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DESTINATAIRE</text>
  <rect x="802" y="185" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="812" y="199.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Toutes les étapes</text>
  <text x="1052" y="199.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <rect x="254" y="220" width="812" height="52" rx="6" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="264" y="235" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DANS LES AUTRES LANGUES</text>
  <text x="398.75" y="235" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Laissé vide, le texte ci-dessus est affiché.</text>
  <text x="264" y="258" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Français</text>
  <text x="364" y="244" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Libellé</text>
  <rect x="364" y="246" width="688" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="374" y="259.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Société</text>
  <text x="254" y="286" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CHOIX</text>
  <rect x="254" y="291" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="305.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les lignes d'une requête</text>
  <text x="504" y="305.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="528" y="286" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CONNECTEUR</text>
  <rect x="528" y="291" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="305.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">sales</text>
  <text x="778" y="305.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="802" y="286" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">REQUÊTE</text>
  <rect x="802" y="291" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="812" y="305.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">companies_get</text>
  <text x="1052" y="305.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="254" y="326" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">COLONNE DE LA VALEUR</text>
  <rect x="254" y="331" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="345.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COMPANY_CODE</text>
  <text x="528" y="326" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">COLONNE DU LIBELLÉ</text>
  <rect x="528" y="331" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="345.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COMPANY_NAME</text>
  <text x="254" y="366" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VALEUR PAR DÉFAUT</text>
  <rect x="254" y="371" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="385.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="528" y="377" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="545" y="386" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Obligatoire</text>
  <rect x="802" y="377" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M804.5,382.5 L806.8,384.8 L810.8,380" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="819" y="386" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Plusieurs valeurs</text>
  <text x="802" y="400" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Présentées en cases à cocher, avec Tout.</text>
  <rect x="240" y="416" width="840" height="78" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="436" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">lang</text>
  <text x="294" y="436" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">· Language — Langue</text>
  <rect x="1046" y="424" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="1056.0" y="438" fill="#f87171" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <text x="254" y="458" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CHOIX</text>
  <rect x="254" y="463" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="477.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Une liste fixe</text>
  <text x="504" y="477.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="528" y="458" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VALEURS</text>
  <rect x="528" y="463" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="477.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">fr</text>
  <rect x="602" y="464" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="612.0" y="478" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="632" y="463" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="477.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">en</text>
  <rect x="706" y="464" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="716.0" y="478" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="736" y="465" width="64" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="768.0" y="477.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ ajouter</text>
  <rect x="240" y="506" width="132" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="306.0" y="520.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un paramètre</text>
  <text x="240" y="546" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">UNE EXÉCUTION PAR VALEUR DE</text>
  <rect x="240" y="551" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="565.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">company</text>
  <text x="448" y="565.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="476" y="558" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Quand ce paramètre porte plusieurs valeurs (ou « all »), la tâche s'exécute une fois par valeur, l'une après l'autre.</text>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un onglet par tâche</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">point orange : non enregistré</text>
  <line x1="200" y1="83.0" x2="482.0" y2="41" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom, libellé, étape</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'argument et son destinataire</text>
  <line x1="200" y1="177.0" x2="254" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Libellé par langue</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : le libellé ci-dessus</text>
  <line x1="200" y1="267.0" x2="254" y2="256" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une liste fixe</text>
  <text x="30" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la page refuse toute autre valeur</text>
  <line x1="200" y1="487.0" x2="254" y2="474" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="560" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="575" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une exécution par valeur</text>
  <text x="30" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'une après l'autre</text>
  <line x1="200" y1="577.0" x2="240" y2="562" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="1120" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">D'où viennent les choix</text>
  <text x="1130" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">saisie · liste · requête · modèles · suites</text>
  <line x1="1120" y1="277.0" x2="1074" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Plusieurs valeurs</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cochées sur la page, avec Tout</text>
  <line x1="1120" y1="397.0" x2="960" y2="382" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
</svg>

| Champ | Remarques |
|---|---|
| **Nom** | L'argument qui reçoit la valeur (`company`, `apps_id`). |
| **Libellé**, puis **Dans les autres langues** | Le libellé affiché par la page, puis ce même libellé dans chaque langue — laissé vide, c'est le libellé du dessus qui s'affiche. Par défaut : le nom. |
| **Destinataire** | L'étape qui reçoit la valeur ; **Toutes les étapes** par défaut. |
| **Choix** | *Une valeur saisie librement* ; *Une liste fixe* (**Valeurs**, une par ligne : la page refuse toute autre valeur) ; *Les lignes d'une requête* (**Connecteur**, **Requête** — une requête de lecture, ou un point d'accès d'un connecteur API qui renvoie des lignes —, **Colonne de la valeur**, **Colonne du libellé**) ; *Les modèles Explorer d'une application* (**Application**) ; *Les suites de tests* (**Du connecteur**, ou **Toutes les suites**) ; *Les bases de données* (**Celles du connecteur** — sa base principale d'abord —, ou **Toutes les bases** de l'installation) ; *Les connecteurs* (**Du type** *Bases de données (SQL)* ou *Services web (API)*, ou **Tous les connecteurs**). |
| **Valeur par défaut** | La valeur proposée d'emblée. |
| **Obligatoire** | La tâche ne démarre pas sans valeur. Une planification active doit lui en donner une — elle-même, par son préréglage ou par la valeur de la tâche —, sinon elle est refusée : voir [Planifications](./schedules.md#required). |
| **Plusieurs valeurs** | Présentées en cases à cocher, avec **Tout**. |
| **Une exécution par valeur de** | Sous les cartes : quand ce paramètre porte plusieurs valeurs (ou `all`), la tâche s'exécute une fois par valeur, l'une après l'autre. *Aucun : une seule exécution* par défaut. |

La corbeille de la carte retire le paramètre. L'enregistrement écrit exactement ce qui a été chargé, plus la modification : une source de choix que l'éditeur ne connaît pas est conservée telle quelle, et ce qui est vide ou décoché n'est pas écrit dans `jobs.toml`.

### Étapes

Le **+** d'un lien du flux insère une étape à cet endroit, parmi onze types exprimés en clair — *Exécuter une interface*, *Copier une table*, *Exécuter une requête*, *Exécuter une fonction*, *Lire un annuaire*, *Appeler une adresse*, *Lancer une autre tâche*, *Charger un fichier*, *Exporter vers un fichier*, *Produire un rapport*, *Envoyer un message*. Un clic sur la carte d'une étape l'ouvre à côté du flux : son **Nom de l'étape**, les champs de son type, et ses icônes — **Monter**, **Descendre**, **Cloner l'étape**, **Supprimer**. Une étape peut être *Désactivée pour cette installation* : elle ne s'exécute jamais, même si une exécution ou un préréglage sélectionne toutes les étapes. **Autres réglages**, replié tant qu'aucun n'est renseigné, regroupe ce que toute étape possède : **Exécutée par défaut**, **Arrêtée après (secondes)** et **Environnement** — voir [Étapes → Champs communs](../steps.md#common). Un flux long continue sur la ligne suivante, et le zoom (− / % / +) est mémorisé sur le poste. Les champs de chaque type sont décrits dans [Étapes](../steps.md).

---

## Contrôles avant l'enregistrement \{#checks\}

**Enregistrer** contrôle d'abord la tâche et n'envoie rien tant qu'un point est à corriger. Ce qui serait refusé est listé en haut de l'éditeur — *Non enregistré — 2 points à corriger :* —, une ligne par problème, avec son emplacement et sa nature :

| Emplacement | Contrôle |
|---|---|
| *La tâche* | Elle a un identifiant (*doit avoir un identifiant*), fait de lettres, de chiffres, de `-` et de `_`, différent de celui d'une autre tâche. |
| *Étape 2 « load-sales »* | Elle a un nom, différent de celui des autres étapes ; elle a ce sur quoi elle agit — *n'a pas son connecteur, sa requête* (une copie sa source et sa cible, une fonction sa fonction, un appel son adresse, un message ses destinataires et son objet…) ; une étape *Lancer une autre tâche* désigne une tâche existante ; une étape de rapport a ses deux dates fixes, ou aucune. |
| *Préréglage 1* | Il a un nom, distinct de celui des autres préréglages. |
| *Planification 1* | Elle a un nom, distinct de celui des autres planifications ; elle dit quand elle se lance ; elle se lance avec un préréglage que la tâche possède. |

**Ouvrir**, sur une ligne, ouvre l'étape concernée, ou les réglages de la tâche elle-même. Ce que le serveur refuse malgré ces contrôles est listé de la même façon, dans les termes de l'éditeur — notamment une planification active qui laisse vide un [paramètre obligatoire](./schedules.md#required), nommée avec le paramètre ; un problème qui porte sur une autre tâche du fichier est nommé, sans **Ouvrir**.

---

## Les étapes qui atteignent le serveur : un superutilisateur les approuve \{#approval\}

Quiconque modifie les tâches (`nomaflow:edit`) peut enregistrer n'importe quelle étape. Certaines étapes agissent pourtant sur le serveur lui-même, et une tâche qui en contient ne s'exécute qu'une fois ces étapes **approuvées par un superutilisateur** :

| Étape | Approbation requise quand |
|---|---|
| **Exécuter une fonction** (`python`) | Toujours : la fonction s'exécute dans le processus du serveur. |
| **Charger un fichier** (`file_load`) | Elle lit un **Fichier sur le serveur** ou surveille un **Dossier** situé hors de l'espace de travail des tâches (le dossier de fichiers de Nomaflow, voir [Administration](../administration.md#settings)). Un fichier fourni par la personne qui lance la tâche n'en demande pas. |
| **Exécuter une requête**, **Copier une table**, **Charger un fichier**, **Exporter vers un fichier**, **Exécuter une interface**, **Lire un annuaire** | Elle lit ou écrit l'un des pools propres à Liberty — les bases qui contiennent les comptes et les rôles, les exécutions de tâches, les lots de modifications, la boîte de réception… |

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="420" rx="14" fill="url(#nfa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="30" width="720" height="50" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="51" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Charger les ventes</text>
  <text x="254" y="66" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">sales-load</text>
  <rect x="380" y="44" width="141" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="450.5" y="56.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⛨ En attente d'approbation</text>
  <text x="620" y="59" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">chaque jour à 02:30</text>
  <rect x="820" y="44" width="26" height="22" rx="5" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="833" y="59" fill="#334155" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <rect x="850" y="44" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863" y="59" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⛨</text>
  <rect x="880" y="44" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="893" y="59" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗓</text>
  <rect x="910" y="44" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="923" y="59" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <rect x="280" y="100" width="640" height="320" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="300" y="126" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Approuver la tâche Charger les ventes</text>
  <text x="300" y="150" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ces étapes atteignent le serveur. Une fois approuvées, la tâche s'exécute tel quel ;</text>
  <text x="300" y="163" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">toute modification ultérieure de l'une d'elles demande une nouvelle approbation.</text>
  <text x="300" y="182" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">modifiée par JSMITH</text>
  <rect x="300" y="194" width="600" height="84" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="312" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">refresh-totals</text>
  <text x="402" y="212" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">python</text>
  <text x="312" y="232" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Fonction: sales.loads:j_refresh_totals</text>
  <text x="312" y="248" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">period = 2026-10</text>
  <text x="312" y="264" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">target_connector = reporting</text>
  <rect x="300" y="286" width="600" height="58" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="312" y="304" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">load-sales</text>
  <text x="378" y="304" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">file_load</text>
  <text x="312" y="324" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Dossier surveillé: /data/in/sales</text>
  <rect x="720" y="370" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="760.0" y="384.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="810" y="370" width="90" height="22" rx="5" fill="url(#nfa-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="855.0" y="384.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⛨ Approuver</text>
  <rect x="20" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En attente d'approbation</text>
  <text x="30" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liste, éditeur, planning</text>
  <line x1="200" y1="57.0" x2="380" y2="53" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une étape python</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sa fonction et ses arguments</text>
  <line x1="200" y1="217.0" x2="300" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un dossier du serveur</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">hors de l'espace des tâches</text>
  <line x1="200" y1="317.0" x2="300" y2="320" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="1000" y="95" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="110" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exécuter grisé, Approuver</text>
  <text x="1010" y="123" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Approuver : superutilisateurs</text>
  <line x1="1000" y1="112.0" x2="863" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Approuver</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liée aux étapes affichées</text>
  <line x1="1000" y1="377.0" x2="900" y2="381" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
</svg>

- **Enregistrée par un autre qu'un superutilisateur**, une tâche dont ces étapes ont changé passe *En attente d'approbation* : l'étiquette s'affiche sur sa ligne dans la liste des tâches, dans l'éditeur de la tâche et dans la vue Planning, avec l'auteur de la modification dans son info-bulle, et les superutilisateurs reçoivent une notification dans leur cloche. La tâche ne s'exécute d'aucune façon — **Exécuter** est désactivé (*Non exécuté : ses étapes qui atteignent le serveur attendent l'approbation d'un superutilisateur.*), et ni un menu, ni l'assistant, ni une autre tâche (*Lancer une autre tâche*), ni l'installation d'une application, ni une planification ne la lancent : un déclenchement planifié est consigné comme une exécution annulée qui en donne la raison, sans alerte de planification manquée ou de retard.
- **Un superutilisateur approuve** avec l'icône du bouclier sur la ligne de la tâche, ou **Approuver** dans l'éditeur de la tâche : la fenêtre liste chaque étape à approuver — sa fonction et les arguments avec lesquels elle est appelée, le fichier ou le dossier qu'elle lit — et **Approuver** approuve exactement ce qui est affiché. Si la tâche a changé entre-temps, l'approbation est refusée : *La tâche a changé depuis son affichage : revoyez ses étapes.*
- **L'approbation vaut pour ces étapes telles qu'elles sont.** Une modification ultérieure de l'une d'elles demande une nouvelle approbation ; une modification des autres étapes de la tâche — une étape SQL, un message, une planification — n'en demande pas. Désactiver ou réactiver une étape ne change rien.
- **Enregistrée par un superutilisateur**, une tâche est approuvée aussitôt. Les tâches livrées par une application, telles que livrées, et les tâches propres au framework comptent comme approuvées — jusqu'à ce que l'une de ces étapes soit modifiée.

Le filtre de statut de la liste des tâches propose *En attente d'approbation*. Les approbations sont enregistrées dans la base de Nomaflow, jamais dans `jobs.toml` : aucune modification du fichier n'approuve une tâche.

---

## Dans jobs.toml \{#toml-only\}

Chaque champ de l'éditeur est enregistré dans `jobs.toml`. Une tâche écrite à la main suit les mêmes clés — les champs ci-dessus, et celles des étapes décrites dans [Étapes](../steps.md) :

```toml title="jobs.toml"
[[jobs]]
id = "sales-load"
label = "Load the sales"
l = { fr = "Charger les ventes" }
category = "load"
description = "Fichiers de ventes mensuels vers la table de faits"
timezone = "Europe/Paris"
tags = ["etl"]
log_level = "INFO"

[jobs.params]
period = "2026-10"

[jobs.retry]
attempts = 3
backoff = "exponential"
base_seconds = 60

[[jobs.schedules]]
name = "Every night"
schedule = "0 2 * * *"

[[jobs.steps]]
type = "file_load"
name = "load-sales"
# … voir Étapes → Chargement de fichier
```

Les catégories du framework s'écrivent par leur clé : `daily`, `load`, `analysis`, `report`, `monitoring`, `tool`, `maintenance`, `demo` ; tout autre texte est une catégorie propre à l'installation. Une planification prend `preset`, `pool`, `timezone`, `enabled` et ses propres `params` à côté de `name` et `schedule`.

---

## Modifications non enregistrées \{#unsaved\}

L'éditeur de tâche suit la règle de tous les éditeurs de Liberty Next — les constructeurs des Paramètres et leurs fenêtres, une grille en modification groupée, une fiche ouverte :

- **Passer sur une autre page ne fait rien perdre** : la page garde son onglet, modifications comprises — y compris en mode onglet unique et quand le nombre maximal d'onglets est atteint, où c'est alors le plus ancien onglet sans modification en attente qui se ferme, et quand le changement d'application ferme les onglets (voir [Affichage](../../framework/build/settings-app.md#display)).
- **Un onglet qui contient des modifications non enregistrées porte un point orange** — *Modifications non enregistrées — conservées tant que cet onglet reste ouvert*.
- **Ce qui les ferait perdre demande confirmation** : la fermeture de cet onglet, **Fermer tous les onglets** (*N pages ouvertes contiennent des modifications non enregistrées*), le changement de langue (toutes les pages ouvertes sont redessinées) ; le navigateur lui-même demande confirmation avant un rechargement ou la fermeture de la fenêtre.
- Rien n'est demandé quand rien n'est en attente.

---

## Conseils \{#tips\}

- Donner à chaque étape un nom court verbe-objet (`load-sales`, `refresh-totals`) : c'est ce qu'affiche le détail de l'exécution.
- Garder une tâche par flux métier ; enchaîner les tâches par une étape `call_job` plutôt que de copier des étapes.
- Enregistrer, puis lancer une fois à la main avec **Exécuter avec des paramètres** en `DEBUG` avant d'ajouter une planification.
- Une planification par environnement ou par cadence (*Production chaque nuit*, *Test chaque semaine*) plutôt qu'une copie de la tâche.
