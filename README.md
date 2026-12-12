# Android — Club membership check

Checks members at the door of a private club. Written in Kotlin, targeting Android.

A capture at entry is matched to the member photo; staff get a manual fallback on a miss.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Only tested on the hardware I had around, so your mileage may vary.
