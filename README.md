# ChargeHub

ChargeHub is a Flutter application for discovering nearby electric vehicle (EV) charging stations.

## Current project focus

- Discover charging stations around the user's location.
- Display station locations on a map.
- Integrate charging-station data from OpenStreetMap (OSM) and Open Charge Map.
- Keep presentation, domain, and data responsibilities separated.
- Manage application state with Riverpod.

## Tech stack

- Flutter and Dart
- Riverpod
- Geolocator
- HTTP
- flutter_map and MapLibre
- OpenStreetMap and Open Charge Map integrations
- Supabase (where configured)

## Getting started

1. Install Flutter and the Dart SDK version specified in `pubspec.yaml`.
2. Clone this repository.
3. Create a local `.env` file using the project's required environment variable names.
4. Fetch packages and run the app:

   ```bash
   flutter pub get
   flutter run
   ```

## Development checks

Run static analysis and tests before submitting changes:

```bash
flutter analyze
flutter test
```
