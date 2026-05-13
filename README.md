# RoadSoS

RoadSoS is a Flutter hackathon prototype for an AI-powered emergency road rescue assistant.

## Current scope

- One-tap SOS flow with mock alert event
- Mock GPS location card
- Emergency contact alert preview
- Nearby hospitals, trauma centres, police stations, ambulances, fuel stations, and mechanics
- Mock AI first-aid assistant
- Medical profile screen
- Offline emergency mode
- English, Tamil, and Hindi localization
- Admin dashboard placeholder

## Run

Install Flutter, then run:

```bash
flutter pub get
flutter run
```

## Google Maps setup

RoadSoS now uses `geolocator` and `google_maps_flutter`.

Replace `YOUR_GOOGLE_MAPS_API_KEY` in:

- `android/app/src/main/AndroidManifest.xml`
- `ios/Runner/AppDelegate.swift`
- `web/index.html`

Location permissions are configured for Android and iOS. The Nearby Services map falls back to the mock Hosur highway location when permission is denied or unavailable.

If this folder was not created with `flutter create`, generate native platform folders once:

```bash
flutter create --platforms android,ios .
```

The current app uses mock services only. API integrations can be added under `lib/services/` without changing the screen contracts.
