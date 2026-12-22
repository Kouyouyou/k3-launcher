<div align="center">

<img src="assets/app.png" alt="Logo K3 Launcher" width="88" height="88" />

# K3 Launcher

**Launcher Roblox multi-comptes pour Windows conçu pour le farm AFK Simulator 24h/24.**

[![Version](https://img.shields.io/badge/Version-v1.0.5-0057e7?style=flat-square)](https://k3launcher.com/download)
[![Plateforme](https://img.shields.io/badge/Plateforme-Windows%2010%20%2F%2011%20x64-0f1b33?style=flat-square)](https://k3launcher.com/download)
[![Taille](https://img.shields.io/badge/Installateur-15.5%20Mo-334563?style=flat-square)](https://k3launcher.com/dl/K3Launcher-Setup-1.0.5.exe)
[![Langues](https://img.shields.io/badge/Langues-23-0057e7?style=flat-square)](https://k3launcher.com/fr/)
[![Discord](https://img.shields.io/badge/Discord-Rejoindre-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/UMWckf6YMG)

[**Télécharger v1.0.5**](https://k3launcher.com/dl/K3Launcher-Setup-1.0.5.exe) · [**Site officiel**](https://k3launcher.com/fr/) · [**Notes de patch**](https://k3launcher.com/fr/changelog) · [**Discord**](https://discord.gg/UMWckf6YMG) · [**English**](README.md)

<br />

<img src="assets/banner.png" alt="Aperçu K3 Launcher v1.0.5 — Mode Invisible, 4 thèmes, K3 Remote" width="100%" />

</div>

---

> **Note :** Ce dépôt est la **page vitrine, documentation et suivi des bugs** publique de K3 Launcher. Le logiciel de bureau est propriétaire (code source fermé) : vous pouvez télécharger l'installateur officiel sur [k3launcher.com](https://k3launcher.com/download) et vérifier son intégrité grâce à l'empreinte SHA-256 ci-dessous.

## Client Roblox officiel vs K3 Launcher

| Fonctionnalité | Client Roblox officiel | K3 Launcher |
| --- | --- | --- |
| Plusieurs comptes simultanés | 1 compte par PC | **Comptes illimités en 1 clic** |
| Farm masqué sans fenêtre | Fenêtres visibles uniquement | **Mode Invisible** (masqué & muet, jusqu'à 3,7× plus léger) |
| Protection contre le kick d'inactivité | Expulsion en cas d'inactivité | **Anti-Kick intégré** |
| Récupération après crash / déconnexion | Relance manuelle | **Auto-Rejoin automatique** |
| Auto-Clicker intégré | Non inclus | **Jusqu'à 20 CPS** avec pause automatique hors Roblox |
| Serveurs vides & regroupement | Défilement manuel | **Recherche serveurs vides**, liens privés chiffrés & **Auto-Regroup en 1 clic** |
| Limites FPS, CPU & RAM par compte | Réglage graphique global | **Limites FPS, graphismes, CPU, RAM & taille de fenêtre par compte** |
| Contrôle depuis le téléphone | Écran PC obligatoire | **App mobile K3 Remote** (Lancer, Instances, Aperçu en direct, Événements) |
| Langues & thèmes | Interface standard | **23 langues** (app & site) et **4 thèmes intégrés** |

## Fonctionnalités

### Fonctions principales (Bêta gratuite — sans carte bancaire)
- **Multi-Instance :** Lancez et gérez plusieurs comptes Roblox en même temps depuis une seule fenêtre claire, avec réorganisation par glisser-déposer et préréglages modifiables.
- **Auto-Clicker intégré :** Jusqu'à 20 CPS (intervalle min 50 ms), préréglages rapides (Rapide, Naturel, Maintien, Lent), variation aléatoire, clics simple/double/maintien, capture de coordonnées `(X, Y)`, pause automatique de sécurité hors Roblox et raccourci global personnalisable (Mouse4/Mouse5 inclus).
- **Explorateur de serveurs rapide :** Filtrez les serveurs vides à faible ping, ouvrez des liens de serveurs privés chiffrés et regroupez tous vos alts sur le même serveur en 1 clic (**Auto-Regroup**).
- **Contrôles de performance fenêtrés :** Limite FPS par compte, niveau graphique, taille de fenêtre, gestion audio (muet / 0–10 / Main uniquement) et limites CPU.
- **Social & Profil :** Statistiques de temps de jeu, liste d'amis en direct, ajout auto des alts, badges de profil cliquables, **comptes à rebours d'Événements** et **Chat Amis** intégré.
- **Thèmes & langues :** 4 thèmes intégrés (*Default*, *Linear Dark*, *Hum*, *Matcha Paper*) et **23 langues** avec prise en charge droite-à-gauche (arabe).
- **Discord Rich Presence :** Statut en direct avec boutons cliquables Discord et Site web (désactivable dans les Paramètres).

### Automatisation Pro (Bientôt disponible)
- **Mode Invisible (Headless) :** Faites tourner vos alts Roblox cachés et muets hors écran avec un aperçu LIVE à `0,1 s` dans K3 — mesuré jusqu'à **3,7× plus léger** en CPU et RAM que des fenêtres visibles (4 sessions limitées à 30 FPS ; les gains varient selon le jeu et le PC).
- **Anti-Kick & Auto-Rejoin :** Empêche les expulsions d'inactivité et reconnecte automatiquement vos instances après un crash ou une déconnexion.
- **Limitation RAM par instance :** Gardez la consommation mémoire sous contrôle pour chaque compte.
- **Explorateur de communautés :** Rejoindre automatiquement des groupes et aimer des jeux sur vos comptes.
- **Application mobile K3 Remote :** Contrôlez votre PC depuis iOS ou Android (lancement en 1 tap, Instances, Aperçu Headless en direct 5 s et alertes Événements).

## Téléchargement & vérification (v1.0.5)

| Fichier | Version | Plateforme | Taille |
| --- | --- | --- | --- |
| [`K3Launcher-Setup-1.0.5.exe`](https://k3launcher.com/dl/K3Launcher-Setup-1.0.5.exe) | `v1.0.5` (`2026-12-22`) | Windows 10 / 11 (64 bits) | `15,5 Mo` (sans droits admin) |

**Empreinte SHA-256 :**
```text
a7537f459c63142a5e2bd0ed891921ee8214d78c133fe5a016c773c4d0b23465
```

Vérifiez l'installateur téléchargé avec PowerShell :
```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\K3Launcher-Setup-1.0.5.exe" -Algorithm SHA256).Hash.ToLower()
```

> **Note Windows SmartScreen :** Les installateurs bêta ne sont pas encore signés commercialement ; Windows peut afficher un avertissement SmartScreen. Vérifiez que l'empreinte SHA-256 correspond ci-dessus, puis cliquez sur **Informations complémentaires → Exécuter quand même**.

## Sécurité & confidentialité

- **Coffre local prioritaire :** Vos sessions Roblox (cookies `.ROBLOSECURITY`), identifiants et liens privés restent strictement sur votre PC, chiffrés avec **Windows DPAPI** et un code PIN optionnel (4 à 8 chiffres).
- **Aucune injection :** Utilise directement le client Roblox officiel — aucune injection de code, aucune lecture de mémoire de jeu et aucune modification des fichiers du client.
- **Sans publicité ni télémétrie :** L'utilisation locale gratuite n'envoie aucune donnée personnelle vers nos serveurs (seulement une vérification anonyme des mises à jour).
- **Mises à jour vérifiées :** Mise à jour automatique en 1 clic avec contrôle SHA-256 de chaque version.

Détails complets : [Politique de confidentialité](https://k3launcher.com/privacy) · [Conditions d'utilisation](https://k3launcher.com/terms) · [Politique de sécurité](SECURITY.md)

## Dernière version — v1.0.5 (`2026-12-22`)

- **Profil & copie dans Amis** — Cliquez sur le nom d'un ami pour voir son profil ou sur @pseudo pour le copier.
- **Détails des jeux favoris** — Cliquez sur un jeu favori dans Profil pour ouvrir sa fiche Détails du jeu.
- **Choix de comptes dans Détails du jeu** — Lancer depuis Détails du jeu ouvre désormais la fenêtre complète de choix de comptes et d'options.
- **Dernière connexion des amis (Main)** — Enregistre et affiche la dernière connexion hors ligne des amis du compte principal.
- **Synchro du volume en jeu** — La barre de volume Roblox correspond désormais fidèlement au réglage 0–10 du launcher.
- **Amis du compte principal sur mobile** — Correction de la liste d'amis du compte principal qui restait vide ou se réinitialisait sur mobile.

Historique complet dans [CHANGELOG.md](CHANGELOG.md) ou sur [k3launcher.com/fr/changelog](https://k3launcher.com/fr/changelog).

## Langues prises en charge (23)

English · Français · Português · Español · Deutsch · Italiano · Nederlands · Polski · Русский · Türkçe · 简体中文 · 粵語 · 日本語 · 한국어 · Bahasa Indonesia · Tiếng Việt · ไทย · ភាສາខ្មែរ · ລາວ · Bahasa Melayu · မြန်မာ · Tagalog · العربية (RTL)

## FAQ

<details>
<summary><b>K3 Launcher est-il gratuit ?</b></summary>

Oui. Le lancement multi-comptes, l'Auto-Clicker intégré, l'explorateur de serveurs, le Chat Amis, les thèmes et les limites de performance fenêtrées sont gratuits dès maintenant sans carte bancaire. Les fonctions d'automatisation Pro (Mode Invisible, Anti-Kick, Auto-Rejoin, Explorateur de communautés, K3 Remote) seront proposées via un abonnement Pro lancé prochainement.
</details>

<details>
<summary><b>Collectez-vous mes cookies ou mots de passe Roblox ?</b></summary>

Non. Toutes vos sessions Roblox, identifiants et liens privés sont stockés localement sur votre PC et chiffrés avec Windows DPAPI. Ils ne sont jamais envoyés sur nos serveurs.
</details>

<details>
<summary><b>Faut-il les droits administrateur pour l'installer ?</b></summary>

Non. Depuis la v1.0.4, l'installateur Windows fonctionne directement sans élévation administrateur.
</details>

<details>
<summary><b>Où signaler un bug ou proposer une fonctionnalité ?</b></summary>

Ouvrez une issue sur ce dépôt via les [modèles d'issues](.github/ISSUE_TEMPLATE/) ou rejoignez notre [serveur Discord officiel](https://discord.gg/UMWckf6YMG) pour un support rapide avec la communauté et `K3 Assistant`. **Ne publiez jamais de cookies, mots de passe ou clés de licence.**
</details>

## Liens & mentions légales

- Site officiel : [https://k3launcher.com/fr/](https://k3launcher.com/fr/) ([English](https://k3launcher.com/))
- Guide multi-instance : [FR](https://k3launcher.com/fr/multi-instance-roblox) · [EN](https://k3launcher.com/multi-instance-roblox) · [ES](https://k3launcher.com/es/multi-instance-roblox) · [PT-BR](https://k3launcher.com/pt/multi-instance-roblox)
- Page de téléchargement : [https://k3launcher.com/download](https://k3launcher.com/download)
- Notes de patch : [https://k3launcher.com/fr/changelog](https://k3launcher.com/fr/changelog)
- Communauté & support : [Serveur Discord officiel](https://discord.gg/UMWckf6YMG)
- Mentions légales : [Politique de confidentialité](https://k3launcher.com/privacy) · [Conditions d'utilisation](https://k3launcher.com/terms) · [Licence](LICENSE)

---

<div align="center">
<sub>K3 Launcher est une application de bureau indépendante développée en France. Non affiliée, approuvée ni sponsorisée par Roblox Corporation ou Discord Inc.</sub>
</div>
