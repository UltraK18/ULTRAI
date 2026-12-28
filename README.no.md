<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Én skrivebordsapp for arbeid med KI — chat, kode, design og medier,<br>med abonnementene du allerede har.**

[Last ned](https://github.com/UltraK18/ULTRAI/releases) · [Feilrapporter](https://github.com/UltraK18/ULTRAI/issues) · [Språk](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI samler fire typer KI-arbeid i ett vindu: samtaler, koding i en ekte prosjektmappe, design av sider og grensesnitt ved siden av en forhåndsvisning i sanntid, og bilde- og videogenerering på et lerret. Appen logger inn på abonnementene du allerede betaler for — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — eller bruker API-nøkler.

Appen og samtalene dine blir værende på datamaskinen din. Forespørsler går rett til leverandøren du har koblet til; det finnes ingen ULTRAI-server imellom.

## Last ned

| System | Pakke | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | Oppdaterer seg selv |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | Appen gir beskjed når en ny versjon er ute |
| macOS (Apple silicon · Intel) | `.dmg` | Ikke notarisert av Apple — ved første oppstart må du tillate den under Personvern og sikkerhet › Åpne likevel |
| Android 11 eller nyere | `.apk` | Fortsett på telefonen med det du holder på med i ULTRAI på datamaskinen — klikk på telefonknappen nederst i sidefeltet, og skann QR-koden |

Last den ned fra **[Utgivelser](https://github.com/UltraK18/ULTRAI/releases)**. Windows- og Android-versjonene bygges for hver utgivelse; Linux- og macOS-versjoner følger med de større utgivelsene, så velg den nyeste utgivelsen som har en pakke for systemet ditt.

## Fire faner

- **Chat** — Samtaler med hvilken som helst tilkoblet modell. Hver chat har sin egen arbeidsmappe, så assistenten kan skrive og kjøre ting uten å røre filene dine. Prosjekter, minne og dyptgående research finner du her.
- **Code** — Arbeid i en ekte prosjektmappe. Assistenten leser og redigerer de faktiske filene, og et kart over prosjektet viser hvor den jobber og hva som er endret.
- **Design** — Sider og grensesnitt, bygget ved siden av en forhåndsvisning i sanntid.
- **Studio** — Bilder og video på et uendelig lerret. Generer, plasser, rediger i lag og åpne opptil fire lerreter side om side.

Fanene deler innstillinger, modeller og tilkoblede verktøy. Når du bytter, blir arbeid som pågår i en annen fane aldri avbrutt.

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

## Fungerer med abonnementene du har

| Du har | ULTRAI kobler til via |
| :--- | :--- |
| Claude Pro / Max | Claude Code på PC-en din |
| ChatGPT Plus / Pro | Innlogging med ChatGPT |
| Google-konto, gratis eller med et Google AI-abonnement | Antigravity CLI på PC-en din |
| GitHub Copilot | Innlogging med GitHub |
| SuperGrok / X Premium+ | Innlogging med xAI |
| API-nøkler | Anthropic, OpenAI, Google og andre, eller en hvilken som helst OpenAI-kompatibel server |

Koble til flere, og velg modell for hver melding. Hvis ingenting er koblet til ennå, åpner ULTRAI et vindu der du velger én; det installerer det som trengs, og tar deg til innloggingen.

## Mer enn et chatvindu

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **Planlagt arbeid** — Si «alle hverdager kl. 9», så blir det en ekte jobb knyttet til den samtalen. Når tiden kommer, dukker oppgaven opp i samme samtale, og arbeidet starter.
- **Mål** — Sett et mål, så blir hver runde bedømt av en uavhengig evaluering. Assistenten kan ikke selv erklære seg ferdig.
- **Dyptgående research** — Legger en plan, søker og leser parallelt, og skriver en rapport med kildehenvisninger som du beholder som en fil.
- **ULTRA** — For arbeid som forgrener seg i et kodeprosjekt: en planlegger, parallelle agenter på modellene du tildeler, verifisering og til slutt en sammenslåing.
- **Telefonen din** — Android-appen åpner ULTRAI fra datamaskinen din: de samme chattene, i sanntid på begge steder, med mikrofonen, kameraet og varslene på telefonen. På andre telefoner kan du bruke nettleseren. Datamaskinen må være på, og når du ikke er hjemme, må begge enhetene være på et privat nettverk som Tailscale. Bruker du ULTRAI på flere datamaskiner, har appen en liste over dem som du kan velge fra.
- **Tale** — Dikter i stedet for å skrive, få svarene lest høyt, eller snakk det gjennom som i en telefonsamtale. Samtaler krever en API-nøkkel for Gemini.
- **Chatter som gir arbeid videre** — En chat kan gi en oppgave videre til en annen i hvilken som helst fane, for eksempel et kodeprosjekt eller et lerret i Studio.
- **Prøv en annen vei** — Få et svar laget på nytt og behold begge versjonene, eller forgren chatten fra et hvilket som helst svar; originalen forblir som den var.
- **Pek på det** — Marker en setning i et svar og siter den i neste melding. Sett bokmerke på meldingene du vil tilbake til.
- **Vis det til noen** — Lagre en chat eller et lerret som én fil som kan åpnes i hvilken som helst nettleser, eller som et bilde. Du velger hva som skal med, og ser det først, nøyaktig slik andre kommer til å se det.
- **De andre appene dine** — Koble til tjenester som Notion, Airtable, Linear og Atlassian ved å logge inn.
- **Din egen Chrome** — Med nettleserutvidelsen jobber assistenten i den virkelige Chrome-nettleseren din, i sin egen fanegruppe.
- **Din egen PC (beta)** — I en chat der du slår det på, åpner assistenten programmer på Windows-PC-en din, klikker og skriver for deg. Den jobber i bakgrunnen med sin egen peker og lar deg beholde mus og tastatur. Når noe ikke kan gjøres på den måten, blir skjermen rød for å si fra til deg først, og bare så lenge bruker den dem.
- **Minne du kan lese** — Minnet er markdown på disken din. Hver linje kan leses, redigeres eller slettes i Innstillinger, og et svar som har endret minnet, sier fra om det og lar deg angre endringen.

## Tilpass det selv

Agenter, skills og delene av systemprompten er vanlige markdown-filer under `~/.ultrai`. Rediger dem i Innstillinger eller i din egen editor; de innebygde kan gjenopprettes når som helst. MCP-servere kobles til én chat, ett prosjekt eller alt.

## Personvern

Samtaler og innstillinger lagres på datamaskinen din. Det finnes ingen ULTRAI-konto, ingen ULTRAI-server og ingen telemetri. Bilder du legger ved, får fjernet posisjons- og kameradata før en KI ser dem.

## Bygget med

Tauri 2 og SolidJS, med en Rust-backend som leveres som én samlet binærfil.

<a name="languages"></a>

## Språk

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Lisens

ULTRAI er freeware, gratis til både personlig og kommersiell bruk. Kildekoden er ikke publisert; dette repositoriet distribuerer bare utgivelser.

ULTRAI begynte som en fork av [opencode](https://github.com/sst/opencode) og er siden bygget om langt utover utgangspunktet, men inneholder fortsatt kode fra opencode, som er MIT-lisensiert — Copyright (c) 2025 opencode. MIT-lisensen er gjengitt i sin helhet i lisensmerknadene som følger med appen.
