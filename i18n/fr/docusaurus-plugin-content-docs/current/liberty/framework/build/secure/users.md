---
title: Utilisateurs
description: "Liberty Next → Administrer → Accès → Utilisateurs : ajouter des utilisateurs locaux ou des comptes qui se connectent par le SSO seulement, retrouver les comptes OpenID Connect et les rôles que donne leur fournisseur, attribuer des rôles, dupliquer, désactiver ou supprimer un compte, réinitialiser les mots de passe."
keywords: [Liberty Framework, utilisateurs, Accès, utilisateur local, utilisateur OIDC, authentification unique, SSO, mot de passe, dupliquer un utilisateur, désactiver un utilisateur, supprimer un utilisateur, superutilisateur, attribution de rôles]
---

# Utilisateurs

Un **utilisateur** dans Liberty est l'identité qui se connecte et porte des rôles. **Liberty Next → Administrer → Accès → Utilisateurs** est l'endroit où se créent les utilisateurs locaux, où apparaissent les comptes qui se connectent par OpenID Connect, où s'attribuent les rôles, et où un compte se duplique, se désactive ou se supprime.

La même page gère les deux stockages d'identité (TOML / base de données) et les deux sources d'identité (locale / OpenID Connect). Les différences portent sur **les champs modifiables** : un compte qui se connecte par l'authentification unique n'a pas de mot de passe ici (il appartient au fournisseur).

---

## L'onglet Utilisateurs

<svg viewBox="0 0 1200 430" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accu-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accu-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accu-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accu-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="358" rx="14" fill="url(#accu-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Accès</text>
  <rect x="821" y="32" width="139" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="890.5" y="46.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⟳ Recharger la config</text>
  <rect x="240.0" y="62" width="233.33333333333334" height="38" rx="8" fill="rgba(168,85,247,0.10)" stroke="#4a9eff" strokeWidth="1.2"/>
  <rect x="250.0" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="278.0" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Utilisateurs</text>
  <text x="278.0" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Les comptes, leurs rôles et attributs</text>
  <rect x="483.33333333333337" y="62" width="233.33333333333334" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="493.33333333333337" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#a855f7" strokeWidth="1"/>
  <text x="521.3333333333334" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Rôles</text>
  <text x="521.3333333333334" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce que chaque rôle peut ouvrir…</text>
  <rect x="726.6666666666667" y="62" width="233.33333333333334" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="736.6666666666667" y="71" width="20" height="20" rx="5" fill="rgba(255,255,255,0.05)" stroke="#4ade80" strokeWidth="1"/>
  <text x="764.6666666666667" y="79" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Vérifier un utilisateur</text>
  <text x="764.6666666666667" y="92" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Ce qu'une personne peut utiliser…</text>
  <rect x="240" y="119" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M242.5,124.5 L244.8,126.8 L248.8,122" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="257" y="128" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Afficher les utilisateurs désactivés (1)</text>
  <rect x="820" y="114" width="140" height="22" rx="5" fill="url(#accu-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="890.0" y="128.5" fill="#e2e8f0" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Ajouter un utilisateur</text>
  <rect x="240" y="146" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="166" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">admin — Admin User</text>
  <rect x="256" y="174" width="85" height="15" rx="7.5" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="298.5" y="184.7" fill="#fb923c" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">superutilisateur</text>
  <rect x="346" y="174" width="39" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="365.5" y="184.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">admin</text>
  <rect x="240" y="202" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="222" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">jsmith — John Smith</text>
  <rect x="256" y="230" width="72" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="292.0" y="240.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager</text>
  <text x="337" y="241" fill="#94a3b8" fontSize="8" fontFamily="ui-monospace, monospace">company=00001,00050</text>
  <rect x="240" y="258" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="278" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">asmith — Ann Smith</text>
  <rect x="256" y="286" width="30" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="271.0" y="296.7" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">SSO</text>
  <rect x="291" y="286" width="72" height="15" rx="7.5" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="327.0" y="296.7" fill="#c084fc" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">auditor · SSO</text>
  <rect x="368" y="286" width="43" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="389.5" y="296.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">reader</text>
  <rect x="240" y="314" width="720" height="50" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="334" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">bmartin — Bob Martin</text>
  <rect x="256" y="342" width="55" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="283.5" y="352.7" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">désactivé</text>
  <rect x="316" y="342" width="43" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="337.5" y="352.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">reader</text>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Trois onglets</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">utilisateurs, rôles, vérification</text>
  <line x1="200" y1="83.0" x2="240" y2="80" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Utilisateurs désactivés</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">listés, ou masqués d'un clic</text>
  <line x1="200" y1="157.0" x2="240" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="20" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Un clic sur une ligne</text>
  <text x="30" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ouvre l'utilisateur</text>
  <line x1="200" y1="237.0" x2="256" y2="218" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="20" y="320" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="335" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Authentification unique</text>
  <text x="30" y="348" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un rôle du fournisseur</text>
  <line x1="200" y1="337.0" x2="310" y2="294" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="1000" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ajouter un utilisateur</text>
  <text x="1010" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">local, ou SSO seulement</text>
  <line x1="1000" y1="147.0" x2="960" y2="125" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="1000" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rôles, attributs</text>
  <text x="1010" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">sous le nom</text>
  <line x1="1000" y1="267.0" x2="560" y2="241" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
  <rect x="1000" y="350" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="365" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Désactivé</text>
  <text x="1010" y="378" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ne peut plus se connecter</text>
  <line x1="1000" y1="367.0" x2="310" y2="350" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accu-arrow)"/>
</svg>

Chaque ligne affiche l'identifiant et le nom complet, puis les pastilles et les attributs de périmètre de données (`company=00001,00050`). Un clic sur la ligne ouvre l'utilisateur. Dès qu'un compte est désactivé, **Afficher les utilisateurs désactivés (n)** apparaît au-dessus de la liste, coché : décoché, les comptes désactivés disparaissent de la liste.

| Pastille | Signification |
|---|---|
| **superutilisateur** (orange) | Passe outre chaque vérification de permission. |
| **désactivé** | Le compte ne peut plus se connecter — voir [Désactiver et réactiver](#deactivate). |
| **SSO** | Le compte se connecte par l'authentification unique (OpenID Connect). |
| **rôle · SSO** (violet) | Un rôle donné par le fournisseur d'identité, revu à chaque connexion — voir [Rôles venant du fournisseur](./sign-in.md#oidc-roles). |
| **(aucun rôle)** | Aucun rôle attribué et pas de superutilisateur — l'utilisateur se connecte mais ne voit rien. |
| **Noms de rôles** (bleu) | Chaque rôle donné dans Liberty, une pastille par rôle. |

---

## Ajouter un utilisateur local

Cliquer sur **＋ Ajouter un utilisateur**. La fenêtre **Ajouter un utilisateur** s'ouvre, tous les champs vides : Identifiant, puis Nom complet et E-mail côte à côte, Rôles, Attributs de périmètre de données, les cases **Actif** et **superutilisateur**, **Se connecte par le SSO seulement (sans mot de passe)**, le Mot de passe et **Demander un nouveau mot de passe à la prochaine connexion**.

<svg viewBox="0 0 1200 480" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accd-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accd-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accd-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="440" rx="14" fill="url(#accd-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="280" y="50" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">◎ Ajouter un utilisateur</text>
  <line x1="220" y1="64" x2="980" y2="64" stroke="#1f2937" strokeWidth="1"/>
  <text x="280" y="84" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFIANT</text>
  <rect x="280" y="90" width="640" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="104.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">jsmith</text>
  <text x="280" y="130" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM COMPLET</text>
  <rect x="280" y="136" width="314.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="150.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">John Smith</text>
  <text x="606.0" y="130" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <rect x="606.0" y="136" width="314.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="150.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">jsmith@example.com</text>
  <text x="280" y="176" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RÔLES</text>
  <rect x="280" y="184" width="94" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="327.0" y="196.2" fill="#4a9eff" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager  ×</text>
  <rect x="382" y="182" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="392" y="196.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ajouter un rôle  ▾</text>
  <text x="280" y="222" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ATTRIBUTS DE PÉRIMÈTRE DE DONNÉES</text>
  <rect x="280" y="228" width="150" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="242.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">company</text>
  <rect x="438" y="228" width="450" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="448" y="242.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">00001, 00050</text>
  <text x="908" y="243" fill="#94a3b8" fontSize="11" textAnchor="middle" fontFamily="system-ui, sans-serif">×</text>
  <rect x="280" y="256" width="170" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="270.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Ajouter un attribut…  ▾</text>
  <rect x="280" y="291" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M282.5,296.5 L284.8,298.8 L288.8,294" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="297" y="300" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Actif</text>
  <rect x="349.0" y="291" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="366.0" y="300" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">superutilisateur</text>
  <rect x="280" y="315" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="297" y="324" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Se connecte par le SSO seulement (sans mot de passe)</text>
  <text x="280" y="348" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOT DE PASSE</text>
  <rect x="280" y="354" width="640" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="368.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">••••••••••</text>
  <rect x="280" y="387" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M282.5,392.5 L284.8,394.8 L288.8,390" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="297" y="396" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Demander un nouveau mot de passe à la prochaine connexion (celui saisi ici est temporaire)</text>
  <line x1="220" y1="412" x2="980" y2="412" stroke="#1f2937" strokeWidth="1"/>
  <rect x="880" y="424" width="80" height="22" rx="5" fill="url(#accd-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="920.0" y="438.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Enregistrer</text>
  <rect x="813" y="424" width="59" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="842.5" y="438.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="20" y="90" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="105" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Identité</text>
  <text x="30" y="118" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">identifiant, nom, e-mail</text>
  <line x1="200" y1="107.0" x2="280" y2="101" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="20" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Rôles</text>
  <text x="30" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">choisis dans la liste</text>
  <line x1="200" y1="197.0" x2="280" y2="193" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Attributs de périmètre</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">alimentent les règles des rôles</text>
  <line x1="200" y1="267.0" x2="280" y2="239" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="20" y="330" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="345" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">SSO seulement</text>
  <text x="30" y="358" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">lié à la première connexion</text>
  <line x1="200" y1="347.0" x2="280" y2="320" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Actif, superutilisateur</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">connexion ; toutes les permissions</text>
  <line x1="1000" y1="297.0" x2="459.6" y2="296" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
  <rect x="1000" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Mot de passe temporaire</text>
  <text x="1010" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">changé à la prochaine connexion</text>
  <line x1="1000" y1="397.0" x2="754.6" y2="392" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accd-arrow)"/>
</svg>

### Champs

| Champ | Requis | Notes |
|---|---|---|
| **Identifiant** | oui | Lettres, chiffres, soulignés, points et tirets. Sert d'identifiant de connexion, de sujet JWT et d'identité d'audit. **Immuable** après création. |
| **Nom complet** | non | Le nom d'affichage montré dans les en-têtes et les colonnes d'audit. |
| **E-mail** | non | Où un lien *Mot de passe oublié ?* est envoyé (voir [plus bas](#forgot)), et l'adresse des notifications. |
| **Mot de passe** | oui (pour les nouveaux utilisateurs, sauf SSO seulement) | Au moins 8 caractères. Enregistré sous forme de hachage Argon2id, jamais relisible. Laisser vide en modification pour conserver le mot de passe actuel. |
| **Se connecte par le SSO seulement (sans mot de passe)** | nouveaux comptes uniquement | Pas de mot de passe local : le compte est relié à la personne à sa première connexion par OpenID Connect (même nom d'utilisateur). Le mot de passe et la case du mot de passe temporaire disparaissent alors. |
| **Demander un nouveau mot de passe à la prochaine connexion** | coché par défaut pour un nouvel utilisateur | Le mot de passe saisi ici est temporaire : l'utilisateur choisit le sien à la première connexion (voir [plus bas](#first-sign-in)). Comptes locaux uniquement. |
| **Rôles** | non | Sélecteur de pastilles — taper ou choisir dans la liste. La liste contient chaque rôle configuré sous l'onglet Rôles. Les droits de plusieurs rôles s'additionnent — voir [Rôles prédéfinis](./roles-and-permissions.md#predefined). |
| **Actif** | oui (coché par défaut) | Décoché, l'utilisateur ne peut pas se connecter — voir [Désactiver et réactiver](#deactivate). |
| **Superutilisateur** | non | Activé, passe outre chaque vérification de permission et chaque périmètre de données. À utiliser avec parcimonie. |
| **Comptes sur les applications** | non | Présent quand le connecteur d'une application nomme ses utilisateurs à son serveur : le nom de l'utilisateur sur ce serveur — voir [plus bas](#accounts). |
| **Attributs de périmètre de données** | non | Paires clé / valeur lues par le périmètre de données des rôles — voir [plus bas](#attributes). |

Cliquer sur **Enregistrer** — l'utilisateur est créé et la fenêtre se ferme. Le nouvel utilisateur apparaît en tête de liste.

### Endpoints en coulisses

| Action | Endpoint |
|---|---|
| Création | `POST /admin/access/users` |
| Mise à jour | `PATCH /admin/access/users/{username}` |
| Changement de mot de passe | `POST /admin/access/users/{username}/password` |
| Duplication | `POST /admin/access/users/{username}/duplicate` |
| Désactivation / réactivation | `PATCH /admin/access/users/{username}` avec `is_active` |
| Suppression | `DELETE /admin/access/users/{username}` |

Le backend TOML écrit dans `config/auth.toml` de façon atomique ; le backend DB commit dans `ly2_users` / `ly2_user_roles`. Dans les deux cas, le changement prend effet immédiatement — l'utilisateur peut se connecter tout de suite avec le nouveau mot de passe.

---

## Modifier un utilisateur existant

Un clic sur une ligne ouvre l'éditeur avec les valeurs courantes ; son en-tête porte **Dupliquer**, **Désactiver** (ou **Réactiver**) et **Supprimer** — voir [plus bas](#duplicate).

| Champ | Modifiable | Notes |
|---|---|---|
| **Identifiant** | non | Fixé à la création. |
| **Nom complet** / **E-mail** | oui | Modification libre — pour un compte en authentification unique, ils sont repris du fournisseur à chaque connexion. |
| **Nouveau mot de passe (facultatif)** | oui (utilisateurs locaux uniquement) | Laisser vide pour conserver le mot de passe actuel. Un nouveau mot de passe (8 caractères ou plus) est appliqué à l'enregistrement. |
| **Rôles** | oui | Ajouter / retirer des pastilles. |
| **Actif** | oui | Décoché puis enregistré, le compte est désactivé — comme avec **Désactiver**. |
| **Superutilisateur** | oui | Cocher ou décocher pour accorder ou retirer le statut de superutilisateur. |
| **Attributs de périmètre de données** | oui | Voir [plus bas](#attributes). |

Les enregistrements passent par `PATCH /admin/access/users/{username}` pour les propriétés et par `POST /admin/access/users/{username}/password` quand un nouveau mot de passe a été saisi.

:::tip[Quand l'utilisateur est connecté]
Les nouveaux rôles, attributs ou un nouveau mot de passe s'appliquent au prochain **renouvellement** de la session (dans la durée de vie du jeton d'accès — une heure par défaut) ou après une déconnexion et une reconnexion. Un compte désactivé est refusé aussitôt, quel que soit le jeton qu'il présente — voir [Désactiver et réactiver](#deactivate).
:::

---

## Dupliquer, désactiver, supprimer \{#duplicate\}

<svg viewBox="0 0 1200 470" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="accm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="accm-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="accm-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="accm-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="440" rx="14" fill="url(#accm-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="34" width="720" height="40" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="256" y="59" fill="#4a9eff" fontSize="11" fontFamily="system-ui, sans-serif">◎</text>
  <text x="272" y="59" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">jsmith</text>
  <rect x="875" y="43" width="69" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="909.5" y="57.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Supprimer</text>
  <rect x="782" y="43" width="85" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="824.5" y="57.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⊘ Désactiver</text>
  <rect x="694" y="43" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="734.0" y="57.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">⧉ Dupliquer</text>
  <rect x="340" y="92" width="520" height="356" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="356" y="116" fill="#e2e8f0" fontSize="11.5" fontWeight="700" fontFamily="system-ui, sans-serif">⧉ Dupliquer jsmith</text>
  <line x1="340" y1="128" x2="860" y2="128" stroke="#1f2937" strokeWidth="1"/>
  <rect x="356" y="138" width="488" height="96" rx="7" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="368" y="156" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Copié depuis jsmith :</text>
  <text x="368" y="176" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Rôles :</text>
  <rect x="407.32" y="165" width="72" height="15" rx="7.5" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="443.32" y="175.7" fill="#4a9eff" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">sales_manager</text>
  <text x="368" y="196" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">Attributs de périmètre de données :</text>
  <rect x="540.6" y="185" width="47" height="15" rx="7.5" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="564.1" y="195.7" fill="#94a3b8" fontSize="7.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">company</text>
  <text x="368" y="214" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Non copiés : le mot de passe, les jetons et clients connectés,</text>
  <text x="368" y="226" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">les vues enregistrées et notifications. Le nouveau compte est actif.</text>
  <text x="356" y="252" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IDENTIFIANT</text>
  <rect x="356" y="258" width="488" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="366" y="272.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">mdupont</text>
  <text x="356" y="296" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NOM COMPLET</text>
  <rect x="356" y="302" width="238.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="366" y="316.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Marie Dupont</text>
  <text x="606.0" y="296" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">E-MAIL</text>
  <rect x="606.0" y="302" width="238.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="616.0" y="316.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">mdupont@example.com</text>
  <text x="356" y="340" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">MOT DE PASSE (FACULTATIF)</text>
  <rect x="356" y="346" width="488" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="366" y="360.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif"></text>
  <text x="356" y="384" fill="#94a3b8" fontSize="7.5" fontFamily="system-ui, sans-serif">Vide : pas de mot de passe ici — le compte se connecte par l'authentification unique (OIDC).</text>
  <line x1="340" y1="400" x2="860" y2="400" stroke="#1f2937" strokeWidth="1"/>
  <rect x="700" y="414" width="59" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="729.5" y="428.5" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">Annuler</text>
  <rect x="767" y="414" width="69" height="22" rx="5" fill="url(#accm-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="801.5" y="428.5" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Dupliquer</text>
  <rect x="20" y="6" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="21" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Dupliquer</text>
  <text x="30" y="34" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">mêmes rôles, périmètre, statut</text>
  <line x1="200" y1="23.0" x2="714.0" y2="43" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Ce qui est copié</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">et ce qui ne l'est pas</text>
  <line x1="200" y1="177.0" x2="356" y2="186" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="20" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Le nouveau compte</text>
  <text x="30" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">son nom et son e-mail</text>
  <line x1="200" y1="277.0" x2="356" y2="270" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="20" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Sans mot de passe</text>
  <text x="30" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">un compte SSO</text>
  <line x1="200" y1="377.0" x2="356" y2="358" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="1000" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Désactiver · Réactiver</text>
  <text x="1010" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">tous les jetons refusés</text>
  <line x1="1000" y1="127.0" x2="824.5" y2="65" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="1000" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Supprimer</text>
  <text x="1010" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">après confirmation</text>
  <line x1="1000" y1="207.0" x2="919.5" y2="65" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Pas sur votre compte</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ni le dernier superutilisateur</text>
  <line x1="1000" y1="297.0" x2="854.5" y2="65" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#accm-arrow)"/>
</svg>

### Dupliquer un utilisateur

**Dupliquer** ouvre *Dupliquer …* : l'**Identifiant**, le **Nom complet**, l'**E-mail** et le **Mot de passe (facultatif)** du nouveau compte. La fenêtre indique ce qui est copié — les rôles (avec l'accès développeur qu'ils donnent), les attributs de périmètre de données (les sociétés…, les comptes sur les applications) et le statut de superutilisateur — et ce qui ne l'est pas : *Non copiés : le mot de passe, les jetons et clients connectés, les vues enregistrées et notifications. Le nouveau compte est actif.* Sans mot de passe, le compte se connecte par l'authentification unique, comme à la création ; avec un mot de passe, **Demander un nouveau mot de passe à la prochaine connexion** s'applique.

### Désactiver et réactiver \{#deactivate\}

**Désactiver** s'applique immédiatement — sans enregistrer les autres changements de la fenêtre. Le compte ne peut plus se connecter : son mot de passe, l'authentification unique, un jeton de rafraîchissement, un jeton personnel (MCP), un jeton d'API et les clients connectés par son intermédiaire sont tous refusés à leur prochain usage ; une session ouverte prend donc fin dans l'heure. Rôles, attributs et historique sont conservés ; la liste signale le compte *désactivé*. **Réactiver** le rétablit tel quel.

### Supprimer \{#remove\}

**Supprimer**, après confirmation : *Le compte … est supprimé, avec les clients qu'il a connectés (MCP). Ses vues enregistrées, ses notifications et les tâches de bascule qui le nomment restent. Pour garder le compte, désactivez-le plutôt.*

**Désactiver** et **Supprimer** sont refusés sur son propre compte (*Pas sur votre propre compte.*) et sur le dernier superutilisateur actif (*Le dernier superutilisateur actif : l'installation n'en aurait plus.*) ; le serveur refuse aussi de retirer le statut de superutilisateur au dernier.

En ligne de commande : `liberty-admin duplicate-user <source> <username>`, `liberty-admin disable-user`, `liberty-admin enable-user`, `liberty-admin delete-user` ([CLI](../../../references/cli.md#liberty-admin)).

### Un nom réutilisé désigne un autre compte \{#same-name\}

Un compte supprimé puis recréé sous le même nom est un autre compte : chaque compte porte une clé qui lui est propre, et les jetons émis pour la personne supprimée — rafraîchissement, personnel (MCP), API, réinitialisation du mot de passe, clients connectés — sont refusés pour le nouveau compte. La nouvelle personne crée les siens.

---

## Un nouveau mot de passe à la première connexion \{#first-sign-in\}

Un compte créé — ou réinitialisé par un administrateur — avec **Demander un nouveau mot de passe à la prochaine connexion** s'ouvre sur *Choisissez votre mot de passe* : le mot de passe temporaire, le nouveau (8 caractères ou plus) et sa confirmation. Tant que ce n'est pas fait, le serveur refuse tout appel sauf le changement lui-même (HTTP 403 *password change required*) : le mot de passe temporaire ne sert à rien d'autre, ni par la page ni par l'API. Le nouveau mot de passe prend effet aussitôt — sans nouvelle connexion. En ligne de commande : `liberty-admin create-user … --must-change`, `liberty-admin set-password … --must-change`. Un compte OIDC n'est jamais concerné (son mot de passe est celui du fournisseur d'identité).

## Mot de passe oublié \{#forgot\}

Quand le SMTP est configuré (*Liberty Next → Administrer → App*, notifications), la page de connexion affiche **Mot de passe oublié ?**. L'utilisateur indique **son identifiant et l'e-mail du compte** ; quand les deux correspondent à un compte local actif, un lien est envoyé à cette adresse. Le lien sert **une seule fois et pendant une heure** — il est lié au mot de passe pour lequel il a été émis : tout changement de mot de passe, la réinitialisation comprise, l'annule. La page répond la même chose que les deux correspondent ou non : elle ne révèle jamais qui a un compte ; les demandes sont limitées par adresse. Le lien pointe vers **Adresse publique** (*App*, `[app] public_url`) — à renseigner quand les utilisateurs passent par un proxy inverse ou un autre nom ; vide, l'adresse du navigateur est utilisée.

## Comptes sur les applications \{#accounts\}

Une application peut appeler un serveur qui travaille pour chaque utilisateur Liberty sous son propre nom — c'est ainsi que NomaUBL, par l'[en-tête d'utilisateur représenté](../../connectors.md#api-acting-user) de son connecteur, lit la boîte de réception et les droits de chacun. Quand un utilisateur porte un autre nom sur ce serveur, **Comptes sur les applications**, dans la fiche de l'utilisateur, le reçoit : un champ par application dont le connecteur nomme ses utilisateurs (*Le nom de l’utilisateur sur le serveur qu’appelle chaque application, quand il diffère de son nom ici (le serveur doit le connaître). Vide : son nom d’utilisateur ici.*). Vide, le champ affiche le nom d'utilisateur envoyé ; pour un connecteur qui signe un jeton par utilisateur et n'a pas ce repli, *aucun : cette application ne peut pas le nommer*.

La valeur est conservée parmi les attributs de l'utilisateur, sous le nom que lit le connecteur.

---

## Attributs de périmètre de données \{#attributes\}

Le [périmètre de données](./roles-and-permissions.md#data-scope) d'un rôle peut prendre ses valeurs chez l'utilisateur au lieu de les lister : une règle *Company (CO) = user.company* permet à un seul rôle de servir toutes les filiales, chaque utilisateur voyant ses propres sociétés.

Dans la fiche de l'utilisateur, **Attributs de périmètre de données** contient une ligne par attribut : une clé (`company`) et une valeur (`00001, 00050` — une virgule forme une liste). **Ajouter un attribut…** propose les clés déjà utilisées par les rôles. Un utilisateur qui n'a pas l'attribut qu'une règle demande ne voit aucune ligne au travers de cette règle.

La liste des utilisateurs affiche les attributs sur chaque carte (`company=00001,00050`), et l'utilisateur les retrouve, avec son périmètre de données en clair, dans sa fenêtre **Profil**. Un utilisateur qui détient `mcp:use` ou `token:api` y trouve aussi un onglet **Jetons d'accès** — voir [Connecter Claude (MCP)](../../mcp.md#token) et [Un jeton pour un autre système](./sign-in.md#api-token). En ligne de commande : `liberty-admin set-attributes alice company=00001,00050`.

---

## Comptes en authentification unique \{#sso\}

Un compte qui se connecte par OpenID Connect est retrouvé, relié ou créé à sa première connexion — voir [Se connecter → Ce qui se passe à la connexion OIDC](./sign-in.md#oidc-account). Liberty garde **un seul compte par personne** : une personne qui a déjà un compte — même nom d'utilisateur, sinon même e-mail vérifié — y est reliée et se connecte ensuite par l'authentification unique ; un mot de passe local éventuel est supprimé.

La liste signale ces comptes par **SSO**, et chaque rôle donné par le fournisseur par **rôle · SSO** (*donné par le fournisseur d'identité (authentification unique) : revu à chaque connexion*). Leur éditeur est le même, à ces différences près :

| Champ | Notes |
|---|---|
| **Identifiant** | Fixé, comme pour un compte local. |
| **Nom complet** / **E-mail** | Repris des claims du fournisseur à chaque connexion : les modifier chez le fournisseur. |
| **Mot de passe** | Aucun ici : le fournisseur le détient. |
| **Rôles** | Les rôles donnés ici restent. Ceux que donne le fournisseur sont ajoutés à chaque connexion, et retirés dès qu'il ne les envoie plus. |
| **Actif** | Décoché, la connexion est refusée même avec des jetons valides du fournisseur : *Votre compte est désactivé. Adressez-vous à un administrateur.* |
| **Superutilisateur** | Comme pour un compte local. |

**Arrivée d'une nouvelle personne.** Avec des rôles venant du fournisseur ou des **Rôles donnés à un compte créé** (voir [Se connecter](./sign-in.md#oidc-roles)), la personne arrive avec ses rôles. Sinon, son compte est créé sans rôle : elle se connecte mais ne voit rien tant qu'un rôle ne lui est pas donné ici. Pour préparer un compte avant la première connexion, l'ajouter avec **Se connecte par le SSO seulement (sans mot de passe)**, le nom d'utilisateur qu'envoie le fournisseur et ses rôles : il est relié à la première connexion.

---

## Flux types

### Accueillir un nouvel utilisateur local

1. *Liberty Next → Administrer → Accès → Utilisateurs → ＋ Ajouter un utilisateur*.
2. Identifiant = identifiant d'entreprise, mot de passe = une valeur provisoire, e-mail = son adresse.
3. Attribuer les rôles de son équipe (`analyst`, `reporter`…).
4. Enregistrer.
5. Lui transmettre les identifiants temporaires par le canal habituel de l'entreprise.
6. À la connexion, la page *Choisissez votre mot de passe* s'ouvre — avec **Demander un nouveau mot de passe à la prochaine connexion** coché (par défaut), rien d'autre n'est accessible tant que le mot de passe n'est pas changé.

### Accueillir un utilisateur en authentification unique

1. Avec des rôles associés depuis le fournisseur, rien à faire : la personne se connecte et reçoit ses rôles.
2. Sinon, préparer le compte à l'avance (**Se connecte par le SSO seulement (sans mot de passe)** et ses rôles), ou la laisser se connecter une fois puis lui attribuer ses rôles dans *Liberty Next → Administrer → Accès → Utilisateurs*.
3. [Vérifier un utilisateur](./check-a-user.md) présente ce qu'elle peut utiliser.

### Créer un compte sur le modèle d'un collègue

1. Ouvrir le collègue, **Dupliquer**.
2. Saisir l'identifiant, le nom, l'e-mail — et un mot de passe, ou aucun pour l'authentification unique.
3. **Dupliquer** : le nouveau compte reçoit les rôles, les attributs et le statut de superutilisateur du collègue.

### Changer le mot de passe d'un utilisateur (en tant qu'administrateur)

1. *Liberty Next → Administrer → Accès → Utilisateurs*, cliquer sur l'utilisateur.
2. Saisir le nouveau mot de passe dans **Nouveau mot de passe** (8 caractères ou plus) ; cocher **Demander un nouveau mot de passe à la prochaine connexion** pour qu'il soit temporaire.
3. Enregistrer.
4. Prévenir l'utilisateur. Il se connecte avec le nouveau mot de passe (et, s'il est temporaire, choisit le sien) ; sa session en cours reste valide jusqu'à l'expiration du jeton d'accès.

Avec le SMTP configuré, les utilisateurs peuvent aussi le réinitialiser eux-mêmes — [Mot de passe oublié ?](#forgot).

### Retirer l'accès à un compte

1. Ouvrir l'utilisateur, **Désactiver** : chaque jeton est refusé à son prochain usage et la session ouverte prend fin dans l'heure.
2. Pour mettre fin à toutes les sessions sur-le-champ, changer le secret de signature JWT (`LIBERTY_JWT_SECRET`) et redémarrer : tous les jetons de tous les utilisateurs sont invalidés.
3. Une fois le compte devenu inutile, le **Supprimer**.

---

## Pièges courants

| Erreur | Symptôme | Correction |
|---|---|---|
| Un compte en authentification unique n'a aucun rôle après sa première connexion. | Ni les rôles du fournisseur ni les **Rôles donnés à un compte créé** ne s'appliquent à lui. | Attribuer les rôles ici, ou associer les groupes du fournisseur — voir [Se connecter](./sign-in.md#oidc-roles). |
| Un rôle retiré à un compte en authentification unique revient. | Le fournisseur l'envoie toujours : il est redonné à chaque connexion. | Modifier les groupes de la personne chez le fournisseur, ou l'association. |
| L'e-mail modifié d'un compte en authentification unique revient à la connexion suivante. | Le claim du fournisseur l'emporte à chaque connexion. | Modifier l'e-mail chez le fournisseur. |
| Un changement de rôle ne prend pas effet immédiatement. | La session porte encore les anciens rôles. | Se déconnecter et se reconnecter — ou attendre le renouvellement, dans l'heure. |
| Un utilisateur soumis à un périmètre par attribut ne voit rien. | L'utilisateur n'a pas de valeur pour l'attribut lu par la règle. | L'ajouter dans **Attributs de périmètre de données**. |
| **Désactiver** ou **Supprimer** est grisé. | C'est son propre compte, ou le dernier superutilisateur actif. | Un autre administrateur s'en charge, ou un autre superutilisateur est créé d'abord. |
| Passer un utilisateur en superutilisateur pour combler un manque de permission. | Cela fonctionne, mais lève tous les contrôles — y compris ceux qui devraient s'appliquer. | Ajouter plutôt la permission manquante à l'un de ses rôles — [Vérifier un utilisateur](./check-a-user.md) la nomme. |

---

## Suite

- [Rôles et permissions](./roles-and-permissions.md) — ce qu'il faut attribuer une fois l'utilisateur créé.
- [Vérifier un utilisateur](./check-a-user.md) — ce qu'une personne peut utiliser, entrée par entrée.
- [Se connecter](./sign-in.md) — comment les utilisateurs s'authentifient.
- [Secrets chiffrés](./encrypted-secrets.md) — le switch 🔒 pour les identifiants ailleurs dans le framework.
