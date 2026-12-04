# Notes for Claude – b-hubit / TomaszSmart AAPS work

[🇵🇱 Wersja polska](B-HUBIT-NOTES.pl.md)

Read this first in every new session about AAPS, together with [B-HUBIT.md](B-HUBIT.md). The
`CLAUDE.md` in this repository belongs to the official project (its maintainer's Windows and macOS
machines); in a cloud session its machine rules do not apply, its code rules do.

Tomasz moved to a new Claude account in December 2026. Nothing from the old account's memory is
available: everything a new session needs is here, in `B-HUBIT.md`, and in the `ios-builds` branch.

## Who and how

- Owner: Tomasz (GitHub `TomaszSmart`, organisation `b-hubit`). **Talk to him in Polish.** Code,
  comments and commit messages in plain, simple English. Docs: English + Polish copy (`X.pl.md`).
- **Analyse first.** Say what you think and propose; change code only after he agrees. **Start a
  TestFlight build only after he says so.** "nic nie rób" / "tylko analizuj" = only analyse.
- Commits: author `Tomasz Biszczak`, with a `Co-Authored-By: Claude` trailer. Never make AI work
  look like his own.
- Never commit secrets (keys, tokens, webhook ids – a webhook id is a password; `aaps.log` is
  private). If he pastes one in the chat, tell him to replace it.
- **Never open pull requests to nightscout/AndroidAPS** – its CONTRIBUTING forbids AI-generated PRs.
  Report problems as issues (or comments) that say an AI assistant helped.

## Repositories

| Repository | What | Notes |
|---|---|---|
| `b-hubit/AndroidAPS` (this one) | iOS AAPSClient for TestFlight | branches and builds: [B-HUBIT.md](B-HUBIT.md), branch `ios-builds` |
| `TomaszSmart/AndroidAPS` | Android **full AAPS** for the AAPS phone, signed with his own key | branch `native-trend-arrow` = everyday build (official + Dexcom native trend arrow), `dev-trend-arrow` = official `dev` + arrow; workflow "Build signed AAPS (fork)" puts the APK on his Google Drive (`AAPS/fork-builds`); its own `B-HUBIT.md` |
| `TomaszSmart/xDrip-Dexcom-G7-native-trend-arrow` | xDrip with the Dexcom native arrow | branch `native-dexcom-trend` |
| `b-hubit/Glucose-Live` | separate app (Live Activity from any Nightscout, Cloudflare server) | **separate project and chat**; its own `CLAUDE.md`; do not mix with this fork |
| `b-hubit/Match-Secrets` | iOS signing (Fastlane Match) | never read out or change |

## Set-up (what runs where)

- AAPS (full, closed loop) on an Android phone; it uploads to the main Nightscout (Heroku). A second
  Nightscout (`cgm.b-hubit.com`) copies from it with nightscout-connect.
- AAPSClient: two iPhones (build "AAPS Live" from `ios-live-activity`) and an Android tablet (Fully
  Kiosk, Home Assistant dashboard).
- Home Assistant does the notifications iOS AAPSClient cannot (the app is frozen in the
  background): see "Home Assistant" below.

## GitHub Actions – things learned

- **iOS TestFlight (b-hubit)**, by hand. macOS runners are sometimes short: a job that waits 15 min
  in the queue is cancelled with no steps. Re-run does not help – start a **new** run
  (`gh workflow run "iOS TestFlight (b-hubit)" -R b-hubit/AndroidAPS --ref <branch>`). ~30–60 min.
  The build number (minutes since 2024-01-01) is in the log line
  "Successfully finished processing the build 4.0.1 - NNNNNNN". Then add a row to `ios-builds`
  (README.md + README.pl.md).
- **Unit tests (JVM)**, by hand, ~30 min; the same suite as upstream CI. Runs in this fork only
  because the repository variable `RUN_CI=true` exists (set 2026-12-04).
- The cloud session has no Android SDK and no Mac: no local Gradle build, tests only via Actions.
  Downloading artifacts is blocked; read results from the run log.
- The Xcode `AAPS_MARKETING_VERSION:default=` must match `Versions.appVersion`, or the Gradle
  version check stops the iOS build.
- A workflow that starts on `push` runs in every repository the branch is pushed to – pushing
  `dev-trend-arrow` to b-hubit once started unwanted builds there. Do not push such branches across.
- `[skip ci]` in a commit of a push skips push-triggered runs.

## AAPS facts

- A dev version (e.g. 4.0.2-dev-a) runs **open loop only** unless an empty file `engineering_mode`
  is in the AAPS `extra` folder. Releases do not need it.
- 4.0.1 (30.11.2026) contains almost all of `dev`. Upstream added Firebase Crashlytics – Tomasz
  decided to leave it as it is.

## Open items

1. **#5495 follow-up.** 4.0.1 still gave a false "BG readings missed" right after opening
   AAPSClient (data was in Nightscout). Cause: on wake-up the 5-min loop in `PeriodicMaintenance`
   can run on its own thread before `AapsAppHost` pre-snoozes the alarm on foreground. Fix: the
   loop pre-snoozes by itself when a pass comes more than 2×INTERVAL after the last one –
   `2fccde6` on `ios-live-activity` (build **1538470**, 04.12.2026, all JVM tests green) and
   `3f458b6` on `ios-trend-arrow` (not built). **To do:** if Tomasz sees no false alarm for a few
   days, write a comment in #5495 describing the race and the fix, saying AI helped – no PR.
   Possible later step: hold the alarm until the first Nightscout load instead of a fixed 5 min.
2. **Two Live Activity bars** (low priority): an old frozen bar can stay next to the live one
   (after an app update or the 8-hour restart). Fix: when a new Live Activity appears, end all
   older ones (Glucose Live already does this – copy the idea). Needs a new `ios-live-activity` build.
3. Grey bar value while warnings show – Tomasz said "not now".
4. #5512 (trend arrow differs from Dexcom) – open upstream.

## Home Assistant (config lives in Home Assistant, not in a repository)

- **AAPS Live** Live Activity: `ios/live-activity/aaps_live_activity.py` (this branch), every 30 s.
- **Carbs required**: REST sensor on Nightscout `devicestatus` → `openaps.suggested.carbsReq`;
  notification when it is above 0.
- **SMB delivered, with amount**: one REST sensor on the newest SMB treatment whose state is
  `time|insulin` (`scan_interval` 20 s); the automation fires on its state change. Two separate
  sensors raced (showed 0.05 while Nightscout had 0.1), and the Nightscout integration's
  `last_bolus_time` did not change on every SMB – do not go back to either.
- Tap on a notification opens AAPSClient: iOS via a Shortcuts URL in the notification `url`;
  Android `clickAction: app://info.nightscout.aapsclient`.
- Tablet button (Fully Kiosk): a script opens AAPSClient for 10 min, then returns to the HA dashboard.
- Stale data / loop not running: his own automation; a version with repeat and "back to normal" was
  proposed, not confirmed as applied.
- Papertrail (Heroku logs) has filters that hide tokens.
