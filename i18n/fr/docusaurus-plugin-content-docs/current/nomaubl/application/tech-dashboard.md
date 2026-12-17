---
title: Tableau de bord IT
description: "Le Tableau de bord IT de NomaUBL : cartes de santé (application, base de données, disque, mémoire, planificateur), les quatre cartes de reprise (échec d'envoi, en attente de revue, à retraiter, à retraiter entièrement) avec leurs actions en masse suivies dans une fenêtre, les taux d'erreur et de relance, le contrôle de la configuration, les traitements sur 14 jours, ce qui s'exécute en ce moment (processus avec Arrêter, événements en direct, planificateur avec suspension des relèves, sessions), les erreurs récentes, le système, les dossiers et les tables de la base — relu toutes les 30 secondes."
keywords: [NomaUBL, tableau de bord IT, santé, mémoire, ramasse-miettes, ping base de données, disque, planificateur, suspendre les relèves, recalculer, échec d'envoi, tout renvoyer, tout retraiter, taux d'erreur, taux de relance, contrôle de la configuration, documents traités par jour, temps de traitement, traitements en cours, événements en direct, sessions actives, erreurs récentes, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Tableau de bord IT

Le **Tableau de bord IT** est la vue de l'équipe informatique sur NomaUBL. Il se lit de haut en bas comme une liste de contrôle : **tout fonctionne-t-il ?** (cinq cartes de santé), **qu'y a-t-il à faire ?** (quatre cartes de reprise avec leur action en masse), **comment se passent les traitements ?** (taux d'erreur et de relance, contrôle de la configuration, 14 jours de traitements), **qu'est-ce qui s'exécute en ce moment ?** et les **erreurs récentes**, puis le système, les dossiers et les tables de la base. Il complète [Exploitation](./dashboard.md), qui suit les factures plutôt que le serveur, et s'applique quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé.

Accès : **IT → Tableau de bord IT**. Le tableau de bord n'a pas de période : il se relit **toutes les 30 secondes** tant que *En direct (toutes les 30 s)* est coché.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 404" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nitd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nitd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nitd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nitd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="370" rx="14" fill="url(#nitd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Tableau de bord IT</text>
  <text x="240" y="63" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Santé de l'exploitation, ce que l'IT a à faire, les traitements et ce qui s'exécute en ce moment.</text>
  <rect x="460" y="80" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="496.0" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Recalculer</text>
  <rect x="538" y="80" width="47" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="561.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Excel</text>
  <rect x="591" y="80" width="37" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="609.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF</text>
  <rect x="638" y="86" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M640.5,91.5 L642.8,93.8 L646.8,89" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="655" y="95" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">En direct (toutes les 30 s)</text>
  <rect x="240" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="252" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATION</text>
  <text x="252" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">2026.12.16.1</text>
  <text x="252" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">en service depuis 3 h 45 min</text>
  <rect x="385" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="385" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="397" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE DE DONNÉES</text>
  <text x="397" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">9 ms</text>
  <text x="397" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">PostgreSQL</text>
  <rect x="530" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="530" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="542" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DISQUE</text>
  <text x="542" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">77 % libre</text>
  <text x="542" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">App home</text>
  <rect x="675" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="675" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="687" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MÉMOIRE</text>
  <text x="687" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">2 %</text>
  <text x="687" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">GC : 56 passages, 0,1 s</text>
  <rect x="820" y="114" width="140" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="820" y="114" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="832" y="130" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLANIFICATEUR</text>
  <text x="832" y="150" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">En marche</text>
  <text x="832" y="166" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">5 actives sur 7</text>
  <rect x="240" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="188" width="3" height="74" rx="1.5" fill="#f87171"/>
  <text x="252" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉCHEC D'ENVOI (9904)</text>
  <text x="252" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">3</text>
  <rect x="252" y="236" width="100" height="18" rx="5" fill="url(#nitd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="302.0" y="248.5" fill="#e2e8f0" fontSize="8.2" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout renvoyer (3)</text>
  <rect x="421" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="421" y="188" width="3" height="74" rx="1.5" fill="#94a3b8"/>
  <text x="433" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EN ATTENTE DE REVUE</text>
  <text x="433" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <rect x="602" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="602" y="188" width="3" height="74" rx="1.5" fill="#fb923c"/>
  <text x="614" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">À RETRAITER</text>
  <text x="614" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <rect x="614" y="236" width="104" height="18" rx="5" fill="url(#nitd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="666.0" y="248.5" fill="#e2e8f0" fontSize="8.2" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout retraiter (4)</text>
  <rect x="783" y="188" width="175" height="74" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="783" y="188" width="3" height="74" rx="1.5" fill="#94a3b8"/>
  <text x="795" y="204" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">À RETRAITER ENTIÈREMENT</text>
  <text x="795" y="226" fill="#e2e8f0" fontSize="15" fontWeight="700" fontFamily="system-ui, sans-serif">0</text>
  <rect x="795" y="236" width="109" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="849.5" y="248.5" fill="#94a3b8" fontSize="8.2" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir les factures</text>
  <rect x="240" y="274" width="234" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="274" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="252" y="290" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAUX D'ERREUR · 14 J</text>
  <text x="252" y="310" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="252" y="326" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">aujourd'hui · 64 sur 14 j · 4,6 par jour</text>
  <rect x="480" y="274" width="234" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="480" y="274" width="3" height="62" rx="1.5" fill="#fb923c"/>
  <text x="492" y="290" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAUX DE RELANCE · 14 J</text>
  <text x="492" y="310" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">4 %</text>
  <text x="492" y="326" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">orange dès 3 %, rouge dès 10 %</text>
  <rect x="720" y="274" width="234" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="720" y="274" width="3" height="62" rx="1.5" fill="#4ade80"/>
  <text x="732" y="290" fill="#64748b" fontSize="8" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONFIGURATION</text>
  <text x="732" y="310" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Aucun problème</text>
  <text x="732" y="326" fill="#94a3b8" fontSize="7.8" fontFamily="system-ui, sans-serif">0 erreur · 0 avertissement</text>
  <text x="240" y="360" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">Puis : documents traités par jour · temps de traitement par modèle · traitements en cours (Arrêter) · événements en direct</text>
  <text x="240" y="376" fill="#94a3b8" fontSize="8.6" fontFamily="system-ui, sans-serif">planificateur · sessions actives · erreurs récentes · système · contrôle de la configuration · dossiers · tables de la base</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recalculer</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">NomaUBL recompte ses chiffres</text>
  <line x1="200" y1="97.0" x2="460" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tuiles de santé</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">colorées selon leur état</text>
  <line x1="200" y1="157.0" x2="240" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une reprise</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">confirmée, puis suivie</text>
  <line x1="200" y1="247.0" x2="260" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Taux d'erreur</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aujourd'hui contre 13 jours</text>
  <line x1="200" y1="317.0" x2="250" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En direct</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">relu toutes les 30 s</text>
  <line x1="1000" y1="97.0" x2="913" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Planificateur</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">relèves, tâches planifiées</text>
  <line x1="1000" y1="157.0" x2="940" y2="150" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ouvrir les factures</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la liste sur leur statut</text>
  <line x1="1000" y1="247.0" x2="955" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nitd-arrow)"/>
</svg>

---

## La barre du tableau de bord \{#bar\}

| Contrôle | Effet |
|---|---|
| **Recalculer** | Fait recompter à NomaUBL les chiffres qu'il conserve un moment — les documents traités par jour ; un message indique l'heure du nouveau calcul. La relecture toutes les 30 secondes continue. |
| **Excel**, **PDF** | Exportent le tableau de bord tel qu'il est affiché. |
| **En direct (toutes les 30 s)** | Relit toutes les cartes toutes les 30 secondes ; décoché, les cartes restent en l'état. |

---

## Santé \{#health\}

Cinq cartes, chacune colorée selon son état :

| Carte | Contenu |
|---|---|
| **Application** | La version et `en service depuis …`. |
| **Base de données** | Le ping en ms, la base et son schéma. |
| **Disque** | `… % libre` sur le répertoire de NomaUBL et sa taille. |
| **Mémoire** | L'occupation mémoire en %, `utilisée / max Mo` et les chiffres du ramasse-miettes (*GC : 62 passages, 0,3 s de pause (moy. 5 ms)*). |
| **Planificateur** | *En marche*, le nombre de tâches de NomaUBL actives (*5 actives sur 7* : l'import plateforme, la récupération des statuts, le cycle e-reporting, les accusés e-reporting, les paiements encaissés, les accusés de réception des statuts et chaque collecte), la fenêtre silencieuse (*(en cours)* tant qu'elle dure) et la prochaine tâche avec son heure. |

La carte **Planificateur** porte trois boutons :

- **Suspendre les relèves** met en attente l'import plateforme et la récupération des statuts — ceux qui sont actifs — jusqu'au redémarrage de NomaUBL, sans toucher à leurs réglages : un redémarrage les relance toujours. **Reprendre les relèves** lève cette attente. Pendant la [fenêtre silencieuse quotidienne](../configuration/system/global.md), les deux relèves sautent d'elles-mêmes leurs exécutions.
- **Tâches planifiées** ouvre [la liste des tâches de NomaUBL](../sync/scheduled-jobs/overview.md), où chacune se lance, se suspend et se modifie.

---

## Reprises \{#recoveries\}

Quatre cartes comptent les factures qui attendent une action de l'informatique. Chacune ne propose son action en masse que si elle a quelque chose à traiter, avec le nombre dans son bouton.

### Échec d'envoi (9904) \{#send-failed\}

Les factures bloquées en *Échec d'envoi*, en attente d'un nouvel envoi à la plateforme. **Tout renvoyer (n)** les renvoie toutes à la [Plateforme Agréée](../configuration/system/einvoicing.md) ; chaque facture passe par les [règles de renvoi](./invoices.md). NomaUBL cadence les envois selon ses paramètres globaux — *Parallel workers* (4) et *Delay per worker (ms)* (100) — pour rester dans le débit admis par la plateforme. L'équivalent planifié est la tâche [Reprise automatique](../sync/scheduled-jobs/auto-retry.md), qui emprunte le même renvoi.

### En attente de revue \{#waiting-for-review\}

Les factures **retenues avant envoi** — celles dont le type de document porte l'indicateur d'envoi `W` (*En attente*) sur la page [Types de document](../configuration/system/document-types.md) : générées et validées, volontairement non transmises pour être vérifiées d'abord. **Tout envoyer (n)** libère toutes les factures retenues vers la plateforme. Une facture créée ou validée mais non envoyée pour une autre raison reste en l'état.

### À retraiter \{#to-reprocess\}

Les factures **déposées mais non transmises** par la plateforme (statut 200, motif `NON_TRANSMISE`), sur un modèle où **Allow reprocess** est activé. **Tout retraiter (n)** régénère chacune à partir de sa source archivée — PDF / XML lisible et fichier UBL — sans envoi : le statut est conservé, une ligne *Retraitement* s'ajoute à l'historique — voir [Documents → Allow reprocess](../management/documents.md).

### À retraiter entièrement \{#to-reprocess-full\}

Les factures en **échec de validation** (`9905`) sur un modèle où **Allow full reprocess** est activé. Une fois les données corrigées dans le système source, **Tout retraiter (n)** retraite chacune **en totalité** à partir de sa source archivée : l'enrichissement est interrogé de nouveau, l'UBL régénéré, validé et envoyé à la plateforme si le modèle et le type de document le prévoient. L'historique des statuts est conservé et un marqueur de retraitement ouvre un nouveau cycle.

Les deux retraitements s'exécutent **par lot, un par modèle**, en arrière-plan : le paramètre global **Max threads** borne le parallélisme, et aucune facture n'est traitée deux fois.

### Confirmée, puis suivie \{#shared-progress-window\}

Chaque bouton de reprise demande d'abord une confirmation qui rappelle le nombre de factures, puis une fenêtre **suit la tâche de NomaUBL** à mesure qu'elle avance : traitées, réussies, en échec.

| Bouton | Effet |
|---|---|
| **Annuler** | Arrête un renvoi avant la facture suivante ; les factures déjà envoyées le restent. |
| **Continuer en arrière-plan** | Ferme la fenêtre pendant que la tâche se poursuit ; la carte indique qu'elle est en cours, et l'utilisateur est prévenu à la fin. |

**Ouvrir les factures**, sur *Échec d'envoi*, *À retraiter* et *À retraiter entièrement*, ouvre la liste [E-Invoicing](./invoices.md) sur leur statut (9904, 200, 9905).

---

## Taux et configuration

| Carte | Contenu |
|---|---|
| **Taux d'erreur · 14 j** | Les erreurs de validation du jour, colorées par rapport aux 13 jours précédents : rouge à plus de 20 % au-dessus de leur moyenne par jour, orange à 20 % près, vert à plus de 20 % en dessous ; en dessous, le total sur 14 jours et la moyenne par jour. |
| **Taux de relance · 14 j** | Les relances (9904 / 9907) rapportées aux factures envoyées : orange dès 3 %, rouge dès 10 %. |
| **Configuration** | Le nombre d'erreurs et d'avertissements du contrôle de configuration de NomaUBL, détaillé plus bas. |

---

## Traitements

| Carte | Contenu |
|---|---|
| **Documents traités par jour** | Les 14 derniers jours, en barres empilées : *Traités* et *Erreur technique*. NomaUBL conserve ces comptes un moment : **Recalculer** les recompte. |
| **Temps de traitement par modèle** | Par modèle : le nombre d'exécutions, la durée moyenne et la plus longue en secondes. |

---

## En ce moment \{#right-now\}

### Traitements en cours \{#running-processes\}

Les JVM de traitement en cours sur le serveur NomaUBL, chacune avec son mode, son numéro de processus, sa dernière ligne et sa durée ; une JVM laissée par une instance précédente, un cron ou un lancement manuel est marquée *détaché* (*sortie non capturée*). **Arrêter**, après confirmation, met fin au processus et à ses propres sous-processus seulement : les factures en cours restent dans leur état et les fichiers d'entrée sont conservés. Rien n'est arrêté au redémarrage du serveur : un lot peut se poursuivre pendant une mise à jour.

### Événements de traitement en direct

Les derniers événements de traitement de NomaUBL, du plus récent au plus ancien, **relus toutes les 5 secondes** : le mode, la méthode (`JOB START`, `JOB END`…) et le modèle, puis le message et l'heure. Une ligne dont le message contient une erreur s'affiche en rouge. L'historique complet se trouve dans le [Journal de traitement](./diagnostics/processing-log.md).

### Planificateur

Toutes les tâches que NomaUBL exécute de lui-même — *Relève des imports PA*, *Récupération des statuts PA*, *Cycle e-reporting*, *Accusés e-reporting*, *Paiements encaissés (212)*, *Accusés de réception des statuts (CDAR)*, *Factures reçues*, *Rétention*, *Rapport d'utilisation* — puis chaque collecte et chaque rapport quotidien. Chaque ligne indique son intervalle ou son heure quotidienne, sa dernière exécution (*jamais exécutée*), la prochaine, et son état : *ON*, *OFF* ou *EN PAUSE*, en rouge avec l'erreur quand sa dernière exécution a échoué.

### Sessions actives

Le nombre d'utilisateurs connectés à NomaUBL, avec leurs noms — ou *L'authentification est désactivée dans NomaUBL*.

---

## Erreurs récentes

Les dernières erreurs de NomaUBL : la règle ou la source, la facture quand elle en désigne une, le message et l'heure. Chaque ligne mène à sa place : la facture qu'elle désigne ; le [journal de traitement](./diagnostics/processing-log.md) pour une erreur d'exécution ; sinon les [événements d'intégration](./diagnostics/integration-errors.md) de son document ou de sa règle.

---

## Système, contrôle de la configuration, dossiers, tables \{#technical-details\}

| Carte | Contenu |
|---|---|
| **Système** | La version et sa date de construction, le profil AFNOR, Java, le système d'exploitation, la durée de service de NomaUBL, la mémoire, les cœurs, les threads, la base, son schéma et son ping. |
| **Contrôle de la configuration** | Chaque problème trouvé, par clé, avec son message et son niveau (erreur ou avertissement) : le connecteur de la plateforme (adresse, authentification, endpoint `import`), l'e-annuaire, l'e-reporting, et les codes de statut reçus de la plateforme mais absents du [catalogue des statuts](../configuration/system/statuses.md). |
| **Dossiers** | Les dossiers de NomaUBL (répertoire principal, traitement, entrée, sorties, archive, erreurs) : le chemin, l'espace libre et total, le nombre de fichiers. |
| **Tables de la base** | Chaque table de NomaUBL avec son nombre de lignes — utile pour repérer une croissance inattendue. |

---

## Accès

Le tableau de bord est attribué au rôle *Administrateur de la facturation électronique* et à *Lecteur – toutes applications* (qui le consulte sans agir) — voir [Rôles](../configuration/security/roles.md). Les reprises, **Suspendre les relèves** et **Arrêter** passent par NomaUBL au nom de l'utilisateur connecté : son rôle NomaUBL doit les permettre. Un bouton dont l'utilisateur ne détient pas les fonctions n'est pas affiché : un lecteur voit les cartes sans aucun de leurs boutons.

---

## Conseils & bonnes pratiques

- **Surveiller la mémoire, le ping de la base et le disque.** Les trois signaux d'alerte précoce — une dérive mémoire avant un manque de mémoire, une latence de la base avant un blocage, le volume de l'archive avant la saturation du disque.
- **Garder *Événements de traitement en direct* ouvert pendant une mise en production ou un import en lot.** Les tâches qui démarrent et se terminent s'affichent en temps réel, les erreurs en rouge.
- **Le contrôle de la configuration ne doit signaler aucun problème.** Un nombre supérieur à zéro après un déploiement est le chemin le plus court vers « qu'est-ce qui a changé ».
- **Laisser une longue reprise se poursuivre en arrière-plan.** Sa carte indique qu'elle est en cours, et l'utilisateur est prévenu à la fin.
- **Suspendre les relèves pendant une maintenance de la plateforme**, plutôt que de désactiver les tâches : leurs réglages restent, et un redémarrage les relance.
