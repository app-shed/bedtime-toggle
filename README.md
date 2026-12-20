# Bedtime Toggle

Android bedtime mode toggle with a Quick Settings tile, a 30-minute pause, and a nightly schedule.

## Download and set up

1. On your Android phone, open **Releases** and tap **BedtimeToggle.apk** under **Assets**. This is for Android 10 or later and is not a Play Store release.
2. Open the downloaded file. Android may ask whether to allow installation from the app you used to download it. If you choose to grant that permission, you can switch it off again after installation. Leave Play Protect on.
3. Open **Bedtime Toggle**, tap **Open Modes Permission Settings**, and enable Do Not Disturb access for Bedtime Toggle. Return to the app and test the toggle before relying on the schedule.
4. Tap **Add Quick Tile** for the notification shade. For scheduling, turn on **Automatic Schedule**, select your bedtime and wake-up times and active nights, and enable **Exact Alarms** if prompted and you want precise timing.

The app stores its preferences on the device and does not request internet access. The source uses the newer Modes APIs for display effects on compatible Android 15+ phones; Android 10–14 chiefly supports Do Not Disturb and scheduling. Phone-specific behaviour has not been tested here.

## Source and builds

`bedtime-toggle-source.zip` contains the Android Studio project. The GitHub Actions workflow unpacks it, compiles it with Java 17, Gradle 8.10.2 and Android SDK 35, verifies the APK signature, and publishes the result under Releases. Version 1.0.3 and later use the same release signing key. If you have version 1.0.2 or older installed, note your schedule and settings, turn off Bedtime Mode if it is active, then uninstall the old version before installing 1.0.3 or later. Uninstalling clears the app's saved settings. Future versions signed with the same key can be installed over 1.0.3.
