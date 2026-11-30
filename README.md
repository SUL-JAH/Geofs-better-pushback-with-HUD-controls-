<img width="2360" height="1375" alt="image" src="https://github.com/user-attachments/assets/5c338da6-5bc5-4f95-bee6-f35036053161" />
# Geofs-better-pushback-with-HUD-controls-
this updates the old pushback feature which used to add a new page, and this opens a minimal HUD on the left top corner of the display, with slider controls for speed and yaw. Note: this is still developing
# GeoFS Better Pushback (With Floating HUD Controls)

An upgraded version of the GeoFS Pushback userscript that replaces the external popup window with a **translucent floating HUD** directly on the main GeoFS flight screen, paired with **improved turning physics** and **iPad/mobile touch support**.

---

## What's New
* **In-Game Floating HUD:** No more separate browser tabs or popup windows—toggle the pushback control panel right over your aircraft.
* **Improved Turning Physics:** Smooth aircraft heading rotation (`htr` + `setAngularVelocity`) synchronized with the 3D pushback tug.
* **Realistic Speed Control:** Fine-tuned speed slider up to ~7.8 knots (`±4 m/s`) with a one-tap **Stop / Reset** button.
* **Clean Disconnect:** Properly unlocks nose-wheel steering and restores full engine/wheel physics when disabling pushback.
* **Mobile & iPad Friendly:** Designed to work seamlessly in Safari on iPadOS as well as desktop browsers.

---

## Installation

### Option 1: Desktop (Chrome / Edge / Firefox via Tampermonkey)
1. Install the **Tampermonkey** extension for your browser.
2. Open [`pushback-update.js`](https://githubusercontent.com).
3. Copy the code, create a new script in Tampermonkey, paste it in, and save (`Ctrl + S`).
4. Load [GeoFS](https://geo-fs.com) and click **PUSHBACK** next to **AUTOPILOT**.

### Option 2: iPad / iPhone (Safari via Userscripts)
1. Install the free **Userscripts** app from the App Store and enable it in **Settings → Safari → Extensions**.
2. Open the raw file: [`pushback-update.js`](https://githubusercontent.com).
3. Tap **Share → Save to Files** and save it as `pushback-update.js` inside your **Userscripts** folder.
4. Open [GeoFS](https://geo-fs.com) in Safari, refresh the page, and tap **PUSHBACK**.

---

## How to Use
1. Spawn in a supported airliner on the ground with engines at idle (`rollingSpeed < 0.5`).
2. Tap **PUSHBACK** in the top bar (next to **AUTOPILOT**) to open the floating HUD.
3. Tap **Enable Pushback** to attach the tug.
4. Use the **Speed** slider to push back or pull forward, and the **Turn (Yaw)** slider to steer.
5. When finished, tap **Stop / Reset**, then tap **Disable Pushback** before spooling up engines for taxi/takeoff.

---

## Credits
* **Original Pushback Script & 3D Models:** Nicola Zurzolo (`TotallyRealElonMusk/GeoFS-Pushback`)
* **Floating HUD, Turning Physics & Mobile Fixes:** Sulayman Jahangir
