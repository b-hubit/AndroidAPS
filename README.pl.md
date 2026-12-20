# AAPSClient na iOS – historia buildów TestFlight (b-hubit)

[🇬🇧 English version](README.md) · Opis forka i gałęzi: `B-HUBIT.pl.md` w każdej gałęzi kodu

Każdy build z workflow **„iOS TestFlight”** w tym repo. Numer buildu to liczba minut od 1.01.2024
w chwili budowania, więc rośnie z czasem i nigdy się nie powtarza. Wersja aplikacji to 4.0.0 do buildu 1525674, a od buildu 1534200 – 4.0.1.

Każdy build zawiera wszystko z wcześniejszych buildów tej samej linii zmian
(`ios-trend-arrow` → `ios-perf-test` → `ios-bg-alarm-test` → `ios-live-activity`).

| Build | Data | Nazwa w TestFlight | Gałąź | Commit | Co weszło | Status |
|---|---|---|---|---|---|---|
| 1491088 | 01.11.2026 | AAPSClient | `b-hubit-ios-match` | [`d8eb54a`](https://github.com/b-hubit/AndroidAPS/commit/d8eb54a) | Pierwszy AAPSClient na iOS z GitHub Actions: czysty, oficjalny 4.0.0 bez zmian | aktywny |
| 1492395 | 02.11.2026 | AAPSClient | `ios-trend-arrow` | [`bba8e17`](https://github.com/b-hubit/AndroidAPS/commit/bba8e17) | Strzałka trendu z Dexcoma zamiast liczonej przez AAPS | aktywny |
| 1495347 | 04.11.2026 | AAPS Perf | `ios-perf-test` | [`4efdc95`](https://github.com/b-hubit/AndroidAPS/commit/4efdc95) | Perf 1: szybsze logowanie, kursory Nightscout, statystyki liczone tylko na ekranie. Efekt: „nawet wolniej” | wygaszony |
| 1495406 | 04.11.2026 | AAPS Perf | `ios-perf-test` | [`64f93fa`](https://github.com/b-hubit/AndroidAPS/commit/64f93fa) | Perf 2: pomiary czasu startu w logu, żeby znaleźć przyczynę | wygaszony |
| 1495471 | 04.11.2026 | AAPS Perf | `ios-perf-test` | [`9f7f2b5`](https://github.com/b-hubit/AndroidAPS/commit/9f7f2b5) | Perf 3: zapamiętana strefa czasowa i wcześniejsze przeliczenie IOB – start z ok. 1 min do ok. 10 s (zgłoszenia #5484, #5485) | wygaszony |
| 1495539 | 04.11.2026 | AAPSClient | `ios-trend-arrow` | [`cff61f9`](https://github.com/b-hubit/AndroidAPS/commit/cff61f9) | Codzienny build: strzałka Dexcom + poprawki szybkości z Perf 3 | aktywny |
| 1498040 | 06.11.2026 | AAPS Test | `ios-bg-alarm-test` | [`3ea4bd2`](https://github.com/b-hubit/AndroidAPS/commit/3ea4bd2) | Test 1: alarm „brak odczytów BG” czeka, aż Nightscout doczyta dane, i sam znika po świeżym odczycie | wygaszony |
| 1498261 | 06.11.2026 | AAPS Test | `ios-bg-alarm-test` | [`ad9e314`](https://github.com/b-hubit/AndroidAPS/commit/ad9e314) | Test 2: nowe połączenie z Nightscout po powrocie z tła, poprawione czekanie po zamrożeniu (zgłoszenie #5495) | aktywny |
| 1521870 | 22.11.2026 | AAPS Live | `ios-live-activity` | [`32daab5`](https://github.com/b-hubit/AndroidAPS/commit/32daab5) | Glukoza na ekranie blokady, w Dynamic Island i na Apple Watch (Live Activity), pushe z Home Assistant | wygaszony |
| 1522067 | 23.11.2026 | AAPS Live | `ios-live-activity` | [`19bf4c4`](https://github.com/b-hubit/AndroidAPS/commit/19bf4c4) | Adres webhooka nie znika już z Ustawień iOS przy starcie | wygaszony |
| 1522097 | 23.11.2026 | AAPS Live | `ios-live-activity` | [`640d4df`](https://github.com/b-hubit/AndroidAPS/commit/640d4df) | Glukoza w jednej linii + licznik czasu (błąd: pusty pasek) | wygaszony |
| 1522118 | 23.11.2026 | AAPS Live | `ios-live-activity` | [`9a6b1b6`](https://github.com/b-hubit/AndroidAPS/commit/9a6b1b6) | Godzina odczytu zamiast licznika – pasek znowu widoczny | wygaszony |
| 1522547 | 23.11.2026 | AAPS Live | `ios-live-activity` | [`bcf2d50`](https://github.com/b-hubit/AndroidAPS/commit/bcf2d50) | „3' temu” zamiast godziny, minuty odświeżane przez Home Assistant | aktywny |
| 1522607 | 23.11.2026 | AAPS Live | `ios-live-activity` | [`be85022`](https://github.com/b-hubit/AndroidAPS/commit/be85022) | Osobny pasek dla każdego iPhone'a – kilka osób może obserwować jednocześnie (aplikacja wysyła identyfikator urządzenia) | aktywny |
| 1525674 | 25.11.2026 | AAPS Live | `ios-live-activity` | [`9e86e34`](https://github.com/b-hubit/AndroidAPS/commit/9e86e34) | Ostrzeżenia na pasku: czerwony (!) = brak aktualizacji od 5 min, pomarańczowy ⚠ = odczyt starszy niż 11 min (wymaga nowego `aaps_live_activity.py`) | aktywny |
| 1534200 | 01.12.2026 | AAPSClient | `ios-trend-arrow` | [`e3f1993`](https://github.com/b-hubit/AndroidAPS/commit/e3f1993) | **AAPS 4.0.1** + strzałka Dexcom, bez paska Live. Dawne poprawki szybkości są już oficjalne (4.0.1) | aktywny |
| 1534312 | 01.12.2026 | AAPS Live | `ios-live-activity` | [`626d263`](https://github.com/b-hubit/AndroidAPS/commit/626d263) | **AAPS 4.0.1** + strzałka Dexcom + pasek Live z ostrzeżeniami (ekran blokady, Dynamic Island, Watch, CarPlay). Dawne poprawki szybkości i alarmu „brak odczytów” są już oficjalne (4.0.1) | aktywny |
| 1538470 | 04.12.2026 | AAPS Live | `ios-live-activity` | [`2fccde6`](https://github.com/b-hubit/AndroidAPS/commit/2fccde6) | 4.0.1 dalej dawał fałszywy alarm „brak odczytów BG” zaraz po otwarciu: sprawdzanie co 5 min mogło ruszyć przed wstrzymaniem alarmu po powrocie. Teraz samo wstrzymuje alarm po uśpieniu (zgłoszenie #5495) | **aktualny** |
| 1561512 | 20.12.2026 | AAPSClient | `ios-trend-arrow` | [`f609166`](https://github.com/b-hubit/AndroidAPS/commit/f609166) | AAPS 4.0.1 + strzałka Dexcom, bez paska Live, z poprawką fałszywego alarmu „brak odczytów BG” po otwarciu (`3f458b6`, zgłoszenie #5495) | **aktualny** (zapasowy, bez paska Live) |

## Gałęzie

| Gałąź | Do czego |
|---|---|
| `master` | Oficjalny AAPS + workflow do TestFlight. Bez zmian w aplikacji. |
| `dev` | Kopia oficjalnej gałęzi `dev` (4.0.1-dev), nie jest budowana. |
| `ios-trend-arrow` | Strzałka Dexcom + szybszy start (build zapasowy, „AAPSClient”). |
| `ios-live-activity` | Wszystko + poprawka alarmu + Live Activity + komplikacja Kalendarz (codzienny build, „AAPS Live”). |
| `ios-builds` | Ta tabela. |

Gałęzie `b-hubit-ios-testflight`, `b-hubit-ios-match`, `ios-perf-test`, `ios-bg-alarm-test` i `komplikacja` są usunięte: ich zmiany są w `master` albo `ios-live-activity`, a commity z tabeli nadal działają.

## Zgłoszenia w oficjalnym repo

| Zgłoszenie | Temat | Stan |
|---|---|---|
| [#5484](https://github.com/nightscout/AndroidAPS/issues/5484) | Wolny start na iOS (strefa czasowa) | Poprawione w `dev` (`d891e61`, `11f05d3`) |
| [#5485](https://github.com/nightscout/AndroidAPS/issues/5485) | Pierwsze przeliczenie IOB czeka na zdarzenie | Poprawione w `dev` (`4399aea`, `9668ca4`) |
| [#5495](https://github.com/nightscout/AndroidAPS/issues/5495) | Fałszywy alarm „brak odczytów BG” po starcie / powrocie | Poprawione w `dev` (`3c05320`), ale w 4.0.1 został wyścig; nasza poprawka w testach: `2fccde6` (AAPS Live), `3f458b6` (AAPSClient) |
| [#5512](https://github.com/nightscout/AndroidAPS/issues/5512) | Inna strzałka trendu niż w Dexcomie | Otwarte |
