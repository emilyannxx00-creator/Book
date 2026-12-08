# BookShelf Scanner

An Android Studio project for a personal book inventory app. Includes ISBN barcode scanning (Chrome/WebView BarcodeDetector where supported), manual ISBN entry, Google Books/Open Library lookup, cover/page photo attachments, local library storage, search, sorting, duplicate counts, and editable book details.

## Build an APK
1. Open this folder in Android Studio.
2. Let Gradle sync (Android Studio may download the Android Gradle Plugin).
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK will be under `app/build/outputs/apk/debug/`.

This workspace cannot compile/sign an APK itself because the Android SDK/Gradle build environment is not installed. This is the complete source project, not an APK.

## Notes
- Book records and photos are stored locally in the app's WebView storage on the device.
- ISBN lookup uses Google Books and Open Library over the internet.
- Barcode scanning uses the browser BarcodeDetector API. If unavailable on a device, enter the ISBN manually.
- Cover/page images are saved as attachments; automatic visual identification of arbitrary covers/pages requires a separate image-recognition service/API and is not falsely represented as included.

## Automated cloud build (recommended)
The included GitHub Actions workflow `.github/workflows/build-apk.yml` builds the APK in the cloud:
1. Create a GitHub repository and upload the contents of this project.
2. In GitHub, open the **Actions** tab and enable Actions if prompted.
3. Choose **Build BookShelf Scanner APK** and press **Run workflow** (or push to `main`).
4. Open the completed workflow run, scroll to **Artifacts**, and download `BookShelfScanner-debug-apk`.
5. Extract the downloaded artifact and install `app-debug.apk` on your Android phone. Android may ask you to allow installs from that source.

For a Windows computer with Gradle installed, run `BUILD_APK.bat`. The script builds the debug APK locally.
