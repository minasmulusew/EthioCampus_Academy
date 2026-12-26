# EthioCampus Academy — Android source project (V4 / 1.3)

## Included
- English / Amharic interface and navy-blue + gold branding
- Course package catalogue and Ethiopian university directory
- Sample quiz, flashcard, local quiz statistics
- Offline starter study notes, search and saved notes
- Prepared offline study tutor (not a live AI service)
- Local student display profile (not secure online authentication)
- PDF picker and in-app WebView PDF preview
- Recent PDF names stored locally; select the PDF again after restarting
- Footer: Minas Mulusew / @lifesoftechnology

## Build APK
Open this folder in Android Studio, sync Gradle, install Android SDK Platform 35 if prompted, then choose Build → Build Bundle(s) / APK(s) → Build APK(s). The debug APK normally appears at app/build/outputs/apk/debug/app-debug.apk.

This is source code, not a compiled APK. It has not been compiled or signed in this environment.

## Limitations
PDFs are previewed locally, not uploaded or permanently copied. The tutor uses prepared explanations, not generative AI. The profile is local-only, not a secure online account. Course content is starter/sample material.


## V5 additions
- Device-local student registration and login prototype using PBKDF2 password hashing; raw passwords are not saved.
- Admin dashboard preview with local-only course and announcement examples.
- Not a real online identity service: production use requires a trusted backend, server-side roles, HTTPS, password reset, and privacy/security review.


## V6 build preparation
- Android version bumped to 1.4 (versionCode 5).
- Cleartext HTTP traffic disabled by default.
- Added Gradle project properties.
- This remains an Android Studio / Gradle source project, not an APK.

### Build on a computer with Android Studio
1. Install Android Studio and Android SDK Platform 35.
2. Open this project folder and allow Gradle sync to finish.
3. Select Build → Build Bundle(s) / APK(s) → Build APK(s).
4. Find the debug APK at `app/build/outputs/apk/debug/app-debug.apk`.

A compiled APK could not be produced in the current build environment because Android SDK,
Gradle, and the Android Gradle Plugin build toolchain are not installed here. Do not treat
this ZIP as an installable APK. The local login/admin functions remain prototypes; use a
secure backend before handling real student accounts or privileged administration.

## V7 — Build APK from GitHub using an Android phone
This project includes `.github/workflows/android-apk.yml`. GitHub can build a debug APK in the cloud, so Android Studio is not required on your phone.

1. Create a GitHub repository and upload the extracted contents of this ZIP.
2. Open the repository's **Actions** tab and enable workflows if prompted.
3. Choose **Build Android APK** and tap **Run workflow**.
4. Wait until the workflow finishes successfully.
5. Open the completed workflow run and find **Artifacts**.
6. Download `EthioCampusAcademy-debug-apk` and extract it. It contains `app-debug.apk`.

This creates a debug APK for testing, not a Play Store release. A signed release APK needs a private signing key; keep that key private and never upload it to a public repository. The APK has not yet been built in this environment; a successful GitHub workflow run is required to verify it.
