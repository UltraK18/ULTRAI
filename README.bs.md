<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Jedna desktop aplikacija za rad s AI-jem — razgovor, kod, dizajn i mediji,<br>uz pretplate koje već imate.**

[Preuzmi](https://github.com/UltraK18/ULTRAI/releases) · [Prijave problema](https://github.com/UltraK18/ULTRAI/issues) · [Jezici](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI u jednom prozoru objedinjuje četiri vrste rada s AI-jem: razgovor, programiranje u stvarnom folderu projekta, dizajn stranica i interfejsa uz pregled uživo te generisanje slika i videa na platnu. Prijavljuje se na pretplate koje već plaćate — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — ili koristi API ključeve.

Aplikacija i vaši razgovori ostaju na vašem računaru. Zahtjevi idu direktno provajderu koji ste povezali; između nema nikakvog ULTRAI servera.

## Preuzimanje

| Sistem | Paket | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | Sama se ažurira |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | Aplikacija javlja kad izađe nova verzija |
| macOS (Apple silicon · Intel) | `.dmg` | Apple nije notarizovao paket — pri prvom pokretanju dozvolite otvaranje u Privacy & Security › Open Anyway (Privatnost i sigurnost › Ipak otvori) |
| Android 11 ili noviji | `.apk` | Nastavite na telefonu ono što radite u ULTRAI-ju na računaru — kliknite na dugme s telefonom na dnu bočne trake i skenirajte QR kod |

Aplikaciju preuzmite sa stranice **[Izdanja](https://github.com/UltraK18/ULTRAI/releases)**. Paketi za Windows i Android prave se za svako izdanje, a paketi za Linux i macOS dolaze uz veća izdanja, pa odaberite najnovije izdanje koje sadrži paket za vaš sistem.

## Četiri kartice

- **Chat** — Razgovor s bilo kojim povezanim modelom. Svaki razgovor ima svoj radni folder, pa asistent može pisati i pokretati stvari bez diranja vaših datoteka. Ovdje su projekti, memorija i dubinsko istraživanje.
- **Code** — Rad u stvarnom folderu projekta. Asistent čita i uređuje prave datoteke, a mapa projekta pokazuje gdje trenutno radi i šta se promijenilo.
- **Design** — Stranice i interfejsi koji nastaju uz pregled uživo.
- **Studio** — Slike i video na beskonačnom platnu. Generišite, postavljajte, uređujte u slojevima i otvorite do četiri platna jedno pored drugog.

Kartice dijele postavke, modele i povezane alate. Prebacivanje nikad ne prekida posao koji teče u drugoj kartici.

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

## Radi s pretplatama koje imate

| Imate | ULTRAI se povezuje preko |
| :--- | :--- |
| Claude Pro / Max | Claude Code na vašem računaru |
| ChatGPT Plus / Pro | Prijava na ChatGPT |
| Google račun, besplatan ili s Google AI planom | Antigravity CLI na vašem računaru |
| GitHub Copilot | Prijava na GitHub |
| SuperGrok / X Premium+ | Prijava na xAI |
| API ključevi | Anthropic, OpenAI, Google i drugi ili bilo koji OpenAI-kompatibilan server |

Povežite više njih i birajte model za svaku poruku. Ako još ništa nije povezano, ULTRAI otvara prozor u kojem odaberete jednu od mogućnosti; on instalira ono što je potrebno i vodi vas do prijave.

## Više od prozora za razgovor

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **Zakazani poslovi** — Recite „svakim radnim danom u 9” i to postaje pravi zadatak vezan za taj razgovor. Kad dođe vrijeme, zadatak stiže u isti razgovor i posao počinje.
- **Ciljevi** — Postavite cilj, a nezavisna procjena ocjenjuje svaki korak. Asistent ne može sam proglasiti da je završio.
- **Dubinsko istraživanje** — Razrađuje plan za pitanje, paralelno pretražuje i čita, a zatim piše izvještaj s navedenim izvorima, koji ostaje kod vas kao datoteka.
- **ULTRA** — Za posao koji se u projektu s kodom grana na više strana: planer, paralelni izvršioci na modelima koje dodijelite, provjera, pa spajanje.
- **Vaš telefon** — Android aplikacija otvara ULTRAI s vašeg računara: isti razgovori, uživo na oba mjesta, uz mikrofon, kameru i obavijesti telefona. Na drugim telefonima možete koristiti pretraživač. Računar mora biti uključen, a van kuće je za oba uređaja potrebna privatna mreža kao što je Tailscale. Ako ULTRAI imate na više računara, aplikacija čuva njihov spisak s kojeg možete birati.
- **Glas** — Diktirajte umjesto da kucate, slušajte odgovore pročitane naglas ili razgovarajte kao preko telefona. Za pozive je potreban Gemini API ključ.
- **Razgovori koji predaju posao** — Razgovor može predati zadatak drugom razgovoru u bilo kojoj kartici, na primjer projektu s kodom ili studio platnu.
- **Probajte drugačije** — Zatražite da se odgovor napravi ponovo i zadržite obje verzije, ili od bilo kojeg odgovora napravite novu granu razgovora; original ostaje kakav je bio.
- **Pokažite tačno na to** — Odaberite rečenicu u odgovoru i citirajte je u sljedećoj poruci. Stavite oznaku na poruke kojima ćete se vraćati.
- **Pokažite nekome** — Sačuvajte razgovor ili platno kao jednu datoteku koja se otvara u svakom pretraživaču, ili kao sliku. Vi birate šta ulazi i prvo to vidite tačno onako kako će vidjeti drugi.
- **Vaše druge aplikacije** — Povežite servise kao što su Notion, Airtable, Linear i Atlassian prijavom na svoj račun.
- **Vaš vlastiti Chrome** — Uz proširenje za pretraživač asistent radi u vašem pravom Chrome pretraživaču, u vlastitoj grupi kartica.
- **Vaš računar (beta)** — U razgovoru u kojem to uključite, asistent otvara programe na vašem Windows računaru, klika i kuca umjesto vas. Radi u pozadini s vlastitim pokazivačem, a miš i tastaturu ostavlja vama. Kada se nešto ne može uraditi na taj način, ekran pocrveni da vas prvo upozori, i samo za to vrijeme asistent koristi vaš miš i tastaturu.
- **Memorija koju možete pročitati** — Memorija je markdown na vašem disku. Svaki red možete pročitati, izmijeniti ili obrisati u postavkama, a odgovor koji ju je promijenio to naznači i omogućava vam da izmjenu poništite.

## Prilagodite po svome

Agenti, vještine i dijelovi sistemskog prompta obične su markdown datoteke u `~/.ultrai`. Uređujte ih u postavkama ili u vlastitom editoru; ugrađene verzije možete vratiti u bilo kojem trenutku. MCP serveri se vezuju za jedan razgovor, jedan projekat ili za sve.

## Privatnost

Razgovori i postavke čuvaju se na vašem računaru. Nema ULTRAI korisničkog računa, ULTRAI servera ni telemetrije. Fotografije koje priložite ostaju bez podataka o lokaciji i kameri prije nego što ih vidi AI.

## Izrađeno pomoću

Tauri 2 i SolidJS, uz Rust backend upakovan u jednu izvršnu datoteku.

<a name="languages"></a>

## Jezici

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licenca

ULTRAI je freeware: besplatan je za ličnu i komercijalnu upotrebu. Izvorni kod nije objavljen; ovaj repozitorij služi samo za distribuciju izdanja.

ULTRAI je nastao kao fork projekta [opencode](https://github.com/sst/opencode) i od tada je prerađen toliko da je daleko odmakao od njega, ali i dalje sadrži opencode kod pod MIT licencom — Copyright (c) 2025 opencode. Puni tekst MIT licence nalazi se u obavještenjima koja se isporučuju uz aplikaciju.
