# Kitchen Hub — Galaxy Tab A11+

Custom always-on kitchen dashboard built with **React + Vite + Tailwind + Capacitor** using the **D2 (Left Pillar)** layout, **Day Light (Slate Blue)** + **Evening Dark (Sky Blue)** themes, and an in-app **Gemini Voice & Action Assistant**.

Runs **100% on the tablet** with no PC server required once built as an APK.

---

## Features
- **Left Pillar Hero:** Live clock, date, **Open-Meteo** weather + hourly strip (no API key needed), and stacked kitchen timers with Web Audio API chime alerts.
- **2×2 Control Grid:**
  - **Calendar:** Syncs any private `.ics` feed (Google Calendar, iCloud, Outlook) **plus** manual reminders added by asking Gemini.
  - **Whiffee Smart Litter Box (`HYGXTH002`):** Connects via **Tuya Cloud OpenAPI** (native Web Crypto HMAC-SHA256) to monitor status, bin %, visits, and trigger a clean cycle.
  - **LG webOS (`UN6950ZUA`):** Local SSAP WebSocket control (volume, app launch, power off).
  - **Sony Bravia 4K VH2:** Local JSON-RPC IP control (`X-Auth-PSK`) for power, volume, and app launch.
- **Smart Plugs & Lights Dock:** Ready for future Tuya or Shelly local HTTP plugs/lights (configurable in Settings).
- **Photo Frame Screensaver:** Crossfading gallery after idle timeout with floating clock, weather, next event, and litter box bin pill. Tap anywhere to wake.
- **Ask Gemini (In-App Function Calling):** Tap the sparkle button to speak or type commands like:
  - *"Set a 12 minute rice timer"*
  - *"Add grocery pickup reminder at 4 PM"*
  - *"Turn on the Sony TV"* / *"Open YouTube on LG"*
  - *"Turn off the coffee maker"*
  - *"Clean the litter box"*

---

## 1. Local Browser Preview
From `d:\Documents\antigrav\kitchen-hub`:
```powershell
npm.cmd install
npm.cmd run dev
```
Open `http://localhost:5173` (or `http://<your-pc-ip>:5173` from your Galaxy Tab A11+ on the same Wi-Fi).

> Weather and Gemini work directly in the browser. Local TV controls (`Sony Bravia`, `LG webOS`) and `Tuya` work best inside the Capacitor APK because Android native HTTP bypasses browser CORS restrictions.

---

## 2. Build & Sideload APK for Galaxy Tab A11+
Requires **Android Studio** installed on your PC:
```powershell
npm.cmd run build
npx.cmd cap add android
npx.cmd cap sync android
npx.cmd cap open android
```
In Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**, then copy and install `app-debug.apk` on your Galaxy Tab A11+.

### Tablet Setup Checklist
1. **Battery Protection:** Settings → Battery → Battery Protection → **Maximum (80%)**.
2. **Stay Awake:** Developer Options → **Stay awake while charging** (or install **Fully Kiosk Browser** if you want front-camera motion wake).
3. **Static IPs:** Set DHCP reservations on your router for the **LG webOS** and **Sony Bravia** TVs so their IP addresses never change.

---

## 3. Device Setup Notes
- **Sony Bravia 4K VH2:** Settings → Network & Internet → Home Network → **IP Control** → Authentication: **Normal and Pre-Shared Key**, enter a PSK (e.g. `kitchen123`), and turn on **Remote Start**.
- **LG webOS (`UN6950ZUA`):** Enable **Mobile TV On / Turn On via Wi-Fi**. On the first command, accept the *"Allow on TV?"* prompt; the client key saves automatically in Settings.
- **Whiffee Litter Box (`HYGXTH002`):** Create a free project on the **Tuya IoT Platform**, link your Tuya app account via QR code, and paste your `Access ID`, `Access Secret`, `Device ID`, and `Region` into Settings.
- **Gemini Assistant:** Paste a key from **Google AI Studio** into Settings → **Gemini Assistant**.

---

## 4. Publishing In-App Updates via GitHub Releases
1. Bump `versionCode` and `versionName` in `android/app/build.gradle` (e.g. `versionCode 2`, `versionName "1.1"`).
2. Rebuild the web bundle, sync, and compile the APK:
   ```powershell
   npm.cmd run build
   npx.cmd cap sync android
   cd android
   .\gradlew.bat assembleDebug
   ```
3. On GitHub, create a **New Release** tagged `v1.1` and attach `android/app/build/outputs/apk/debug/app-debug.apk`.
4. On your **Galaxy Tab A11+**, open **Settings → App Updates**, enter `yourname/kitchen-hub`, tap **Check for Update**, then **Download & Install**.
