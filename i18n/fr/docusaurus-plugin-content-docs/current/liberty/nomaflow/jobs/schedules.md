---
title: Planifications
description: "Quand s'exécutent les tâches Nomaflow : les planifications nommées d'une tâche — chacune avec son préréglage, ses valeurs de paramètres, son environnement, son horaire et son état actif —, la fenêtre Planifier une tâche et ses points d'entrée, la syntaxe cron à cinq zones et la numérotation des jours de la semaine, les fuseaux horaires, l'aperçu des prochaines exécutions, la vue Planning, et les planifications manquées enregistrées comme exécutions MISSED."
keywords: [Nomaflow, cron, planification, planifications, planifier une tâche, active, fuseau horaire, environnement, vue Planning, préréglages, planifications manquées, MISSED, tolérance, Liberty Next]
---

# Planifications

Une tâche s'exécute selon ses **planifications**. Chacune porte un **nom** et précise **quand** la tâche se lance — une expression cron et un fuseau horaire —, **avec quoi** — l'un des [préréglages](#presets) de la tâche ou la tâche telle quelle, et ses propres valeurs des paramètres partagés —, sur quel **environnement**, et si elle est **active**. Une tâche en a autant qu'il en faut — *Production chaque nuit*, *Test chaque semaine* — sans copie de la tâche. Une tâche sans planification ne s'exécute que lancée par quelqu'un.

Les planifications se règlent dans une seule fenêtre, **Planifier une tâche**, ouverte depuis la page Planning, la page des Tâches et l'éditeur de tâche.

---

## Le cron dans Nomaflow \{#cron\}

Une planification comporte **cinq zones** :

```
┌──── minute (0-59)
│ ┌── heure (0-23)
│ │ ┌── jour du mois (1-31)
│ │ │ ┌── mois (1-12)
│ │ │ │ ┌── jour de la semaine (mon-sun)
0 2 * * *
```

| Opérateur | Signification | Exemple |
|---|---|---|
| `*` | toutes les valeurs | `* * * * *` — chaque minute |
| `,` | une liste | `0 6,12,18 * * *` — à 06:00, 12:00 et 18:00 |
| `-` | un intervalle | `0 9 * * mon-fri` — en semaine à 09:00 |
| `/` | un pas | `*/10 * * * *` — toutes les 10 minutes |

:::warning[Écrire les jours de la semaine en toutes lettres]
Le planificateur numérote les jours de **0 = lundi** à **6 = dimanche** — contrairement au cron Unix, où 0 désigne le dimanche. `0 9 * * 1` s'exécute donc le **mardi**. Écrire `mon`, `tue`… `sun` (`mon-fri`, `sat,sun`) : les noms ne laissent aucun doute, et l'aperçu sous le champ confirme les jours.
:::

Quand le jour du mois et le jour de la semaine sont tous deux renseignés, **les deux** doivent correspondre : `0 9 15 * mon` s'exécute un 15 qui tombe un lundi.

| Besoin | Cron |
|---|---|
| Toutes les 5 minutes | `*/5 * * * *` |
| Chaque heure à :15 | `15 * * * *` |
| Chaque jour à 02:00 | `0 2 * * *` |
| En semaine à 09:00 | `0 9 * * mon-fri` |
| Chaque lundi à 06:00 | `0 6 * * mon` |
| Le 1er de chaque mois à 07:00 | `0 7 1 * *` |
| Chaque trimestre (1er janvier, avril, juillet, octobre) à 03:00 | `0 3 1 1,4,7,10 *` |

---

## Planifier une tâche \{#schedule-a-job\}

Une seule fenêtre crée, modifie et supprime une planification. Elle s'ouvre depuis ces endroits :

| Depuis | S'ouvre sur |
|---|---|
| La page **Planning**, **Planifier une tâche** | Rien de choisi : la **Tâche** se choisit d'abord, par son nom ou son identifiant. |
| La page **Planning**, une ligne, ou une tâche de *Lancées à la main uniquement* | Cette planification ; pour une tâche qui n'en a aucune, une nouvelle. |
| La page des **Tâches**, la colonne de l'horaire d'une ligne | Les planifications de la tâche — la première affichée, les autres et *Une nouvelle planification…* dans **Planification**. |
| La page des **Tâches**, l'icône calendrier d'une ligne | Une nouvelle planification, la tâche déjà choisie. |
| L'éditeur de tâche, section **Planifications** | Une planification de la tâche en cours de modification, ou une nouvelle (**Ajouter une planification**). |

<svg viewBox="0 0 1320 584" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfsj-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfsj-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfsj-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfsj-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="330" y="20" width="660" height="544" rx="12" fill="url(#nfsj-g-card)" stroke="#334155" strokeWidth="1.4"/>
  <text x="350" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">▦</text>
  <text x="370" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Modifier une planification</text>
  <line x1="330" y1="62" x2="990" y2="62" stroke="#1f2937" strokeWidth="1"/>
  <text x="350" y="80" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Tâche</text>
  <rect x="350" y="86" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="102.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="360" y="103" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="490" y="103" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Tout collecter</text>
  <text x="956" y="103" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="350" y="124" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Planification</text>
  <rect x="350" y="130" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="146.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Production chaque nuit</text>
  <text x="956" y="147" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▾</text>
  <text x="350" y="168" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Nom</text>
  <rect x="350" y="174" width="620" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="190.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Production chaque nuit</text>
  <text x="350" y="212" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Le lancer avec</text>
  <rect x="350" y="218" width="304" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="234.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Security and SoD ▾</text>
  <text x="666" y="212" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Environnement</text>
  <rect x="666" y="218" width="304" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="676" y="234.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">jde_prod ▾</text>
  <text x="350" y="256" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Paramètres</text>
  <text x="350" y="278" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Applications</text>
  <rect x="550" y="262" width="420" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="560" y="277.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">all</text>
  <text x="350" y="302" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Ce avec quoi cette planification se lance. Une valeur laissée comme celle de la tâche la suit.</text>
  <text x="350" y="318" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Planification (cron)</text>
  <rect x="350" y="324" width="230" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="340.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Certains jours, à heure fixe ▾</text>
  <text x="590" y="341" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">à</text>
  <rect x="606" y="324" width="70" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616" y="340.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">02:00</text>
  <rect x="350" y="358" width="45" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="372.5" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Lundi</text>
  <rect x="401" y="358" width="45" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="423.5" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Mardi</text>
  <rect x="452" y="358" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="482.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Mercredi</text>
  <rect x="518" y="358" width="45" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="540.5" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Jeudi</text>
  <rect x="569" y="358" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="599.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Vendredi</text>
  <rect x="635" y="358" width="50" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="660.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Samedi</text>
  <rect x="691" y="358" width="60" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="721.0" y="371.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Dimanche</text>
  <text x="350" y="392" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">Aucun jour choisi : tous les jours.</text>
  <text x="970" y="392" fill="#cbd5e1" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">chaque jour à 02:00</text>
  <rect x="350" y="402" width="620" height="46" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="360" y="418" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">▦ Prochaines exécutions</text>
  <text x="360" y="436" fill="#cbd5e1" fontSize="8.5" fontFamily="ui-monospace, monospace">29/11/2026 02:00 · 30/11/2026 02:00 · 01/12/2026 02:00 …</text>
  <text x="350" y="464" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Fuseau horaire</text>
  <rect x="350" y="470" width="304" height="26" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="360" y="486.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Europe/Paris ▾</text>
  <rect x="666" y="478" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M668.5,483.5 L670.8,485.8 L674.8,481" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="683" y="487" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Active</text>
  <line x1="330" y1="510" x2="990" y2="510" stroke="#1f2937" strokeWidth="1"/>
  <rect x="350" y="524" width="196" height="26" rx="5" fill="rgba(255,69,58,0.08)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="448.0" y="540.5" fill="#f87171" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑 Supprimer la planification</text>
  <rect x="887" y="524" width="83" height="26" rx="5" fill="url(#nfsj-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.5" y="540.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="818" y="524" width="61" height="26" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="848.5" y="540.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="20" y="80" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="95" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ouverte sur une tâche</text>
  <text x="30" y="108" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">choisi ici depuis la page Planning</text>
  <line x1="310" y1="97.0" x2="350" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="140" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses planifications</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ou Une nouvelle planification… — sans copie</text>
  <line x1="310" y1="157.0" x2="350" y2="143" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="260" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un préréglage, ou la tâche telle quelle</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ses valeurs et les étapes qu'il lance</text>
  <line x1="310" y1="277.0" x2="350" y2="231" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="340" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="355" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ses propres valeurs</text>
  <text x="30" y="368" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">des paramètres partagés de la tâche</text>
  <line x1="310" y1="357.0" x2="350" y2="274" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="430" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Quand elle se lance</text>
  <text x="30" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">dite en clair, puis prévisualisée</text>
  <line x1="310" y1="447.0" x2="350" y2="337" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="1010" y="200" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1020" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Son environnement</text>
  <text x="1020" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">à la place de celui de la tâche ; vide : le sien</text>
  <line x1="1010" y1="217.0" x2="970" y2="231" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="1010" y="430" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1020" y="445" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Active</text>
  <text x="1020" y="458" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">décochée : gardée, sans s'exécuter</text>
  <line x1="1010" y1="447.0" x2="668" y2="481" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
  <rect x="20" y="520" width="290" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="535" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Supprimer la planification</text>
  <text x="30" y="548" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">la tâche reste, lancée à la main</text>
  <line x1="310" y1="537.0" x2="350" y2="537" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsj-arrow)"/>
</svg>

| Champ | Remarques |
|---|---|
| **Tâche** | La tâche planifiée, listée par son nom avec son identifiant. Absent dans l'éditeur de tâche. |
| **Planification** | Présent quand la tâche a des planifications : celle à modifier, ou *Une nouvelle planification…*. |
| **Nom** | Le nom de la planification — *Production chaque nuit, Test chaque semaine…*. Unique dans sa tâche. Une nouvelle planification reçoit le nom de la tâche, puis le nom de la tâche suivi d'un numéro. |
| **Le lancer avec** | L'un des préréglages de la tâche, ou *La tâche telle quelle*. Le préréglage apporte ses valeurs, les étapes qu'il lance ou saute et son niveau de journal — voir [Préréglages et planifications](#presets). |
| **Environnement** | Présent quand un connecteur s'exécute sur plusieurs bases ou plusieurs serveurs — un connecteur API avec un serveur par environnement, comme les instances de NomaUBL : le pool sur lequel l'exécution travaille, à la place de l'**Environnement** de la tâche ; vide, *celui de la tâche*. Voir [Créer une tâche](./create.md#environment). |
| **Paramètres** | Les paramètres partagés de la tâche, chacun avec la valeur utilisée par cette planification — une liste de choix pour un paramètre qui en propose. Une valeur laissée comme celle de la tâche (ou de son préréglage) la suit ; plusieurs valeurs se séparent par des virgules, et `all` les prend toutes. |
| **Planification (cron)** | L'horaire, exprimé en clair — voir [plus bas](#editor). |
| **Fuseau horaire** | Le fuseau dans lequel la planification est évaluée ; vide, celui de la tâche. |
| **Active** | Décochée, la planification est conservée mais ne se déclenche pas. |

**Enregistrer** reste refusé tant qu'il manque quelque chose, et le pied de la fenêtre dit quoi : *Choisissez une tâche.*, *Donnez un nom à cette planification.*, *La tâche a déjà une planification de ce nom.*, *Indiquez quand elle se lance.*, *Donnez une valeur à … (obligatoire), ou désactivez la planification.* **Supprimer la planification**, sur une planification existante, la retire : la tâche reste, lancée à la main si elle n'en a pas d'autre.

#### Un paramètre obligatoire laissé vide \{#required\}

Un paramètre marqué obligatoire doit avoir une valeur quand une planification lance la tâche. Une planification **Active** dont l'exécution le laisserait vide — valeur de la tâche, valeur propre de l'étape, valeur du préréglage et valeur de la planification, chacune l'emportant sur la précédente, toutes vides — est refusée : la fenêtre nomme le paramètre par son libellé (*Donnez une valeur à Application (obligatoire), ou désactivez la planification.*). Le même contrôle a lieu à l'enregistrement de la tâche, et quand **Reprendre ses planifications** réactive les planifications d'une tâche : le serveur refuse en nommant la planification et le paramètre. Une planification désactivée s'enregistre telle quelle, quoi qu'elle laisse vide ; un `jobs.toml` qui contient une telle planification se charge toujours.

Ouverte depuis la page Planning ou la page des Tâches, **Enregistrer** écrit `jobs.toml` et recharge aussitôt le planificateur. Ouverte depuis l'éditeur de tâche, le bouton s'intitule **Appliquer** : la planification rejoint la tâche en cours de modification, enregistrée avec elle par le bouton **Enregistrer** de l'éditeur.

### Quand elle se lance \{#editor\}

Le champ **Planification (cron)** exprime l'horaire en clair : d'abord la fréquence, puis les seuls champs que ce choix demande. La fenêtre enregistre l'expression cron correspondante. Une nouvelle planification s'ouvre sans fréquence choisie, et le champ affiche *Indiquez quand il se lance.* tant qu'aucun choix n'est fait : une planification dit toujours quand la tâche s'exécute — une tâche lancée uniquement à la main est une tâche sans planification.

| Fréquence | Puis | Enregistrée sous la forme |
|---|---|---|
| *Toutes les quelques minutes* | Toutes les **N** `minutes` (de 1 à 59). | `*/15 * * * *` |
| *Toutes les heures, ou toutes les quelques heures* | Toutes les **N** `heure(s), à` **M** `minutes après l'heure`. | `0 */2 * * *` |
| *Certains jours, à heure fixe* | `à` une heure, puis les jours de la semaine sous forme de boutons, du lundi au dimanche — *Aucun jour choisi : tous les jours.* | `0 2 * * *` |
| *Une fois par mois* | `le jour` **N** `à` une heure. | `0 7 1 * *` |
| *Autre chose (saisi)* | L'expression cron elle-même — listes d'heures, intervalles, mois : voir [plus haut](#cron). | telle que saisie |

Une planification enregistrée auparavant s'ouvre sur le choix qui l'exprime (`30 2 * * *` s'ouvre en *Certains jours, à heure fixe*, 02:30, aucun jour choisi) ; celle qu'aucun choix n'exprime s'ouvre en *Autre chose (saisi)*. Sous les champs, la planification est relue en clair — *chaque jour à 02:00*, *toutes les 15 minutes* — et **Prochaines exécutions** liste les cinq prochaines exécutions dans le fuseau de la planification, datées dans la langue de l'utilisateur ; la liste est recalculée peu après chaque modification, et une expression invalide y est signalée.

**Fuseau horaire** se choisit dans la liste des fuseaux (`Europe/Paris`, `America/New_York`). La planification est évaluée dans ce fuseau, heure d'été comprise : `0 2 * * *` en `Europe/Paris` s'exécute à 02:00 heure de Paris toute l'année.

### Ce que prend une exécution planifiée \{#run-values\}

Une exécution lancée par une planification prend, dans cet ordre, chaque niveau l'emportant sur le précédent :

1. les paramètres partagés de la tâche ;
2. les valeurs du préréglage de la planification, avec ses valeurs d'étape, les étapes qu'il lance ou saute et son niveau de journal ;
3. les valeurs propres de la planification.

Elle travaille sur l'**Environnement** de la planification, sinon sur celui de la tâche, sinon sur la base principale de chaque connecteur. L'historique indique la planification qui l'a lancée (`schedule:<nom>`) et l'environnement concerné — voir [Historique des exécutions](../runs/history.md#detail). Deux planifications d'une même tâche ne s'exécutent jamais en même temps : une planification qui arrive alors que la tâche est encore en cours est abandonnée, et enregistrée comme manquée.

---

## La vue Planning \{#schedule-view\}

**Exploitation → Planning**, dans le menu de Nomaflow, montre ce qui s'exécute et quand, jour par jour.

<svg viewBox="0 0 1320 420" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfsc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfsc-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfsc-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfsc-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="370" rx="14" fill="url(#nfsc-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">▦</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Planning</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ce qui s'exécute et quand, jour par jour</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="105" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">2</text>
  <text x="266" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">dans les 24 h</text>
  <rect x="353" y="88" width="150" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="363" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">4</text>
  <text x="379" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">planifications actives</text>
  <rect x="511" y="88" width="95" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="521" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">1</text>
  <text x="537" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">désactivées</text>
  <rect x="614" y="88" width="140" height="26" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="624" y="105" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="system-ui, sans-serif">12</text>
  <text x="640" y="105" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">à la main uniquement</text>
  <rect x="997" y="90" width="83" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="1038.5" y="104.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">↻ Recharger</text>
  <rect x="867" y="90" width="122" height="22" rx="5" fill="url(#nfsc-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="928.0" y="104.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Planifier une tâche</text>
  <text x="240" y="134" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">À VENIR (3)</text>
  <rect x="240" y="144" width="840" height="20" rx="4" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="158" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Aujourd'hui</text>
  <rect x="240" y="164" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="185" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">14:00</text>
  <text x="330" y="185" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Relevé de la plateforme</text>
  <rect x="468.478" y="173" width="121" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="528.9780000000001" y="184.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Relevé de la plateforme</text>
  <text x="599.4780000000001" y="185" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="179" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">chaque heure à :00</text>
  <text x="670" y="191" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 · · · ·</text>
  <text x="870" y="185" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">dans 1 h</text>
  <rect x="980" y="173" width="49" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="1004.5" y="184.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Réussie</text>
  <rect x="240" y="202" width="840" height="20" rx="4" fill="rgba(255,255,255,0.04)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="216" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Demain</text>
  <rect x="240" y="222" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="243" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">02:00</text>
  <text x="330" y="243" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tout collecter</text>
  <rect x="418.204" y="231" width="116" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="476.204" y="242.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Production chaque nuit</text>
  <text x="544.204" y="243" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="237" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">chaque jour à 02:00</text>
  <text x="670" y="249" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 2 · · ·</text>
  <text x="870" y="243" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">dans 13 h</text>
  <rect x="980" y="231" width="49" height="16" rx="8.0" fill="rgba(50,215,75,0.18)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="1004.5" y="242.2" fill="#4ade80" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Réussie</text>
  <rect x="240" y="256" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="277" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">04:00</text>
  <text x="330" y="277" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Tout collecter</text>
  <rect x="418.204" y="265" width="103" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="469.704" y="276.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Test chaque semaine</text>
  <text x="531.204" y="277" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="271" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">chaque dimanche à 04:00</text>
  <text x="670" y="283" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 4 · · sun</text>
  <text x="870" y="277" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">dans 15 h</text>
  <rect x="980" y="265" width="53" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="1006.5" y="276.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">En échec</text>
  <text x="240" y="306" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">PLANIFIÉES MAIS DÉSACTIVÉES (1)</text>
  <rect x="240" y="316" width="840" height="34" fill="#0d1220" stroke="#1f2937" strokeWidth="0.6"/>
  <text x="252" y="337" fill="#e2e8f0" fontSize="11" fontWeight="700" fontFamily="ui-monospace, monospace">—</text>
  <text x="330" y="337" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rapport d'audit des licences</text>
  <rect x="496.408" y="325" width="143" height="16" rx="8.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="567.908" y="336.2" fill="#4a9eff" fontSize="8" textAnchor="middle" fontFamily="system-ui, sans-serif">Rapport d'audit des licences</text>
  <text x="649.408" y="337" fill="#64748b" fontSize="10" fontFamily="system-ui, sans-serif">✎</text>
  <text x="670" y="331" fill="#e2e8f0" fontSize="9" fontFamily="system-ui, sans-serif">le 1 de chaque mois à 06:00</text>
  <text x="670" y="343" fill="#64748b" fontSize="8" fontFamily="ui-monospace, monospace">0 6 1 · ·</text>
  <rect x="870" y="325" width="62" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="901.0" y="336.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">désactivée</text>
  <text x="990" y="337" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">—</text>
  <text x="244" y="370" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">›</text>
  <text x="256" y="370" fill="#cbd5e1" fontSize="9" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LANCÉES À LA MAIN UNIQUEMENT (12)</text>
  <rect x="20" y="88" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="103" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En un coup d'œil</text>
  <text x="30" y="116" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">24 h, actives, désactivées, à la main</text>
  <line x1="200" y1="105.0" x2="240" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Tâche et planification</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un clic ouvre la planification</text>
  <line x1="200" y1="217.0" x2="330" y2="239" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Désactivée</text>
  <text x="1130" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Active décochée</text>
  <line x1="1120" y1="367.0" x2="940" y2="333" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="20" y="356" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="371" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">À la main uniquement</text>
  <text x="30" y="384" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">une tâche ouvre Planifier une tâche</text>
  <line x1="200" y1="373.0" x2="244" y2="366" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Planifier une tâche</text>
  <text x="1130" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">choisir la tâche, puis quand</text>
  <line x1="1120" y1="147.0" x2="928.0" y2="112" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">✎ Ouvrir la tâche</text>
  <text x="1130" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son éditeur, dans un onglet</text>
  <line x1="1120" y1="217.0" x2="548.204" y2="239" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
  <rect x="1120" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">En clair</text>
  <text x="1130" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">le cron dessous</text>
  <line x1="1120" y1="297.0" x2="740" y2="279" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfsc-arrow)"/>
</svg>

| Partie | Contenu |
|---|---|
| Compteurs | Les exécutions prévues dans les 24 h, les planifications actives, les planifications désactivées, les tâches lancées à la main uniquement. |
| Avertissement | *Le planificateur n'est pas actif sur ce serveur : les planifications actives n'ont pas de prochaine exécution ici.* — affiché quand des planifications actives existent sans qu'aucune ait de prochaine exécution. |
| **Planifier une tâche** | Ouvre [Planifier une tâche](#schedule-a-job), la tâche à choisir d'abord. |
| **À venir** | Chaque planification active à sa prochaine exécution, groupées par jour : *Aujourd'hui*, *Demain*, puis la date. Chaque ligne présente l'heure, le nom de la tâche avec celui de la planification à côté, l'horaire en clair (*chaque jour à 03:00*, *chaque lundi à 07:00*) avec le cron en dessous, l'échéance et l'état de la dernière exécution. |
| **Actives, sans prochaine exécution** | Les planifications actives qui n'ont pas de prochaine exécution — le planificateur n'est pas lancé sur ce serveur. Elles restent actives et reprennent dès que le planificateur s'exécute. |
| **Planifiées mais désactivées** | Les planifications qui ne sont pas actives, marquées *désactivée*. |
| **Lancées à la main uniquement** | Les tâches sans aucune planification, repliées. |

Les listes autres qu'*À venir* sont triées par nom de tâche, puis par nom de planification.

Un clic sur une ligne ouvre cette planification dans [Planifier une tâche](#schedule-a-job) ; un clic sur une tâche de *Lancées à la main uniquement* ouvre la fenêtre sur une nouvelle planification de cette tâche. Le crayon à côté du nom de la planification ouvre l'éditeur de la tâche (*Ouvrir la tâche*).

Les planifications que la page ne sait pas exprimer en clair — listes d'heures, plusieurs mois — n'affichent que leur cron.

---

## Préréglages et planifications \{#presets\}

Un **préréglage** est un jeu de valeurs et d'étapes — paramètres partagés, arguments d'étape, étapes lancées ou sautées, niveau de journal —, créé depuis la fenêtre **Exécuter avec des paramètres** avec **Enregistrer comme préréglage…** et modifié dans l'éditeur de tâche ([Créer une tâche](./create.md#presets)). Il se choisit par son nom : à la main dans **Exécuter avec des paramètres**, depuis une [entrée de menu](./run-from-menu.md#preset), ou par une planification dans **Le lancer avec**.

Une même tâche s'exécute ainsi selon plusieurs planifications avec des entrées différentes — un chargement complet la nuit et un incrément toutes les heures pour le même ETL, la collecte de la production chaque nuit et celle du test chaque dimanche — sans copie de la tâche. Une planification qui nomme un préréglage absent de la tâche s'exécute avec les valeurs propres de la tâche, et l'éditeur refuse de l'enregistrer : *se lance avec un préréglage que la tâche n'a pas*. Supprimer un préréglage dans l'éditeur de tâche supprime les planifications qui se lancent avec lui — voir [Préréglages](./create.md#presets).

Une planification écrite dans un `jobs.toml` plus ancien — sur la tâche elle-même ou sur un préréglage — est lue comme une planification : celle de la tâche sous le nom de la tâche (désactivée si la tâche l'était), celle d'un préréglage sous le même nom, lancée avec ce préréglage.

---

## Planifications manquées \{#missed\}

Une exécution peut ne pas avoir lieu : le serveur était arrêté à ce moment-là, ou l'exécution précédente de la même tâche était encore en cours. Nomaflow contrôle chaque planification active et enregistre chaque manque comme une exécution à l'état **MISSED**, avec l'heure attendue, dans l'historique des exécutions et comme dernière exécution de la tâche. Une règle sur l'événement `missed` peut prévenir quelqu'un — voir [Notifications](../notifications.md).

Le panneau **Planifications manquées** de la page des Tâches (à côté du panneau de rétention) affiche la politique et le dernier contrôle, et **Contrôler maintenant** lance aussitôt un contrôle.

| Réglage | Défaut | Signification |
|---|---|---|
| **Contrôle** | activé | Active ou désactive le contrôle. |
| **Tolérance (min)** | 10 | Une exécution lancée dans ce délai après l'heure attendue — planifiée ou manuelle — compte pour elle. |
| **Intervalle de contrôle (min)** | 5 | La fréquence du contrôle. |
| **Fenêtre arrière (heures)** | 24 | La profondeur maximale d'un contrôle. Une tâche qui ne s'est jamais exécutée n'est contrôlée qu'à partir du démarrage du planificateur. |

La politique s'enregistre dans `jobs.toml`, sous `[meta.missed]`. Une heure manquée n'est enregistrée qu'une fois : un redémarrage ne la signale pas de nouveau.

Une tâche *En attente d'approbation* — ses étapes qui atteignent le serveur n'ont pas encore été approuvées par un superutilisateur, voir [Créer une tâche](./create.md#approval) — ne s'exécute pas sur sa planification : chaque déclenchement est consigné comme une exécution à l'état **CANCELED** qui en donne la raison (*not run (the schedule …)*), et aucune alerte de planification manquée ou de retard n'est levée pour elle. La vue Planning affiche l'étiquette à côté de la tâche.

---

## Suspendre une planification \{#pause\}

| Option | Effet |
|---|---|
| **Active** décochée dans [Planifier une tâche](#schedule-a-job) | Cette planification s'arrête ; les autres planifications de la tâche continuent. |
| **Mettre ses planifications en pause** sur la carte des tâches d'un tableau de bord | Toutes les planifications de la tâche s'arrêtent aussitôt, sans rechargement ; **Reprendre ses planifications** les réactive toutes — sauf si l'une d'elles laisse vide un [paramètre obligatoire](#required). **Exécuter** fonctionne toujours. |
| **Supprimer la planification** | La planification est retirée. |

Une tâche dont toutes les planifications sont désactivées affiche son horaire barré dans la page des Tâches, et ses planifications sous *Planifiées mais désactivées* dans la page Planning.

---

## Mises à jour et paquets \{#upgrade\}

Les horaires d'exécution appartiennent à l'installation. Une mise à jour des applications rafraîchit les étapes d'une tâche livrée mais conserve ses planifications telles que l'installation les a réglées. Les planifications livrées avec les applications sont désactivées, sauf quelques-unes d'entretien — voir [Tâches livrées](../bundled-jobs.md#shipped). Un [paquet de déploiement](../../framework/build/packages.md) conserve les planifications de la cible pour une tâche qu'elle possède déjà, et apporte une nouvelle tâche avec ses planifications désactivées, pour qu'elle ne démarre pas avant d'avoir été vérifiée.

---

## Conseils \{#tips\}

- Étaler les tâches lourdes sur la nuit (02:00, 02:30, 03:00) plutôt que de toutes les lancer à minuit.
- Préférer `15 * * * *` à `0 * * * *` pour les tâches horaires : beaucoup d'autres systèmes s'exécutent à l'heure pile.
- Utiliser un nom de fuseau horaire, jamais un décalage fixe, pour suivre l'heure d'été.
- Vérifier l'aperçu **Prochaines exécutions** après chaque modification : c'est le moyen le plus rapide de repérer un mauvais jour.
