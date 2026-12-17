---
title: Assistant IA
description: "L'assistant dans NomaUBL : des questions pour démarrer par thème et par écran, la facture et la page dont il est informé, Demander à l'assistant sur les lignes du diagnostic, les outils propres à NomaUBL (l'histoire complète d'une facture, les chiffres de la période, la déclaration de TVA, un acheteur dans l'e-annuaire, une facture et l'ERP), les procédures qu'il suit pas à pas, ce qu'il lit et ce qu'il ne fait jamais."
keywords: [NomaUBL, assistant IA, assistant, Claude, questions de départ, procédures, histoire d'une facture, chiffres de la période, déclaration de TVA, recherche d'acheteur, e-annuaire, intégration ERP, diagnostic, demander à l'assistant, JD Edwards, SAP, NetSuite, ERP personnalisé]
---

# Assistant IA

L'**assistant** connaît la facturation électronique et l'application. Il répond à trois types de questions :

- *Que dois-je faire ?* — il suit pas à pas les **procédures** de l'application, en citant ses menus et ses boutons : une facture en erreur à corriger puis renvoyer, un refus auquel répondre, une facture bloquée dans un statut, la déclaration de TVA, le cycle de l'e-reporting…
- *Où en sont mes données ?* — les **chiffres propres à NomaUBL**, lus au nom de l'utilisateur connecté : une facture en entier, les chiffres de la période, la TVA d'un mois, un acheteur dans l'e-annuaire, une facture et l'ERP.
- *Comment est-ce paramétré ?* — la configuration de l'installation et les données des écrans, comme l'assistant les lit pour toute application.

Il connaît **la page sur laquelle se trouve l'utilisateur et la facture ouverte** : *« pourquoi cette facture est-elle refusée ? »* ne demande aucun numéro. Il répond dans la langue de l'utilisateur. Le panneau lui-même — où il s'ouvre, les conversations conservées, les fichiers joints, le modèle — est décrit sur la page [Assistant IA](../../liberty/framework/ai-assistant.md) de Liberty Next.

Accès : le bouton **Assistant**, à droite de la barre du haut.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 390" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nais-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nais-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nais-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nais-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="350" rx="14" fill="url(#nais-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">E-Invoicing</text>
  <rect x="240" y="64" width="380" height="24" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="79.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FACTURE</text>
  <text x="340" y="79.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="450" y="79.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">STATUT</text>
  <rect x="240" y="92" width="380" height="24" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="107.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00123</text>
  <text x="340" y="107.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">ACME</text>
  <rect x="450" y="96.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="475.5" y="107.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refusée</text>
  <rect x="240" y="120" width="380" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="135.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00124</text>
  <text x="340" y="135.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Beta SARL</text>
  <rect x="450" y="124.0" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="480.0" y="135.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Approuvée</text>
  <rect x="240" y="148" width="380" height="24" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="163.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00125</text>
  <text x="340" y="163.5" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Gamma SAS</text>
  <rect x="450" y="152.0" width="51" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="475.5" y="163.2" fill="#f87171" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejetée</text>
  <rect x="640" y="30" width="320" height="330" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="652" y="50" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Assistant</text>
  <text x="948" y="50" fill="#94a3b8" fontSize="10" textAnchor="end" fontFamily="system-ui, sans-serif">+    ✕</text>
  <text x="652" y="68" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Page : invoices · la ligne cliquée  ×</text>
  <line x1="640" y1="76" x2="960" y2="76" stroke="#1f2937" strokeWidth="1"/>
  <rect x="652" y="84" width="85" height="17" rx="8.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="694.5" y="95.7" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Reste à traiter</text>
  <rect x="742" y="84" width="49" height="17" rx="8.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="766.5" y="95.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Période</text>
  <rect x="796" y="84" width="98" height="17" rx="8.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="845.0" y="95.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">TVA et e-reporting</text>
  <rect x="652" y="110" width="296" height="21" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="124.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Pourquoi la facture cliquée est-elle dans ce statut ?</text>
  <rect x="652" y="136" width="296" height="21" rx="5" fill="rgba(255,255,255,0.04)" stroke="#334155" strokeWidth="1"/>
  <text x="800.0" y="150.0" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Quelles factures de cette liste attendent une action ?</text>
  <line x1="640" y1="168" x2="960" y2="168" stroke="#1f2937" strokeWidth="1"/>
  <text x="948" y="186" fill="#e2e8f0" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">Pourquoi est-elle refusée ?</text>
  <text x="652" y="206" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">▸ 2 appel(s) d'outil</text>
  <text x="652" y="224" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">FA-2026-00123 a été refusée par l'acheteur (210),</text>
  <text x="652" y="238" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">motif : numéro de commande manquant. Un refus</text>
  <text x="652" y="252" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">se règle par un avoir, puis une nouvelle facture.</text>
  <text x="652" y="274" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">💡 3 suggestion(s) ▸</text>
  <rect x="652" y="326" width="296" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="662" y="341.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Tapez un message…</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">La ligne cliquée</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">transmise avec la question</text>
  <line x1="200" y1="117.0" x2="240" y2="121" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="34" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="49" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Où il s'ouvre</text>
  <text x="1010" y="62" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à côté, fenêtre, pleine page</text>
  <line x1="1000" y1="51.0" x2="948" y2="50" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="96" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="111" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Questions par thème</text>
  <text x="1010" y="124" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">et par écran</text>
  <line x1="1000" y1="113.0" x2="890" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Outils de NomaUBL</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">en lecture, comme l'utilisateur</text>
  <line x1="1000" y1="207.0" x2="760" y2="206" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
  <rect x="1000" y="266" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="281" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Suggestions</text>
  <text x="1010" y="294" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la question suivante d'un clic</text>
  <line x1="1000" y1="283.0" x2="770" y2="271" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nais-arrow)"/>
</svg>

---

## Ce que la page lui indique \{#context\}

À chaque question, la page indique à l'assistant ce que l'utilisateur regarde ; une ligne sous son en-tête le montre, et sa **×** arrête cet envoi.

| Où | Ce que l'assistant reçoit |
|---|---|
| **Une liste** (E-Invoicing, E-Documents, e-reporting, le diagnostic, les tâches planifiées…) | L'écran, ses filtres, les lignes chargées et la dernière ligne cliquée. |
| **La facture ouverte** | Son numéro et ses clés JD Edwards, son statut et sa raison, l'action attendue, le client, les dates, les montants et les constats — une question sur *cette facture* ne demande aucun numéro. |
| **Déclaration de TVA** | La période, la société et les totaux affichés. |
| **E-annuaire** | La recherche et les sociétés trouvées. |
| **Une page de paramètres** | Le paramètre ouvert. |
| **Explorateur de données** | Le modèle et l'analyse en cours — voir [Explorateur de données](./explorer.md#assistant). |

---

## Questions pour démarrer \{#context-and-starter-questions\}

Sur une conversation vide, l'assistant propose des questions adaptées à l'endroit où se trouve l'utilisateur. Partout dans l'application, elles sont regroupées par thème :

| Thème | Questions |
|---|---|
| **Reste à traiter** | *Quelles factures attendent une action, et par quoi commencer ?* · *Quelles factures refusées ou en litige attendent encore une réponse ?* · *Quelles factures sont en attente de la plateforme depuis plus de 2 jours ?* · *Quelles factures sont déposées mais non transmises ?* |
| **Période** | *Fais-moi la synthèse des factures de ce mois, comparée au mois dernier* · *Combien de factures ont atteint la plateforme ce mois, et combien ont échoué ?* · *Montants HT facturés ce mois, par société* · *Depuis combien de temps les factures ouvertes attendent-elles ?* |
| **Statuts et erreurs** | *Que signifie le statut 9906 ?* · *Que faire d'une facture rejetée par la plateforme ?* · *Que faire d'une facture refusée par le client ?* · *Quelles règles ont le plus échoué cette semaine ?* |
| **TVA et e-reporting** | *Quelle est la TVA du mois dernier, collectée et déductible ?* · *Comment préparer la déclaration de TVA de ce mois ?* · *Quels e-reports ont échoué, et pourquoi ?* · *Comment fonctionne le cycle du e-reporting ?* |
| **Technique** | *Les tâches planifiées de NomaUBL se sont-elles toutes exécutées ?* · *Quels documents n'ont pas été convertis cette semaine ?* · *Une facture n'est jamais arrivée dans NomaUBL : où chercher ?* · *Les statuts de la plateforme sont-ils à jour ?* |
| **Paramétrage** | *Comment donner accès à NomaUBL à un collègue ?* · *Comment ajouter un environnement NomaUBL ?* · *Un document ne se convertit pas : comment corriger son mapping ?* |

Les principaux écrans ont les leurs : **E-Invoicing** (*Pourquoi la facture cliquée est-elle dans ce statut, et que faire ?*), **E-Documents**, **E-reporting**, **Tâches planifiées**, les quatre écrans du **Diagnostic**, **Journal du serveur**, **Intégrité des statuts**, **Déclaration de TVA**, **E-annuaire** et **Documents à traiter**. Une fois la conversation engagée, les suggestions de la dernière réponse prennent leur place.

### Demander à l'assistant depuis une ligne \{#ask\}

Le menu de ligne des quatre écrans du Diagnostic — *Règles en échec*, *Événements d'intégration*, *Échecs*, *Journal de traitement* — se termine par **Demander à l'assistant** : la question reprend les valeurs de la ligne (la règle, le message, la facture…), dans la langue de l'utilisateur, et ouvre une nouvelle conversation.

---

## Les outils de NomaUBL \{#tools\}

Quatre questions qu'un opérateur de facturation électronique pose à longueur de journée demandent plusieurs appels et quelques calculs ; les outils de NomaUBL répondent à chacune en un seul appel, réduit à ce dont le modèle a besoin — jamais l'UBL, jamais des milliers de lignes de facture.

| Outil | Ce qu'il donne |
|---|---|
| **L'histoire complète d'une facture** (`nomaubl_invoice_story`) | Sa ligne dans la liste des factures (statut, motif, action attendue, montants, client, modèle), son étape, pourquoi elle est dans son statut et ce qui est attendu ensuite, ses derniers événements du cycle de vie, ses constats de validation, le vendeur et l'acheteur, les totaux et le paiement, la ventilation de TVA, les notes, les premières lignes — et ce que NomaUBL accepterait d'en faire maintenant : renvoyer, marquer revue, retraiter, corriger l'acheteur, les actions vendeur de son statut. |
| **Les chiffres de la période** (`nomaubl_period_figures`) | Où en sont les factures d'une période, comptées comme sur [Statistiques](./statistics.md) : les indicateurs face à la période précédente, le nombre par étape, les temps d'attente, les statuts, les motifs les plus fréquents, par type d'opération et par activité — en ventes ou en achats, sur la date d'émission, de mise à jour ou d'archivage. |
| **La déclaration de TVA** (`nomaubl_vat_declaration`) | La TVA d'un mois ou d'un trimestre au format CA3, telle que la lit la [Déclaration de TVA](./vat-declaration.md) : collectée, déductible et nette face à la période précédente, puis par sens, zone, taux et type d'opération. Une préparation, pas la déclaration déposée. |
| **Un acheteur dans l'e-annuaire** (`nomaubl_buyer_lookup`) | Les sociétés qu'INSEE trouve pour un nom, un SIREN ou un SIRET, et leurs adresses électroniques dans l'annuaire du PPF, comme l'[E-annuaire](./edirectory.md) les présente. |
| **Une facture et l'ERP** (`nomaubl_erp_status`) | Chaque [intégration ERP](../management/erp-integrations.md) active pour la facture et où elle en est — intégrée, prête, ou refusée et pourquoi —, ce avec quoi elle serait comptabilisée, ses derniers envois. |
| **Envoyer une facture à l'ERP** (`nomaubl_erp_send`) | **Propose** une carte qui indique ce que fera chaque intégration ; rien n'est envoyé tant que l'utilisateur ne l'a pas appliquée. |

Chaque outil appelle NomaUBL au nom de l'utilisateur connecté, dans l'environnement choisi, sous le droit de la page dont il provient : une facture hors des sociétés de l'utilisateur est introuvable, et un utilisateur sans la Déclaration de TVA n'en obtient pas les chiffres. Hormis *Envoyer une facture à l'ERP*, les outils ne font que lire.

---

## Les procédures qu'il suit \{#playbooks\}

Pour un diagnostic ou une tâche, l'assistant charge d'abord la procédure correspondante, puis en suit les étapes, en citant les menus, boutons et champs de l'application :

| Procédure | Pour |
|---|---|
| **Corriger une facture en erreur et la renvoyer** | Échec de validation (9905), échec d'envoi (9904), échec d'import par la PA (9907), rejet par la plateforme (213) : trouver la cause, corriger, renvoyer. |
| **Répondre à une facture refusée, contestée ou suspendue par l'acheteur** | 210, 207, 208, 206 : ce que fait ensuite le vendeur. |
| **Une facture reste dans un statut** | Un ancien statut alors que la plateforme a avancé, ou une attente de la plateforme (9906) depuis des jours. |
| **Un acheteur introuvable : erreur de routage ou adresse rejetée** | 221, ou 213 pour l'adresse du destinataire : vérifier l'acheteur dans l'e-annuaire et le corriger. |
| **Ce qui attend une action** | Les factures que quelqu'un doit traiter, pour une société ou toutes, et par quoi commencer. |
| **Préparer la déclaration de TVA** | La TVA d'un mois ou d'un trimestre au format CA3. |
| **Exécuter le cycle e-reporting, ou corriger un e-report en échec** | Générer les e-reports d'une période, les suivre, en renvoyer ou en régénérer un. |
| **Envoyer les paiements encaissés à la plateforme (statut 212 Encaissée)** | La tâche des paiements (212 encaissé, 211 payé à un fournisseur), un paiement saisi à la main, les statuts transmis et leurs accusés de réception. |
| **Répondre à une facture fournisseur sur la plateforme (statuts acheteur 204 à 211)** | Le statut transmis au vendeur pour une facture reçue. |
| **Un document ne se convertit pas, ou ses factures échouent sur la même règle** | L'étape en échec, puis le mapping, les valeurs par défaut ou le paramétrage du document. |
| **Une facture n'est jamais arrivée dans NomaUBL** | Une impression JD Edwards, un fichier ou une facture reçue introuvable : l'étape où elle s'est arrêtée. |
| **Une facture et l'ERP : envoyée, refusée, renvoyée** | Si elle est arrivée dans JD Edwards (ou un autre ERP), pourquoi elle a été refusée, comment la renvoyer. |
| **Saisir une facture fournisseur à la main et l'envoyer à l'ERP** | Une facture papier ou reçue par e-mail, saisie, conservée comme reçue, enregistrée comme pièce fournisseur. |
| **Le carnet d'adresses : clients et fournisseurs** | Les [données de référence](./reference-data.md) synchronisées depuis JD Edwards. |
| **Les tâches planifiées de NomaUBL** | Se sont-elles exécutées, en lancer une, en planifier une. |
| **Donner accès à NomaUBL à un utilisateur** | Le rôle de l'utilisateur, son compte NomaUBL et son rôle NomaUBL. |
| **Ajouter un environnement NomaUBL** | Une autre instance NomaUBL que les utilisateurs choisissent. |

---

## Exemples \{#examples\}

> **Utilisateur** — *(facture FA-2026-00123 ouverte)* Pourquoi cette facture est-elle dans ce statut ?
>
> **Assistant** — FA-2026-00123 a été **refusée par l'acheteur** (210) le 22/10/2026, motif *numéro de commande manquant*. Un refus se règle par un avoir, puis une facture rectifiée portant le numéro de commande.
>
> *Suggestions :* Afficher son cycle de vie · D'autres refus ce mois-ci ?

> **Utilisateur** — Fais-moi la synthèse des factures de ce mois, comparée au mois dernier
>
> **Assistant** — 1 240 factures (+6 % par rapport au mois dernier), 95 % arrivées à la plateforme. 38 à traiter : 22 à corriger, 16 en attente d'une décision ; 9 ouvertes depuis plus de 7 jours, la plupart en attente de la plateforme.

---

## Ce qu'il ne fait pas \{#limits\}

- **Agir à la place de l'utilisateur.** Il lit ; le seul outil qui enverrait quelque chose — une facture vers l'ERP — propose une carte que l'utilisateur applique. Quand on lui demande de renvoyer, retraiter ou modifier un paramètre, il indique où le faire dans l'application.
- **Dépasser les droits de l'utilisateur.** NomaUBL répond à chaque outil au nom de l'utilisateur connecté, avec les sociétés et les pages de son rôle NomaUBL.
- **Remplacer les listes.** Pour une liste exhaustive, la liste [E-Invoicing](./invoices.md), le [Diagnostic](./diagnostics/overview.md) et les [Rapports](./reports/overview.md) donnent la vue complète.

Ce que l'assistant envoie au modèle, et ce qu'il n'envoie jamais : [Données envoyées à Anthropic](./ai-data-sent.md).

---

## Accès \{#access\}

L'assistant est proposé aux utilisateurs dont le rôle autorise la conversation : les rôles prédéfinis *Lecteur de la facturation électronique*, *Opérateur de la facturation électronique*, *Administrateur de la facturation électronique* et *Développeur de la facturation électronique* l'autorisent — voir [Rôles](../configuration/security/roles.md). Le modèle, la clé et les questions propres à l'exploitant se règlent dans Liberty Next — voir [Paramètres](../../liberty/framework/ai-assistant.md#settings).

---

## Conseils & bonnes pratiques

- **Ouvrir la facture, puis poser la question.** La page indique la facture à l'assistant ; il n'y a rien à saisir. La **×** de la ligne de contexte permet une question générale sans quitter la fenêtre.
- **Partir des questions d'un thème.** *Reste à traiter* et *Période* répondent au contrôle du matin en un clic.
- **Interroger depuis la ligne du diagnostic.** **Demander à l'assistant** place la règle, le message et la facture dans la question.
- **Ouvrir une nouvelle conversation pour un nouveau sujet.** Un long échange sur un autre thème pèse sur les réponses.
- **Pour une liste exhaustive, utiliser les écrans.** L'assistant caractérise un problème ; les listes donnent toutes les lignes.
