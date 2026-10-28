# MemoryMap — Map Your Memories

**Course:** Mobile Application Development (Assignment 1)
**Group:** Group C
**Members:** Umaima Pirzada – B24S0557CS001, Maham Bhatti – B24S0993CS027

## Description
MemoryMap lets users pin personal memories to places they have visited: add a short story (and optionally a photo), save the location on a map, and browse memories by place or by date. All data is stored locally on the device; no account is required.

## Planned features
**Must:** add / view / edit / delete a memory; set location by GPS or by tapping the map; timeline list; memory detail; map with pins; browse by place; search by keyword and filter by date range.
**Should:** attach a photo from the gallery; sort newest/oldest; light/dark theme.
**Could:** cloud backup, export a memory as an image, PIN lock, user accounts.

## Tech stack
Flutter (Dart) · SQLite via `sqflite` · `flutter_map` + `latlong2` · `geolocator` · `image_picker` · Android Studio / VS Code · Git & GitHub.
Approach: cross-platform (demonstrated on Android).

## Setup
1. Install Flutter and Android Studio, then run `flutter doctor`.
2. `git clone <repo-url> && cd memorymap`
3. `flutter pub get`
4. Start an emulator or connect a phone, then `flutter run`.

## Folders
- `docs/` – report, wireframes, diagrams
- `lib/` – app source
