# Trade Tracker (Flutter, Android)

Client for the Trade Tracker API (spec v1.0). Android 8.0+ (API 26), portrait, Material 3 light/dark.

## 1. Generate the Android project (not included in this zip)
```bash
flutter create . --platforms=android --org com.yourcompany --project-name trade_tracker
flutter pub get
```
Then make these edits (required by the plugins used):

**android/app/build.gradle(.kts)**: `minSdk = 26`.

**android/app/src/main/AndroidManifest.xml** (inside `<manifest>`, above `<application>`):
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.USE_BIOMETRIC"/>
```
On `<application>` add `android:allowBackup="false"` and `android:usesCleartextTraffic="false"` for release.

**MainActivity** (needed by `local_auth`): make it extend `FlutterFragmentActivity`
(`import io.flutter.embedding.android.FlutterFragmentActivity`).

## 2. Run
```bash
# emulator talks to a local API on the host at 10.0.2.2
flutter run --dart-define=API_BASE=http://10.0.2.2:3000/api/v1
```
Release: `flutter build appbundle --release --dart-define=API_BASE=https://YOUR-API/api/v1` (and `build apk`). Create the signing key and `key.properties` per the Flutter Android deployment guide; hand the key and passwords to the client by a secure channel.

## 3. Tests
`flutter test` runs `test/util_test.dart` (money parsing, dash formatting, Monday weeks). All statistics are computed on the server, not here.

## Structure
- `lib/core/api.dart` Dio client, secure token storage, refresh rotation. `session.dart` login/logout (SEC-10 wipe). `drafts.dart` offline drafts + sync queue (OF-01..02). `util.dart` formatting, Loader (loading/empty/error + retry).
- `lib/screens/` one file per screen group; `plan.dart` is the Plan Trade page.

## Not done / needs the client
- Stage 1 (clickable mockups, client approval) is a design step, not code.
- App icon, splash, Play Store listing, privacy policy text.

## 4. Build with GitHub Actions
Workflow: `.github/workflows/android.yml`. It creates and patches the `android/` project itself (`tools/ci_android_setup.py`), so you do not need Flutter installed locally.

1. Push this folder as the root of a GitHub repository (branch `main`).
2. **Variable** (Settings > Secrets and variables > Actions > Variables): `API_BASE` = `https://YOUR-API/api/v1`.
3. **Signing** (needed for Google Play). Create the key once, on your computer, and keep a backup of it and its passwords:
   ```bash
   keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
   base64 -w0 upload-keystore.jks    # macOS: base64 -i upload-keystore.jks
   ```
   Add these **Secrets**: `ANDROID_KEYSTORE_BASE64` (the base64 text), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` (`upload`), `ANDROID_KEY_PASSWORD`.
   Never commit the `.jks` or `key.properties` (both are git-ignored). Without the secrets the workflow still builds, but signs with the debug key.
4. Push to `main`, push a tag such as `v1.0.0`, or run it manually (Actions > Android build > Run workflow). Download the APK and AAB from the run's **Artifacts**.
5. After the first green run, download the `android-project` artifact, commit it as `android/`, and the workflow will stop regenerating it. Do this before release so the Android setup is frozen.

The build number is the workflow run number. Raise `version:` in `pubspec.yaml` for each Play release.
