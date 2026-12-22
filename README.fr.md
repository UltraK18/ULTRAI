<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Une seule application de bureau pour travailler avec l’IA — conversation, code, design et médias —<br>avec les abonnements que vous avez déjà.**

[Télécharger](https://github.com/UltraK18/ULTRAI/releases) · [Problèmes](https://github.com/UltraK18/ULTRAI/issues) · [Langues](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI" width="100%">
  </picture>
</p>

ULTRAI réunit quatre types de travail avec l’IA dans une seule fenêtre : la conversation, la programmation dans un vrai dossier de projet, la conception de pages et d’interfaces à côté d’un aperçu en direct, et la génération d’images et de vidéos sur un canevas. L’application se connecte aux abonnements que vous payez déjà — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — ou utilise des clés API.

L’application et vos conversations restent sur votre ordinateur. Les requêtes partent directement vers le fournisseur que vous avez connecté ; aucun serveur ULTRAI ne s’intercale entre les deux.

## Téléchargement

| Système | Paquet | |
| :--- | :--- | :--- |
| Windows 10 / 11 (x64) | `.msi` | Se met à jour automatiquement |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | L’application vous prévient quand une nouvelle version sort |
| macOS (Apple silicon · Intel) | `.dmg` | Non notarisée — au premier lancement, autorisez-la dans Confidentialité et sécurité › Ouvrir quand même |
| Android 11 ou version ultérieure | `.apk` | Pour retrouver sur le téléphone l’ULTRAI de votre ordinateur, cliquez sur le bouton du téléphone, en bas de la barre latérale, et scannez le code QR |

Disponible dans les **[Versions](https://github.com/UltraK18/ULTRAI/releases)**. Chaque version est compilée pour Windows et Android ; les compilations Linux et macOS accompagnent les versions plus importantes, choisissez donc la plus récente qui propose un paquet pour votre système.

## Quatre onglets

- **Chat** — Conversation avec n’importe quel modèle connecté. Chaque conversation a son propre dossier de travail, ce qui permet à l’assistant d’écrire et de lancer ce dont il a besoin sans toucher à vos fichiers. Les projets, la mémoire et la recherche approfondie se trouvent ici.
- **Code** — Travail dans un vrai dossier de projet. L’assistant lit et modifie les fichiers réels, et vous examinez ce qui a changé.
- **Design** — Pages et interfaces, conçues à côté d’un aperçu en direct.
- **Studio** — Images et vidéos sur un canevas infini. Générer, placer, modifier par calques et ouvrir jusqu’à quatre canevas côte à côte.

Les onglets partagent les paramètres, les modèles et les outils connectés. Changer d’onglet n’interrompt jamais un travail en cours dans un autre.

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/canvas-dark.png">
    <img src="./assets/canvas-light.png" alt="Canvas" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## Fonctionne avec vos abonnements

| Vous avez | ULTRAI se connecte via |
| :--- | :--- |
| Claude Pro / Max | Claude Code sur votre PC |
| ChatGPT Plus / Pro | Connexion ChatGPT |
| Abonnement Google AI | Antigravity CLI sur votre PC |
| GitHub Copilot | Connexion GitHub |
| SuperGrok / X Premium+ | Connexion xAI |
| Clés API | Anthropic, OpenAI, Google et d’autres, ou tout serveur compatible OpenAI |

Connectez-en plusieurs et choisissez le modèle à chaque message.

## Plus qu’une fenêtre de chat

- **Tâches planifiées** — Dites « du lundi au vendredi à 9 h » et cela devient une véritable tâche, rattachée à cette conversation. À l’heure prévue, la demande y arrive et le travail commence.
- **Objectifs** — Fixez un objectif, et une évaluation indépendante juge chaque tour. L’assistant ne peut pas décider seul qu’il a terminé.
- **Recherche approfondie** — Établit un plan, cherche et lit en parallèle, puis rédige un rapport avec ses sources, que vous conservez sous forme de fichier.
- **ULTRA** — Pour le travail qui se ramifie dans un projet de code : un planificateur, des exécutants en parallèle sur les modèles que vous leur attribuez, une vérification, puis une fusion.
- **Votre téléphone** — L’application Android ouvre l’ULTRAI de votre ordinateur : les mêmes conversations, en direct des deux côtés, avec le micro, l’appareil photo et les notifications du téléphone. Sur les autres téléphones, passez par le navigateur. Votre ordinateur doit être allumé et, hors de chez vous, les deux appareils ont besoin d’un réseau privé comme Tailscale.
- **À la voix** — Dictez au lieu de taper, faites-vous lire les réponses ou discutez de vive voix, comme au téléphone. Il faut une clé API Gemini.
- **Des conversations qui se passent le relais** — Une conversation peut confier une tâche à une autre, dans n’importe quel onglet, par exemple à un projet de code ou à un canevas de Studio.
- **Essayer une autre piste** — Créez une nouvelle branche de la conversation à partir de n’importe quelle réponse et partez dans une autre direction ; l’originale reste telle quelle.
- **Vos autres applications** — Reliez des services comme Notion, Airtable, Linear et Atlassian en vous connectant à votre compte.
- **Votre propre Chrome** — Avec l’extension de navigateur, l’assistant travaille dans votre vrai Chrome, au sein de son propre groupe d’onglets.
- **Une mémoire lisible** — La mémoire est du Markdown sur votre disque. Chaque ligne peut être lue, modifiée ou supprimée dans les Paramètres.

## À vous de l’adapter

Les agents, les compétences et les sections du prompt système sont de simples fichiers Markdown dans `~/.ultrai`. Modifiez-les dans les Paramètres ou dans votre propre éditeur ; ceux d’origine peuvent être restaurés à tout moment. Les serveurs MCP se rattachent à une conversation, à un projet ou à l’ensemble.

## Confidentialité

Les conversations et les paramètres sont stockés sur votre ordinateur. Il n’y a ni compte ULTRAI, ni serveur ULTRAI, ni télémétrie.

## Conçu avec

Tauri 2 et SolidJS, avec un backend en Rust livré sous la forme d’un binaire unique.

<a name="languages"></a>

## Langues

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licence

ULTRAI est un logiciel gratuit, utilisable à des fins personnelles comme commerciales. Le code source n’est pas publié ; ce dépôt sert uniquement à distribuer les versions.

ULTRAI est né d’un fork d’[opencode](https://github.com/sst/opencode) et a depuis été reconstruit bien au-delà, mais il contient encore du code d’opencode, distribué sous licence MIT — Copyright (c) 2025 opencode. Le texte complet de la licence MIT figure dans les mentions de licence fournies avec l’application.
