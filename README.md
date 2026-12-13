Mudzi Ride 1.0 — Kotwa demonstration app

This is a Flutter Android demo of the Mudzi Ride passenger/driver experience.


Included


Passenger and driver demo views

Pickup and destination fields

Passenger-proposed fare

Sample driver offers and driver selection

Driver counter-offer simulation

Booking status and reset

USD fare display


Important limitations

This is a local demonstration only. It has no backend, real accounts, GPS, live driver matching,
push notifications, payment processing, or real booking capability. All drivers, ratings, prices
and distances shown are sample data. Do not use this demo to arrange real passenger journeys.


Build an Android APK

You need Flutter SDK and Android Studio / Android SDK installed on a computer.



Create a new Flutter project:
flutter create mudzi_ride

Replace the generated pubspec.yaml with the one in this package.

Replace lib/main.dart with this package's lib/main.dart.

From the project folder run:
flutter pub get
flutter run

To build a debug APK:
flutter build apk --debug
APK output: build/app/outputs/flutter-apk/app-debug.apk


For a release APK, configure Android signing before running flutter build apk --release.
Do not distribute an unsigned/debug build as a production application.


Suggested next phase

Add Firebase authentication, Firestore booking records, server-side fare negotiation,
FCM notifications, map/GPS services, driver verification, trip safety features and an admin web panel.
Complete legal, privacy, insurance and transport-regulatory checks before any real-world launch.

