# Tuhin Talk — update hosting

Personal family chat + voice/video call app (sideloaded APK, not Play Store).

Auto-update: app checks `tuhin-talk/version.json` on launch. If `versionCode`
is higher than installed, it shows an update dialog, downloads
`tuhin-talk/Tuhin-Talk.apk.b64` (base64 of the signed APK), decodes it
in-app and opens the Android installer.

## Publish a new release (Muse)
1. Bump versionCode/versionName in AndroidManifest.xml + APP_VERSION_* in app/index.html
2. Build: `bash android/build-apk.sh` (same keystore)
3. `base64 -w 76 Tuhin-Talk.apk > tuhin-talk/Tuhin-Talk.apk.b64`
4. Update tuhin-talk/version.json (versionCode, versionName, changelog)
5. Push both files to this repo main branch (GitHub connector push_files)
