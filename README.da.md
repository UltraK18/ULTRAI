<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Én skrivebordsapp til arbejde med AI — chat, kode, design og medier,<br>med de abonnementer, du allerede har.**

[Download](https://github.com/UltraK18/ULTRAI/releases) · [Fejlrapporter](https://github.com/UltraK18/ULTRAI/issues) · [Sprog](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI samler fire slags AI-arbejde i ét vindue: samtaler, kodning i en rigtig projektmappe, design af sider og brugerflader ved siden af en live-forhåndsvisning samt billed- og videogenerering på et lærred. Appen logger ind på de abonnementer, du allerede betaler for — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — eller bruger API-nøgler.

Appen og dine samtaler bliver på din computer. Forespørgsler går direkte til den udbyder, du har forbundet; der er ingen ULTRAI-server imellem.

## Download

| System | Pakke | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | Opdaterer sig selv |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | Appen giver besked, når en ny version er ude |
| macOS (Apple silicon · Intel) | `.dmg` | Ikke notariseret af Apple — ved første start skal du tillade den under Anonymitet & sikkerhed › Åbn alligevel |
| Android 11 eller nyere | `.apk` | Fortsæt på telefonen med det, du er i gang med i ULTRAI på computeren — klik på telefonknappen nederst i sidebjælken, og scan QR-koden |

Hent den under **[Udgivelser](https://github.com/UltraK18/ULTRAI/releases)**. Windows- og Android-versionerne bygges til hver udgivelse; Linux- og macOS-versioner følger med de større udgivelser, så vælg den nyeste udgivelse, der har en pakke til dit system.

## Fire faner

- **Chat** — Samtaler med enhver forbundet model. Hver chat har sin egen arbejdsmappe, så assistenten kan skrive og køre ting uden at røre dine filer. Projekter, hukommelse og dybdegående research findes her.
- **Code** — Arbejd i en rigtig projektmappe. Assistenten læser og redigerer de faktiske filer, og et kort over projektet viser, hvor den arbejder, og hvad der er ændret.
- **Design** — Sider og brugerflader, bygget ved siden af en live-forhåndsvisning.
- **Studio** — Billeder og video på et uendeligt lærred. Generér, placér, redigér i lag og åbn op til fire lærreder side om side.

Fanerne deler indstillinger, modeller og forbundne værktøjer. Et skift afbryder aldrig arbejde, der kører i en anden fane.

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
    <img src="./assets/chat-light.png" alt="Chat" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## Virker med de abonnementer, du har

| Du har | ULTRAI forbinder via |
| :--- | :--- |
| Claude Pro / Max | Claude Code på din pc |
| ChatGPT Plus / Pro | Login med ChatGPT |
| Google-konto, gratis eller med et Google AI-abonnement | Antigravity CLI på din pc |
| GitHub Copilot | Login med GitHub |
| SuperGrok / X Premium+ | Login med xAI |
| API-nøgler | Anthropic, OpenAI, Google og andre, eller enhver OpenAI-kompatibel server |

Forbind flere, og vælg model til hver besked. Hvis intet er forbundet endnu, åbner ULTRAI et vindue, hvor du vælger en; det installerer, hvad der skal til, og fører dig til login.

## Mere end et chatvindue

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **Planlagt arbejde** — Sig »alle hverdage kl. 9«, så bliver det til et rigtigt job, der er knyttet til samtalen. Når tidspunktet kommer, dukker opgaven op i samme samtale, og arbejdet går i gang.
- **Mål** — Sæt et mål, så bliver hver runde bedømt af en uafhængig evaluering. Assistenten kan ikke selv erklære sig færdig.
- **Dybdegående research** — Lægger en plan, søger og læser parallelt og skriver en rapport med kildehenvisninger, som du gemmer som en fil.
- **ULTRA** — Til arbejde, der forgrener sig i et kodeprojekt: en planlægger, parallelle agenter på de modeller, du tildeler, verifikation og til sidst en sammenfletning.
- **Din telefon** — Android-appen åbner ULTRAI fra din computer: de samme chats, i realtid begge steder, med telefonens mikrofon, kamera og notifikationer. På andre telefoner kan du bruge browseren. Computeren skal være tændt, og når du ikke er hjemme, skal begge enheder være på et privat netværk som Tailscale. Bruger du ULTRAI på flere computere, har appen en liste over dem, som du kan vælge fra.
- **Tale** — Diktér i stedet for at skrive, få svarene læst højt, eller tal tingene igennem som i et telefonopkald. Opkald kræver en API-nøgle til Gemini.
- **Chats, der giver arbejde videre** — En chat kan give en opgave videre til en anden i en hvilken som helst fane, for eksempel et kodeprojekt eller et lærred i Studio.
- **Prøv en anden vej** — Få et svar lavet igen, og behold begge versioner, eller forgren chatten fra et hvilket som helst svar; originalen bliver, som den var.
- **Peg på det** — Markér en sætning i et svar, og citér den i din næste besked. Sæt bogmærke ved de beskeder, du vil vende tilbage til.
- **Vis det til nogen** — Gem en chat eller et lærred som én fil, der kan åbnes i enhver browser, eller som et billede. Du vælger, hvad der kommer med, og ser det først, præcis som andre kommer til at se det.
- **Dine andre apps** — Forbind tjenester som Notion, Airtable, Linear og Atlassian ved at logge ind.
- **Din egen Chrome** — Med browserudvidelsen arbejder assistenten i din rigtige Chrome, i sin egen fanegruppe.
- **Din pc (beta)** — I en chat, hvor du slår det til, åbner assistenten programmer på din Windows-pc, klikker og skriver for dig. Den arbejder i baggrunden med sin egen markør og lader dig beholde mus og tastatur. Når noget ikke kan gøres på den måde, bliver skærmen rød for at sige det til dig først, og kun så længe bruger den dem.
- **Hukommelse, du kan læse** — Hukommelsen er markdown på din disk. Hver linje kan læses, redigeres eller slettes under Indstillinger, og et svar, der har ændret hukommelsen, viser det og lader dig fortryde ændringen.

## Tilpas det selv

Agenter, skills og afsnittene i systemprompten er almindelige markdown-filer under `~/.ultrai`. Redigér dem under Indstillinger eller i din egen editor; de indbyggede kan til enhver tid gendannes. MCP-servere kan knyttes til én chat, ét projekt eller det hele.

## Privatliv

Samtaler og indstillinger gemmes på din computer. Der er ingen ULTRAI-konto, ingen ULTRAI-server og ingen telemetri. Billeder, du vedhæfter, får fjernet placerings- og kameraoplysninger, før en AI ser dem.

## Bygget med

Tauri 2 og SolidJS med en Rust-backend, der leveres som én samlet binærfil.

<a name="languages"></a>

## Sprog

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licens

ULTRAI er freeware og gratis til både privat og erhvervsmæssig brug. Kildekoden er ikke offentliggjort; dette repository distribuerer kun udgivelser.

ULTRAI begyndte som en fork af [opencode](https://github.com/sst/opencode) og er siden bygget om langt ud over udgangspunktet, men indeholder stadig kode fra opencode, som er MIT-licenseret — Copyright (c) 2025 opencode. MIT-licensen er gengivet i sin helhed i de licensoplysninger, der følger med appen.
