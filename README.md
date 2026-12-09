# MemoryMap — Map Your Memories

Group C · Umaima Pirzada (B24S0557CS001), Maham Bhatti (B24S0993CS027)
Course: Mobile Application Development · Assignment 2 (User Interface and Navigation)

Flutter app front end built with **dummy data only** (no database, GPS or real map yet; those are Assignment 3).

## Run
```
flutter pub get
flutter run
```
Requires Flutter (stable) and an Android emulator or phone.

## Screens built (7)
| # | Screen | File |
|---|--------|------|
| 1 | Timeline (start screen, list) | `lib/screens/timeline_screen.dart` |
| 2 | Map (placeholder map, pins, preview) | `lib/screens/map_screen.dart` |
| 3 | Places (grouped by place) | `lib/screens/places_screen.dart` |
| 4 | Add / Edit Memory (form) | `lib/screens/add_edit_screen.dart` |
| 5 | Memory Detail | `lib/screens/detail_screen.dart` |
| 6 | Search / Filter | `lib/screens/search_screen.dart` |
| 7 | Settings | `lib/screens/settings_screen.dart` |

## Navigation
Bottom tabs (Timeline, Map, Places, Settings) in `home_shell.dart`; all other screens are pushed on top. Routes are defined in `lib/routes.dart`.

## Reusable widgets (`lib/widgets/`)
`MemoryCard`, `PrimaryButton`, `AppInputField`, `MemoryAppBar`, `EmptyState`, `PhotoPlaceholder`, `MiniMap`/`FakeMapPainter`, `ResponsiveBody`.

## Theme
All colours, spacing and text styles are in `lib/theme/app_theme.dart` (Assignment 1 style guide).

## Git workflow
Feature branches, small commits, pull request reviewed by the other member, e.g. `feature/theme-and-widgets`, `feature/timeline-search`, `feature/add-edit-detail`, `feature/map-places-settings`.
