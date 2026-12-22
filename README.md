# RydRover for Android

Android prototype for shared transport on Nigerian routes, connecting passengers with commercial drivers. The website is in [rydrover-app](https://github.com/Ibeneme/rydrover-app).

## What's inside

- Separate screens for passengers, drivers, admins and super admins
- Sign-in and onboarding
- Wallet and support
- Data stored on the device with Room

## Tech stack

Kotlin, Jetpack Compose, Material 3 and Room.

## Run it locally

1. Open the project in Android Studio.
2. Let Gradle finish syncing.
3. Run the `app` configuration on an emulator or phone with Android 7.0 (API 24) or later.

## Project structure

```text
app/src/main/java/com/example/
  ui/      Screens for each kind of user
  data/    Database, models, repository and route matching
```
