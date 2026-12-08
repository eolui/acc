# Campus Gym Tracker

My senior capstone project (B.S. in Software Development, Grand Canyon University, 2025). It's a
Flutter app that shows students how full each gym is before they leave to work out.

## How it works

- Students sign up and log in with email and password. The app gives each student a QR code with
  their name and email.
- At the gym entrance, a staff member signs in with that gym's staff account and scans the student's
  QR code with the phone camera.
- Each scan adds one to that gym's occupancy and logs a check-in with a timestamp. Every two hours
  the counts reset to zero, so the meter shows recent traffic.
- The home screen and the gym list show every gym's occupancy live, as a bar against the gym's
  capacity. The bar turns red at 80% full.
- Each gym also has a page that lists its equipment.

The demo has five gyms: Tempe, Scottsdale, Phoenix, Peoria and Mesa.

## Why QR codes

Students already scan their ID when they walk into the gym, and the idea was to count those scans.
I couldn't get access to real student ID data for the project, so the app makes its own QR code for
each student as a stand-in for the ID.

## Built with

- Flutter and Dart
- Firebase Authentication (email and password)
- Cloud Firestore for gyms, check-ins and equipment
- Firebase Realtime Database for user profiles
- The `camera` plugin and Google ML Kit barcode scanning for the staff scanner
- `qr_flutter` for the students' QR codes

## Running it

1. Install Flutter.
2. Create a Firebase project and connect the app to it with `flutterfire configure`, which replaces
   `lib/firebase_options.dart`. Turn on Email/Password sign-in, Cloud Firestore and Realtime
   Database.
3. In Firestore, add a `gyms` collection with one document per gym (for example `tempe`), each with
   `curOccupancy` and `maxOccupancy` fields. `maxOccupancy` defaults to 50 when it's missing.
4. Run `flutter pub get`, then `flutter run` on a phone. The scanner needs a real camera.

Staff accounts are matched to gyms by email in `getGymIdFromAdmin` in
`lib/screens/admin_scan_page.dart`.

The two-hour reset isn't part of this repository, so a new setup needs its own scheduled job (a
Cloud Function, for example) that sets each gym's `curOccupancy` back to 0 every two hours.

## Limitations

- Staff accounts are mapped to gyms in code rather than in the database.
