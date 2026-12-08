<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Én skrivebordsapp til arbejde med AI — chat, kode, design og medier,<br>med de abonnementer, du allerede har.**

[Download](https://github.com/UltraK18/ULTRAI/releases) · [Fejlrapporter](https://github.com/UltraK18/ULTRAI/issues) · [Sprog](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI" width="100%">
  </picture>
</p>

ULTRAI samler fire slags AI-arbejde i ét vindue: samtaler, kodning i en rigtig projektmappe, design af sider og brugerflader ved siden af en live-forhåndsvisning samt billed- og videogenerering på et lærred. Appen logger ind på de abonnementer, du allerede betaler for — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — eller bruger API-nøgler.

Appen og dine samtaler bliver på din computer. Forespørgsler går direkte til den udbyder, du har forbundet; der er ingen ULTRAI-server imellem.

## Download

| System | Pakke | |
| :--- | :--- | :--- |
| Windows 10 / 11 (x64) | `.msi` | Opdaterer sig selv direkte |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | Appen giver besked, når en ny version er ude |
| macOS (Apple silicon · Intel) | `.dmg` | Ikke notariseret af Apple — ved første start skal du tillade den under Anonymitet & sikkerhed › Åbn alligevel |

Hent den under **[Udgivelser](https://github.com/UltraK18/ULTRAI/releases)**. Windows-versionen bygges til hver udgivelse; Linux- og macOS-versioner følger med de større udgivelser, så vælg den nyeste udgivelse, der har en pakke til dit system.

## Fire tilstande

- **Chat** — Samtaler med enhver forbundet model. Hver chat har sin egen arbejdsmappe, så assistenten kan skrive og køre ting uden at røre dine filer. Projekter, hukommelse og dybdegående research findes her.
- **Code** — Arbejd i en rigtig projektmappe. Assistenten læser og redigerer de faktiske filer, og du gennemgår, hvad der er ændret.
- **Design** — Sider og brugerflader, bygget ved siden af en live-forhåndsvisning.
- **Studio** — Billeder og video på et uendeligt lærred. Generér, placér, omarrangér og bliv ved med at forfine det, der allerede er der.

Tilstandene deler indstillinger, modeller og forbundne værktøjer. Et skift afbryder aldrig arbejde, der kører i en anden tilstand.

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code mode" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/canvas-dark.png">
    <img src="./assets/canvas-light.png" alt="Canvas" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design mode" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## Virker med de abonnementer, du har

| Du har | ULTRAI forbinder via |
| :--- | :--- |
| Claude Pro / Max | Claude Code på din pc |
| ChatGPT Plus / Pro | Login med ChatGPT |
| Google AI-abonnement | Antigravity CLI på din pc |
| GitHub Copilot | Login med GitHub |
| SuperGrok / X Premium+ | Login med xAI |
| API-nøgler | Anthropic, OpenAI, Google og andre, eller enhver OpenAI-kompatibel server |

Forbind flere, og vælg model til hver besked.

## Mere end et chatvindue

- **Planlagt arbejde** — Sig »alle hverdage kl. 9«, så bliver det til et rigtigt job, der er knyttet til samtalen. Når tidspunktet kommer, dukker opgaven op i samme samtale, og arbejdet går i gang.
- **Mål** — Sæt et mål, så bliver hver runde bedømt af en uafhængig evaluering. Assistenten kan ikke selv erklære sig færdig.
- **Dybdegående research** — Planlægger spørgsmålet, søger og læser parallelt og skriver en rapport med kildehenvisninger, som du gemmer som en fil.
- **ULTRA** — Til arbejde, der forgrener sig i et kodeprojekt: en planlægger, parallelle arbejdere på de modeller, du tildeler, verifikation og til sidst en sammenfletning.
- **Sessioner, der taler sammen** — En session kan give arbejde videre til en anden, uanset tilstand. En chat kan sende en opgave til et kodeprojekt eller ud på et lærred i Studio.
- **Din telefon** — Slå serveren til, og åbn den samme app i telefonens browser. De samme samtaler, i realtid begge steder.
- **Din egen Chrome** — Med browserudvidelsen arbejder assistenten i din rigtige Chrome, i sin egen fanegruppe.
- **Hukommelse, du kan læse** — Hukommelsen er markdown på din disk. Hver linje kan læses, redigeres eller slettes under Indstillinger.

## Tilpas det selv

Agenter, skills og afsnittene i systemprompten er almindelige markdown-filer under `~/.ultrai`. Redigér dem under Indstillinger eller i din egen editor; de indbyggede kan til enhver tid gendannes. MCP-servere kan knyttes til én chat, ét projekt eller det hele.

## Privatliv

Samtaler og indstillinger gemmes på din computer. Der er ingen ULTRAI-konto, ingen ULTRAI-server og ingen telemetri.

## Bygget med

Tauri 2 og SolidJS med en Rust-backend, der leveres som én samlet binærfil.

<a name="languages"></a>

## Sprog

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licens

ULTRAI er freeware og gratis til både privat og erhvervsmæssig brug. Kildekoden er ikke offentliggjort; dette repository distribuerer kun udgivelser.

ULTRAI begyndte som en fork af [opencode](https://github.com/sst/opencode) og er siden bygget om langt ud over udgangspunktet, men indeholder stadig kode fra opencode, som er MIT-licenseret — Copyright (c) 2025 opencode. MIT-licensen er gengivet i sin helhed i de licensoplysninger, der følger med appen.
