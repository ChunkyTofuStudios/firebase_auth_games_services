## 4.0.0

* Upgrade `firebase_auth` dependency to v7
* Requires Flutter `3.44.0` / Dart `3.12.0` or later
* Requires Android `minSdk` `24`
* Support Flutter `3.50` on Android (AGP 9 and built-in Kotlin)

## 3.1.0

* Add Swift Package Manager support on iOS (CocoaPods remains supported)
* Requires Flutter `3.41.0` or later

## 3.0.1

* Upgrade dependencies

## 3.0.0

* Upgrade `firebase_auth` dependency to v6
* Requires iOS min deployment target `15.0` 
* Android minSdk remains unchanged at `23`

## 2.2.1

* Upgrade dependencies

## 2.2.0

* Fixes a bug where silent login on iOS would sometimes show the GameKit UI.

## 2.1.0

* Fixes a bug where silent login on iOS wasn't working.

## 2.0.0

* BREAKING: Simplified API using getters.
* New getter FirebaseAuth.isGamesServicesAvailable to check if the current Platform is supported.

## 1.1.2

* Fix exceptions when running on web.

## 1.1.1

* Moved GitHub repository under an organization (Chunky Tofu Studios)

## 1.1.0

* Remove dependency on https://pub.dev/packages/games_services.
* Fix an error where login would hang on iOS if user declines to login too many times.

## 1.0.2

* Implement missing method.

## 1.0.1

* Fix broken image links in README.

## 1.0.0

* Initial release.
