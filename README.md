# Daily Grind: Android/iOS app

`www/index.html` is the app. It already calls Capacitor's LocalNotifications plugin, so the native build gets real alarms that ring even when the app is closed.

## Android APK (Windows/Mac/Linux)

1. Install Node.js (LTS) and Android Studio.
2. Open a terminal in this folder and run:
   ```
   npm install
   npx cap add android
   npx cap sync
   npx cap open android
   ```
3. Android Studio opens. Let Gradle finish syncing, then go to Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The APK is at `android/app/build/outputs/apk/debug/app-debug.apk`. Copy it to your phone and install it. Allow "install unknown apps" when asked.

For a Play Store release, use Build > Generate Signed Bundle / APK instead.

## iOS (needs a Mac with Xcode)

```
npx cap add ios
npx cap sync
npx cap open ios
```
Then run it from Xcode on your iPhone.

## Notes

- To change the app icon, replace the files in `android/app/src/main/res/mipmap-*` after `cap add android`.
- Data is saved on the phone (localStorage). Use the Backup section in the Today/Stats tab to keep a copy.
- After any change to `www/index.html`, run `npx cap sync` again before rebuilding.
