---
title: E-Directory
description: "Configure la connexion à l'annuaire PPF (Portail Public de Facturation) et la recherche INSEE utilisés pour valider les codes adressage et retrouver les informations clients avant l'envoi d'une facture électronique. Deux sections présentées en cartes d'étape : Directory (Enable Check + INSEE Search) et Connector (sélecteur api-connecteur + surcharges d'endpoint par tâche)."
keywords: [NomaUBL, e-directory, annuaire, PPF, Portail Public de Facturation, INSEE, code adressage, facturation électronique, réforme facture électronique, SIREN, SIRET, api-connecteur, ppf-directory]
---

# E-Directory

L'éditeur **E-Directory** configure deux services complémentaires que NomaUBL utilise pour valider les informations destinataire avant de produire une facture électronique :

- **Annuaire PPF (Portail Public de Facturation)** — vérifie que le **code adressage électronique** porté par le document existe et est **actif** dans l'annuaire public de la facturation électronique.
- **Recherche INSEE** — interroge une entreprise par **raison sociale, SIREN ou SIRET** pour récupérer ses données d'identification officielles (raison sociale, adresse, statut d'immatriculation…).

Les deux opérations s'enchaînent généralement : une recherche INSEE résout les identifiants du client, puis la vérification dans l'annuaire PPF confirme que le code adressage figurant sur le document est valide pour ce client.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou ERP personnalisé — une fois la source mappée vers UBL.

L'éditeur présente ses **deux sections sous forme de cartes d'étape**, alignées en haut. Chaque carte indique le nom de la section et son état — les premières valeurs renseignées parmi ses champs — et un clic affiche ses champs ([fonctionnement des cartes](../settings-overview.md#section-cards)) :

1. **Directory** — sélecteur Enable Check et paramètres de recherche INSEE.
2. **Connector** — choix de l'api-connecteur qui porte le transport PPF, plus surcharges de noms d'endpoint par tâche.

---

## Accès à l'éditeur

- Accès : **Paramétrage → Administration → Paramètres → Facturation électronique → Recherche annuaire** (paramètre `e-directory`).

---

## Vue d'ensemble

<svg viewBox="0 0 1000 504" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edir-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="edir-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="edir-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.10"/></linearGradient>
    <marker id="edir-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="580" height="464" rx="14" fill="url(#edir-g-card)" stroke="#1f2937" strokeWidth="1.4"/>

  <rect x="232" y="30" width="270" height="44" rx="8" fill="#0f1626" stroke="#334155" strokeWidth="1"/>
  <rect x="240" y="37" width="16" height="16" rx="5" fill="rgba(74,158,255,0.14)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="248.0" y="48.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⌕</text>
  <text x="262" y="48.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DIRECTORY</text>
  <text x="241" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Y · 10</text>
  <line x1="503" y1="52.0" x2="515" y2="52.0" stroke="#475569" strokeWidth="1.4" markerEnd="url(#edir-flow)"/>
  <rect x="518" y="30" width="270" height="44" rx="8" fill="rgba(168,85,247,0.14)" stroke="#c084fc" strokeWidth="1.3"/>
  <rect x="526" y="37" width="16" height="16" rx="5" fill="rgba(168,85,247,0.14)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="534.0" y="48.5" fill="#c084fc" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚭</text>
  <text x="548" y="48.5" fill="#c084fc" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTOR</text>
  <text x="527" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">ppf-directory · directory-check</text>
  <line x1="220" y1="84" x2="800" y2="84" stroke="#1f2937" strokeWidth="1"/>

  <g transform="translate(0,24)">

  <text x="240" y="86" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">api-connecteur</text>
  <text x="240" y="104" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Le transport HTTP de l'annuaire PPF — auth, base URL, endpoints — vit dans un api-connecteur réutilisable.</text>

  <text x="240" y="128" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CONNECTEUR</text>
  <rect x="320" y="118" width="280" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="135" fill="#e2e8f0" fontSize="11" fontFamily="ui-monospace, monospace">ppf-directory ▾</text>
  <text x="610" y="135" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">éditer sous Connecteurs API</text>

  <text x="240" y="170" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Surcharges d'endpoint par requête</text>
  <text x="240" y="186" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">Nom d'endpoint sur ppf-directory pour chaque requête. Vide = nom par défaut affiché.</text>

  <rect x="240" y="196" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="211" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Directory check          |  directory-check</text>
  <rect x="240" y="220" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="235" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Directory check (SIREN)  |  directory-check-siren</text>
  <rect x="240" y="244" width="540" height="22" rx="4" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="259" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Directory check (SIRET)  |  directory-check-siret</text>

  <line x1="240" y1="288" x2="780" y2="288" stroke="#1f2937" strokeWidth="1"/>

  <text x="240" y="312" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Section Directory — aperçu</text>
  <text x="240" y="334" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENABLE CHECK</text>
  <rect x="346" y="324" width="160" height="26" rx="5" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="356" y="341" fill="rgb(50,215,75)" fontSize="11" fontFamily="ui-monospace, monospace">Y ▾</text>
  <text x="520" y="341" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">interroge la PPF avant chaque facture</text>

  <text x="240" y="378" fill="#cbd5e1" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Recherche INSEE</text>
  <text x="240" y="400" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RESULTS PER PAGE</text>
  <rect x="346" y="390" width="100" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="356" y="407" fill="#e2e8f0" fontSize="11" fontFamily="ui-monospace, monospace">10</text>
  <text x="460" y="407" fill="#64748b" fontSize="9" fontStyle="italic" fontFamily="system-ui, sans-serif">nombre de résultats par recherche INSEE</text>

  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">api-connecteur réutilisable</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucun champ d'auth ni endpoint inline</text>
  <line x1="200" y1="115" x2="320" y2="128" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-arrow)"/>

  <rect x="820" y="220" width="160" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="830" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Surcharges par requête</text>
  <text x="830" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">SIREN seul / SIRET / générique</text>
  <line x1="820" y1="236" x2="780" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-arrow)"/>

  <rect x="20" y="326" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="341" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vérification d'annuaire</text>
  <text x="30" y="354" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">interrogation PPF avant envoi</text>
  <line x1="200" y1="342" x2="346" y2="338" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-arrow)"/>

  <rect x="820" y="392" width="160" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="830" y="407" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recherche INSEE</text>
  <text x="830" y="420" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">recherche société par SIREN/SIRET</text>
  <line x1="820" y1="408" x2="446" y2="404" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-arrow)"/>

  </g></svg>

---

## Carte 1 — Directory

### Vérification d'annuaire (Directory Check)

| Champ | Valeurs | Description |
|---|---|---|
| **Enable Check** | `Y` / `N` | Quand cette option est activée, NomaUBL interroge l'annuaire PPF **avant l'envoi de chaque facture** pour vérifier que le **code adressage électronique** du document existe et est actif dans l'annuaire public. À désactiver pour ignorer la vérification (utile en test). |
| **Recipient not found** | `Warn and send (default)` / `Block the send — invoice stops at validation failed` | Comportement quand le contrôle ne trouve pas le destinataire. **Warn** : l'absence est enregistrée comme anomalie de niveau avertissement `DIRECTORY_CHECK` et la facture part. **Block** : sur une facture destinée à la plateforme, une réponse définitive — destinataire non inscrit, ou trouvé mais non joignable — ou une adresse électronique absente (`EndpointID`) est une anomalie bloquante ; la facture s'arrête en échec de validation (`9905`) et n'est pas envoyée. Une erreur de connecteur ou de réseau reste un avertissement dans les deux modes, et les factures paramétrées pour ne pas être envoyées ne sont jamais bloquées. |

### Recherche INSEE

| Champ | Défaut | Description |
|---|---|---|
| **Results per page** | `10` | Nombre maximal de résultats renvoyés par requête de recherche INSEE. Augmenter pour élargir chaque page de résultats, diminuer pour limiter la taille des réponses réseau. |

### Recherche Peppol \{#peppol-lookup\}

Réglages de la [recherche Peppol](../../application/edirectory.md#peppol-directory) de la page E-Directory, pour les serveurs placés sur un réseau restreint (voir [Flux réseau](../../application/edirectory.md#network-flows)).

| Champ | Défaut | Description |
|---|---|---|
| **Resolve platform via SMP** | `Y` | `Y` lit le nom et l'identifiant de siège de la plateforme dans le certificat de son SMP — HTTPS vers le SMP de chaque plateforme. `N` s'arrête à la réponse du SML : la colonne *Plateforme* affiche l'hôte SMP (par ex. `smp.pennylane.com`), sans appel à attendre. Choisir `N` quand le réseau n'autorise pas le HTTPS vers les SMP des plateformes. |
| **Public DNS fallback** | `N` | `N` n'utilise que le résolveur du serveur. `Y` relance les interrogations SML via `8.8.8.8` / `1.1.1.1` quand ce résolveur ne répond pas. Garder `N` quand le réseau interdit les résolveurs externes. |

---

## Carte 2 — Connector

Le transport HTTP de l'annuaire PPF — flux d'authentification, base URL, endpoints — vit dans un [api-connecteur](../api-connectors.md) réutilisable. Cette page **le référence par son nom uniquement** et ne porte jamais de champ d'auth ni d'endpoint HTTP en ligne. L'`ppf-directory` embarqué couvre le flux standard ; choisir un connecteur personnalisé quand l'annuaire utilise un schéma d'auth non standard ou route via une passerelle tenant.

### api-connecteur

| Champ | Description |
|---|---|
| **Connector** | Liste déroulante des templates `api-connector`. Le connecteur sélectionné porte le `baseUrl` de l'annuaire, l'`authType`, les identifiants, l'endpoint de jeton et le catalogue d'endpoints HTTP. Modifier le connecteur lui-même sous [Connecteurs API](../api-connectors.md). |

### Surcharges d'endpoint par requête

Quand l'api-connecteur utilise des noms d'endpoint différents des défauts, saisir une surcharge ci-dessous. Laisser vide pour utiliser le nom par défaut affiché.

| Champ | Défaut | Utilisé par |
|---|---|---|
| **Directory check** | `directory-check` | Vérification générique (quand le document porte déjà l'identifiant de routage). |
| **Directory check (SIREN)** | `directory-check-siren` | Branche de recherche quand seul un SIREN est connu. |
| **Directory check (SIRET)** | `directory-check-siret` | Branche de recherche quand un SIRET est connu. |

---

## Conseils & bonnes pratiques

- **Garder Enable Check activé en production.** L'envoi d'une facture avec un code adressage inactif ou inconnu provoque un rejet en aval par la Plateforme Agréée destinataire.
- **Utiliser la recherche INSEE pour amorcer les fiches clients.** Une requête par SIREN / SIRET évite les erreurs de saisie et aligne les données NomaUBL sur le registre officiel.
- **Modifier les timeouts et les paramètres TLS sur l'api-connecteur lui-même.** Les paramètres au niveau HTTP vivent sur la page [Connecteurs API](../api-connectors.md), pas ici — un même connecteur peut servir plusieurs pages, le timeout et le drapeau SSL Verify se règlent une seule fois.
- **Ne jamais désactiver SSL Verify en production.** Cette désactivation expose les identifiants et les métadonnées des documents à des attaques man-in-the-middle. À régler sur l'api-connecteur, pas ici.
- **Le connecteur PPF est embarqué.** Une installation neuve ship déjà un connecteur `ppf-directory` qui pointe sur les endpoints standards — choisir le connecteur dans la liste déroulante suffit. Les connecteurs personnalisés ne sont utiles que pour des transports non standards.
