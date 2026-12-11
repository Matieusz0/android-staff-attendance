# Android Kotlin starter: Employee Attendance Face Check

Record staff clock-in and clock-out with face recognition, with liveness to stop buddy punching.

A Android (Kotlin) starter for employee attendance face check, built around the FaceOnLive SDK.

## Files

```
android-staff-attendance/
├── README.md
├── .gitignore
├── app/build.gradle.kts
├── app/src/main/AndroidManifest.xml
└── app/src/main/java/com/example/app/MainActivity.kt
```

## Prerequisites

- Android Studio, current stable release
- An Android phone with a front camera
- The FaceOnLive Android AAR from its release page

## Why this starter

- Time and attendance terminals and mobile check-in
- Liveness check against photo or video spoofing
- Works offline on site devices
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), written in Kotlin
- Includes starter Kotlin source files for the app

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Android releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Android/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
4. Open the project in Android Studio and run it on a test device.

Tip: Keep the AAR in the `libs/` folder so the SDK stays separate from your own code.

## Use case notes

Attendance flows run many times a day, so the capture has to be short and the retry message clear. A staff member who is not recognised should be able to try again without help.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android docs.
