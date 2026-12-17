---
title: Remises / frais
description: "NomaUBL Valeurs par défaut UBL — section Remises / frais : code motif par défaut choisi dans les listes UNTDID 5189 (remises) et 7161 (frais), motif par défaut et correspondance des codes source vers les codes UBL, pour les remises et frais du document et des lignes, et règles qui reprennent des lignes source (port, frais) en frais ou remises de document."
keywords: [NomaUBL, UBL, valeurs par défaut, remises, frais, charges, code motif, UNTDID 5189, UNTDID 7161, BT-97, BT-98, BT-104, BT-105, ChargeIndicator, JD Edwards, SAP, NetSuite, ERP sur mesure]
---

# Remises / frais

La section **Remises / frais** règle la façon dont NomaUBL renseigne le **code motif** et le **motif** des remises et des frais, au niveau du document (BG-20 / BG-21) comme au niveau des lignes (BG-27 / BG-28) : codes source convertis en codes UNTDID 5189 / 7161, code par défaut si la source n'en donne pas, et libellé de la liste si la source ne donne pas de motif. Le fonctionnement est identique quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP sur mesure.

Le mécanisme de surcharge (valeurs partagées, ou surcharge pour un document) est décrit dans la [Vue d'ensemble](./overview.md).

---

## Deux blocs

| Bloc | Sens | Code / motif |
|---|---|---|
| **Remise (ChargeIndicator = false)** | Montant déduit | BT-98 / BT-140 (code), BT-97 / BT-139 (motif) |
| **Frais (ChargeIndicator = true)** | Montant ajouté | BT-105 / BT-145 (code), BT-104 / BT-144 (motif) |

Chaque bloc comporte les mêmes champs :

| Champ | Description |
|---|---|
| **BT-98 / BT-140 Code motif** (remise), **BT-105 / BT-145 Code motif** (frais) | Code par défaut, choisi dans la liste — motifs de remise (UNTDID 5189) ou motifs de frais (UNTDID 7161), affichés avec leur libellé. Utilisé quand la source ne donne pas de code. Le choix d'un code renseigne le motif avec son libellé, sauf si un texte a déjà été saisi. |
| **BT-97 / BT-139 Motif** (remise), **BT-104 / BT-144 Motif** (frais) | Motif par défaut, utilisé avec le code par défaut (ou en l'absence de tout code). |
| **Code source → code** | Tableau **Code externe** → **Code motif** : convertit un code du système source en code de la liste (**+ correspondance** ajoute une ligne). Un code source absent du tableau est repris tel quel. |

Les deux listes sont livrées avec NomaUBL, en français et en anglais (*list-allowance-reasons*, *list-charge-reasons*), et figurent dans la zone *Données propres* des **Paramètres**.

---

## Choix du code et du motif \{#how-the-code-and-the-text-are-chosen\}

Pour chaque remise ou frais, au niveau du document ou de la ligne :

| | Règle |
|---|---|
| **Code** | Pas de code dans la source → le code par défaut. Sinon le code source, converti par la correspondance s'il y figure. |
| **Motif** | 1. Le motif de la source. 2. À défaut, le motif par défaut, si le code est le code par défaut ou s'il n'y a pas de code. 3. À défaut, le libellé du code dans la liste (libellé français). |

Le sens vient de l'*indicateur de frais* du mapping : le bloc Frais s'applique aux frais, le bloc Remise aux remises. Le mapping des remises et frais eux-mêmes — section *Document Allowances/Charges* au niveau du document et *Line Allowances/Charges* au niveau des lignes — est décrit sur la page [Éditeur XSL](../xsl-editor.md#variable-mapping).

---

## Lignes portées en frais ou remise au niveau du document \{#lines-as-document-charges\}

Certaines lignes de la source ne sont pas des lignes de facture au sens de la norme : une ligne de port, des frais de manutention, une remise imprimée comme une ligne. Les **Règles sur les lignes**, sous **Lignes portées en frais ou remise au niveau du document**, les désignent ; une ligne concernée quitte les lignes de facture et devient un frais (BG-21) ou une remise (BG-20) au niveau du document.

<svg viewBox="0 0 1200 390" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="lac-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="lac-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="lac-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="lac-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="354" rx="14" fill="url(#lac-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LIGNES PORTÉES EN FRAIS OU REMISE AU NIVEAU DU DOCUMENT</text>
  <line x1="220" y1="58" x2="980" y2="58" stroke="#1f2937" strokeWidth="1"/>
  <text x="240" y="80" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Règles sur les lignes</text>
  <text x="240" y="95" fill="#94a3b8" fontSize="8.8" fontFamily="system-ui, sans-serif">une ligne vérifiée quitte les lignes de la facture et est cumulée par code motif et taux de TVA ; la première règle vérifiée l'emporte</text>
  <rect x="240" y="108" width="720" height="92" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="128" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="252" y="148" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↑</text>
  <text x="262" y="148" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↓</text>
  <text x="282" y="128" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">si</text>
  <rect x="312" y="116" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="130.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">ItemType</text>
  <rect x="418" y="116" width="86" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="428" y="130.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">égal à ▾</text>
  <rect x="510" y="116" width="56" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="520" y="130.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">FRT</text>
  <text x="574" y="131" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">×</text>
  <text x="282" y="156" fill="#4a9eff" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">et</text>
  <rect x="312" y="144" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">Amount</text>
  <rect x="418" y="144" width="86" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="428" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">&gt; 0 ▾</text>
  <text x="574" y="159" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">×</text>
  <text x="312" y="186" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">+ condition</text>
  <text x="630" y="128" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">alors</text>
  <rect x="666" y="115" width="105" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="667" y="116" width="48" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="691.0" y="129.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Frais</text>
  <line x1="716" y1="120" x2="716" y2="132" stroke="#334155" strokeWidth="1"/>
  <text x="743.5" y="129.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Remise</text>
  <rect x="666" y="144" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="158.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">FC – Frais de transport ▾</text>
  <text x="946" y="130" fill="#f87171" fontSize="10" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="240" y="208" width="720" height="94" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="228" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="252" y="248" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↑</text>
  <text x="262" y="248" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">↓</text>
  <text x="282" y="228" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">si</text>
  <rect x="312" y="216" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="322" y="230.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">LineType</text>
  <rect x="418" y="216" width="86" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="428" y="230.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">égal à ▾</text>
  <rect x="510" y="216" width="56" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="520" y="230.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">DISC</text>
  <text x="574" y="231" fill="#64748b" fontSize="12" fontFamily="system-ui, sans-serif">×</text>
  <text x="312" y="258" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">+ condition</text>
  <text x="630" y="228" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">alors</text>
  <rect x="666" y="215" width="105" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="691.0" y="229.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Frais</text>
  <rect x="717" y="216" width="53" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="743.5" y="229.5" fill="#4a9eff" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Remise</text>
  <rect x="666" y="244" width="240" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="258.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Code motif lu dans un champ de la ligne… ▾</text>
  <rect x="666" y="272" width="120" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="286.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">ReasonCode</text>
  <text x="946" y="230" fill="#f87171" fontSize="10" fontFamily="system-ui, sans-serif">🗑</text>
  <rect x="240" y="310" width="720" height="30" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="329" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">—</text>
  <text x="282" y="329" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="630" y="329" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">la ligne reste une ligne de facture</text>
  <text x="240" y="362" fill="#4a9eff" fontSize="9.5" fontFamily="system-ui, sans-serif">+ règle</text>
  <rect x="20" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conditions sur la ligne</text>
  <text x="30" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">champ, opérateur, valeur</text>
  <line x1="200" y1="125.0" x2="312" y2="119" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="20" y="228" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="243" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Monter / Descendre</text>
  <text x="30" y="256" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la première vérifiée l'emporte</text>
  <line x1="200" y1="245.0" x2="254" y2="244" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">et / ou</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic les fait basculer</text>
  <line x1="200" y1="167.0" x2="282" y2="152" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="20" y="312" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="327" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">sinon</text>
  <text x="30" y="340" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucune règle vérifiée</text>
  <line x1="200" y1="329.0" x2="280" y2="325" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="1000" y="108" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="123" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Frais ou remise</text>
  <text x="1010" y="136" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">niveau document, BG-21 / BG-20</text>
  <line x1="1000" y1="125.0" x2="780" y2="119" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Code motif</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">liste, champ ou code par défaut</text>
  <line x1="1000" y1="177.0" x2="906" y2="155" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
  <rect x="1000" y="262" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="277" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Champ de la ligne</text>
  <text x="1010" y="290" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le code y est lu</text>
  <line x1="1000" y1="279.0" x2="786" y2="278" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#lac-arrow)"/>
</svg>

### Règles

Chaque règle occupe une ligne numérotée et se lit comme les règles de [Type de facture](./invoice-type.md#rules) :

| Élément | Description |
|---|---|
| **si** / **et** / **ou** | Les conditions : un **Champ de la ligne** — le nom d'un élément de la ligne source, cherché dans la ligne ou en dessous —, un opérateur et, si l'opérateur en demande une, une valeur. Les opérateurs sont `> 0`, `< 0`, `≥ 0`, `≤ 0`, *égal à*, *différent de*, *n'est pas vide*, *est vide*, *contient*, *ne contient pas*. **+ condition** en ajoute une ; un clic sur **et** / **ou** bascule entre toutes les conditions et l'une des conditions. |
| **alors** — nature | **Frais** ou **Remise**. |
| **alors** — code motif | Un code de la liste (motifs de frais UNTDID 7161, motifs de remise UNTDID 5189), **Code motif lu dans un champ de la ligne…** suivi du nom de ce champ ou, laissé vide, **Le code motif par défaut** — le code par défaut du bloc correspondant ci-dessus. |

Les règles se lisent de haut en bas et la première vérifiée s'applique : **Monter** / **Descendre** les réordonnent, **+ règle** en ajoute une, **Retirer la règle** en supprime une. La dernière ligne, **sinon**, indique *la ligne reste une ligne de facture* ; sans règle, toutes les lignes de la source restent des lignes de facture.

### Ce que reçoit la facture

- Les lignes concernées quittent les lignes de facture.
- Leurs montants sont totalisés par nature, code motif, catégorie et taux de TVA — le taux de la ligne, ou celui du document si la ligne n'en porte pas. Chaque groupe donne un frais ou une remise de document, pour son montant en valeur absolue ; un groupe dont le total est nul ne donne rien.
- Un code lu dans un champ passe par la table **Code source → code** de son bloc, comme tout code source ; le motif suit les règles de [Choix du code et du motif](#how-the-code-and-the-text-are-chosen).
- Les totaux suivent : somme des lignes (BT-106), des remises (BT-107), des frais (BT-108) et les totaux qui en découlent.
- Le fichier source et le PDF lisible ne changent pas.
- Quand toutes les lignes d'une facture correspondent — une facture composée uniquement de port, par exemple —, ses lignes restent des lignes de facture et aucun frais ni aucune remise de document n'est créé : une facture UBL doit compter au moins une ligne. Une facture qui comporte aussi d'autres lignes est traitée comme ci-dessus.

Les règles définies dans les valeurs partagées s'appliquent à tous les documents ; un document peut les surcharger avec le reste de la section.

---

## Conseils & bonnes pratiques

- **Convertir les codes source plutôt que les motifs.** Un système source porte en général ses propres codes de remise ou de frais : une ligne de correspondance par code donne un code UNTDID valide et, par la liste, un motif lisible.
- **Renseigner un code par défaut pour chaque sens utilisé.** Sans code ni motif, une remise ou des frais ne respectent pas les règles EN 16931 sur les motifs.
- **Garder le motif par défaut cohérent avec le code par défaut.** Ce motif n'accompagne que ce code ; pour tout autre code, c'est le libellé de la liste qui s'applique.
- **Reprendre les lignes de port et de frais par une règle** plutôt que de modifier la source : la source et le PDF gardent la ligne, l'UBL porte un frais de document avec le bon code motif.
- **Une surcharge par document est rarement utile.** Le réserver à un document dont la source utilise ses propres codes.
