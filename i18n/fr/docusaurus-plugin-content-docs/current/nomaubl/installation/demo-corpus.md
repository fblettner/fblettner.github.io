---
title: Corpus de démonstration
description: "Remplir une instance de démonstration NomaUBL avec des données fictives mais réalistes — factures et avoirs émis à partir de fichiers UBL, de spools de type JDE et de PDF texte, factures fournisseurs, cycles de vie, enveloppes d'e-reporting et notifications — par les vraies chaînes de traitement, depuis Paramétrage → Administration → Corpus de démonstration ou la ligne de commande, et le réinitialiser en une étape."
keywords: [NomaUBL, démonstration, démo, données d'exemple, corpus, factures fictives, instance de démonstration, -demo, réinitialisation, formation, test, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Corpus de démonstration

Le **corpus de démonstration** remplit une instance de démonstration avec des données fictives mais réalistes, pour présenter ou tester chaque page de NomaUBL sans fichier client : factures et avoirs émis de toute nature, factures fournisseurs, cycles de vie avec statuts de plateforme, enveloppes d'e-reporting et notifications. Tout passe par les **vraies chaînes de traitement** — génération UBL, validation, archivage, journal des traitements — mais rien n'est envoyé à une plateforme. La même graine produit le même corpus, et une réinitialisation retire tout ce que la démonstration a créé.

:::warning[Instances de démonstration uniquement]
Le corpus ne peut être créé que sur une instance marquée **Demo instance = Y**. Ne jamais régler cette option sur une instance client.
:::

---

## Vue d'ensemble

<svg viewBox="0 0 1200 390" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dco-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dco-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dco-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dco-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="356" rx="14" fill="url(#dco-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Corpus de démonstration</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Paramétrage → Administration → Corpus de démonstration · la tâche Corpus de démonstration NomaUBL</text>
  <rect x="240" y="80" width="720" height="128" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="98" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Remplir le corpus, ou le réinitialiser…</text>
  <rect x="252" y="104" width="224.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="119.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">fill  ▾</text>
  <text x="488.0" y="98" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Factures (remplir)</text>
  <rect x="488.0" y="104" width="224.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="498.0" y="119.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">300</text>
  <text x="724.0" y="98" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Mois, jusqu'à ce mois-ci (remplir)</text>
  <rect x="724.0" y="104" width="224.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="734.0" y="119.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">6</text>
  <text x="252" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Graine : même graine, même corpus (remplir)</text>
  <rect x="252" y="156" width="194.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="262" y="171.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">2026</text>
  <text x="458.0" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Sources : parmi ubl, jde, pdf, recv (remplir)</text>
  <rect x="458.0" y="156" width="194.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="468.0" y="171.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">ubl,jde,pdf,recv</text>
  <text x="664.0" y="150" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Environnement (vide : le principal)</text>
  <rect x="664.0" y="156" width="194.0" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="674.0" y="171.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">—  ▾</text>
  <rect x="870.0" y="156" width="74" height="24" rx="5" fill="url(#dco-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="907.0" y="171.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▷ Lancer</text>
  <rect x="240" y="220" width="720" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="238" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">JOURNAL</text>
  <text x="252" y="257" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">l'avancement de la tâche de fond de NomaUBL, puis son résultat</text>
  <rect x="240" y="280" width="720" height="50" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="298" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXÉCUTIONS PRÉCÉDENTES</text>
  <text x="252" y="317" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">chaque exécution avec son journal</text>
  <rect x="240" y="346" width="127" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="303.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_ubl · fichiers UBL</text>
  <rect x="375" y="346" width="141" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="445.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_jde · spools type JDE</text>
  <rect x="524" y="346" width="113" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="580.5" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_pdf · PDF texte</text>
  <rect x="645" y="346" width="194" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="742.0" y="358.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">demo_received · factures fournisseurs</text>
  <rect x="20" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">fill ou reset</text>
  <text x="30" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un reset est sans retour</text>
  <line x1="200" y1="101.0" x2="252" y2="116" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Même graine, même corpus</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">démonstrations reproductibles</text>
  <line x1="200" y1="177.0" x2="252" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quatre documents de démo</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">par les vrais traitements</text>
  <line x1="200" y1="307.0" x2="240" y2="355" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="84" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="99" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environnement</text>
  <text x="1010" y="112" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vide : le principal</text>
  <line x1="1000" y1="101.0" x2="761.0" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lancer</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">refusé hors instance de démo</text>
  <line x1="1000" y1="167.0" x2="944.0" y2="168" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Journal</text>
  <text x="1010" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">suivie jusqu'au bout</text>
  <line x1="1000" y1="247.0" x2="960" y2="245" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
  <rect x="1000" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Exécutions précédentes</text>
  <text x="1010" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">résultat de chaque exécution</text>
  <line x1="1000" y1="307.0" x2="960" y2="305" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dco-arrow)"/>
</svg>

---

## Prérequis

| Réglage | Emplacement | Valeur |
|---|---|---|
| **Demo instance** | **Paramétrage → Administration → Paramètres**, *Plateforme* › [Dossiers et environnement](../configuration/system/global.md) | `Y` |
| **Update DB** | *Plateforme* › **Traitement** | `Y` — les chaînes spool et PDF et le journal des traitements doivent écrire en base. |

Les feuilles de style de l'environnement doivent être installées (elles le sont après une [installation](./install-and-layout.md) standard).

---

## Contenu du corpus

| Document | Source | Contenu |
|---|---|---|
| `demo_ubl` | Fichiers UBL | Factures et avoirs émis couvrant les types de facture (380, 381, 384, 389, 261, 262), EN 16931 et le profil étendu français, les types de transaction (B2B, B2G, B2C, B2BINT, hors champ), toutes les catégories de TVA, remises et charges de document et de ligne, acomptes, bénéficiaires, représentants fiscaux, livraisons, moyens de paiement, pièces jointes et références. Paramétré avec la [post-transformation](../ubl-tools/post-transform.md) UBL vers CII. |
| `demo_jde` | Spools XML de type JDE | Plusieurs factures par fichier, par la chaîne XML ; le mapping, produit à partir du modèle livré, montre des chemins imbriqués, une constante, un total de TVA additionné, un champ trouvé n'importe où dans le bloc et un saut de ligne. |
| `demo_pdf` | PDF texte | Relus par la conversion PDF vers XML : deux blocs d'adresse, des lignes étiquetées, un tableau et des champs par expression régulière pour la clé du document. |
| `demo_received` | Factures fournisseurs UBL | Factures reçues de six fournisseurs français fictifs, conduites selon le parcours acheteur : mise à disposition, prise en charge, approuvée, en litige, refusée, payée. |

Autour d'eux :

- **Sociétés et clients** — cinq sociétés émettrices et trente acheteurs, fictifs, avec des identifiants valides (SIREN, numéro de TVA, IBAN).
- **Cycles de vie** — les factures destinées à la plateforme suivent des parcours datés réalistes : envoyée, en attente, déposée, non transmise, refusée, rejetée, en litige, suspendue, approuvée, payée, avec des échecs d'envoi et d'import et des renvois ; certaines sont marquées comme vues. Rien n'atteint une vraie plateforme.
- **Anomalies** — toutes les factures passent les contrôles français, sauf quelques-unes volontairement invalides pour illustrer les erreurs de validation.
- **E-reporting** — des enveloppes pour chaque mois terminé, produites par le vrai traitement d'e-reporting, puis conduites jusqu'à déposée, échec d'import ou rejetée.
- **Notifications** — une règle de notification limitée au portail pour les refus, rejets et échecs.

---

## Depuis le menu \{#from-the-menu\}

**Paramétrage → Administration → Corpus de démonstration** lance la tâche **Corpus de démonstration NomaUBL**. **Lancer** demande :

| Paramètre | À la livraison | Effet |
|---|---|---|
| **Remplir le corpus de démonstration, ou le réinitialiser (retire ce que la démo a fait)** | `fill` | `fill` produit des factures fictives par les vrais traitements de NomaUBL ; `reset` retire toutes les factures, enveloppes, notifications, fichiers et documents produits par la démo sur l'instance — sans retour possible. |
| **Factures (remplir)** | 300 | Le nombre de factures. |
| **Mois, jusqu'à ce mois-ci (remplir)** | 6 | Le nombre de mois couverts. |
| **Graine : même graine, même corpus (remplir)** | 2026 | La même graine donne les mêmes factures. |
| **Sources : parmi ubl, jde, pdf, recv (remplir)** | `ubl,jde,pdf,recv` | Les types de source d'où viennent les factures. |
| **Environnement (vide : le principal)** | — | L'environnement NomaUBL rempli ou réinitialisé. |

L'exécution refuse, sans rien lancer, quand l'instance n'est pas une instance de démonstration ou n'écrit pas dans sa base (*Update DB*). Sinon, elle suit la tâche de fond de NomaUBL jusqu'au bout, en inscrit l'avancement et le résultat dans le journal de l'exécution, et échoue quand la tâche de NomaUBL échoue. Elle agit toujours au nom du compte de l'application — voir [Installer l'application](./application.md#as-liberty) — et est réservée au rôle *Administrateur de la facturation électronique*.

---

## En ligne de commande

```bash
java -jar nomaubl.jar -demo /opt/nomaubl/demo/config/config.json [--seed N] [--invoices 300] [--companies 5] [--customers 30] [--from aaaa-MM] [--months 6] [--sources ubl,jde,pdf,recv] [--out <dossier>] [--reset] [--no-process] [--no-lifecycle]
```

| Option | Effet |
|---|---|
| **`--seed`**, **`--invoices`**, **`--months`**, **`--sources`** | Comme les paramètres de la tâche. |
| **`--companies`** / **`--customers`** | Nombre de sociétés émettrices (5) et d'acheteurs (30). |
| **`--from <aaaa-MM>`** | Premier mois de la période, à la place de *Months* compté depuis aujourd'hui. |
| **`--out <dossier>`** | Dossier des fichiers produits. |
| **`--no-process`** | Produit les fichiers sans les traiter. |
| **`--no-lifecycle`** | Traite les factures sans conduire leur cycle de vie. |
| **`--reset`** | Retire tout ce que la démonstration a créé. |

Voir [Ligne de commande](../management/command-line.md#demo).

---

## Conseils & bonnes pratiques

- **Réserver un environnement de démonstration**, à côté de la recette et de la production, installé comme les autres ; ne régler *Demo instance* que sur lui.
- **Fixer la graine** pour une formation ou une démonstration enregistrée : les mêmes factures reviennent après une réinitialisation.
- **Réinitialiser avant de remplir de nouveau.** Un remplissage s'ajoute à l'existant ; une réinitialisation repart d'une base propre.
- **S'appuyer sur le corpus pour essayer un réglage** — un jeu de règles, une post-transformation, une règle de notification — sur des centaines de factures variées avant de toucher une instance client.
