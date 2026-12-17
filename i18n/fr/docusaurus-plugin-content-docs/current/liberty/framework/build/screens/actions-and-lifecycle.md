---
title: Actions et cycle de vie
description: "L'onglet Actions d'un écran Liberty Next — hooks de dialogue (on_load / on_save / on_cancel), boutons de barre d'outils, actions sur plusieurs lignes cochées, hooks de ligne (on_insert / on_update / on_delete / on_duplicate), menu de ligne et barre de la ligne survolée, types d'actions (téléchargement d'un fichier, ouverture d'une fiche, suivi d'une tâche longue, question à l'assistant sur une ligne…) et leurs param_binds, saisies préalables, chaînes, textes dans les autres langues, actions proposées à chaque utilisateur (permissions, droits accordés par l'application) et services."
keywords: [Liberty Next, actions, on_load, on_save, on_cancel, on_insert, on_update, on_delete, on_duplicate, selection_actions, visible_when, right, rights_from, run_query, call_api, call_plugin, call_action, navigate, download, follow, notify, ask_assistant, chain, param_binds, prompt_fields]
---

# Actions et cycle de vie

Un écran doté d'une grille et d'un dialogue couvre le circuit standard de lecture et d'écriture. Les **actions** et les **hooks** ajoutent tout le reste : exécuter une requête depuis un bouton, ouvrir une autre vue depuis une ligne, appeler une API ou un plugin après un enregistrement, rafraîchir la grille après une suppression.

Ils se règlent à l'étape **Actions** du [Concepteur d'écran](./overview.md#designer), dans ses deux sections **Actions** et **Menu de ligne**, avec partout la même forme d'action. **Actions** présente les hooks, les boutons de barre d'outils et les actions sur plusieurs lignes en groupes repliés, chacun avec son nombre ; un groupe s'ouvre sur ses actions, une par ligne (identifiant, type, libellé, nombre d'étapes), avec **Ajouter une action** dessous. **Menu de ligne** liste de la même façon les entrées du menu contextuel de la ligne.

---

## Moments de déclenchement \{#groups\}

<svg viewBox="0 0 1320 663" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="acl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="acl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="acl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="acl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="627" rx="14" fill="url(#acl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="238" y="46" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Concepteur d'écran ·</text>
  <text x="367.648" y="46" fill="#94a3b8" fontSize="11" fontFamily="ui-monospace, monospace">[screens.crm.customers]</text>
  <rect x="1011" y="32" width="69" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1045.5" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Annuler</text>
  <rect x="981" y="32" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="993.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤡</text>
  <line x1="220" y1="64" x2="1100" y2="64" stroke="#1f2937" strokeWidth="1"/>
  <rect x="238.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="246.0" y="86" width="14" height="14" rx="3" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="266.0" y="97" fill="#4a9eff" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CE QU'IL EST</text>
  <text x="246.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">Clients</text>
  <line x1="367.0" y1="106.0" x2="380.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="381.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="389.0" y="86" width="14" height="14" rx="3" fill="rgba(74,158,255,0.12)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="409.0" y="97" fill="#4a9eff" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DONNÉES</text>
  <text x="389.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">customers_get</text>
  <text x="389.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">3 requête(s) d'enregistrem…</text>
  <line x1="510.0" y1="106.0" x2="523.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="524.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="532.0" y="86" width="14" height="14" rx="3" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="552.0" y="97" fill="#4ade80" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRILLE</text>
  <text x="532.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">6 colonne(s)</text>
  <text x="532.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">3 filtre(s) · 1 vue(s)</text>
  <line x1="653.0" y1="106.0" x2="666.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="667.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="675.0" y="86" width="14" height="14" rx="3" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.0" y="97" fill="#4ade80" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FICHE</text>
  <text x="675.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">2 onglet(s)</text>
  <text x="675.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">8 champ(s)</text>
  <line x1="796.0" y1="106.0" x2="809.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="810.0" y="78" width="129.0" height="56" rx="8" fill="rgba(168,85,247,0.12)" stroke="#c084fc" strokeWidth="1.2"/>
  <rect x="818.0" y="86" width="14" height="14" rx="3" fill="rgba(168,85,247,0.12)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="838.0" y="97" fill="#c084fc" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIONS</text>
  <text x="818.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">1 action(s) de barre d…</text>
  <text x="818.0" y="125" fill="#94a3b8" fontSize="7.6" fontFamily="system-ui, sans-serif">2 dans le menu de ligne ·…</text>
  <line x1="939.0" y1="106.0" x2="952.0" y2="106.0" stroke="#475569" strokeWidth="1.3" markerEnd="url(#acl-flow)"/>
  <rect x="953.0" y="78" width="129.0" height="56" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="961.0" y="86" width="14" height="14" rx="3" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="981.0" y="97" fill="#fb923c" fontSize="7.6" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SORTIE</text>
  <text x="961.0" y="113" fill="#e2e8f0" fontSize="8.8" fontFamily="system-ui, sans-serif">l'export de la grille</text>
  <rect x="238" y="146" width="148" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="239" y="147" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="267.5" y="160.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Actions</text>
  <line x1="297" y1="151" x2="297" y2="163" stroke="#334155" strokeWidth="1"/>
  <text x="341.5" y="160.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Menu de ligne</text>
  <text x="238" y="192" fill="#64748b" fontSize="8.2" fontFamily="system-ui, sans-serif">Hooks du dialogue — déclenchés quand le formulaire est ouvert (on_load / on_save / on_cancel)</text>
  <rect x="238" y="200" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="216.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="216.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À l'ouverture (chaîne d'actions)</text>
  <text x="1070" y="216.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="231" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="247.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="247.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À la sauvegarde (chaîne d'actions)</text>
  <text x="1070" y="247.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="238" y="262" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="278.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="278.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À l'annulation (chaîne d'actions)</text>
  <text x="1070" y="278.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <text x="238" y="309" fill="#64748b" fontSize="8.2" fontFamily="system-ui, sans-serif">Barre d'outils — boutons au-dessus du tableau (s'exécutent indépendamment, sans contexte de ligne)</text>
  <rect x="238" y="317" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="333.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">▾</text>
  <text x="264" y="333.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Actions de l'écran</text>
  <text x="1070" y="333.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="250" y="346" width="820" height="34" rx="6" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="367" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▤</text>
  <text x="278" y="361" fill="#e2e8f0" fontSize="8.8" fontFamily="ui-monospace, monospace">export_selection</text>
  <text x="373.296" y="361" fill="#94a3b8" fontSize="8.2" fontFamily="system-ui, sans-serif">run_query · Exporter la sélection</text>
  <text x="278" y="374" fill="#64748b" fontSize="7.6" fontFamily="system-ui, sans-serif">1 étape</text>
  <text x="1060" y="367" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <rect x="250" y="386" width="118" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="309.0" y="400.5" fill="#94a3b8" fontSize="8.6" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une action</text>
  <text x="238" y="432" fill="#64748b" fontSize="8.2" fontFamily="system-ui, sans-serif">Hooks de ligne — déclenchés après l'insertion / mise à jour / suppression d'une ligne</text>
  <rect x="238" y="440" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="456.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="456.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Sur plusieurs lignes (cochées)</text>
  <text x="1070" y="456.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">1</text>
  <rect x="238" y="471" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="487.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="487.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À l'insertion (hook de ligne)</text>
  <text x="1070" y="487.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="502" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="518.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="518.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À la mise à jour (hook de ligne)</text>
  <text x="1070" y="518.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="533" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="549.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="549.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À la suppression (hook de ligne)</text>
  <text x="1070" y="549.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <rect x="238" y="564" width="844" height="26" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="580.3" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="264" y="580.3" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">À la duplication (hook de ligne)</text>
  <text x="1070" y="580.3" fill="#94a3b8" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">0</text>
  <line x1="220" y1="605" x2="1100" y2="605" stroke="#1f2937" strokeWidth="1"/>
  <rect x="990" y="615" width="92" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1036.0" y="629.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="911" y="615" width="71" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="946.5" y="629.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕ Annuler</text>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Deux sections</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Actions · Menu de ligne</text>
  <line x1="200" y1="157.0" x2="238" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="20" y="227" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="242" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Hooks du dialogue</text>
  <text x="30" y="255" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouverture · sauvegarde · annulation</text>
  <line x1="200" y1="244.0" x2="238" y2="244" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="20" y="313" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="328" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Boutons de la barre</text>
  <text x="30" y="341" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sans contexte de ligne</text>
  <line x1="200" y1="330.0" x2="238" y2="330" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="20" y="498" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="513" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Hooks de ligne</text>
  <text x="30" y="526" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">après une écriture, grille ou dialogue</text>
  <line x1="200" y1="515" x2="238" y2="515" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="227" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="242" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nombre par liste</text>
  <text x="1130" y="255" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre la liste</text>
  <line x1="1120" y1="244.0" x2="1074" y2="244" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="346" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="361" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une action par ligne</text>
  <text x="1130" y="374" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">id · type · libellé ; › pour modifier</text>
  <line x1="1120" y1="363.0" x2="1064" y2="363" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="560" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="575" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À la duplication</text>
  <text x="1130" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à la place de l'insertion</text>
  <line x1="1120" y1="577" x2="1074" y2="577" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
  <rect x="1120" y="436" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="451" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes cochées</text>
  <text x="1130" y="464" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un bouton par action</text>
  <line x1="1120" y1="453" x2="1074" y2="453" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acl-arrow)"/>
</svg>

| Groupe | Listes | Déclenchement | `source` lit dans |
|---|---|---|---|
| **Hooks de dialogue** | `on_load` | Une fois la ligne chargée (modification) ou les valeurs par défaut posées (ajout) — et de nouveau quand **Dupliquer** fait de l'enregistrement un nouvel enregistrement. | Le formulaire ; sur un enregistrement existant, ses valeurs dès le départ. |
| | `on_save` | Après le succès de l'insertion ou de la mise à jour principale du dialogue. | Le formulaire au moment de l'enregistrement. |
| | `on_cancel` | À la fermeture du dialogue sans enregistrement, avant sa fermeture ; une erreur le maintient ouvert. | Le formulaire. |
| **Barre d'outils** | `actions` | Chaque entrée est un bouton au-dessus de la grille. | Aucune ligne : les paramètres et les filtres de l'écran tels qu'à la dernière exécution (une liste choisie en haut, une société) ; valeurs saisies dans `INPUT.<nom>`. |
| **Sur plusieurs lignes** | `selection_actions` | Chaque entrée est un bouton au-dessus de la grille dès que des lignes sont cochées ; elle s'exécute une fois pour les lignes cochées qui la concernent. | `SELECTION.keys`, `SELECTION.rows`, `SELECTION.count` — voir [Actions sur plusieurs lignes](#selection) ; les paramètres de l'écran, comme pour la barre d'outils. |
| **Hooks de ligne** | `on_insert`, `on_update`, `on_delete` | Après le succès de l'écriture — depuis le dialogue ou la saisie en grille. | La ligne créée, ou la ligne supprimée. |
| | `on_duplicate` | À l'enregistrement d'une ligne dupliquée par le bouton **Dupliquer** du dialogue, à la place de `on_insert`. | La nouvelle ligne, et la ligne d'origine sous `SOURCE_<colonne>`. |
| **Menu de ligne** *(section dédiée)* | `row_menu` | Chaque entrée est un élément du menu d'une ligne : clic droit, ou bouton **⋮** de la barre qui apparaît sur la ligne survolée ([La barre de la ligne](#drill)). | La ligne cliquée. |

**`on_load` et Dupliquer.** *Dupliquer* transforme l'enregistrement en un nouvel enregistrement dans la même fiche : les actions d'ouverture s'exécutent de nouveau pour la copie, comme pour une fiche ouverte en ajout. Une valeur qu'elles obtiennent pour un nouvel enregistrement (un identifiant demandé à un autre système) est donc obtenue de nouveau pour la copie, au lieu de rester vide. Sur un enregistrement existant, les actions voient ses valeurs dès leur exécution : une action qui teste si un champ est vide répond *non* sur un enregistrement en modification et ne remplace pas sa clé.

Un hook exécute sa liste dans l'ordre et s'arrête à la première erreur, sauf si une action a **stop_on_error** désactivé. Une entrée de barre d'outils ou de menu de ligne correspond à une seule action : pour enchaîner plusieurs étapes depuis un même bouton, passer par une `chain`.

Pour un clic simple sur une ligne, utiliser les réglages de **clic sur une ligne** de l'étape *Ce qu'il est* (`row_click_screen` avec `row_click_binds`, ou `row_click_route`).

---

## Actions sur plusieurs lignes \{#selection\}

Certains traitements portent sur un lot : renvoyer les factures rejetées, clore plusieurs demandes, exporter une sélection. Dans la section Actions, la liste **Sur plusieurs lignes (cochées)** (la première sous les hooks de ligne, enregistrée sous `selection_actions`) regroupe ces actions, avec les mêmes formes que celles de la barre d'outils.

Dès qu'une action y figure, la grille présente une case à cocher sur chaque ligne, et une case dans l'en-tête qui coche toutes les lignes laissées par la recherche et les filtres (sur toutes les pages). Une fois des lignes cochées, la barre d'outils en indique le nombre (**3 sélectionnée(s)**, **Effacer** pour tout décocher) et affiche un bouton par action, suivi du nombre de lignes cochées qu'elle concerne.

<svg viewBox="0 0 1200 372" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="acls-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="acls-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="acls-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="acls-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="326" rx="14" fill="url(#acls-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Factures</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les factures envoyées à la plateforme, avec leur statut.</text>
  <rect x="240" y="82" width="168" height="24" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.35)" strokeWidth="1"/>
  <text x="250" y="98" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">3 sélectionnée(s)</text>
  <text x="398" y="98" fill="#4a9eff" fontSize="9.5" textAnchor="end" fontFamily="system-ui, sans-serif">Effacer</text>
  <rect x="418" y="83" width="96" height="22" rx="5" fill="url(#acls-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="466.0" y="97.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚡ Renvoyer (2)</text>
  <rect x="522" y="83" width="123" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="583.5" y="97.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une ligne</text>
  <rect x="780" y="83" width="180" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="790" y="97.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="240" y="120" width="720" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="414" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="574" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <text x="724" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MONTANT</text>
  <text x="844" y="137.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DATE</text>
  <rect x="240" y="152" width="720" height="26" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1042</text>
  <text x="414" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="574" y="157.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="599.5" y="168.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejetée</text>
  <text x="724" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1 250,00</text>
  <text x="844" y="168.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">24/10/2026</text>
  <rect x="240" y="182" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1043</text>
  <text x="414" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="574" y="187.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="599.5" y="198.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejetée</text>
  <text x="724" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">830,50</text>
  <text x="844" y="198.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">24/10/2026</text>
  <rect x="240" y="212" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1044</text>
  <text x="414" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="574" y="217.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="599.5" y="228.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyée</text>
  <text x="724" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">2 410,00</text>
  <text x="844" y="228.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">23/10/2026</text>
  <rect x="240" y="242" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1045</text>
  <text x="414" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="574" y="247.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="599.5" y="258.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyée</text>
  <text x="724" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">96,00</text>
  <text x="844" y="258.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">23/10/2026</text>
  <rect x="240" y="272" width="720" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <text x="284" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">INV-1046</text>
  <text x="414" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="574" y="277.0" width="41" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="594.5" y="288.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Payée</text>
  <text x="724" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">4 020,00</text>
  <text x="844" y="288.5" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">22/10/2026</text>
  <rect x="250" y="127.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <line x1="253.5" y1="134" x2="259.5" y2="134" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="158.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <path d="M253,165.3 L255.6,167.9 L260.2,162.3" fill="none" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="188.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <path d="M253,195.3 L255.6,197.9 L260.2,192.3" fill="none" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="218.5" width="13" height="13" rx="3" fill="#4a9eff" stroke="#4a9eff" strokeWidth="1.4"/>
  <path d="M253,225.3 L255.6,227.9 L260.2,222.3" fill="none" stroke="#ffffff" strokeWidth="1.7"/>
  <rect x="250" y="248.5" width="13" height="13" rx="3" fill="none" stroke="#475569" strokeWidth="1.4"/>
  <rect x="250" y="278.5" width="13" height="13" rx="3" fill="none" stroke="#475569" strokeWidth="1.4"/>
  <rect x="240" y="242" width="720" height="26" rx="6" fill="none" stroke="#4a9eff" strokeOpacity="0.5" strokeWidth="1"/>
  <rect x="244" y="244" width="104" height="22" rx="6" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <rect x="248" y="246" width="26" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="261" y="259" fill="#cbd5e1" fontSize="10.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⋮</text>
  <rect x="280" y="246" width="26" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="293" y="259" fill="#94a3b8" fontSize="10.5" textAnchor="middle" fontFamily="system-ui, sans-serif">↗</text>
  <rect x="312" y="246" width="26" height="18" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="325" y="259" fill="#94a3b8" fontSize="10.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✓</text>
  <line x1="240" y1="308" x2="960" y2="308" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="326" fill="#64748b" fontSize="8.8" fontFamily="system-ui, sans-serif">Clic droit sur une ligne : le même menu · la case de l'en-tête coche toutes les lignes que laissent la recherche et les filtres</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lignes cochées</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">combien · Effacer décoche</text>
  <line x1="200" y1="101.0" x2="240" y2="94" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="20" y="168" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="183" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une case par ligne</text>
  <text x="30" y="196" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les colonnes clés de l'écran</text>
  <line x1="200" y1="185.0" x2="250" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="20" y="238" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="253" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La barre de la ligne survolée</text>
  <text x="30" y="266" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">⋮ le menu, puis les icônes</text>
  <line x1="200" y1="255.0" x2="246" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un bouton par action</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">(2) = lignes concernées</text>
  <line x1="1000" y1="77.0" x2="474" y2="83" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="1000" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Proposée si</text>
  <text x="1010" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">STATUS = Rejetée : 2 sur 3</text>
  <line x1="1000" y1="197.0" x2="600" y2="170" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
  <rect x="1000" y="248" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="263" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions à icône</text>
  <text x="1010" y="276" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seules celles proposées ici</text>
  <line x1="1000" y1="265.0" x2="348" y2="255" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#acls-arrow)"/>
</svg>

- **Les lignes concernées.** Une action dotée d'une règle **Proposée si** ([voir plus bas](#offered)) ne compte que les lignes cochées qui la respectent : sur trois lignes cochées dont deux rejetées, le bouton *Renvoyer* affiche **Renvoyer (2)**. Une action qui ne concerne aucune des lignes cochées n'affiche pas de bouton.
- **Une seule exécution pour le lot.** L'action s'exécute une fois, et non une fois par ligne. Ses étapes lisent les lignes cochées qui la concernent :

  | Valeur | Contenu |
  |---|---|
  | `SELECTION.keys` | Les colonnes clés des lignes, en JSON (`[{"DOC": 1042, "DCT": "RI"}, …]`) — pour une fonction ou un point d'accès qui reçoit le lot en un seul appel. |
  | `SELECTION.rows` | Les lignes elles-mêmes — la liste que parcourt une étape `loop`. |
  | `SELECTION.count` | Le nombre de lignes — dans une confirmation : `Renvoyer {SELECTION.count} factures ?`. |

- **Cases et relecture.** Une ligne est cochée par sa clé : un tri ou un filtre de la grille conserve donc les cases cochées. Après l'exécution, la liste est relue et les cases sont décochées.
- **Colonnes clés requises.** Les cases demandent des colonnes clés sur l'écran (étape *Grille*, colonnes marquées comme clé) : un écran sans clé n'affiche aucune case.

---

## Actions proposées à un utilisateur \{#offered\}

### Sur certaines lignes seulement

Toute action accepte **Proposée si** (enregistré sous `visible_when`) : des conditions sur la ligne, chacune une colonne égale à une valeur ou à l'une de plusieurs valeurs (`STATUS` = `Rejected`, ou `STATUS` parmi `9904`, `9907`). Une entrée du menu de ligne n'apparaît que sur les lignes qui respectent toutes les conditions — le menu d'une facture payée ne propose pas *Renvoyer* —, de même pour un bouton à icône de la [barre de la ligne](#drill), et une [action sur plusieurs lignes](#selection) ne compte que ces lignes. Sans condition, l'action est proposée sur toutes les lignes. Une règle que la source de données connaît mieux qu'une liste de valeurs gagne à être fournie par la source sous forme de colonne dédiée (`CAN_RESEND` = `Y`).

### Aux seuls utilisateurs autorisés

Un bouton de barre d'outils, une entrée du menu de ligne, une action sur plusieurs lignes ou un bouton d'un onglet de la fiche qui appelle une fonction d'une application (`call_plugin`, `follow`) ou un point d'accès d'API (`call_api`) n'est affiché qu'à un utilisateur qui détient la permission correspondante — `plugin:<fonction>`, `api:<connecteur>:<point d'accès>`. Pour une chaîne, une condition ou une boucle, la permission de chaque étape est requise. Un utilisateur qui ne l'a pas ne voit pas l'action, plutôt qu'un bouton qui ne lui répondrait que par un refus. Sur un rôle, l'entrée de menu de l'écran accordée en *lecture et modification* donne ce dont ses actions ont besoin — voir [Rôles et permissions](../secure/roles-and-permissions.md).

Une action qui [interroge l'assistant](#ask-assistant) demande la permission propre à la conversation (`ai:chat`), et n'est proposée que si l'assistant de l'installation est activé et dispose de sa clé : sinon, elle n'est pas affichée, quel que soit l'utilisateur.

### Selon les droits accordés par l'application \{#rights\}

Une application qui gère ses propres droits — les actions que le rôle d'un utilisateur y autorise — les communique à l'écran. L'écran désigne la fonction qui les renvoie (**Droits depuis**, à l'étape *Ce qu'il est* — voir [Le Concepteur d'écran](./overview.md#from-the-application)), et chaque action qui en exige un le nomme dans son champ **Droit** (`invoice.resend`) :

- l'action n'est proposée qu'à l'utilisateur à qui l'application accorde ce droit — barre d'outils, menu de ligne, plusieurs lignes ou onglet de la fiche —, superutilisateur compris : les droits sont ceux de l'application ;
- l'ajout, la modification et la suppression d'un enregistrement suivent la même règle avec **Droit d’ajouter**, **Droit de modifier** et **Droit de supprimer** : sans le droit, la grille ne propose ni *Ajouter*, ni modification, ni *Supprimer* ;
- les droits sont redemandés au bout d'une minute ; s'ils ne peuvent pas être lus, tout ce qui en exige un est masqué ;
- l'assistant, quand il exécute une action d'écran pour l'utilisateur, se voit refuser les mêmes actions.

Une action dont le **Droit** est vide reste proposée comme avant, et un écran sans **Droits depuis** n'exige aucun droit.

### Dans la langue du lecteur

Le libellé, la question d'une confirmation et son bouton de validation, un message, une question à l'assistant, le titre d'une fenêtre de suivi et sa question d'arrêt prennent chacun un texte par langue (le bloc **Dans les autres langues** de l'éditeur d'action), et l'utilisateur les lit dans sa langue — voir [Le libellé dans les autres langues](#translations).


---

## Types d'actions \{#types\}

Chaque action porte un **id** (unique dans sa liste, et clé dans le contexte d'une chaîne), un **label** (texte du bouton), son libellé dans les autres langues ([Dans les autres langues](#translations)), **stop_on_error**, une **Icône** facultative (une action de ligne dotée d'une icône devient aussi un bouton de la [barre de la ligne](#drill)), **Proposée si** ([sur certaines lignes seulement](#offered)) et **Droit** ([les droits accordés par l'application](#rights)).

| Type | Rôle | Champs principaux |
|---|---|---|
| **`run_query`** | Exécute une requête d'un connecteur, en lecture ou en écriture. | `connector`, `query`, `param_binds`, `bind_result` |
| **`call_api`** | Appelle un endpoint d'un connecteur API. | `connector`, `endpoint`, `param_binds`, `bind_result` |
| **`call_plugin`** | Appelle une fonction Python côté serveur (`module:fonction`), les mêmes points d'entrée que les étapes Nomaflow. | `callable`, `param_binds`, `bind_result` |
| **`call_action`** | Exécute un [service](#shared) par son identifiant. | `ref`, `param_binds` |
| **`navigate`** | Ouvre une autre vue : un écran (`screen`) ou une requête (`to`), les `param_binds` lui étant transmis comme paramètres — ou, avec **Ouvrir son formulaire**, la fiche de l'écran ([voir plus bas](#record)). | `connector`, `screen` ou `to`, `param_binds`, `inline`, `record` |
| **`open_url`** | Ouvre une adresse externe — une autre application sur la fiche de la ligne. | `url`, `new_tab` |
| **`set_field`** | Écrit une valeur dans un champ du formulaire. | `target`, `value` ou `source` |
| **`confirm`** | Demande une confirmation ; **Annuler** arrête la chaîne. Le message se remplit comme un modèle `open_url` (`{COLONNE}`, `{INPUT.x}`, sources intégrées), sans encodage : `Reset the password of {INPUT.user} on #POOL#?`. | `message`, `confirm_label`, `cancel_label`, `message_l`, `confirm_l` |
| **`notify`** | Affiche un message, rempli de la même façon — en message passager dans sa tonalité, ou dans un panneau de lecture ([voir plus bas](#notify)). | `message`, `tone` (`info` / `ok` / `warn` / `error`), `panel`, `message_l` |
| **`send_notification`** | Déclenche une règle de notification de type *action* (e-mail, cloche…). | `rule`, `param_binds` |
| **`refresh`** | Recharge la grille. | — |
| **`download`** | Remet un texte à l'utilisateur sous forme de fichier — le résultat d'une étape précédente ou une colonne de la ligne ([voir plus bas](#download)). | `source`, `filename`, `content_type` |
| **`follow`** | Suit une tâche longue lancée par une étape précédente, dans une fenêtre de progression ([voir plus bas](#follow) ; sur une carte de tableau de bord : [Boutons d'une carte](../../dashboards.md#card-actions)). | `callable`, `param_binds`, `cancel_callable`, `cancel_message`, `title`, `every_ms` |
| **`ask_assistant`** | Ouvre la conversation de l'assistant sur une question remplie à partir de la ligne ([voir plus bas](#ask-assistant)). Termine la chaîne. | `question`, `question_l`, `send` |

`bind_result` conserve les lignes (ou la réponse) de l'étape dans le contexte de la chaîne : une étape suivante les lit avec `source = "<id>.first_row.<COLONNE>"`.

### Ouvrir une adresse externe \{#open-url\}

Une action **`open_url`** ouvre une autre application sur la fiche en cours — le formulaire JD Edwards d'une fiche du carnet d'adresses, un ticket du support. Elle peut figurer dans un menu de ligne, dans la barre d'outils, dans un onglet de dialogue, derrière une colonne de navigation ou dans une chaîne, et demander d'abord des valeurs.

- **`url`** est un modèle : `{COLONNE}` reprend la valeur d'une colonne de la ligne, d'un champ du formulaire, d'une valeur demandée ou d'une étape de la chaîne — `{step.first_row.X}` —, encodée pour une adresse ; `#LOGIN_USER#` et les autres variables intégrées sont remplies aussi. `https://helpdesk.example.com/tickets?customer={CUSTOMER_ID}`.
- Une adresse qui change d'une installation à l'autre s'écrit `#URL.NOM#` en tête : `#URL.JDE_WEB#/ShortcutLauncher?OID=P01012_W01012A&…`. Chaque installation fixe l'adresse une fois, dans [App → Adresses externes](../settings-app.md#external-urls) ; sans elle, l'action n'ouvre rien.
- **`new_tab`** : activé par défaut. Désactivé, une adresse de l'application — l'une de ses pages (`/app/<app>/<page>?…`) ou un écran (`/screen/<app>/<id>?…`) — s'ouvre sur place, par-dessus l'écran, comme une navigation dans l'onglet courant : la barre affichée au-dessus indique *Retour · l'écran › la page*, et **Retour** ramène à l'écran dans l'état où il a été laissé (ses lignes, l'enregistrement choisi, ses filtres). Toute autre adresse remplace la page.

Seules les adresses `http://`, `https://` et les chemins de ce serveur s'ouvrent ; tout le reste est refusé au chargement de la configuration, puis contrôlé de nouveau sur l'adresse remplie. Un menu de ligne dont la seule action est un `open_url` la déclenche depuis la poignée de ligne.

### La barre de la ligne et la navigation \{#drill\}

Sur un écran doté d'actions de menu de ligne, ces actions restent sous les yeux de l'utilisateur. Au survol d'une ligne, une petite barre apparaît sur le bord gauche visible de la grille, même quand une grille large est défilée horizontalement :

- **⋮** (*Actions de la ligne*) ouvre le menu complet de la ligne, sous le bouton et vers la droite ; avec une seule action `navigate` ou `open_url`, la barre affiche à la place une flèche de retour qui la déclenche aussitôt (son infobulle reprend le libellé de l'action) ;
- viennent ensuite un bouton par action de ligne dotée d'une **Icône**, parmi celles proposées sur cette ligne — un seul clic pour monter ou descendre une ligne, ouvrir, renvoyer ; le menu les conserve toutes.

Un clic droit n'importe où sur la ligne ouvre le même menu, maintenu dans la fenêtre (à gauche ou au-dessus quand il dépasserait un bord). Les entrées du menu affichent leur seul libellé ; une ligne sur laquelle aucune action n'est proposée affiche *Rien à faire sur cette ligne.* Sur un écran tactile, sans survol, seul le **⋮** est affiché, atténué.

**Cellules en lien.** Le réglage **drill** d'une colonne (Liberty Next → Écrans → Écrans, étape *Grille*, colonne, onglet *Display*) désigne une action `navigate` du menu de ligne : la valeur s'affiche comme un lien qui la déclenche pour la ligne — le code client ouvre le client, sans menu à ouvrir. Un écran dont le menu de ligne ne compte qu'une action `navigate` le fait de lui-même sur sa première colonne clé. Un nom d'action inconnu est refusé au chargement de la configuration.

**Où s'ouvre la cible.** Par défaut, une action `navigate` ouvre sa cible dans un nouvel onglet. Avec **Les navigations s'ouvrent dans l'onglet courant** dans [Liberty Next → Administrer → App](../settings-app.md#display), elle s'ouvre en panneau dans l'onglet courant, par-dessus la grille : un fil d'Ariane nomme chaque niveau, **Retour** revient au précédent, et la grille d'origine conserve ses lignes et ses filtres. Une navigation depuis le panneau s'imbrique de la même façon. Une action peut en décider elle-même avec `inline = true` (panneau) ou `inline = false` (nouvel onglet), dans `screens.toml`.

### Ouvrir la fiche d'un autre écran \{#record\}

Une action `navigate` avec **Ouvrir son formulaire** (enregistré sous `record` ; un **screen** cible est requis) ouvre la fiche de cet écran par-dessus l'écran courant, au lieu de sa liste : les valeurs transmises retrouvent l'enregistrement — le client d'une commande, l'adresse d'un fournisseur — et la fiche s'ouvre dessus, prête à être modifiée ; si aucun enregistrement ne correspond, elle s'ouvre sur un nouvel enregistrement, avec les valeurs transmises déjà renseignées. Un enregistrement lié se modifie ainsi en une seule opération, et l'écran d'origine reste en l'état. Dans le concepteur d'action : *Ouvrir son formulaire*.

### Remettre un fichier à l'utilisateur \{#download\}

Une étape **`download`** (*Télécharger un fichier*) remet un texte à l'utilisateur sous forme de fichier :

| Champ | Rôle |
|---|---|
| **Texte pris dans** (`source`) | L'emplacement du texte : une colonne de la ligne, un champ du formulaire, ou le résultat d'une étape précédente (`convert.first_row.xml` — une fonction qui convertit un document, un point d'accès qui renvoie un export). |
| **Nom du fichier** (`filename`) | Un modèle, comme pour un message : `{DOC}_{DCT}.xml`, `{convert.first_row.name}`. |
| **Type de fichier** (`content_type`) | Le type de média : `application/xml`, `text/csv`… (`text/plain` par défaut). |

Un texte vide arrête la chaîne sur une erreur, plutôt que de remettre un fichier vide qui passerait pour le vrai.

### Messages : tonalité ou panneau de lecture \{#notify\}

Une étape **`notify`** affiche son message dans sa tonalité (**Affiché comme** : information, succès, avertissement, erreur). Quand une chaîne produit plusieurs messages, ils sont affichés ensemble dans la tonalité la plus forte : une chaîne dont la dernière étape signale un avertissement se termine sur un avertissement, et non sur un succès. Une action qui ne fait qu'ouvrir une page ou un écran (`navigate`, `open_url`) n'affiche rien au retour de l'utilisateur.

**Lu dans un panneau** (`panel`) présente le texte dans une boîte de dialogue au lieu d'un message passager, mis en forme en Markdown (titres, listes, tableaux) et intitulé du libellé de l'action — pour une réponse longue : ce que ferait une simulation, le compte rendu d'un contrôle. La chaîne reprend à la fermeture du panneau.

### Suivre une tâche longue \{#follow\}

Une étape **`follow`** (*Suivre une tâche*) suit jusqu'à son terme une tâche lancée par une étape précédente — le renvoi de toutes les factures rejetées, une mise à niveau. Une fenêtre affiche sa progression : une barre, le nombre d'éléments traités, réussis et en échec, et la ligne qui indique où en est la tâche.

| Champ | Rôle |
|---|---|
| **Fonction d’état** (`callable`) | La fonction de l'application qui indique où en est la tâche — son état (`queued`, `running`, `succeeded`, `failed`, `cancelled`) et, si possible, `total`, `processed`, `succeeded`, `failed`, une ligne `summary`, une `error` ; relue jusqu'à la fin de la tâche. |
| **Valeurs passées** | Ses arguments — l'identifiant de la tâche, issu de l'étape qui l'a lancée (`start.first_row.job_id`). |
| **Fonction d’arrêt** (`cancel_callable`) | La fonction qui demande l'arrêt de la tâche ; sans elle, pas de bouton **Annuler**. |
| **Question avant l’arrêt** | La question posée avant l'arrêt (*Arrêter cette tâche ?* par défaut). |
| **Titre de la fenêtre** | Le titre de la fenêtre ; vide, le libellé de l'action. |
| **Relire toutes les (ms)** | La fréquence de relecture de l'état (1 500 par défaut). |

**Continuer en arrière-plan** ferme la fenêtre : la tâche se poursuit, reste suivie, et un message signale sa fin ; sur un tableau de bord, la carte qui l'a lancée l'indique et rouvre la fenêtre ([Boutons d'une carte](../../dashboards.md#card-actions)). Le dernier état est conservé sous l'identifiant de l'étape (`<id>.first_row`) pour les étapes suivantes ; une tâche en échec est signalée comme une erreur.

### Interroger l'assistant sur une ligne \{#ask-assistant\}

Une étape **`ask_assistant`** (*Demander à l’assistant*) ouvre la conversation de l'[assistant](../../ai-assistant.md) sur une question portant sur l'enregistrement en cours — une erreur à comprendre, un conflit à expliquer. Elle se place dans un menu de ligne (en général sa dernière entrée), dans la barre d'outils, sur plusieurs lignes, parmi les boutons d'un onglet de la fiche ou sur une [carte de tableau de bord](../../dashboards.md#card-actions).

| Champ | Rôle |
|---|---|
| **Question** (`question`) | Un modèle rempli comme un message : `{COLONNE}` reprend une colonne de la ligne ou un champ du formulaire, `{INPUT.x}` une valeur demandée au préalable, `{step.first_row.X}` le résultat d'une étape précédente, `#POOL#` et les autres variables intégrées aussi — `Pourquoi la facture {DOC} {DCT} a-t-elle été rejetée ? Règle {RULE}, message {MESSAGE}`. Une ligne laissée vide par une valeur absente est retirée. |
| **Envoyer aussitôt** (`send`) | Activé par défaut : la question part dès l'ouverture de la conversation. Désactivé : elle attend dans la zone de saisie, que l'utilisateur la complète et l'envoie. |
| **Dans les autres langues** | La question par langue (`question_l`), à côté du libellé : chacun interroge l'assistant dans sa langue. |

La question ouvre une **nouvelle conversation** — celle en cours reste dans l'historique — et part avec le contexte de la page comme toute question : l'écran, ses filtres, la ligne cliquée. Tant qu'une réponse arrive, rien n'est interrompu : la question attend dans la zone de saisie. L'étape termine la chaîne, comme l'ouverture d'une page : l'attention de l'utilisateur passe à la conversation.

L'entrée n'est proposée qu'à un utilisateur autorisé à converser (`ai:chat`), sur une installation dont l'assistant est activé ; dans la [vue Lecture](./views.md#reader), un bouton qui interroge l'assistant affiche sa marque (✦) quand il ne désigne pas d'icône. Quand l'assistant exécute lui-même une action d'écran pour l'utilisateur, il ignore cette étape : seul un navigateur ouvre la conversation.

### Types composites

| Type | Rôle |
|---|---|
| **`chain`** | Une liste d'étapes exécutées dans l'ordre, avec un contexte commun. |
| **`if`** | Exécute `then_steps` ou `else_steps` selon une condition : une `source`, un opérateur (`equals`, `not_equals`, `has_rows`, `no_rows`, `truthy`, `falsy`, `greater_than`, `less_than`) et une `value`. |
| **`loop`** | Exécute `steps` pour chaque élément d'une liste tirée du contexte (en général les lignes d'une étape précédente). |
| **`return`** | Recopie des valeurs du contexte dans les champs du formulaire — en fin de chaîne, pour afficher des valeurs calculées. |

**Englober dans une chaîne** place une action existante dans une `chain`, pour ajouter des étapes autour.

---

## Valeurs transmises à une action \{#binds\}

`run_query`, `call_api`, `call_plugin`, `call_action`, `navigate` et `send_notification` reçoivent une liste de `param_binds` : pour chaque paramètre de la cible, une **value** fixe, ou une **source** lue au moment de l'appel — colonne de la ligne, champ du formulaire, `INPUT.<nom>`, `<étape>.first_row.<COLONNE>`, ou une source intégrée comme `#LOGIN_USER#` / `#SYSDATE#` — avec une valeur **default** facultative. Voir [Liaison de paramètres](../queries/parameter-binding.md).

Dans l'éditeur d'action, la liste s'intitule **Valeurs passées**. Chaque ligne nomme le paramètre, puis **Fixe** — une valeur écrite là — ou **Prise dans** — choisie parmi les colonnes de l'enregistrement, ce que le service a reçu, ce qu'une étape précédente a renvoyé, ou l'utilisateur connecté / la date du jour —, avec **une valeur à utiliser quand celle-ci est vide**. Sans aucune ligne : *Rien n'est passé : l'exécution se fait sans aucune valeur.*

### Saisie préalable \{#prompt\}

`run_query`, `call_api`, `call_plugin`, `call_action`, `navigate` et `chain` peuvent ouvrir un petit formulaire **avant** de s'exécuter :

| Champ | Rôle |
|---|---|
| **prompt_fields** | Les valeurs à demander — chacune avec son nom, son libellé, son entrée du dictionnaire, sa valeur par défaut, ses indicateurs obligatoire / masqué / lecture seule et ses conditions. |
| **prompt_title** (et ses textes dans les autres langues) | Le titre de la fenêtre ; à défaut, le libellé de l'action. |
| **prompt_cols** | Le nombre de colonnes du formulaire (2 par défaut). |

La **Valeur par défaut** d'un champ peut désigner un jour relatif à la date du jour : `today`, `today-7`, `today+30` — le champ s'ouvre sur ce jour (le premier jour d'un contrôle, une semaine en arrière ; une échéance, un mois plus tard). Une case à cocher affiche **Oui** ou **Non** à côté d'elle, pour qu'une question comme *Indiquer seulement ce qui serait fait* se lise correctement.

Un champ à liste — une énumération ou un lookup — qui n'est pas obligatoire propose un choix vide. **Choix vide** (`empty_label`) indique ce que signifie l'absence de valeur — *Toutes les sociétés* —, et **Traductions du choix vide** (`empty_label_l`) le donne dans les autres langues ; laissé vide, le choix vide affiche la description de la liste elle-même, sinon *(aucun)*.

Les valeurs saisies sont disponibles sous `INPUT.<nom>` pour l'action et pour toutes les étapes suivantes de la même chaîne. **Annuler** arrête la chaîne sans erreur.

### Le libellé dans les autres langues \{#translations\}

L'éditeur d'une action présente les champs de son type — répartis en deux onglets, **General** et **Prompt**, quand l'action peut demander des valeurs au préalable. Sous les textes d'un onglet, le bloc **Dans les autres langues** les donne dans chacune des autres langues : une ligne par langue, une zone par texte de l'onglet — le libellé, la question d'une confirmation et son bouton de validation, un message, une question à l'assistant, le titre d'une fenêtre de suivi et sa question d'arrêt. Une zone vide affiche en grisé le texte tel qu'écrit ; laissée vide, c'est ce texte que lit l'utilisateur (*Laissé vide, le texte ci-dessus est affiché.*). Le titre de la saisie préalable se renseigne de la même façon dans l'onglet **Prompt**.

Le bloc propose les langues de l'interface, plus celles que l'action porte déjà. Avec une seule autre langue, il reste ouvert ; avec plusieurs, il s'affiche replié et son titre indique combien de textes sont renseignés (*3 sur 8 renseignés*) — un clic l'ouvre.

L'utilisateur lit le libellé dans sa langue partout où l'action apparaît : entrée du menu de ligne, bouton de barre d'outils ou d'onglet, étape d'une chaîne ; la confirmation, le message ou la fenêtre aussi. Les textes s'enregistrent comme avant (`l`, `message_l`, `confirm_l`, `question_l`…).

<svg viewBox="0 0 1200 490" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="aclt-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="aclt-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="aclt-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="aclt-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="454" rx="14" fill="url(#aclt-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Menu contextuel de ligne</text>
  <rect x="936" y="32" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="948.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="220" y1="64" x2="980" y2="64" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="86" fill="#4a9eff" fontSize="9.5" fontFamily="ui-monospace, monospace">Menu contextuel de ligne</text>
  <text x="389.36" y="86" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">›  Ask the assistant</text>
  <text x="240" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <rect x="240" y="113" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="127.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="250" y="127.5" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">ask_assistant</text>
  <text x="334.57" y="127.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Demander à l’assistant</text>
  <text x="948" y="127.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">▾</text>
  <text x="240" y="150" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ID</text>
  <rect x="240" y="155" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="169.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">ask</text>
  <text x="606.0" y="150" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIBELLÉ</text>
  <rect x="606.0" y="155" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="169.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <text x="240" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DROIT</text>
  <rect x="240" y="197" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="211.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif">e.g. invoice.resend</text>
  <text x="606.0" y="192" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PROPOSÉE SI</text>
  <rect x="606.0" y="197" width="354.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="211.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">STATUS = Rejected</text>
  <text x="240" y="234" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">QUESTION</text>
  <rect x="240" y="239" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="253.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Why was invoice &#123;DOC&#125; &#123;DCT&#125; rejected, and what should I do? Status: &#123;STATUS&#125;. Message: &#123;MESSAGE&#125;.</text>
  <text x="240" y="273" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Ce qui est demandé à l’assistant ; une colonne de la ligne s’écrit entre accolades : &#123;NAME&#125;.</text>
  <text x="240" y="288" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVOYER AUSSITÔT</text>
  <rect x="240" y="299" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,304.5 L244.8,306.8 L248.8,302" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="308" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">activé</text>
  <text x="240" y="326" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Désactivé : la question attend dans la conversation que l’utilisateur la complète et l’envoie.</text>
  <rect x="240" y="340" width="720" height="74" rx="8" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="4 3"/>
  <text x="252" y="357" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DANS LES AUTRES LANGUES</text>
  <text x="397.5656" y="357" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Laissé vide, le texte ci-dessus est affiché.</text>
  <text x="252" y="392" fill="#cbd5e1" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Français</text>
  <text x="330" y="373" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Libellé</text>
  <rect x="330" y="378" width="304.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="340" y="392.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Demander à l’assistant</text>
  <text x="644.0" y="373" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Question</text>
  <rect x="644.0" y="378" width="304.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="654.0" y="392.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Pourquoi la facture &#123;DOC&#125; &#123;DCT&#125; a-t-elle été rejetée, et que faire ?</text>
  <line x1="220" y1="428" x2="980" y2="428" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="440" width="122" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="301.0" y="454.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer l'action</text>
  <rect x="370" y="440" width="156" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="448.0" y="454.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Englober dans une chaîne</text>
  <rect x="900" y="440" width="60" height="22" rx="5" fill="url(#aclt-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="930.0" y="454.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fermer</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Type d’étape</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses champs suivent</text>
  <line x1="200" y1="129.0" x2="240" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Droit</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">accordé par l’application</text>
  <line x1="200" y1="213.0" x2="240" y2="210" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="20" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Question</text>
  <text x="30" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">&#123;COLONNE&#125; prise dans la ligne</text>
  <line x1="200" y1="297.0" x2="240" y2="272" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="20" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dans les autres langues</text>
  <text x="30" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une ligne par langue</text>
  <line x1="200" y1="387.0" x2="240" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="1000" y="188" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="203" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Proposée si</text>
  <text x="1010" y="216" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sur certaines lignes</text>
  <line x1="1000" y1="205.0" x2="960" y2="212" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Envoyer aussitôt</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sinon : laissée dans la saisie</text>
  <line x1="1000" y1="307.0" x2="300" y2="304" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
  <rect x="1000" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Libellé et question</text>
  <text x="1010" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : le texte tel qu’écrit</text>
  <line x1="1000" y1="387.0" x2="950" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#aclt-arrow)"/>
</svg>

---

## Services \{#shared\}

Une action utilisée par plusieurs écrans se définit une seule fois sous forme de **service**, dans **Liberty Next → Logique → Services** : un identifiant, un libellé, une description, des entrées déclarées et ses étapes (les mêmes types d'actions), dessinées en flux dans le concepteur de service — voir [Services](../services.md).

Un écran l'exécute avec `call_action` : `ref` désigne le service (le champ s'intitule *Action partagée*), et ses `param_binds` alimentent les valeurs `INPUT.<param>` du service.

---

## Exemples

### Recalculer, puis recharger la grille

```toml
[[screens.crm.customers.actions]]
type  = "chain"
id    = "recompute"
label = "Recalculer les soldes"
steps = [
  { type = "run_query", id = "compute", connector = "crm", query = "compute_balances" },
  { type = "refresh",   id = "reload" },
  { type = "notify",    id = "done", message = "Soldes recalculés.", tone = "ok" },
]
```

### Confirmer avant de supprimer

```toml
[[screens.crm.customers.row_menu]]
type  = "chain"
id    = "delete_customer"
label = "Supprimer le client"
steps = [
  { type = "confirm", id = "ask", message = "Supprimer ce client et ses affaires ?", confirm_label = "Supprimer" },
  { type = "run_query", id = "delete", connector = "crm", query = "customers_delete",
    param_binds = [{ param = "CUSTOMER_ID", source = "CUSTOMER_ID" }] },
  { type = "refresh", id = "reload" },
]
```

**Annuler** sur la confirmation arrête la chaîne : rien n'est supprimé.

### Renvoyer les factures cochées

```toml
[[screens.billing.invoices.selection_actions]]
type  = "chain"
id    = "resend"
label = "Renvoyer"
visible_when = [{ field = "STATUS", value = "Rejected" }]
steps = [
  { type = "confirm", id = "ask", message = "Renvoyer {SELECTION.count} facture(s) ?", confirm_label = "Renvoyer" },
  { type = "call_plugin", id = "send", callable = "billing.send:resend",
    param_binds = [{ param = "keys", source = "SELECTION.keys" }], bind_result = true },
  { type = "follow", id = "progress", callable = "billing.send:resend_state",
    param_binds = [{ param = "job_id", source = "send.first_row.job_id" }] },
  { type = "refresh", id = "reload" },
]
```

Une fois des lignes cochées, le bouton affiche **Renvoyer (n)**, *n* ne comptant que les factures rejetées ; la fonction reçoit leurs clés en un seul appel, et la fenêtre suit le renvoi jusqu'à son terme.

### Interroger l'assistant sur une facture rejetée

```toml
[[screens.billing.invoices.row_menu]]
type     = "ask_assistant"
id       = "ask"
label    = "Ask the assistant"
l        = { fr = "Demander à l'assistant" }
question = "Why was invoice {DOC} {DCT} rejected, and what should I do? Status: {STATUS}. Message: {MESSAGE}."
question_l = { fr = "Pourquoi la facture {DOC} {DCT} a-t-elle été rejetée, et que faire ? Statut : {STATUS}. Message : {MESSAGE}." }
visible_when = [{ field = "STATUS", value = "Rejected" }]
```

La dernière entrée du menu de ligne ouvre une nouvelle conversation, la question déjà envoyée avec les valeurs de la facture ; avec `send = false`, l'utilisateur la complète d'abord.

### Ouvrir les affaires d'un client

```toml
[[screens.crm.customers.row_menu]]
type        = "navigate"
id          = "view_deals"
label       = "Voir les affaires"
connector   = "crm"
screen      = "deals"
param_binds = [{ param = "CUSTOMER_ID", source = "CUSTOMER_ID" }]
```

L'écran **deals** s'ouvre avec ses filtres alimentés par les liaisons.

### Renseigner les colonnes d'audit

Pour des colonnes `CREATED_BY` / `CREATED_AT`, aucun hook n'est nécessaire : les règles `LOGIN` et `SYSDATE` du dictionnaire, ou les jetons `{{LOGIN}}` / `{{SYSTIMESTAMP}}` dans la requête d'insertion, les renseignent côté serveur — voir [Dictionnaire → Règles](../../dictionary.md#rules). Pour historiser chaque écriture dans une table, renseigner `audit_table` à l'étape *Ce qu'il est*.

---

## Enregistrement

Les sections Actions et Menu de ligne modifient les listes de l'écran ; **Enregistrer** dans le Concepteur d'écran les écrit avec le reste de l'écran et recharge la configuration — le clic suivant exécute la nouvelle version.

---

## Erreurs fréquentes

| Erreur | Conséquence | Correction |
|---|---|---|
| Deux entrées de barre d'outils censées s'enchaîner. | Ce sont deux boutons distincts. | Regrouper les étapes dans une seule `chain`. |
| Une action de barre d'outils qui lit une colonne de ligne (`source = "CUSTOMER_ID"`). | La barre d'outils n'a pas de ligne : la valeur est le paramètre ou le filtre de l'écran de ce nom, tel qu'à la dernière exécution, sinon vide. | Déplacer l'action dans le menu de ligne, en faire une [action sur plusieurs lignes](#selection), ou demander la valeur par une saisie préalable (`INPUT.CUSTOMER_ID`). |
| Une action sur plusieurs lignes sur un écran sans colonne clé. | Aucune case à cocher, aucun bouton. | Marquer les colonnes clés à l'étape *Grille*. |
| Un bouton `call_plugin` qu'un utilisateur ne voit pas. | Il n'a pas la permission de la fonction : l'action ne lui est pas proposée. | Accorder sur son rôle l'entrée de l'écran en lecture et modification, ou la permission `plugin:<fonction>`. |
| Un bouton doté d'un **Droit** que personne ne voit, superutilisateurs compris. | Les **Droits depuis** de l'écran ne l'accordent pas (ou ne peuvent pas être lus). | Accorder le droit dans l'application, ou vérifier la clé saisie dans **Droit**. |
| *Demander à l’assistant* absent du menu de ligne. | L'utilisateur n'a pas `ai:chat`, ou l'assistant est désactivé. | Accorder la règle *Assistant IA* sur son rôle ; activer l'assistant (Liberty Next → Administrer → App → Assistant IA). |
| `confirm` placé après la suppression. | La question arrive une fois la ligne supprimée. | `confirm` en premier dans la chaîne. |
| Une étape lit `<id>.first_row.X` d'une étape sans `bind_result`. | La valeur est vide. | Activer `bind_result` sur l'étape qui produit les lignes. |
| `value = "#LOGIN_USER#"`. | Le texte est écrit tel quel. | Passer par `source`. |

---

## Pour aller plus loin

- [Onglets imbriqués](./nested-tabs.md) — intégrer le formulaire ou la grille d'un autre écran dans un onglet de dialogue.
- [Liaison de paramètres](../queries/parameter-binding.md) — `param_binds`, sources intégrées et jetons.
- [Notifications](../../../nomaflow/notifications.md) — les règles déclenchées par `send_notification`.
