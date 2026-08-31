# 📺 Hardware & Android Kiosk Setup Guide

## 📱 Recommended Devices
* **Android Tablets:** 10.1" to 15.6" Android tablets (Android 7.0 and up). Samsung Galaxy Tab A series, Lenovo Tab series, or dedicated commercial touch screens.
* **Smart TVs / Touch Monitors:** Any wall-mounted Android TV or display with landscape 16:9 resolution (1080p Full HD or 720p).
* **Power Supply:** Permanent wall-recessed 5V/2A or 9V USB-C power supply.

---

## 🏆 Recommended App: Fully Kiosk Browser
We officially recommend **[Fully Kiosk Browser & Launcher](https://www.fully-kiosk.com/)** for all permanent lobby installations.

### ⚙️ Step-by-Step Configuration:
1. **Web Browsing:**
   * **Start URL:** Set to your building's live URL (e.g. `https://<your-domain>/`).
   * **Enable WebGL:** `ON` (ensures GPU-accelerated 60fps transitions).
   * **Enable Hardware Acceleration:** `ON`.
   * **Clear Cache on Start:** `OFF` (preserves offline loading).
2. **Device Management:**
   * **Keep Screen On:** `ON` (while power connected).
   * **Run as Launcher (Kiosk Mode):** `ON` (prevents exiting to Android desktop).
   * **Auto-Start on Boot:** `ON` (recovers automatically after power outages).
3. **Audio Settings:**
   * **Autoplay Audio:** `Enabled` (allows background radio streaming without manual touch interaction).


## 🏆 Recommended Kiosk Applications for Android

### 🥇 1. [Webview Kiosk](https://webviewkiosk.nktnet.uk) (Top Recommended - 100% Free & Open Source)
* **Official Website:** [https://webviewkiosk.nktnet.uk](https://webviewkiosk.nktnet.uk)
* **GitHub Repository:** [nktnet1/webview-kiosk](https://github.com/nktnet1/webview-kiosk)
* **Google Play:** [Webview Kiosk on Play Store](https://play.google.com/store/apps/details?id=uk.nktnet.webviewkiosk)
* **Best For:** Older/legacy Android tablets, budget hardware, zero-cost 100% FOSS deployments.
* **Key Features:** Lock Task Mode (Screen Pinning), biometric/password settings protection, custom JS injection, regex URL filtering, zero ads/watermarks.

---

### 🥈 2. [Fully Kiosk Browser](https://www.fully-kiosk.com/) (Advanced Commercial Option)
We also recommend **[Fully Kiosk Browser & Launcher](https://www.fully-kiosk.com/)** for installations that require front-camera motion detection.