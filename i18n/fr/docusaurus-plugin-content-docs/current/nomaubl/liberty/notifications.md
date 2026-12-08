---
title: Notifications dans Liberty
description: "Les notifications de NomaUBL dans Liberty : dans la cloche de Liberty à côté des siennes, et la boîte propre à chaque utilisateur, lue comme une messagerie (regroupée par jour, marquée lue à l'ouverture, avec ce qu'ont fait les actions de la règle, jusqu'à 2 000), et la page Règles de notification — une règle lue comme une phrase, modifiée en quatre étapes, essayée sur une vraie facture sans rien envoyer."
keywords: [NomaUBL, Liberty, notifications, cloche, boîte de notifications, règles de notification, utilisateur représenté, portail, e-mail, appels de connecteur, essai d'une règle, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Notifications dans Liberty

Les règles de notification de NomaUBL préviennent quand une facture atteint un statut — dans la boîte du portail, par e-mail — et peuvent appeler un connecteur. Dans Liberty, les avis de NomaUBL arrivent dans **la cloche de Liberty**, **Au quotidien → Notifications** est la boîte de chaque utilisateur, et **IT → Règles de notification** la page où les règles s'écrivent et s'essaient.

Le fonctionnement d'une règle et les noms utilisables dans un message sont documentés dans NomaUBL : [Notifications](../application/notifications.md) et [Règles de notification](../management/notification-rules.md). Cette page décrit ce qui diffère dans Liberty.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 410" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nln-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nln-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nln-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nln-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="370" rx="14" fill="url(#nln-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Notifications</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Ce que les règles de notification de NomaUBL ont signalé, et ce que leurs actions ont fait.</text>
  <rect x="240" y="80" width="187" height="22" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <rect x="241" y="81" width="57" height="20" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="269.5" y="94.5" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Lecture</text>
  <line x1="299" y1="85" x2="299" y2="97" stroke="#334155" strokeWidth="1"/>
  <text x="328.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tableau</text>
  <line x1="358" y1="85" x2="358" y2="97" stroke="#334155" strokeWidth="1"/>
  <text x="392.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Graphique</text>
  <rect x="437" y="80" width="97" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="485.5" y="94.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Tout marquer lu</text>
  <rect x="820" y="82" width="140" height="18" rx="9.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="890.0" y="94.2" fill="#4ade80" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En direct (toutes les 60 s)</text>
  <rect x="240" y="112" width="53" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="266.5" y="124.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tous 24</text>
  <rect x="299" y="112" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="330.5" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non lue 5</text>
  <rect x="368" y="112" width="123" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="429.5" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Une action en échec 1</text>
  <rect x="497" y="112" width="93" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="543.5" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Échec d'envoi 7</text>
  <rect x="596" y="112" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="627.5" y="124.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Refusée 3</text>
  <rect x="240" y="140" width="300" height="230" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="158" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">AUJOURD'HUI</text>
  <rect x="248" y="166" width="284" height="44" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <circle cx="260" cy="182" r="3.5" fill="#4a9eff"/>
  <text x="270" y="185" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Facture 1042/RI/00001 — Échec d'envoi</text>
  <text x="270" y="200" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">09:12 · alerts-ar</text>
  <rect x="248" y="216" width="284" height="44" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <circle cx="260" cy="232" r="3.5" fill="#4a9eff"/>
  <text x="270" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Facture 1040/RM/00001 — Refusée</text>
  <text x="270" y="250" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">08:47 · alerts-ar</text>
  <text x="252" y="280" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HIER</text>
  <rect x="248" y="288" width="284" height="44" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="270" y="307" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Facture 1039/RI/00001 — Rejetée</text>
  <text x="270" y="322" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">18:03 · alerts-ar</text>
  <rect x="552" y="140" width="408" height="230" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="566" y="162" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">Facture 1042/RI/00001 — Échec d'envoi</text>
  <rect x="566" y="172" width="118" height="18" rx="9.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="625.0" y="184.2" fill="#f87171" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">9904 · Échec d'envoi</text>
  <rect x="690" y="172" width="63" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="721.5" y="184.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Pour tous</text>
  <text x="566" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="566" y="224" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">1042</text>
  <text x="696" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DCT</text>
  <text x="696" y="224" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">RI</text>
  <text x="826" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">KCO</text>
  <text x="826" y="224" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">00001</text>
  <text x="566" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÈGLE</text>
  <text x="566" y="256" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">alerts-ar</text>
  <text x="696" y="242" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">POUR</text>
  <text x="696" y="256" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">JSMITH</text>
  <text x="566" y="286" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE QU'ONT FAIT LES ACTIONS DE LA RÈGLE</text>
  <text x="566" y="304" fill="#4ade80" fontSize="9" fontFamily="system-ui, sans-serif">OK · Appel 1 — ticket créé</text>
  <rect x="566" y="330" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="619.5" y="344.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Ouvrir la facture</text>
  <rect x="681" y="330" width="67" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="714.5" y="344.5" fill="#f87171" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois vues</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lecture, tableau, graphique</text>
  <line x1="200" y1="97.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Groupées par jour</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">non lues signalées</text>
  <line x1="200" y1="177.0" x2="260" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ouverte = lue</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la ligne est marquée lue</text>
  <line x1="200" y1="317.0" x2="248" y2="238" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="1000" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Relue</text>
  <text x="1010" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">toutes les 60 secondes</text>
  <line x1="1000" y1="97.0" x2="960" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="1000" y="128" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="143" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pastilles</text>
  <text x="1010" y="156" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">non lues, échecs, statut</text>
  <line x1="1000" y1="145.0" x2="690" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Menu de la ligne</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvrir la facture, supprimer</text>
  <line x1="1000" y1="317.0" x2="780" y2="341" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nln-arrow)"/>
</svg>

---

## La boîte de notifications \{#inbox\}

**Au quotidien → Notifications** ouvre la boîte comme une messagerie (vue *Lecture*) : les notifications regroupées par jour, les plus récentes en premier, les non lues signalées ; celle qui est choisie se lit à côté de la liste. La liste se relit toutes les 60 secondes (*En direct*). Les vues *Tableau* et *Graphique* présentent les mêmes notifications sous forme de grille ou de graphique.

| Élément | Contenu |
|---|---|
| **Pastilles** | *Tous*, *Non lue*, *Une action en échec*, puis une pastille par statut, chacune avec son nombre. |
| **Une ligne** | L'objet, l'heure et la règle, le statut en pastille. |
| **La notification lue** | La facture (*DOC*, *DCT*, *KCO*), le *Motif*, l'*Action attendue*, *Notifiée le*, la *Règle*, *Pour* qui ; puis le *Message*, le *Message du statut* et **Ce qu'ont fait les actions de la règle** — chaque appel avec son issue. Des pastilles indiquent si elle est non lue, si une action a échoué et si elle était adressée à tous. |

Ouvrir une notification **la marque lue**. Son menu propose **Marquer lue**, **Ouvrir la facture** (quand elle en désigne une) et **Supprimer** — la notification est supprimée dans NomaUBL, après confirmation. **Tout marquer lu** traite toute la boîte.

La liste lit jusqu'à **2 000** notifications — la limite de lignes de l'écran, ou les *Lignes max* de la grille —, prises dans NomaUBL par 500 ; quand NomaUBL en conserve de plus anciennes, l'écran indique que la liste est tronquée.

### La boîte de qui \{#whose-inbox\}

NomaUBL tient une boîte par utilisateur NomaUBL. Quand l'[utilisateur représenté](./setup.md#acting-user) est en place, chaque utilisateur Liberty lit **sa propre** boîte et les notifications adressées à tous ; une notification adressée à tous qu'il lit ou supprime ne l'est que pour lui. Un utilisateur sans compte dans NomaUBL n'a pas de boîte : l'écran le signale, et la [synchronisation des utilisateurs](./setup.md#users-sync) lui en donne un. Un administrateur ou un super-utilisateur, dont les appels passent [par le compte de Liberty](./setup.md#as-liberty), lit la boîte de ce compte. Sans utilisateur représenté, tous les utilisateurs lisent la boîte du compte de Liberty, et *Supprimer* retire la notification pour tout le monde.

### Dans la cloche de Liberty \{#bell\}

La cloche de Liberty présente les notifications de NomaUBL **à côté de celles de Liberty**, la plus récente en tête, chacune marquée *NomaUBL* : son sujet, la première ligne de son message, la facture (`doc · dct · kco`) et ce qu'ont fait les actions de la règle — *1 action sur 2 en échec* en rouge. Un clic la marque lue dans NomaUBL et ouvre l'onglet de la facture ; **Tout marquer comme lu** marque aussi celles de NomaUBL ; le pied de la cloche mène à l'écran *Notifications*. Chaque utilisateur lit sa propre boîte NomaUBL, dans l'environnement choisi pour NomaUBL. Comment les avis d'une application rejoignent la cloche : [Notifications](../../liberty/nomaflow/notifications.md).

---

## Règles de notification \{#rules\}

**IT → Règles de notification** présente les règles à gauche, chacune avec ce qu'elle fait et son bilan — ses statuts, ses canaux (portail, e-mail, appels), le nombre de déclenchements, *dernier appel en échec* quand son dernier appel a échoué, *Active* ou *Inactive*. Quelques lettres dans *Trouver une règle, un statut…* filtrent la liste. Rien n'est sélectionné à l'ouverture : **+ Nouvelle règle**, ou le choix d'une règle, l'ouvre.

### La règle lue comme une phrase \{#sentence\}

La règle choisie se lit d'abord en **une phrase** — *QUAND une facture passe en 210 ou 213 pour tout motif, PRÉVENIR tout le monde dans le portail et par e-mail (PDF joint), PUIS appeler …* —, ce qui manque encore étant encadré en rouge. Sa *Description* et *Active* figurent au-dessus ; viennent ensuite quatre étapes, chacune résumée en quelques mots :

| Étape | Réglages |
|---|---|
| **Quand** | Les *Statuts* qui déclenchent la règle, les *Motifs* (aucun choisi : tout motif), les *Factures* : émises, reçues ou toutes. |
| **Qui** | Une carte par canal. *Dans le portail* : *Personne*, *Tout le monde*, *Un utilisateur* ou *Un rôle* — la cloche des utilisateurs de NomaUBL. *Par e-mail* : une adresse par ligne (aucune : l'e-mail de l'utilisateur ou du rôle choisi au-dessus), et *Joindre le PDF de la facture*. |
| **Message** | L'*Objet* et le *Texte* ; vides, le texte par défaut de NomaUBL s'applique et s'affiche. `{ }` insère un nom (`{doc}`, `{statusLabel}`…) à l'emplacement du curseur. |
| **Puis appeler** | Des appels dans l'ordre, chacun sur un connecteur API ou SQL de NomaUBL avec son point d'accès ou sa requête, ses paramètres remplis à partir des valeurs par défaut de la cible, et *En cas d'échec* : *Arrêter les appels suivants* ou *Continuer avec l'appel suivant*. Un appel lit la réponse d'un appel précédent par `{call.N.champ}`. |

Une règle peut ne prévenir personne et seulement appeler : ses appels s'exécutent dès qu'elle se déclenche. **Enregistrer** et **Annuler** figurent dans l'en-tête de la page ; quitter une règle modifiée demande une confirmation. **Copier** et **Supprimer** agissent sur la règle par son nom (lettres, chiffres, point, tiret et souligné, 80 au plus).

### Essayer une règle \{#try\}

À côté de la règle, **Essai** joue la règle **enregistrée** sur une vraie facture — *rien n'est envoyé*. Après le choix de la *Facture* et, si besoin, du statut *Comme si elle passait en*, la réponse indique si la règle **se déclenche** ou non et pourquoi, l'e-mail tel qu'il partirait (destinataires, objet, pièce jointe), les utilisateurs du portail qu'elle atteindrait et chaque appel avec les valeurs qu'il enverrait.

**Envoyer pour de vrai…** déclenche la règle sur cette facture, après confirmation : les e-mails partent et les appels sont effectués.

---

## Accès

La boîte de notifications et les avis de NomaUBL dans la cloche — lus et marqués lus — sont attribués aux rôles lecteur, opérateur et administrateur. La page *Règles de notification* est réservée au rôle administrateur — voir [Rôles](./setup.md#roles).

---

## Conseils & bonnes pratiques

- **Mettre en place l'utilisateur représenté avant d'ouvrir la boîte aux utilisateurs**, pour que chacun lise ses propres notifications.
- **Essayer une règle avant de l'activer.** L'essai porte sur la règle enregistrée : enregistrer, essayer sur une vraie facture, puis l'activer.
- **Utiliser les pastilles de la boîte** — *Non lue*, *Une action en échec* — pour traiter ce qui reste.
