---
sidebar_label: Hub
title: Hub — plusieurs environnements derrière une seule adresse
description: "Hub NomaUBL : nomaubl.sh hub présente un choix d'environnement et sert chaque environnement sous son propre chemin (/prod/, /test/), avec un écran d'administration pour créer, démarrer, arrêter, redémarrer et mettre à jour les environnements, régler leur démarrage, lire leur journal, administrer les hubs d'autres serveurs et recopier les paramètres d'un environnement principal sur le même environnement de chaque serveur."
keywords: [NomaUBL, hub, nomaubl.sh hub, environnements, choix d'environnement, administration, mise à jour, journal, plusieurs serveurs, cluster, synchronisation, environnement principal, tâches planifiées, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Hub — plusieurs environnements derrière une seule adresse

Le **hub** regroupe plusieurs environnements NomaUBL derrière une adresse unique. Démarré par `nomaubl.sh hub start`, il présente à sa racine un **choix d'environnement** et sert chaque environnement sous son propre chemin — `https://serveur/prod/`, `https://serveur/test/`. Chaque environnement reste un processus Java distinct, avec ses utilisateurs, sa licence, sa clé maîtresse et son journal, quel que soit le système source traité (JD Edwards, SAP, NetSuite ou un ERP spécifique).

L'écran **Administration** du hub crée, démarre, arrête, redémarre et met à jour les environnements, règle leur démarrage et affiche leurs journaux. Quand NomaUBL est installé sur plusieurs serveurs, il administre aussi les hubs des autres serveurs et recopie les paramètres d'un environnement sur le même environnement de chacun d'eux.

Le hub est facultatif : un environnement démarré par `nomaubl.sh start <env>` fonctionne toujours comme décrit dans [Supervision du service](./service-and-systemd.md). Le hub se pilote avec `nomaubl.sh` (`nomaubl.cmd` sous Windows, mêmes sous-commandes).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 500" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="hubadm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="hubadm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="hubadm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="hubadm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="456" rx="14" fill="url(#hubadm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="ui-monospace, monospace">NomaUBL</text>
  <text x="320" y="46" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Administration des environnements</text>
  <text x="884.44" y="46" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Se déconnecter</text>
  <text x="742.44" y="46" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Retour aux environnements</text>
  <rect x="603.44" y="32" width="128" height="22" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="667.44" y="46.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Nouvel environnement</text>
  <rect x="531.44" y="32" width="64" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="563.44" y="46.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Serveurs</text>
  <line x1="220" y1="62" x2="980" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="236" y="84" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE SERVEUR</text>
  <text x="322" y="84" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">srv-a · 2026.12.01.1</text>
  <rect x="236" y="94" width="352" height="92" rx="8" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="250" cy="111" r="4.5" fill="#22c55e"/>
  <text x="262" y="114" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <text x="262" y="128" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/prod/ · http://srv-a:8096/ · 4g</text>
  <rect x="525" y="103" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="550.5" y="114.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Démarré</text>
  <rect x="248" y="138" width="60" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="278.0" y="149.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Principal</text>
  <rect x="316" y="137" width="79" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="355.5" y="149.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Synchroniser</text>
  <rect x="403" y="138" width="127" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="466.5" y="149.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Exécute les traitements</text>
  <rect x="248" y="160" width="48" height="20" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="272.0" y="173.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir</text>
  <rect x="300" y="160" width="66" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="333.0" y="173.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Redémarrer</text>
  <rect x="370" y="160" width="53" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="396.5" y="173.5" fill="#f87171" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <rect x="427" y="160" width="80" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="467.0" y="173.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Mettre à jour</text>
  <rect x="511" y="160" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="539.5" y="173.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Réglages</text>
  <rect x="236" y="194" width="352" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <circle cx="250" cy="211" r="4.5" fill="#f59e0b"/>
  <text x="262" y="214" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <text x="262" y="228" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/test/ · port 18102 · 2g</text>
  <rect x="525" y="203" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="550.5" y="214.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Démarré</text>
  <rect x="248" y="238" width="48" height="20" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="272.0" y="251.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir</text>
  <rect x="300" y="238" width="66" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="333.0" y="251.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Redémarrer</text>
  <rect x="370" y="238" width="53" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="396.5" y="251.5" fill="#f87171" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <rect x="427" y="238" width="80" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="467.0" y="251.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Mettre à jour</text>
  <rect x="511" y="238" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="539.5" y="251.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Réglages</text>
  <rect x="236" y="272" width="352" height="70" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <circle cx="250" cy="289" r="4.5" fill="#64748b"/>
  <text x="262" y="292" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">demo</text>
  <text x="262" y="306" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/demo/ · démarré à la main</text>
  <rect x="530" y="281" width="46" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="553.0" y="292.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêté</text>
  <rect x="248" y="316" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="276.5" y="329.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Démarrer</text>
  <rect x="309" y="316" width="80" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="349.0" y="329.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Mettre à jour</text>
  <rect x="393" y="316" width="57" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="421.5" y="329.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Réglages</text>
  <text x="236" y="360" fill="#94a3b8" fontSize="8.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SRV-B</text>
  <text x="280" y="360" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.01.1</text>
  <rect x="236" y="370" width="352" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1.2"/>
  <circle cx="250" cy="387" r="4.5" fill="#22c55e"/>
  <text x="262" y="390" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <text x="262" y="404" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">/prod/</text>
  <rect x="525" y="379" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="550.5" y="390.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Démarré</text>
  <text x="248" y="426" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">Paramètres reçus de srv-a · 2026-12-01 09:12</text>
  <rect x="248" y="436" width="48" height="20" rx="5" fill="url(#hubadm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="272.0" y="449.5" fill="#e2e8f0" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir</text>
  <rect x="300" y="436" width="66" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="333.0" y="449.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Redémarrer</text>
  <rect x="370" y="436" width="53" height="20" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="396.5" y="449.5" fill="#f87171" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <rect x="427" y="436" width="80" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="467.0" y="449.5" fill="#94a3b8" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Mettre à jour</text>
  <rect x="602" y="74" width="362" height="388" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="614" y="92" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Journal de prod</text>
  <text x="614" y="105" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">/opt/nomaubl/nomaubl-prod.log · 12.4 MB</text>
  <rect x="614" y="114" width="243" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="615" y="115" width="41" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="635.5" y="127.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout</text>
  <line x1="657" y1="119" x2="657" y2="129" stroke="#334155" strokeWidth="1"/>
  <text x="728.5" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Avertissements et erreurs</text>
  <line x1="800" y1="119" x2="800" y2="129" stroke="#334155" strokeWidth="1"/>
  <text x="828.5" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Erreurs</text>
  <rect x="614" y="140" width="110" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="624" y="153.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="732" y="140" width="118" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="733" y="141" width="69" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="767.5" y="153.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">500 lignes</text>
  <line x1="803" y1="145" x2="803" y2="155" stroke="#334155" strokeWidth="1"/>
  <text x="826.5" y="153.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">2 000</text>
  <rect x="860" y="145" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M862.5,150.5 L864.8,152.8 L868.8,148" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="877" y="154" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Actualisation auto</text>
  <rect x="878" y="114" width="74" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="915.0" y="127.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger</text>
  <text x="616" y="182" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">1</text>
  <rect x="632" y="171" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="181.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="182" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">SERVER</text>
  <text x="752" y="182" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">écoute sur le port 8096</text>
  <text x="616" y="204" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">2</text>
  <rect x="632" y="193" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="203.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="204" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">SCHEDULER</text>
  <text x="752" y="204" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">fetch-status : 14 facture(s)</text>
  <text x="616" y="226" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">3</text>
  <rect x="632" y="215" width="44" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="654.0" y="225.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">WARN</text>
  <text x="682" y="226" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">PA</text>
  <text x="752" y="226" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">nouvel essai 1/3 après HTTP 503</text>
  <text x="616" y="248" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">4</text>
  <rect x="632" y="237" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="247.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="248" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">PROCESS</text>
  <text x="752" y="248" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">invoices · ACME · 00001</text>
  <text x="616" y="270" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">5</text>
  <rect x="632" y="259" width="44" height="15" rx="7.5" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="654.0" y="269.7" fill="#f87171" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">ERROR</text>
  <text x="682" y="270" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">SMTP</text>
  <text x="752" y="270" fill="#f87171" fontSize="8.5" fontFamily="ui-monospace, monospace">connexion refusée</text>
  <text x="616" y="292" fill="#475569" fontSize="8.5" fontFamily="ui-monospace, monospace">6</text>
  <rect x="632" y="281" width="44" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="291.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">INFO</text>
  <text x="682" y="292" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">CLUSTER</text>
  <text x="752" y="292" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">bail renouvelé</text>
  <text x="952" y="448" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">6 sur 500 lignes</text>
  <rect x="20" y="50" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="65" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs · Nouvel environnement</text>
  <text x="30" y="78" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">autres hubs, création</text>
  <line x1="200" y1="67.0" x2="563.44" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Carte d'un environnement</text>
  <text x="30" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chemin · adresse propre · mémoire</text>
  <line x1="200" y1="137.0" x2="262" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Principal · Synchroniser</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mêmes paramètres partout</text>
  <line x1="200" y1="187.0" x2="306" y2="147" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="222" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="237" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions</text>
  <text x="30" y="250" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvrir, redémarrer, arrêter, mettre à jour</text>
  <line x1="200" y1="239.0" x2="276" y2="172" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environnement arrêté</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">démarrer, mettre à jour, réglages</text>
  <line x1="200" y1="317.0" x2="276" y2="322" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="20" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Autre serveur</text>
  <text x="30" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses environnements, via son hub</text>
  <line x1="200" y1="397.0" x2="236" y2="364" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="1000" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lecteur de journal</text>
  <text x="1010" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">niveau, recherche, lignes</text>
  <line x1="1000" y1="87.0" x2="844" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="1000" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Télécharger</text>
  <text x="1010" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les lignes chargées</text>
  <line x1="1000" y1="197.0" x2="942" y2="124" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
  <rect x="1000" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Niveau · module</text>
  <text x="1010" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">erreurs en rouge</text>
  <line x1="1000" y1="347.0" x2="654" y2="309" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubadm-arrow)"/>
</svg>

---

## Fonctionnement \{#how-it-works\}

| Sujet | Comportement |
|---|---|
| **Environnements** | Chaque dossier du dossier des environnements (`ENV_HOME` de [`nomaubl.conf`](../management/command-line.md#nomaubl-conf), par défaut le dossier du script) qui contient `config/config.json`. Un environnement installé par `nomaubl.sh install` apparaît au même titre qu'un environnement créé depuis l'administration ; il se démarre à la main tant que **Le démarrer avec le hub** n'est pas coché dans ses [réglages de démarrage](#start-settings). |
| **Adresse** | Le hub écoute sur son propre port ; chaque environnement s'ouvre sous `/<environnement>/`. Une requête sur `/<environnement>` est redirigée vers `/<environnement>/`. |
| **Port interne** | Sans [port propre](#start-settings), un environnement démarré par le hub reçoit à chaque démarrage un port libre, à partir de `18101`, accessible depuis le serveur seulement : on y accède par le hub. Ce port est noté dans son fichier PID `nomaubl-<environnement>.pid`. |
| **Journal** | Chaque environnement écrit `nomaubl-<environnement>.log` dans le dossier des environnements, comme avec `nomaubl.sh start` ; le hub écrit `nomaubl-hub.log`. |
| **Liens envoyés par un environnement** | Les liens de réinitialisation de mot de passe et la [connexion depuis Claude](../application/claude-mcp.md#connect) reprennent le chemin de l'environnement, sans aucun réglage. |
| **Promotion** | Une [cible de promotion](../management/promotion.md#targets) servie par un hub se désigne par l'adresse de l'environnement : `https://serveur/<environnement>`. |
| **Noms** | Lettres minuscules, chiffres, `-` et `_`, 40 caractères au plus, en commençant par une lettre ou un chiffre ; `hub`, `api`, `static` et `assets` sont réservés. |

Le hub répond en HTTP simple. Pour le HTTPS, un proxy inverse se place devant le port du hub, comme pour un environnement seul — voir [Supervision du service → Reverse proxy](./service-and-systemd.md#hub).

---

## Commandes \{#commands\}

| Commande | Effet |
|---|---|
| `nomaubl.sh hub start [port]` | Démarre le hub en arrière-plan. Port : celui indiqué, sinon celui du dernier démarrage, sinon `DEFAULT_PORT` (`8090`). Les environnements réglés pour démarrer avec le hub démarrent avec lui. |
| `nomaubl.sh hub stop` | Arrête le hub et les environnements qu'il a démarrés. |
| `nomaubl.sh hub restart [port]` | Arrête puis redémarre — après l'installation d'une nouvelle version. |
| `nomaubl.sh hub status` | Démarré ou non, PID et port. |
| `nomaubl.sh hub token` | Affiche un nouveau jeton d'administration pour l'écran Administration. |
| `nomaubl.sh hub log` | Suit le journal du hub (`tail -f nomaubl-hub.log`). |

```bash title="Linux / macOS"
./nomaubl.sh hub start 9000
./nomaubl.sh hub token        # affiche nmh_… — à conserver, il n'est affiché qu'une fois
./nomaubl.sh hub status
```

Le hub ne reprend jamais la main sur un environnement démarré par `nomaubl.sh start` : l'administration l'affiche **Hors du hub** tant qu'il n'est pas arrêté par `nomaubl.sh stop <env>`.

---

## Choix d'environnement \{#picker\}

L'adresse du hub ouvre **Choisissez un environnement** : une carte par environnement, avec son nom d'affichage et sa couleur (champs **Environment** et **Theme colour** de l'entrée *Dossiers et environnement* des paramètres — voir [Global](../configuration/system/global.md)) et son chemin. Un environnement arrêté apparaît grisé, avec la mention **Arrêté**. Un clic ouvre la page de connexion de l'environnement.

Dans un environnement servi par le hub, **Changer d'environnement** ramène au choix d'environnement : icône en grille de la barre supérieure, et lien sous le formulaire de connexion.

Les connexions et les préférences sont conservées **par environnement** dans le navigateur : se connecter à `prod` ne connecte pas à `test`, et les deux restent ouverts côte à côte dans deux onglets, chacun avec sa session, l'historique de l'assistant et ses préférences.

---

## Administration \{#administration\}

Le lien **Administration** sous le choix d'environnement demande un **Jeton d'administration**, produit par `nomaubl.sh hub token`. Le serveur ne conserve que l'empreinte d'un jeton ; chaque appel de la commande ajoute un nouveau jeton. Tant qu'aucun jeton n'existe, l'administration refuse tout appel. Le jeton est conservé pour l'onglet du navigateur ; **Se déconnecter** l'efface.

La page présente à gauche les environnements, regroupés par serveur, et à droite le journal de celui qui est sélectionné. La barre supérieure propose **Serveurs**, **Nouvel environnement**, **Retour aux environnements** et **Se déconnecter**.

Chaque carte d'environnement affiche :

| Élément | Contenu |
|---|---|
| **Nom et chemin** | Nom d'affichage, `/<environnement>/`, puis son adresse propre s'il a un port propre (lien cliquable tant qu'il est démarré) ou son port interne, puis sa mémoire et *démarré à la main* s'il ne démarre pas avec le hub. |
| **État** | **Démarré**, **Arrêté**, ou **Hors du hub** pour un environnement démarré par `nomaubl.sh start` (*Démarré par nomaubl.sh start : arrêtez-le ainsi pour le gérer ici.*). |
| **Traitements** | Avec les [traitements sur un seul serveur](#one-server) : **Exécute les traitements**, ou *Traitements sur …* suivi du serveur qui les exécute, avec **Exécuter les traitements ici**. |
| **Principal** | **Principal** et **Synchroniser** sur l'[environnement principal](#sync) ; sur les autres, la mention *Paramètres reçus de …*, avec le serveur principal et la date. |
| **Boutons** | **Ouvrir** (démarré), **Redémarrer** et **Arrêter** (démarré) ou **Démarrer** (arrêté), **Mettre à jour**, **Réglages**. |

Un clic ailleurs sur la carte sélectionne l'environnement et affiche son journal. **Ouvrir** ouvre l'environnement démarré dans un nouvel onglet, par ce hub ou par le hub de son serveur.

### Créer un environnement \{#create\}

**Nouvel environnement** ouvre la fenêtre de création :

| Champ | Description |
|---|---|
| **Serveur** | Présent quand d'[autres serveurs](#servers) sont administrés : serveur sur lequel l'environnement est créé. |
| **Nom (son chemin : /nom/)** | Nom de l'environnement et de son dossier, par exemple `prod`. |
| **Base de données** | PostgreSQL ou Oracle. |
| **Adresse JDBC** | Adresse de la base NomaUBL. Vide : à renseigner plus tard dans l'entrée *Base NomaUBL* des paramètres — voir [Base NomaUBL](../configuration/database-connectors/nomaubl.md). |
| **Utilisateur**, **Mot de passe**, **Schéma** | Compte et schéma de la base (`public` par défaut pour PostgreSQL). |
| **Clé de licence (facultative)** | Licence de l'environnement. |
| **Mémoire** | Mémoire Java, par exemple `2g`, `512m` ; vide : valeur par défaut de la JVM. |
| **Son propre port** | Vide : accès par le hub seulement. Voir [Réglages de démarrage](#start-settings). |
| **Le démarrer une fois créé** / **Le démarrer avec le hub** | Cochées par défaut. |

**Créer** installe l'environnement (comme `nomaubl.sh install`), écrit sa connexion à la base et sa licence — le mot de passe chiffré avec la clé maîtresse propre à l'environnement —, prépare sa base (tables, rôles par défaut, premier compte `admin`) puis le démarre. Les étapes s'affichent dans la fenêtre ; la préparation peut prendre quelques minutes. La première connexion se fait avec `admin` / `admin`, et un nouveau mot de passe est alors demandé. Sans adresse JDBC, la base n'est pas préparée : renseigner la connexion dans l'entrée *Base NomaUBL* des paramètres, puis lancer [Initialize](../configuration/database-connectors/nomaubl.md#initialize).

### Démarrer, arrêter, redémarrer, mettre à jour \{#upgrade\}

**Démarrer**, **Arrêter** et **Redémarrer** agissent immédiatement ; une ligne au-dessus de la liste donne le résultat.

**Mettre à jour** demande une confirmation : *l'environnement est arrêté, mis à jour vers la version installée sur son serveur (sauvegarde, base, paramètres, fichiers), puis redémarré s'il était démarré ; ses utilisateurs sont déconnectés pendant ce temps.* La mise à jour est celle de [`nomaubl.sh upgrade <env>`](./upgrade.md) ; son rapport remplace le journal à droite (**Voir le journal** y revient). Un échec est signalé avec le dossier de sauvegarde, `<environnement>/backup/`. Un environnement démarré par `nomaubl.sh start` se met à jour par `nomaubl.sh upgrade`.

### Réglages de démarrage \{#start-settings\}

**Réglages** ouvre la fenêtre **Démarrage de** l'environnement ; les valeurs s'appliquent à son prochain démarrage ou redémarrage :

| Champ | Description |
|---|---|
| **Le démarrer avec le hub** | Démarré par `nomaubl.sh hub start` ; sinon, il se démarre à la main depuis l'administration (*démarré à la main* sur sa carte). |
| **Principal de son cluster** | Ses paramètres sont copiés vers l'environnement du même nom sur les autres serveurs — voir [Mêmes paramètres sur chaque serveur](#sync). |
| **Mémoire** | Mémoire Java, par exemple `2g`, `512m` ; vide : valeur par défaut de la JVM. |
| **Son propre port** | Vide : accès par le hub seulement. Avec un port, l'environnement écoute aussi sur ce port, ouvert au réseau comme avec `nomaubl.sh start` : une adresse utilisée avant le hub reste valable, et l'environnement reste joignable et administrable par le hub. Entre `1024` et `65535`, ni le port du hub ni celui d'un autre environnement ; un port occupé par un autre programme fait échouer le démarrage. Les deux adresses figurent sur sa carte. |
| **Options Java supplémentaires** | Ajoutées après le `JAVA_OPTS` de `nomaubl.conf`, par exemple `-Duser.timezone=Europe/Paris`. |

### Lecture du journal \{#log\}

Le volet de droite affiche la fin du journal de l'environnement sélectionné, avec le chemin et la taille du fichier :

| Commande | Effet |
|---|---|
| **Tout** / **Avertissements et erreurs** / **Erreurs** | Filtre par niveau. Les lignes sans niveau qui signalent un échec comptent comme des erreurs. |
| **Rechercher…** | Ne garde que les lignes contenant le texte saisi. |
| **200 / 500 / 2 000 / 10 000 lignes** | Nombre de lignes lues depuis la fin du fichier (500 par défaut). |
| **Actualisation auto**, **Actualiser** | Recharge les lignes ; l'affichage reste en bas du journal à l'arrivée de nouvelles lignes. |
| **Télécharger** | Enregistre les lignes chargées dans `<environnement>.log`. |

Le niveau d'une ligne s'affiche sous forme de badge, suivi de son module ; les titres d'un rapport de mise à jour s'affichent comme des sections. Le compteur indique les lignes affichées sur les lignes chargées.

---

## Plusieurs serveurs \{#servers\}

Quand NomaUBL est installé sur plusieurs serveurs, chacun avec son hub, un hub peut administrer les autres. **Serveurs** ouvre :

| Section | Contenu |
|---|---|
| **Ce serveur** | Nom affiché aux autres serveurs (vide : nom d'hôte). |
| **Autres serveurs** | Chaque serveur ajouté, avec son adresse, sa version, *certificat non vérifié* le cas échéant, et son état : **Connecté**, **Jeton refusé**, **Injoignable** (avec le motif). **Modifier** change ses réglages ; **Retirer** met fin à son administration — rien ne change sur ce serveur. |
| **Ajouter un serveur** | **Nom**, **Adresse de son hub** (par exemple `https://srv-b:9000`), **Son jeton d'administration** — produit par `nomaubl.sh hub token` sur ce serveur —, **Vérifier son certificat** (à décocher pour un certificat auto-signé ou interne). En modification, un jeton laissé vide conserve celui enregistré. |

Pour être ajouté, le serveur doit répondre comme un hub qui accepte ce jeton ; le jeton est conservé chiffré. Dans l'administration, les environnements apparaissent alors sous le nom de chaque serveur, avec sa version — *autre version* quand elle diffère de celle de ce serveur — et se démarrent, s'arrêtent, se mettent à jour, s'ouvrent et se consultent par le hub de leur serveur ; **Nouvel environnement** propose le choix du serveur. Un serveur qui ne répond pas est affiché avec le motif. Chaque serveur reste administrable depuis son propre hub, et les serveurs d'un serveur s'administrent depuis ce serveur.

---

## Mêmes paramètres sur chaque serveur \{#sync\}

Un même environnement — même nom, même base — peut s'exécuter sur plusieurs serveurs. L'un d'eux est coché **Principal de son cluster** dans ses [réglages de démarrage](#start-settings) : sa carte affiche **Principal** et, tant qu'il est démarré, **Synchroniser**.

<svg viewBox="0 0 1200 434" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="hubsync-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="hubsync-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="hubsync-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="hubsync-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="392" rx="14" fill="url(#hubsync-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Synchronisation de prod vers les autres serveurs</text>
  <rect x="240" y="62" width="100" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="63" width="48" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="265.0" y="76.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">srv-b</text>
  <line x1="290" y1="67" x2="290" y2="79" stroke="#334155" strokeWidth="1"/>
  <text x="315.0" y="76.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">srv-c</text>
  <text x="352" y="77" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">3 modifiés, 2 nouveaux, 42 identiques, 2 présents là-bas seulement · fichiers : 2 modifiés, 0 nouveaux</text>
  <text x="240" y="102" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Les secrets, les chemins, la licence et le choix des traitements exécutés ne sont jamais copiés ; les éléments présents sur un seul serveur y restent.</text>
  <rect x="240" y="114" width="720" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="400" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉLÉMENT</text>
  <text x="600" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <text x="700" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MODIFICATIONS</text>
  <text x="800" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉTAIL</text>
  <text x="900" y="129.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLIQUÉ</text>
  <rect x="240" y="142" width="720" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Document</text>
  <text x="400" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">invoices</text>
  <rect x="600" y="145.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="625.5" y="156.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <text x="700" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <text x="800" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="156.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="168" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Connecteur</text>
  <text x="400" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">pa-default</text>
  <rect x="600" y="171.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="625.5" y="182.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <text x="700" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1</text>
  <text x="800" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="182.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="194" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Rapport quotidien</text>
  <text x="400" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ops-digest</text>
  <rect x="600" y="197.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="625.5" y="208.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nouveau</text>
  <text x="700" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="800" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="208.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="220" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Fichier</text>
  <text x="400" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">template/invoices/invoices.xsl</text>
  <rect x="600" y="223.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="625.5" y="234.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <text x="700" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="800" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="234.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="246" width="720" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Contrôle cycle de vie</text>
  <text x="400" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">local-check</text>
  <rect x="600" y="249.0" width="51" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="625.5" y="260.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">en plus</text>
  <text x="700" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="800" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="900" y="260.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="240" y="278" width="720" height="82" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="296" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">invoices</text>
  <rect x="312" y="285" width="49" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="336.5" y="295.7" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <text x="252" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLÉ</text>
  <text x="452" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CHANGEMENT</text>
  <text x="542" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUR SRV-B</text>
  <text x="752" y="316" fill="#64748b" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRINCIPAL</text>
  <text x="252" y="333" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">sendToPA</text>
  <rect x="452" y="322" width="47" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="475.5" y="332.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <text x="542" y="333" fill="#f87171" fontSize="8.5" fontFamily="ui-monospace, monospace">N</text>
  <text x="752" y="333" fill="#4ade80" fontSize="8.5" fontFamily="ui-monospace, monospace">Y</text>
  <text x="252" y="349" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">pdfTemplate</text>
  <rect x="452" y="338" width="47" height="14" rx="7.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="475.5" y="348.2" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <text x="542" y="349" fill="#f87171" fontSize="8.5" fontFamily="ui-monospace, monospace">standard</text>
  <text x="752" y="349" fill="#4ade80" fontSize="8.5" fontFamily="ui-monospace, monospace">standard-logo</text>
  <rect x="810" y="374" width="150" height="24" rx="5" fill="url(#hubsync-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="885.0" y="389.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Appliquer sur 2 serveur(s)</text>
  <rect x="740" y="374" width="62" height="24" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="771.0" y="389.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Fermer</text>
  <rect x="20" y="58" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="73" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un serveur à la fois</text>
  <text x="30" y="86" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'il recevrait</text>
  <line x1="200" y1="75.0" x2="240" y2="73" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État de l'élément</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">modifié · nouveau · identique · en plus</text>
  <line x1="200" y1="177.0" x2="580" y2="153" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Champ par champ</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">clic sur une ligne</text>
  <line x1="200" y1="307.0" x2="242" y2="328" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Présent là-bas seulement</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listé, jamais supprimé</text>
  <line x1="1000" y1="167.0" x2="640" y2="258" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Valeur du principal</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">remplace celle du serveur</text>
  <line x1="1000" y1="307.0" x2="820" y2="333" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
  <rect x="1000" y="344" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="359" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Appliquer</text>
  <text x="1010" y="372" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">version de chaque fichier conservée</text>
  <line x1="1000" y1="361.0" x2="960" y2="386" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#hubsync-arrow)"/>
</svg>

**Synchroniser** demande à chaque autre serveur ce que recevrait l'environnement du même nom, puis présente un aperçu serveur par serveur :

| Élément | Contenu |
|---|---|
| **Résumé** | Éléments modifiés, nouveaux, identiques et présents là-bas seulement, fichiers modifiés et nouveaux. |
| **Liste des éléments** | Type, élément, état — **modifié**, **nouveau**, **identique**, **en plus** (présent sur ce serveur seulement), **ignoré** —, nombre de modifications. |
| **Différences** | Un clic sur un élément le compare champ par champ : clé, changement, valeur sur ce serveur, valeur du principal. |
| **Appliquer sur n serveur(s)** | Après confirmation, les paramètres du principal remplacent ceux des autres serveurs ; une version de chaque fichier est conservée au préalable, et les traitements de ces serveurs relisent aussitôt leurs paramètres. |

Une synchronisation reprend les documents et leurs fichiers, les connecteurs, les modèles de réglages — Global et authentification unique compris —, les modèles PDF, les formulaires de saisie, les listes, les rapports quotidiens, les reprises automatiques, les contrôles du cycle de vie, les règles de notification, les valeurs UBL par défaut ainsi que les analyses et tableaux de bord de l'Explorateur.

Chaque serveur **conserve** :

- ses mots de passe, jetons et clés, sa clé de licence, son nom d'environnement et ses couleurs ;
- ses chemins (répertoires de Global, Ghostscript, XDO, logo), son adresse publique et l'adresse de retour de l'authentification unique ;
- les points d'avancement de ses traitements ;
- le choix des traitements qu'il exécute et leur fréquence — sauf quand [les traitements s'exécutent sur un seul serveur](#one-server) : ces réglages sont alors recopiés eux aussi.

Un élément nouveau pour un serveur y arrive **désactivé** ; **rien n'est supprimé** — un élément présent sur un seul serveur y reste. Un serveur dont l'environnement de ce nom utilise **une autre base** refuse la synchronisation : ce n'est pas le même environnement, et rien ne change. Un serveur sans environnement de ce nom est signalé comme tel. Un cluster n'a qu'un principal : un environnement coché principal sur le serveur destinataire refuse lui aussi la synchronisation. La synchronisation fonctionne entre environnements démarrés par leur hub ; la carte de chaque environnement destinataire affiche ensuite *Paramètres reçus de …*, avec le serveur principal et la date.

---

## Traitements planifiés sur un seul serveur \{#one-server\}

Quand plusieurs serveurs partagent la même base, **Paramétrage → Administration → Paramètres**, *Réglages des tâches* › **Several servers › Run the jobs on one server only** réserve les traitements planifiés et les lignes de commande de relève à un seul serveur ; si ce serveur s'arrête, un autre prend le relais en moins de deux minutes, à partir du point atteint — voir [Global → Several servers](../configuration/system/global.md#several-servers).

Dans l'administration, les environnements démarrés affichent **Exécute les traitements**, ou *Traitements sur …* suivi du serveur qui les détient, avec **Exécuter les traitements ici** : après confirmation, les traitements passent sur le serveur de cet environnement, l'autre cesse de les exécuter à sa prochaine vérification, et un traitement en cours sur ce serveur se termine. La page [Tâches planifiées](../sync/scheduled-jobs/overview.md#several-servers) de l'environnement indique le serveur qui les exécute.

---

## Accès

L'administration n'accepte que le jeton d'administration du hub ; aucun compte NomaUBL n'intervient. Dans chaque environnement, les utilisateurs et les [rôles](../configuration/security/roles.md) sont ceux de cet environnement.

---

## Conseils & bonnes pratiques

- **Conserver le jeton d'administration dans le coffre-fort de mots de passe de l'équipe.** Il n'est affiché qu'une fois ; `nomaubl.sh hub token` en produit un nouveau à tout moment.
- **Donner un port propre à un environnement déjà en service** au moment de le placer derrière le hub : les favoris et les liens vers son ancienne adresse restent valables.
- **Mettre à jour dans l'ordre.** Installer le nouveau JAR et `nomaubl.sh` à côté du hub, lancer `nomaubl.sh hub restart`, puis **Mettre à jour** `test` avant `prod`, en lisant chaque rapport.
- **Consulter l'aperçu avant d'appliquer une synchronisation**, serveur par serveur, en ouvrant les éléments modifiés pour vérifier leurs champs.
- **Synchroniser l'horloge des serveurs** (NTP) quand les traitements s'exécutent sur un seul serveur : les serveurs comparent leurs heures pour savoir lequel exécute les traitements.
