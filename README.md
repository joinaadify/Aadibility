# Aadibility (Android)

Full-screen budget app: no title bar, status bar or navigation bar. The header sits
behind the notch with a 7 px top gap.

Inside the app: fingerprint/face unlock (Android system prompt), PIN lock, localStorage,
IndexedDB and SQLite (sql.js). Everything works offline. Backups save to the Downloads folder.

Requires Android 10 or newer.

## Get the signed APK (no Android Studio needed)
1. Create a new **private** GitHub repository and upload everything in this folder.
2. Open the **Actions** tab -> **Build signed APK** -> **Run workflow**.
3. When it finishes, download **Aadibility-apk** from the run page. It contains `Aadibility.apk`.

## Or with Android Studio
Open this folder, then Build -> Build Bundle(s) / APK(s) -> Build APK(s).
The release APK is signed automatically with `app/aadibility.jks`.

## Signing key
`app/aadibility.jks` and `app/keystore.properties` sign every build, so new versions install
over old ones. Keep the repository private and keep a copy of these two files. If you lose
them, you must uninstall the app before installing a build signed with a different key
(export a backup first).

## Changing the app
Edit `app/src/main/assets/www/index.html`, then build again.
