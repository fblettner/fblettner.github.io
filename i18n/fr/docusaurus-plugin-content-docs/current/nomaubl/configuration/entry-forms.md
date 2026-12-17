---
title: Formulaires de saisie
description: "Formulaires de saisie NomaUBL : éditeurs de facture simplifiés définis dans les Paramètres — champ par champ affiché, en lecture seule ou masqué, valeurs par défaut, champs obligatoires, alerte du jeu de règles — accordés par rôle, avec un sélecteur dans l'éditeur de facture."
keywords: [NomaUBL, formulaires de saisie, éditeur de facture, formulaire simplifié, champs obligatoires, valeurs par défaut, champs masqués, rôles, jeu de règles, EN 16931, promotion, JD Edwards, SAP, NetSuite, ERP sur mesure]
---

# Formulaires de saisie

Un **formulaire de saisie** est une version simplifiée de l'[éditeur de facture](../application/invoice-actions.md#create-invoice) : pour chaque section et chaque champ, il décide si le champ est affiché, en lecture seule ou masqué, lui donne une valeur par défaut et peut le rendre obligatoire. Les formulaires s'accordent par rôle : un service client saisit ses factures sur un formulaire court tandis que la comptabilité garde l'éditeur complet.

Accès : **Paramétrage → Administration → Paramètres → Vues et affichage**, où chaque formulaire figure en *Formulaire : nom* (badge `form`) ; **+ Nouveau** sur l'accueil des Paramètres en crée un. Les noms de sections et de champs sont ceux de l'éditeur de factures.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 524" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlef-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlef-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlef-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlef-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="478" rx="14" fill="url(#nlef-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Paramètres</text>
  <rect x="240" y="62" width="89" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="284.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Paramètres</text>
  <text x="341" y="77" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Vues et affichage</text>
  <text x="446.96000000000004" y="77" fill="#64748b" fontSize="10.5" fontFamily="system-ui, sans-serif">›</text>
  <text x="458.96000000000004" y="77" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Formulaire : easy-invoice</text>
  <rect x="899" y="62" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="929.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="836" y="62" width="55" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863.5" y="76.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Copier</text>
  <text x="240" y="110" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Donné par rôle (Rôles → Accès). Un champ masqué garde sa valeur.</text>
  <rect x="880" y="96" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="920.0" y="110.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Aperçu</text>
  <text x="240" y="136" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIBELLÉ (ANGLAIS)</text>
  <rect x="240" y="142" width="340" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="156.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Easy Invoice</text>
  <text x="600" y="136" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">LIBELLÉ (FRANÇAIS)</text>
  <rect x="600" y="142" width="360" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="610" y="156.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Facture simplifiée</text>
  <rect x="240" y="178" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="198" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="198" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Document Keys</text>
  <rect x="840" y="185" width="110" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="197.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Toujours affichée</text>
  <rect x="240" y="214" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="234" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="234" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Header</text>
  <text x="420" y="234" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">14 / 14 champs</text>
  <rect x="840" y="221" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="233.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affichée</text>
  <rect x="240" y="250" width="720" height="32" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="270" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="268" y="270" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Customer</text>
  <text x="420" y="270" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">13 / 15 champs</text>
  <rect x="840" y="257" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="269.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affichée</text>
  <text x="284" y="300" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer name</text>
  <rect x="520" y="288" width="96" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="568.0" y="299.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affiché</text>
  <rect x="640" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M642.5,296.5 L644.8,298.8 L648.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="657" y="300" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Obligatoire</text>
  <rect x="760" y="286" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770" y="299.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Valeur par défaut</text>
  <text x="284" y="324" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Customer SIREN</text>
  <rect x="520" y="312" width="96" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="568.0" y="323.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture seule</text>
  <rect x="640" y="315" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="657" y="324" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Obligatoire</text>
  <rect x="760" y="310" width="180" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="770" y="323.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Valeur par défaut</text>
  <rect x="240" y="340" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="360" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="360" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Payment</text>
  <text x="420" y="360" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">6 / 6 champs</text>
  <rect x="840" y="347" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="359.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affichée</text>
  <rect x="240" y="376" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="396" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="396" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Notes</text>
  <rect x="840" y="383" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="395.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affichée</text>
  <rect x="240" y="412" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="432" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="432" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Extensions</text>
  <text x="420" y="432" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">· nouveau</text>
  <rect x="840" y="419" width="110" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="895.0" y="431.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Affichée</text>
  <rect x="240" y="448" width="720" height="32" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="468" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">▸</text>
  <text x="268" y="468" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Invoice Lines</text>
  <text x="420" y="468" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">14 / 14 champs</text>
  <rect x="840" y="455" width="110" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="895.0" y="467.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Toujours affichée</text>
  <rect x="20" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Attribué par rôle</text>
  <text x="30" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Rôles → Accès</text>
  <line x1="200" y1="113.0" x2="240" y2="107" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="20" y="145" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="160" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Libellés EN / FR</text>
  <text x="30" y="173" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le nom du formulaire</text>
  <line x1="200" y1="162.0" x2="240" y2="153" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un champ</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affiché, lecture seule, masqué</text>
  <line x1="200" y1="307.0" x2="284" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Aperçu</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">l'éditeur de factures avec lui</text>
  <line x1="1000" y1="113.0" x2="960" y2="107" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="1000" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une section</text>
  <text x="1010" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">affichée, champs affichés</text>
  <line x1="1000" y1="237.0" x2="950" y2="230" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
  <rect x="1000" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Jamais citée</text>
  <text x="1010" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">marquée nouvelle</text>
  <line x1="1000" y1="397.0" x2="490" y2="428" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlef-arrow)"/>
</svg>

---

## Création d'un formulaire

**+ Nouveau**, formulaire de saisie, demande un nom ; le formulaire est enregistré sous `entry-form-<nom>` et part de la définition complète de NomaUBL — toutes les sections et tous les champs affichés. **Copier**, dans la barre d'un formulaire, le duplique ; **Retirer** le supprime. Une ligne au-dessus du formulaire rappelle qu'il est *donné par rôle (Rôles → Accès)* et qu'*un champ masqué garde sa valeur*.

| Champ | Description |
|---|---|
| **Libellé (anglais)** · **Libellé (français)** | Nom affiché dans le sélecteur de l'éditeur, dans la langue de l'utilisateur (anglais à défaut de libellé français). |
| **Aperçu** | Ouvre l'éditeur de factures avec le formulaire. |

---

## Sections et champs \{#fields\}

Une ligne par section de l'éditeur de factures — en-tête, fournisseur, client, livraison, paiement, remises et frais, notes, extensions, lignes… —, avec *champs affichés / total* ; une section se déplie sur ses champs, avec une case **Affichée** pour masquer toute la section, **Repliée à l'ouverture de l'éditeur**, et **Tout afficher** / **Tout masquer**. *Clés du Document* et *Lignes de Facture* sont **Toujours affichées** ; *Récapitulatif TVA* et *Totaux* sont **calculées**. La section **Extensions** présente les champs propres qu'une facture porte dans son bloc d'extension (hors EN 16931) : le formulaire peut les afficher, les mettre en lecture seule ou les masquer.

| Colonne | Description |
|---|---|
| **Dans le formulaire** | **Affiché**, **Lecture seule** (grisé, sans saisie) ou **Masqué**. Un champ masqué garde sa valeur et s'enregistre avec la facture : un formulaire simple ne fait jamais perdre les données d'une facture riche. |
| **Obligatoire** | L'enregistrement est refusé tant que le champ est vide — *Obligatoire : …* — pour les champs à valeur unique ; un champ de ligne est obligatoire sur chaque ligne. |
| **Valeur par défaut** | Valeur d'une nouvelle facture (et de chaque nouvelle ligne pour les champs de ligne). Un champ de liste prend une valeur de sa liste ; une date accepte `today`, `today+N`, `today-N` ou une date. |

Une section ou un champ que le formulaire n'a jamais cité porte l'étiquette **nouveau** ; il reste non cité tant qu'il n'est pas affiché. Un enregistrement sans modification n'écrit rien.

### Alertes \{#warnings\}

- Sous un champ : *Obligatoire, mais l'utilisateur ne peut pas le remplir et il n'a pas de valeur par défaut.* — obligatoire, non affiché, sans valeur par défaut.
- En haut : *Exigé par le jeu de règles …, mais non modifiable dans ce formulaire et sans valeur : Section › Champ, … Affichez le champ ou donnez-lui une valeur par défaut, sinon la facture échoue à la validation.* Le contrôle s'appuie sur le [jeu de règles](../ubl-tools/xsl-editor.md) par défaut : chaque terme métier qu'il exige doit être affiché ou avoir une valeur.

---

## Dans l'éditeur de facture \{#in-the-editor\}

- L'éditeur s'ouvre sur le formulaire par défaut du rôle. Avec plusieurs formulaires accordés, un sélecteur dans son en-tête change de formulaire ; la saisie en cours est conservée et seuls les champs vides prennent les valeurs par défaut du nouveau formulaire.
- Les valeurs par défaut s'appliquent à une nouvelle facture et à chaque nouvelle ligne. L'ouverture d'une facture existante (modification, copie) conserve ses valeurs.
- Le contrôle des champs obligatoires s'ajoute à la validation XSD et Schematron, sans la remplacer. Un formulaire est une commodité de l'éditeur, pas une règle de sécurité : le serveur enregistre les champs masqués comme les autres.

---

## Accès \{#access\}

Dans les [Rôles](./security/roles.md#entry-forms), étape **Accès**, **Formulaires de saisie** présente les formulaires à cocher, et **Formulaire ouvert d'abord** choisit celui sur lequel l'éditeur s'ouvre. Un rôle sans formulaire coché garde l'éditeur complet.

Les formulaires passent d'un environnement à l'autre par [promotion](../management/promotion.md) (type *Formulaire de saisie*) ; les droits des rôles restent propres à chaque environnement.

---

## Conseils & bonnes pratiques

- **Partir des champs que l'équipe saisit réellement.** Masquer le reste plutôt que le supprimer : les valeurs masquées restent sur la facture.
- **Donner une valeur par défaut aux valeurs constantes et les verrouiller.** Une devise, un moyen de paiement ou un profil en lecture seule avec une valeur par défaut évite les erreurs de saisie.
- **Lever chaque alerte du jeu de règles avant d'accorder le formulaire.** Un terme obligatoire que l'utilisateur ne peut pas renseigner produit des factures en échec de validation.
- **Passer par Aperçu après chaque modification.** L'aperçu montre l'éditeur tel que le rôle le verra.
