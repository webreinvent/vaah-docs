---
title: Version
---


::alert{type="danger" class="p-4 mb-4 text-sm text-red-800 border border-red-300 rounded-lg bg-red-50 dark:bg-gray-800 dark:text-red-400 dark:border-red-800" role="alert"}
requirements   
We try to use the latest stable version released by flutter, thus as of now VaahFlutter depends on dart SDK version 3.13.4 and flutter version 3.47.5

The `root/pubspec.yaml` file contains `sdk` and `flutter` properties which are used to define dart sdk and flutter versions.
- sdk: ">=3.13.4"
- flutter: ">=3.47.5"

Android builds use AGP 9.0.1 / Gradle 9.1.0 / Kotlin 2.3.20 with compileSdk/targetSdk 36, and the iOS minimum deployment target is 15.0.
::
