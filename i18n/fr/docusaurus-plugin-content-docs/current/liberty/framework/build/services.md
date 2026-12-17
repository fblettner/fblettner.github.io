---
title: Services
description: "Logique → Services dans Liberty Next : un service est un enchaînement d'étapes — requêtes, appels de points d'accès, fonctions de plugin, conditions, boucles, arrêt sur une erreur — dessiné de haut en bas et modifié à côté ; chaque appel indique ce qui le suit (rappel, attendu), une entrée peut être obligatoire ou être une liste de lignes, les étiquettes permettent à une application d'exécuter un service par son nom ; Exécuter l'essaie, Exposer en fait un point d'accès d'API, et un service dont les points d'accès travaillent dans une session s'exécute sur le serveur avec une session par connecteur."
keywords: [Liberty Next, services, actions partagées, concepteur de flux, low-code, étapes, condition, boucle, arrêter sur une erreur, rappelé quand, attendu, contient, avertissements, entrée obligatoire, entrée liste, champs de chaque ligne, étiquettes, exécution par le nom, session, exécuter, exposer, point d'accès d'API, service composé, orchestration]
---

# Services

Un **service** compose plusieurs étapes en un seul appel : lire une ligne, la contrôler, appeler un point d'accès, bifurquer selon la réponse, écrire, répondre. Il se construit en le dessinant — sans code — et s'utilise de trois façons : un écran l'appelle depuis un bouton ; il est **exposé comme point d'accès d'API**, qu'une tâche, l'assistant ou un système extérieur appelle comme un autre ; ou une application l'exécute par son nom — les intégrations ERP de NomaUBL dans Liberty exécutent ainsi les services étiquetés `erp`.

Accès : **Liberty Next → Logique → Services**, pour les superutilisateurs et les développeurs (`liberty:develop` — voir [Développeurs](secure/developers.md)). Un écran appelle un service avec `call_action` ; voir [Actions et cycle de vie](./screens/actions-and-lifecycle.md) pour les actions d'un écran.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 552" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="522" rx="14" fill="url(#svd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12.5" fontWeight="700" fontFamily="system-ui, sans-serif">Service ·</text>
  <text x="300" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Saisir une commande</text>
  <text x="437.68" y="44" fill="#64748b" fontSize="10" fontFamily="ui-monospace, monospace">enter_order</text>
  <rect x="1036" y="30" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1047.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⤡</text>
  <rect x="1062" y="30" width="22" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1073.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <line x1="220" y1="62" x2="1100" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="72" width="95" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="73" width="43" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="262.5" y="86.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Flux</text>
  <line x1="285" y1="77" x2="285" y2="89" stroke="#334155" strokeWidth="1"/>
  <text x="310.0" y="86.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Liste</text>
  <rect x="690" y="114" width="80" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="730.0" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">−   100%   +</text>
  <rect x="254" y="116" width="155" height="24" rx="7" fill="rgba(74,158,255,0.14)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="266" y="131.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">▶</text>
  <text x="282" y="131.5" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Début</text>
  <text x="318.0" y="131.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">CUSTOMER, LINES</text>
  <line x1="270" y1="140" x2="270" y2="162" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="151.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="154.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="162" width="500" height="68" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="270" cy="182" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="270" y="185" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">1</text>
  <rect x="284" y="171" width="22" height="22" rx="5" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="295" y="186" fill="#4ade80" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◎</text>
  <text x="316" y="180" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ouvrir l'écran de saisie</text>
  <text x="316" y="193" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Point d'accès · erp.entry_open</text>
  <rect x="679" y="174" width="65" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="711.5799999999999" y="185" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">› Déplier</text>
  <rect x="255" y="202" width="498" height="27" fill="rgba(255,255,255,0.03)"/>
  <line x1="254" y1="202" x2="754" y2="202" stroke="#1f2937" strokeWidth="1"/>
  <text x="298" y="219" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ATTENDU</text>
  <text x="358" y="219" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="420.64320000000004" y="219" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contient</text>
  <text x="462.7232" y="219" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ENTRY</text>
  <text x="497.6632" y="219" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">— sinon arrêter</text>
  <text x="573.0632" y="219" fill="#94a3b8" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">L'écran de saisie ne s'est pas ouvert</text>
  <line x1="270" y1="230" x2="270" y2="252" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="241.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="244.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="252" width="500" height="84" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="270" cy="272" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="270" y="275" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <rect x="284" y="261" width="22" height="22" rx="5" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="295" y="276" fill="#4ade80" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◎</text>
  <text x="316" y="270" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">La commande et ses lignes, OK</text>
  <text x="316" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Point d'accès · erp.entry_ok</text>
  <rect x="679" y="264" width="65" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="711.5799999999999" y="275" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">› Déplier</text>
  <rect x="255" y="292" width="498" height="43" fill="rgba(255,255,255,0.03)"/>
  <line x1="254" y1="292" x2="754" y2="292" stroke="#1f2937" strokeWidth="1"/>
  <text x="298" y="309" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RAPPEL</text>
  <text x="358" y="309" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="420.64320000000004" y="309" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contient</text>
  <text x="462.7232" y="309" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ENTRY</text>
  <text x="497.6632" y="309" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">→ rappelé</text>
  <text x="544.5032" y="309" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">press_ok</text>
  <text x="298" y="325" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ATTENDU</text>
  <text x="358" y="325" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="420.64320000000004" y="325" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contient</text>
  <text x="462.7232" y="325" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">TOTALS</text>
  <text x="503.8512" y="325" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">— sinon arrêter</text>
  <text x="579.2512" y="325" fill="#94a3b8" fontSize="8.5" fontStyle="italic" fontFamily="system-ui, sans-serif">La commande n'a pas été acceptée : …</text>
  <line x1="270" y1="336" x2="270" y2="358" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="347.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="350.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="358" width="500" height="68" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="270" cy="378" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="270" y="381" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">3</text>
  <rect x="284" y="367" width="22" height="22" rx="5" fill="none" stroke="#fb923c" strokeWidth="1.1"/>
  <text x="295" y="382" fill="#fb923c" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◇</text>
  <text x="316" y="376" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Numérotée par le serveur ?</text>
  <text x="316" y="389" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Condition · read.first_row.NUMBER truthy</text>
  <rect x="627" y="370" width="117" height="16" rx="8" fill="none" stroke="#334155" strokeWidth="1"/>
  <text x="685.4" y="381" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">› Déplier · 2 étapes</text>
  <rect x="255" y="398" width="498" height="27" fill="rgba(255,255,255,0.03)"/>
  <line x1="254" y1="398" x2="754" y2="398" stroke="#1f2937" strokeWidth="1"/>
  <text x="298" y="415" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CONDITION</text>
  <text x="358" y="415" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">read.first_row.NUMBER</text>
  <text x="473.9552" y="415" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">est renseigné</text>
  <text x="539.8352" y="415" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">— Vrai : 1 · Faux : 1</text>
  <line x1="270" y1="426" x2="270" y2="448" stroke="#334155" strokeWidth="2"/>
  <circle cx="270" cy="437.0" r="7" fill="#0d1220" stroke="#475569" strokeWidth="1"/>
  <text x="270" y="440.4" fill="#94a3b8" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+</text>
  <rect x="254" y="448" width="119" height="24" rx="7" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.50)" strokeWidth="1.2"/>
  <text x="266" y="463.5" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">⚑</text>
  <text x="282" y="463.5" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Réponse</text>
  <text x="329.2" y="463.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">NUMBER</text>
  <rect x="240" y="104" width="540" height="382" rx="8" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <rect x="796" y="72" width="284" height="414" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="810" y="92" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le service</text>
  <text x="810" y="112" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIBELLÉ</text>
  <rect x="810" y="117" width="256" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="820" y="130.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Saisir une commande</text>
  <text x="810" y="153" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ÉTIQUETTES</text>
  <rect x="810" y="158" width="256" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="820" y="171.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">erp</text>
  <text x="810" y="191" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">erp : proposé aux intégrations ERP</text>
  <text x="810" y="212" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Entrées</text>
  <rect x="810" y="220" width="256" height="150" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="820" y="236" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">NOM</text>
  <rect x="820" y="241" width="236" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="254.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">LINES</text>
  <text x="820" y="275" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIBELLÉ</text>
  <rect x="820" y="280" width="236" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="293.5" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Lignes de la commande</text>
  <text x="820" y="314" fill="#64748b" fontSize="7.5" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">CHAMPS DE CHAQUE LIGNE</text>
  <rect x="820" y="319" width="236" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="830" y="332.5" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">ITEM, QTY, PRICE</text>
  <rect x="820" y="350" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M822.5,355.5 L824.8,357.8 L828.8,353" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="837" y="359" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Obligatoire — le service refuse de s'exécuter sans elle</text>
  <line x1="220" y1="498" x2="1100" y2="498" stroke="#1f2937" strokeWidth="1"/>
  <rect x="930" y="508" width="70" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="965.0" y="522.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="1006" y="508" width="76" height="22" rx="5" fill="url(#svd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1044.0" y="522.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="20" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Début</text>
  <text x="30" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les entrées du service</text>
  <line x1="200" y1="129.0" x2="260" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="178" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="193" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étapes numérotées</text>
  <text x="30" y="206" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'une sous l'autre</text>
  <line x1="200" y1="195.0" x2="260" y2="190" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Contrôles en clair</text>
  <text x="30" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rappel / attendu, sous la carte</text>
  <line x1="200" y1="279.0" x2="294" y2="309" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="340" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une condition repliée</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">se déplie en ses voies</text>
  <line x1="200" y1="357.0" x2="294" y2="378" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="20" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le + entre deux étapes</text>
  <text x="30" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ajoute une étape à cet endroit</text>
  <line x1="200" y1="437.0" x2="263" y2="434" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="216" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="231" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étiquettes</text>
  <text x="1130" y="244" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">comment une application le trouve</text>
  <line x1="1120" y1="233.0" x2="1066" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Champs de chaque ligne</text>
  <text x="1130" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une entrée liste</text>
  <line x1="1120" y1="317.0" x2="1066" y2="329" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="338" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="353" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Obligatoire</text>
  <text x="1130" y="366" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">refus avant toute étape</text>
  <line x1="1120" y1="355.0" x2="1066" y2="355" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
  <rect x="1120" y="490" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="505" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <text x="1130" y="518" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">écrit et recharge</text>
  <line x1="1120" y1="507.0" x2="1082" y2="519" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svd-arrow)"/>
</svg>

---

## La liste \{#list\}

<svg viewBox="0 0 1320 310" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="276" rx="14" fill="url(#svl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Services</text>
  <rect x="941" y="30" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1010.5" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Recharger la config</text>
  <rect x="240" y="62" width="117" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="298.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouveau service</text>
  <text x="240" y="104" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Des services construits à partir d'étapes — requêtes, appels de points d'accès, fonctions de plugin, conditions, boucles.</text>
  <rect x="240" y="116" width="840" height="62" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="132" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="274" y="131" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">check_credit</text>
  <text x="274" y="143" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Contrôler l'encours</text>
  <text x="274" y="155" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">4 étape(s) · 2 entrée(s)</text>
  <text x="274" y="167" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">POST /api/http/studio/check_credit</text>
  <rect x="533" y="137.0" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="560.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécuter</text>
  <rect x="591" y="137.0" width="49" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="615.5" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exposer</text>
  <rect x="644" y="137.0" width="115" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="701.5" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher les usages</text>
  <rect x="763" y="137.0" width="139" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="832.5" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher les dépendances</text>
  <rect x="906" y="137.0" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="933.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Renommer</text>
  <rect x="964" y="137.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="986.0" y="150.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Cloner</text>
  <rect x="1012" y="137.0" width="58" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1041.0" y="150.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="240" y="184" width="840" height="50" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="200" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="274" y="199" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">close_order</text>
  <text x="274" y="211" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Clôturer une commande</text>
  <text x="274" y="223" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">3 étape(s) · 1 entrée(s)</text>
  <rect x="533" y="199.0" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="560.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécuter</text>
  <rect x="591" y="199.0" width="49" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="615.5" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exposer</text>
  <rect x="644" y="199.0" width="115" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="701.5" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher les usages</text>
  <rect x="763" y="199.0" width="139" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="832.5" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher les dépendances</text>
  <rect x="906" y="199.0" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="933.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Renommer</text>
  <rect x="964" y="199.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="986.0" y="212.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Cloner</text>
  <rect x="1012" y="199.0" width="58" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1041.0" y="212.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="240" y="240" width="840" height="40" rx="7" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="256" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="274" y="255" fill="#e2e8f0" fontSize="9.5" fontFamily="ui-monospace, monospace">reset_password</text>
  <text x="274" y="267" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">1 étape(s) · 1 entrée(s)</text>
  <rect x="533" y="250.0" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="560.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécuter</text>
  <rect x="591" y="250.0" width="49" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="615.5" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Exposer</text>
  <rect x="644" y="250.0" width="115" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="701.5" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher les usages</text>
  <rect x="763" y="250.0" width="139" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="832.5" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher les dépendances</text>
  <rect x="906" y="250.0" width="54" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="933.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Renommer</text>
  <rect x="964" y="250.0" width="44" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="986.0" y="263.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Cloner</text>
  <rect x="1012" y="250.0" width="58" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1041.0" y="263.5" fill="#f87171" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="20" y="62" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="77" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nouveau service</text>
  <text x="30" y="90" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un identifiant, puis le concepteur</text>
  <line x1="200" y1="79.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
  <rect x="20" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un clic sur la ligne</text>
  <text x="30" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre le concepteur</text>
  <line x1="200" y1="149.0" x2="240" y2="149" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
  <rect x="20" y="196" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Points d'accès servis</text>
  <text x="30" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listés une fois exposé</text>
  <line x1="200" y1="213.0" x2="272" y2="178" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les boutons d'une ligne</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">exécuter, exposer, usages…</text>
  <line x1="1120" y1="147.0" x2="1080" y2="147" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svl-arrow)"/>
</svg>

Chaque ligne donne l'identifiant du service, son libellé, son nombre d'étapes et d'entrées et, une fois le service exposé, les points d'accès qu'il sert (`POST /api/http/<connecteur>/<point d'accès>`). Un clic sur la ligne ouvre son concepteur. Sur une ligne : **Exécuter**, **Exposer**, **Rechercher les usages**, **Rechercher les dépendances**, **Renommer**, **Cloner**, **Supprimer**.

- **Nouveau service** demande son nom — *Son nom :*, *Clôturer la période* —, en déduit son identifiant (*Son identifiant technique sera cloturer_la_periode.*) et ouvre le concepteur du nouveau service, vide.
- **Renommer** et **Cloner** demandent le nouvel identifiant ; un renommage met aussi à jour les écrans qui appellent le service.
- **Supprimer** demande une confirmation : un écran qui appelle encore le service échoue alors au contrôle d'intégrité — d'où l'intérêt de **Rechercher les usages** avant.

---

## Le flux \{#flow\}

Le concepteur s'ouvre sur toute la fenêtre, sous le titre *Service ·* suivi du libellé du service, puis de son identifiant en petit, dans la vue **Flux** ; **Liste** présente le même service sous forme de formulaire — libellé, description, entrées, puis les étapes, une par ligne, avec **Ajouter une action**. **Enregistrer** écrit le service et recharge la configuration ; **Annuler** avec des modifications en cours propose de les enregistrer, de les abandonner ou de continuer.

Le flux se lit **de haut en bas** : **Début**, qui montre les entrées ; les étapes du service, numérotées l'une sous l'autre ; **Réponse**, qui montre ce que le service retourne. Chaque étape est une carte : son numéro, son libellé, son type et ce qu'elle appelle (`Point d'accès · erp.entry_ok`). Sous la carte, les contrôles de l'étape sont écrits en clair, un par ligne : *Rappel : form on top contient ENTRY → rappelé press_ok*, *Attendu : form on top contient TOTALS — sinon arrêter …* ou, pour une condition, son test et le nombre d'étapes de chaque côté. Rien n'est déplié à l'ouverture. La disposition découle de la structure du service : rien n'est placé à la main, et le zoom (− / % / +) est mémorisé sur le poste.

- **Un clic sur une carte** ouvre l'étape dans le panneau latéral, sous le chemin *service › étape* : son **Type**, sa cible — **Connecteur** et **Requête** pour une requête (le crayon ouvre la requête), sinon le point d'accès, la fonction ou le service —, son **Id** et son **Libellé**, **Arrêter en cas d'erreur**, **Garder le résultat**, ses **Valeurs passées** — voir [Valeurs passées](#values) — et, pour une requête, un point d'accès ou une fonction, ce qui suit son appel — voir [Ce qui suit un appel](#after-call). La corbeille de la carte supprime l'étape.
- **Déplier**, à droite d'une carte, dessine l'étape en entier sous elle — voir [Une étape dépliée](#unfolded) ; **Replier** revient aux lignes en clair. Une condition, une boucle ou un groupe indique le nombre d'étapes qu'il contient (*Déplier · 4 étapes*).
- **Le + entre deux étapes**, comme sur chaque lien d'un flux déplié, ouvre la liste des types d'étape — **Requête**, **Point d'accès**, **Fonction**, **Service**, **Condition**, **Pour chaque**, **Message**, **Notification**, **Réponse**, **Arrêter sur une erreur** — et ajoute celui choisi à cet endroit.
- **Sans sélection** — un clic sur **Début** —, le panneau modifie *Le service* : **Libellé**, **Description**, **Étiquettes**, **Entrées** et **Questions posées d'abord** — voir [Entrées et questions](#inputs) et [Étiquettes](#tags).

| Étape | Rôle |
|---|---|
| **Requête** | Exécute une requête d'un connecteur. |
| **Point d'accès** | Appelle un point d'accès d'API. Si le point d'accès indique où se trouvent ses lignes, les étapes suivantes les lisent par nom de colonne : `<étape>.first_row.<COLONNE>`, `<étape>.rows`. |
| **Fonction** | Appelle une fonction du plugin d'une application, choisie dans une liste regroupée par application et par module — le même sélecteur que l'[étape Python](../../nomaflow/steps.md#python) d'une tâche. |
| **Service** | Appelle un autre service. |
| **Condition** | Bifurque selon un test. |
| **Pour chaque** | Répète ses étapes pour chaque ligne. |
| **Message**, **Notification** | Informe l'utilisateur, ou envoie une règle de notification — voir [plus bas](#notification). |
| **Réponse** | Indique ce que le service retourne. |
| **Arrêter sur une erreur** | L'exécution s'arrête à cet endroit et échoue, avec le message de l'étape pour erreur — `{INPUT.x}` et `{<étape>.first_row.<col>}` remplis : `Le formulaire n'est pas passé au suivant : {liste.first_row.FORM}`. Placée après une condition, c'est le contrôle qui refuse ; un point d'accès servi par le service renvoie ce message comme son refus. L'arrêt a lieu quel que soit **Arrêter en cas d'erreur**. |

### Une étape dépliée \{#unfolded\}

<svg viewBox="0 0 1320 306" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="svu-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="svu-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="svu-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="svu-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="276" rx="14" fill="url(#svu-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="36" width="840" height="240" rx="9" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <circle cx="256" cy="56" r="8" fill="rgba(255,255,255,0.06)"/>
  <text x="256" y="59" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <rect x="270" y="45" width="22" height="22" rx="5" fill="none" stroke="#4ade80" strokeWidth="1.1"/>
  <text x="281" y="60" fill="#4ade80" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">◎</text>
  <text x="302" y="54" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">La commande et ses lignes, OK</text>
  <text x="302" y="67" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">Point d'accès · erp.entry_ok</text>
  <rect x="1005" y="48" width="65" height="16" rx="8" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1037.58" y="59" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄ Replier</text>
  <line x1="240" y1="76" x2="1080" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="87" width="150" height="38" rx="6" fill="#111827" stroke="#4ade80" strokeOpacity="0.6" strokeWidth="1"/>
  <text x="265" y="101" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">APPEL</text>
  <text x="265" y="115" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">La commande et ses lignes</text>
  <line x1="406" y1="106" x2="426" y2="106" stroke="#334155" strokeWidth="1.5"/>
  <rect x="426" y="94" width="180" height="24" rx="6" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1"/>
  <rect x="435" y="102.0" width="8" height="8" fill="none" stroke="#fb923c" strokeWidth="1.6" transform="rotate(45 439 106.0)"/>
  <text x="450" y="109.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="512.6432" y="109.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contient</text>
  <text x="554.7232" y="109.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">ENTRY</text>
  <text x="589.6632" y="109.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">?</text>
  <line x1="606.4232" y1="106" x2="626.4232" y2="106" stroke="#334155" strokeWidth="1.5"/>
  <line x1="626.4232" y1="82" x2="626.4232" y2="136" stroke="#334155" strokeWidth="2"/>
  <rect x="636.4232" y="73" width="31" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="651.9232" y="84.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <line x1="672.4232" y1="81" x2="686.4232" y2="81" stroke="#334155" strokeWidth="1.5"/>
  <rect x="686.4232" y="62" width="170" height="38" rx="6" fill="#111827" stroke="#fb923c" strokeOpacity="0.6" strokeWidth="1"/>
  <text x="695.4232" y="76" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">RAPPEL</text>
  <text x="695.4232" y="90" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">press_ok · BUTTON 4</text>
  <line x1="856.4232" y1="81" x2="870.4232" y2="81" stroke="#334155" strokeWidth="1.5"/>
  <rect x="870.4232" y="72" width="81" height="18" rx="9" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="910.7832" y="84.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">puis l'attendu</text>
  <rect x="636.4232" y="119" width="31" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="651.9232" y="130.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <line x1="672.4232" y1="127" x2="686.4232" y2="127" stroke="#334155" strokeWidth="1.5"/>
  <rect x="686.4232" y="118" width="81" height="18" rx="9" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="726.7832" y="130.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">puis l'attendu</text>
  <rect x="316" y="194" width="225" height="24" rx="6" fill="rgba(255,159,10,0.10)" stroke="rgba(255,159,10,0.50)" strokeWidth="1"/>
  <rect x="325" y="202.0" width="8" height="8" fill="none" stroke="#fb923c" strokeWidth="1.6" transform="rotate(45 329 206.0)"/>
  <text x="340" y="209.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Attendu :</text>
  <text x="386.84000000000003" y="209.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">form on top</text>
  <text x="449.48320000000007" y="209.0" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">contient</text>
  <text x="491.56320000000005" y="209.0" fill="#e2e8f0" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">TOTALS</text>
  <line x1="540.6912" y1="206" x2="560.6912" y2="206" stroke="#334155" strokeWidth="1.5"/>
  <line x1="560.6912" y1="182" x2="560.6912" y2="248" stroke="#334155" strokeWidth="2"/>
  <rect x="570.6912" y="173" width="31" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="586.1912" y="184.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Oui</text>
  <line x1="606.6912" y1="181" x2="620.6912" y2="181" stroke="#334155" strokeWidth="1.5"/>
  <rect x="620.6912" y="172" width="161" height="18" rx="9" fill="none" stroke="#475569" strokeWidth="1" strokeDasharray="3 2"/>
  <text x="701.3712" y="184.0" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">↓ 3 · Numérotée par le serveur ?</text>
  <rect x="570.6912" y="231" width="31" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="586.1912" y="242.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non</text>
  <line x1="606.6912" y1="239" x2="620.6912" y2="239" stroke="#334155" strokeWidth="1.5"/>
  <rect x="620.6912" y="220" width="200" height="38" rx="6" fill="#111827" stroke="#f87171" strokeOpacity="0.6" strokeWidth="1"/>
  <text x="629.6912" y="234" fill="#f87171" fontSize="7.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ARRÊT</text>
  <text x="629.6912" y="248" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Commande non acceptée : …</text>
  <rect x="619.6912" y="219" width="202" height="40" rx="6" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <rect x="838.6912" y="166" width="220" height="104" rx="8" fill="#1e293b" stroke="#334155" strokeWidth="1.2"/>
  <text x="850.6912" y="184" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Sinon arrêter avec</text>
  <text x="850.6912" y="198" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">L'erreur avec laquelle l'exécution</text>
  <text x="850.6912" y="208" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">s'arrête ; &#123;this.warnings&#125; et &#123;INPUT.x&#125;</text>
  <text x="850.6912" y="218" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">sont remplis.</text>
  <rect x="850.6912" y="226" width="196" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="860.6912" y="239.5" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Refusée : &#123;this.warnings&#125;</text>
  <text x="1046.6912" y="260" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="end" fontFamily="system-ui, sans-serif">Terminé</text>
  <line x1="821.6912" y1="239" x2="838.6912" y2="236" stroke="#4a9eff" strokeWidth="1" strokeDasharray="3 3"/>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">L'appel</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le point d'accès de l'étape</text>
  <line x1="200" y1="67.0" x2="256" y2="102" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rappelé quand</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un test sur la réponse de l'étape</text>
  <line x1="200" y1="157.0" x2="486" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="20" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Attendu</text>
  <text x="30" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qui doit être vrai, sinon arrêt</text>
  <line x1="200" y1="227.0" x2="316" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="1120" y="30" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Replier</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">retour aux lignes en clair</text>
  <line x1="1120" y1="47.0" x2="1068" y2="56" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="1120" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rappel</text>
  <text x="1130" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une fois, si Oui : press_ok</text>
  <line x1="1120" y1="117.0" x2="856.4232" y2="81" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une case cliquée</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un petit panneau, ses seuls champs</text>
  <line x1="1120" y1="217.0" x2="1058.6912" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#svu-arrow)"/>
</svg>

Dépliée, une étape de point d'accès est dessinée comme **ce qui suit son appel**, de gauche à droite : l'**Appel** ; puis le test du rappel, avec sa voie **Oui** — le rappel — et sa voie **Non** ; puis le test de l'attendu, avec l'étape suivante sur **Oui** et l'**Arrêt** sur **Non**. Un contrôle pas encore posé apparaît sous forme de bouton — **+ Rappelé quand…**, **+ Attendu…** — qui l'ajoute.

Un clic sur une case ouvre à côté d'elle un petit panneau limité à ses champs : le **Champ de la réponse**, le test et la **Valeur** pour un test ; le **Point d'accès rappelé** et ses valeurs pour le rappel ; le texte de l'arrêt. **Retirer ce contrôle** supprime le contrôle ; **Terminé** ferme le panneau.

Une **condition**, une **boucle** ou un **groupe** se déplie en son flux, de gauche à droite : une condition se divise en deux voies, **Vrai** et **Faux**, chaque étape étant une carte avec un **+** sur chaque lien. Son test se règle dans le même petit panneau, de même que le message d'une étape **Arrêter sur une erreur** placée à l'intérieur.

Une étape qui appelle **un autre service** se déplie sur les étapes de ce service, en lecture seule — *Service check_stock — lecture seule* —, avec **Ouvrir ce service**, qui ouvre son propre concepteur par-dessus celui-ci.

### Ce qui suit un appel \{#after-call\}

Un serveur ne fait pas toujours ce qui est demandé dès le premier appel : un formulaire peut retenir son OK sur un avertissement et rester affiché jusqu'à un nouvel OK, ou bien passer au formulaire suivant. Une étape indique elle-même ce qui suit son appel, dans le panneau latéral ou dans les petits panneaux de l'étape dépliée :

| Section | Signification |
|---|---|
| **Rappelé quand** | Un test fait une fois après l'appel : s'il est vrai, l'étape est appelée de nouveau — **Point d'accès rappelé** (un point d'accès du même connecteur, avec ses valeurs : `press_ok`, un bouton pressé sans rien saisir) ou, laissé vide, *Celui-ci, avec ses valeurs*. La réponse du rappel devient celle de l'étape. Vide : jamais. |
| **Attendu** | Ce qui doit être vrai après l'appel (et le rappel). Sinon, l'exécution s'arrête et échoue avec **Sinon arrêter avec** — `{this.warnings}` et `{INPUT.x}` remplis ; vide, l'erreur indique ce qui n'était pas vrai. L'arrêt a lieu quel que soit **Arrêter en cas d'erreur**. Vide : rien n'est contrôlé. |

Dans leur source, `this.` désigne la réponse de l'étape elle-même : `this.first_row.<COLONNE>`, `this.rows`, `this.warnings` (*Ce dont le serveur a averti*) et `this.mapped.<nom>` pour chaque nom que le point d'accès donne à sa réponse dans **Correspondances de réponse** — proposé par son nom dans la liste : *form on top*.

| Étape | Rappelé quand | Attendu |
|---|---|---|
| **Point d'accès** | oui — ce point d'accès ou un autre du même connecteur | oui |
| **Fonction** | oui — la même fonction, avec les mêmes valeurs | oui |
| **Requête** | — | oui (`this.rows`, `this.first_row.<COLONNE>`) |

Les tests sont ceux d'une condition : **vaut**, **ne vaut pas**, **contient** (sans tenir compte de la casse — `W03B11A` est trouvé dans `P03B11_W03B11A_ZJDE0001`), **est renseigné**, **n'est pas renseigné**, **a des lignes**, **n'a pas de ligne**, **est supérieur à**, **est inférieur à**. Ils s'évaluent de la même façon dans le navigateur et sur le serveur.

**Avertissements.** Une étape de point d'accès garde ce dont le serveur a averti — le contenu des **Champs d'avertissement** du point d'accès — sous `<étape>.warnings`, l'appel restant valide. Une condition, une étape suivante ou le texte d'un arrêt peuvent le lire.

### Entrées et questions \{#inputs\}

Les **Entrées** — **Ajouter une entrée** — sont ce que le service reçoit de ce qui l'appelle. Chaque entrée est une carte :

| Champ | Signification |
|---|---|
| **Nom** | Le nom sous lequel les étapes la lisent (`SOCIETE`, lue par `INPUT.SOCIETE`). |
| **Libellé** | Le nom affiché là où le service est appelé (*Société*). |
| **Valeur par défaut** | Utilisée quand l'appelant n'en donne pas : une valeur, ou une valeur intégrée — l'utilisateur connecté, la date du jour… (`#LOGIN_USER#`, `#SYSDATE#`, `#NOW#`, `#CURRENT_TIME#`, `#LANGUAGE#`). |
| **À quoi elle sert** | Une phrase sur l'entrée (*La société dont la période est clôturée*). |
| **Champs de chaque ligne** | Pour une **entrée liste** : les champs de chacune de ses lignes, séparés par des virgules (`ITEM, QTY, PRICE`). Vide : une seule valeur. |
| **Obligatoire — le service refuse de s'exécuter sans elle** | Une exécution qui ne lui donne aucune valeur — et ne trouve pas de valeur par défaut — est refusée avant toute étape ; le message nomme l'entrée manquante. |

**Une entrée liste** reçoit des lignes : les lignes d'une commande, les échéances d'une facture. Une étape la transmet telle quelle à un point d'accès : un paramètre de type **Une liste de lignes** écrit son corps une fois par ligne (voir [Points d'accès d'API](./api-endpoints.md#rows)). Une fiche qui présente les entrées d'un service sous forme de champs libellés montre une entrée liste comme un champ par champ de ligne : `LINES.ITEM`, `LINES.QTY`…

Le contrôle des entrées obligatoires s'applique partout où le serveur exécute le service : **Exécuter**, un point d'accès servi par le service, une application qui l'exécute par son nom, un bouton d'écran qui confie l'exécution au serveur. Un point d'accès créé par **Exposer** déclare les mêmes entrées obligatoires.

**Questions posées d'abord** — **add** — sont les champs que l'utilisateur renseigne avant l'exécution du service, la même liste de champs que les questions du bouton d'un écran : un **Name** sous lequel les étapes lisent la réponse, un **Dictionary item** ou un **Label**, un **Format**, **Required**, une **Default value**…

### Étiquettes et exécution par le nom \{#tags\}

Les **Étiquettes** indiquent à quoi sert le service, tel qu'une application le cherche : des mots en minuscules, séparés par des virgules. `erp` propose le service aux [intégrations ERP](../../../nomaubl/management/erp-integrations.md) de NomaUBL dans Liberty, qui choisissent parmi les services étiquetés `erp` celui qui saisit une facture et celui qui donne son numéro.

Pour les concepteurs d'applications, le code d'une application — une fonction de son plugin — trouve et exécute des services sans les connaître à l'avance :

- `services_tagged(registry, tag)` (module `liberty.screens.actions`) retourne les services d'une étiquette, triés par libellé, chacun avec ses entrées — libellé, rôle, valeur par défaut, caractère obligatoire, champs de chaque ligne — pour alimenter une liste déroulante ou un formulaire ;
- `run_service(registry, ref, inputs)` exécute l'un d'eux par son identifiant. Le droit de l'utilisateur à demander l'exécution suffit, comme pour un point d'accès servi par le service : les étapes ne sont pas contrôlées une à une, mais le périmètre de données de l'utilisateur s'applique toujours. Exécutées par une tâche, les étapes ne sont pas restreintes. Une entrée obligatoire manquante ou un service inconnu donnent un résultat en échec dont l'erreur l'explique.

### Valeurs passées \{#values\}

Sous **Valeurs passées**, chaque paramètre de la cible de l'étape — la requête, le point d'accès, la fonction, le service appelé — reçoit une valeur, soit **Fixe** (écrite là), soit **Prise dans** une liste :

- les entrées du service (*Entrée · Société*) et les réponses à ses questions (*Réponse · …*) ;
- ce qu'une étape précédente de requête, de point d'accès ou de fonction a renvoyé : *first row of "Rechercher le client"*, complété par une colonne, ou *every row of "…"* ; quand cette étape lit la requête d'un écran, chaque colonne de sa première ligne est proposée à part (*EMAIL — first row of "Rechercher le client"*) ;
- l'enregistrement, et les valeurs intégrées : l'utilisateur connecté, la date du jour.

Une valeur choisie remplace le contenu du champ. Choisir le résultat d'une étape précédente coche de lui-même **Garder le résultat** sur cette étape. **+ une valeur à utiliser quand celle-ci est vide** prévoit une valeur de repli quand la source est vide à l'exécution. Dans le service enregistré, une entrée s'écrit `INPUT.<nom>` et le résultat d'une étape précédente `<étape>.first_row.<COLONNE>` ou `<étape>.rows`.

### L'étape Notification \{#notification\}

Une étape **Notification** envoie l'une des règles de [Logique → Notifications](../../nomaflow/notifications.md) dont le déclencheur est *Une action d'écran* : la règle fixe les destinataires et les canaux, l'étape fixe le moment.

| Champ | Contenu |
|---|---|
| **Règle de notification** | Les règles déclenchées « par une action », par libellé. Une règle désactivée est signalée *(désactivée)* et l'étape n'envoie rien tant qu'elle n'est pas réactivée ; une règle inexistante, ou d'un autre déclencheur, est signalée elle aussi — l'étape n'enverrait rien. Sans aucune règle de ce type, le champ invite à en créer une d'abord. |
| **Valeurs du message** | Les valeurs de l'enregistrement courant sont envoyées d'elles-mêmes. Chaque ligne ajoute ce que le message demande en plus : un **nom dans le message** (un `{nom}` de son objet, de son corps ou de son lien) et sa valeur ou sa source — ce que l'utilisateur a saisi (`INPUT.<nom>`), le résultat d'une étape précédente. |


---

## Exécuter \{#run\}

**Exécuter** essaie le service tel qu'il est enregistré : un champ par entrée (sa valeur par défaut en indication), puis **Exécuter** dans la fenêtre donne le résultat — *Terminé en N ms*, la **Réponse** qu'il donnerait comme point d'accès (ce qu'il retourne, avec ses messages), et les **Étapes exécutées**. Un service sans entrée s'exécute tel quel ; un échec affiche l'erreur de l'étape en cause.

:::warning[Les étapes s'exécutent réellement]
Une étape qui écrit, écrit. Un service qui modifie des données s'essaie sur un environnement de test, ou avec des entrées prévues pour cela.
:::

---

## Exposer comme point d'accès \{#expose\}

**Exposer** crée un point d'accès d'API servi par le service. Un écran, une action, une tâche, l'assistant ou un appelant extérieur l'appelle ensuite comme n'importe quel point d'accès.

| Champ | Signification |
|---|---|
| **Sur le connecteur** | Un connecteur d'API de l'installation, ou celui du Studio — `studio`, créé à la première utilisation. |
| **Nom du point d'accès** | L'identifiant du service par défaut. |
| **Il modifie des données** | À cocher si une étape écrit : l'assistant demande alors avant de l'appeler. |

Les entrées du service deviennent les paramètres du point d'accès — la fenêtre les rappelle, *Ses paramètres : …* ; un `INPUT.<nom>` lu par les étapes compte même si le service ne le déclare pas. Le connecteur proposé est celui du Studio s'il existe, sinon le premier connecteur d'API de l'installation. La fenêtre répond avec l'adresse et la permission : *Exposé : POST … — permission `api:<connecteur>:<point d'accès>`*.

**Le service s'exécute avec la permission du point d'accès** : qui peut appeler le point d'accès exécute toutes ses étapes, sans nouveau contrôle étape par étape — un service composé s'accorde en bloc. Le périmètre de données de l'appelant s'applique toujours à chaque requête. Ce que le service retourne est la réponse ; ses messages l'accompagnent ; une étape en échec est l'erreur du point d'accès.

Les entrées obligatoires du service sont des paramètres obligatoires du point d'accès : un appel qui ne les fournit pas est refusé avant toute exécution.

---

## Où un service s'exécute \{#where\}

| Appelé depuis | Exécution |
|---|---|
| **Exécuter**, un point d'accès servi par le service, l'assistant, le code d'une application | Sur le serveur, d'un seul tenant. |
| **Un bouton d'écran** | Dans le navigateur, étape par étape, chaque étape étant contrôlée selon les permissions de l'utilisateur — sauf si le service appelle un point d'accès qui travaille dans une **session** de son serveur (voir plus bas) : le navigateur confie alors toute l'exécution au serveur. Chaque étape reste contrôlée selon les permissions de l'utilisateur, et ce que les étapes ont gardé et retourné poursuit la chaîne de l'écran, comme si le navigateur les avait exécutées. |

**Une session par connecteur pour toute l'exécution.** Certains serveurs gardent quelque chose d'un appel à l'autre : l'AIS de JD Edwards garde le formulaire qu'un bouton a ouvert, et l'appel suivant agit dessus. Le connecteur d'API d'un tel serveur indique comment une session s'ouvre et se ferme (voir [Une session sur le serveur](../connectors.md#api-session)). Un service garde **une seule** session par connecteur et par serveur pendant toute son exécution : chaque étape qui appelle un point d'accès de ce connecteur y travaille, un service qu'il appelle la partage, et elle est fermée à la fin de l'exécution — terminée, refusée ou en échec. Ce que le serveur renvoie d'un appel à l'autre (pour AIS, la position dans la pile de formulaires) est conservé par la session : les étapes n'ont pas à se le transmettre.

---

## Où un service est utilisé \{#usage\}

**Rechercher les usages** liste les écrans qui appellent le service et les points d'accès qu'il sert ; un renommage les suit. Dans le [Studio](../studio.md), un service sélectionné éclaire les écrans qui l'appellent. Un service voyage dans un [paquet](./packages.md) avec les écrans et les points d'accès qui en ont besoin.

---

## Conseils & bonnes pratiques \{#tips\}

- Donner à chaque étape un nom qui dit ce qu'elle contient (`client`, `commandes_ouvertes`) : les étapes suivantes la lisent par ce nom.
- Placer les contrôles en premier et les écritures en dernier : une condition qui arrête tôt ne laisse rien à moitié fait.
- Donner à chaque appel susceptible d'échouer un **Attendu** dont le message parle à l'utilisateur : l'exécution s'arrête alors sur l'étape en cause, avec la raison, au lieu de continuer sur une réponse fausse.
- Cocher **Obligatoire** sur chaque entrée sans laquelle le service n'a pas de sens : le refus intervient avant le premier appel et nomme l'entrée.
- Exposer un service quand le même enchaînement sert à un écran **et** à une tâche ou à un système extérieur : une définition, une permission.
- Couvrir un service exposé par un cas de [test](./tests.md).

---

## Voir aussi

- [Vue d'ensemble et Studio](../studio.md) · [Points d'accès d'API](./api-endpoints.md) · [Tests](./tests.md) · [Une session sur le serveur](../connectors.md#api-session)
- [Actions et cycle de vie](./screens/actions-and-lifecycle.md) — les actions d'un écran.
