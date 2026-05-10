# YTPRO – Smart TV Edition

WebView app converted from phone → Android TV with full D-pad / remote-control support.

---

## What changed from the phone version

| Feature | Phone APK | TV version |
|---|---|---|
| Target URL | `youtube.com` | `youtube.com/tv` (TV-native 10-foot UI) |
| User-Agent | Mobile Chrome | Smart TV / Tizen |
| TV Launcher | ✗ | ✓ (`LEANBACK_LAUNCHER`) |
| TV banner | ✗ | ✓ `res/drawable/tv_banner.xml` |
| `uses-feature leanback` | ✗ | ✓ required |
| `touchscreen required` | true (default) | false |
| D-pad / remote keys | not forwarded | forwarded to WebView |
| Media keys | not forwarded | forwarded to WebView |
| Full-screen video | basic | `onShowCustomView` |
| Keep screen on | ✗ | ✓ |
| Zoom controls | enabled | disabled (no touch on TV) |
| PiP | ✓ | ✓ (Home button) |
| Background audio | ForegroundService | ForegroundService |

---

## How to build

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer  
- Android SDK 34 installed  
- JDK 11+

### Steps

1. **Open the project**  
   `File → Open` → select this folder.

2. **Add a real TV banner** (required for TV launcher)  
   Replace `res/drawable/tv_banner.xml` with a **PNG image** at  
   `res/drawable/tv_banner.png` — size **320 × 180 px**, no alpha channel.  
   Quick generation with ImageMagick:  
   ```bash
   convert -size 320x180 gradient:"#cc0000-#880000" \
     -gravity Center -fill white -font Arial-Bold -pointsize 28 \
     -annotate 0 "YouTube PRO" app/src/main/res/drawable/tv_banner.png
   ```

3. **Add launcher icons** to the mipmap folders (use Android Studio's  
   Image Asset tool, or copy your existing icons).

4. **Build APK**  
   ```bash
   ./gradlew assembleDebug
   # Output: app/build/outputs/apk/debug/app-debug.apk
   ```

5. **Install on TV**  
   ```bash
   adb connect <TV_IP>:5555
   adb install app/build/outputs/apk/debug/app-debug.apk
   ```
   Enable ADB on your TV: Settings → Device Preferences → About → Build (click 7×) → Developer options → USB debugging ON.

---

## Sideloading without a computer

Upload the APK to Google Drive / Dropbox, then install via  
**Downloader** (Fire TV) or **AppInstaller** (other Android TVs).

---

## TV remote key mapping

| Remote button | Action |
|---|---|
| D-pad ↑↓←→ | Navigate YouTube TV UI |
| OK / Select | Click focused item |
| Back | Browser back / exit |
| Play/Pause | Toggle playback |
| ⏩ / ⏪ | Fast-forward / Rewind |
| Home | Enter PiP mode |
