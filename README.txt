NK MEDIA Billing - Android Studio project

IMPORTANT
- The original HTML is included unchanged at:
  app/src/main/assets/index.html
- This is an Android WebView wrapper around that HTML. It does not redesign or rewrite the billing page.
- An APK has not been compiled in this environment because the Android SDK / Android Gradle build tools are not installed here.

BUILD APK
1. Install Android Studio on a computer.
2. Open this project folder in Android Studio.
3. Allow Gradle sync and install the requested Android SDK (API 35) if prompted.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. When the build finishes, choose Locate. The APK will be in:
   app/build/outputs/apk/debug/app-debug.apk

The app enables JavaScript and local storage for the existing HTML and supports choosing a signature image through its file input.
