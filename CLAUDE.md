# CLAUDE.md — WhopClipper.Phone

Android companion app for WhopClipper (a desktop app that cuts long videos into vertical clips and
schedules them to YouTube). The phone shows the posting schedule, plays clips, and raises reminders and
alarms; it syncs with the desktop app through Firebase.

Kotlin, Jetpack Compose (Material 3), minSdk 26, target/compile SDK 35, JVM 17.
Firebase Auth + Firestore + Cloud Messaging, WorkManager for background sync, ZXing for QR pairing.

## Build and test

There is no Gradle wrapper in this repository. With JDK 17, the Android SDK and Gradle 8.11 installed:

```powershell
gradle -p . assembleRelease testDebugUnitTest lintRelease
gradle -p . testDebugUnitTest          # JVM unit tests and Compose UI tests (Robolectric)
```

Release signing reads the keystore path and password from environment variables
(`WHOP_PHONE_STORE_FILE`, `WHOP_PHONE_STORE_PASSWORD`); never hard-code them. Install on a device with
`adb install -r app/build/outputs/apk/release/app-release.apk`.

## Layout

```
app/src/main/java/com/whopclipper/phone/
  MainActivity.kt        entry point; also opens a clip from intent extras (`clipId`, `action`)
  PhoneViewModel.kt      UI state for the Compose screens
  PhoneSync.kt           Firestore sync and pairing with the desktop app
  ScheduleCipher.kt      AES-GCM decryption of the schedule; the pairing id and revision are bound in as AAD
  PhoneStore.kt          local persistence
  Alarms.kt, AlarmRing.kt, Notifications.kt   reminders and full-screen alarms
  Thumbs.kt              thumbnail cache with size limits
  ui/                    Compose screens and components
app/src/test/java/...    JVM tests (schedule, cipher, thumbnail cache, UI)
firebase/firestore.rules access rules: a paired device reads its pairing and writes only its own FCM token
```

## Conventions

- Schedule data is encrypted on the desktop and decrypted on the phone; Firestore must only ever see
  ciphertext. Changes to `ScheduleCipher` need matching tests and must stay compatible with the desktop
  side.
- Keep Firestore rules least-privilege, and update `firebase/firestore.rules` in the same change as any
  new document path.
- Background work goes through WorkManager. Alarms use `setExactAndAllowWhileIdle` and are re-armed on
  `BOOT_COMPLETED` and app updates; keep both paths working when touching `Alarms.kt`.
- Comments explain why (device quirks, platform limits), not what the code does.

## Gotchas

- Some OEM ROMs (MIUI/HyperOS) kill background work and block injected input; test reminders and alarms
  on a real device, not only the emulator.
- `adb shell input tap` may be ignored on such devices; `screencap` and `uiautomator dump` still work for
  checking the screen.

## Never

- Commit `google-services.json`, keystores, signing passwords or Firebase admin credentials.
  This repository is public.
