NK MEDIA Billing - Android APK project

The original HTML file is included unchanged at:
app/src/main/assets/index.html

The Android app displays that HTML in a WebView. JavaScript, browser local storage,
and the signature-image file picker are enabled. The HTML page itself is not redesigned.

BUILD AN APK WITHOUT ANDROID STUDIO (CLOUD BUILD)
1. Download and extract this ZIP.
2. In a browser, sign in to GitHub and create a new empty repository.
3. Upload all files and folders from the extracted project into the repository's main branch.
   Make sure the .github/workflows/build-apk.yml file is included.
4. Open the repository's Actions tab. Select "Build NK MEDIA Billing APK".
5. Tap "Run workflow" (or wait for the automatic build after uploading).
6. When the workflow succeeds, open that run and download the artifact named
   "NK-MEDIA-Billing-APK". It contains app-debug.apk.
7. On your Android phone, open the downloaded APK and allow installation from
   that source if Android asks. Then install.

NOTES
- No Android Studio is needed for this cloud-build method.
- GitHub account and internet access are required.
- This workflow creates a debug APK suitable for direct testing/installation.
- An APK is not included in this ZIP because this environment does not have the
  Android SDK/build tools needed to compile it locally.
- The uploaded HTML is preserved byte-for-byte in app/src/main/assets/index.html.
