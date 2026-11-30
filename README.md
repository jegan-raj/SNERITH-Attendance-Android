# SNERITH Attendance Android project

This is a zero-cost Android Studio WebView wrapper for the existing Google Apps Script attendance web app.

## Included
- Kotlin Android app with WebView
- JavaScript and DOM storage enabled for Apps Script HTML Service
- Google Apps Script redirect hosts kept inside the app
- Android runtime fine/coarse location permission
- WebView geolocation permission callback restricted to Google Apps Script hosts
- App name and simple launcher icon

## Build the APK
1. Install Android Studio (free) on a Windows, Mac, or Linux computer.
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the extracted `SNERITH-Attendance-Android` folder.
4. Allow Android Studio to download the Gradle and Android SDK components it requests.
5. Wait for Gradle Sync to finish.
6. Connect an Android phone with USB debugging enabled, or use an emulator.
7. Press **Run** to test the app.
8. To create an APK, choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
9. Android Studio shows a notification with **locate**; the debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## Important testing notes
- The Android app loads the exact Apps Script URL supplied for this project.
- The Apps Script deployment must be accessible to the intended employees. Do not change its access settings without checking your company's security requirements.
- GPS works only when the web page requests browser geolocation and the employee grants Android location permission. The phone's Location setting must also be enabled.
- This wrapper does not add offline attendance or background GPS tracking.
- Test employee login, check-in, check-out, admin access, and GPS on a real Android phone before distributing the APK.
- If the web app opens in Chrome instead of inside WebView, or Google sign-in is blocked, share the error screen so the redirect/authentication handling can be adjusted.
- Keep the Apps Script URL private to your organization where appropriate. This app package contains the URL.
- This is a project source ZIP, not a compiled APK. Android Studio is required to build the APK.


## Optional: build APK using free GitHub Actions (no Android Studio needed)
1. Create a GitHub account if you do not already have one.
2. Create a new repository. A public repository is the easiest way to use the free Actions allowance.
3. Upload the contents of this project folder to the repository root (not the ZIP file itself).
4. Open the repository's **Actions** tab and enable workflows if prompted.
5. Run **Build SNERITH Attendance APK** using **Run workflow**, or push to the `main` branch.
6. When the workflow finishes, open its run, find **Artifacts**, and download `SNERITH-Attendance-debug-apk`.
7. Extract the downloaded artifact and install `app-debug.apk` on your Android phone.

GitHub's free Actions allowance and policies can change; check the limits shown in your account. Do not upload employee data, PINs, service-account keys, or other secrets to the repository. The source includes the Web App URL supplied for this app.
