---
title: Rôles
description: "Gérer les rôles de NomaUBL dans Paramétrage → Utilisateurs et sécurité → Sécurité → Rôles : cinq étapes — Accès (fonctions, pages, formulaires de saisie), Actions (seulement les actions cochées), Sociétés, Filtres de lignes, Membres —, Copier, Créer les rôles standard (operator, developer), les rôles prédéfinis de la facturation électronique et Lecteur – toutes applications, les actions proposées selon le rôle NomaUBL de l'utilisateur et les droits contrôlés par le serveur."
keywords: [NomaUBL, rôles, permissions, RBAC, F564254, droits sur les pages, liste d'actions, filtre de lignes, accès aux paramètres, lecture seule, sociétés, copier un rôle, rôles standard, rôles prédéfinis, lecteur, JD Edwards, SAP, NetSuite, ERP spécifique]
---

# Rôles

Les **rôles** de NomaUBL déterminent ce que chaque compte voit et peut faire. Accès : **Paramétrage → Utilisateurs et sécurité → Sécurité**, onglet **Rôles**. Chaque rôle regroupe :

- les **fonctions** et les **pages** qu'il atteint, et les **formulaires de saisie** de facture qu'il utilise ;
- les **actions** qu'il peut effectuer (renvoi, suppression, transmission d'un statut…) ;
- son **périmètre de données** — les sociétés auxquelles il est limité et d'éventuels **filtres de lignes** qui restreignent les lignes par valeur ;
- ses **membres**, les comptes qui le détiennent.

Les rôles s'appliquent à toute l'application et sont indépendants du système source — JD Edwards, SAP, NetSuite ou un ERP spécifique. Les rôles par défaut `admin` et `viewer` sont créés par **Initialiser la base** ([Base NomaUBL](../database-connectors/nomaubl.md#initialize)) ; `operator` et `developer` par [Créer les rôles standard](#standard-roles).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 560" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nlrole-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nlrole-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nlrole-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nlrole-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="18" width="760" height="514" rx="14" fill="url(#nlrole-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Sécurité</text>
  <rect x="240" y="62" width="115" height="24" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="271.5" y="77.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Comptes</text>
  <rect x="304" y="63" width="50" height="22" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="329.0" y="77.5" fill="#4a9eff" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rôles</text>
  <rect x="240" y="98" width="156" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="318.0" y="112.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Créer les rôles standard</text>
  <rect x="240" y="130" width="180" height="250" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <rect x="250" y="140" width="160" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="330.0" y="154.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <rect x="250" y="172" width="160" height="42" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="189" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">admin</text>
  <text x="260" y="204" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Accès complet</text>
  <rect x="250" y="222" width="160" height="42" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="239" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">developer</text>
  <text x="260" y="254" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Documents, XSL, traitement</text>
  <rect x="250" y="272" width="160" height="42" rx="6" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="260" y="289" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">operator</text>
  <text x="260" y="304" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Lit et agit sur les factures</text>
  <rect x="250" y="322" width="160" height="42" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <text x="260" y="339" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">viewer</text>
  <text x="260" y="354" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Lecture seule</text>
  <rect x="432" y="130" width="528" height="380" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="446" y="152" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">operator</text>
  <rect x="446.0" y="164" width="95.2" height="42" rx="7" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="454.0" y="180" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACCÈS</text>
  <text x="454.0" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">24 sur 47 pages</text>
  <rect x="547.2" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="555.2" y="180" fill="#4ade80" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ACTIONS</text>
  <text x="555.2" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">15 actions</text>
  <rect x="648.4" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="656.4" y="180" fill="#c084fc" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SOCIÉTÉS</text>
  <text x="656.4" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">toutes</text>
  <rect x="749.6" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="757.6" y="180" fill="#fb923c" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILTRES DE LIGNES</text>
  <text x="757.6" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">toutes les lignes</text>
  <rect x="850.8" y="164" width="95.2" height="42" rx="7" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1"/>
  <text x="858.8" y="180" fill="#4a9eff" fontSize="7.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MEMBRES</text>
  <text x="858.8" y="196" fill="#e2e8f0" fontSize="8.5" fontFamily="system-ui, sans-serif">2 compte(s)</text>
  <text x="446" y="226" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">À QUOI SERT LE RÔLE</text>
  <rect x="446" y="232" width="500" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="246.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Lit et agit sur les factures — renvoi, revue, statut, e-mail</text>
  <text x="446" y="272" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FONCTIONS</text>
  <rect x="446.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="454.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="471.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Accès aux paramètres</text>
  <rect x="571.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="579.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="596.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Lecture seule</text>
  <rect x="696.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="704.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="721.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Accès MCP</text>
  <rect x="821.0" y="280" width="119.0" height="28" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="829.0" y="289" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="846.0" y="298" fill="#cbd5e1" fontSize="8" fontFamily="system-ui, sans-serif">Agir pour un utilisateur</text>
  <text x="446" y="330" fill="#94a3b8" fontSize="8" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">PAGES (AUCUNE COCHÉE : TOUTES)</text>
  <text x="446" y="348" fill="#4a9eff" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">NAVIGATION  ·  14 sur 18 cochés  ·  Tous  Aucun</text>
  <rect x="446.0" y="356" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="454.0" y="366" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M456.5,371.5 L458.8,373.8 L462.8,369" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="471.0" y="375" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Synthèse</text>
  <rect x="612.7" y="356" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="620.6666666666666" y="366" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M623.1666666666666,371.5 L625.4666666666666,373.8 L629.4666666666666,369" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="637.6666666666666" y="375" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Exploitation</text>
  <rect x="779.3" y="356" width="160.7" height="30" rx="6" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <rect x="787.3333333333333" y="366" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="804.3333333333333" y="375" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Tableau de bord IT</text>
  <rect x="446.0" y="392" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="454.0" y="402" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M456.5,407.5 L458.8,409.8 L462.8,405" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="471.0" y="411" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">E-Invoicing</text>
  <rect x="612.7" y="392" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="620.6666666666666" y="402" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M623.1666666666666,407.5 L625.4666666666666,409.8 L629.4666666666666,405" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="637.6666666666666" y="411" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">E-Documents</text>
  <rect x="779.3" y="392" width="160.7" height="30" rx="6" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="787.3333333333333" y="402" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M789.8333333333333,407.5 L792.1333333333332,409.8 L796.1333333333332,405" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="804.3333333333333" y="411" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Statuts transmis</text>
  <text x="446" y="448" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">SYNCHRONISATION · TRAITEMENT · UBL · EXTRACTION · GESTION · DOCUMENTATION · FORMULAIRES …</text>
  <rect x="863" y="474" width="83" height="22" rx="5" fill="url(#nlrole-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="904.5" y="488.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="794" y="474" width="61" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="824.5" y="488.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="714" y="474" width="72" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="750.0" y="488.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Dupliquer</text>
  <rect x="634" y="474" width="72" height="22" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="670.0" y="488.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="20" y="98" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="113" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Créer les rôles standard</text>
  <text x="30" y="126" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">operator et developer</text>
  <line x1="200" y1="115.0" x2="240" y2="109" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les rôles</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le rôle choisi s'ouvre à côté</text>
  <line x1="200" y1="307.0" x2="250" y2="310" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="20" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">+ Nouveau</text>
  <text x="30" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un rôle à partir de rien</text>
  <line x1="200" y1="167.0" x2="250" y2="151" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Cinq étapes</text>
  <text x="1010" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">chacune résume ses droits</text>
  <line x1="1000" y1="177.0" x2="950" y2="185" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Fonctions</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">paramètres, lecture, MCP…</text>
  <line x1="1000" y1="297.0" x2="950" y2="294" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="370" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="385" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pages par groupe</text>
  <text x="1010" y="398" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">aucune cochée : toutes</text>
  <line x1="1000" y1="387.0" x2="950" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
  <rect x="1000" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <text x="1010" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">garde ce qui n'a pas changé</text>
  <line x1="1000" y1="487.0" x2="940" y2="485" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nlrole-arrow)"/>
</svg>

---

## Les rôles \{#roles-list\}

Les rôles sont listés à gauche, chacun avec son nom et son usage ; le rôle choisi s'ouvre à côté de la liste. **+ Nouveau** crée un rôle à partir de rien — son nom (**Rôle**) est alors libre, puis verrouillé une fois le rôle créé.

- **Copier**, dans le menu de la ligne d'un rôle, demande le **Nom du nouveau rôle** et, au besoin, **À quoi il sert (vide : celui du rôle, marqué copie)**, puis crée le rôle avec les mêmes droits — pages, fonctions, actions, sociétés, filtres de lignes, formulaires de saisie. Les pages et actions que NomaUBL ne connaît plus sont laissées de côté, et la réponse les cite ; un rôle dont toutes les pages ont été retirées n'est pas copié, puisque sans page il les atteindrait toutes.
- **Créer les rôles standard**, au-dessus de la liste, crée `operator` et `developer` quand l'environnement ne les a pas — voir [Les rôles standard](#standard-roles).
- **Supprimer**, en bas du rôle, le retire après confirmation — voir [Supprimer un rôle](#delete-a-role).

Un rôle s'ouvre en **cinq étapes**, chacune résumant ce qu'elle accorde : *Accès* (*n sur m pages*), *Actions* (*toutes les actions* ou leur nombre), *Sociétés*, *Filtres de lignes* (*toutes les lignes* sans filtre) et *Membres* (*n compte(s)*). **Enregistrer** écrit le rôle, **Annuler** abandonne les modifications, **Dupliquer** crée un nouveau rôle à partir de celui-ci. Un enregistrement part du rôle tel qu'il est enregistré : ce qui n'a pas été modifié — pages, actions, sociétés, filtres de lignes — est conservé.

---

## Étape — Accès

**Rôle**, **À quoi sert le rôle**, puis ce que le rôle atteint : ses fonctions, ses pages, ses formulaires de saisie.

### Fonctions \{#features\}

Quatre cartes à cocher, chacune avec son effet :

| Fonction | Aide | Effet |
|---|---|---|
| **Accès aux paramètres** | *Peut ouvrir la page Paramètres (modèles, connecteurs)* | Permet au rôle de modifier les paramètres, les comptes et les rôles de NomaUBL — contrôlé par le serveur ([Droits contrôlés par le serveur](#server-checks)). |
| **Lecture seule** | *Aucune modification, suppression ni renvoi, même sur les pages autorisées* | Les membres consultent l'application, mais toute action d'écriture est désactivée — l'étape *Actions* est entièrement ignorée. |
| **Accès MCP** | *Peut connecter Claude (Desktop, Code) à cette instance sous son compte* | Autorise le client Claude de l'utilisateur à appeler l'instance — voir [Claude (MCP)](../../application/claude-mcp.md). Aucun rôle ne l'a par défaut. |
| **Agir pour un utilisateur** | *Une application connectée avec ce rôle peut ouvrir la boîte de notifications d'un utilisateur nommé, avec un jeton signé* | Pour le compte avec lequel une application appelle l'API de NomaUBL : il peut désigner, sur n'importe quel appel, l'utilisateur pour qui il appelle, au moyen d'un jeton de courte durée signé avec le secret partagé avec NomaUBL (*Acting user secret*, [paramètres globaux](../system/global.md#authentication)). L'appel s'exécute alors avec les droits de cet utilisateur — ses pages, sociétés, filtres de lignes et actions —, comme sa propre session, et lit sa propre boîte de notifications ; une modification faite ainsi est journalisée avec les deux noms. Un jeton refusé reçoit la réponse *forbidden* (HTTP 403). Aucun rôle ne l'a par défaut ; le compte des écrans en a besoin — voir [Chaque appel au nom de l'utilisateur connecté](../../installation/application.md#acting-user). |

### Pages \{#allowed-pages\}

**Pages (aucune cochée : toutes)** présente un groupe par groupe du menu — *Navigation*, *Synchronisation*, *Traitement*, *UBL*, *Extraction*, *Gestion*, *Documentation* —, chaque page sous forme de carte avec ce qu'elle donne (*La liste des factures : détail, cycle de vie, PDF et UBL, et les actions sur une facture.*). Chaque groupe indique le nombre de pages cochées (*6 sur 18 cochés*) et propose **Tous** / **Aucun**.

#### Pages par groupe \{#allowed-pages-groups\}

| Groupe | Pages (identifiant) |
|---|---|
| **Navigation** | Synthèse (`synthese`), Exploitation (`dashboard`), Statistiques (`statistics`), Tableau de bord IT (`techdashboard`), E-Invoicing (`invoices`), E-Documents (`edocuments`), E-Reporting (`ereporting`), Statuts transmis (`cdarstatuses`), E-Annuaire (`edirectory`), Déclaration de TVA (`vatdeclaration`), Rapports (`reports`), Explorateur (`explorer`), Notifications (`notifications`), puis les cinq vues du **Diagnostic** : Erreurs d'intégration (`integrationerrors`), Journal des traitements (`processinglog`), Anomalies (`errors`), Journal serveur (`serverlog`), Utilisation de l'IA (`aiusage`). |
| **Synchronisation** | Récupérer Entrée (`fetchinput`), Récupérer les imports (`import`), Récupérer les statuts (`retrievestatuses`), Tâches planifiées (`scheduledjobs`). |
| **Traitement** | Traiter Document (`process`), Extraire & Traiter (`extractandprocess`), Traiter API (`processapi`). |
| **UBL** | Validation UBL (`validate`), Éditeur XSL (`xsleditor`), Visionneuse XML (`xmlviewer`), Défauts UBL (`ubldefaults`). |
| **Extraction** | Extraire depuis Archive (`extract`), Extraire FTP (`extractftp`), Extraire depuis BIP (`extractbip`, *propre à JD Edwards*). |
| **Gestion** | Documents (`documents`), Modèles PDF (`pdftemplates`), Actions (`actions`), Règles de notification (`notificationrules`), Dossiers surveillés (`watchfolders`), Versions fichiers (`fileversions`), Promotion (`promotion`). |
| **Documentation** | Notes de version (`releasenotes`), Historique des mises à jour (`upgradehistory`), Référentiel statuts (`statusreference`), Motifs (`reasoncodes`), Référence UBL (`ublreference`), Règles de gestion (`businessrules`, qui ouvre aussi les Schematrons), Développeur (`xref`), Référence API (`apireference`). |

#### Précisions et règles \{#allowed-pages-rules\}

- **Diagnostic** est une page à cinq vues : chaque vue est un droit distinct, et le menu affiche *Diagnostic* dès que l'une d'elles est accordée. Voir [Diagnostic](../../application/diagnostics/overview.md).
- **Statuts transmis** présente les statuts transmis à la plateforme sous forme de flux de statut de cycle de vie (CDAR) ; la mise à jour l'accorde à chaque rôle qui a E-Reporting. Les envoyer et les vérifier demande aussi l'action *Lancer les traitements* (`integration.run`).
- **Tâches planifiées** couvre toutes les tâches — interrogations, lots, rapports quotidiens, reprises automatiques, contrôles du cycle de vie, rétention. Lancer, suspendre ou enregistrer une tâche demande aussi l'action *Lancer les traitements* (`integration.run`). Voir [Tâches planifiées](../../sync/scheduled-jobs/overview.md).
- **Dossiers surveillés** accorde la configuration des dossiers ; leur planification se trouve dans *Tâches planifiées*.
- **Promotion** demande aussi la fonction *Accès aux paramètres*. Voir [Promotion](../../management/promotion.md).
- **Développeur** ouvre la [référence développeur](../../references/developer.md) : tables, clés de configuration, flux, impact, API.
- **Synthèse** et **Statistiques** sont des pages à part entière, contrôlées par le serveur et par les outils de l'assistant IA.
- **Règles de gestion** ouvre aussi les [Schematrons](../../references/schematrons.md).

Règles :

- **Aucune cochée = toutes les pages.** Un rôle sans restriction voit tout.
- Le rôle `admin` créé à l'initialisation reçoit toutes les pages ci-dessus. Sur une installation existante, **Initialiser la base** ajoute au rôle `admin` les pages qui lui manquent ; une page peut aussi être cochée à la main.

### Formulaires de saisie \{#entry-forms\}

Dès qu'un [formulaire de saisie](../entry-forms.md) existe, **Formulaires de saisie** les présente à cocher, et **Formulaire ouvert d'abord** choisit le formulaire sur lequel s'ouvre l'éditeur de factures. Un rôle sans formulaire garde l'éditeur complet.

---

## Étape — Actions

Ce que le rôle peut **faire** sur les pages qu'il atteint.

- **Seulement les actions cochées** désactivé *(par défaut)* : le rôle peut effectuer toutes les actions que ses pages permettent.
- **Seulement les actions cochées** activé : **Actions permises** présente les actions groupées par vue, chacune avec son effet ; seules celles cochées sont autorisées. Aucune action cochée revient à la *Lecture seule*.

La *Lecture seule*, sous Accès, bloque toutes les actions, quoi qu'il soit coché ici.

### Catalogue des actions \{#action-catalog\}

| Groupe | Action | Clé | Effet |
|---|---|---|---|
| **Factures** | Créer | `invoice.create` | Le bouton *Nouvelle facture* de la liste [E-Invoicing](../../application/invoices.md). |
| **Factures** | Modifier | `invoice.edit` | Met à jour les champs d'une facture depuis la fenêtre de la facture ou l'éditeur de factures. |
| **Factures** | Modifier l'UBL / changer le type | `invoice.edit-ubl` | Change le type de transaction d'une facture ou modifie son UBL enregistré sous forme de texte, depuis l'onglet UBL de la [fenêtre du document](../../application/edocuments.md#ubl-tab-actions) ; recherche ou saisit l'UUID plateforme d'une facture. Un rôle limité à une liste d'actions ne l'a pas tant qu'elle n'est pas cochée. |
| **Factures** | Marquer comme traitée | `invoice.review` | Marquer des factures en erreur comme traitées par le service client, ou retirer la marque — [liste et fenêtre des factures](../../application/invoices.md#mark-reviewed). |
| **Factures** | Supprimer | `invoice.delete` | Suppression définitive d'une facture et de tous ses enregistrements fils. |
| **Factures** | Supprimer un événement | `invoice.lifecycle-delete` | Retire un seul événement de statut de l'historique d'une facture ; l'en-tête se recale sur le dernier événement restant. |
| **Factures** | Renvoyer à la PA | `invoice.resend` | Soumet ou re-soumet une facture (ou un lot) à la Plateforme Agréée. |
| **Factures** | Transmettre un statut (PA) | `invoice.status.pa` | Transmet un statut à la plateforme sous forme de flux de statut de cycle de vie (CDAR) : *Encaissée* (212) sur une facture émise, les statuts de l'acheteur sur une facture reçue (fenêtre *Définir un statut*, cible plateforme). |
| **Factures** | Forcer un statut (base) | `invoice.status.db` | Met directement à jour un statut en base, sans passer par la PA — la réparation utilisée quand l'aller-retour avec la PA ne fonctionne plus. |
| **Factures** | Valider l'UBL | `invoice.validate` | Lance la validation XSD + Schematron sur l'UBL enregistré. |
| **Factures** | Télécharger l'UBL | `invoice.download` | Lecture de l'UBL XML brut — le bouton *Télécharger l'UBL* et la route `/xml`. |
| **Factures** | Actions prédéfinies | `invoice.preset-action` | Utilise les boutons prédéfinis par statut (Renvoyer sur 9904, …) des actions vendeur. |
| **Factures** | Actions personnalisées | `invoice.custom-action` | Utilise les boutons personnalisés définis dans [Actions](../../management/actions.md). |
| **Factures** | Envoyer le PDF par e-mail | `invoice.email` | Envoie le PDF produit par e-mail, et *Envoyer par e-mail* une facture émise à son acheteur avec son PDF lisible (fenêtre de la facture, E-Documents). |
| **Listes** | Partager des vues | `listview.share` | Partager ses [vues enregistrées](../../application/saved-views.md) avec tous les utilisateurs. Enregistrer des vues personnelles ne demande aucun droit. |
| **E-reporting** | Générer une déclaration | `ereporting.generate` | Produit une nouvelle déclaration depuis la fenêtre *Générer*. |
| **E-reporting** | Renvoyer une déclaration | `ereporting.resend` | Renvoie à la plateforme une déclaration existante. |
| **Traitements d'intégration** | Lancer les traitements | `integration.run` | Lance à la main l'import, la récupération des statuts et les autres tâches ; envoie et vérifie les statuts transmis ; le contrôle des UUID plateforme ; les routes de traitement (traitement, validation, extraction BI Publisher…). |

:::info
La fenêtre d'une facture présente parties, lignes, récapitulatif de TVA et notes à partir de l'UBL enregistré, **ouvert en lecture** (toujours soumis aux filtres de lignes et à la visibilité des pages). Seul le bouton *Télécharger l'UBL* est soumis à `invoice.download` — un rôle en lecture consulte donc la facture sans pouvoir en extraire le XML brut.
:::

### Les actions suivent le rôle NomaUBL de l'utilisateur \{#nomaubl-rights\}

Les écrans demandent à NomaUBL, au nom de l'utilisateur connecté, quelles actions son rôle NomaUBL accorde, et gardent la réponse une minute. Sur les écrans **E-Invoicing**, **E-Documents** (et l'UBL d'un document), **E-reporting**, **Statuts transmis** et **Tâches planifiées**, sous **Intégrité**, ainsi que dans la fenêtre d'une facture, une action n'est proposée que si les deux l'autorisent : l'entrée de menu que son rôle ouvre, et son rôle NomaUBL par la clé de l'action. *Nouvelle facture* n'apparaît qu'avec `invoice.create`.

Un rôle NomaUBL en lecture seule n'accorde aucune action ; un NomaUBL sans authentification les accorde toutes. Quand NomaUBL ne peut pas répondre, ces actions sont masquées.

---

## Étape — Sociétés

**Sociétés (aucune : toutes)** : les codes société (`KCO`) auxquels le rôle est limité.

- **Aucune = toutes les sociétés.** Laisser la liste vide donne au rôle toutes les sociétés de la base.
- Choisir ne serait-ce qu'une société limite le rôle aux sociétés choisies.

---

## Étape — Filtres de lignes \{#row-filters\}

Une restriction plus fine : sur un champ, le rôle est limité à une ou plusieurs **valeurs exactes** — typiquement un client externe qui ne voit que les factures émises pour sa propre clé alpha (`UHALKY`). Chaque filtre est une ligne, ajoutée, modifiée ou supprimée dans sa fiche :

| Champ | Description |
|---|---|
| **Filtré sur** | Le champ : d'abord les clés de toutes les tables (*Numéro de document*, *Type de document*, *Société*), puis les colonnes de NomaUBL, chacune suivie de sa portée — le document (F564230, toutes les tables liées), la facture (F564231), les constats de validation (F564236), le journal des traitements, l'e-reporting. |
| **Valeurs (l'une suffit)** | Une ou plusieurs valeurs ; une ligne passe quand elle porte l'une d'elles. |

### Règles de combinaison

| Cas | Combiné en |
|---|---|
| Plusieurs **valeurs** sur le **même champ** | `OU` — le rôle voit les lignes qui correspondent à **au moins une** des valeurs. |
| Plusieurs **filtres** sur des champs différents | `ET` — le rôle voit uniquement les lignes qui satisfont **chaque** filtre. |
| **Sociétés** + filtres de lignes | `ET` — les deux doivent être satisfaits. |

### Où s'appliquent les filtres

Un filtre de lignes n'est **pas** un simple masquage à l'écran : il est appliqué partout où une ligne interdite pourrait apparaître.

- **Chaque liste qui possède le champ**, sous le nom que cette liste lui donne (client, code activité, travail, numéro UBL, statut…). Une liste sans ce champ ignore le filtre : un rôle limité à la sévérité `FATAL` garde ses factures, ses documents et ses tableaux de bord, et ne voit que les constats bloquants.
- Les **tableaux de bord** — Synthèse, Exploitation, Statistiques, comptages par statut — et la fenêtre **E-Documents**, qui s'ouvre selon les mêmes règles que sa liste.
- Les **routes par ligne** — cycle de vie, lignes, téléchargement XML, rendu PDF, transmission de statut, suppression, renvoi, e-mail.
- Le **PDF produit** — une ligne interdite ne peut même pas être transformée en PDF.

Les lignes interdites renvoient la même réponse **« non trouvé »** que des données réellement absentes, pour qu'un appel ne permette pas de sonder l'existence de factures qu'un rôle n'a pas le droit de connaître.

---

## Étape — Membres

Les comptes qui ont le rôle : **Identifiant**, **Nom complet**, **Actif**. En lecture seule — le rôle d'un compte se change dans [Utilisateurs](./users.md).

---

## Les rôles standard \{#standard-roles\}

NomaUBL est livré avec deux rôles, `admin` et `viewer`. **Créer les rôles standard** ajoute `operator` et `developer` quand l'environnement choisi ne les a pas, avec une simulation si besoin (*Dire seulement ce qui serait fait*) ; la [synchronisation des utilisateurs](./users.md#users-sync) fait de même avant de les attribuer. Un rôle existant n'est jamais modifié, `admin` et `viewer` compris.

| Rôle NomaUBL | Reprend | Donne |
|---|---|---|
| `operator` | *Opérateur de la facturation électronique* | Les tableaux de bord, les factures, les e-documents, l'e-reporting, la déclaration de TVA, l'e-annuaire, les notifications, le rapport d'audit, le diagnostic et la documentation de la facturation électronique ; toutes les actions sur les factures, sauf la suppression d'une facture, la suppression d'un événement du cycle de vie et la modification brute de l'UBL. Aucun paramétrage. |
| `developer` | *Développeur de la facturation électronique* | Les documents, l'éditeur XSL, les valeurs UBL par défaut, les modèles PDF, le traitement et l'extraction, les e-documents, le diagnostic et la documentation, avec l'action `integration.run` que NomaUBL demande sur ses routes de traitement (traitement, validation, extraction BI Publisher…). Aucune action sur les factures, aucun paramétrage. |

Les deux couvrent toutes les sociétés. Leur définition est un paramètre de la tâche de synchronisation des utilisateurs (`define_role_operator`, `define_role_developer` ; un `define_role_<nom>` définit un rôle propre à l'installation), modifié dans **Nomaflow → Tâches → Utilisateurs Liberty vers NomaUBL**. Un rôle `developer` créé auparavant dans un environnement garde ce qu'il avait : y ajouter `integration.run` à la main.

---

## Rôles prédéfinis \{#predefined-roles\}

Les menus, écrans et pages sont donnés par les rôles de Liberty Next. Quatre rôles prédéfinis accompagnent NomaUBL, et un cinquième lit toutes les applications ; les ajouter sous **Liberty Next → Administrer → Accès → Rôles → Ajouter un rôle prédéfini…** (voir [Rôles prédéfinis](../../../liberty/framework/build/secure/roles-and-permissions.md#predefined)), puis les attribuer aux utilisateurs.

| Rôle | Ce qu'il donne | Rôle NomaUBL (correspondance) |
|---|---|---|
| **Lecteur de la facturation électronique** | Les tableaux de bord, les factures et les documents, une facture en entier, la déclaration de TVA, l'e-reporting, les statuts transmis, le rapport d'audit, l'e-annuaire, l'Explorateur de données, les notifications (lues et marquées lues, dans la cloche aussi), les notes de version et les références de la facturation électronique ; les données de référence et les modèles de facture, en lecture. Ne modifie rien ; pas le tableau de bord IT. | `viewer` |
| **Opérateur de la facturation électronique** | Ce que lit le lecteur, et les actions sur une facture ou une sélection : renvoi, retraitement, revue, statut, correction de l'acheteur, e-mail, actions de NomaUBL ; les statuts transmis ; les factures établies à partir des données de référence, ses propres modèles de facture, l'envoi des factures à l'ERP. | `operator` |
| **Administrateur de la facturation électronique** | Tout ce que propose le menu de NomaUBL : le tableau de bord IT et ses reprises, les tâches, les éditeurs du paramétrage, les paramètres, la sécurité et la synchronisation des utilisateurs, la suppression d'une facture ; l'éditeur de factures, les données de référence, les modèles de facture et les intégrations ERP, en modification. | `admin` |
| **Développeur de la facturation électronique** | La façon dont les documents deviennent des factures : l'éditeur de documents, l'éditeur XSL, les valeurs UBL par défaut, PDF vers XML, les modèles PDF, les pages du *Traitement* pour les essayer, les e-documents, le diagnostic et la documentation. Ni *Actions*, ni *Versions des fichiers*, ni *Promotion*, ni *Sécurité*, ni *Paramètres*. | `developer` |
| **Lecteur – toutes applications** | Tous les écrans, pages et tableaux de bord de toutes les applications et l'Explorateur de données, en lecture ; le lancement des rapports. Ne modifie rien : aucun statut demandé à la plateforme, aucune tâche lancée hormis les rapports. | `viewer` (son rôle par défaut) |

Un rôle qui reçoit une page **en lecture** obtient ce qui, sur cette page, ne fait que lire — l'UBL converti, la recherche d'un UUID plateforme, le XML d'une déclaration, le téléchargement d'une version de fichier, le fichier du rapport d'audit, l'exécution d'un contrôle d'intégrité, les aperçus, un essai de connexion, ses propres notifications —, et rien de ce qui modifie. Un utilisateur voit une entrée de menu quand son rôle l'ouvre ; une action lui est proposée quand son rôle NomaUBL l'accorde aussi ([plus haut](#nomaubl-rights)). La [synchronisation des utilisateurs](./users.md#users-sync) donne à chacun le rôle NomaUBL qui correspond à ses rôles.

---

## Droits contrôlés par le serveur \{#server-checks\}

Les droits ne se limitent pas à ce qu'affichent les écrans : le serveur les contrôle à chaque modification, quel que soit le client qui l'envoie. Quand la connexion est désactivée, aucun contrôle n'a lieu.

### Comptes, rôles et base

Créer, modifier ou supprimer un [compte utilisateur](./users.md) ou un rôle, et lancer **Initialiser la base**, demandent la fonction *Accès aux paramètres*. Chaque utilisateur peut toujours enregistrer son propre nom complet et son e-mail depuis sa fenêtre de profil.

Un rôle créé avec une page ou une action que NomaUBL ne connaît pas est refusé (HTTP 400), la réponse citant les identifiants inconnus. Un rôle modifié plus tard garde les identifiants qu'il porte : un rôle ancien reste ainsi modifiable.

### Factures et documents \{#invoice-checks\}

Chaque action sur une facture ou un document contrôle sa clé du [catalogue des actions](#action-catalog) **avant** de rechercher la facture : un utilisateur sans le droit reçoit le même refus, que la facture existe ou non. Un refus porte le code `forbidden` et la clé du droit manquant.

- **Enregistrer une facture** demande *Modifier* (`invoice.edit`) pour une facture existante, qui doit en plus être visible du rôle, et *Créer* (`invoice.create`) ou *Modifier* pour une nouvelle. Un compte en lecture seule ne peut pas enregistrer de facture.
- **Télécharger le fichier converti** d'un document demande *Télécharger l'UBL* (`invoice.download`).
- Un rôle sans liste d'actions (comme `admin`) peut tout faire ; un rôle limité à une liste doit comprendre les actions dont ses utilisateurs ont besoin.

### Les droits effectifs d'un utilisateur \{#auth-me\}

`GET /api/auth/me` renvoie l'utilisateur de la requête — avec son rôle, ses pages, ses sociétés et les actions qu'il peut réellement faire — et `via`, le compte d'application par lequel l'appel est passé quand une application agit pour lui (vide pour un appel direct). C'est ainsi que les écrans ne proposent à chaque utilisateur que les actions que son rôle accorde. Voir la [référence de l'API](/nomaubl/api-reference/).

### Paramètres

Modifier des paramètres demande la fonction *Accès aux paramètres*, ou la page qui modifie ce type de paramètres :

| Paramètres | Page qui autorise aussi la modification |
|---|---|
| Paramétrage des documents | *Documents* ou *Traiter Document* |
| Modèles PDF, et modèle PDF par défaut | *Modèles PDF* |
| Règles de notification | *Règles de notification* |
| Rapports quotidiens, reprises automatiques, contrôles du cycle de vie, lots | *Tâches planifiées* |
| Dossiers surveillés | *Dossiers surveillés* |
| Liaisons d'actions et actions personnalisées | *Actions* |
| Tout le reste | — (*Accès aux paramètres* uniquement) |

L'essai d'une règle de notification ou d'un rapport quotidien procède à un envoi réel : il demande *Règles de notification* (pour une règle) ou *Tâches planifiées* (pour un rapport), ou bien *Accès aux paramètres*. Le contenu admis à l'enregistrement est décrit dans [Contrôles à l'enregistrement](../settings-overview.md#save-checks).

### Fichiers du serveur

Les écrans n'accèdent qu'aux dossiers propres à l'environnement et à ceux que ses paramètres désignent ; un fichier caché (nom commençant par un point, comme la clé maître) et tout chemin contenant `..` sont refusés. La lecture reste ouverte à tout utilisateur connecté dans ces dossiers ; avec *Accès aux paramètres*, il reste possible de parcourir n'importe quel dossier du serveur pour en choisir un dans un éditeur de paramètres. L'écriture n'accepte que des feuilles de style et des fichiers de données — `xml`, `xsl`, `xslt`, `sch`, `json`, `txt`, `csv` — et demande *Accès aux paramètres* ou la page concernée :

| Opération | Page qui l'autorise |
|---|---|
| Enregistrer une feuille de style ou un fichier XML | *Éditeur XSL*, *Visionneuse XML* ou *Défauts UBL* |
| Copier un fichier (*New Transform*) | *Éditeur XSL* |
| Déposer un fichier à traiter | *Traiter Document* ou *Validation UBL* |
| Déposer ou restaurer une version, exporter ou importer un paquet | *Versions fichiers* |

---

---

## Stockage des droits

Chaque droit est une ligne dans `F564254`. La structure :

```text
F564254
  PMROLE       — nom du rôle (FK vers F564251.RLNAME)
  PMCRAPPID    — type de droit : 'page' / 'company' / 'feature' / 'action'
                              / 'row-filter'
  PMCRAPPVAL   — valeur, encodée par type :
                   page             → identifiant de page  (ex. 'invoices')
                   company          → code KCO             (ex. '00001')
                   feature          → option               ('settings', 'readonly', 'actions-whitelist')
                   action           → clé d'action         (ex. 'invoice.delete')
                   row-filter       → 'colonne=valeur'     (ex. 'UHALKY=123456')
  PMENABL      — '1' activé / '0' désactivé (utilisé lors du bootstrap spécifique au dialecte)
```

Les filtres de lignes sont enregistrés sous forme de chaînes `colonne=valeur` — une ligne par paire `(colonne, valeur)`. L'étape *Filtres de lignes* les présente un filtre par champ, ses valeurs regroupées.

Ajouter une nouvelle dimension de droits revient à un INSERT dans cette même table — pas de changement DDL.

Relancer *Initialiser la base* est sans risque : après la suppression de `F564254`, l'initialisation recrée les droits par défaut des rôles `admin` et `viewer` sans toucher aux lignes des rôles. Son journal indique le nombre de droits insérés.

---

---

## Supprimer un rôle \{#delete-a-role\}

**Supprimer**, en bas d'un rôle, demande une confirmation, puis retire le rôle et toutes ses lignes de droits dans `F564254`. Les comptes qui l'avaient gardent leur compte mais perdent toutes leurs permissions jusqu'à ce qu'un autre rôle leur soit donné : vérifier d'abord son étape *Membres*.

---

## Accès

**Paramétrage → Utilisateurs et sécurité → Sécurité** et *Créer les rôles standard* sont donnés par le rôle *Administrateur de la facturation électronique*. Côté NomaUBL, créer, modifier et supprimer des rôles demande la fonction *Accès aux paramètres* : les appels de la page Sécurité sont toujours faits au nom du compte de l'application, qui la détient.

---

## Conseils & bonnes pratiques

- **Créer un rôle par profil métier, pas par personne.** `operator`, `auditor`, `customer_<nom>` se maintiennent plus facilement que des rôles individuels.
- **Garder les rôles prédéfinis proches de la correspondance des rôles.** Le rôle NomaUBL d'un utilisateur suit alors le rôle qui lui est donné, et les actions proposées correspondent au menu qu'il voit.
- **Accorder *Accès aux paramètres* avec parcimonie** — à un petit groupe d'administration.
- **Associer *Lecture seule* et *Seulement les actions cochées* désactivé** pour les comptes d'audit : les deux protections se renforcent.
- **Utiliser les sociétés pour séparer les sociétés.** Laisser la liste vide donne au rôle toutes les sociétés.
- **Filtres de lignes d'abord, actions ensuite** pour un utilisateur externe. Le filtre masque ce que l'utilisateur ne doit pas voir ; les actions règlent ce qu'il peut faire de ce qu'il voit.
- **Un rôle voit le tableau de bord Exploitation en entier ou pas du tout.** Pour limiter une équipe aux chiffres métier, accorder la Synthèse et les Statistiques sans Exploitation.
- **Copier plutôt que reconstruire.** Partir d'un rôle existant en changeant un ou deux droits est plus rapide — et plus fidèle à l'intention du rôle d'origine.
- **Relancer *Initialiser la base*** si les droits par défaut de `admin` ou `viewer` manquent : ils sont recréés sans toucher aux autres rôles.
