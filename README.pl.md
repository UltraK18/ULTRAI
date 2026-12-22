<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Jedna aplikacja desktopowa do pracy z AI — czat, kod, projektowanie i multimedia,<br>w ramach subskrypcji, które już masz.**

[Pobierz](https://github.com/UltraK18/ULTRAI/releases) · [Zgłoszenia](https://github.com/UltraK18/ULTRAI/issues) · [Języki](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI" width="100%">
  </picture>
</p>

ULTRAI łączy w jednym oknie cztery rodzaje pracy z AI: rozmowę, programowanie w prawdziwym folderze projektu, projektowanie stron i interfejsów obok podglądu na żywo oraz generowanie obrazów i wideo na kanwie. Loguje się do subskrypcji, za które już płacisz — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — albo korzysta z kluczy API.

Aplikacja i rozmowy zostają na twoim komputerze. Zapytania trafiają prosto do połączonego dostawcy; po drodze nie ma żadnego serwera ULTRAI.

## Pobieranie

| System | Pakiet | |
| :--- | :--- | :--- |
| Windows 10 / 11 (x64) | `.msi` | Aktualizuje się samodzielnie |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | Aplikacja informuje o nowej wersji |
| macOS (Apple silicon · Intel) | `.dmg` | Brak notaryzacji Apple — przy pierwszym uruchomieniu zezwól na otwarcie w „Prywatność i ochrona” › „Otwórz mimo to” |
| Android 11 lub nowszy | `.apk` | Aby na telefonie pracować dalej w ULTRAI z twojego komputera, kliknij przycisk telefonu na dole paska bocznego i zeskanuj kod QR |

Pliki znajdziesz w sekcji **[Wydania](https://github.com/UltraK18/ULTRAI/releases)**. Wersje dla Windows i Androida powstają przy każdym wydaniu, a wersje dla systemów Linux i macOS — przy większych, więc wybierz najnowsze wydanie, które zawiera pakiet dla twojego systemu.

## Cztery karty

- **Chat** — Rozmowa z dowolnym połączonym modelem. Każdy czat ma własny folder roboczy, więc asystent może tworzyć i uruchamiać różne rzeczy, nie ruszając twoich plików. Tu znajdziesz projekty, pamięć i głębokie badanie.
- **Code** — Praca w prawdziwym folderze projektu. Asystent czyta i edytuje rzeczywiste pliki, a ty przeglądasz zmiany.
- **Design** — Strony i interfejsy tworzone obok podglądu na żywo.
- **Studio** — Obrazy i wideo na nieskończonej kanwie. Generuj, rozmieszczaj, edytuj na warstwach i otwieraj obok siebie do czterech kanw.

Karty mają wspólne ustawienia, modele i połączone narzędzia. Przełączanie nigdy nie przerywa pracy trwającej na innej karcie.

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

## Działa z subskrypcjami, które masz

| Masz | ULTRAI łączy się przez |
| :--- | :--- |
| Claude Pro / Max | Claude Code na twoim komputerze |
| ChatGPT Plus / Pro | Logowanie kontem ChatGPT |
| Subskrypcja Google AI | Antigravity CLI na twoim komputerze |
| GitHub Copilot | Logowanie kontem GitHub |
| SuperGrok / X Premium+ | Logowanie kontem xAI |
| Klucze API | Anthropic, OpenAI, Google i inni dostawcy albo dowolny serwer zgodny z OpenAI |

Połącz kilka i wybieraj model do każdej wiadomości.

## Więcej niż okno czatu

- **Praca według harmonogramu** — Powiedz „w każdy dzień roboczy o 9”, a powstanie z tego prawdziwe zadanie przypisane do tej rozmowy. Gdy nadejdzie pora, zadanie trafia do tej samej rozmowy i praca się zaczyna.
- **Cele** — Ustaw cel, a każdą turę sprawdza niezależna ocena. Asystent nie może sam uznać, że skończył.
- **Głębokie badanie** — Planuje, jak podejść do pytania, równolegle wyszukuje i czyta źródła, a potem pisze raport z przypisami, który zostaje u ciebie jako plik.
- **ULTRA** — Do pracy, która rozgałęzia się w projekcie z kodem: planista, równolegli wykonawcy na przypisanych przez ciebie modelach, weryfikacja, a na końcu scalenie.
- **Twój telefon** — Aplikacja na Androida otwiera ULTRAI z twojego komputera: te same czaty, na żywo w obu miejscach, a do tego mikrofon, aparat i powiadomienia telefonu. Na innych telefonach możesz używać przeglądarki. Komputer musi być włączony, a poza domem oba urządzenia potrzebują sieci prywatnej, takiej jak Tailscale.
- **Głos** — Dyktuj zamiast pisać, słuchaj odpowiedzi czytanych na głos albo omawiaj sprawy jak przez telefon. Potrzebny jest klucz API Gemini.
- **Czaty, które przekazują pracę** — Czat może przekazać zadanie do innego czatu na dowolnej karcie, na przykład do projektu z kodem albo na kanwę studia.
- **Spróbuj inaczej** — Rozgałęź czat od dowolnej odpowiedzi i poprowadź go w inną stronę; oryginał zostaje bez zmian.
- **Twoje inne aplikacje** — Połącz Notion, Airtable, Linear, Atlassian i inne usługi, logując się na swoje konto.
- **Twój własny Chrome** — Dzięki rozszerzeniu przeglądarki asystent pracuje w twoim prawdziwym Chrome, we własnej grupie kart.
- **Pamięć, którą możesz przeczytać** — Pamięć to tekst w formacie markdown na twoim dysku. Każdy wiersz można przeczytać, edytować lub usunąć w Ustawieniach.

## Zmieniaj po swojemu

Agenci, umiejętności i sekcje promptu systemowego to zwykłe pliki markdown w `~/.ultrai`. Edytuj je w Ustawieniach albo we własnym edytorze; wbudowane wersje można w każdej chwili przywrócić. Serwery MCP podłączasz do jednego czatu, jednego projektu albo do wszystkiego.

## Prywatność

Rozmowy i ustawienia są przechowywane na twoim komputerze. Nie ma konta ULTRAI, serwera ULTRAI ani telemetrii.

## Technologie

Tauri 2 i SolidJS oraz backend w języku Rust dostarczany jako jeden plik wykonywalny.

<a name="languages"></a>

## Języki

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licencja

ULTRAI jest programem typu freeware — darmowym do użytku prywatnego i komercyjnego. Kod źródłowy nie jest publikowany; to repozytorium służy wyłącznie do udostępniania wydań.

ULTRAI powstał jako fork [opencode](https://github.com/sst/opencode) i od tego czasu został przebudowany tak gruntownie, że daleko od niego odszedł, ale nadal zawiera kod opencode objęty licencją MIT — Copyright (c) 2025 opencode. Pełny tekst licencji MIT znajduje się w informacjach prawnych dołączonych do aplikacji.
