---
title: Environnements NomaUBL
description: "NomaHub → NomaUBL : les environnements NomaUBL qu'un hub fait fonctionner derrière une seule adresse — état, adresse, port ; Démarrer, Arrêter, Redémarrer, Mettre à jour ; réglages de démarrage (avec le hub, mémoire, options Java, port propre, principal de sa grappe) ; journal ; Nouvel environnement (base, licence, mémoire) et attachement d'un environnement à l'application NomaUBL de Liberty."
keywords: [NomaHub, NomaUBL, hub, environnement, démarrage, arrêt, redémarrage, mise à jour, réglages de démarrage, journal, nouvel environnement, attacher, secret d'utilisateur représenté, Liberty]
---

# Environnements NomaUBL

**NomaHub → NomaUBL** présente les environnements NomaUBL du hub choisi — chacun avec son processus, ses utilisateurs, sa licence et sa base, tous derrière l'adresse du hub. D'ici, un environnement est créé, démarré, arrêté, redémarré et mis à jour, ses réglages de démarrage modifiés et son journal consulté ; il est aussi **attaché** à Liberty : l'application NomaUBL le propose alors à ses utilisateurs.

Présentation de NomaUBL et usage d'un environnement par ses utilisateurs : voir [NomaUBL](../../nomaubl/getting-started.md) et [Environnements](../../nomaubl/installation/application.md#environments).

---

## Vue d'ensemble

<svg viewBox="0 0 1200 440" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nhenv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nhenv-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nhenv-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nhenv-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="400" rx="14" fill="url(#nhenv-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">NomaUBL</text>
  <text x="240" y="62" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les environnements NomaUBL du hub, derrière une seule adresse.</text>
  <rect x="656.8" y="32" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="687.8" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Serveurs</text>
  <rect x="724.8" y="32" width="132" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="790.8" y="46.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Nouvel environnement</text>
  <text x="960" y="47" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">↻ Mis à jour à 10:12</text>
  <rect x="240" y="76" width="190" height="140" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="94" fill="#94a3b8" fontSize="8.5" fontWeight="700" fontFamily="system-ui, sans-serif">Hub · https://srv-a:8100</text>
  <rect x="248" y="102" width="174" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="115" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">prod</text>
  <text x="258" y="127" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">/prod/ · dans Liberty</text>
  <rect x="360" y="109" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="384.5" y="119.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <rect x="248" y="136" width="174" height="30" rx="6" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="258" y="149" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">test</text>
  <text x="258" y="161" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">/test/</text>
  <rect x="360" y="143" width="49" height="15" rx="7.5" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="384.5" y="153.7" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">démarré</text>
  <rect x="248" y="170" width="174" height="30" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="183" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">train</text>
  <text x="258" y="195" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">/train/</text>
  <rect x="360" y="177" width="44" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="382.0" y="187.7" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">arrêté</text>
  <rect x="442" y="76" width="518" height="330" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="456" y="96" fill="#e2e8f0" fontSize="10" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">TEST</text>
  <rect x="532" y="84" width="69" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="566.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Redémarrer</text>
  <rect x="605" y="84" width="55" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="632.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Arrêter</text>
  <rect x="664" y="84" width="83" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="705.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Mettre à jour</text>
  <rect x="751" y="84" width="107" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="804.5" y="97.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Attacher à NomaUBL</text>
  <text x="456" y="124" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM</text>
  <text x="456" y="137" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">test</text>
  <text x="562" y="124" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ÉTAT</text>
  <text x="562" y="137" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">démarré</text>
  <text x="672" y="124" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ADRESSE</text>
  <text x="672" y="137" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">https://srv-a:8100/test/</text>
  <text x="456" y="154" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT INTERNE</text>
  <text x="456" y="167" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">18103</text>
  <text x="562" y="154" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DANS LIBERTY</text>
  <text x="562" y="167" fill="#fb923c" fontSize="8.5" fontFamily="system-ui, sans-serif">non attaché</text>
  <text x="456" y="194" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DÉMARRAGE</text>
  <text x="456" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MÉMOIRE</text>
  <rect x="456" y="215" width="110" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="466" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">2g</text>
  <text x="578" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OPTIONS JAVA</text>
  <rect x="578" y="215" width="200" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="588" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <text x="790" y="210" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT PROPRE</text>
  <rect x="790" y="215" width="110" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="800" y="228.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">8096</text>
  <rect x="456" y="245" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M458.5,250.5 L460.8,252.8 L464.8,248" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="473" y="254" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Le démarrer avec le hub</text>
  <rect x="606.9200000000001" y="245" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="623.9200000000001" y="254" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Principal de sa grappe</text>
  <text x="456" y="282" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">JOURNAL</text>
  <rect x="456" y="290" width="166" height="20" rx="6" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="475.0" y="303.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">200</text>
  <rect x="495" y="291" width="36" height="18" rx="5" fill="rgba(74,158,255,0.18)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="513.0" y="303.5" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">500</text>
  <line x1="532" y1="295" x2="532" y2="305" stroke="#334155" strokeWidth="1"/>
  <text x="553.5" y="303.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">2000</text>
  <line x1="575" y1="295" x2="575" y2="305" stroke="#334155" strokeWidth="1"/>
  <text x="598.5" y="303.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">10000</text>
  <rect x="630" y="290" width="160" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="640" y="303.5" fill="#475569" fontSize="8.5" fontFamily="system-ui, sans-serif">Filtrer les lignes…</text>
  <rect x="456" y="318" width="490" height="76" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="466" y="336" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">INFO  SERVE  Listening on port 18103</text>
  <text x="466" y="352" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">INFO  SCHEDULER  Scheduling retention purge daily</text>
  <text x="466" y="368" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">INFO  UBL  PROCESSING  invoices  00001</text>
  <rect x="20" y="100" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="115" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Une ligne par environnement</text>
  <text x="30" y="128" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">état, attaché ou non</text>
  <line x1="200" y1="117.0" x2="250" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Démarrage</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pris au prochain démarrage</text>
  <line x1="200" y1="247.0" x2="456" y2="222" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Son journal</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">200 à 10 000 lignes, filtrées</text>
  <line x1="200" y1="347.0" x2="456" y2="300" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="1000" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Serveurs · Nouvel env.</text>
  <text x="1010" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dans l'en-tête de la page</text>
  <line x1="1000" y1="77.0" x2="686.8" y2="54" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Démarrer, arrêter…</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">et l'attacher à NomaUBL</text>
  <line x1="1000" y1="137.0" x2="900" y2="96" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Principal de sa grappe</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">copie ses réglages</text>
  <line x1="1000" y1="267.0" x2="742" y2="251" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nhenv-arrow)"/>
</svg>

---

## La liste \{#list\}

La liste de gauche affiche une ligne par environnement : son nom (ou son libellé), son chemin (`/prod/`), *dans Liberty* s'il est attaché, l'étiquette **Principal** pour le principal d'une grappe, et son état — *démarré* ou *arrêté*. Avec plusieurs serveurs, les environnements sont regroupés par serveur : ce serveur d'abord, puis les autres serveurs administrés par ce hub, chacun avec sa version (voir [Les serveurs d'un hub](./hubs.md#servers)). Un serveur qui ne répond pas est signalé au-dessus de la liste.

L'en-tête de la page porte **Serveurs** (les serveurs du hub), **Nouvel environnement** et l'actualisation avec l'heure de la dernière lecture. Un lien depuis la [Vue d'ensemble](./overview.md#environments) (**Journal et réglages**, **Gérer**) ouvre la page sur l'environnement concerné, quel que soit son hub.

---

## Un environnement \{#environment\}

L'environnement choisi présente ses actions dans son en-tête — **Démarrer** s'il est arrêté ; **Redémarrer** et **Arrêter** s'il est démarré ; **Mettre à jour** ; **Attacher à NomaUBL** (ou **Modifier dans Liberty** une fois attaché) — et ses caractéristiques :

| Élément | Contenu |
|---|---|
| **Nom** | Le nom de l'environnement, qui est aussi son chemin derrière le hub. |
| **Serveur** | Le serveur qui l'héberge, avec plusieurs serveurs. |
| **Affiché comme** | Son libellé, s'il en a un. |
| **État** | *démarré* ou *arrêté*. |
| **Adresse** | Son adresse derrière le hub (`https://srv-a:8100/test/`). |
| **Port interne** | Le port par lequel le hub le joint. |
| **Adresse directe** | Son adresse sur son port propre, s'il en a un. |
| **Dans Liberty** | *nomaubl · nom* s'il est attaché (*premier* pour le premier environnement de l'application), sinon *non attaché — les utilisateurs ne peuvent pas le choisir*. |

**Arrêter** et **Redémarrer** demandent confirmation : les utilisateurs de l'environnement sont coupés. **Mettre à jour** demande aussi confirmation, puis arrête l'environnement, le met à jour vers la version du hub — après sauvegarde — et le redémarre ; le résultat et le journal de la mise à jour par NomaUBL s'affichent.

:::info[Démarré hors du hub]
Un environnement démarré par `nomaubl.sh start` appartient à ce lanceur : la page le signale et ne propose aucune action. L'arrêter d'abord avec `nomaubl.sh stop` pour le confier au hub.
:::

### Grappe \{#cluster\}

Avec plusieurs serveurs, la section **Grappe** indique le serveur qui exécute les tâches planifiées — **Exécute les tâches**, ou le nom de l'autre serveur avec **Exécuter les tâches ici** — et propose **Synchroniser…** au principal ; un environnement qui a reçu une synchronisation en indique l'origine et la date. Voir [Les grappes](./hubs.md#clusters).

### Démarrage \{#start-settings\}

| Champ | Contenu |
|---|---|
| **Mémoire** | Un nombre suivi de `m` ou `g` (`2g`, `512m`) ; vide, celle de NomaUBL. |
| **Options Java** | Une ligne, prise en compte au prochain démarrage. |
| **Port propre** | Un port dédié, en plus de l'adresse du hub ; vide, accès par le hub seulement. |
| **Le démarrer avec le hub** | Le hub le démarre à son propre démarrage. |
| **Principal de sa grappe** | Ses réglages sont copiés vers l'environnement du même nom sur les autres serveurs (**Synchroniser…**). |

**Annuler** / **Enregistrer**, dans l'en-tête de la page, portent sur ces réglages, appliqués au prochain démarrage de l'environnement.

### Journal \{#log\}

La section **Journal** affiche les **200**, **500**, **2000** ou **10000** dernières lignes de l'environnement ; **Filtrer les lignes…** ne garde que celles qui contiennent le texte saisi, et l'icône d'actualisation les relit.

---

## Attacher un environnement à NomaUBL \{#attach\}

Un environnement démarré mais non attaché n'est pas proposé aux utilisateurs de NomaUBL. **Attacher à NomaUBL** ouvre sur place le formulaire d'un nouvel environnement de l'application NomaUBL, prérempli depuis le hub : son nom et son adresse. Son unique partie, **Serveur NomaUBL**, demande :

- **l'adresse** derrière le hub — déjà renseignée ;
- **le compte de Liberty** dans cet environnement et son mot de passe ;
- **le secret d'utilisateur représenté** de cet environnement (son `global.actingUserSecret`), pour que chacun lise sa propre boîte.

**Enregistrer** écrit le pool, le lie à l'application NomaUBL et recharge Liberty ; les utilisateurs choisissent ensuite l'environnement dans NomaUBL. **Modifier dans Liberty** rouvre ce formulaire sur un environnement déjà attaché. Les mêmes environnements figurent dans les [Environnements des applications](./application-environments.md) ; le choix par les utilisateurs : [Connecter Liberty à NomaUBL](../../nomaubl/installation/application.md).

---

## Nouvel environnement \{#create\}

**Nouvel environnement** demande ce dont NomaUBL a besoin ; NomaUBL installe ensuite l'environnement, écrit sa connexion à la base et sa licence, prépare sa base et le démarre.

| Champ | Contenu |
|---|---|
| **Nom** | Minuscules, chiffres, `-` et `_` ; c'est aussi l'adresse : `https://srv-a:8100/nom/`. `hub`, `api`, `static` et `assets` sont réservés. |
| **Sur** | Le serveur de création, avec plusieurs serveurs. |
| **Clé de licence** | La clé de licence NomaUBL de l'environnement. |
| **Mémoire**, **Port propre** | Comme dans les réglages de démarrage. |
| **Base de données** | **PostgreSQL**, **Oracle** ou **SQL Server** : **Adresse (JDBC)**, **Compte**, **Mot de passe**, **Schéma**. Vide, l'environnement est installé sans base, à régler ensuite dans l'environnement. |
| **Le démarrer une fois prêt** · **Le démarrer avec le hub** | Cochées par défaut. |
| **Attacher à NomaUBL une fois créé** | **Compte**, **Mot de passe** et **Secret d'utilisateur représenté** : l'environnement est attaché dès sa création. |

**Créer** lance l'installation — quelques minutes —, puis affiche l'adresse de l'environnement et **Ce qu'a fait NomaUBL**. En cas d'échec, la raison est donnée ; le dossier de l'environnement est conservé, pour corriger et relancer l'installation.

---

## Accès \{#access\}

La page est ouverte au rôle **Administrateur des installations**. L'attachement d'un environnement — **Attacher à NomaUBL**, **Modifier dans Liberty**, l'élément *Dans Liberty* — demande un superutilisateur : il écrit un pool de Liberty.

---

## Conseils & bonnes pratiques \{#tips\}

- **Créer avec l'attachement coché** : l'environnement est proposé aux utilisateurs de NomaUBL dès son démarrage.
- **Donner à Liberty son propre compte** dans chaque environnement : l'audit de NomaUBL distingue alors les actions de Liberty de celles d'une personne.
- **Consulter le journal avant une mise à jour** d'un environnement chargé : la mise à jour le redémarre.
- **Réserver le port propre aux cas qui l'exigent** : par le hub, tous les environnements partagent une seule adresse.

---

## Voir aussi

- [NomaHub](./overview.md)
- [Hubs, serveurs et grappes](./hubs.md)
- [Hub NomaUBL — Administration](../../nomaubl/installation/hub.md#administration)
