---
title: Colonnes
description: "Les colonnes d'un écran Liberty Next, dans le Concepteur d'écran (Grille → Colonnes) — définir une fois le libellé, le format, l'élément du dictionnaire, la nature du champ, la valeur par défaut et le filtrage de chaque colonne ; une liste lue dans une table créée d'un seul geste ; plusieurs codes, étiquettes et couleurs ; ce qui se place au-dessus de la liste — la période, les choix en haut, les groupes comptés, une liste à côté des lignes ; la grille et la fiche les utilisent toutes deux."
keywords: [Liberty Framework, colonnes, élément du dictionnaire, nature du champ, format, lookup, liste depuis une table, filtre, opérateurs de filtre, période en haut, choix en haut, groupes comptés, plusieurs codes, aide, masqué, clé, valeur par défaut, dans la fiche seulement, paramètres d'un appel, Insérer une valeur]
---

# Colonnes

**Grille → Colonnes**, dans le [Concepteur d'écran](./overview.md#designer), est l'endroit où l'on définit les réglages de chaque colonne : comment la colonne s'affiche dans la grille, comment elle apparaît dans le formulaire de dialogue, si elle filtre, si elle est obligatoire, si elle fait partie de la clé primaire de la ligne. On configure chaque colonne une fois — les deux surfaces (grille et dialogue) utilisent la même configuration.

---

## Les colonnes en un coup d'œil

<svg viewBox="0 0 1320 610" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svcol-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svcol-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svcol-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svcol-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="572" rx="14" fill="url(#svcol-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Concepteur d'écran · Customers</text>
  <text x="463.6" y="46" fill="#64748b" fontSize="9.5" fontFamily="ui-monospace, monospace">crm · customers</text>
  <rect x="1010" y="31" width="70" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1045.0" y="45.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Annuler</text>
  <rect x="240.0" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="78" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QU'IL EST</text>
  <text x="250.0" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Customers</text>
  <rect x="381.3" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="391.3" y="78" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DONNÉES</text>
  <text x="391.3" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">customers_get</text>
  <text x="391.3" y="105" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">3 requête(s) d'enregistrement</text>
  <rect x="522.7" y="62" width="133.3" height="50" rx="8" fill="rgba(50,215,75,0.08)" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="532.7" y="78" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRILLE</text>
  <text x="532.7" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">6 colonne(s)</text>
  <text x="532.7" y="105" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">3 filtre(s)</text>
  <rect x="664.0" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="674.0" y="78" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FICHE</text>
  <text x="674.0" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2 onglet(s)</text>
  <text x="674.0" y="105" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">8 champ(s)</text>
  <rect x="805.3" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="815.3" y="78" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIONS</text>
  <text x="815.3" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">1 action(s) de barre d'outils</text>
  <rect x="946.7" y="62" width="133.3" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="956.7" y="78" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="956.7" y="93" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">l'export de la grille</text>
  <rect x="240" y="124" width="162" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="125" width="62" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="272.0" y="138.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Colonnes</text>
  <line x1="304" y1="129" x2="304" y2="141" stroke="#334155" strokeWidth="1"/>
  <text x="326.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Vues</text>
  <line x1="348" y1="129" x2="348" y2="141" stroke="#334155" strokeWidth="1"/>
  <text x="375.0" y="138.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Résumé</text>
  <rect x="240" y="158" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="173" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="173" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">CUSTOMER_ID</text>
  <text x="264" y="186" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Client</text>
  <rect x="426" y="168" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="179.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filtre</text>
  <rect x="395" y="168" width="27" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="408.5" y="179.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">clé</text>
  <text x="484" y="180" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="200" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="215" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="215" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">NAME</text>
  <text x="264" y="228" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Nom</text>
  <rect x="426" y="210" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="221.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filtre</text>
  <text x="484" y="222" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="242" width="260" height="36" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="257" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="257" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">STATUS</text>
  <text x="264" y="270" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Statut</text>
  <rect x="426" y="252" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="263.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filtre</text>
  <rect x="382" y="252" width="40" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="402.0" y="263.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">LOOKUP</text>
  <text x="484" y="264" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="284" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="299" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="299" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">COUNTRY</text>
  <text x="264" y="312" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Pays</text>
  <rect x="426" y="294" width="40" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="446.0" y="305.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">filtre</text>
  <text x="484" y="306" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="326" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="341" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="341" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">CREDIT_LIMIT</text>
  <text x="264" y="354" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Plafond de crédit</text>
  <text x="484" y="348" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="368" width="260" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="383" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">⠿</text>
  <text x="264" y="383" fill="#e2e8f0" fontSize="9" fontFamily="ui-monospace, monospace">UPDATED_AT</text>
  <text x="264" y="396" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Modifié le</text>
  <rect x="394" y="378" width="72" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="430.0" y="389.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">lecture seule</text>
  <text x="484" y="390" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="240" y="412" width="140" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="310.0" y="426.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une colonne</text>
  <rect x="516" y="158" width="564" height="376" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="530" y="178" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">≋  STATUS</text>
  <rect x="530" y="188" width="53" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="556.5" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">General</text>
  <rect x="587" y="188" width="53" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="613.5" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Display</text>
  <rect x="644" y="188" width="48" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="668.0" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Filter</text>
  <rect x="696" y="188" width="43" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="717.5" y="201.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rules</text>
  <rect x="743" y="188" width="38" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="762.0" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Edit</text>
  <rect x="785" y="188" width="58" height="20" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="814.0" y="201.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Defaults</text>
  <text x="530" y="226" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE CHAMP</text>
  <rect x="530" y="232" width="536" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="540" y="247" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">LOOKUP</text>
  <text x="587.312" y="247" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">A list read from a table</text>
  <text x="1054" y="247" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="530" y="268" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Ce qu’est le champ : texte libre, liste, case oui / non… Vide, celui du dictionnaire.</text>
  <text x="887.288" y="268" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">plus</text>
  <text x="530" y="290" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIST FROM A TABLE</text>
  <rect x="530" y="296" width="536" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="540" y="311" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">customer_status</text>
  <text x="1054" y="311" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <rect x="530" y="324" width="197" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="628.5" y="337.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">☰ Nouvelle liste depuis une table…</text>
  <text x="530" y="356" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Ce qu’utilise le type de champ : la liste, la règle de numérotation, la valeur qui vaut oui.</text>
  <text x="895.856" y="356" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">plus</text>
  <text x="530" y="378" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AUTRE TYPE SI</text>
  <rect x="530" y="384" width="50" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="555.0" y="396.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ ajouter</text>
  <text x="530" y="420" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CODE SEUL</text>
  <rect x="530" y="431" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="547" y="440" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">désactivé</text>
  <text x="530" y="464" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALEURS PASSÉES À LA LISTE</text>
  <rect x="530" y="470" width="50" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="555.0" y="482.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ ajouter</text>
  <line x1="240" y1="548" x2="1080" y2="548" stroke="#1f2937" strokeWidth="1"/>
  <rect x="979" y="558" width="101" height="22" rx="5" fill="url(#svcol-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1029.5" y="572.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">💾 Enregistrer</text>
  <rect x="898" y="558" width="73" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="934.5" y="572.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Annuler</text>
  <rect x="20" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nommé par son libellé</text>
  <text x="30" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">puis application · identifiant</text>
  <line x1="200" y1="47.0" x2="240" y2="42" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Repères utiles</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">clé, filtre, nature, lecture seule…</text>
  <line x1="200" y1="157.0" x2="440" y2="260" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter une colonne</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">⠿ pour déplacer, ✕ pour retirer</text>
  <line x1="200" y1="397.0" x2="310" y2="422" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six onglets</text>
  <text x="1135" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Rules porte la nature du champ</text>
  <line x1="1125" y1="137.0" x2="717.5" y2="188" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Type de champ</text>
  <text x="1135" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un choix en mots simples</text>
  <line x1="1125" y1="227.0" x2="1050" y2="243" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le seul champ utile</text>
  <text x="1135" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nommé selon la nature</text>
  <line x1="1125" y1="307.0" x2="1050" y2="305" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nouvelle liste depuis une table…</text>
  <text x="1135" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">requête et liste d'un coup</text>
  <line x1="1125" y1="377.0" x2="746" y2="332" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
  <rect x="1125" y="440" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1135" y="455" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aide courte · plus</text>
  <text x="1135" y="468" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le texte long derrière plus</text>
  <line x1="1125" y1="457.0" x2="903.856" y2="357" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svcol-arrow)"/>
</svg>

La liste affiche une ligne par colonne avec ses repères — clé, filtre, nature du champ, lecture seule… ; un clic sur une ligne ouvre ses réglages à côté de la liste, en six onglets. Chaque champ porte une phrase d'aide courte ; **plus** ouvre l'explication complète.

| Onglet | Contenu |
|---|---|
| **General** | **Colonne**, **Élément du dictionnaire**, **Clé**, **Donnée sensible**, **Table liée** (la table liée un à un dans laquelle la colonne s'écrit). |
| **Display** | **Libellé**, **Masquée**, **Dans la fiche seulement**, **Format**, **Alignement**, **Largeur**, **Retour à la ligne**, **Paramètres du service dans**, **Sur un téléphone**, **Largeur dans le formulaire**, **Lien qui exécute**. |
| **Filter** | **Filtre**, **Période affichée au départ**, **Restreint par**, **Affichée seulement si**. |
| **Rules** | **Type de champ**, le champ propre à cette nature, **Autre type si** — et, pour une liste lue dans une table, **Code seul**, **Valeurs passées à la liste**, **Remplit d’autres champs**. |
| **Edit** | **Obligatoire**, **Obligatoire seulement si**, **Lecture seule**, **Lecture seule si**, **Lecture seule à l’ajout**, **Lecture seule à la modification**, **Cadrer à l’enregistrement**, **Cadrer comme l’élément de**. |
| **Defaults** | **Valeur par défaut**, **Valeur imposée si**, **Enregistrée seulement si**. |

Un réglage en liste (une condition, un filtre en cascade) s'ouvre dans le même panneau ; le fil d'Ariane en haut ramène à la colonne.

---

## Champ par champ

Chaque colonne porte les mêmes réglages. Ils sont décrits ci-dessous par finalité.

### Identité

| Champ | Notes |
|---|---|
| **Colonne** | La colonne du résultat à laquelle s'appliquent ces réglages. Correspondance insensible à la casse avec les colonnes de la requête de lecture. Mise en MAJUSCULES à l'enregistrement. |
| **Élément du dictionnaire** | L'entrée du dictionnaire qui donne à la colonne son libellé, son format et sa liste. *(par défaut)* prend le nom de la colonne comme clé. |
| **Donnée sensible** | Indique si la colonne porte une donnée sensible, pour l'assistant IA : elle est écartée de ce que l'assistant reçoit quand l'installation masque les données sensibles. Trois choix : *(par défaut)* suit l'entrée du dictionnaire de la colonne, *oui* marque la colonne, *non* l'exempte même si son entrée est marquée. Voir [Données sensibles](../../ai-data-sent.md#sensitive). |

Le dictionnaire est le vocabulaire partagé de Liberty — une entrée définit une fois le libellé, le format, la nature et la liste d'un champ ; chaque écran qui a une colonne de ce nom en hérite. Voir [Concepts → Dictionnaire](../../dictionary.md).

### Affichage dans la grille

| Champ | Notes |
|---|---|
| **Libellé** | Le titre de l'en-tête de grille et le libellé du champ dans la fiche. À défaut, le libellé du dictionnaire, puis le nom de la colonne. |
| **Masquée** | La colonne est masquée à l'ouverture, dans la grille comme dans la fiche. L'opérateur peut l'afficher depuis le menu *Colonnes* de la grille. |
| **Dans la fiche seulement** | La colonne est absente de la grille à l'ouverture, mais affichée et modifiable dans son onglet de la fiche — pour un détail qui encombrerait la liste (une ligne d'adresse, les paramètres d'un appel). Le menu *Colonnes* de la grille la propose toujours. |
| **Retour à la ligne** | Un texte long passe à la ligne dans la grille au lieu d'être tronqué. |
| **Largeur** | Largeur fixe de la colonne en pixels. Vide : ajustée au contenu. L'utilisateur peut toujours la redimensionner à la main — voir [Largeur des colonnes](../../saved-views.md#widths). |
| **Alignement** | À gauche, à droite ou centré. Vide : selon le type de valeur (nombres à droite, texte à gauche). |
| **Format** | La façon d'afficher la valeur — date, nombre, oui / non, devise… Remplace le format du dictionnaire. Vaut pour la cellule de grille comme pour le champ de la fiche. |
| **Long Text**, **Name = value list** | Deux formats à connaître. *Long Text* se saisit dans une zone multiligne, dans la fiche comme dans le mode édition de la grille, et conserve ses retours à la ligne. *Name = value list* présente un texte de lignes `nom = valeur` sous forme de champs dans la fiche (ajout, retrait, **En texte** / **En champs**) ; avec **Paramètres du service dans**, il devient le formulaire de l'appel désigné par une autre colonne — voir [Les paramètres d'un appel](#params-of). |
| **XML text**, **Code or log text** | Les formats `xml` et `code`, pour un texte long qui se lit comme du code — un document UBL, un journal. La fiche l'affiche dans l'éditeur de code, avec les numéros de ligne et, pour le XML, sa coloration ; en lecture seule, un XML est mis en forme à raison d'un élément par ligne. **Copier** et **Télécharger** se trouvent au-dessus — le fichier porte la clé de l'enregistrement et le nom de la colonne (`8001_RM_00001_ubl.xml`) ; c'est le texte stocké, et non sa mise en forme, qui est copié, téléchargé et enregistré. Le champ reste modifiable quand l'écran l'enregistre. |
| **Aide** | Une ligne courte affichée sous le champ dans la fiche : ce qu'il faut saisir, ce que la valeur change. Elle tient sur une ligne, tronquée : le texte entier apparaît au survol et se déplie d'un clic. Vide : l'aide de l'élément du dictionnaire. le bloc **Dans les autres langues**, sous les champs de l'onglet, la donne dans les autres langues. |
| **Affiché dessous** | Une autre colonne de la ligne, affichée sous la valeur dans la grille, en plus petit et en gris — un libellé et son aide, un nom et son code. |
| **Couleur depuis** | Une colonne de la ligne qui donne sa couleur à la valeur (`neutral`, `blue`, `green`, `red`, `orange`, `purple`, `yellow`) : la valeur s'affiche en étiquette de cette couleur — un état déjà évalué par la requête. Vide : texte simple, ou les couleurs de la liste de la colonne. |
| **Plusieurs valeurs en étiquettes** | La valeur en contient plusieurs, séparées par des virgules (`global, crm`) : chacune s'affiche en étiquette. |
| **Sur un téléphone** | La place de la colonne sur une carte, quand la grille devient une liste de cartes : `title` la met dans le titre de la carte, `show` lui donne toujours une ligne, `hide` ne l'affiche jamais. Vide : la grille décide. Voir [Téléphone et tablette](../../mobile.md#card-setting). |

### Nature du champ \{#kind\}

**Type de champ** (onglet Rules) dit ce qu'est le champ, en mots simples, avec son code à côté. *(par défaut)* reprend celle du dictionnaire — la ligne sous le champ l'indique (*What the dictionary says for this item: ENUM (PERIOD_STATUS)*).

| Nature du champ | Code | Dans la fiche | Le champ qu'elle demande |
|---|---|---|---|
| *A yes / no box* | `BOOLEAN` | Une case à cocher, avec **Oui** ou **Non** à côté dans la fiche. | **Value that means yes** (`Y`, `1`, `true`…), et **Valeur pour non**. |
| *A fixed list of values* | `ENUM` | Une liste déroulante des valeurs de la liste. | **List of values** — une énumération du dictionnaire. |
| *A list read from a table* | `LOOKUP` | Une liste des lignes de la table, avec recherche. | **List from a table** — un lookup du dictionnaire, ou un nouveau créé d'ici : voir [plus bas](#list-from-table). |
| *A number given automatically* | `SEQUENCE` | Renseigné par le serveur à l'insertion. | **Numbering rule** — une séquence du dictionnaire. |
| *The signed-in user* | `LOGIN` | Renseigné avec le nom de l'utilisateur. | — |
| *Today's date* | `SYSDATE` | Renseigné avec la date du jour. | — |
| *A password (hidden, stored encrypted)* | `PASSWORD` | Chiffré à l'écriture. | — |
| *A database of this installation* | `POOL` | Une liste déroulante des pools. | **Only the databases of** — vide, tous les pools sont proposés. |
| *Free text; left empty, it takes its default value* | `DEFAULT` | Saisie libre. | — (la **Valeur par défaut** de l'onglet Defaults). |
| *Free text, whatever the dictionary says* | `DISABLED` | Saisie libre : annule, pour cet écran, la nature donnée par le dictionnaire. | — |

Seul le champ utile à la nature choisie s'affiche, sous le nom de ce qu'il représente pour elle. L'effet de chaque nature sur les écritures est décrit dans [Dictionnaire → Natures de champ](../../dictionary.md#rules).

Une liste — fixe ou lue dans une table — ajoute ces réglages :

| Champ | Notes |
|---|---|
| **Code seul** | Affiche le code seul dans la grille, sans sa description. |
| **Affiché comme** | La liste en **une seule** colonne de grille au lieu de deux (la colonne du code et celle du libellé), comme l'explorateur de données présente un champ codé : *both* — le code et son libellé ensemble (`RI · Facture`) —, *label* ou *code*. Vide : les deux colonnes. Le filtrage, le tri et l'export portent sur le texte affiché ; la saisie choisit toujours un code. |
| **Valeurs passées à la liste** | Des valeurs de l'enregistrement qui restreignent la requête de la liste — par exemple l'application de la ligne, pour ne proposer que les rôles de cette application. Une valeur peut venir d'une colonne absente de la fiche (la clé masquée de l'enregistrement) : elle est lue dans l'enregistrement, les valeurs saisies dans la fiche prenant le dessus. Voir [Liaison des paramètres](../queries/parameter-binding.md). |
| **Remplit d’autres champs** | Au choix d'une ligne, recopie des colonnes de cette ligne dans d'autres champs de l'enregistrement. |

Une valeur de la liste peut porter une couleur, définie dans le dictionnaire (**Couleur** sur une valeur d'énumération, **Colonne de la couleur** sur une liste lue dans une table) : la colonne de libellé de la grille et la fiche en lecture seule l'affichent alors en étiquette de couleur — voir [Dictionnaire → Énumérations](../../dictionary.md#enums).

**Autre type si** donne au champ une autre nature — une autre liste, une autre énumération, une case oui / non — tant qu'une autre colonne a une valeur donnée. Voir [Conditions de formulaire](../../form-conditions.md).

### Une liste lue dans une table, d'un seul geste \{#list-from-table\}

Quand la liste n'existe pas encore, **Nouvelle liste depuis une table…**, sous **List from a table**, la crée sans quitter la colonne. La fenêtre *Nouveau lookup* demande :

| Champ | Notes |
|---|---|
| **Table** | Une table de la base de l'écran. |
| **Colonne valeur** | Le code stocké sur la ligne. |
| **Colonne libellé** | La description affichée à l'utilisateur. |
| **Clause WHERE optionnelle** | Écrite sans le mot-clé. |
| **Nom de la requête**, **Identifiant**, **Description** | Déduits de la table ; modifiables. |
| **SQL généré — modifiable** | La requête, telle qu'elle sera enregistrée. |

**Enregistrer** ajoute la requête aux requêtes de liste de l'application et la liste à son dictionnaire — deux objets nouveaux, rien d'existant n'est modifié —, recharge la configuration et sélectionne la nouvelle liste dans la colonne.

### Une colonne qui contient plusieurs codes \{#multiple\}

Une colonne de liste peut contenir plusieurs codes dans une même valeur (`errorTech,terminal`) — les statuts visés par une règle, les pages ouvertes à un rôle. Réglages de l'onglet Rules :

| Champ | Notes |
|---|---|
| **Plusieurs codes** | La grille affiche une étiquette par code, avec son libellé et sa couleur ; la fiche propose une liste où en cocher plusieurs. La valeur est réécrite avec les codes dans l'ordre où ils ont été cochés. |
| **Séparateur** | Le séparateur des codes dans la valeur — une virgule par défaut. |
| **En cartes à cocher** | Dans la fiche, les choix en cartes plutôt qu'en liste : une carte par choix avec sa case, « n sur m cochés » et **Tous** / **Aucun** par groupe — à la manière d'un éditeur d'accès qui attribue des pages. |
| **Cartes groupées par** | Une colonne des lignes de la liste dont les valeurs donnent le titre des groupes de cartes (le menu d'une page, la vue d'une action). |
| **Aide de la carte** | Une colonne des lignes de la liste affichée sous le libellé de chaque carte — ce qu'apporte le choix. |

**Séparateur** et **En cartes à cocher** apparaissent une fois **Plusieurs codes** coché ; **Cartes groupées par** et **Aide de la carte** une fois **En cartes à cocher** coché.

### Les paramètres d'un appel \{#params-of\}

Une colonne au format *Name = value list* peut contenir les valeurs d'un appel désigné par une autre colonne de l'enregistrement. **Paramètres du service dans** (onglet Display) indique cette autre colonne ; sa valeur détermine les champs présentés par la fiche :

<svg viewBox="0 0 1200 330" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="pof-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="pof-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="pof-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="pof-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="280" rx="14" fill="url(#pof-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Intégration</text>
  <line x1="220" y1="56" x2="980" y2="56" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVICE</text>
  <rect x="240" y="86" width="260" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="101.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">invoice_entry  ▾</text>
  <text x="520" y="78" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALEURS ENVOYÉES</text>
  <rect x="520" y="86" width="440" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="101.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Insérer une valeur dans « Client »…  ▾</text>
  <rect x="510" y="114" width="450" height="150" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="520" y="134" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Client ∗</text>
  <rect x="520" y="140" width="200" height="24" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="620.0" y="155.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">&#123;customer&#125;</text>
  <text x="740" y="134" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Société ∗</text>
  <rect x="740" y="140" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="155.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">&#123;company&#125;</text>
  <text x="520" y="196" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Remarque</text>
  <rect x="520" y="202" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="530" y="217.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">Facture &#123;number&#125;</text>
  <text x="740" y="196" fill="#94a3b8" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes · AG</text>
  <rect x="740" y="202" width="200" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="750" y="217.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">&#123;line_amount&#125;</text>
  <text x="520" y="256" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Rôle de l'entrée sous chaque champ · En texte</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres du service dans</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la colonne qui nomme l'appel</text>
  <line x1="200" y1="99.0" x2="240" y2="98" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un champ par entrée</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">obligatoires marquées</text>
  <line x1="200" y1="187.0" x2="520" y2="140" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Insérer une valeur</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans le dernier champ saisi</text>
  <line x1="1000" y1="137.0" x2="960" y2="98" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
  <rect x="1000" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une entrée liste</text>
  <text x="1010" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un champ par champ de ligne</text>
  <line x1="1000" y1="217.0" x2="920" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#pof-arrow)"/>
</svg>

| L'autre colonne contient | La fiche présente |
|---|---|
| Un point d'accès du connecteur de l'écran (`invoice_entry`) | Un champ libellé par paramètre de ce point d'accès, avec son aide et une liste pour ses choix. |
| Un point d'accès d'un autre connecteur API, écrit `connecteur.point_d_acces` (`ais_connection.jde_invoice_entry`) | La même chose pour le point d'accès de cet autre connecteur : l'enregistrement d'une application désigne alors l'appel effectué par un autre connecteur. |
| Un [service](../services.md) (son identifiant) | Un champ par entrée du service, son rôle indiqué dessous, les entrées obligatoires marquées `*`. Une entrée liste donne un champ par champ de ses lignes, écrit `NOM.CHAMP`. |

Tant que l'autre colonne est vide, le champ affiche *Choisissez d'abord le point d'accès : ses paramètres s'affichent ici.* ; un nom qui ne correspond ni à un point d'accès ni à un service donne des lignes `nom = valeur` libres. **En texte** affiche les lignes elles-mêmes.

### Des noms à insérer dans un texte \{#insert-names\}

**Noms à insérer** (onglet Rules) sert à un texte rédigé maintenant et complété plus tard — un message qui contient `{doc}` et `{status}`. Le réglage désigne une liste du dictionnaire :

- **une énumération** — ses valeurs proposées en clair, dans la langue de l'utilisateur, le nom à côté de chacune ;
- **un lookup** (une liste lue dans une table) — les lignes de sa requête.

Un sélecteur *Insérer un nom…* s'affiche sous le champ, et le nom choisi est inséré entre accolades à la position du curseur.

Sur une colonne *Name = value list* qui présente les paramètres d'un appel, un seul sélecteur sert tous les champs : *Cliquez un champ, puis insérez une valeur…*, puis *Insérer une valeur dans « Client »…* dès qu'un champ a été saisi — le nom choisi est inséré entre accolades à la position du curseur de ce champ. Une application renseigne ainsi ces champs avec les valeurs de ses propres enregistrements, chacune désignée en clair plutôt que par une variable à retenir.

### Saisie

| Champ | Notes |
|---|---|
| **Obligatoire** | Le champ porte un astérisque et **Enregistrer** reste bloqué tant qu'il est vide. |
| **Lecture seule** | L'opérateur voit la valeur sans pouvoir la modifier. |
| **Lecture seule à l’ajout** / **Lecture seule à la modification** | Lecture seule uniquement à l'ajout d'un enregistrement, ou uniquement une fois celui-ci créé — le second pour les clés qui ne doivent plus changer. |
| **Obligatoire seulement si** / **Lecture seule si** | Obligatoire ou en lecture seule uniquement tant que des conditions sur d'autres champs sont remplies. Un champ obligatoire ne bloque l'enregistrement que s'il est visible. |
| **Cadrer à l’enregistrement** | Le cadrage de la valeur écrite, pour les codes stockés cadrés à droite. Vide : comme le dit le dictionnaire. |
| **Cadrer comme l’élément de** | La colonne qui désigne l'élément du dictionnaire dont cette valeur suit le cadrage et la largeur. |

### Valeurs par défaut

| Champ | Notes |
|---|---|
| **Valeur par défaut** | La valeur de départ d'un nouvel enregistrement. |
| **Valeur imposée si** | Une valeur imposée (et verrouillée, sauf si **Verrouillée** est décoché) tant qu'une autre colonne a une valeur donnée. |
| **Enregistrée seulement si** | La colonne n'est enregistrée que tant que la condition est remplie ; sinon elle est enregistrée vide. |

### Clé

| Champ | Notes |
|---|---|
| **Clé** | Cette colonne identifie l'enregistrement, seule ou avec les autres colonnes clés. Elle pilote :<br/>– la correspondance mise à jour-ou-insertion de l'import Excel ;<br/>– en ajout, une colonne clé présente une saisie libre au lieu de sa liste (une nouvelle clé se saisit, elle ne se choisit pas) ;<br/>– la liaison `:NAME_ORIGINAL` de la requête `_put` (la convention de l'Assistant CRUD). |

Une clé n'est pas verrouillée d'office à la modification : cocher **Lecture seule à la modification** (onglet Edit) sur les colonnes clés qui ne doivent plus changer une fois l'enregistrement créé. Marquer chaque colonne qui identifie un enregistrement de façon unique. Les clés multi-colonnes sont prises en charge — cocher **Clé** sur chacune. Quand **Colonnes clés** de l'écran est vide (le cas habituel), ce sont les colonnes marquées **Clé** qui servent.

### Filtrage

| Champ | Notes |
|---|---|
| **Filtre** | Si le lecteur filtre sur cette colonne, et où — trois choix côte à côte : *No filter* ; *In the filters*, un champ du panneau **Filtres avancés**, ouvert à la demande ; *At the top*, sur la ligne au-dessus de la liste, toujours visible — pour les quelques choix que le lecteur fait en premier (voir [Les choix en haut](#choices-at-the-top)). Chaque champ a son [opérateur](#operators). Une colonne de date (format `date`, `datetime`, `timestamp`, ou type date dans la base) se filtre par une [période](#period) ; placée en haut, elle rejoint la [période en haut](#period-at-the-top) de l'écran. |
| **Période affichée au départ** | Sur une colonne de date avec **Filtre**, la période proposée à l'ouverture de l'écran : aujourd'hui, hier, 7 ou 30 derniers jours, ce mois-ci ou le mois dernier, ce trimestre, cette année ou l'année dernière, 12 derniers mois. Vide ou *all* : aucune période, toutes les lignes. Le premier chargement automatique de l'écran l'applique déjà. |
| **Restreint par** | Filtre en cascade — restreint les choix de cette colonne selon la valeur d'un autre filtre : **Filtre** (l'autre filtre) et **Comparé à** (la colonne de cette liste comparée à la valeur de ce filtre). |
| **Affichée seulement si** | Dans la grille, masque la colonne quand un filtre prend une valeur hors de la condition ; dans la fiche, n'affiche le champ que tant que les valeurs du formulaire remplissent la condition. |

Les conditions sont détaillées dans [Conditions de formulaire](../../form-conditions.md), avec des exemples dans [Champs conditionnels](./conditional-fields.md).

### Une colonne typique

Pour une colonne `STATUS` sur un écran clients, les réglages sont habituellement :

| Champ | Valeur |
|---|---|
| **Colonne** | `STATUS` |
| **Élément du dictionnaire** | *(par défaut)* — prend `STATUS` comme clé |
| **Libellé**, **Format** | vides — hérités du dictionnaire |
| **Type de champ** | *A fixed list of values* |
| **List of values** | `STATUS_CODES` (une énumération du dictionnaire) |
| **Valeur par défaut** | `OPEN` |
| **Obligatoire** | ✓ |
| **Filtre** | *In the filters* |

La fiche présente alors une liste déroulante (alimentée par l'énumération `STATUS_CODES`), les nouveaux enregistrements partent de `OPEN`, une valeur est exigée et la grille gagne un filtre.

---

## Hériter du dictionnaire

Le comportement par défaut — quand la plupart des champs sont vides — est d'**hériter du dictionnaire**. La chaîne :

| Réglage de la colonne | Vide → repris de |
|---|---|
| **Libellé** | le libellé de l'entrée, puis le nom de la colonne |
| **Format** | le format de l'entrée, puis le type de la valeur |
| **Type de champ** et sa liste | la nature et la liste de l'entrée |

Une colonne nommée `USR_ID` sur un écran lit donc automatiquement son libellé, son format, sa nature et sa liste dans l'entrée de dictionnaire `USR_ID` (ou celle choisie dans **Élément du dictionnaire**). L'écran ne surcharge que quand **cet** écran a besoin d'un comportement différent du reste.

La liste des colonnes est donc majoritairement **vide** pour les installations bien dictionnarisées — des entrées n'apparaissent que quand il y a quelque chose à surcharger.

---

## Filtrage et filtres en cascade

Une colonne dont le **Filtre** vaut *In the filters* reçoit un champ dans le panneau **Filtres avancés** de la grille ; *At the top* la place sur la ligne au-dessus de la liste (voir [Au-dessus de la liste](#above-the-list)). L'utilisateur choisit une valeur et un opérateur, transmis ensemble à l'exécution : le serveur les applique aux lignes de la requête de lecture, qui n'a besoin d'aucun paramètre pour eux.

### Opérateurs \{#operators\}

Chaque champ de filtre commence par son opérateur — un petit bouton devant la valeur, qui ouvre la liste des opérateurs :

| Le champ | Opérateurs |
|---|---|
| Un texte | *contient*, *égal à*, *différent de*, *commence par*, *finit par*, *est vide*, *n'est pas vide*. |
| Une liste de valeurs (fixe ou lue dans une table) | *inclure*, *exclure*, *est vide*, *n'est pas vide*. |

*Est vide* et *n'est pas vide* se passent de valeur : ils testent seulement la présence d'une valeur dans la colonne. Un texte fait d'espaces compte comme vide, une date JD Edwards à 0 aussi. *Différent de* et *exclure* conservent les lignes sans aucune valeur.

Sur un écran qui lit un point d'accès, un *égal à* accepte plusieurs valeurs séparées par des virgules (`a,b`) : une ligne est retenue si elle porte l'une d'elles — c'est ce qu'envoie un [groupe compté](#counted-groups). Sur une colonne à plusieurs valeurs (**Plusieurs valeurs en étiquettes**, **Plusieurs codes**), chacune de ses valeurs est comparée.

### Une période sur une colonne de date \{#period\}

Sur une colonne de date, le panneau de filtres présente une période et non une date unique : le même sélecteur que sur les tableaux de bord, avec ses préréglages (*Aujourd'hui*, *Hier*, *7 derniers jours*, *30 derniers jours*, *Ce mois-ci*, *Mois dernier*, *Ce trimestre*, *Cette année*, *Année dernière*, *12 derniers mois*, *Toutes les dates*) et un calendrier sur deux mois pour une période libre. L'exécution transmet les deux bornes sous la forme `<COL>_from` et `<COL>_to`, et le serveur borne lui-même la colonne : la requête de lecture n'a besoin d'aucun paramètre pour elles. Une période qui se termine sur un jour conserve toutes les lignes de ce jour, quelle que soit leur heure.

Un lien ou une navigation qui transmet une date à une colonne de date ouvre l'écran sur ce seul jour ; un lien peut aussi donner une période entière — voir [Liens qui ouvrent l'écran](#links).

### Filtres en cascade

Les **filtres en cascade** restreignent les options d'un filtre selon un autre. Le cas classique : une liste déroulante *Rôle* qui n'affiche que les rôles pour l'*Application* actuellement sélectionnée :

| Champ | Valeur sur `ROLE_ID` |
|---|---|
| **Type de champ** | *A list read from a table* |
| **List from a table** | `get_roles` |
| **Filtre** | *In the filters* |
| **Restreint par → Filtre** | `APPS_ID` (le filtre parent) |
| **Restreint par → Comparé à** | `APP_ID` (la colonne de la requête de la liste comparée à la valeur du filtre parent) |

Quand l'utilisateur choisit une application, la recherche de rôles se réexécute avec l'identifiant d'application lié — l'utilisateur ne voit que les rôles de cette application.

---

## Au-dessus de la liste \{#above-the-list\}

Un écran peut placer au-dessus de sa liste ce que le lecteur choisit en premier, à l'écart des **Filtres avancés** : une période, quelques choix, des pastilles qui comptent les lignes par groupe et une liste de valeurs à côté des lignes. Tout se règle dans l'onglet **Grille → Vues** du Concepteur d'écran, sauf le *At the top* propre à une colonne.

<svg viewBox="0 0 1320 434" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="cabv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="cabv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="cabv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="cabv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="394" rx="14" fill="url(#cabv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les factures de la société, émises et reçues, avec leur statut.</text>
  <rect x="240" y="80" width="236" height="26" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="252" y="97" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">▦</text>
  <text x="268" y="97" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">3 nov. – 2 déc. 2026</text>
  <text x="388" y="97" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Modifiée ▾</text>
  <rect x="490" y="81" width="155" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="512.5" y="96.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous</text>
  <rect x="536" y="82" width="53" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="562.5" y="96.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Émises</text>
  <line x1="590" y1="86" x2="590" y2="100" stroke="#334155" strokeWidth="1"/>
  <text x="617.5" y="96.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Reçues</text>
  <rect x="657" y="82" width="130" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="667" y="96.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Société ▾</text>
  <rect x="801" y="88" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M803.5,93.5 L805.8,95.8 L809.8,91" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="818" y="97" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Non soldées seulement</text>
  <rect x="240" y="118" width="119" height="24" rx="6" fill="rgba(255,69,58,0.14)" stroke="#f87171" strokeWidth="1"/>
  <circle cx="251" cy="130" r="3.5" fill="#f87171"/>
  <text x="260" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">À corriger</text>
  <text x="331" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">26</text>
  <line x1="337" y1="122" x2="337" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M344.5,128 L348,132 L351.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <rect x="367" y="118" width="151" height="24" rx="6" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <circle cx="378" cy="130" r="3.5" fill="#fb923c"/>
  <text x="387" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Décision attendue</text>
  <text x="490" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <line x1="496" y1="122" x2="496" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M503.5,128 L507,132 L510.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <rect x="526" y="118" width="135" height="24" rx="6" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <circle cx="537" cy="130" r="3.5" fill="#4a9eff"/>
  <text x="546" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">En traitement</text>
  <text x="633" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">46</text>
  <line x1="639" y1="122" x2="639" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M646.5,128 L650,132 L653.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <rect x="669" y="118" width="114" height="24" rx="6" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <circle cx="680" cy="130" r="3.5" fill="#4ade80"/>
  <text x="689" y="133.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Terminées</text>
  <text x="755" y="133.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">96</text>
  <line x1="761" y1="122" x2="761" y2="138" stroke="#334155" strokeWidth="1"/>
  <path d="M768.5,128 L772,132 L775.5,128" fill="none" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="797" y="133.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Tout afficher</text>
  <rect x="240" y="152" width="840" height="26" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="169" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">›  Filtres avancés (1)</text>
  <rect x="240" y="192" width="190" height="204" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="200" width="174" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="215" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tous</text>
  <text x="414" y="215" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">168</text>
  <text x="254" y="240" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VENTES</text>
  <text x="254" y="258" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Magasins</text>
  <text x="414" y="258" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">74 · 3 écarts</text>
  <text x="254" y="280" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Centrale</text>
  <text x="414" y="280" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">52</text>
  <text x="254" y="302" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Export</text>
  <text x="414" y="302" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">18</text>
  <text x="254" y="330" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACHATS</text>
  <text x="254" y="348" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Fournisseurs</text>
  <text x="414" y="348" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">20</text>
  <text x="254" y="370" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Services</text>
  <text x="414" y="370" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <rect x="442" y="192" width="638" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="522" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="652" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="822" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <text x="942" y="209.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODIFIÉE</text>
  <rect x="442" y="224" width="638" height="30" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8001</text>
  <text x="522" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="652" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="822" y="231.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="242.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À corriger</text>
  <text x="942" y="242.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Aujourd'hui</text>
  <rect x="442" y="258" width="638" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8002</text>
  <text x="522" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RM · Avoir</text>
  <text x="652" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="822" y="265.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="276.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À corriger</text>
  <text x="942" y="276.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Hier</text>
  <rect x="442" y="292" width="638" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8005</text>
  <text x="522" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="652" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="822" y="299.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="310.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À corriger</text>
  <text x="942" y="310.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">28/11/2026</text>
  <rect x="442" y="326" width="638" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="452" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">8011</text>
  <text x="522" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI · Facture</text>
  <text x="652" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="822" y="333.0" width="65" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="854.5" y="344.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À corriger</text>
  <text x="942" y="344.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">27/11/2026</text>
  <text x="652" y="250" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="652" y="284" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">00001</text>
  <text x="452" y="374" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">4 lignes · 38 ms</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période en haut</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un sélecteur, sa date au choix</text>
  <line x1="200" y1="87.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="20" y="122" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="137" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupes comptés</text>
  <text x="30" y="150" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic filtre, la flèche coche</text>
  <line x1="200" y1="139.0" x2="240" y2="130" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Filtres avancés</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les colonnes In the filters</text>
  <line x1="200" y1="197.0" x2="240" y2="165" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liste à côté des lignes</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une valeur par ligne, son nombre</text>
  <line x1="200" y1="297.0" x2="240" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Liste fixe en haut</text>
  <text x="1130" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sept valeurs au plus : segments</text>
  <line x1="1120" y1="57.0" x2="600" y2="82" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Choix en haut</text>
  <text x="1130" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une liste, une case oui / non</text>
  <line x1="1120" y1="113.0" x2="870" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="240" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="255" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Shown as : both</text>
  <text x="1130" y="268" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le code et son libellé, une colonne</text>
  <line x1="1120" y1="257.0" x2="562" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Affiché dessous</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une autre colonne, en plus petit</text>
  <line x1="1120" y1="317.0" x2="692" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
  <rect x="1120" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Couleur de la valeur</text>
  <text x="1130" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">de la liste ou d'une colonne</text>
  <line x1="1120" y1="377.0" x2="882" y2="276" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#cabv-arrow)"/>
</svg>

### La période en haut \{#period-at-the-top\}

**Période en haut** désigne les colonnes de date auxquelles s'applique la période de l'écran. Un seul sélecteur de période — préréglages et calendrier — s'affiche alors au-dessus des filtres, au lieu d'une période par colonne dans le panneau ; avec plusieurs colonnes, il propose aussi la date sur laquelle porte la période (la date du document, celle de la dernière modification…), la première colonne citée étant retenue par défaut. Chaque colonne citée doit être une colonne de date dotée d'un filtre ; elle quitte le panneau de filtres, et la période d'ouverture est son propre **Période affichée au départ**. Une colonne de date dont le **Filtre** vaut *At the top* rejoint ce même sélecteur.

Sur un écran qui se charge à l'ouverture (**Charger à l’ouverture**), choisir une période ou la date sur laquelle elle porte relit aussitôt la liste, sans clic sur **Exécuter**.

### Les choix en haut \{#choices-at-the-top\}

**Choix en haut** désigne ce qui prend place sur la ligne de la période, dans cet ordre : des paramètres de la requête de lecture ou du point d'accès (un sens, un choix oui / non) et des colonnes de filtre. Les colonnes dont le **Filtre** vaut *At the top* viennent ensuite.

| Élément affiché | Présentation |
|---|---|
| Un paramètre qui porte le nom d'un élément du dictionnaire | Ce que dit l'élément, dans la langue du lecteur : son libellé, avec une case oui / non pour *A yes / no box*, une liste déroulante de ses valeurs pour *A fixed list of values*, une liste avec recherche de ses valeurs et de leurs libellés pour *A list read from a table*. |
| Un autre paramètre | Son champ de saisie habituel. |
| Une colonne de filtre à liste fixe de sept valeurs au plus | Une rangée de segments — *Tous*, puis chaque valeur par son libellé : un clic filtre sur elle. |
| Toute autre colonne de filtre | Son champ de filtre, avec son opérateur. |

Sur un écran qui se charge à l'ouverture, un choix fait à cet endroit relit aussitôt la liste.

### Les groupes comptés \{#counted-groups\}

**Groupes comptés** présente les valeurs d'une colonne de filtre réunies en quelques groupes, chacun sous forme de pastille avec son nombre — des statuts en *À corriger 26 · En traitement 46 · Terminées 96*. Un clic sur une pastille filtre la liste sur les valeurs du groupe ; sa flèche les déplie, chacune avec son nombre et une case à cocher, et **Tout afficher** annule le choix. Les valeurs cochées sont transmises ensemble à la colonne de filtre, séparées par des virgules.

| Champ | Notes |
|---|---|
| **Colonne filtrée** | La colonne de filtre qui reçoit les valeurs cochées. Elle quitte le panneau de filtres. |
| **Groupes et décomptes** | Une requête de lecture — ou un point d'accès qui renvoie des lignes — qui donne une ligne par valeur, dans l'ordre des pastilles : `GROUP` (l'identifiant du groupe), `GROUP_LABEL`, `TONE` (la couleur de la pastille : `neutral`, `blue`, `green`, `red`, `orange`, `purple`, `yellow`), `VALUE`, `LABEL`, `COUNT`. |
| **Application de la requête** | L'application qui porte cette requête ; vide pour celle de l'écran. |

Les nombres sont lus avec la période, les choix et les filtres de l'écran, la colonne filtrée exceptée : chaque nombre indique combien de lignes une coche ferait apparaître. Sur un écran qui lit un point d'accès, une période que le point d'accès reçoit en paramètres est appliquée par son serveur.

### Une liste à côté des lignes \{#side\}

**Liste à côté des lignes** affiche, à gauche de la liste, les valeurs d'une colonne de filtre réparties en groupes, chaque valeur sur une ligne avec son libellé, son nombre et une courte note (*74 · 3 écarts*) : un clic affiche les lignes qui portent cette valeur, **Tous** les affiche toutes — pour consulter une référence par thème. Ses champs sont ceux des groupes comptés ; sa requête renvoie les mêmes colonnes, sans `TONE`, plus `NOTE`, affichée à côté du nombre. Sur une colonne à plusieurs valeurs (**Plusieurs valeurs en étiquettes**), une ligne est comptée sous chacune d'elles.

### Liens qui ouvrent l'écran \{#links\}

Un lien qui ouvre un écran (`/screen/<app>/<screen>?…`) peut lui transmettre des valeurs :

| Dans le lien | Effet |
|---|---|
| Une colonne de filtre, `STATUS=ERROR` | Le filtre, positionné sur cette valeur. Une date sur une colonne de date ouvre ce seul jour. |
| `<COLONNE>_from` / `<COLONNE>_to` | Une période sur cette colonne de date (une seule des deux bornes suffit). |
| `<COLONNE>_month=2026-04` | Le mois entier — ce que transmet la barre d'un graphique par mois. |
| Un paramètre de la lecture | Ce paramètre, renseigné. |

Sur un écran doté d'une période en haut, la période du lien remplace celle du lecteur, et un lien sans période affiche toutes les dates. Un lien qui transmet des valeurs exécute l'écran aussitôt, même s'il attend d'ordinaire **Exécuter** (sans **Charger à l’ouverture**) ; ouvert sans valeurs, un tel écran attend toujours.

---

## Ordre des colonnes

L'ordre de la liste des colonnes = l'ordre d'affichage dans la grille. Les colonnes que la requête de lecture retourne mais qui ne sont pas listées ici conservent leur ordre de découverte et suivent celles qui sont indiquées.

Pour réorganiser :

| Objectif | Action |
|---|---|
| Monter / descendre une colonne. | Glisser sa ligne dans la liste (la poignée de glissement est sur le bord gauche de la ligne). |
| Masquer une colonne entièrement. | Cocher **Masquée**. L'opérateur peut quand même la rendre visible depuis le menu *Colonnes* de la grille. |
| Garder une colonne hors de la grille, modifiable dans la fiche. | Cocher **Dans la fiche seulement**. |
| Retirer une colonne de la grille et du dialogue. | La retirer de la liste (✕) ET s'assurer qu'elle n'est sur les champs d'aucun onglet du dialogue. (Ou modifier la requête de lecture pour ne pas la retourner.) |

---

## Pièges courants

| Erreur | Symptôme | Correction |
|---|---|---|
| **Élément du dictionnaire** `USR_ID` sans entrée de dictionnaire `USR_ID`. | Le libellé et le format reprennent tels quels le nom de la colonne. | Ajouter l'entrée de dictionnaire, ou renseigner **Libellé** et **Format** sur la colonne. |
| *A list read from a table* avec **List from a table** vide. | La liste déroulante est vide. | Choisir une liste, ou en créer une avec **Nouvelle liste depuis une table…**. |
| **Restreint par** renseigné avec **Filtre** à *No filter*. | La cascade ne fait rien — le filtre source ne se déclenche jamais. | Passer **Filtre** à *In the filters* ou *At the top* ET renseigner **Restreint par**. |
| **Groupes comptés** ou **Liste à côté des lignes** sur une colonne dont le **Filtre** vaut *No filter*. | Ni pastilles, ni liste à côté des lignes. | Donner un filtre à la colonne : les groupes transmettent leurs valeurs à une colonne de filtre. |
| **Période en haut** cite une colonne qui n'est pas une colonne de date dotée d'un filtre. | Aucun sélecteur de période au-dessus de la liste. | Citer des colonnes de date dont le **Filtre** est renseigné. |
| **Obligatoire** sur une colonne que la requête de lecture ne retourne pas. | Le dialogue enregistre NULL ; si la base a une contrainte NOT NULL, l'écriture échoue. | Ajouter la colonne à la requête de lecture, ou décocher **Obligatoire**. |
| **Clé** sur une colonne non unique. | L'import Excel traite les valeurs en double comme des mises à jour de la même ligne. | Vérifier que les colonnes clés identifient véritablement une ligne de façon unique. |
| **Format** *currency* alors que la valeur est en centimes (entier). | La grille affiche `1,234.00` pour `123456`. | Le format attend la valeur dans l'unité à afficher — diviser par 100 dans la requête, ou utiliser une étape Python avant l'affichage. |

---

## Étapes suivantes

- [Constructeur de dialogue](./dialog-builder.md) — les champs configurés ici deviennent des cartes glissables-déposables sur le canevas.
- [Champs conditionnels](./conditional-fields.md) — faire apparaître / rendre obligatoire / verrouiller une colonne uniquement sous certaines conditions de formulaire.
- [Concepts → Dictionnaire](../../dictionary.md) — le vocabulaire partagé dont les colonnes héritent.
