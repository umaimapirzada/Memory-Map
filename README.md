# MemoryMap — Map Your Memories

Group C · Umaima Pirzada (B24S0557CS001), Maham Bhatti (B24S0993CS027)
Course: Mobile Application Development · Assignment 3 (Data and Functionality)

Pin personal memories (story, date, place) to a location on a map and browse them by date or place.
All data is stored locally in SQLite and survives restarting the app.

## Features
- Create, view, edit and delete memories (delete asks for confirmation)
- Form validation with clear error messages (title, story, place, date, location)
- Search by keyword (title, story, place), filter by date range and place, sort newest/oldest
- Location (the one integration): use device GPS or tap a point on the map
- Map with a pin for every memory, Places view grouped by place
- Handles denied permission, GPS off, timeout and no internet (map tiles) without crashing

## Tech stack
Flutter (Dart) · sqflite (SQLite) · geolocator (GPS) · flutter_map + OpenStreetMap tiles · latlong2

## Database schema
Table `memories`: `id` INTEGER PK AUTOINCREMENT · `title` TEXT · `story` TEXT · `place` TEXT · `date` TEXT (yyyy-MM-dd) · `latitude` REAL · `longitude` REAL

## Code structure
- `lib/models` data model · `lib/data` database layer and store · `lib/services` location service
- `lib/screens` 8 screens · `lib/widgets` shared widgets · `lib/theme` central theme

## Setup
1. Install Flutter and an Android emulator or phone.
2. `flutter pub get`
3. Android permissions are in `android/app/src/main/AndroidManifest.xml` (INTERNET, ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION).
4. `flutter run`
5. Emulator GPS: ⋯ (Extended controls) → Location → set a point → Send.
