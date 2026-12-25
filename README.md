<div align="center">

# Mapbox Assignment

**A small Android app in Kotlin that shows an interactive Mapbox map.**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![Mapbox](https://img.shields.io/badge/Mapbox%20Maps%20SDK-11.6-000000?logo=mapbox&logoColor=white)

</div>

## Overview

A learning project that adds the Mapbox Maps SDK to a native Android app in two ways:

- **In the layout:** `MainActivity` opens first and shows a map of the United States set up in XML.
- **In code:** `SimpleMapActivity` builds the map in Kotlin and sets the camera to latitude 40.0, longitude -74.5 at zoom level 9.

## Built with

Kotlin, Android SDK 34 (minimum 24), Mapbox Maps SDK 11.6.0, Gradle Kotlin DSL

## Run it

1. Clone the project and open it in Android Studio.

   ```bash
   git clone https://github.com/AsadAli2k18/Mapbox-Assignment.git
   ```

2. Create a public token and a secret download token in your [Mapbox account](https://account.mapbox.com/).
3. Put the secret token in your own Gradle file, `~/.gradle/gradle.properties`, so it never reaches Git:

   ```properties
   MAPBOX_DOWNLOADS_TOKEN=your-secret-token
   ```

4. Put the public token in `app/src/main/res/values/mapbox_access_token.xml`.
5. Sync Gradle and run the app on a device or emulator.

## Main files

| File | Purpose |
|---|---|
| `MainActivity.kt` | Start screen, full-screen map |
| `activity_main.xml` | Map view and its starting camera |
| `SimpleMapActivity.kt` | Map created and positioned in code |
| `settings.gradle.kts` | Mapbox package repository |
