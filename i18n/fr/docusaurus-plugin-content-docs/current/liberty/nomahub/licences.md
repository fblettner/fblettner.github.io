---
title: Licences
description: "NomaHub → Licences : les clés de licence prises dans NomaLMS à la demande — réponse de NomaLMS, enrôlement du serveur par un code à usage unique, droits du serveur avec versions installées et dernières versions, Récupérer et appliquer pour la clé de Liberty et celle de chaque environnement NomaUBL, commandes de mise à jour à saisir sur l'hôte."
keywords: [NomaHub, licence, NomaLMS, enrôler, code à usage unique, Récupérer et appliquer, Liberty, NomaUBL, mise à jour, nomalms upgrade]
---

# Licences

**NomaHub → Licences** prend les clés de licence dans **NomaLMS**, le portail des licences, à la demande de l'exploitant : la clé de Liberty et celle de chaque environnement NomaUBL attaché à Liberty. La saisie d'une clé dans les paramètres reste la règle ; rien n'est récupéré sans demande. La page compare aussi, pour chaque produit, la version installée à la dernière publiée par NomaLMS, et indique la commande à saisir sur l'hôte pour la mise à jour.

Aucune clé ni aucun jeton n'arrive jusqu'à la page : elle n'affiche que des états et des dates.

---

## Vue d'ensemble

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhlic-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhlic-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhlic-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhlic-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="430" rx="14" fill="url(#nhlic-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Licences</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les clés de licence prises dans NomaLMS à la demande : celle de Liberty et celle de chaque environnement NomaUBL.</text>
  <text x="960" y="46" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">↻  Mis à jour à 10:12</text>
  <rect x="240" y="74" width="720" height="62" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="92" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">NOMALMS</text>
  <rect x="888" y="81" width="60" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="918.0" y="92.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Répond</text>
  <text x="252" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADRESSE</text>
  <text x="252" y="122" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">https://nomalms.nomana-it.fr</text>
  <text x="472" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="472" y="122" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="692" y="108" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVEUR</text>
  <text x="692" y="122" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">srv-a</text>
  <text x="852" y="122" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Enrôler à nouveau</text>
  <rect x="240" y="144" width="720" height="98" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="162" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CE À QUOI CE SERVEUR A DROIT</text>
  <rect x="252" y="170" width="696" height="18" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="182.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PRODUIT</text>
  <text x="462" y="182.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LICENCE</text>
  <text x="542" y="182.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXPIRE LE</text>
  <text x="642" y="182.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">INSTALLÉE</text>
  <text x="742" y="182.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DERNIÈRE</text>
  <text x="842" y="182.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="252" y="192" width="696" height="20" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="205.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Liberty Applications</text>
  <rect x="462" y="194.0" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="485.0" y="205.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valide</text>
  <text x="542" y="205.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">31/12/2027</text>
  <text x="642" y="205.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0.1.52</text>
  <text x="742" y="205.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">0.1.52</text>
  <rect x="842" y="194.0" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="865.0" y="205.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">À jour</text>
  <rect x="252" y="216" width="696" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="229.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <rect x="462" y="218.0" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="485.0" y="229.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valide</text>
  <text x="542" y="229.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">31/12/2027</text>
  <text x="642" y="229.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.01.1</text>
  <text x="742" y="229.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.02.1</text>
  <rect x="842" y="218.0" width="122" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="903.0" y="229.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Mise à jour disponible</text>
  <rect x="240" y="250" width="720" height="56" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="268" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LIBERTY</text>
  <rect x="898" y="257" width="50" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="923.0" y="268.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valide</text>
  <text x="252" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXPIRE LE</text>
  <text x="252" y="298" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">31/12/2027</text>
  <text x="422" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CLIENT</text>
  <text x="422" y="298" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">ACME</text>
  <text x="592" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FORMULE</text>
  <text x="592" y="298" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">full</text>
  <rect x="818" y="278" width="130" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="883.0" y="291.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Récupérer et appliquer</text>
  <rect x="240" y="314" width="720" height="124" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="332" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ENVIRONNEMENTS NOMAUBL · 3</text>
  <rect x="252" y="340" width="696" height="18" rx="6" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="352.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONNEMENT</text>
  <text x="382" y="352.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <text x="482" y="352.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">VERSION</text>
  <text x="602" y="352.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LICENCE</text>
  <text x="722" y="352.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">EXPIRE LE</text>
  <text x="822" y="352.0" fill="#cbd5e1" fontSize="8.5" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif"></text>
  <rect x="252" y="362" width="696" height="20" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="375.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">prod</text>
  <rect x="382" y="364.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="407.5" y="375.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Démarré</text>
  <text x="482" y="375.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.02.1</text>
  <rect x="602" y="364.0" width="65" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="634.5" y="375.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Renseignée</text>
  <text x="722" y="375.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="822" y="375.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Récupérer et appliquer</text>
  <rect x="252" y="386" width="696" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="399.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">test</text>
  <rect x="382" y="388.0" width="51" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="407.5" y="399.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Démarré</text>
  <text x="482" y="399.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.02.1</text>
  <rect x="602" y="388.0" width="46" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="625.0" y="399.2" fill="#4ade80" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Valide</text>
  <text x="722" y="399.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">31/12/2027</text>
  <text x="822" y="399.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Récupérer et appliquer</text>
  <rect x="252" y="410" width="696" height="20" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="262" y="423.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">train</text>
  <rect x="382" y="412.0" width="46" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="405.0" y="423.2" fill="#94a3b8" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêté</text>
  <text x="482" y="423.5" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">2026.12.01.1</text>
  <rect x="602" y="412.0" width="70" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="637.0" y="423.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Non attaché</text>
  <text x="722" y="423.5" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">—</text>
  <text x="822" y="423.5" fill="#4a9eff" fontSize="8.5" fontFamily="system-ui, sans-serif">Attacher</text>
  <rect x="20" y="80" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">NomaLMS répond ?</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">client, serveur, ou pourquoi</text>
  <line x1="200" y1="97.0" x2="252" y2="92" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhlic-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Les droits du serveur</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">installée face à la dernière</text>
  <line x1="200" y1="207.0" x2="252" y2="200" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhlic-arrow)"/>
  <rect x="20" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Chaque environnement</text>
  <text x="30" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sa clé, une fois attaché</text>
  <line x1="200" y1="377.0" x2="252" y2="380" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhlic-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mise à jour disponible</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la commande sur l'hôte</text>
  <line x1="1000" y1="137.0" x2="920" y2="228" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhlic-arrow)"/>
  <rect x="1000" y="270" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="285" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Récupérer et appliquer</text>
  <text x="1010" y="298" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">vérifiée, puis en service</text>
  <line x1="1000" y1="287.0" x2="948" y2="288" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhlic-arrow)"/>
  <rect x="1000" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Non attaché</text>
  <text x="1010" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Attacher ouvre l'environnement</text>
  <line x1="1000" y1="397.0" x2="920" y2="412" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhlic-arrow)"/>
</svg>

---

## NomaLMS \{#nomalms\}

Le premier panneau indique si NomaLMS répond, avec son **Adresse**, et — s'il répond — le **Client** et le **Serveur** sous lesquels il connaît ce serveur. Sinon, son état en donne la raison :

| État | Signification |
|---|---|
| **Non enrôlé** | Ce serveur n'a pas de jeton connu de NomaLMS : l'enrôler avec un code à usage unique du portail. |
| **Refusé** | NomaLMS refuse ce serveur : il a été révoqué dans le portail, ou sa licence est expirée ou révoquée. |
| **Aucune licence** | NomaLMS n'a rien pour ce serveur. |
| **Injoignable** | NomaLMS ne répond pas. Une clé saisie dans les paramètres continue de fonctionner. |

### Enrôler ce serveur \{#enrol\}

**Enrôler ce serveur** (ou **Enrôler à nouveau**) demande :

| Champ | Contenu |
|---|---|
| **Code à usage unique** | Créé dans le portail NomaLMS, sous *Repository access › Add a server*. Il sert une fois, pendant 24 heures. |
| **Adresse de NomaLMS** | À changer seulement si le NomaLMS du client n'est pas celui par défaut. |

**Enrôler** échange le code contre le jeton du serveur, conservé chiffré dans Liberty (le pool `nomalms`) et jamais affiché ; le code lui-même n'est pas conservé. La page indique ensuite le nom et le client sous lesquels le serveur est enrôlé.

---

## Ce à quoi ce serveur a droit \{#entitled\}

Quand NomaLMS répond, une ligne par produit auquel le serveur a droit :

| Colonne | Contenu |
|---|---|
| **Produit** | Son libellé et son code (`liberty-apps`, `nomaubl`). |
| **Licence** | *Valide* ou *Non valide*. |
| **Expire le** | La date de fin de la licence. |
| **Installée** | La version installée : celle des applications sur ce serveur ; celle de NomaUBL sur chaque serveur des hubs (le détail au survol). |
| **Dernière** | La dernière version publiée par NomaLMS. |
| *(état)* | *À jour*, ou *Mise à jour disponible*. |

Pour un produit qui a une mise à jour disponible, le panneau affiche la commande à saisir **sur l'hôte** — une mise à jour ne se lance jamais depuis la page :

| Produit | Commandes |
|---|---|
| NomaUBL | `nomalms upgrade nomaubl --apply` |
| Applications de Liberty | `nomalms upgrade liberty-apps`, puis la commande propre à Liberty — celle de Docker ou celle de Python, selon l'installation du serveur (voir [Mise à jour](../installation/upgrading.md#apps)). |

---

## Liberty \{#liberty\}

Le panneau **Liberty** indique l'état de la clé en service — *Valide*, *Expirée*, *Aucune clé*, *Non valide* — avec sa date d'expiration (**Expire le**), le **Client** et la **Formule**. **Récupérer et appliquer** lit la clé de Liberty dans NomaLMS, la vérifie hors ligne et la met en service, exactement comme une clé saisie dans les paramètres ; elle remplace la clé en place, après confirmation. Recharger ensuite la page pour voir ce qu'ouvre la nouvelle clé. Les autres façons de poser la clé et sa vérification : [Clé de licence](../framework/build/secure/license-key.md).

---

## Environnements NomaUBL \{#nomaubl\}

Une ligne par environnement des hubs : **Environnement**, **Serveur** (avec plusieurs serveurs), **État**, **Version** (avec *Mise à jour disponible* quand elle est en retard), **Licence** et **Expire le**.

- Un environnement **attaché** à Liberty affiche l'état de sa clé — *Renseignée* quand NomaUBL détient une clé qu'il ne montre pas — et propose **Récupérer et appliquer** : la clé NomaUBL est lue dans NomaLMS, vérifiée, puis écrite dans l'environnement, à la place de sa clé, après confirmation.
- Un environnement **non attaché** affiche *Non attaché* et **Attacher**, qui l'ouvre sur la [page NomaUBL](./nomaubl-environments.md#attach) : il ne peut pas recevoir sa clé d'ici tant qu'il n'est pas attaché.

Quand l'application NomaUBL ne fait pas partie de l'installation, le panneau indique que ses environnements ne peuvent pas recevoir de clé d'ici.

---

## Accès \{#access\}

| Action | Qui |
|---|---|
| Consultation de la page, **Récupérer et appliquer** pour un environnement NomaUBL | Le rôle **Administrateur des installations**. |
| **Récupérer et appliquer** pour Liberty, **Enrôler ce serveur** | Un **superutilisateur**. |

Le jeton et les clés sont conservés chiffrés : une installation sans clé maître (`LIBERTY_MASTER_KEY`) ne peut pas les conserver, et la page le signale — voir [La clé maître](../framework/configuration/encryption-secrets.md#master-key).

---

## Conseils & bonnes pratiques \{#tips\}

- **Enrôler une seule fois chaque serveur** : le jeton reste valable jusqu'à sa révocation dans le portail ; **Enrôler à nouveau** seulement après une révocation.
- **Attacher chaque environnement NomaUBL** qui doit recevoir sa clé d'ici — un environnement non attaché garde la clé saisie dans ses propres paramètres.
- **Copier les commandes de mise à jour depuis la page** plutôt que de mémoire : elles suivent le mode d'installation du serveur.

---

## Voir aussi

- [NomaHub](./overview.md)
- [Clé de licence](../framework/build/secure/license-key.md)
- [Mise à jour](../installation/upgrading.md)
