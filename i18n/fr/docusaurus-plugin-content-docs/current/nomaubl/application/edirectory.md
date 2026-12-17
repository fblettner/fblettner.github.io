---
title: E-Annuaire
description: "Rechercher une entreprise française dans le référentiel INSEE par raison sociale, SIREN ou SIRET, lire les adresses électroniques que l'annuaire PPF détient pour elle, actives ou non, et ses participants Peppol avec la plateforme qui les opère."
keywords: [NomaUBL, e-directory, INSEE, SIREN, SIRET, PPF, recherche-entreprises, contrôle annuaire, joignable, adresse électronique, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# E-Annuaire

L'écran **E-Annuaire** permet de rechercher une entreprise française dans le **référentiel INSEE** (`recherche-entreprises.api.gouv.fr`), de lire les **adresses électroniques que l'annuaire PPF** détient pour chaque SIREN — et si elles sont actives pour la réception de factures électroniques —, ainsi que ses participants **Peppol**. Accès : **Au quotidien → E-Annuaire**. Ouverte depuis l'acheteur d'une facture, la page lance aussitôt la recherche. Elle sert uniquement à consulter : rien n'y est modifié.

Utilisations courantes :

- Récupérer le SIREN / SIRET exact d'un client avant d'émettre une facture.
- Vérifier qu'un acheteur est bien enregistré sur la Plateforme Publique de Facturation (PPF) et prêt à recevoir une facture électronique.
- Diagnostiquer un rejet d'adressage (par ex. `REJ_ADR`) en confirmant l'état dans l'annuaire pour un identifiant donné.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé.

Les deux recherches sous-jacentes sont indépendantes et jouent des rôles distincts :

- **Recherche INSEE** — confirme l'existence de la société et fournit raison sociale, adresse, état administratif. API publique gratuite, aucun identifiant requis.
- **Contrôle annuaire PPF** — vérifie que le SIREN / SIRET est inscrit comme destinataire sur la Plateforme Publique de Facturation. Utilise les identifiants configurés dans *Configuration → Système → e-directory*.

Voir la page [Configuration → Système → e-directory](../configuration/system/edirectory.md) pour le contexte global — identifiants, rôles de recherche et distinction PPF / INSEE.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 508" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="edl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="edl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="edl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="458" rx="14" fill="url(#edl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-Annuaire</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les entreprises françaises à l'INSEE, leurs adresses électroniques dans l'annuaire PPF et sur Peppol.</text>
  <rect x="240" y="82" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="98.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="868" y="82" width="92" height="26" rx="5" fill="url(#edl-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="914.0" y="98.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rechercher</text>
  <text x="240" y="126" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">12 entreprises trouvées · les 10 premières affichées</text>
  <rect x="240" y="136" width="720" height="284" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="156" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">›</text>
  <text x="266" y="156" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="340" y="156" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="380" y="156" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">12 RUE DE LA PAIX 75002 PARIS</text>
  <rect x="863" y="146" width="85" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="905.5" y="157.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">2 sur 3 actives</text>
  <rect x="813" y="146" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="835.0" y="157.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Active</text>
  <line x1="240" y1="166" x2="960" y2="166" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="186" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ADRESSES ÉLECTRONIQUES · ANNUAIRE PPF</text>
  <rect x="270" y="194" width="678" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADRESSE ÉLECTRONIQUE</text>
  <text x="430" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHÉMA</text>
  <text x="490" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SIRET</text>
  <text x="610" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SUFFIXE</text>
  <text x="680" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ROUTAGE</text>
  <text x="750" y="208.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <rect x="270" y="220" width="678" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">123456789</text>
  <text x="430" y="234.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225</text>
  <text x="490" y="234.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="610" y="234.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="680" y="234.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="750" y="223.0" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="773.0" y="234.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">active</text>
  <rect x="270" y="246" width="678" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="260.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">12345678900012</text>
  <text x="430" y="260.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225</text>
  <text x="490" y="260.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">12345678900012</text>
  <text x="610" y="260.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="680" y="260.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="750" y="249.0" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="773.0" y="260.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">active</text>
  <rect x="270" y="272" width="678" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="286.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">123456789_FGX</text>
  <text x="430" y="286.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225</text>
  <text x="490" y="286.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="610" y="286.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">FGX</text>
  <text x="680" y="286.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <rect x="750" y="275.0" width="84" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="792.0" y="286.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">non adressable</text>
  <text x="270" y="310" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">›  ÉTABLISSEMENTS · INSEE</text>
  <text x="470" y="310" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">2 · 2 actifs</text>
  <text x="270" y="332" fill="#cbd5e1" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PEPPOL</text>
  <rect x="270" y="340" width="678" height="22" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PARTICIPANT</text>
  <text x="450" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RAISON SOCIALE</text>
  <text x="590" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PLATEFORME (POINT D'ACCÈS)</text>
  <text x="760" y="354.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENREGISTRÉ LE</text>
  <rect x="270" y="366" width="678" height="22" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0225:123456789</text>
  <text x="450" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="590" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Platform A · PFR000123</text>
  <text x="760" y="380.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">2026-03-02</text>
  <rect x="270" y="392" width="678" height="22" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="406.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0009:12345678900012</text>
  <text x="450" y="406.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="590" y="406.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">smp.example.com</text>
  <text x="760" y="406.5" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">sans fiche annuaire</text>
  <rect x="240" y="428" width="720" height="30" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="447" fill="#94a3b8" fontSize="11" fontFamily="system-ui, sans-serif">›</text>
  <text x="266" y="447" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">987654321</text>
  <text x="340" y="447" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">ACME SERVICES</text>
  <rect x="836" y="435" width="112" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="892.0" y="446.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Absente de l'annuaire</text>
  <rect x="786" y="435" width="44" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="808.0" y="446.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Fermée</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un seul champ</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">raison sociale, SIREN ou SIRET</text>
  <line x1="200" y1="97.0" x2="240" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une entreprise par SIREN</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic l'ouvre</text>
  <line x1="200" y1="157.0" x2="252" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Annuaire PPF</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque adresse, active ou non</text>
  <line x1="200" y1="237.0" x2="270" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="20" y="312" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="327" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Établissements</text>
  <text x="30" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">INSEE, filtre par SIRET</text>
  <line x1="200" y1="329.0" x2="270" y2="306" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ouverte depuis une facture</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">recherche immédiate</text>
  <line x1="1000" y1="97.0" x2="960" y2="95" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">État et annuaire</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">état INSEE · adresses actives</text>
  <line x1="1000" y1="157.0" x2="948" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
  <rect x="1000" y="332" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="347" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Participants Peppol</text>
  <text x="1010" y="360" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">interrogés à l'ouverture</text>
  <line x1="1000" y1="349.0" x2="948" y2="372" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edl-arrow)"/>
</svg>

---

## Déroulement d'une recherche

Les requêtes s'enchaînent : INSEE d'abord pour trouver les entreprises, puis **un seul appel à l'annuaire PPF par entreprise** pour recenser ses identifiants enregistrés. Ouvrir ensuite une carte entreprise lance la [recherche Peppol](#peppol-directory) pour cette entreprise.

---

## Section de recherche

Un seul champ et un bouton en haut de la page ; avant une recherche, une ligne rappelle quoi saisir : *Saisissez une raison sociale, un SIREN (9 chiffres) ou un SIRET (14 chiffres).*

| Élément | Comportement |
|---|---|
| **Champ de recherche** | *Raison sociale, SIREN ou SIRET…* — une raison sociale, une partie de raison sociale, un SIREN ou un SIRET. Validation par **Entrée** ou par le bouton **Rechercher**. |
| **Bouton Rechercher** | Déclenche la recherche INSEE. Désactivé pendant l'exécution et quand le champ est vide. |

La requête est envoyée à `recherche-entreprises.api.gouv.fr` côté serveur ; l'API retourne les sociétés correspondantes avec leurs données complètes.

---

## Résultats

Les résultats sont regroupés **par entreprise** : une carte repliée par **SIREN**, avec le SIREN, la raison sociale, l'adresse du siège, l'état INSEE (*Active* ou *Fermée*) et une **synthèse des adresses électroniques** — *n adresse(s) électronique(s)* quand toutes sont actives, *e sur n actives* sinon, *Absente de l'annuaire* quand le PPF n'en détient aucune, *Annuaire illisible* ou *Annuaire non configuré dans NomaUBL* quand il n'a pas pu être interrogé. Une seule entreprise trouvée, ou celle dont le SIREN a été recherché, s'ouvre d'elle-même. Une carte ouverte présente trois groupes : les adresses électroniques, les établissements et Peppol.

### Établissements (INSEE)

*Établissements · INSEE*, replié, indique leur nombre et combien sont actifs ; déplié, chaque **SIRET** avec son adresse et son état, et un champ *Filtrer par SIRET ou adresse…*. La recherche par SIREN ou SIRET renvoie **tous** les établissements de l'entreprise (une seconde interrogation INSEE par raison sociale complète ce que la recherche numérique omet).

### Adresses électroniques

*Adresses électroniques · annuaire PPF* donne chaque identifiant enregistré pour le SIREN sur le PPF, **quelle que soit sa forme** — un SIREN, un SIREN + SIRET, un code de routage ou un suffixe, comme `123456789_FGX` —, avec son *Adresse électronique*, son *Schéma*, son *SIRET*, son *Suffixe*, son *Routage* et son *Statut* (*active* ou *non adressable*).

Le listage passe par l'endpoint `directory-check-siren` du connecteur, qui renvoie les lignes complètes avec un mappage de réponse par endpoint (formats ATGP, Yooz et Esker pris en charge — y compris les indicateurs numériques comme le `HasAssignedPlatform` 1/0 d'Esker, en plus de true/false). Quand cet endpoint n'est pas configuré, la page **l'indique** au lieu de deviner — réglez-le sous [Configuration → Système → e-directory](../configuration/system/edirectory.md). Le contrôle d'annuaire fait pendant le traitement utilise son propre endpoint.

### Annuaire Peppol \{#peppol-directory\}

Ouvrir une carte entreprise interroge aussi le **réseau Peppol public** — aucun compte requis ; le groupe affiche *Interrogation de Peppol…* pendant ce temps. Le groupe *Peppol* donne chaque **participant** enregistré pour l'entreprise, avec son nom, sa **date d'enregistrement** et la **plateforme qui l'opère** — la PA (par ex. Pennylane) avec son identifiant de siège Peppol, résolue via la découverte officielle **SML/SMP**. Les URL du point d'accès et du SMP se trouvent dans l'infobulle de la plateforme.

Les participants sont trouvés de deux façons :

- les **fiches** de l'[annuaire Peppol](https://directory.peppol.eu) qui correspondent au SIREN ;
- des **interrogations directes du SML** pour chaque identifiant qu'une entreprise française peut détenir — publier une fiche dans l'annuaire est facultatif, et certaines plateformes ne le font pas. Sont interrogés le SIREN sous les schémas `0225` et `0002`, chaque adresse inscrite dans l'annuaire PPF (simple, suffixée, SIRET, routée) sous `0225`, et le SIRET de chaque établissement sous `0009`. Un participant trouvé de cette façon affiche **sans fiche annuaire** à la place de sa date d'enregistrement.

| Colonne | Contenu |
|---|---|
| **Participant** | L'identifiant de participant Peppol (ICD + valeur, par ex. `0225:12345678900012`). |
| **Raison sociale** | Le nom du participant, tiré de sa fiche annuaire. |
| **Plateforme (point d'accès)** | La plateforme qui opère le participant, avec son identifiant de siège. Quand le certificat du SMP ne peut pas être lu, l'hôte SMP suivi de *SMP non joignable*, la raison dans l'infobulle ; `non résolu` avec la raison quand le SML n'a donné aucun SMP. Avec *Resolve platform via SMP* = `N`, l'hôte SMP. |
| **Enregistré le** | La date d'enregistrement Peppol du participant — *sans fiche annuaire* pour un participant trouvé uniquement par le SML. |

La recherche s'exécute une fois pour chaque carte entreprise ouverte — y compris une carte restée ouverte depuis une recherche précédente — et elle est aussi disponible en `POST /api/peppol-lookup` pour les intégrations (voir la [référence API](/nomaubl/api-reference)). Un participant sans plateforme joignable affiche quand même son enregistrement et son nom. Le journal serveur liste chaque participant non résolu avec sa raison. Une indisponibilité de l'annuaire Peppol ne masque pas les participants trouvés par le SML.

La page entière est aussi accessible en un seul appel : `GET /api/e-directory/search?q=…` (ou `POST` avec `{q, peppol}`) renvoie les entreprises INSEE qui correspondent à un nom, un SIREN ou un SIRET, avec siège et établissements, les lignes de l'annuaire PPF de chaque entreprise et, avec `peppol=true`, ses participants Peppol.

---

## Flux réseau (firewall) \{#network-flows\}

Tous les appels externes de l'E-Annuaire sont faits **côté serveur** — depuis le serveur NomaUBL, pas le navigateur de l'utilisateur — les règles firewall portent donc sur le trafic sortant du serveur. Hormis le connecteur PA, les destinations sont :

<svg viewBox="0 0 1000 400" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="edir-fw-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
  </defs>
  <rect x="20" y="150" width="200" height="100" rx="12" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="120" y="190" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Serveur NomaUBL</text>
  <text x="120" y="212" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">trafic sortant uniquement</text>
  <line x1="300" y1="20" x2="300" y2="380" stroke="#f87171" strokeWidth="1.4" strokeDasharray="6 4"/>
  <text x="300" y="396" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">firewall</text>
  <line x1="222" y1="200" x2="372" y2="52" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="30" width="604" height="44" rx="9" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="392" y="48" fill="#4a9eff" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Recherche d'entreprise (INSEE)</text>
  <text x="392" y="65" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">recherche-entreprises.api.gouv.fr</text>
  <text x="966" y="57" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">HTTPS 443</text>
  <line x1="222" y1="200" x2="372" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="88" width="604" height="44" rx="9" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="392" y="106" fill="#4a9eff" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Annuaire Peppol — fiches</text>
  <text x="392" y="123" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">directory.peppol.eu</text>
  <text x="966" y="115" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">HTTPS 443</text>
  <line x1="222" y1="200" x2="372" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="146" width="604" height="44" rx="9" fill="#0d1220" stroke="#4ade80" strokeWidth="1.2"/>
  <text x="392" y="164" fill="#4ade80" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">SML — zone principale (OpenPeppol)</text>
  <text x="392" y="181" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">*.participant.sml.prod.tech.peppol.org</text>
  <text x="966" y="173" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">DNS 53 · NAPTR</text>
  <line x1="222" y1="200" x2="372" y2="226" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="204" width="604" height="44" rx="9" fill="#0d1220" stroke="#94a3b8" strokeWidth="1.2"/>
  <text x="392" y="222" fill="#94a3b8" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">SML — zone de repli (ancien SML de la CE)</text>
  <text x="392" y="239" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">*.edelivery.tech.ec.europa.eu</text>
  <text x="966" y="231" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">DNS 53 · NAPTR</text>
  <line x1="222" y1="200" x2="372" y2="284" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="262" width="604" height="44" rx="9" fill="#0d1220" stroke="#fb923c" strokeWidth="1.2"/>
  <text x="392" y="280" fill="#fb923c" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Résolveurs publics — sur option (Public DNS fallback = Y)</text>
  <text x="392" y="297" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">8.8.8.8 · 1.1.1.1</text>
  <text x="966" y="289" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">DNS 53 · UDP/TCP</text>
  <line x1="222" y1="200" x2="372" y2="342" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#edir-fw-arrow)"/>
  <rect x="376" y="320" width="604" height="44" rx="9" fill="#0d1220" stroke="#a78bfa" strokeWidth="1.2"/>
  <text x="392" y="338" fill="#a78bfa" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">SMP de la plateforme de chaque participant — Resolve platform via SMP = Y</text>
  <text x="392" y="355" fill="#cbd5e1" fontSize="10" fontFamily="ui-monospace, monospace">hôte dynamique, par ex. smp.pennylane.com</text>
  <text x="966" y="347" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="ui-monospace, monospace">HTTPS 443</text>
</svg>

| Objet | Destination | Port / Protocole |
|---|---|---|
| Recherche d'entreprise (INSEE) | `recherche-entreprises.api.gouv.fr` | HTTPS 443 |
| Annuaire Peppol (fiches) | `directory.peppol.eu` | HTTPS 443 |
| Résolution SML Peppol — **zone principale** (OpenPeppol) | Requêtes DNS NAPTR sur `*.iso6523-actorid-upis.participant.sml.prod.tech.peppol.org` | DNS 53 via le résolveur du serveur |
| Résolution SML Peppol — **zone de repli** (ancien SML de la Commission européenne) | Requêtes DNS NAPTR sur `*.iso6523-actorid-upis.edelivery.tech.ec.europa.eu` | DNS 53 via le résolveur du serveur |
| Résolveurs DNS publics — uniquement avec *Public DNS fallback* = `Y`, quand le résolveur du serveur ne répond pas | `8.8.8.8`, `1.1.1.1` | DNS 53 (UDP et TCP) |
| SMP Peppol (résolution de la plateforme) — uniquement avec *Resolve platform via SMP* = `Y` | dynamique — le SMP de la plateforme de chaque participant (par ex. `smp.pennylane.com`) | HTTPS 443 |

Ce qui compte pour les règles :

- **INSEE et `directory.peppol.eu` sont des noms d'hôte fixes** — faciles à autoriser. L'entrée INSEE couvre aussi la recherche client de la modale facture et la recherche [Corriger destinataire](./invoice-detail.md#fix-buyer) (même API).
- **Deux zones SML.** OpenPeppol gère le Service Metadata Locator, dont les enregistrements de participants se trouvent dans la zone `participant.sml.prod.tech.peppol.org`. NomaUBL l'interroge en premier et garde l'ancienne zone `edelivery.tech.ec.europa.eu` en repli. Une politique DNS qui n'autorise que l'ancienne zone doit ajouter la nouvelle — sinon la plupart des participants ne sont pas trouvés.
- **L'étape SML est uniquement DNS** — pas de HTTP. Si le serveur résout déjà le DNS public via le résolveur d'entreprise, il n'y a rien à ouvrir. Certains résolveurs d'entreprise bloquent ou altèrent les requêtes NAPTR : laisser le résolveur d'entreprise relayer les requêtes NAPTR des deux zones, ou passer **Public DNS fallback** à `Y` dans les [réglages e-directory](../configuration/system/edirectory.md#peppol-lookup) et autoriser le DNS sortant (port 53, UDP et TCP) vers `8.8.8.8` et `1.1.1.1`. Ce repli est **désactivé par défaut**. Une réponse *nom inexistant* du résolveur du serveur est définitive — un identifiant non enregistré n'est pas réessayé ailleurs — et un résolveur public défaillant est écarté pour le reste de la recherche.
- **Le SMP ne peut pas être autorisé à l'avance** — c'est le domaine de la plateforme de chaque acheteur (Pennylane, Esker, Yooz… un par participant) ; la résolution de la plateforme demande donc une autorisation large *HTTPS 443 sortant* pour fonctionner de façon générale. Si ce n'est pas acceptable, passer **Resolve platform via SMP** à `N` : la recherche s'arrête à la réponse du SML et la colonne *Plateforme (point d'accès)* affiche l'hôte SMP (`smp.pennylane.com`), qui désigne déjà la plateforme — seuls son nom officiel et son identifiant de siège manquent.
- **Diagnostic.** Quand `directory.peppol.eu` est injoignable, les participants trouvés par les interrogations SML restent affichés. Si rien n'est trouvé du tout, la section Peppol indique *Peppol Directory unreachable (directory.peppol.eu) — check outbound HTTPS/firewall*.

---

## Compteur de résultats

Au-dessus des résultats, une ligne indique le nombre d'entreprises renvoyées par l'INSEE pour la requête, et combien sont affichées quand il y en a davantage (*12 entreprises trouvées · les 10 premières affichées*). Une recherche sans résultat indique *Aucune entreprise trouvée pour « … ».*

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique ouvrent l'e-annuaire. Voir [Rôles](../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Rechercher d'abord par nom, puis affiner.** INSEE retourne l'entité juridique (SIREN) et ses établissements (SIRET) — sélectionner le bon SIRET évite l'erreur courante « bon SIREN, mauvais établissement » à l'émission d'une facture.
- **Une ligne désactivée n'est pas toujours définitive.** Un acheteur peut ne pas être encore enregistré, ou un identifiant précis pas encore activé ; lui demander de s'inscrire avant de retenter. L'état de l'annuaire évolue chaque jour à mesure que les sociétés s'inscrivent sur le PPF.
- **Cibler l'identifiant exact, pas seulement le SIREN.** Les lignes d'adresses électroniques montrent quelle forme est réellement joignable — un SIREN seul, un SIREN + SIRET ou un code à suffixe. Adressez la facture à une ligne **active** ; une société peut en avoir plusieurs, seules certaines actives.
- **Vérifier l'état de l'établissement.** Un établissement cessé ne peut pas recevoir de facture, même si la société apparaît dans l'annuaire. Contrôler l'état INSEE de l'établissement avant de se fier à un mapping d'adresse électronique.
- **Si les lignes n'apparaissent pas, câbler l'endpoint.** Une liste d'annuaire vide avec la note « non configuré » signale un connecteur sans endpoint `directory-check-siren` — à régler dans *Configuration → Système → e-directory*, avec le mappage de réponse de la plateforme (ATGP, Yooz, Esker). La liste est lue dans le **Response field** de l'endpoint (`records` pour Esker, `results`…).
