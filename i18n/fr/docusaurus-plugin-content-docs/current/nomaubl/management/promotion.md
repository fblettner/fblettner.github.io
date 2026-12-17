---
title: Promotion
description: "Transférer la configuration NomaUBL d'une instance à l'autre élément par élément — documents avec leurs fichiers XSL, RTF et Schematron, modèles PDF, listes, règles de notification, rapports quotidiens, reprises automatiques, contrôles du cycle de vie, connecteurs et modèles de réglages — dans un paquet sans les clés propres à l'instance, avec aperçu, comparaison champ par champ et instantané de version avant chaque écriture."
keywords: [NomaUBL, promotion, export, import, paquet, environnements, développement, recette, production, transport de configuration, aperçu, comparaison, instantané, clés d'instance, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Promotion

La page **Promotion** transfère la configuration d'une instance à une autre — du développement vers la recette, de la recette vers la production — **élément par élément**, avec les fichiers utilisés par chaque élément. Une promotion montre d'abord ce qu'elle changerait sur la cible, clé par clé, puis l'écrit après un instantané de version ; un paquet fait de même entre des instances qui ne communiquent pas. Les clés propres à une instance — mots de passe, URL, hôtes, licence, nom de l'environnement… — **ne voyagent jamais** et ne sont jamais écrasées sur la cible.

Accès : **Paramétrage → Administration → Promotion**. La page a trois modes : **Préparer et promouvoir** (choisir des éléments et leurs fichiers, les vérifier et les promouvoir vers une autre instance, ou les télécharger en paquet), **Importer un paquet** (appliquer un paquet à cette instance, après son plan) et **Historique** (chaque export, import et promotion). Un bandeau rappelle ce qui ne voyage jamais.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 482" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="promlf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="promlf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="promlf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="promlf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="452" rx="14" fill="url(#promlf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Promotion</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Transférer modèles, listes, tâches, connecteurs et paramètres vers une autre instance NomaUBL.</text>
  <rect x="636" y="76" width="322" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="637" y="77" width="132" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="703.0" y="90.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Préparer et promouvoir</text>
  <line x1="770" y1="81" x2="770" y2="93" stroke="#334155" strokeWidth="1"/>
  <text x="827.0" y="90.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Importer un paquet</text>
  <line x1="884" y1="81" x2="884" y2="93" stroke="#334155" strokeWidth="1"/>
  <text x="921.0" y="90.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Historique</text>
  <rect x="240" y="106" width="720" height="22" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="250" y="121" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Mots de passe, secrets, jetons, clés d'API, licence, URL, hôtes, utilisateurs et paramètres propres à l'environnement ne voyagent jamais.</text>
  <rect x="240" y="138" width="380" height="314" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="248" y="146" width="364" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="258" y="160.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">Trouver un élément, ou un document qui l'utilise…</text>
  <rect x="252" y="181" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="190" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">MODÈLES DE DOCUMENTS  1 sur 9</text>
  <rect x="252" y="213" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,218.5 L256.8,220.8 L260.8,216" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="222" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">invoices</text>
  <text x="272" y="236" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Factures JD Edwards</text>
  <rect x="272" y="242" width="85" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="314.5" y="252.7" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">ubl/invoices.xsl</text>
  <rect x="361" y="242" width="102" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="412.0" y="252.7" fill="#4a9eff" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">template/invoice.rtf</text>
  <rect x="252" y="271" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="269" y="280" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="272" y="280" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">credit_notes</text>
  <text x="272" y="294" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Avoirs JD Edwards</text>
  <rect x="272" y="300" width="102" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="323.0" y="310.7" fill="#94a3b8" fontSize="7.5" textAnchor="middle" fontFamily="system-ui, sans-serif">ubl/credit_notes.xsl</text>
  <rect x="252" y="327" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M254.5,332.5 L256.8,334.8 L260.8,330" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="269" y="336" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">MODÈLES PDF  1 emporté</text>
  <text x="272" y="354" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">invoices-modern</text>
  <rect x="380" y="344" width="47" height="15" rx="7.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="403.5" y="354.7" fill="#c084fc" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">emporté</text>
  <rect x="632" y="138" width="328" height="314" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="644" y="156" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SÉLECTION</text>
  <text x="644" y="176" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">1 élément(s) · 1 emporté(s) · 3 fichier(s)</text>
  <text x="644" y="202" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Instance cible</text>
  <rect x="762" y="190" width="186" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="772" y="204.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">production  ▾</text>
  <text x="644" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Ce que la cible a déjà</text>
  <rect x="644" y="242" width="233" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="645" y="243" width="131" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="710.5" y="256.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Remplacer par les miens</text>
  <line x1="777" y1="247" x2="777" y2="259" stroke="#334155" strokeWidth="1"/>
  <text x="827.0" y="256.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Garder les leurs</text>
  <text x="644" y="286" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Commentaire</text>
  <rect x="762" y="274" width="186" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="772" y="288.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Code d'exonération TVA</text>
  <text x="644" y="322" fill="#4ade80" fontSize="8.5" fontFamily="system-ui, sans-serif">Vérifié sur production — rien d'écrit encore</text>
  <rect x="644" y="330" width="304" height="20" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="343.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉLÉMENT OU FICHIER</text>
  <text x="794" y="343.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LÀ-BAS</text>
  <rect x="644" y="354" width="304" height="18" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="366.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="794" y="355.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="819.5" y="366.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <rect x="644" y="376" width="304" height="18" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="388.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ubl/invoices.xsl</text>
  <rect x="794" y="377.0" width="51" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="819.5" y="388.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">modifié</text>
  <rect x="644" y="398" width="304" height="18" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="410.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">invoices-modern</text>
  <rect x="794" y="399.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="819.5" y="410.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">nouveau</text>
  <rect x="644" y="422" width="127" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="707.5" y="436.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger en paquet</text>
  <rect x="811" y="422" width="137" height="22" rx="5" fill="url(#promlf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="879.5" y="436.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Vérifier sur production</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois modes</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">préparer, importer, historique</text>
  <line x1="200" y1="93.0" x2="636" y2="87" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
  <rect x="20" y="142" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="157" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qui ne voyage jamais</text>
  <text x="30" y="170" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chaque instance garde les siens</text>
  <line x1="200" y1="159.0" x2="240" y2="117" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Éléments par nature</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">leurs fichiers cochés avec eux</text>
  <line x1="200" y1="237.0" x2="252" y2="236" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
  <rect x="20" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Emporté</text>
  <text x="30" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ce qu'un élément cite</text>
  <line x1="200" y1="417.0" x2="410" y2="359" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
  <rect x="1000" y="186" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="201" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cible et politique</text>
  <text x="1010" y="214" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Paramètres › Cibles de promotion</text>
  <line x1="1000" y1="203.0" x2="948" y2="202" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le plan de la cible</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nouveau, modifié, identique…</text>
  <line x1="1000" y1="317.0" x2="948" y2="360" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
  <rect x="1000" y="416" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="431" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier d'abord</text>
  <text x="1010" y="444" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">puis Promouvoir, confirmé</text>
  <line x1="1000" y1="433.0" x2="948" y2="433" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#promlf-arrow)"/>
</svg>

<svg viewBox="0 0 760 170" xmlns="http://www.w3.org/2000/svg" style={{width: '100%', maxWidth: '760px', margin: '24px 0', fontFamily: 'system-ui, sans-serif'}}>
  <defs><marker id="pr-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#4a9eff"/></marker></defs>
  <rect x="10" y="30" width="200" height="110" rx="10" fill="rgba(74,158,255,0.08)" stroke="#4a9eff"/>
  <text x="110" y="55" textAnchor="middle" fontSize="14" fontWeight="700" fill="currentColor">Instance source</text>
  <text x="110" y="80" textAnchor="middle" fontSize="12" fill="currentColor">Exporter : cocher les éléments</text>
  <text x="110" y="100" textAnchor="middle" fontSize="12" fill="currentColor">ce qu'il emporte</text>
  <text x="110" y="120" textAnchor="middle" fontSize="12" fill="currentColor">Télécharger en paquet</text>
  <line x1="210" y1="85" x2="280" y2="85" stroke="#4a9eff" strokeWidth="2" markerEnd="url(#pr-arrow)"/>
  <rect x="285" y="30" width="190" height="110" rx="10" fill="rgba(148,163,184,0.08)" stroke="rgba(148,163,184,0.6)"/>
  <text x="380" y="55" textAnchor="middle" fontSize="14" fontWeight="700" fill="currentColor">Paquet (.zip)</text>
  <text x="380" y="80" textAnchor="middle" fontSize="12" fill="currentColor">manifest.json</text>
  <text x="380" y="100" textAnchor="middle" fontSize="12" fill="currentColor">items/ · files/</text>
  <text x="380" y="120" textAnchor="middle" fontSize="12" fill="currentColor">sans clés d'instance</text>
  <line x1="475" y1="85" x2="545" y2="85" stroke="#4a9eff" strokeWidth="2" markerEnd="url(#pr-arrow)"/>
  <rect x="550" y="30" width="200" height="110" rx="10" fill="rgba(50,215,75,0.08)" stroke="rgb(50,215,75)"/>
  <text x="650" y="55" textAnchor="middle" fontSize="14" fontWeight="700" fill="currentColor">Instance cible</text>
  <text x="650" y="80" textAnchor="middle" fontSize="12" fill="currentColor">Importer : aperçu et écarts</text>
  <text x="650" y="100" textAnchor="middle" fontSize="12" fill="currentColor">règle et commentaire</text>
  <text x="650" y="120" textAnchor="middle" fontSize="12" fill="currentColor">Appliquer, après instantané</text>
</svg>

---

## Ce qui peut être promu

| Type | Contenu de l'élément | Transféré avec lui |
|---|---|---|
| **Modèle de document** | Un [document](./documents.md). | Ses fichiers — XSL de pré-traitement, XSL d'indexation, RTF, XSLT UBL et son complément PDF (`.pdf.json`), Schematron spécifique — et le [modèle PDF](./pdf-templates.md) qu'il désigne. |
| **Modèle PDF** | Un modèle PDF. | — |
| **Formulaire de saisie** | Un [formulaire de saisie](../configuration/entry-forms.md) de l'éditeur de facture. | — (les droits des rôles restent propres à chaque environnement) |
| **Liste** | Une [liste de référence](../configuration/reference-lists.md) ou une [liste personnalisée](../configuration/custom-lists.md). | — |
| **Règle de notification** | Une [règle de notification](./notification-rules.md). | — |
| **Analyses** · **Tableaux de bord** | Une analyse ou un tableau de bord enregistré de l'[Explorateur](../application/explorer.md). | Un tableau de bord emporte les analyses de ses tuiles. |
| **Synthèses quotidiennes** · **Relances groupées** · **Contrôles de statut** | Un [rapport quotidien](../sync/scheduled-jobs/daily-digest.md), une [reprise automatique](../sync/scheduled-jobs/auto-retry.md) ou un [contrôle du cycle de vie](../sync/scheduled-jobs/lifecycle-checks.md). | — |
| **Connecteur** | Un connecteur API, SQL, base de données ou FTP, sans ses secrets ni ses cibles. | — |
| **Modèle de réglages** | E-invoicing, e-reporting, annuaire, dossiers surveillés, contrôles d'intégrité, requêtes de rapports ou file d'impression JDE, sans ses clés d'instance. | — |
| **Fichier** | Le fichier commun des valeurs UBL par défaut (`ubl-defaults.xsl`, les valeurs propres à l'exploitant dans la XSL commune), et **chaque fichier utilisé par un document** — transformation, XSL, RTF, feuille UBL, Schematron client, mise en page PDF — listé par son chemin avec *Used by …* les documents qui l'utilisent. Un fichier peut être promu seul, par exemple une feuille partagée par plusieurs documents. | — |

Les paramètres globaux, l'authentification unique et les noms de colonnes remplacés de la base NomaUBL ne sont jamais promus : ils décrivent l'instance elle-même.

---

## Préparer et promouvoir \{#export\}

1. **Cocher les éléments** dans la liste, regroupés par nature avec leur nombre (*1 sur 9*). La case d'une nature coche tous ses éléments ; *Trouver un élément, ou un document qui l'utilise…* restreint la liste.
2. **Lire ce que chaque élément emporte**, affiché sous lui : les fichiers qu'il utilise et les éléments qu'il cite, cochés avec lui et marqués *emporté* — par exemple le modèle PDF désigné par un document choisi.
3. Le panneau **Sélection** compte les éléments, ce qu'ils emportent et les fichiers (*1 élément(s) · 1 emporté(s) · 3 fichier(s)*) ; **Vider** permet de repartir de zéro.
4. **Télécharger en paquet** enregistre la sélection en ZIP, pour une instance que celle-ci ne peut pas joindre ; pour l'envoyer directement à une autre instance, voir [Promouvoir vers une autre instance](#promote).

### Contenu du paquet

| Entrée | Contenu |
|---|---|
| `manifest.json` | Les éléments avec leur type et leur somme de contrôle, l'instance et la version d'origine, l'auteur et la date. |
| `items/` | Un fragment JSON par élément. |
| `files/` | Les fichiers référencés, avec leur chemin **relatif à la racine de l'environnement** : les variables `%APP_HOME%` et `%ENV%` des propriétés restent valables sur la cible. |

### Ce qui ne voyage jamais \{#instance-keys\}

Mots de passe, secrets, jetons, clés d'API, licence, URL, hôtes, utilisateurs, schéma de base, nom et couleur de l'environnement, ainsi que les jalons des tâches (dernière tâche BIP, dernier parcours, dernière récupération) ne sont **jamais exportés**. À l'import, la cible conserve ses propres valeurs pour ces clés.

---

## Importer un paquet \{#import\}

Le mode **Importer un paquet** lit un paquet exporté par une autre instance, présente son plan, puis l'applique :

1. **Choisir un paquet…** (un `.zip`). La page lit le manifeste — environnement d'origine, version, auteur, date (*Origine …*) — et calcule ce qu'il changerait ici, sans rien écrire (*Ce qu'il changerait ici — rien d'écrit encore*).
2. **Lire le plan.** Chaque élément et chaque fichier indique ce qu'il est **Là-bas** : *nouveau*, *modifié*, *identique*, *ignoré* ou *là-bas seulement*. **Différences** donne le nombre de clés modifiées ; une ligne ouvre la comparaison clé par clé — clé, changement (*défini*, *ajouté*, *modifié*, *retiré*), la valeur d'ici et celle du paquet.
3. **Choisir le sort de ce que l'instance possède déjà** — **Remplacer par les miens** (la version du paquet est écrite) ou **Garder les leurs, ajouter les nouveaux** —, et un **Commentaire**, repris dans les instantanés et l'historique.
4. **Appliquer i élément(s) et f fichier(s)** puis confirmer. La colonne *Appliqué* signale ce qui a été écrit (*Importé : … écrits*) ; **Choisir un autre paquet** permet de recommencer.

Ce qu'écrit *Appliquer* :

- chaque élément est **inséré ou mis à jour par son nom** dans son propre fichier de configuration ;
- chaque fichier est écrit **après un instantané de version**, consultable et restaurable dans les [versions des fichiers](./file-versions.md) ;
- les clés d'instance déjà présentes sur la cible **conservent leur valeur** ;
- l'import forme **une seule entrée de l'historique**, avec son auteur et son commentaire.

---

## Promouvoir vers une autre instance \{#promote\}

Quand les deux instances peuvent communiquer, la sélection de **Préparer et promouvoir** est envoyée directement à une instance cible, sans manipuler de fichier ZIP. Le paquet est constitué comme pour un téléchargement, vérifié par la cible, puis importé chez elle.

1. **Cocher les éléments** (avec ce qu'ils emportent).
2. Dans le panneau **Sélection**, choisir l'**Instance cible** (parmi *Paramètres › Cibles de promotion*), **Ce que la cible a déjà** — **Remplacer par les miens** ou **Garder les leurs, ajouter les nouveaux** — et un **Commentaire** (gardé dans les versions et l'historique de la cible).
3. **Vérifier sur …** demande son plan à la cible — *nouveau*, *modifié*, *identique*, *ignoré*, *là-bas seulement*, les différences d'un élément modifié clé par clé —, sans rien écrire (*Vérifié sur … — rien d'écrit encore*).
4. **Promouvoir i élément(s) et f fichier(s) vers …** écrit ensuite, après confirmation. La cible prend un instantané de version avant chaque écriture, et ses clés d'instance conservent leur valeur. La page affiche alors *Promu vers … : i élément(s) et f fichier(s) écrits*.

**Télécharger en paquet** reste disponible pour les instances qui ne peuvent pas communiquer.

### Instances cibles \{#targets\}

Les cibles se définissent une fois dans **Paramétrage → Administration → Paramètres**, liste *Cibles de promotion* ; tant qu'aucune n'existe, la page le signale (*Aucune cible : ajoutez-en une dans Paramètres › Cibles de promotion*). Chaque cible comporte :

| Champ | Description |
|---|---|
| **Instance** | Le nom de la cible, proposé dans la liste *Instance cible* de la page Promotion. |
| **Adresse** | Racine de l'instance cible, avec son préfixe de chemin s'il y en a un (par exemple `https://test.example/nomaubl`). |
| **Compte** / **Mot de passe (vide le garde)** | Compte sur la cible, qui doit y disposer de la fonctionnalité *Accès aux paramètres* ; vide quand la cible fonctionne sans authentification. *Mot de passe enregistré* indique si un mot de passe est gardé. Le mot de passe est enregistré encodé et décodé sur le serveur uniquement pour l'appel. |
| **Vérifier son certificat** | Cochée par défaut. Quand une promotion échoue avec *The target's certificate is not trusted*, la cible a un certificat auto-signé ou interne : décocher l'option. |

Le compte n'est jamais transmis au navigateur et ne voyage jamais dans un paquet.

---

## Historique \{#history\}

Le mode **Historique** liste chaque paquet exporté, import appliqué et promotion faite sur l'instance, du plus récent au plus ancien :

| Colonne | Description |
|---|---|
| **Quand** | Date et heure. |
| **Quoi** | *Exporté*, *Importé* ou *Promu*. |
| **Avec** | La cible d'une promotion, la source d'un import. |
| **Par** | Qui l'a lancé. |
| **Éléments** / **Fichiers** | Nombres. |
| **Commentaire** | Le commentaire saisi. |

Une ligne ouvre l'entrée avec son plan complet et ses différences ; **Historique** revient à la liste. Une instance source garde ses promotions, une cible ses imports. Chaque entrée est un fichier JSON du dossier `promotions` de l'environnement.

---

## Accès

- Le rôle prédéfini *Administrateur de la facturation électronique* donne la page ; *Lecteur – toutes applications* l'ouvre sans rien modifier.
- NomaUBL applique aussi ses propres droits : **Promotion** dans le groupe Gestion des [rôles](../configuration/security/roles.md) de NomaUBL, et le droit Réglages.

Le mode *Paquet* des [versions des fichiers](./file-versions.md#mode-package) reste disponible pour les fichiers bruts rattachés à aucun élément.

---

## Conseils & bonnes pratiques

- **Promouvoir de l'environnement inférieur vers le supérieur.** Modifier en développement, vérifier en recette, puis promouvoir la même sélection en production : l'historique garde la trace de ce qui a été transféré.
- **Vérifier sur la cible avant de promouvoir.** Le plan montre, clé par clé, ce que changerait une promotion avant toute écriture.
- **Lire les différences avant d'appliquer.** Un élément *modifié* sur une clé inattendue signale souvent une modification faite directement sur la cible.
- **Choisir « Garder les leurs, ajouter les nouveaux » pour ajouter sans écraser**, par exemple pour apporter un nouveau document à une instance dont les documents existants ont été ajustés sur place.
- **Rédiger un commentaire explicite.** C'est le libellé des instantanés à restaurer si l'import doit être annulé.
