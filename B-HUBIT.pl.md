# Fork AndroidAPS b-hubit – AAPSClient na iOS

[🇬🇧 English version](B-HUBIT.md)

Ten fork buduje **AAPSClient** na iOS (aplikację AAPS do podglądu i zdalnego sterowania na iPhonie, nową w AAPS 4.0) w GitHub Actions, bez Maca, i wysyła ją do TestFlight. Zawiera też poprawki, które są tu najpierw testowane, a potem zgłaszane twórcom. Oficjalny projekt to [nightscout/AndroidAPS](https://github.com/nightscout/AndroidAPS); jego własny opis jest w [README.md](README.md).

## Ta gałąź: `master`

**Co zawiera:** oficjalny `master` AAPS (wydanie 4.0.1) i dwie rzeczy więcej: workflow
`iOS TestFlight (b-hubit)` oraz podpisywanie przez Fastlane Match (`ios/app/fastlane`). Aplikacja bez zmian.

**Po co:** GitHub pokazuje workflow tylko wtedy, gdy jest w gałęzi domyślnej, więc tu jest cała
maszyneria budowania. Pozostałe gałęzie odchodzą od tej czystej bazy.

**Build z tej gałęzi:** czysty, oficjalny AAPSClient bez zmian forka (build TestFlight 1491088).

**Do zrobienia:** gdy wyjdzie nowa wersja AAPS, aktualizujesz najpierw tę gałąź – zobacz
[Nowe wydanie AAPS](#nowe-wydanie-aaps).

## Gałęzie

| Gałąź | Do czego | Nazwa w TestFlight |
|---|---|---|
| [`master`](https://github.com/b-hubit/AndroidAPS/tree/master) | oficjalny AAPS + budowanie, bez zmian w aplikacji | AAPSClient |
| [`dev`](https://github.com/b-hubit/AndroidAPS/tree/dev) | kopia oficjalnego `dev` (4.0.1-dev), nie jest budowana | – |
| [`ios-trend-arrow`](https://github.com/b-hubit/AndroidAPS/tree/ios-trend-arrow) | strzałka Dexcom + szybszy start (build zapasowy) | AAPSClient |
| [`ios-live-activity`](https://github.com/b-hubit/AndroidAPS/tree/ios-live-activity) | wszystko + poprawka alarmu + Live Activity + komplikacja Kalendarz (**codzienny build**) | AAPS Live |
| [`ios-builds`](https://github.com/b-hubit/AndroidAPS/tree/ios-builds) | historia wszystkich buildów TestFlight | – |

## Budowanie

1. Actions → **iOS TestFlight (b-hubit)** → **Run workflow** → wybierz gałąź → Run. Ok. 40–60 min.
2. Build pojawia się w TestFlight 5–15 min później (App Store Connect → AAPSClient → TestFlight).
   Numer buildu to liczba minut od 1.01.2024, więc zawsze rośnie. Zapisz go w `ios-builds`.
3. Już skonfigurowane (potrzebne ponownie tylko w nowej organizacji): sekrety organizacji `TEAMID`,
   `FASTLANE_KEY_ID`, `FASTLANE_ISSUER_ID`, `FASTLANE_KEY` (klucz API App Store Connect, rola App
   Manager), `GH_PAT`, `MATCH_PASSWORD`; certyfikaty w `b-hubit/Match-Secrets`; identyfikator
   `org.nightscout.<TEAMID>.aapsclient` i aplikacja w App Store Connect z wewnętrzną grupą testerów.
4. Uwagi: zadanie działa tylko dla właściciela `b-hubit`; framework Kotlin jest budowany jako Debug,
   bo Release zużywa za dużo pamięci na macOS w GitHub Actions.

## Nowe wydanie AAPS

1. `master` → **Sync fork → Update branch**. Nasz workflow to `.github/workflows/b-hubit-ios-testflight.yml`
   („iOS TestFlight (b-hubit)”); oficjalny `ios-testflight.yml` zostaje bez zmian i nie działa w forkach.
2. Wmerguj `master` do `ios-trend-arrow` i `ios-live-activity` (pull request `master` → gałąź).
3. Zbuduj, przetestuj na telefonie, dopisz buildy w `ios-builds`.

## Zgłoszenia u twórców

| Zgłoszenie | Temat | Stan |
|---|---|---|
| [#5484](https://github.com/nightscout/AndroidAPS/issues/5484) | wolny start na iOS (strefa czasowa) | poprawione w 4.0.1 |
| [#5485](https://github.com/nightscout/AndroidAPS/issues/5485) | pierwsze przeliczenie IOB czeka na zdarzenie | poprawione w 4.0.1 |
| [#5495](https://github.com/nightscout/AndroidAPS/issues/5495) | fałszywy alarm „brak odczytów BG” po starcie / powrocie | poprawione w 4.0.1, ale został wyścig; nasza poprawka `2fccde6` (build 1538470) w testach |
| [#5512](https://github.com/nightscout/AndroidAPS/issues/5512) | strzałka trendu inna niż w Dexcomie | otwarte |

## Zasady

- Notatki dla Claude'a (właściciel, sposób pracy, otwarte sprawy, Home Assistant): [B-HUBIT-NOTES.pl.md](B-HUBIT-NOTES.pl.md).

- [CONTRIBUTING.md](CONTRIBUTING.md) AAPS nie przyjmuje pull requestów napisanych przez AI. Problemy
  zgłaszaj twórcom jako issue z opisem, nie wysyłaj kodu z tego forka. Prace w tym forku powstały
  z pomocą asystenta AI (Claude) i były testowane na własnych urządzeniach.
- Nigdy nie commituj sekretów: `config.json`, `*.p8` i `state.json` części Home Assistant są
  w `.gitignore`.
