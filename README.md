# Boarding House Ledger

A local Flutter ledger for a boarding-house owner to record who should pay, who should receive, and whether each member is balanced.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-6750A4?logo=materialdesign&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

<img src="assets/app_icon.png" alt="Boarding House Ledger app icon" width="120">

## What it does

**Boarding House Ledger** (`boarding_money_app`) keeps a private money record for one owner and the people in a boarding house. Amounts are in Sri Lankan rupees (LKR). Members and transactions are stored in SQLite on the device. The PIN, dark-mode choice, and owner profile are stored in shared preferences.

The first launch asks for the owner's name (and an optional photo) and a 4-8 digit PIN. After unlock, the app opens on the dashboard.

## Key features

- **PIN gate.** Create a PIN, unlock the app, change the PIN, or lock it again from Settings.
- **Members.** Add, edit, and delete people. Photos can be taken with the camera or chosen from the gallery and are copied into the app's `member_photos` folder. Deleting a member also deletes that member's transactions.
- **Transactions.** Record **Should Pay** (member → owner, shown in red) or **Should Receive** (owner → member, shown in green). Each entry has an amount, a reason, and a date and time, and can be edited or deleted.
- **Dashboard.** Opens by default. Each member shows given total, received total, net, and a status of **Needs to pay**, **Will receive**, or **Balanced**. Two summary cards above the list are titled **Total Received** and **Total Pending Payment**.
- **Member profile.** Tap a member to see their history. **Complete Balance** writes one offsetting transaction, marked completed, so that member's net returns to zero. Completed rows are shown in blue.
- **Settings.** Dark mode, owner name and photo, change PIN, and lock the app.

## Tech stack

| Piece | Role |
| --- | --- |
| Flutter, Dart `^3.10.8` | Material 3 UI (seed color `#00695C`) |
| sqflite, path | Local database `boarding_money.db` (`members`, `transactions`) |
| shared_preferences | PIN, dark mode, owner name and photo path |
| image_picker, path_provider | Camera and gallery photos |
| intl | LKR formatting and dates |

## Getting started

Install the [Flutter SDK](https://docs.flutter.dev/get-started/install) (stable channel, Dart 3.10.8 or newer). From the project root:

```bash
flutter pub get
flutter run
```

On Windows, repeat Android debug runs with the script already in the repo. It skips `pub get`:

```powershell
.\dev_run.ps1
```

That runs:

```powershell
flutter run --debug --fast-start --no-pub
```

- The first run is slower while Gradle and the Flutter cache warm up.
- Later runs are much faster.
- If dependencies changed, run `flutter pub get` once before `dev_run.ps1`.

Other commands:

```bash
flutter analyze
flutter test
```

`flutter test` runs `test/widget_test.dart`, which checks that the PIN gate builds.

The repo includes the standard Flutter platform folders (Android, iOS, web, Windows, macOS, and Linux). `dev_run.ps1` is the Android debug path.

## Project structure

```
lib/main.dart           UI, models, PIN, preferences, and SQLite
test/widget_test.dart   Smoke test for the PIN gate
dev_run.ps1             Faster Android debug reruns
assets/app_icon.png     App icon
android/  ios/  web/    Platform runners, plus linux/, macos/, windows/
```

## Author

[Arosh Wijesinghe](https://github.com/aroshwijesinghe) — AI undergraduate, University of Moratuwa, Sri Lanka.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.
