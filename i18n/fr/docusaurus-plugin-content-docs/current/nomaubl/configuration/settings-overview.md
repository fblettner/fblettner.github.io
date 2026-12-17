---
title: Vue d'ensemble des paramètres
description: "Organisation de la page Paramètres de NomaUBL : un accueil par domaine (Plateforme, Sécurité, Facturation électronique, E-reporting, Tâches et entrées, Vues et affichage, connecteurs API, SQL et FTP, Données de référence, Données propres) avec une recherche sur tous les champs, chaque paramètre en formulaire par étapes, les paramètres propres à une société, les listes d'entrées, les tests des connecteurs, la licence, les secrets et les contrôles à l'enregistrement."
keywords: [NomaUBL, paramètres, configuration, recherche, étapes, paramètres par société, plateforme, sécurité, facturation électronique, e-reporting, tâches, connecteurs, données de référence, licence, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Vue d'ensemble des paramètres

La page **Paramètres** porte la configuration de l'instance : plateforme, sécurité, facturation électronique, e-reporting, tâches, connecteurs et données de référence. Accès : **Paramétrage → Administration → Paramètres**. Chaque page de cette section décrit le rôle d'un paramètre ; cette page décrit la façon dont la page Paramètres les présente et les modifie.

Les paramètres s'appliquent quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP spécifique. Les modèles de document ont leur propre page, [Documents](../management/documents.md) ; les comptes et les rôles de NomaUBL se trouvent sous **Paramétrage → Utilisateurs et sécurité → Sécurité** ([Utilisateurs](./security/users.md), [Rôles](./security/roles.md)) ; les tâches elles-mêmes — interrogations, lots, synthèses, relances automatiques, contrôles du cycle de vie — se lancent et se planifient depuis les [Tâches planifiées](../sync/scheduled-jobs/overview.md).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 394" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlset-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlset-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlset-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlset-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="344" rx="14" fill="url(#nlset-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les paramètres de NomaUBL, groupés comme dans NomaUBL.</text>
  <rect x="240" y="82" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="96.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Chercher un paramètre ou un champ…</text>
  <rect x="888" y="82" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="924.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <text x="240" y="122" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLATEFORME</text>
  <text x="315.0" y="122" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers et environnement</text>
  <text x="250.0" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dossiers, nom de l'environnement</text>
  <rect x="482.66666666666663" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Licence</text>
  <text x="492.66666666666663" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Clé de licence de cette instance</text>
  <rect x="725.3333333333333" y="130" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="148" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Base NomaUBL</text>
  <text x="735.3333333333333" y="164" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">connexion, tables, initialisation</text>
  <text x="240" y="196" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">SÉCURITÉ</text>
  <text x="302.4" y="196" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="240.0" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Authentification</text>
  <text x="250.0" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">connexion locale ou unique (SSO)</text>
  <rect x="482.66666666666663" y="204" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Connexion unique (OIDC)</text>
  <text x="492.66666666666663" y="238" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">fournisseur d'identité</text>
  <text x="240" y="270" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TÂCHES ET ENTRÉES</text>
  <text x="359.1" y="270" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">3</text>
  <rect x="240.0" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250.0" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Marques BI Publisher</text>
  <text x="250.0" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dernier travail par hôte</text>
  <rect x="482.66666666666663" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="492.66666666666663" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">File d'impression JD Edwards (BIP)</text>
  <text x="492.66666666666663" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">rapports, types de sortie</text>
  <rect x="725.3333333333333" y="278" width="234.66666666666666" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="735.3333333333333" y="296" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers surveillés</text>
  <text x="735.3333333333333" y="312" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">dossiers parcourus, un passage</text>
  <text x="240" y="344" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">… Facturation électronique · E-reporting · Vues et affichage · Connecteurs · Données</text>
  <rect x="20" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Recherche</text>
  <text x="30" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un paramètre ou un de ses champs</text>
  <line x1="200" y1="99.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Domaines en tuiles</text>
  <text x="30" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'ordre de NomaUBL</text>
  <line x1="200" y1="149.0" x2="240" y2="118" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="20" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un paramètre choisi</text>
  <text x="30" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">occupe toute la page</text>
  <line x1="200" y1="229.0" x2="250" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <text x="1010" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connecteur, liste, formulaire…</text>
  <line x1="1000" y1="99.0" x2="960" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="212" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="227" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Comptes et rôles</text>
  <text x="1010" y="240" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans Utilisateurs et sécurité</text>
  <line x1="1000" y1="229.0" x2="695.3333333333333" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
  <rect x="1000" y="292" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="307" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dossiers surveillés</text>
  <text x="1010" y="320" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">cartes et quatre étapes</text>
  <line x1="1000" y1="309.0" x2="920" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlset-arrow)"/>
</svg>

---

## L'accueil \{#settings-home\}

La page s'ouvre sur un **accueil** : les domaines en tuiles, dans l'ordre ci-dessous, chacun présentant ses paramètres par nom avec une ligne qui résume leur contenu (un domaine long est replié au-delà de six, *+ n de plus*). Un paramètre choisi occupe toute la page.

| Domaine | Paramètres |
|---|---|
| **Plateforme** | Les [paramètres globaux](./system/global.md) *Dossiers et environnement*, *Traitement*, *Journal du serveur*, *Rendu PDF*, *E-mail*, *Assistant IA* et *Licence*, puis **Cibles de promotion** (les instances vers lesquelles la page [Promotion](../management/promotion.md#targets) promeut) et les bases : [Base NomaUBL](./database-connectors/nomaubl.md), [Base JD Edwards](./database-connectors/jdedwards.md) et les autres connecteurs de base de données. |
| **Sécurité** | *Authentification* (global) et [Connexion unique (OIDC)](./system/oidc.md). |
| **Facturation électronique** | [Facturation électronique](./system/einvoicing.md), [Types de document](./system/document-types.md), [Catalogue des statuts](./system/statuses.md), [Recherche annuaire](./system/edirectory.md). |
| **E-reporting** | [E-reporting](./system/ereporting.md) et le *Catalogue des statuts d'e-reporting*. |
| **Tâches et entrées** | *Réglages des tâches* (global), *Marques BI Publisher*, [File d'impression JD Edwards (BIP)](./system/fetch-invoices.md), [Dossiers surveillés](../management/watched-folders.md), [Contrôles d'intégrité](./system/integrity-reports.md). |
| **Vues et affichage** | [Navigation et listes](./default-periods.md#navigation-and-lists) (global), [Vues de liste](./list-views.md) et chaque [formulaire de saisie](./entry-forms.md) (*Formulaire : nom*, avec le badge `form`). |
| **Connecteurs API** | Une entrée par [connecteur API](./api-connectors.md), avec le badge `api`. |
| **Connecteurs SQL** | Une entrée par [connecteur SQL](./sql-connectors.md), avec le badge `sql`. |
| **Connecteurs FTP** | *Transfert de fichiers JD Edwards* et les autres [connecteurs FTP](./ftp-connectors.md). |
| **Données de référence** | Les [listes de référence](./reference-lists.md) livrées avec NomaUBL, avec le badge `list`. |
| **Données propres** | Les [listes personnalisées](./custom-lists.md). |

**Recherche.** Le champ placé au-dessus des tuiles — *Chercher un paramètre ou un champ…* — trouve un paramètre par son nom ou sa ligne de résumé, et aussi par **n'importe lequel de ses champs** : son libellé ou sa clé. Une recherche sur `smtp`, `retention` ou `cutoff` mène ainsi au bon paramètre sans savoir où il est rangé.

**+ Nouveau** crée un connecteur API, un connecteur SQL, une liste propre ou un formulaire de saisie — ainsi que la connexion unique ou les contrôles d'intégrité tant que l'instance n'en a pas.

---

## Le formulaire d'un paramètre \{#setting-forms\}

<svg viewBox="0 0 1200 488" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlsf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlsf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlsf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlsf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="444" rx="14" fill="url(#nlsf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="868" y="32" width="92" height="22" rx="5" fill="url(#nlsf-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="914.0" y="46.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="794" y="32" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="827.0" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="240" y="66" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="81" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Facturation électronique</text>
  <text x="488.12" y="81" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="500.12" y="81" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Facturation électronique</text>
  <rect x="899" y="66" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="66" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="80.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="112" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Paramètres de</text>
  <rect x="322.8" y="99" width="214" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="332.8" y="113.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Toutes les sociétés (par défaut) ▾</text>
  <rect x="544.8" y="99" width="212" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="650.8" y="113.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Paramètres propres à une société</text>
  <rect x="240" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="255" cy="146" r="6" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="266" y="149.5" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">UBL VALIDATION</text>
  <text x="250" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">%APP_HOME%/%ENV%/ubl</text>
  <text x="250" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">6 champs</text>
  <line x1="376" y1="157" x2="384" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="384" y="132" width="136" height="50" rx="8" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.4"/>
  <circle cx="399" cy="146" r="6" fill="none" stroke="#c084fc" strokeWidth="1.3"/>
  <text x="410" y="149.5" fill="#c084fc" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PA CONNECTION</text>
  <text x="394" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">pa-default</text>
  <text x="394" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">11 champs</text>
  <line x1="520" y1="157" x2="528" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="528" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="543" cy="146" r="6" fill="none" stroke="#4ade80" strokeWidth="1.3"/>
  <text x="554" y="149.5" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FTP/SFTP</text>
  <text x="538" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">API – Send via REST API</text>
  <text x="538" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">9 champs</text>
  <line x1="664" y1="157" x2="672" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="672" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="687" cy="146" r="6" fill="none" stroke="#fb923c" strokeWidth="1.3"/>
  <text x="698" y="149.5" fill="#fb923c" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">STATUS</text>
  <text x="682" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">Per invoice (GET by id)</text>
  <text x="682" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">15 champs</text>
  <line x1="808" y1="157" x2="816" y2="157" stroke="#475569" strokeWidth="1"/>
  <rect x="816" y="132" width="136" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <circle cx="831" cy="146" r="6" fill="none" stroke="#4a9eff" strokeWidth="1.3"/>
  <text x="842" y="149.5" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">EMAIL</text>
  <text x="826" y="164" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">sans subject (fr)</text>
  <text x="826" y="176" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">4 champs</text>
  <rect x="240" y="198" width="720" height="242" rx="10" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="254" y="220" fill="#4a9eff" fontSize="9" fontWeight="700" letterSpacing="0.07em" fontFamily="system-ui, sans-serif">API CONNECTOR</text>
  <rect x="250" y="232" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="249" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Connector</text>
  <text x="262" y="262" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">connector</text>
  <rect x="620" y="243" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="257.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">pa-default ▾</text>
  <rect x="250" y="276" width="700" height="54" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="293" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Status (CDAR)</text>
  <text x="262" y="306" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Deposit of a status sent by NomaUBL (212 Encaissée) as a CDAR flow.</text>
  <text x="262" y="319" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">endpoint.cdar-import</text>
  <rect x="250" y="276" width="3" height="54" fill="#fb923c"/>
  <rect x="620" y="287" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="301.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">cdar-import</text>
  <text x="620" y="326" fill="#fb923c" fontSize="8" fontFamily="system-ui, sans-serif">par défaut : cdar-import</text>
  <rect x="250" y="330" width="700" height="54" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="347" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Status (CDAR) check</text>
  <text x="262" y="360" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Acknowledgement of a status flow sent: accepted or refused.</text>
  <text x="262" y="373" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">endpoint.cdar-status</text>
  <rect x="620" y="341" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="355.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">cdar-status</text>
  <rect x="250" y="384" width="700" height="44" rx="0" fill="none" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="401" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Timeout (ms)</text>
  <text x="262" y="414" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">defaultTimeout</text>
  <rect x="620" y="395" width="300" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="630" y="409.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">30000</text>
  <text x="254" y="448" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Aussi enregistré, absent de l'éditeur de NomaUBL : …</text>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Emplacement</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">retour à l'accueil, copier, retirer</text>
  <line x1="200" y1="83.0" x2="240" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres de</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par défaut, ou une société</text>
  <line x1="200" y1="117.0" x2="322.8" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étapes</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une par onglet, son contenu</text>
  <line x1="200" y1="157.0" x2="240" y2="157" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un champ par ligne</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">libellé, aide, clé</text>
  <line x1="200" y1="307.0" x2="262" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="32" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="47" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer / Annuler</text>
  <text x="1010" y="60" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">seul ce qui change est écrit</text>
  <line x1="1000" y1="49.0" x2="950" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="132" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="147" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres d'une société</text>
  <text x="1010" y="160" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">remplacent le défaut en entier</text>
  <line x1="1000" y1="149.0" x2="756.8" y2="110" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Modifié, non enregistré</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">signalé, son défaut dessous</text>
  <line x1="1000" y1="307.0" x2="950" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
  <rect x="1000" y="420" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="435" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Clés sans champ</text>
  <text x="1010" y="448" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">citées sous le formulaire</text>
  <line x1="1000" y1="437.0" x2="520" y2="444" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlsf-arrow)"/>
</svg>

Un paramètre choisi occupe la page. La barre placée au-dessus indique où il se trouve (*domaine › paramètre*), avec **← Paramètres** pour revenir à l'accueil, **Copier** et **Retirer**. **Enregistrer** et **Annuler** se trouvent dans l'en-tête de la page.

- **Copier** duplique sous un nouveau nom ce que l'installation a créé elle-même — un connecteur, une liste propre, un formulaire de saisie ; **Retirer** le supprime après confirmation. Les paramètres propres à NomaUBL ne se copient ni ne se retirent.
- **Enregistrer** n'écrit que ce qui a changé et indique le nombre de valeurs enregistrées ; **Annuler** abandonne les modifications. Quitter un paramètre modifié sans l'enregistrer demande une confirmation.
- Un paramètre sans formulaire est présenté en lecture seule, groupé comme NomaUBL le conserve, secrets masqués.

### Étapes et champs \{#section-cards\}

Un paramètre à plusieurs onglets les présente en **étapes** alignées en haut — [Facturation électronique](./system/einvoicing.md), [E-reporting](./system/ereporting.md), [Recherche annuaire](./system/edirectory.md), les connecteurs, la [Base NomaUBL](./database-connectors/nomaubl.md) et la [Base JD Edwards](./database-connectors/jdedwards.md). Chaque étape indique son nom, son état — la première valeur renseignée parmi ses champs, ou *sans …* si rien n'est renseigné — et son nombre de champs ; un clic affiche ses champs en dessous. Les valeurs restent les mêmes quelle que soit l'étape ouverte, et **Enregistrer** enregistre le paramètre entier. Un paramètre à onglet unique affiche directement ses champs.

Chaque groupe de champs forme une section ; chaque champ occupe sa propre ligne — libellé, ligne d'aide et clé à gauche, contrôle à droite :

- un choix est une liste : options fixes, ou rôles, connecteurs et modèles PDF lus sur l'instance ;
- un champ n'apparaît que dans la situation où il sert ; un groupe indique combien de champs d'un autre mode il masque (*n champ(s) d'un autre mode, masqué(s) : ils s'appliquent une fois ce mode choisi*) ;
- les variables acceptées par un champ s'insèrent à la position du curseur avec **Insérer…** ; le SQL d'une requête et le corps JSON d'un appel se modifient dans un éditeur de code ;
- un champ modifié depuis le dernier enregistrement est signalé, sa valeur par défaut rappelée en dessous (*par défaut : …*) ;
- les clés qu'un paramètre conserve sans champ sont citées sur une ligne sous le formulaire (*Aussi enregistré, absent de l'éditeur de NomaUBL : …*).

Les libellés des champs, leurs lignes d'aide et les noms des étapes sont ceux de la référence des paramètres de NomaUBL, en anglais quelle que soit la langue de l'interface ; les pages de cette section les citent donc tels qu'ils s'affichent.

### Étapes qui agissent \{#extra-stages\}

| Paramètre | Étape | Rôle |
|---|---|---|
| **Base NomaUBL** | **Columns** | Les noms des colonnes par table, retrouvés par quelques lettres ; un nom n'est saisi que là où la base nomme la colonne autrement — voir [Base NomaUBL](./database-connectors/nomaubl.md). |
| | **List Views** | Les [vues de liste](./list-views.md). |
| | **Initialize** | **Initialiser la base** crée les tables manquantes, le premier administrateur et les rôles, après confirmation, journal affiché. |
| | **Tables** | **Vérifier le schéma** compare la base aux tables livrées par NomaUBL, sans rien modifier. |
| Un **connecteur API** | **Test** | Essayer la connexion, puis exécuter un point d'accès avec des valeurs pour ses paramètres : statut, adresse appelée, valeurs lues, réponse — voir [Connecteurs API](./api-connectors.md#test). |
| Un **connecteur SQL** | **Test** | Exécuter une requête et voir ses lignes — voir [Connecteurs SQL](./sql-connectors.md). |

Un test exécute le connecteur **tel qu'enregistré** : enregistrer ou annuler les modifications au préalable.

---

## Paramètres propres à une société \{#company-settings\}

*Facturation électronique* et *E-reporting* s'ouvrent sur la portée par défaut — **Paramètres de** *Toutes les sociétés (par défaut)* — et proposent chaque société dotée de paramètres propres.

- **+ Paramètres propres à une société** demande le **Code société** et crée ces paramètres en copiant ceux par défaut, sans le compte : les identifiants de la plateforme pour *Facturation électronique* et la liste des sociétés pour *E-reporting* partent vides. Les autres secrets sont repris des paramètres par défaut.
- Pour cette société, ses paramètres **remplacent entièrement ceux par défaut** : rien n'est repris clé par clé, et une modification ultérieure des paramètres par défaut ne l'atteint pas.
- **Retirer les paramètres de cette société** la ramène sur les paramètres par défaut.

---

## Listes d'entrées \{#lists-of-entries\}

Les points d'accès d'un connecteur API, les requêtes d'un connecteur SQL et les [contrôles d'intégrité](./system/integrity-reports.md) se modifient sous forme de **listes** : une ligne par entrée (son nom, sa description), dépliée sur ses champs groupés comme dans le paramètre, chacun affiché seulement là où il s'applique (la cible d'un contrôle seulement quand il compare deux côtés, sa tolérance seulement pour un écart). Paramètres et correspondances de réponse sont de petits tableaux ; un contrôle d'intégrité peut partir d'une des comparaisons connues de NomaUBL (**Ajouter depuis un point de départ…**). La liste est écrite par le bouton **Enregistrer** du formulaire.

D'autres paramètres sont des grilles, où chaque entrée s'ajoute, se modifie ou se supprime une à une dans sa fiche :

| Paramètre | Contenu de la grille |
|---|---|
| **Types de document** | Les sept codes de NomaUBL — voir [Types de document](./system/document-types.md). |
| **Catalogue des statuts**, **Catalogue des statuts d'e-reporting** | Une ligne par statut — voir [Statuts](./system/statuses.md). |
| **Marques BI Publisher**, **File d'impression JD Edwards (BIP)** | Le dernier travail par hôte JD Edwards ; les rapports pris et leurs types de sortie — voir [Récupération des factures](./system/fetch-invoices.md). |
| **Dossiers surveillés** | Les dossiers parcourus — voir [Dossiers surveillés](../management/watched-folders.md). |
| **Cibles de promotion** | Les instances vers lesquelles promouvoir — voir [Promotion](../management/promotion.md#targets). |
| Une **liste de référence**, une **liste propre** | Ses codes — voir [Listes de référence](./reference-lists.md) et [Listes personnalisées](./custom-lists.md). |

Une modification faite dans une grille part de l'entrée telle qu'elle est enregistrée : les champs non modifiés gardent leur valeur.

---

## Licence \{#licence\}

**Plateforme → Licence** porte la **License Key**. Une ligne placée en dessous indique ce qu'ouvre la clé enregistrée : client, offre, échéance et jours restants, comptes autorisés. Sans clé valide, les menus Navigation, Synchronisation et UBL sont désactivés. La clé peut être récupérée depuis NomaLMS — voir [Licences](../../liberty/nomahub/licences.md).

---

## Mots de passe et clés \{#secrets\}

Les mots de passe, jetons, clés d'API, secrets client et la clé de licence ne quittent jamais le serveur : une valeur enregistrée s'affiche dans un champ mot de passe qui indique *renseigné — laisser vide pour le garder*.

- **Pour la modifier**, saisir la nouvelle valeur, puis enregistrer.
- **Pour la conserver**, laisser le champ vide.
- **Pour l'effacer**, cliquer sur **Le vider** (*vidé au prochain enregistrement*), puis enregistrer ; **Le garder** revient en arrière.
- **Copier** reprend les identifiants du paramètre d'origine ; les paramètres propres à une société partent sans le compte (voir [plus haut](#company-settings)).

---

## Contrôles à l'enregistrement \{#save-checks\}

Le serveur contrôle chaque enregistrement, quel que soit l'écran d'où il provient. Un enregistrement refusé ne modifie rien et liste ses problèmes dans un bandeau au-dessus du formulaire.

**Qui peut enregistrer.** Modifier des paramètres demande la fonction *Accès aux paramètres* du rôle NomaUBL, ou la page qui modifie ce type de paramètres : les documents depuis *Documents* ou *Traiter Document*, les modèles PDF depuis *Modèles PDF*, etc. (liste complète dans [Rôles](./security/roles.md#server-checks)). Sans l'un ni l'autre, l'enregistrement est refusé : *Your role cannot change '…' (Settings access needed).*

**Ce qui est refusé.** Une valeur modifiée par l'enregistrement est refusée, avec son motif, quand elle ferait échouer un traitement ou serait ignorée sans avertissement par la suite :

| Contrôle | Paramètres concernés |
|---|---|
| Expression régulière invalide | Les règles de lecture PDF d'un document (correspondance de page, clé de facture, début / fin / lignes ignorées d'un tableau, tableau de TVA, champs d'extraction de la forme `Nom\|expression`) et le modèle de numéro de facture. |
| JSON illisible | Règles de traitement et de valeur d'un document, modèles PDF, formulaires de saisie, vues de liste, paramètres d'un lot. |
| Heure hors format `HH:mm`, nombre non numérique | Heure quotidienne d'un lot et *Quiet window* des interrogations ; intervalle d'un lot (minutes) ; chevauchement d'un dossier surveillé (heures). |
| Motif de fichier invalide | Le motif de fichiers d'un dossier surveillé. |
| Nom absent ou en double | Un point d'accès d'un connecteur API, une liaison d'action, une action personnalisée. |
| Modèle inconnu | Un modèle PDF par défaut qui n'existe pas. |
| Nom invalide | Le nom d'un nouveau paramètre : lettres, chiffres, point, tiret et tiret bas, 80 caractères au plus, en commençant par une lettre ou un chiffre. |

Seules les valeurs modifiées par l'enregistrement sont contrôlées : une valeur enregistrée auparavant ne bloque jamais l'enregistrement d'un autre paramètre.

Chaque enregistrement est conservé dans les [versions de fichiers](../management/file-versions.md), et les connecteurs, listes et paramètres — hors paramètres globaux et connexion unique — se transportent vers un autre environnement par la [promotion](../management/promotion.md).

---

## Accès

La page Paramètres est donnée par le rôle *Administrateur de la facturation électronique* — voir [Rôles](./security/roles.md#predefined-roles). Un rôle qui reçoit la page en lecture seule ouvre les paramètres, essaie la connexion d'un connecteur et vérifie le schéma de la base, sans rien enregistrer.

---

## Conseils & bonnes pratiques

- **Chercher plutôt que parcourir.** La recherche de l'accueil trouve un champ à l'intérieur d'un paramètre (`smtp`, `cutoff`), pas seulement le nom d'un paramètre.
- **Tester un connecteur enregistré.** Enregistrer, puis lancer son étape *Test* : elle appelle le connecteur exactement comme le fera NomaUBL.
- **Vérifier le schéma après une mise à jour.** *Vérifier le schéma* compare la base aux tables livrées par NomaUBL, sans rien modifier.
- **Réserver les paramètres de société aux vraies différences.** Ils remplacent entièrement les paramètres par défaut : une modification ultérieure de ceux-ci ne les atteint pas.
- **Nommer clairement les connecteurs et listes personnalisés.** Leur nom sert de libellé à leur tuile sur l'accueil.
