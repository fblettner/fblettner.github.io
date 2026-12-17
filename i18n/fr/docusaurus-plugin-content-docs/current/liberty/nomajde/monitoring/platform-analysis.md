---
title: Analyse de la plateforme
description: "Supervision → Analyse de la plateforme dans Nomajde : les serveurs JD Edwards EnterpriseOne tels que Server Manager les mesure maintenant — six chiffres, ce que disent les chiffres, les instances, les nœuds web et AIS, les processus du serveur d'entreprise, les fonctions métier —, les traitements batch (UBE) d'après les tables de traitements de JD Edwards, la capacité, les paramètres INI d'une instance, et l'analyse en rapport PDF et en classeur Excel."
keywords: [Nomajde, JD Edwards, JDE E1, analyse de la plateforme, Server Manager, instances, serveur d'entreprise, noyau, zombie, mémoire Java, serveur web, serveur AIS, fonctions métier, INI, jde.ini, comparer INI, traitements batch, UBE, F986110, F986114, file d'attente, attente en file, capacité, rapport PDF, classeur Excel]
---

# Analyse de la plateforme

**Supervision → Analyse de la plateforme** lit ce que Server Manager mesure maintenant et le présente comme une analyse : les chiffres, puis **ce que disent les chiffres** — les points à revoir en premier —, puis le détail par sujet, en six onglets : les serveurs et les fonctions métier tels que la console les voit au moment de la lecture, les **traitements batch** d'après les tables de traitements de JD Edwards, et la **capacité** de la plateforme. **Rapport (PDF)** et **Classeur (Excel)** produisent l'analyse sous forme de document à lire et de classeur de travail — voir [Rapport et classeur](#report).

La page s'ouvre aussitôt sur la lecture que conserve le serveur — la dernière, faite par la [tâche de lecture de la plateforme](../jobs.md#platform-reading) ou par la dernière actualisation, quel qu'en soit l'auteur — et l'en-tête indique son heure (*Mis à jour à 14:02*, avec le jour quand elle date d'avant aujourd'hui) : un chiffre ancien n'est jamais pris pour l'état présent. Le bouton d'actualisation (**↻**) lit en direct, quelle que soit la durée, affiche *Lecture…* pendant ce temps, et remplace la lecture conservée pour tous les utilisateurs. Tant qu'aucune lecture n'est conservée, la première ouverture lit en direct. Une lecture se poursuit quand on quitte la page : au retour, la page indique qu'elle lit, puis affiche la réponse dès qu'elle arrive. Les pages de la supervision — Synthèse de la plateforme, Architecture, Analyse de la plateforme, Performance et Audit de la base de données — partagent leurs lectures : ce qu'une page a lu, les autres l'affichent aussitôt, et ce qu'une page relit est à jour dans les autres.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 467" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="npfg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="npfg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="npfg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="npfg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="429" rx="14" fill="url(#npfg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Analyse de la plateforme</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Les serveurs JD Edwards tels que Server Manager les mesure maintenant, et ce que les chiffres désignent.</text>
  <text x="960" y="43" fill="#94a3b8" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Mis à jour à 14:02</text>
  <rect x="838" y="28" width="24" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="850.0" y="42.5" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">↻</text>
  <rect x="725" y="28" width="105" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="777.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Classeur (Excel)</text>
  <rect x="628" y="28" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="672.5" y="42.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Rapport (PDF)</text>
  <rect x="240" y="84" width="234" height="36" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="252" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vue d'ensemble</text>
  <text x="252" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les chiffres, ce qu'ils disent, les instances …</text>
  <rect x="482" y="84" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="494" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs</text>
  <text x="494" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Nœuds web et AIS, processus du serveur d'entre…</text>
  <rect x="724" y="84" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="736" y="99" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fonctions métier</text>
  <text x="736" y="112" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Appels, durées, délais dépassés et erreurs · 1…</text>
  <rect x="240" y="128" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="252" y="143" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Traitements batch (UBE)</text>
  <text x="252" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Traitements, durées, attentes en file, par UBE</text>
  <rect x="482" y="128" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="494" y="143" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Capacité</text>
  <text x="494" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Taille des serveurs, base, volume batch, tenda…</text>
  <rect x="724" y="128" width="234" height="36" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <text x="736" y="143" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres INI</text>
  <text x="736" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">L'INI d'une instance, lu ou comparé</text>
  <rect x="240.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">4 / 4</text>
  <text x="250.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">INSTANCES EN MARCHE</text>
  <rect x="361.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="371.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">36</text>
  <text x="371.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PROCESSUS SERVEUR</text>
  <rect x="482.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.0" y="198" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="492.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PROCESSUS ZOMBIES</text>
  <rect x="603.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="613.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">18</text>
  <text x="613.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">SESSIONS</text>
  <rect x="724.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="734.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">12 480</text>
  <text x="734.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">APPELS DE FONCTIONS MÉTIER</text>
  <rect x="845.0" y="178" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="855.0" y="198" fill="#e2e8f0" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <text x="855.0" y="213" fill="#64748b" fontSize="7" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DONT EN ERREUR</text>
  <text x="240" y="248" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QUE DISENT LES CHIFFRES</text>
  <circle cx="250" cy="273.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="277" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVEUR D'ENTREPRISE</text>
  <text x="410" y="277" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2 processus zombie(s) sur ENT_PD : à examiner avec les journaux du serveur d'entreprise.</text>
  <circle cx="250" cy="292.5" r="3.5" fill="#4a9eff"/>
  <text x="262" y="296" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FONCTIONS MÉTIER (BSFN)</text>
  <text x="410" y="296" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">B4200310 : 41 ms en moyenne sur 920 appels, pour une médiane de 3 ms pour les autres.</text>
  <circle cx="250" cy="311.5" r="3.5" fill="#4ade80"/>
  <text x="262" y="315" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INSTANCES</text>
  <text x="410" y="315" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Toutes les instances sont en marche (4).</text>
  <rect x="240" y="333" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INSTANCE</text>
  <text x="470" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="670" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <text x="820" y="348.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <rect x="240" y="361" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="375.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ENT_PD</text>
  <text x="470" y="375.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">entserver</text>
  <rect x="670" y="364.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="375.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RUNNING</text>
  <text x="820" y="375.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">9.2.x</text>
  <rect x="240" y="387" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="401.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">HTML_PD</text>
  <text x="470" y="401.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">webserver</text>
  <rect x="670" y="390.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="401.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RUNNING</text>
  <text x="820" y="401.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">9.2.x</text>
  <rect x="240" y="413" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="427.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">AIS_PD</text>
  <text x="470" y="427.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">restserver</text>
  <rect x="670" y="416.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="695.5" y="427.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">RUNNING</text>
  <text x="820" y="427.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">9.2.x</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six onglets</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacun dit ce qui est à revoir</text>
  <line x1="200" y1="107.0" x2="240" y2="100" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="20" y="182" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="197" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six chiffres</text>
  <text x="30" y="210" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">en direct de Server Manager</text>
  <line x1="200" y1="199.0" x2="240" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="20" y="285" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="300" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que disent les chiffres</text>
  <text x="30" y="313" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange à revoir, vert rien</text>
  <line x1="200" y1="302.0" x2="250" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="1000" y="14" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="29" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport · Classeur</text>
  <text x="1010" y="42" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDF à lire, tout en Excel</text>
  <line x1="1000" y1="31.0" x2="820" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Batch · Capacité</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lus à l'ouverture de l'onglet</text>
  <line x1="1000" y1="137.0" x2="740" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
  <rect x="1000" y="379" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="394" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Instances</text>
  <text x="1010" y="407" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une instance arrêtée en orange</text>
  <line x1="1000" y1="396.0" x2="740" y2="399" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfg-arrow)"/>
</svg>

---

## Les six onglets \{#tabs\}

Chaque onglet indique, à côté de sa description, combien de ses points sont à revoir. Les onglets **Traitements batch (UBE)** et **Capacité** lisent à leur première ouverture, puis gardent leur lecture tant que la page reste ouverte.

| Onglet | Contenu |
|---|---|
| **Vue d'ensemble** | Six chiffres — **instances en marche**, **processus serveur**, **processus zombies**, **sessions**, **appels de fonctions métier**, **dont en erreur** —, **Ce que disent les chiffres** et la liste des **Instances** (instance, type, état, version). |
| **Serveurs** | Les nœuds **web et AIS** — en marche depuis, utilisateurs en ligne, mémoire Java utilisée rapportée à son maximum, avec une jauge — et les **Processus** du serveur d'entreprise : requêtes en attente, transactions ouvertes, connexions à la base, threads, mémoire, utilisateurs ; les plus chargés d'abord. |
| **Fonctions métier** | Appels, durée moyenne et la plus longue, délais dépassés, erreurs système et applicatives ; celles en erreur ou les plus lentes d'abord. |
| **Traitements batch (UBE)** | Les traitements exécutés par JD Edwards sur 1, 7, 30 ou 90 jours, leurs durées et leurs attentes, par UBE et version — voir [Traitements batch (UBE)](#batch). |
| **Capacité** | La taille des serveurs, le serveur de base de données, le volume batch et l'évolution des chiffres — voir [Capacité](#capacity). |
| **Paramètres INI** | L'INI d'une instance, lu ou comparé à celui d'une autre — réservé à l'administrateur (voir [Accès](#access)). |

---

## Traitements batch (UBE) \{#batch\}

L'onglet lit les tables de traitements de JD Edwards dans le server map — le contrôle des traitements (F986110) et l'audit d'exécution (F986114), qui garde le début et la fin réels de chaque exécution — sur Oracle, SQL Server et Db2, sur **1 jour**, **7 jours**, **30 jours** ou **90 jours** (la période choisie est mémorisée). Rien n'est à collecter au préalable : ces tables conservent leur historique. L'en-tête indique où elles ont été lues ; sans audit d'exécution, les traitements sont comptés mais leur durée et leur attente restent inconnues.

<svg viewBox="0 0 1200 482" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="npfb-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="npfb-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="npfb-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="npfb-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="444" rx="14" fill="url(#npfb-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRAITEMENTS BATCH (UBE)</text>
  <text x="960" y="46" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Lu dans SVM920 : contrôle des traitements (F986110) et audit d'exécution (F986114)</text>
  <rect x="240" y="58" width="256" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="268.5" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">1 jour</text>
  <rect x="298" y="59" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="328.5" y="73.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">7 jours</text>
  <line x1="360" y1="63" x2="360" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="394.0" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">30 jours</text>
  <line x1="428" y1="63" x2="428" y2="77" stroke="#334155" strokeWidth="1"/>
  <text x="462.0" y="73.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">90 jours</text>
  <rect x="240.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="112" fill="#4a9eff" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1 214</text>
  <text x="250.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">TRAITEMENTS · 173 PAR JOUR</text>
  <rect x="361.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="371.0" y="112" fill="#f87171" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <text x="371.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">EN ERREUR</text>
  <rect x="482.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.0" y="112" fill="#c084fc" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">41 h 20</text>
  <text x="492.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">DURÉE TOTALE · 2 MIN EN MOY.</text>
  <rect x="603.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="613.0" y="112" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">3 h 50</text>
  <text x="613.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PLUS LONG · R42565</text>
  <rect x="724.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="734.0" y="112" fill="#fb923c" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">12 min</text>
  <text x="734.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">PLUS LONGUE ATTENTE EN FILE</text>
  <rect x="845.0" y="92" width="115.0" height="44" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="855.0" y="112" fill="#4ade80" fontSize="14" fontWeight="700" fontFamily="system-ui, sans-serif">1 / 0</text>
  <text x="855.0" y="127" fill="#64748b" fontSize="6.8" letterSpacing="0.03em" fontFamily="system-ui, sans-serif">EN COURS / EN ATTENTE</text>
  <circle cx="250" cy="152.5" r="3.5" fill="#fb923c"/>
  <text x="262" y="156" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Attente avant démarrage dans la file QBATCH : jusqu'à 12 min (3 min en moyenne), pour 1 traitement simultané au maximum.</text>
  <circle cx="250" cy="170.5" r="3.5" fill="#4a9eff"/>
  <text x="262" y="174" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">38 % du temps d'exécution des traitements batch (15,7 h au total) se situe pendant les heures ouvrées (lundi–vendredi, 8 h–19 h).</text>
  <rect x="240" y="182" width="356.0" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="198" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TRAITEMENTS PAR JOUR</text>
  <text x="586.0" y="198" fill="#64748b" fontSize="8" textAnchor="end" fontFamily="system-ui, sans-serif">en rouge : en erreur</text>
  <rect x="258.6" y="229.2" width="30.7" height="40.8" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="258.6" y="229.2" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="306.6" y="225.9" width="30.7" height="44.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="306.6" y="225.4" width="30.7" height="0.5" fill="#f87171" fillOpacity="0.85"/>
  <rect x="354.6" y="223.4" width="30.7" height="46.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="354.6" y="223.4" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="402.6" y="227.0" width="30.7" height="43.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="402.6" y="227.0" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="450.6" y="218.3" width="30.7" height="51.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="450.6" y="218.0" width="30.7" height="0.3" fill="#f87171" fillOpacity="0.85"/>
  <rect x="498.6" y="221.0" width="30.7" height="49.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="498.6" y="221.0" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="546.6" y="253.7" width="30.7" height="16.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="546.6" y="253.7" width="30.7" height="0.0" fill="#f87171" fillOpacity="0.85"/>
  <rect x="604.0" y="182" width="356.0" height="96" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="614.0" y="198" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUAND ILS DÉMARRENT (HEURE)</text>
  <rect x="616.5" y="255.1" width="9.0" height="14.9" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="630.5" y="258.9" width="9.0" height="11.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="644.5" y="258.9" width="9.0" height="11.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="658.5" y="262.6" width="9.0" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="672.5" y="262.6" width="9.0" height="7.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="686.5" y="258.9" width="9.0" height="11.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="700.5" y="251.4" width="9.0" height="18.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="714.5" y="240.3" width="9.0" height="29.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="728.5" y="236.6" width="9.0" height="33.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="742.5" y="244.0" width="9.0" height="26.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="756.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="770.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="784.5" y="244.0" width="9.0" height="26.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="798.5" y="240.3" width="9.0" height="29.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="812.5" y="244.0" width="9.0" height="26.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="826.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="840.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="854.5" y="251.4" width="9.0" height="18.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="868.5" y="236.6" width="9.0" height="33.4" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="882.5" y="225.4" width="9.0" height="44.6" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="896.5" y="218.0" width="9.0" height="52.0" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="910.5" y="232.9" width="9.0" height="37.1" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="924.5" y="240.3" width="9.0" height="29.7" fill="#4a9eff" fillOpacity="0.85"/>
  <rect x="938.5" y="247.7" width="9.0" height="22.3" fill="#4a9eff" fillOpacity="0.85"/>
  <text x="240" y="294" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PAR UBE ET VERSION</text>
  <text x="960" y="294" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">42 UBE/version : la plus longue durée totale d'abord</text>
  <rect x="240" y="302" width="720" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="316.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Trouver un UBE, une version, un utilisateur…</text>
  <rect x="240" y="332" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">UBE</text>
  <text x="330" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="420" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TRAITEMENTS</text>
  <text x="496" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EN ERREUR</text>
  <text x="560" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOYENNE</text>
  <text x="630" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLUS LONG</text>
  <text x="700" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DURÉE TOTALE</text>
  <text x="784" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLUS LONGUE ATTENTE</text>
  <text x="894" y="347.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILE</text>
  <rect x="240" y="360" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">R42565</text>
  <text x="330" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">XJDE0001</text>
  <text x="420" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">28</text>
  <text x="496" y="374.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="560" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 h 52</text>
  <text x="630" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">3 h 50</text>
  <text x="700" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">52 h</text>
  <text x="784" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">4 min</text>
  <text x="894" y="374.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">QBATCH</text>
  <rect x="240" y="386" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">R09801</text>
  <text x="330" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ZJDE0001</text>
  <text x="420" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">310</text>
  <rect x="496" y="389.0" width="22" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="507.0" y="400.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2</text>
  <text x="560" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 min</text>
  <text x="630" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">6 min</text>
  <text x="700" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">5 h 10</text>
  <text x="784" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">12 min</text>
  <text x="894" y="400.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">QBATCH</text>
  <rect x="240" y="412" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">R03B505</text>
  <text x="330" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">XJDE0002</text>
  <text x="420" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">7</text>
  <text x="496" y="426.5" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <text x="560" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">38 min</text>
  <text x="630" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">51 min</text>
  <text x="700" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">4 h 26</text>
  <text x="784" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 min</text>
  <text x="894" y="426.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">QNIGHT</text>
  <text x="240" y="452" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Plus bas : les plus longs traitements et les plus longues attentes — un traitement s'ouvre sur ses options, sa sélection, son tri, son SQL —, les files, les non terminés.</text>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La période</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">1, 7, 30 ou 90 jours, mémorisée</text>
  <line x1="200" y1="67.0" x2="240" y2="70" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="20" y="98" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="113" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Six chiffres</text>
  <text x="30" y="126" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">des tables de traitements JDE</text>
  <line x1="200" y1="115.0" x2="240" y2="114" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="20" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Par jour, par heure</text>
  <text x="30" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">erreurs en rouge</text>
  <line x1="200" y1="229.0" x2="240" y2="232" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="1000" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Constats</text>
  <text x="1010" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">erreurs, files, lenteurs, journée</text>
  <line x1="1000" y1="105.0" x2="900" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="1000" y="288" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="303" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rechercher</text>
  <text x="1010" y="316" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un UBE, une version, un utilisateur</text>
  <line x1="1000" y1="305.0" x2="960" y2="313" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
  <rect x="1000" y="398" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="413" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Par UBE et version</text>
  <text x="1010" y="426" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">erreurs, attentes de 5 min et plus</text>
  <line x1="1000" y1="415.0" x2="830" y2="388" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#npfb-arrow)"/>
</svg>

| Bloc | Contenu |
|---|---|
| **Chiffres** | Les traitements et leur nombre par jour, ceux **en erreur**, la **durée totale** et la moyenne, le **plus long traitement** et son UBE, la **plus longue attente en file** et la moyenne, ce qui est **en cours / en attente** et le plus grand nombre de traitements simultanés. |
| **Traitements par jour** | Une barre par jour, les traitements en erreur en rouge. |
| **Quand ils démarrent (heure de la journée)** | Les traitements démarrés à chaque heure, sur la période. |
| **Par UBE et version** | **Traitements**, **En erreur**, **Moyenne**, **Plus long**, **Durée totale**, **Attente moyenne**, **Plus longue attente**, **Dernier**, **Utilisateur**, **File** — la plus longue durée totale d'abord ; **Trouver un UBE, une version, un utilisateur…** filtre la liste. |
| **Les plus longs traitements** · **Les plus longues attentes en file** | Une ligne par traitement : UBE, version, numéro de job, utilisateur, file, **Soumis**, **Démarré**, **Durée**, **Attente**, **Statut**. L'attente court de la soumission au démarrage : une file pleine, ou un serveur qui ne prenait plus de traitements. |
| **Files** | Par file : traitements, erreurs, durée totale, attente moyenne et la plus longue, et **À la fois** — le plus de traitements de la file exécutés au même moment. |
| **Non terminés** | Les traitements en attente, en file, suspendus ou en cours, et depuis combien de temps, à l'horloge de la base. |

Un clic sur un traitement, parmi les plus longs ou les plus longues attentes, ouvre ce qui lui a été demandé, tel que JD Edwards le conserve pour les traitements récents (F986114A) : ses **Options de traitement**, sa **Sélection des données**, son **Tri des données**, l'**Interconnexion du rapport** et le **SELECT principal**.

JD Edwards enregistre la soumission d'un traitement à l'heure du serveur (F986110) et son exécution en UTC (F986114). L'écart est déduit des traitements eux-mêmes, jour par jour — un passage à l'heure d'été le modifie —, et les débuts et fins sont ramenés à l'horloge de la table des traitements, pour que les attentes et les heures de la journée soient justes ; l'onglet, le rapport et le classeur indiquent ce décalage quand il existe.

Ses constats : des traitements en erreur (avec l'UBE le plus fréquent), une file qui fait attendre les traitements, une exécution bien plus lente que d'habitude pour son UBE, l'exécution la plus longue, la part de la durée d'exécution en semaine entre 8 h et 19 h, des traitements sans audit d'exécution, et une période qui compte plus de traitements que ceux lus.

---

## Capacité \{#capacity\}

L'onglet **Capacité** présente la capacité de la plateforme comme la [Synthèse de la plateforme](../synthesis.md#capacity), avec les mêmes blocs : processeurs, mémoire et charge du serveur de base de données, taille de la base et volume batch ; les serveurs et leur taille d'après la [Taille des serveurs](./server-sizes.md) ; ce qu'utilisent les serveurs JD Edwards en ce moment ; les traitements batch par jour sur 30 jours ; l'évolution des chiffres conservés par la tâche *Relevé de la plateforme*.

---

## Ce que disent les chiffres \{#findings\}

Chaque ligne nomme son domaine et est marquée en orange (à revoir), en bleu (pour information) ou en vert (rien à signaler) :

- une instance qui n'est pas en marche — un service de déploiement arrêté dans Server Manager alors que le serveur de déploiement fonctionne n'est qu'une information : ce service ne sert qu'à créer et déployer les packages JD Edwards par orchestration ou à appliquer des ESU depuis le web ;
- des processus zombies sur un serveur d'entreprise — à examiner avec ses journaux ;
- un noyau avec des requêtes en attente, ou de nombreuses transactions ouvertes ;
- une fonction métier qui dépasse son délai, échoue, ou est bien plus lente que la médiane des autres ;
- une mémoire Java au-delà de 80 % de son maximum, un serveur web redémarré il y a peu ;
- les constats des traitements batch, issus de leur onglet.

Un domaine sans rien à signaler l'indique : *Toutes les instances sont en marche (4).*

---

## Rapport et classeur \{#report\}

**Rapport (PDF)** a la forme du [rapport d'audit de la base](./database-audit.md#report) : *Présentation du rapport*, une synthèse — ce qui a été lu, les indicateurs clés, les **Points prioritaires** et les **Points à planifier et informations** —, puis un chapitre par sujet : **Instances**, **Serveurs** (nœuds web et AIS, serveurs d'entreprise et leurs processus), **Fonctions métier**, **Traitements batch (UBE)** (par UBE et version, les plus longues exécutions et attentes, les files, ce qui n'est pas terminé) et **Capacité** (taille des serveurs, serveur de base de données, volume batch, évolution des indicateurs). Chacun donne ses constats, ses indicateurs clés et les premières lignes de ses tableaux, les lignes désignées par un constat en gras. Pour tenir dans la page, un UBE et sa version partagent une colonne, et les colonnes les moins utiles à la lecture — l'attente moyenne, la date de la dernière exécution, le début, les erreurs applicatives — ne figurent que dans le classeur. Le même document figure sur la page **Rapports** (*JD Edwards platform analysis*), avec en paramètres la langue, le nom du client inscrit sur la couverture et le nombre de jours de traitements batch lus (90 au plus).

**Classeur (Excel)** reprend les mêmes chapitres avec toutes les lignes : une feuille de synthèse, puis une feuille par chapitre, titrée et formatée, les lignes désignées par un constat signalées.

Les deux couvrent les traitements batch sur la période choisie dans leur onglet, dans la langue de la page.

---

## Paramètres INI \{#ini\}

Choisir **Une instance**, éventuellement une autre dans **Comparée à**, puis **Lire son INI**. Seul, l'INI est listé par section et par paramètre ; comparé, seuls les paramètres qui diffèrent sont listés, avec la valeur de chaque instance. **Chercher une section ou un paramètre…** restreint la liste à la frappe. Server Manager met quelques secondes à répondre ; le résultat reste en place quand on change d'onglet.

---

## Accès \{#access\}

La page s'affiche pour les rôles qui détiennent son entrée de menu, qui donne les fonctions avec lesquelles elle lit. L'onglet **Paramètres INI** est réservé à l'**Administrateur** : lire l'INI d'une instance demande l'entrée en **Lecture et modification**, et l'onglet n'est présenté à personne d'autre — l'**Exploitant de la plateforme** compris. Elle lit Server Manager par le connecteur `jde_server_manager` pour l'utilisateur : les permissions des [services de Server Manager](./server-manager.md#catalogue) ne s'appliquent pas ici. L'onglet **Traitements batch (UBE)** lit les tables de traitements du server map (F986110, F986114, F986114A) par la connexion à la base de JD Edwards : le compte doit pouvoir les lire. Le PDF demande le droit d'exécuter les rapports de l'application. Le **Lecteur** lit la page et ses rapports, sans l'onglet **Paramètres INI** (voir [Rôles prédéfinis](../overview.md#roles)).

---

## Conseils & bonnes pratiques \{#tips\}

- Lire l'onglet **Vue d'ensemble** après un déploiement ou un redémarrage : une ligne orange indique par où commencer.
- Comparer l'INI de deux serveurs d'entreprise censés être identiques : une différence explique souvent un comportement observé sur un seul serveur.
- Les fichiers journaux des serveurs ne sont pas lus — la console ne liste que les journaux de l'utilisateur connecté.
- Lire **Traitements batch (UBE)** sur 30 jours avant de réorganiser la nuit : la colonne **À la fois** des files et les plus longues attentes indiquent si c'est la file ou le serveur qui limite les traitements.
- Un traitement bien plus lent que d'habitude : l'ouvrir parmi les plus longs — sa sélection des données et ses options de traitement en donnent souvent la raison.

---

## Voir aussi

- [Performance](./performance.md) — les conseils tirés des mêmes chiffres et de la base.
- [Server Manager](./server-manager.md) — les mêmes chiffres en grilles, avec filtres et exports.
- [Contrôle de santé JDE](./jde-servers.md) — les contrôles conservés dans le temps.
- [Audit de la base de données](./database-audit.md) — la base, avec son propre rapport et son classeur.
- [Synthèse de la plateforme](../synthesis.md) — les causes de lenteur tirées de cette analyse et de l'audit de la base.
