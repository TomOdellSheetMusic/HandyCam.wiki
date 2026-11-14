# Building and Contributing

## Build locally

The project is an Android Gradle application using the checked-in Gradle wrapper. Install JDK 17 and the Android SDK with platform API 36 and the build tools required by the Android Gradle plugin. Android Studio can manage these dependencies. Point Android Studio to the SDK or set `sdk.dir` in the ignored `local.properties`; set `JAVA_HOME` to the JDK. See [README](https://github.com/TomOdellSheetMusic/HandyCam#build-instructions) for an environment-variable example.

From the repository root:

```sh
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

On Windows use `gradlew.bat` instead. The debug APK is placed under `app/build/outputs/apk/debug/`. First builds need network access to download Gradle and dependencies. To run instrumented tests, connect an authorized device or start an emulator and run `./gradlew :app:connectedDebugAndroidTest`.

The automated unit tests cover selected helpers and do not replace camera, audio, OBS and device testing. Consult the [development branch release checklist](https://github.com/TomOdellSheetMusic/HandyCam/blob/dev/RELEASE_CHECKLIST.md) for a manual test matrix.

## Release signing

`./gradlew :app:assembleRelease :app:bundleRelease` builds release artifacts. Local release builds fall back to the debug keystore when no release keystore is configured; such APKs are not suitable as a publisher's production update. The release workflow requires configured signing secrets and attaches signed artifacts to a release. Never commit keys or passwords. Android requires update APKs to use a compatible signing identity and increasing version codes.

## Contribute

Discuss significant changes in a [GitHub issue](https://github.com/TomOdellSheetMusic/HandyCam/issues), make a focused change, run the relevant build and checks, and open a pull request describing behavior and testing. For device-specific camera work, include model, Android version, source, codec and reproduction steps. The project is licensed under GPL-3.0; see [LICENSE](https://github.com/TomOdellSheetMusic/HandyCam/blob/main/LICENSE).
