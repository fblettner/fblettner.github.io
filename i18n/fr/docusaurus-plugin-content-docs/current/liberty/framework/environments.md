---
title: Les environnements d'une application
description: "Liberty Next : les environnements d'une application montés depuis un seul formulaire — la composition d'un environnement (sa base, les serveurs qu'elle appelle), l'éditeur d'environnements qui les ajoute, les modifie et les retire, le nommage de leurs pools et leur liaison aux connecteurs de l'application, puis le choix de l'environnement par les utilisateurs."
keywords: [Liberty Next, environnements, éditeur d'environnements, pools, multi-pool, production, test, JD Edwards, AIS, Server Manager, NomaUBL, NomaHub, SAP, NetSuite, ERP spécifique]
---

# Les environnements d'une application

Un **environnement** d'une application est l'ensemble des connexions avec lesquelles elle travaille : sa base et les serveurs qu'elle appelle. Un environnement JD Edwards EnterpriseOne comprend une base, un serveur AIS et un Server Manager ; un environnement NomaUBL, son serveur. Une application qui travaille sur la production, la recette et le développement a trois environnements, et ses utilisateurs choisissent celui sur lequel ils travaillent sous la liste des applications.

Chaque application qui décrit la composition d'**un** de ses environnements peut voir ses environnements montés depuis un seul formulaire, l'**éditeur d'environnements** : un nouvel environnement se résume à un nom et, pour chaque partie, à une adresse et un compte — Liberty Next écrit les pools et les lie aux connecteurs de l'application.

Accès : l'éditeur s'ouvre depuis [NomaHub](../nomahub/application-environments.md) — ses entrées **Hubs**, **JD Edwards**, **NomaSX1** et **NomaJDE**, chacune sur son application ; sa page **NomaUBL** présente le même formulaire pour rattacher sur place l'environnement d'un hub. Réservé aux superutilisateurs : le serveur refuse tout autre compte.

---

## Vue d'ensemble

<svg viewBox="0 0 1320 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="env-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="env-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="env-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="env-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="432" rx="14" fill="url(#env-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">JD Edwards</text>
  <rect x="996" y="34" width="84" height="22" rx="5" fill="url(#env-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1038.0" y="48.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="926" y="34" width="62" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="957.0" y="48.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="240" y="70" width="240" height="170" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="90" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Environnement JD Edwards</text>
  <rect x="248" y="100" width="224" height="38" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="258" y="115" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">premier (celui de l'application)</text>
  <text x="258" y="129" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">oracle://jde-prod:1521/JDEPROD</text>
  <rect x="248" y="144" width="224" height="38" rx="6" fill="rgba(74,158,255,0.14)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="258" y="159" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">py</text>
  <text x="258" y="173" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">oracle://jde-test:1521/JDEPY</text>
  <rect x="250" y="192" width="153" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="326.5" y="206.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un environnement</text>
  <rect x="492" y="70" width="588" height="370" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="504" y="90" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">ENVIRONNEMENT JD EDWARDS · PY</text>
  <rect x="1008" y="77" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.0" y="90.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Retirer</text>
  <rect x="504.0" y="104" width="178.7" height="58" rx="9" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.1"/>
  <rect x="513.0" y="112" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="535.0" y="124" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE JD EDWARDS</text>
  <text x="514.0" y="142" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">jde-test:1521 / JDEPY</text>
  <text x="514.0" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE_READ</text>
  <rect x="696.7" y="104" width="178.7" height="58" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="705.7" y="112" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="727.7" y="124" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVEUR AIS</text>
  <text x="706.7" y="142" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">jde-test:7077/jderest/v2</text>
  <text x="706.7" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">JDE</text>
  <line x1="682.7" y1="133.0" x2="695.7" y2="133.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="889.3" y="104" width="178.7" height="58" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="898.3" y="112" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="920.3" y="124" fill="#4ade80" fontSize="8" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SERVER MANAGER</text>
  <text x="899.3" y="142" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">jde-test:8998/manage/…</text>
  <text x="899.3" y="156" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">jde_admin</text>
  <line x1="875.3" y1="133.0" x2="888.3" y2="133.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <text x="504" y="182" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">Les données métier et tables de contrôle de l'environnement : le compte de lecture de Liberty. · jdedwards_py</text>
  <rect x="504.0" y="196" width="104.8" height="56" rx="9" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1.1"/>
  <rect x="513.0" y="204" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="535.0" y="216" fill="#4a9eff" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">BASE DE DONNÉES</text>
  <text x="514.0" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">oracle · jde-test</text>
  <rect x="618.8" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="627.8" y="204" width="16" height="16" rx="4" fill="rgba(74,158,255,0.12)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="649.8" y="216" fill="#4a9eff" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPTE</text>
  <text x="628.8" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">JDE_READ</text>
  <text x="628.8" y="248" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">mot de passe réglé</text>
  <line x1="608.8" y1="224.0" x2="617.8" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="733.6" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="742.6" y="204" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="764.6" y="216" fill="#4ade80" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">SCHÉMAS</text>
  <text x="743.6" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">6 schéma(s)</text>
  <text x="743.6" y="248" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">CTL · DTA · SY</text>
  <line x1="723.6" y1="224.0" x2="732.6" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="848.4" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="857.4" y="204" width="16" height="16" rx="4" fill="rgba(50,215,75,0.10)" stroke="#4ade80" strokeWidth="1"/>
  <text x="879.4" y="216" fill="#4ade80" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LIENS DE BASE</text>
  <text x="858.4" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">0 lien(s)</text>
  <line x1="838.4" y1="224.0" x2="847.4" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="963.2" y="196" width="104.8" height="56" rx="9" fill="rgba(255,255,255,0.02)" stroke="#334155" strokeWidth="1.1"/>
  <rect x="972.2" y="204" width="16" height="16" rx="4" fill="rgba(168,85,247,0.10)" stroke="#c084fc" strokeWidth="1"/>
  <text x="994.2" y="216" fill="#c084fc" fontSize="7" fontWeight="700" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÉGLAGES FINS</text>
  <text x="973.2" y="234" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">1 + 9</text>
  <line x1="953.2" y1="224.0" x2="962.2" y2="224.0" stroke="#475569" strokeWidth="1.2" markerEnd="url(#env-flow)"/>
  <rect x="504" y="262" width="124" height="22" rx="5" fill="url(#env-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="566.0" y="276.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Tester la connexion</text>
  <text x="504" y="306" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TYPE DE BASE</text>
  <rect x="504" y="312" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="514" y="326.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Oracle ▾</text>
  <text x="696" y="306" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">HÔTE</text>
  <rect x="696" y="312" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="706" y="326.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">jde-test</text>
  <text x="888" y="306" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">PORT</text>
  <rect x="888" y="312" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="898" y="326.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">1521</text>
  <text x="504" y="356" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM DE SERVICE</text>
  <rect x="504" y="362" width="182" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="514" y="376.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">JDEPY</text>
  <text x="504" y="408" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">› Avancé : pilote, options, URL</text>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses environnements</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le premier est celui de l'application</text>
  <line x1="200" y1="127.0" x2="248" y2="120" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="20" y="230" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="245" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter un environnement</text>
  <text x="30" y="258" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">copie du premier, sans secrets</text>
  <line x1="200" y1="247.0" x2="250" y2="226" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="170" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="185" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le pool de chaque partie</text>
  <text x="1130" y="198" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nommé &lt;pool&gt;_&lt;environnement&gt;</text>
  <line x1="1120" y1="187.0" x2="1060" y2="182" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="110" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses parties</text>
  <text x="1130" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la base, les serveurs appelés</text>
  <line x1="1120" y1="127.0" x2="1040" y2="132" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="250" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le formulaire des Pools</text>
  <text x="1130" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">compte, schémas, liens, réglages</text>
  <line x1="1120" y1="267.0" x2="1060" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
  <rect x="1120" y="30" width="190" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="45" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Annuler / Enregistrer</text>
  <text x="1130" y="58" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">pools écrits, liés, rechargés</text>
  <line x1="1120" y1="47.0" x2="1080" y2="45" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#env-arrow)"/>
</svg>

---

## La composition d'un environnement \{#parts\}

Un environnement se compose de **parties** ; chaque partie est un [pool](./connectors.md#pools) — une base ou un serveur HTTP — lié à certains connecteurs de l'application. Une partie est la partie **principale** de l'environnement : son pool est l'environnement que choisissent les utilisateurs.

| Environnement | Parties | Remarques |
|---|---|---|
| **Environnement JD Edwards** (Nomasx-1, Nomajde) | **Base JD Edwards** (principale — Oracle, SQL Server ou Db2), **Serveur AIS**, **Server Manager** | Commun aux deux applications : il reste proposé tant que la licence couvre l'une d'elles. La partie AIS demande aussi la clé qui signe un jeton par utilisateur. |
| **Environnement NomaUBL** | **Serveur NomaUBL** (principale) | L'adresse derrière le hub, le compte de Liberty dans NomaUBL et son secret d'utilisateur représenté. |
| **Hub** (NomaHub) | **Hub NomaUBL** | L'adresse du hub et son jeton d'administrateur. |
| **Base NomaSX1**, **Base NomaJDE** | La base PostgreSQL propre à l'application | Une seule instance : modifiée, jamais ajoutée ni retirée. |

Sous chaque partie, une ligne rappelle son rôle et le pool où elle est enregistrée (`jdedwards_py`). Une partie dont le connecteur n'existe pas dans l'installation le signale : *Cette installation n'a pas de connecteur … : rien n'est lié à cette partie.*

---

## L'éditeur d'environnements \{#editor\}

La liste de gauche regroupe les environnements par application. Le premier est **premier (celui de l'application)** — les pools avec lesquels l'application a été installée — ; les suivants portent leur nom. Chaque ligne affiche l'adresse de sa partie principale.

L'environnement choisi s'ouvre à côté de la liste :

- ses **parties**, sous forme d'étapes — chacune avec son adresse et son compte (*mot de passe renseigné* quand un mot de passe est enregistré, *pas encore d'adresse* en orange sinon) ; un clic sur une étape affiche la partie ;
- le pool de la partie choisie, **complet**, dans le formulaire de **Liberty Next → Administrer → Pools** : ses étapes *Base de données*, *Compte*, *Schémas*, *Liens de base*, *Réglages fins*, et **Tester la connexion** — voir [Un pool, étape par étape](./connectors.md#pool-stages).

Une application qui n'a qu'un environnement s'ouvre directement dessus.

### Ajouter un environnement \{#add\}

**Ajouter un environnement**, sous une application de la liste, ouvre un nouvel environnement — *Nouvel environnement — Environnement JD Edwards* :

| Champ | Description |
|---|---|
| **Nom** | Minuscules, chiffres et `_` — `py`, `test`. Il entre dans le nom des pools : `<pool>_<nom>` pour chaque partie (`jdedwards_py`, `jde_ais_py`, `jde_server_manager_py`). |
| Chaque partie | Part d'une copie du pool du premier environnement — ses schémas, liens de base, réglages fins et options — **sans ses secrets** : il reste à modifier ce qui diffère (l'adresse, les noms de schéma) et à saisir le mot de passe. |

*À renseigner : …* cite les parties encore sans adresse ; **Enregistrer** n'est disponible qu'une fois celles-ci renseignées.

### Enregistrer \{#save\}

**Enregistrer** écrit le pool de chaque partie (secrets chiffrés), lie l'environnement aux connecteurs de l'application, garde les fichiers précédents dans l'[historique de la configuration](./configuration/config-history.md) et recharge Liberty : *Enregistré : ses pools écrits, liés à l'application, Liberty rechargé.*

| Connecteur d'une partie | Effet de la liaison |
|---|---|
| Connecteur SQL (partie base) | La base de l'environnement devient l'une des bases du connecteur — voir [Un connecteur sur plusieurs bases](./connectors.md#multi-pool). |
| Connecteur API (partie serveur) | Le serveur de l'environnement devient l'un des serveurs du connecteur, repéré par le pool principal de l'environnement — voir [Un serveur par environnement](./connectors.md#api-environments). |

Sur un environnement existant, un mot de passe ou une clé de signature laissé vide conserve la valeur enregistrée. **Annuler** remet le formulaire dans l'état de son ouverture, et abandonne un nouvel environnement.

### Retirer un environnement \{#remove\}

**Retirer**, sur un environnement autre que le premier, demande le sort de ses pools :

| Choix | Effet |
|---|---|
| **Garder ses pools** | Les connecteurs de l'application n'utilisent plus l'environnement ; ses pools restent dans **Pools**. |
| **Supprimer aussi ses pools** | Les pools sont supprimés en plus. |

Le premier environnement — celui de l'application — n'est jamais retiré.

---

## Le choix de l'environnement par les utilisateurs \{#pick\}

Dès qu'une application a plusieurs environnements, une liste **Pool** apparaît sous la liste des applications, la base principale en tête. Les écrans, tableaux de bord et pages de l'application lisent dans l'environnement choisi ; en choisir un autre recharge les onglets ouverts de l'application, avec une confirmation préalable quand l'un d'eux contient des modifications non enregistrées. Une application qui ne passe que par un connecteur API propose ses serveurs de la même façon. Voir [L'environnement choisi sous la liste des applications](./connectors.md#pool-picker).

---

## Ce que livre une application \{#model\}

La description d'un environnement est livrée avec l'application, dans le fichier `environment.toml` de son dossier de plugin : les parties, chacune avec son type (`database` ou `server`), son libellé et son aide dans chaque langue, son pool, les connecteurs qui lui sont liés, l'indication de la partie principale et ce que demande son formulaire (un compte, un jeton ou rien ; une clé de signature). La base propre à une application est décrite avec `single = true`.

```toml title="plugins/<app>/environment.toml — une partie"
label = "JD Edwards environment"

[[parts]]
id = "database"
kind = "database"
label = "JD Edwards database"
pool = "jdedwards"            # le pool du premier environnement ; celui d'un autre : jdedwards_<nom>
connectors = ["jdedwards"]
main = true
```

Les environnements montés ne sont pas enregistrés à part : ils se déduisent des connecteurs tels qu'ils sont — les bases d'un connecteur SQL, les serveurs d'un connecteur API.

---

## Conseils & bonnes pratiques \{#tips\}

- Nommer les environnements d'après leur usage — `py`, `test`, `dev` — et rester court : le nom termine celui de chaque pool.
- Monter complètement le premier environnement, schémas et réglages fins compris : chaque nouvel environnement en part.
- Lancer **Tester la connexion** sur chaque partie avant d'enregistrer.
- Retirer d'abord un environnement avec **Garder ses pools**, puis supprimer les pools quand plus rien n'en a besoin.

---

## Voir aussi

- [Connecteurs](./connectors.md) — les pools, un connecteur sur plusieurs bases, les serveurs d'un connecteur API.
- [NomaHub — Environnements des applications](../nomahub/application-environments.md) — l'endroit où s'ouvre l'éditeur.
- [Applications](./apps/overview.md) — les listes des applications et des environnements.
