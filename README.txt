TV CLOCK - ANDROID TV APK PROJECT

UPLOAD (GitHub repo root, flat, no folders):
  AndroidManifest.xml, MainActivity.java, TV_Clock.html, app-build.gradle,
  banner.xml, icon.xml, build.gradle, settings.gradle, gradle.properties

WORKFLOW FILE (one-time):
  build.yml must live at .github/workflows/build.yml
  - Upload build.yml, delete the old .github/workflows/build.yml,
    then open the uploaded build.yml, tap pencil, rename it to
    .github/workflows/build.yml, commit.

BUILD:
  Actions tab > Build APK > open run > Artifacts > TVClock-apk
  Extract the zip to get app-debug.apk, install on the TV.

SCREENSAVER:
  TV Settings > Device Preferences > Screen saver > choose TV Clock.
  To force 2 minutes (from a computer):
    adb connect TV_IP
    adb shell settings put system screen_off_timeout 120000
    adb shell settings put secure screensaver_components 'com.tvclock/com.tvclock.MainActivity$ClockDream'

REMOTE KEYS (in the app): OK 12/24h | Up dim | Down seconds | Left fullscreen | Right corner clock
