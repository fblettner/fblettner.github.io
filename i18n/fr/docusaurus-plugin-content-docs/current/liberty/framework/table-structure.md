---
title: La structure d'une table
description: "Liberty Next → Données → Connecteurs → une table → Structure : les colonnes et les index d'une table qui appartient à l'application, déclarés dans la configuration — comparés à la base, créés ou complétés sans perte de données, lus depuis une table existante, chargés depuis un tableur ou un fichier CSV — et les tables qu'une application installée crée elle-même, affichées en lecture seule."
keywords: [Liberty Next, structure de table, table déclarée, colonnes, index, clé primaire, ALTER TABLE, CREATE TABLE, liberty-admin migrate, données initiales, charger un fichier, xlsx, csv, PostgreSQL, Oracle, SQL Server]
---

# La structure d'une table

Une table d'un connecteur SQL peut porter sa **structure** — ses colonnes et ses index — quand elle appartient à l'application : une table de paramètres, de référentiel ou de résultats qu'aucun autre système ne crée. Le framework crée alors la table dans la base et la tient à jour : colonne ou index manquant ajouté, texte ou nombre élargi, à la demande depuis l'étape **Structure** de la table et à chaque `liberty-admin migrate`. Rien n'est jamais supprimé, rétréci ou retypé de lui-même. Une table sans structure — une table JD Edwards, la table d'un autre système — n'est jamais modifiée.

Accès : **Liberty Next → Données → Connecteurs** → un connecteur SQL → **Tables** → une table → l'étape **Structure**, entre **Général** et **Lecture**.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 726" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="tst-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="tst-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="tst-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="tst-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="686" rx="14" fill="url(#tst-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="44" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="ui-monospace, monospace">customers</text>
  <text x="320" y="44" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">· connecteur crm</text>
  <rect x="240" y="58" width="80" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Général</text>
  <rect x="326" y="58" width="270" height="40" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="336" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Structure</text>
  <text x="336" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">5 colonne(s) · créée et élargie par le framework</text>
  <rect x="602" y="58" width="110" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="612" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lecture</text>
  <text x="612" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">réglée</text>
  <rect x="718" y="58" width="120" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="728" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mise à jour</text>
  <text x="728" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">réglée</text>
  <rect x="844" y="58" width="110" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="854" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Insertion</text>
  <text x="854" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">réglée</text>
  <rect x="960" y="58" width="110" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="970" y="74" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Suppression</text>
  <text x="970" y="89" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">réglée</text>
  <line x1="220" y1="108" x2="1100" y2="108" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="126" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">La table que possède l'application : le framework la crée, ajoute une colonne ou un index manquant, élargit un texte ou un nombre — à la demande ici</text>
  <text x="240" y="139" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">et à chaque mise à jour (liberty-admin migrate). Rien n'est supprimé, rétréci ou retypé de lui-même.</text>
  <text x="240" y="163" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Base</text>
  <rect x="273.28" y="150" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="283.28" y="164.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">crm_test  ▾</text>
  <text x="435.28" y="164" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Vérifiée, appliquée, lue et chargée sur celle-ci. Une mise à jour (liberty-admin migrate) applique la structure à toutes les bases du connecteur.</text>
  <rect x="240" y="178" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="192.5" fill="#475569" fontSize="10" fontFamily="ui-monospace, monospace">customers</text>
  <rect x="468" y="178" width="200" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="478" y="192.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Schéma (vide : celui de la connexion)</text>
  <text x="240" y="222" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Colonnes</text>
  <text x="246" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="366" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE</text>
  <text x="506" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAILLE / CHIFFRES</text>
  <text x="590" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉCIMALES</text>
  <text x="660" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLÉ</text>
  <text x="708" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OBLIGATOIRE</text>
  <text x="778" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VALEUR PAR DÉFAUT</text>
  <text x="878" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉLÉMENT DU DICTIONNAIRE</text>
  <text x="1006" y="242" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="243" y="250" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">customer_id</text>
  <rect x="363" y="250" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Grand nombre entier  ▾</text>
  <rect x="668" y="255" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M670.5,260.5 L672.8,262.8 L676.8,258" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="685" y="264" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="255" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M718.5,260.5 L720.8,262.8 L724.8,258" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="733" y="264" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="250" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="875" y="250" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">CUSTOMER_ID</text>
  <text x="1006" y="264" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="274" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">name</text>
  <rect x="363" y="274" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Texte  ▾</text>
  <rect x="503" y="274" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="513" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">120</text>
  <rect x="587" y="274" width="62" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="668" y="279" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="288" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="279" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M718.5,284.5 L720.8,286.8 L724.8,282" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="733" y="288" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="274" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="875" y="274" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="287.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">NAME</text>
  <text x="1006" y="288" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="298" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">country</text>
  <rect x="363" y="298" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Texte  ▾</text>
  <rect x="503" y="298" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="513" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="587" y="298" width="62" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="668" y="303" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="312" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="303" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="733" y="312" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="298" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">FR</text>
  <rect x="875" y="298" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="311.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COUNTRY</text>
  <text x="1006" y="312" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="322" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">credit_limit</text>
  <rect x="363" y="322" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Nombre décimal  ▾</text>
  <rect x="503" y="322" width="76" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="513" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">15</text>
  <rect x="587" y="322" width="62" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="597" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2</text>
  <rect x="668" y="327" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="336" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="327" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="733" y="336" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="322" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">0</text>
  <rect x="875" y="322" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="335.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace"></text>
  <text x="1006" y="336" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="243" y="346" width="112" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="253" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">created_at</text>
  <rect x="363" y="346" width="132" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="373" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Date et heure  ▾</text>
  <rect x="668" y="351" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="685" y="360" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="716" y="351" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="733" y="360" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="775" y="346" width="92" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="785" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="875" y="346" width="120" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="885" y="359.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace"></text>
  <text x="1006" y="360" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">↑  ↓  🗑</text>
  <rect x="240" y="372" width="127" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="303.5" y="385.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter une colonne</text>
  <text x="240" y="410" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Index</text>
  <rect x="240" y="418" width="200" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="431.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">customers_ix1</text>
  <rect x="448" y="418" width="340" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="458" y="431.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">country</text>
  <rect x="800" y="423" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="817" y="432" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Unique</text>
  <rect x="240" y="444" width="112" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="296.0" y="457.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un index</text>
  <rect x="240" y="476" width="141" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="310.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Voir les changements</text>
  <rect x="389" y="476" width="147" height="22" rx="5" fill="url(#tst-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="462.5" y="490.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Appliquer à la base</text>
  <rect x="544" y="476" width="159" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="623.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Écrire les instructions</text>
  <rect x="711" y="476" width="141" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="781.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">La lire dans la base</text>
  <rect x="860" y="476" width="141" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="930.5" y="490.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Oublier la structure</text>
  <rect x="240" y="510" width="840" height="62" rx="8" fill="rgba(255,159,10,0.08)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="252" y="527" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">2 instruction(s) amènent customers à ce qui est déclaré.</text>
  <text x="260" y="543" fill="#fb923c" fontSize="9" fontFamily="system-ui, sans-serif">• country: 3 characters in the database, 2 declared — a column is not narrowed</text>
  <text x="252" y="560" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Conservées, non déclarées : legacy_code.</text>
  <rect x="240" y="580" width="840" height="44" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="597" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">ALTER TABLE customers ADD credit_limit NUMERIC(15, 2) DEFAULT 0;</text>
  <text x="252" y="614" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">CREATE INDEX customers_ix1 ON customers (country)</text>
  <text x="240" y="646" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Charger un fichier</text>
  <text x="240" y="661" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Un tableur ou un fichier délimité, sa première ligne nommant les colonnes : toutes les lignes entrent, ou aucune.</text>
  <rect x="240" y="670" width="260" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="684.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">customers.xlsx</text>
  <rect x="512" y="676" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="529" y="685" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Vider la table d'abord</text>
  <rect x="653.88" y="670" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="693.88" y="684.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⤒ Charger</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Étape Structure</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">entre Général et Lecture</text>
  <line x1="200" y1="77.0" x2="326" y2="78" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="176" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="191" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Nom dans la base</text>
  <text x="30" y="204" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : celui de la table</text>
  <line x1="200" y1="193.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="266" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="281" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Colonnes</text>
  <text x="30" y="294" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">type, taille, clé, obligatoire, défaut</text>
  <line x1="200" y1="283.0" x2="243" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="404" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="419" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Index</text>
  <text x="30" y="432" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nom, colonnes, unique</text>
  <line x1="200" y1="421.0" x2="240" y2="428" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="520" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="535" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Refusé, avec la raison</text>
  <text x="30" y="548" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">rétréci, retypé, clé changée</text>
  <line x1="200" y1="537.0" x2="260" y2="540" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="656" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="671" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Charger un fichier</text>
  <text x="30" y="684" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">xlsx / csv, tout ou rien</text>
  <line x1="200" y1="673.0" x2="240" y2="681" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="266" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="281" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Élément du dictionnaire</text>
  <text x="1130" y="294" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">libellé et règles de la colonne</text>
  <line x1="1120" y1="283.0" x2="912" y2="280" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="20" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Voir les changements</text>
  <text x="30" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lecture seule, liste ce qui manque</text>
  <line x1="200" y1="487.0" x2="240" y2="487" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="414" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="429" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Appliquer à la base</text>
  <text x="1130" y="442" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">instructions affichées, puis exécutées</text>
  <line x1="1120" y1="431.0" x2="462.5" y2="476" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="516" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="531" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La lire dans la base</text>
  <text x="1130" y="544" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une table déjà présente</text>
  <line x1="1120" y1="533.0" x2="781.5" y2="498" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="580" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="595" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les instructions</text>
  <text x="1130" y="608" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans le dialecte de la base</text>
  <line x1="1120" y1="597.0" x2="1080" y2="602" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
  <rect x="1120" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Base</text>
  <text x="1130" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">si le connecteur en a plusieurs</text>
  <line x1="1120" y1="137.0" x2="411.28" y2="156" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#tst-arrow)"/>
</svg>

---

## Trois sortes de tables \{#kinds\}

La carte de l'étape indique la sorte de table, et l'étape affiche ce qui lui correspond :

| La carte indique | La table | L'étape affiche |
|---|---|---|
| *pas celle de l'application* | Ne déclare aucune structure : le framework ne la crée ni ne la modifie jamais (une table JD Edwards, la table d'un autre système). | Une courte explication, **Déclarer sa structure** et **La lire dans la base**. |
| *N colonne(s) · créée et élargie par le framework* | Déclare sa structure. | L'éditeur des colonnes et des index, les boutons qui la comparent à la base et l'appliquent, et **Charger un fichier**. |
| *N colonne(s) · appartient à nomasx1* | Appartient à une application installée, qui la crée et la modifie à chacune de ses mises à jour. | Ses colonnes et ses index, en lecture seule — voir [Les tables d'une application](#owned). |

---

## Déclarer une structure \{#declare\}

Deux points de départ :

- **Déclarer sa structure** commence par une colonne, `id`, de type **Grand nombre entier**, qui sert de clé.
- **La lire dans la base** remplit la structure à partir de la table déjà présente dans la base — ses colonnes, leurs types et tailles, la clé, les index. C'est la méthode habituelle pour une table créée à la main ou par un script, dont le framework doit prendre en charge la structure.

Au-dessus des colonnes, deux champs :

| Champ | Effet |
|---|---|
| **Son nom dans la base (vide : le nom de la table)** | Le nom de la table dans la base, quand il diffère de son nom dans le connecteur. |
| **Schéma (vide : celui de la connexion)** | Le schéma de la base qui contient la table. Vide, le schéma de travail du compte du pool. |

La structure est enregistrée avec le connecteur par **Enregistrer**, sur la page des connecteurs. La déclarer, la modifier ou l'oublier ne change rien dans la base : seuls [Appliquer à la base](#apply) et le prochain `liberty-admin migrate` le font.

### Colonnes \{#columns\}

| Colonne | Effet |
|---|---|
| **Nom** | Le nom de la colonne dans la base : lettres, chiffres et `_`, en commençant par une lettre. |
| **Type** | **Texte**, **Nombre entier**, **Grand nombre entier**, **Nombre décimal**, **Date**, **Date et heure**, **Oui / non**, **Texte long** — traduit dans le type propre à chaque base. |
| **Taille / chiffres** | Pour un **Texte** : le nombre maximal de caractères, 255 si le champ est vide (4 000 au plus). Pour un **Nombre décimal** : le nombre total de chiffres (38 au plus) ; vide, autant que la base le permet. |
| **Décimales** | Pour un **Nombre décimal** : les chiffres après la virgule. |
| **Clé** | La colonne fait partie de la clé primaire. Une colonne de clé est toujours obligatoire. Aucune numérotation automatique : la valeur d'une clé vient des données ou d'une séquence, comme l'attendent les écrans. |
| **Obligatoire** | La colonne ne peut pas rester vide. |
| **Valeur par défaut** | La valeur écrite quand une ligne n'en donne pas — un nombre en chiffres, un texte tel quel. |
| **Élément du dictionnaire** | L'entrée du [dictionnaire](./dictionary.md) qui donne son libellé et son format à la colonne dans les écrans. |

Les flèches montent ou descendent une colonne ; la corbeille la retire de la structure — pas de la base. **Ajouter une colonne** ajoute une colonne **Texte** à la fin.

### Index \{#indexes\}

Chaque index a un **Nom** (proposé sous la forme `<table>_ix1`, `<table>_ix2`…), ses **Colonnes, séparées par des virgules**, dans l'ordre, et **Unique** quand deux lignes ne peuvent pas partager les mêmes valeurs. **Ajouter un index** en ajoute un.

### Contrôles \{#checks\}

Un bandeau signale ce qui empêche de comparer ou d'appliquer la structure ; les boutons restent désactivés jusqu'à la correction :

| Message | Cause |
|---|---|
| *Déclarez au moins une colonne.* | La structure ne contient aucune colonne. |
| *Colonne X : lettres, chiffres et _ seulement.* | Un nom de colonne est vide ou contient un autre caractère. |
| *La colonne X est déclarée deux fois.* | Deux colonnes portent le même nom (sans tenir compte de la casse). |
| *Index X : donnez-lui un nom et des colonnes de la table.* | Un index n'a pas de nom, pas de colonne, ou cite une colonne absente de la structure. |

---

## Comparer et appliquer \{#apply\}

| Bouton | Effet |
|---|---|
| **Voir les changements** | Compare la structure, telle qu'elle est sur la page — enregistrée ou non —, avec la table de la base du connecteur, et affiche les instructions qui l'y amèneraient. Lecture seule. |
| **Appliquer à la base** | Affiche les mêmes instructions dans une confirmation ; une fois confirmées, les exécute dans une seule transaction — toutes ou aucune. |

La réponse est un bandeau, suivi des instructions :

- *customers est telle que déclarée : rien à faire.*
- *customers n'existe pas : 3 instruction(s) la créent.* — la table avec sa clé, puis ses index.
- *2 instruction(s) amènent customers à ce qui est déclaré.*
- *customers : 2 instruction(s) appliquée(s).*

Les instructions sont écrites dans le dialecte de la base du connecteur — PostgreSQL, Oracle, SQL Server, Db2, MySQL, MariaDB… La structure est lue, comparée et appliquée de la même façon sur chacune d'elles, Oracle en mode thick compris. Sous SQLite, qui n'impose pas la taille d'une colonne, rien n'est élargi.

### Plusieurs bases \{#database\}

Quand le connecteur dessert plusieurs bases — [un connecteur sur plusieurs bases](./connectors.md#multi-pool) —, un sélecteur **Base** apparaît sous l'explication de l'étape, positionné d'abord sur le pool propre au connecteur : *Vérifiée, appliquée, lue et chargée sur celle-ci.* **Voir les changements**, **Appliquer à la base**, **La lire dans la base** et **Charger un fichier** agissent sur la base choisie. `liberty-admin migrate` applique la structure à toutes les bases du connecteur.

### Ce qui est fait \{#done\}

| Dans la structure | Dans la base |
|---|---|
| Une table absente de la base | Créée, avec sa clé et ses index. |
| Une colonne absente de la table | Ajoutée. Une colonne obligatoire demande aussi une **Valeur par défaut** : une table qui contient déjà des lignes la refuserait. |
| Un **Texte** de plus grande taille | Élargi. |
| Un **Nombre décimal** avec plus de chiffres | Élargi. |
| Une colonne décochée **Obligatoire** | Rendue facultative. |
| Un index absent de la table | Créé. |

### Ce qui est refusé \{#refused\}

Un changement qui pourrait perdre des données, ou échouer sur les lignes existantes, n'est pas effectué. Le bandeau le cite avec sa raison, et le reste est appliqué :

| Changement | Raison affichée |
|---|---|
| Une colonne rétrécie — moins de caractères ou moins de chiffres | *a column is not narrowed* / *a number is not narrowed* |
| Une colonne d'un autre type | *a type is not changed* — sauf une colonne **Nombre entier** de la base déclarée en **Grand nombre entier** ou en **Nombre décimal**, acceptée telle quelle. |
| Une colonne facultative dans la base, déclarée **Obligatoire** | *made required by hand once every row has a value* |
| Une nouvelle colonne **Obligatoire** sans **Valeur par défaut** | *a new column that may not be empty needs a default* |
| Une autre clé primaire | *a key is not changed* |

Une colonne présente dans la base et absente de la structure est conservée, et signalée : *Conservées, non déclarées : legacy_code.* Ces changements se font à la main sur la base ; **La lire dans la base** réaligne ensuite la structure.

---

## Écrire les instructions \{#statements\}

**Écrire les instructions** rédige les quatre requêtes de la table — **Lecture**, **Mise à jour**, **Insertion**, **Suppression** — à partir de ses colonnes, selon les conventions des écrans : paramètres en majuscules (`:NAME`) et ligne retrouvée par la valeur d'origine de sa clé (`:CUSTOMER_ID_ORIGINAL`). Les requêtes d'écriture sont marquées inscriptibles. Une table sans clé ne reçoit que la **Lecture**. Si la table a déjà des requêtes, une confirmation cite celles qui seront remplacées.

---

## Oublier la structure \{#forget\}

**Oublier la structure** retire la déclaration du connecteur, après confirmation. La table reste telle quelle dans la base ; le framework ne la crée ni ne la modifie.

---

## Charger un fichier \{#load\}

**Charger un fichier**, en bas de l'étape, remplit la table à partir d'un tableur (`.xlsx`, `.xlsm`) ou d'un fichier délimité (`.csv`, `.txt`, `.tsv`) — valeurs de référence, paramètres initiaux :

- la première ligne nomme les colonnes ; chaque colonne du fichier va dans la colonne de même nom de la table, ses valeurs converties au type de la colonne ;
- toutes les lignes entrent, ou aucune : la première ligne illisible arrête le chargement et est citée — *customers.csv, line 42: … — nothing was loaded* ;
- **Vider la table d'abord** supprime les lignes de la table avant le chargement, dans la même transaction ;
- la table doit exister dans la base — appliquer d'abord sa structure ; un fichier de plus de 200 000 lignes est refusé.

La réponse indique les lignes chargées et les colonnes remplies : *1 240 ligne(s) chargée(s) (customer_id, name, country).* Pour un fichier qui revient chaque jour ou chaque mois, l'outil adapté est une tâche Nomaflow avec une [étape `file_load`](../nomaflow/steps.md#file-load) : rejets conservés, partitions, dossier surveillé.

---

## Les tables d'une application \{#owned\}

Une application installée — Nomasx-1, Nomajde — crée et modifie ses propres tables à chacune de ses mises à jour. Sur un connecteur qui accède à la base d'une telle application, une table qu'elle possède affiche, dans son étape **Structure**, les colonnes que l'application lui donne — **Nom**, **Type**, **Clé**, **Obligatoire** — et ses index, en lecture seule, sous le bandeau *L'application nomasx1 possède cette table…*. Pour changer une telle table, il faut changer l'application : une structure déclarée par-dessus entrerait en concurrence avec ses mises à jour.

**Écrire les instructions** et **Charger un fichier** restent disponibles sur ces tables.

---

## À chaque mise à jour \{#migrate\}

`liberty-admin migrate` — exécuté par chaque mise à jour, `./liberty upgrade` comme `liberty-ops upgrade` — applique chaque table déclarée sur chaque base de son connecteur, comme le fait **Appliquer à la base** : les tables manquantes sont créées, ce qui leur manque est ajouté, les changements refusés sont listés. `--dry-run` recense les tables qui changeraient, sans les modifier. Une table en erreur n'arrête pas les autres. Quand la commande est limitée à une application (`--app`), les tables déclarées sont laissées de côté. Voir [Migrations de schéma](../installation/upgrading.md#migrations) et la [CLI](../references/cli.md#migrate).

---

## Sous le capot \{#under-the-hood\}

La structure est enregistrée avec la table dans `connectors.toml`, sous la clé `structure` de la table. L'étape Structure est le moyen de la modifier.

---

## Accès \{#access\}

La page des connecteurs fait partie de l'espace Liberty Next : elle est réservée aux superutilisateurs et aux développeurs (`liberty:develop`) ; un développeur n'atteint jamais les tables des pools propres à Liberty — voir [Développeurs](build/secure/developers.md). Le serveur le vérifie à chaque appel — aperçu, application, lecture, chargement.

---

## Conseils & bonnes pratiques \{#tips\}

- **Partir de la base** : pour une table qui existe déjà, **La lire dans la base** donne les colonnes et la clé exactes ; il ne reste qu'à ajuster.
- **Voir les changements avant d'appliquer**, sur chaque base du connecteur — à choisir dans **Base** : une table peut différer d'une base à l'autre.
- **Donner une valeur par défaut à une colonne obligatoire** quand la table contient déjà des lignes — ou l'ajouter facultative, la remplir, puis la rendre obligatoire à la main.
- **Renseigner l'élément du dictionnaire** de chaque colonne : les écrans affichent alors son libellé et son format sans autre réglage.
- **Charger les valeurs de référence avec Charger un fichier** une fois ; pour un fichier récurrent, passer par une tâche Nomaflow.

---

## Voir aussi

- [Connecteurs](./connectors.md#list-beside) — les étapes et les requêtes d'une table.
- [Une nouvelle base](./connectors.md#new-database) — la base dans laquelle les tables sont créées.
- [Dictionnaire](./dictionary.md) — les libellés et les formats des colonnes.
- [Mise à jour](../installation/upgrading.md#migrations) — ce qu'applique `liberty-admin migrate`.
