---
title: E-reporting
description: "Déclarations d'e-reporting vers la Plateforme Agréée — flux 10.1 (B2B international, facture par facture) et flux 10.3 (B2C, agrégé) par société, période et sens, en un rapport ou un par flux ; génération, suivi de l'accusé de réception de la plateforme, renvoi, régénération et téléchargement du XML depuis Au quotidien → E-reporting."
keywords: [NomaUBL, e-reporting, B2C, B2B international, intra-UE, B2BINT, flux 10.1, flux 10.3, un rapport par flux, IN, RE, CO, MO, accusé de réception, report-status, AFNOR XP Z12-014, RFE, Réforme de la Facturation Électronique, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# E-reporting

L'écran **E-reporting** est le point d'entrée opérationnel du **workflow d'e-reporting** de NomaUBL — la voie déclarative de la *Réforme de la Facturation Électronique* (RFE). À la différence d'*E-Invoicing*, qui dépose une facture structurée vers la Plateforme Agréée du destinataire, l'*E-reporting* dépose une **déclaration** vers l'administration fiscale via cette même PA, pour les transactions qui ne passent pas par l'e-invoicing :

- **Transactions B2C** — ventes à des particuliers.
- **Transactions B2B internationales** — ventes à une entreprise, ou achats auprès d'une entreprise, établie dans un autre État membre ou hors de l'UE.

Pour ces transactions, l'acheteur ne reçoit pas de facture structurée via la PA. Le vendeur déclare quand même le chiffre d'affaires pour permettre à l'administration fiscale de calculer la TVA due. NomaUBL regroupe les transactions, construit le XML correspondant, le contrôle, le dépose sur la PA et suit son accusé de réception.

La page fonctionne quel que soit le système source — JD Edwards, SAP, NetSuite ou un ERP personnalisé. Accès : **Au quotidien → E-reporting**.

---

## Positionnement de l'e-reporting

L'e-reporting est la voie **déclarative** de la réforme — l'e-invoicing prend en charge la facture B2B structurée, l'e-reporting couvre tout ce qui ne passe pas par cette voie mais doit être déclaré pour la TVA.

<svg viewBox="0 0 1000 360" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '28px 0', display: 'block'}}>
  <defs>
    <marker id="er-pos-arrow-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#4a9eff"/>
    </marker>
    <marker id="er-pos-arrow-purple" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#c084fc"/>
    </marker>
    <marker id="er-pos-arrow-slate" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/>
    </marker>
    <linearGradient id="er-pos-g-slate" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#94a3b8" stopOpacity="0.14"/>
      <stop offset="100%" stopColor="#64748b" stopOpacity="0.04"/>
    </linearGradient>
    <linearGradient id="er-pos-g-blue" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#4a9eff" stopOpacity="0.18"/>
      <stop offset="100%" stopColor="#4a9eff" stopOpacity="0.04"/>
    </linearGradient>
    <linearGradient id="er-pos-g-purple" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#c084fc" stopOpacity="0.22"/>
      <stop offset="100%" stopColor="#c084fc" stopOpacity="0.06"/>
    </linearGradient>
    <linearGradient id="er-pos-g-purple-strong" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stopColor="#c084fc" stopOpacity="0.32"/>
      <stop offset="100%" stopColor="#a855f7" stopOpacity="0.12"/>
    </linearGradient>
  </defs>

  <rect x="410" y="130" width="240" height="190" rx="14" fill="#c084fc" fillOpacity="0.04" stroke="#c084fc" strokeOpacity="0.25" strokeWidth="1.3"/>
  <text x="425" y="152" fill="#c084fc" fontSize="11" fontWeight="800" letterSpacing="1.6" fontFamily="system-ui, sans-serif">📊 VOIE E-REPORTING</text>

  <rect x="40" y="160" width="140" height="70" rx="10" fill="url(#er-pos-g-slate)" stroke="#94a3b8" strokeWidth="1.3"/>
  <text x="110" y="188" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Vente</text>
  <text x="110" y="208" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.72">(tout système source)</text>

  <rect x="220" y="160" width="140" height="70" rx="10" fill="url(#er-pos-g-slate)" stroke="#94a3b8" strokeWidth="1.3" strokeDasharray="6 3"/>
  <text x="290" y="188" fill="currentColor" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Routage BAR</text>
  <text x="290" y="208" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.72">décision</text>

  <line x1="180" y1="195" x2="220" y2="195" stroke="#94a3b8" strokeWidth="1.5" markerEnd="url(#er-pos-arrow-slate)"/>

  <rect x="430" y="30" width="200" height="60" rx="10" fill="url(#er-pos-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="530" y="56" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">📤 E-Invoicing</text>
  <text x="530" y="75" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">facture structurée via PA</text>

  <path d="M 360 175 L 395 175 L 395 60 L 430 60" stroke="#4a9eff" strokeWidth="1.5" fill="none" markerEnd="url(#er-pos-arrow-blue)"/>
  <text x="370" y="130" fill="#4a9eff" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">B2B / B2G</text>

  <rect x="440" y="170" width="200" height="50" rx="8" fill="url(#er-pos-g-purple-strong)" stroke="#c084fc" strokeWidth="1.5"/>
  <text x="540" y="190" fill="#c084fc" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">Flux 10.1</text>
  <text x="540" y="207" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">détail B2BINT · par facture</text>

  <rect x="440" y="240" width="200" height="50" rx="8" fill="url(#er-pos-g-purple-strong)" stroke="#c084fc" strokeWidth="1.5"/>
  <text x="540" y="260" fill="#c084fc" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="ui-monospace, monospace">Flux 10.3</text>
  <text x="540" y="277" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.85">B2C · agrégé</text>

  <line x1="360" y1="195" x2="440" y2="195" stroke="#c084fc" strokeWidth="1.5" markerEnd="url(#er-pos-arrow-purple)"/>
  <text x="383" y="187" fill="#c084fc" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">B2BINT</text>

  <path d="M 360 215 L 405 215 L 405 265 L 440 265" stroke="#c084fc" strokeWidth="1.5" fill="none" markerEnd="url(#er-pos-arrow-purple)"/>
  <text x="370" y="234" fill="#c084fc" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">B2C</text>

  <rect x="730" y="30" width="220" height="60" rx="10" fill="url(#er-pos-g-blue)" stroke="#4a9eff" strokeWidth="1.5"/>
  <text x="840" y="56" fill="#4a9eff" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🏢 PA acheteur</text>
  <text x="840" y="75" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">facture structurée reçue</text>

  <line x1="630" y1="60" x2="730" y2="60" stroke="#4a9eff" strokeWidth="1.5" markerEnd="url(#er-pos-arrow-blue)"/>

  <rect x="730" y="200" width="220" height="60" rx="10" fill="url(#er-pos-g-purple)" stroke="#c084fc" strokeWidth="1.5"/>
  <text x="840" y="226" fill="#c084fc" fontSize="13" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">🏛 Administration fiscale</text>
  <text x="840" y="245" fill="currentColor" fontSize="10" fontStyle="italic" textAnchor="middle" fontFamily="system-ui, sans-serif" opacity="0.78">déclaration agrégée · via PA</text>

  <path d="M 640 195 L 690 195 L 690 230 L 730 230" stroke="#c084fc" strokeWidth="1.5" fill="none" markerEnd="url(#er-pos-arrow-purple)"/>
  <path d="M 640 265 L 690 265 L 690 230" stroke="#c084fc" strokeWidth="1.5" fill="none"/>
</svg>

Le type d'opération de chaque facture (son routage BAR, défini dans [Document Type / BAR Routing](../ubl-tools/ubl-defaults/document-type-bar-routing.md)) détermine la répartition : `B2BINT` va dans le flux 10.1, `B2C` dans le flux 10.3. Un routage correct en amont suffit pour que chaque transaction arrive dans le bon flux.

---

## Un rapport, deux flux, quatre types de document \{#envelope\}

Chaque rapport est une déclaration par **société, période et sens** : un rapport en **émission** pour les factures émises (rôle de l'émetteur `SE`), et un rapport en **réception** pour les factures fournisseurs reçues quand la société déclare ses achats (rôle `BY`). Le sens de chaque facture est celui enregistré avec elle.

Dans un rapport, la spécification française de l'e-reporting définit **deux flux** — 10.1 et 10.3 — et **quatre types de document**. Par défaut, un rapport porte les deux flux ; il peut aussi n'en porter qu'un — voir [Un rapport par flux](#one-report-per-flow).

| Flux | Périmètre | Contenu |
|---|---|---|
| **`10.1`** | **B2B international**, facture par facture | Un élément `<Invoice>` par facture B2B internationale de la période — ID, date d'émission, code de type, devise, vendeur et acheteur (voir [Vendeur et acheteur](#parties)), totaux monétaires et un `<TaxSubTotal>` par taux de TVA. Les avoirs sont émis en lignes positives avec leur propre code de type. |
| **`10.3`** | **B2C**, agrégé | Un bloc `<Transactions>` par *(code catégorie, devise)*, avec des `<TaxSubTotal>` imbriqués par taux portant la base imposable (en devise source) et le montant de TVA (toujours en EUR). Les avoirs — codes UNTDID 1001 `261`, `381`, `396`, `502`, `503` selon G1.01 — **viennent en soustraction** de l'agrégat, conformément à G1.14 qui autorise les montants négatifs sur `TT-82`, `TT-83`, `TT-87`, `TT-88`. Une période dominée par les avoirs ressort donc avec la bonne base imposable nette et la bonne TVA. |

| Code | Libellé | Usage |
|---|---|---|
| **`IN`** | **IN — initial** | Première déclaration de la période — valeur par défaut. |
| **`RE`** | **RE — rectificatif** | Corrige un rapport déjà déposé pour la même période. |
| **`CO`** | **CO — complémentaire** | Complète un rapport déjà déposé pour la même période. |
| **`MO`** | **MO — modificatif** | Ajuste un rapport déjà déposé sans le remplacer. |

Les rapports suivent la **fréquence** définie pour la société — `MONTHLY` (mois civil, par défaut), `DECADAL` (1-10, 11-20, 21-fin de mois) ou `WEEKLY` (semaine ISO, lundi → dimanche) — dans les [réglages E-reporting](../configuration/system/ereporting.md).

### Codes de catégorie de transaction (flux 10.3) \{#category-codes\}

Le bloc `<Transactions>` du flux 10.3 porte un `<CategoryCode>` (TT-81) qui classe l'opération selon les quatre codes admis par la spécification :

| Code | Signification | Usage |
|---|---|---|
| **`TLB1`** | Livraisons de biens taxables | Ventes de biens soumises à la TVA française. |
| **`TPS1`** | Prestations de services taxables | Prestations de services soumises à la TVA française. |
| **`TNT1`** | Non taxable | Opérations hors champ de la TVA française — ventes à distance intra-UE, services relevant de l'article 259 B du CGI, exportations. |
| **`TMA1`** | Régime de la marge | Opérations soumises à la TVA sur la marge (articles 266 e, 268, 297 A du CGI). |

NomaUBL tire la catégorie de la facture :

1. Une ligne de TVA qui porte déjà l'un des quatre codes le conserve.
2. Une ligne sans TVA donne `TNT1`.
3. Une ligne taxée suit le **type de processus métier** de la facture (BT-23, voir [Business Process Type](../ubl-tools/ubl-defaults/business-process-type.md)) : `B1` à `B8` (biens) donnent `TLB1` ; `S…` (services), `M…` (mixte) ou l'absence de type donnent `TPS1`. Une nuitée d'hôtel, un repas ou un green fee sont donc déclarés comme des services.

:::info[Montants de TVA toujours en EUR]
Tout élément `<TaxAmount>` et `<TaxTotal>` produit par NomaUBL est converti en euros, quelle que soit la devise de la facture source. Le `<TaxableAmount>` conserve la devise d'origine, ce qui garde le montant de l'opération vérifiable.
:::

### Vendeur et acheteur (flux 10.1) \{#parties\}

Chaque facture du flux 10.1 indique son vendeur et son acheteur, chacun avec son identifiant légal et son **pays** :

| Sens | Vendeur | Acheteur |
|---|---|---|
| **Émission (ventes)** | La société — le SIREN émetteur des [réglages E-reporting](../configuration/system/ereporting.md). | Le client de la facture. |
| **Réception (achats)** | Le fournisseur de la facture. | La société. |

Le tiers (client ou fournisseur) est identifié par son **identifiant légal**, et non par son adresse électronique :

- une adresse électronique qui est elle-même un identifiant légal est reprise — une adresse française (schéma `0225`) ou un SIRET (`0009`) donnent le SIREN sous le schéma `0002` ;
- sinon, le numéro d'immatriculation ou le numéro de TVA de la facture, selon le **pays** : une entreprise en **France** par son SIREN (`0002`, avec le numéro de TVA FR qui en découle) ; une entreprise d'un **autre pays de l'UE** par son numéro de TVA (`0223`) ; une entreprise **de tout autre pays** — Monaco, Royaume-Uni, Suisse… — par son identifiant hors UE (`0227`). Une société monégasque a un numéro de TVA FR qui ne contient pas de SIREN : aucun SIREN n'en est déduit.

Une facture dont le tiers n'a pas d'identifiant exploitable (vide, `0`, une adresse e-mail) est **citée dans le journal** de l'exécution, pour que la fiche client ou fournisseur soit complétée à la source : sur une vente, l'acheteur est omis du rapport ; sur un achat, le vendeur est écrit sans identifiant. La validation signale alors le tiers manquant sur cette facture, et non une erreur de schéma sur tout le rapport.

---

## Statuts du cycle de vie \{#lifecycle-statuses\}

Les rapports d'e-reporting suivent un **cycle de vie dédié**, distinct de celui des factures. NomaUBL enregistre l'un de ces codes à chaque transition entre la *génération* et l'*accusé de réception (ou le refus) de la plateforme* :

<div style={{display: 'flex', flexWrap: 'wrap', gap: '8px', alignItems: 'center', margin: '18px 0', padding: '14px 16px', borderRadius: '10px', border: '1px solid rgba(255,255,255,0.08)', background: 'rgba(255,255,255,0.02)', fontSize: '11px'}}>
  <span style={{fontSize: '10px', opacity: 0.7, marginRight: '4px', textTransform: 'uppercase', letterSpacing: '0.06em', fontWeight: 700}}>Chemin nominal</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(148,163,184,0.55)', background: 'rgba(148,163,184,0.12)', color: '#cbd5e1', fontWeight: 600}}>9950 Report généré</span>
  <span style={{opacity: 0.5}}>→</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(0,122,255,0.55)', background: 'rgba(0,122,255,0.1)', color: '#60a5fa', fontWeight: 600}}>9952 Envoyé à la PA</span>
  <span style={{opacity: 0.5}}>→</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(0,122,255,0.55)', background: 'rgba(0,122,255,0.1)', color: '#60a5fa', fontWeight: 600}}>9953 En attente de traitement par la PA</span>
  <span style={{opacity: 0.5}}>→</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(50,215,75,0.55)', background: 'rgba(50,215,75,0.12)', color: '#4ade80', fontWeight: 600}}>9955 Déposé ✓</span>
  <span style={{flex: '1 1 100%', height: '4px'}} />
  <span style={{fontSize: '10px', opacity: 0.7, marginRight: '4px', textTransform: 'uppercase', letterSpacing: '0.06em', fontWeight: 700}}>Échec / variantes</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(148,163,184,0.55)', background: 'rgba(148,163,184,0.12)', color: '#cbd5e1', fontWeight: 600}}>9951 Généré, envoi PA désactivé</span>
  <span style={{opacity: 0.5}}>·</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(255,159,10,0.55)', background: 'rgba(255,159,10,0.12)', color: '#fb923c', fontWeight: 600}}>9954 Echec d'envoi à la PA</span>
  <span style={{opacity: 0.5}}>·</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(255,159,10,0.55)', background: 'rgba(255,159,10,0.12)', color: '#fb923c', fontWeight: 600}}>9956 Echec d'import par la PA</span>
  <span style={{opacity: 0.5}}>·</span>
  <span style={{padding: '3px 9px', borderRadius: '999px', border: '1.5px solid rgba(255,69,58,0.55)', background: 'rgba(255,69,58,0.12)', color: '#f87171', fontWeight: 600}}>9957 Rejeté par la PA ✗</span>
</div>

| Code | Libellé | Signification |
|---|---|---|
| **`9950`** | Report généré | XML du rapport construit et enregistré ; aucun envoi tenté. |
| **`9951`** | Généré, envoi PA désactivé | Rapport généré ; les réglages e-reporting de la société ne l'envoient pas à la PA. Le XML reste téléchargeable mais n'atteint jamais la PA. |
| **`9952`** | Envoyé à la PA | Rapport déposé sur la PA ; en attente de son accusé de réception. |
| **`9953`** | En attente de traitement par la PA | La PA a reçu le rapport et le traite encore. |
| **`9954`** | Echec d'envoi à la PA | L'envoi a échoué au niveau réseau ou HTTP — en général passager. **Renvoyer à la plateforme** permet de reprendre. |
| **`9955`** | Déposé | La PA a accepté et enregistré le rapport — succès définitif. |
| **`9956`** | Echec d'import par la PA | La PA a refusé le rapport après son dépôt ; le message du statut donne le motif de la plateforme. |
| **`9957`** | Rejeté par la PA | La PA a rejeté le rapport sur une règle de validation — échec définitif. Une nouvelle tentative demande un rapport corrigé. |
| **`9958`** | Echec de validation | Le rapport a échoué au **contrôle avant envoi** (schéma PPF + règles de l'Annexe 7) — il n'est jamais envoyé à la PA, le détail des anomalies est enregistré et ses factures restent disponibles. L'exécution suivante reconstruit la même période une fois la cause corrigée. |
| **`9959`** | Annulé — régénéré | Rapport annulé par **Régénérer** — conservé pour l'audit, ses factures sont libérées et un rapport de remplacement est construit pour la même période. |

Les codes `9950` à `9954` sont *transitoires* (le rapport évolue encore). Les codes `9955` à `9957` sont *définitifs* (aucune transition automatique). `9958` est un échec avant envoi récupérable — voir [Validation avant envoi](#validation-before-sending) — et `9959` est la trace laissée par [Régénérer](#regenerate-a-report).

### L'accusé de réception de la plateforme \{#acknowledgement\}

Au dépôt d'un rapport, NomaUBL conserve l'**identifiant du flux** que renvoie la PA ; il figure dans l'onglet *Plateforme* du rapport. Un rapport **Envoyé à la PA** (`9952`) ou **En attente de traitement par la PA** (`9953`) est ensuite interrogé auprès de la plateforme via le point d'accès `report-status` du connecteur de plateforme utilisé par l'e-reporting (voir [Réglages E-reporting](../configuration/system/ereporting.md)) :

| Réponse de la plateforme | Statut du rapport |
|---|---|
| Accepté | **Déposé** (`9955`). |
| Refusé | **Echec d'import par la PA** (`9956`), avec le motif de la plateforme en message du statut. |
| Toujours en cours | **En attente de traitement par la PA** (`9953`). |

Un appel en échec, ou un statut que le point d'accès ne fait correspondre à rien, laisse le rapport en l'état, et la réponse le signale. L'interrogation est faite :

- par la tâche planifiée **Accusés de réception e-reporting**, présente dans **Synchronisation → Tâches planifiées** avec son intervalle en minutes (`0` = désactivée), *Lancer maintenant* et la suspension — voir [Tâches planifiées](../sync/scheduled-jobs/overview.md) ;
- en ligne de commande, `nomaubl.sh ereporting-status <env>` — voir [Ligne de commande](../management/command-line.md) ;
- à la demande, avec **Vérifier le statut** — dans la barre d'outils pour tous les rapports en attente de la plateforme, ou dans le menu d'un rapport pour celui-ci.

La réponse donne le nombre de rapports vérifiés, déposés, refusés et encore en attente, ainsi que les erreurs. Un rapport sans identifiant de flux ne peut pas être vérifié : la réponse le précise.

### Validation avant envoi \{#validation-before-sending\}

Chaque rapport généré est contrôlé **avant** son envoi — avec le schéma officiel du PPF et les règles de l'Annexe 7 — exactement comme une facture B2B. Un rapport non conforme est enregistré au statut **`9958` — Echec de validation**, porte le détail des anomalies et n'est **jamais envoyé** à la PA. Ses factures restent disponibles : une fois la cause corrigée, l'exécution suivante reconstruit d'elle-même la même période — rien à débloquer à la main.

### Régénérer un rapport \{#regenerate-a-report\}

Un rapport **non accepté** — généré, en échec d'envoi, en échec d'import, rejeté ou en échec de validation — peut être reconstruit avec **Régénérer**. Le rapport courant est annulé (statut **`9959` — Annulé — régénéré**, conservé pour l'audit), ses factures redeviennent sélectionnables et un nouveau rapport est construit pour la **même période** et les **mêmes flux** — retardataires compris —, puis validé et envoyé selon les réglages. Un rapport annulé ne peut pas être renvoyé. Un rapport déjà sur la PA (envoyé, en attente ou déposé) ne peut pas être régénéré.

### Un rapport par flux \{#one-report-per-flow\}

Certaines plateformes refusent une déclaration qui mêle B2C et B2B international. Pour elles, régler **B2C and B2B international** sur **One report per flow** dans les [réglages E-reporting](../configuration/system/ereporting.md) de la société : chaque exécution, planifiée ou manuelle, produit alors **deux rapports** pour la même période — un B2C, un B2B international. Avec *One report for both*, une exécution produit un seul rapport qui porte les deux flux.

Les **Flux** de chaque rapport — *B2C + B2B international*, *B2C* ou *B2B international* — figurent dans la liste et dans sa fenêtre ; **Régénérer** les conserve.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 486" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erl-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erl-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erl-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="446" rx="14" fill="url(#erl-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-reporting</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Les e-reportings déclarés à la plateforme (flux 10.1 et 10.3) : statut, historique et factures.</text>
  <rect x="240" y="82" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="273.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Générer…</text>
  <rect x="312" y="82" width="190" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="407.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Période suivante d'une société</text>
  <rect x="508" y="82" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="569.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Vérifier le statut</text>
  <rect x="636" y="82" width="116" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="646" y="96.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Rechercher…</text>
  <rect x="760" y="81" width="200" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="761" y="82" width="61" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="791.5" y="96.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="823" y1="86" x2="823" y2="100" stroke="#334155" strokeWidth="1"/>
  <text x="854.5" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="886" y1="86" x2="886" y2="100" stroke="#334155" strokeWidth="1"/>
  <text x="923.0" y="96.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="240" y="116" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="266.5" y="128.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous 19</text>
  <rect x="299" y="116" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="330.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Déposé 13</text>
  <rect x="368" y="116" width="149" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="442.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Echec d'import par la PA 2</text>
  <rect x="523" y="116" width="108" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="577.0" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejeté par la PA 3</text>
  <rect x="637" y="116" width="123" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="698.5" y="128.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Echec de validation 1</text>
  <rect x="240" y="146" width="272" height="300" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="164" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <text x="500" y="164" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">3</text>
  <rect x="248" y="172" width="256" height="40" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="256" y="183" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="278.0" y="194.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Déposé</text>
  <text x="344" y="189" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1 nov. 2026 – 30 nov. 2026</text>
  <text x="344" y="203" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">19 · Émission (ventes) · IN — initial</text>
  <rect x="248" y="218" width="256" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="229" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="278.0" y="240.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Déposé</text>
  <text x="344" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1 oct. 2026 – 31 oct. 2026</text>
  <text x="344" y="249" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">17 · Émission (ventes) · IN — initial</text>
  <rect x="248" y="264" width="256" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="275" width="80" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="296.0" y="286.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyé à la PA</text>
  <text x="344" y="281" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1 nov. 2026 – 30 nov. 2026</text>
  <text x="344" y="295" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">21 · Réception (achats) · IN — initial</text>
  <text x="252" y="326" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">00040</text>
  <text x="500" y="326" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">4</text>
  <rect x="248" y="334" width="256" height="40" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="345" width="89" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="300.5" y="356.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejeté par la PA</text>
  <text x="352" y="351" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">1 août 2026 – 31 août 2026</text>
  <text x="352" y="365" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">8 · Émission (ventes) · IN — initial</text>
  <rect x="522" y="146" width="438" height="300" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="534" y="166" fill="#e2e8f0" fontSize="9.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">1 NOV. 2026 – 30 NOV. 2026</text>
  <rect x="534" y="176" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="556.0" y="187.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Déposé</text>
  <rect x="582" y="176" width="94" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="629.0" y="187.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Émission (ventes)</text>
  <rect x="680" y="176" width="71" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="715.5" y="187.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">IN — initial</text>
  <rect x="755" y="176" width="121" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="815.5" y="187.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">B2C + B2B international</text>
  <rect x="534" y="202" width="122" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="595.0" y="216.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Télécharger le XML</text>
  <rect x="662" y="202" width="156" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="740.0" y="216.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Renvoyer à la plateforme</text>
  <rect x="534" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="542" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RAPPORT</text>
  <text x="542" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">19</text>
  <rect x="639.0" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="647.0" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <text x="647.0" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="744.0" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="752.0" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURES</text>
  <text x="752.0" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">142</text>
  <rect x="849.0" y="234" width="99.0" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="857.0" y="249" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉMETTEUR</text>
  <text x="857.0" y="266" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">123456789</text>
  <text x="534" y="292" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">MESSAGE DU STATUT</text>
  <text x="534" y="306" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Déposé</text>
  <text x="534" y="326" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLATEFORME</text>
  <text x="534" y="340" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Identifiant du flux (plateforme)  ·  a1b2c3d4-…-f9e8</text>
  <text x="534" y="360" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">HISTORIQUE</text>
  <rect x="534" y="368" width="76" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="572.0" y="379.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Report généré</text>
  <rect x="614" y="368" width="80" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="654.0" y="379.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Envoyé à la PA</text>
  <rect x="698" y="368" width="170" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="783.0" y="379.2" fill="#4a9eff" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En attente de traitement par la PA</text>
  <rect x="872" y="368" width="44" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="894.0" y="379.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Déposé</text>
  <text x="534" y="404" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TOTAUX PAR TYPE D'OPÉRATION</text>
  <text x="534" y="418" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">B2C · EUR · 120 factures  |  B2B international · EUR · 22 factures</text>
  <text x="534" y="436" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">FACTURES  —  une ligne ouvre la facture</text>
  <rect x="20" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions</text>
  <text x="30" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">générer · période · statut</text>
  <line x1="200" y1="87.0" x2="240" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="20" y="118" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="133" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pastilles de statut</text>
  <text x="30" y="146" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nombre par statut</text>
  <line x1="200" y1="135.0" x2="240" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="20" y="170" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Regroupés par société</text>
  <text x="30" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">période · rapport · sens · type</text>
  <line x1="200" y1="187.0" x2="248" y2="162" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un rapport choisi</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lu à droite</text>
  <line x1="200" y1="247.0" x2="248" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="70" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="85" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Lecture ou tableau</text>
  <text x="1010" y="98" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mêmes rapports, deux présentations</text>
  <line x1="1000" y1="87.0" x2="820" y2="93" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Flux</text>
  <text x="1010" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les deux, B2C ou B2B international</text>
  <line x1="1000" y1="167.0" x2="876" y2="184" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="205" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="220" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actions de la ligne</text>
  <text x="1010" y="233" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">XML · renvoi · statut · régénérer</text>
  <line x1="1000" y1="222.0" x2="818" y2="213" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Identifiant du flux</text>
  <text x="1010" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">conservé au dépôt</text>
  <line x1="1000" y1="337.0" x2="948" y2="336" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
  <rect x="1000" y="390" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="405" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les onglets du rapport</text>
  <text x="1010" y="418" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">historique · totaux · factures</text>
  <line x1="1000" y1="407.0" x2="948" y2="404" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erl-arrow)"/>
</svg>

---

## La liste \{#list\}

L'écran s'ouvre en vue **Lecture** : les rapports regroupés par **société**, chaque carte indiquant le statut, la période, le numéro, le sens et le type de document. Au-dessus des cartes, des pastilles comptent les rapports par **statut**, **sens** et **type de document** (une valeur commune à tous les rapports ne donne pas de pastille) ; un clic restreint la liste. Le rapport choisi se lit à droite — ses étiquettes (statut, sens, type, flux), ses actions, ses informations clés (rapport, société, factures, émetteur, date de création), son message de statut, puis le contenu de ses onglets.

La vue **Tableau** présente les mêmes rapports en grille, avec les outils habituels — recherche, filtres avancés, vues, regroupement, colonnes et export :

| Colonne | Description |
|---|---|
| **Rapport** | Numéro du rapport. |
| **Société** | Société pour laquelle le rapport déclare. |
| **Sens** | *Émission (ventes)* ou *Réception (achats)*. |
| **Type de document** | `IN` / `RE` / `CO` / `MO`. |
| **Flux** | *B2C + B2B international*, *B2C* ou *B2B international*. |
| **Début de période** / **Fin de période** | La période déclarée. |
| **Statut** | Statut du cycle de vie — voir [Statuts du cycle de vie](#lifecycle-statuses). |
| **Factures** | Nombre de factures incluses. |
| **Créé le** | Date et heure de génération. |
| **Émetteur** | Identifiant de la société déclarante (SIREN). |
| **Message du statut** | Dernier message — en général le motif de refus de la plateforme. |

La liste lit jusqu'à 1 000 rapports, du plus récent au plus ancien.

### La fenêtre d'un rapport \{#report-window\}

Une ligne ouvre la fenêtre du rapport, sur cinq onglets :

| Onglet | Contenu |
|---|---|
| **Rapport** | Les champs de la liste. |
| **Plateforme** | L'**Identifiant du flux (plateforme)** du dépôt, le statut et le message du statut. |
| **Historique** | Chaque statut pris par le rapport — étape, date, statut et message —, du plus ancien au plus récent. |
| **Totaux par type d'opération** | Les factures du rapport totalisées par type d'opération et par devise : factures, HT, TVA, TTC. |
| **Factures** | Chaque facture du rapport — DOC, DCT, société, date d'émission, tiers, type d'opération, HT, TVA, TTC, devise. Une ligne ouvre la [fenêtre de la facture](./invoices.md). |

L'onglet *Factures* est une photographie : il enregistre les factures telles qu'elles étaient à la génération. Une modification ultérieure de ces factures ne change pas le rapport déposé.

### Les actions d'un rapport \{#row-actions\}

Le menu d'une ligne, ainsi que les boutons de la vue Lecture, proposent les actions adaptées au statut du rapport :

| Action | Proposée | Effet |
|---|---|---|
| **Télécharger le XML** | Toujours | Télécharge le XML du rapport, tel qu'envoyé à la plateforme (`ereporting-<rapport>.xml`). |
| **Renvoyer à la plateforme** | Tout rapport sauf un rapport annulé | Renvoie le rapport, après confirmation — **exactement comme une exécution d'e-reporting** : réglages e-reporting de la société, par API ou SFTP, et statuts de l'e-reporting. Utile après une erreur passagère (`9954`). |
| **Vérifier le statut** | Envoyé ou en attente | Demande à la plateforme ce qu'il est advenu de ce rapport — voir [L'accusé de réception de la plateforme](#acknowledgement). |
| **Régénérer** | Généré, envoi désactivé, échec d'envoi, échec d'import, rejeté ou échec de validation | Annule le rapport et reconstruit sa période dans un nouveau rapport, après confirmation — voir [Régénérer un rapport](#regenerate-a-report). |

---

## Générer des e-reportings \{#generate-dialog\}

**Générer…**, dans la barre d'outils, construit et envoie les rapports d'une société, d'un sens, de flux et d'une période.

<svg viewBox="0 0 1200 310" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="erg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="erg-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="erg-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="erg-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="300" y="20" width="600" height="270" rx="14" fill="url(#erg-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="320" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Générer des e-reportings</text>
  <line x1="300" y1="62" x2="900" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="320" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉ</text>
  <rect x="320" y="94" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="108.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">Toutes les sociétés ▾</text>
  <text x="610.0" y="86" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SENS</text>
  <rect x="610.0" y="94" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="108.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Les deux sens ▾</text>
  <text x="320" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FLUX</text>
  <rect x="320" y="144" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="158.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">B2C + B2B international ▾</text>
  <text x="610.0" y="136" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE DOCUMENT</text>
  <rect x="610.0" y="144" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="158.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">IN — initial ▾</text>
  <text x="320" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DÉBUT DE PÉRIODE</text>
  <rect x="320" y="194" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="330" y="208.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">aaaa-mm-jj</text>
  <text x="610.0" y="186" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FIN DE PÉRIODE</text>
  <rect x="610.0" y="194" width="270.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="620.0" y="208.5" fill="#475569" fontSize="10" fontFamily="system-ui, sans-serif">aaaa-mm-jj</text>
  <line x1="300" y1="236" x2="900" y2="236" stroke="#1f2937" strokeWidth="1"/>
  <rect x="800" y="250" width="80" height="22" rx="5" fill="url(#erg-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="840.0" y="264.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Confirmer</text>
  <rect x="714" y="250" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="753.0" y="264.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="40" y="96" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="50" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Société vide</text>
  <text x="50" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">toutes les sociétés paramétrées</text>
  <line x1="260" y1="113.0" x2="320" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="40" y="146" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="50" y="161" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Flux</text>
  <text x="50" y="174" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">les deux, B2C seul, B2B international seul</text>
  <line x1="260" y1="163.0" x2="320" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="40" y="196" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="50" y="211" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Période vide</text>
  <text x="50" y="224" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la suivante de chaque société</text>
  <line x1="260" y1="213.0" x2="320" y2="204" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="940" y="96" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sens</text>
  <text x="950" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ventes, achats ou les deux</text>
  <line x1="940" y1="113.0" x2="880.0" y2="104" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="940" y="146" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="161" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Type de document</text>
  <text x="950" y="174" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">IN · RE · CO · MO</text>
  <line x1="940" y1="163.0" x2="880.0" y2="154" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
  <rect x="940" y="246" width="220" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="950" y="261" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Confirmer</text>
  <text x="950" y="274" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">redemande, puis attend la génération</text>
  <line x1="940" y1="263.0" x2="880" y2="261" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#erg-arrow)"/>
</svg>

| Champ | Description |
|---|---|
| **Société** | Une société, ou vide — **Toutes les sociétés** : toutes les sociétés paramétrées pour l'e-reporting. |
| **Sens** | **Les deux sens** *(par défaut)*, **Émission (ventes)** ou **Réception (achats)**. Un rapport est produit par société et par sens. |
| **Flux** | **B2C + B2B international** *(par défaut)* : un rapport qui porte les deux flux, ou un par flux si les réglages de la société les séparent — voir [Un rapport par flux](#one-report-per-flow). **B2C** ou **B2B international** : un rapport de ce seul flux. |
| **Type de document** | `IN — initial` *(par défaut)*, `RE — rectificatif`, `CO — complémentaire` ou `MO — modificatif`. |
| **Début de période** / **Fin de période** | Les deux, ou aucune : à vide, NomaUBL prend la **période suivante** de chaque société — celle qui suit son dernier rapport valide pour le sens, selon la fréquence de la société. Avec un seul flux choisi, c'est la période qui reste à déclarer pour ce flux. |

**Confirmer** redemande une confirmation, puis lance la génération **en arrière-plan** et l'attend : le message indique comment elle s'est terminée, avec les avertissements et les erreurs de l'exécution (une ligne chacun). Au bout de trois minutes, le message signale que la génération se poursuit dans NomaUBL : relire la liste un peu plus tard. Chaque rapport construit est validé, puis envoyé à la PA selon les réglages de la société ; sans envoi, il reste au statut `9951` (*Généré, envoi PA désactivé*) et son XML reste téléchargeable pour un contrôle hors ligne.

Faute d'identifiant de transmission saisi, le rapport est identifié par **`{siren}-{flux}-{début}-{fin}`** : l'identifiant reste stable d'une régénération à l'autre de la même période et la PA reconnaît les retransmissions identiques. Les blocs émetteur de la transmission, déclarant et processus métier (TT-7 / TT-12 / TT-28 / TT-29) proviennent des [réglages E-reporting](../configuration/system/ereporting.md) — émetteur de la transmission (matricule de la PA, rôle `WK`), déclarant (SIREN, schéma `0002` pour une société française), processus métier (émis sur les seules factures B2B internationales).

### Période suivante d'une société \{#next-period\}

**Période suivante d'une société** demande une **société**, un **sens** et les **flux**, et répond par la période que NomaUBL générerait ensuite — ses dates, la fréquence appliquée et son origine. Avec un seul flux, c'est la période qui suit le dernier rapport couvrant ce flux.

---

## Accès

Les rôles lecteur, opérateur et administrateur de la facturation électronique consultent les e-reportings, leur fenêtre et leur XML. La génération, *Période suivante d'une société* et **Régénérer** demandent le droit NomaUBL `ereporting.generate` ; **Renvoyer à la plateforme** et **Vérifier le statut** demandent `ereporting.resend` — le rôle administrateur dispose des deux. Voir [Rôles](../configuration/security/roles.md).

---

## Conseils & bonnes pratiques

- **Configurer le routage BAR en premier.** Les factures qui arrivent dans les flux 10.1 et 10.3 dépendent de [Document Type / BAR Routing](../ubl-tools/ubl-defaults/document-type-bar-routing.md) : `B2BINT` alimente le flux 10.1 (détail par facture), `B2C` le flux 10.3 (agrégé). Une facture mal classée n'arrive ni dans l'un ni dans l'autre — chaque type de document doit être rattaché à `B2B`, `B2G`, `B2C`, `B2BINT` ou `OUTOFSCOPE` avant la première génération.
- **Laisser la période vide.** NomaUBL prend alors la période suivante de chaque société, selon sa fréquence, ce qui fait coïncider la période avec l'échéance réglementaire ; *Période suivante d'une société* l'affiche à l'avance.
- **Ne séparer les flux que pour une plateforme qui l'exige.** Une plateforme qui signale plusieurs rapports pour une même période, ou qui refuse une déclaration mixte, appelle *One report per flow* sur les sociétés concernées.
- **L'identifiant du flux fait office de récépissé.** Il est conservé au dépôt et confirmé par l'accusé de réception de la plateforme (`9955` Déposé). Il sert de preuve de la déclaration en cas d'audit.
- **Renvoyer après une erreur passagère, pas après un rejet.** Un `9954` (Echec d'envoi à la PA) est un échec réseau ou HTTP — *Renvoyer à la plateforme* le rattrape. Un `9957` (Rejeté par la PA) ou un `9956` (Echec d'import par la PA) porte le motif de la plateforme dans le *Message du statut* — corriger le routage BAR ou les données de facture en amont, puis **Régénérer**, plutôt que renvoyer tel quel.
- **Compléter les tiers cités dans le journal.** Une facture dont le client ou le fournisseur n'a ni SIREN, ni numéro de TVA, ni identifiant étranger est citée dans le journal de l'exécution ; renseigner l'identifiant à la source pour que le rapport suivant le déclare en entier.
- **Les données de TVA sont lues d'abord dans l'UBL.** À la génération, NomaUBL lit les nœuds `cac:TaxTotal/cac:TaxSubtotal` au niveau document de chaque UBL stocké — les sous-totaux par ligne sont ignorés pour éviter un double comptage. La table de synthèse TVA ne sert qu'en secours. Si un rapport B2C sort avec des blocs `<Transactions>` vides alors que les factures et leur UBL sont bien en base, la synthèse TVA est probablement désynchronisée — régénérer depuis l'UBL résout l'écart.
- **Renseigner le type de processus métier des ventes de biens.** Une vente B2C taxée n'est déclarée en biens (`TLB1`) que si son type de processus métier va de `B1` à `B8` ; vérifier [Business Process Type](../ubl-tools/ubl-defaults/business-process-type.md) pour les documents qui vendent des biens.
