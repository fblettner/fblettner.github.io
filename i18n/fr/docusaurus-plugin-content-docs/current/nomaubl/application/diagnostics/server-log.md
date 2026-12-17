---
title: Journal du serveur
description: "L'écran Journal du serveur affiche la fin du fichier journal du serveur NomaUBL, des lignes les plus récentes aux plus anciennes, une ligne par entrée avec sa gravité, son module et son sous-module, relue toutes les 15 secondes — sans accès shell."
keywords: [NomaUBL, journal du serveur, fichier journal, fin de fichier, dépannage, gravité, module, trace de pile, serverLogFile, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Journal du serveur

L'écran **Journal du serveur** affiche la **fin du fichier journal du serveur NomaUBL**, des lignes les plus récentes aux plus anciennes : un administrateur suit ainsi l'activité du serveur — un traitement par lot, une recherche Peppol, une transformation en échec — sans ouvrir de session sur l'hôte. Accès : **IT → Journal du serveur**.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 326" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="266" rx="14" fill="url(#dgs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Journal du serveur</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">La fin du journal du serveur de NomaUBL, par gravité et par module.</text>
  <rect x="240" y="80" width="173" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Lire les derniers  512 Ko ▾</text>
  <rect x="806" y="83" width="154" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="883.0" y="95.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En direct (toutes les 15 s)</text>
  <text x="240" y="124" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">/opt/nomaubl/logs/nomaubl-prod.log · 0.2 Mo · 2012 lignes gardées sur 2012 lues dans les 512 derniers Ko</text>
  <rect x="240" y="136" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">N°</text>
  <text x="300" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">GRAVITÉ</text>
  <text x="380" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODULE</text>
  <text x="480" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOUS-MODULE</text>
  <text x="590" y="151.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <rect x="240" y="164" width="720" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2012</text>
  <rect x="300" y="168.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="318.5" y="179.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="380" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">SCHEDULER</text>
  <text x="480" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">BACKGROUND</text>
  <text x="590" y="179.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Status retrieval: 12 events, 12 matched</text>
  <rect x="240" y="192" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2011</text>
  <rect x="300" y="196.0" width="37" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="318.5" y="207.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">WARN</text>
  <text x="380" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PEPPOL</text>
  <text x="480" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">LOOKUP</text>
  <text x="590" y="207.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">0225:123456789 — SMP not reachable</text>
  <rect x="240" y="220" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2010</text>
  <rect x="300" y="224.0" width="41" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="320.5" y="235.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERROR</text>
  <text x="380" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="480" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">UBL</text>
  <text x="590" y="235.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">R42565_8811.xml : transformation failed</text>
  <rect x="240" y="248" width="720" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2009</text>
  <rect x="300" y="252.0" width="37" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="318.5" y="263.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="380" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">PROCESS</text>
  <text x="480" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">SEND</text>
  <text x="590" y="263.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">FA-2026-00123 sent, pending at the platform</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lire les derniers</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">64 Ko à 2048 Ko</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par entrée</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">gravité, module, sous-module</text>
  <line x1="200" y1="197.0" x2="240" y2="176" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1000" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Relu</text>
  <text x="1010" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">toutes les 15 secondes</text>
  <line x1="1000" y1="91.0" x2="960" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
  <rect x="1000" y="112" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="127" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qui a été lu</text>
  <text x="1010" y="140" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">fichier, taille, lignes gardées</text>
  <line x1="1000" y1="129.0" x2="820" y2="121" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgs-arrow)"/>
</svg>

---

## Commandes

| Commande | Effet |
|---|---|
| **Lire les derniers** | La part de la fin du fichier qui est lue : de `64 Ko` à `2048 Ko`, `512 Ko` par défaut. Quand le fichier est plus gros, l'augmenter pour remonter plus loin. |
| **En direct (toutes les 15 s)** | L'écran relit la fin du fichier toutes les 15 secondes. |
| **Outils de la grille** | Recherche, filtres avancés (gravité, module…), vues, regroupement, colonnes et export. |

Chaque ligne donne son numéro (**N°**), sa **Gravité** (`ERROR`, `WARN`, `INFO`, `DEBUG`), son **Module** et son **Sous-module** (`PROCESS`, `UBL`, `PEPPOL`, `SCHEDULER`…) et son **Message**. Les traces de pile restent **rattachées à la ligne qui les a produites** : un filtre sur `ERROR` conserve la trace complète. La ligne au-dessus de la grille indique le fichier lu, sa taille et le nombre de lignes gardées sur celles lues dans les derniers kilo-octets.

---

## Fichier lu

NomaUBL trouve le fichier de lui-même : le `nomaubl-<env>.log` du lanceur ou — sous Linux — le fichier vers lequel la sortie du serveur est redirigée. Quand le serveur s'exécute sous un autre lanceur, indiquer son chemin dans **Server log file** des [réglages globaux](../../configuration/system/global.md) ; vide, la détection automatique s'applique. Si aucun fichier n'est trouvé, l'écran le signale et renvoie vers ce réglage.

---

## Accès

Le journal du serveur est réservé au rôle administrateur de la facturation électronique. Voir [Rôles](../../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Partir de `ERROR` et `WARN`.** Filtrer sur la gravité pour ne garder que ce qui demande un examen, puis restreindre par module.
- **Suivre une exécution en direct.** Lancer un traitement ou un balayage et garder l'écran ouvert : les nouvelles lignes arrivent toutes les 15 secondes.
- **Augmenter *Lire les derniers* pour un événement plus ancien.** Les 512 Ko par défaut couvrent l'activité récente ; 1024 Ko ou 2048 Ko remontent plus loin.
