# HSE-EXAM Universal — Android
Android pilot for HSE-EXAM WEB 2.0.8 / ADS 1.0.
This repository initially contains only the Android shell, not the commercial question bank.
**Before uploading the HTML, make this repository private (Settings → General → Danger Zone → Change repository visibility).**
Upload the original HTML as `app/src/main/assets/index.html`. A push to that path starts the APK workflow; or select Actions → HSE Android APK → Run workflow.
Download the ZIP artifact HSE-EXAM-2.0.8-android-debug after a successful run.
Local build: JDK 17, Android SDK platform 35, Gradle 8.9; run `gradle :app:assembleDebug`.
Minimum Android 8.0; update Android System WebView for XLSX import. Debug/test build, offline, no internet permission. Use fictional data. Commercial activation is not implemented. The HTML and correct answers are extractable from an APK; use a protected server for official exams. Uninstalling clears the local database. Export backups before updating.
