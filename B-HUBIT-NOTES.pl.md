# Notatki dla Claude'a – praca nad AAPS w b-hubit / TomaszSmart

[🇬🇧 English version](B-HUBIT-NOTES.md)

Przeczytaj to na początku każdej nowej sesji o AAPS, razem z [B-HUBIT.pl.md](B-HUBIT.pl.md).
`CLAUDE.md` w tym repozytorium należy do oficjalnego projektu (komputery Windows i macOS jego
twórcy); w sesji w chmurze jego zasady o komputerach nie obowiązują, zasady o kodzie tak.

W grudniu 2026 Tomasz przeszedł na nowe konto Claude. Pamięć starego konta nie jest dostępna:
wszystko, czego potrzebuje nowa sesja, jest tutaj, w `B-HUBIT.md` i w gałęzi `ios-builds`.

## Kto i jak

- Właściciel: Tomasz (GitHub `TomaszSmart`, organizacja `b-hubit`). **Rozmawiaj z nim po polsku.**
  Kod, komentarze i opisy commitów prostym angielskim. Dokumentacja: angielska + polska kopia (`X.pl.md`).
- **Najpierw analiza.** Powiedz, co myślisz, i zaproponuj; zmieniaj kod dopiero po jego zgodzie.
  **Build TestFlight tylko na jego polecenie.** „nic nie rób” / „tylko analizuj” = tylko analiza.
- Commity: autor `Tomasz Biszczak`, z dopiskiem `Co-Authored-By: Claude`. Praca AI nigdy nie może
  wyglądać na jego własną.
- Nigdy nie commituj sekretów (klucze, tokeny, id webhooków – id webhooka to hasło; `aaps.log` jest
  prywatny). Jeśli wklei je na czacie, powiedz mu, żeby je wymienił.
- **Nigdy nie otwieraj pull requestów do nightscout/AndroidAPS** – ich CONTRIBUTING zabrania PR-ów
  od AI. Problemy zgłaszaj jako issue (albo komentarze) z informacją, że pomagał asystent AI.

## Repozytoria

| Repozytorium | Co | Uwagi |
|---|---|---|
| `b-hubit/AndroidAPS` (to) | AAPSClient na iOS do TestFlight | gałęzie i buildy: [B-HUBIT.pl.md](B-HUBIT.pl.md), gałąź `ios-builds` |
| `TomaszSmart/AndroidAPS` | **pełne AAPS** na Androida na telefon z AAPS, podpisane jego kluczem | gałąź `native-trend-arrow` = codzienny build (oficjalne + natywna strzałka Dexcom), `dev-trend-arrow` = oficjalny `dev` + strzałka; workflow „Build signed AAPS (fork)” kładzie APK na jego Dysku Google (`AAPS/fork-builds`); ma własne `B-HUBIT.md` |
| `TomaszSmart/xDrip-Dexcom-G7-native-trend-arrow` | xDrip z natywną strzałką Dexcom | gałąź `native-dexcom-trend` |
| `b-hubit/Glucose-Live` | osobna aplikacja (Live Activity z dowolnego Nightscouta, serwer na Cloudflare) | **osobny projekt i czat**; własne `CLAUDE.md`; nie mieszać z tym forkiem |
| `b-hubit/Match-Secrets` | podpisywanie iOS (Fastlane Match) | nigdy nie odczytywać ani nie zmieniać |

## Konfiguracja (co gdzie działa)

- AAPS (pełne, pętla zamknięta) na telefonie z Androidem; wysyła do głównego Nightscouta (Heroku).
  Drugi Nightscout (`cgm.b-hubit.com`) kopiuje z niego przez nightscout-connect.
- AAPSClient: dwa iPhone'y (build „AAPS Live” z `ios-live-activity`) i tablet z Androidem (Fully
  Kiosk, panel Home Assistant).
- Home Assistant robi powiadomienia, których AAPSClient na iOS nie da rady (aplikacja jest
  zamrażana w tle): patrz „Home Assistant” niżej.

## GitHub Actions – czego się nauczyliśmy

- **iOS TestFlight (b-hubit)**, ręcznie. Czasem brakuje maszyn macOS: zadanie, które czeka 15 min
  w kolejce, jest anulowane bez żadnego kroku. „Re-run” nie pomaga – uruchom **nowy** przebieg
  (`gh workflow run "iOS TestFlight (b-hubit)" -R b-hubit/AndroidAPS --ref <gałąź>`). ~30–60 min.
  Numer builda (minuty od 2024-01-01) jest w logu w linii
  „Successfully finished processing the build 4.0.1 - NNNNNNN”. Potem dopisz wiersz w `ios-builds`
  (README.md + README.pl.md).
- **Unit tests (JVM)**, ręcznie, ~30 min; ten sam zestaw co CI twórców. Działa w tym forku tylko
  dlatego, że istnieje zmienna repozytorium `RUN_CI=true` (ustawiona 2026-12-04).
- Sesja w chmurze nie ma Android SDK ani Maca: bez lokalnego Gradle, testy tylko przez Actions.
  Pobieranie artefaktów jest zablokowane; wyniki czytaj z logu przebiegu.
- W Xcode `AAPS_MARKETING_VERSION:default=` musi się zgadzać z `Versions.appVersion`, inaczej
  sprawdzenie wersji w Gradle zatrzyma build iOS.
- Workflow uruchamiany przy `push` działa w każdym repozytorium, do którego wypchnięto gałąź –
  wypchnięcie `dev-trend-arrow` do b-hubit uruchomiło tam niechciane buildy. Nie przenoś takich gałęzi.
- `[skip ci]` w commicie z pusha pomija przebiegi uruchamiane przez push.

## Fakty o AAPS

- Wersja dev (np. 4.0.2-dev-a) działa **tylko w pętli otwartej**, dopóki w folderze `extra` AAPS
  nie ma pustego pliku `engineering_mode`. Wersje wydane go nie potrzebują.
- 4.0.1 (30.11.2026) zawiera prawie cały `dev`. Twórcy dodali Firebase Crashlytics – Tomasz
  zdecydował, że zostaje bez zmian.

## Otwarte sprawy

1. **Kontynuacja #5495.** 4.0.1 dalej dawał fałszywy alarm „BG readings missed” zaraz po otwarciu
   AAPSClient (dane były w Nightscoucie). Przyczyna: po wybudzeniu pętla co 5 min w
   `PeriodicMaintenance` może ruszyć w swoim wątku, zanim `AapsAppHost` wstrzyma alarm po powrocie
   na pierwszy plan. Poprawka: pętla sama wstrzymuje alarm, gdy przebieg przychodzi ponad
   2×INTERVAL po poprzednim – `2fccde6` na `ios-live-activity` (build **1538470**, 04.12.2026,
   wszystkie testy JVM zielone) i `3f458b6` na `ios-trend-arrow` (bez builda). **Do zrobienia:**
   jeśli przez kilka dni Tomasz nie zobaczy fałszywego alarmu, napisać komentarz w #5495 z opisem
   wyścigu i poprawki, z informacją, że pomagało AI – bez PR. Możliwy dalszy krok: wstrzymywać alarm
   do pierwszego pobrania z Nightscouta zamiast stałych 5 min.
2. **Dwa paski Live Activity** (niski priorytet): stary zamrożony pasek może zostać obok żywego (po
   aktualizacji aplikacji albo restarcie co 8 h). Poprawka: gdy pojawia się nowa Live Activity,
   zakończyć wszystkie starsze (Glucose Live już tak robi – przenieść pomysł). Wymaga nowego builda
   `ios-live-activity`.
3. Szara wartość na pasku przy ostrzeżeniach – Tomasz: „na razie nie”.
4. #5512 (strzałka trendu inna niż w Dexcom) – otwarte u twórców.

## Home Assistant (konfiguracja jest w Home Assistant, nie w repozytorium)

- Live Activity **AAPS Live**: `ios/live-activity/aaps_live_activity.py` (ta gałąź), co 30 s.
- **Wymagane węglowodany**: sensor REST na `devicestatus` z Nightscouta →
  `openaps.suggested.carbsReq`; powiadomienie, gdy jest powyżej 0.
- **Podany SMB z ilością**: jeden sensor REST na najnowszy wpis SMB, ze stanem `czas|insulina`
  (`scan_interval` 20 s); automatyzacja odpala się na zmianę jego stanu. Dwa osobne sensory się
  ścigały (pokazało 0.05, a w Nightscoucie było 0.1), a `last_bolus_time` z integracji Nightscout
  nie zmieniał się przy każdym SMB – nie wracać do żadnego z nich.
- Kliknięcie w powiadomienie otwiera AAPSClient: iOS przez URL skrótu (Skróty) w polu `url`
  powiadomienia; Android `clickAction: app://info.nightscout.aapsclient`.
- Przycisk na tablecie (Fully Kiosk): skrypt otwiera AAPSClient na 10 min, potem wraca do panelu HA.
- Brak danych / pętla nie działa: jego własna automatyzacja; zaproponowana wersja z powtarzaniem i
  „wróciło do normy” – nie potwierdzono, że jest wdrożona.
- Papertrail (logi Heroku) ma filtry, które ukrywają tokeny.
