- **45 Modular Tweaks:**
  - **15 High-Power Gaming Tweaks:** CPU performance governor & ceiling lock, GPU peak devfreq & thermal power-level tuning, touch sampling & zero-slop boost, SurfaceFlinger zero-queue sync, Skia Vulkan HWUI renderer, EGL/HW3D hardware pipeline, thermal hint relax, 512 KB storage read-ahead, low-swappiness VM tuning, standby/freezer unthrottling, low-ping TCP & Wi-Fi lock, 16 KB AAudio low-latency DSP, profiler/SQLite log reduction, `schedutil` 250 us + top-app schedtune boost, and foreground game LMK protection.
  - **12 UI Tweaks:** 0.25x window/transition/animator scales, SurfaceFlinger hardware blur, GPU hardware overlays, 1.08x wide color vibrance, high-velocity smooth fling, clean dirty-region/overdraw, 0.75x precision edge gestures, 2048/4096 HWUI font atlas cache, 220 ms tap delay, and HWUI force dark.
  - **8 System Tweaks:** ART speed-profile/OTA dexopt, async storage `FSTRIM`, telemetry/check-in disable, Wi-Fi/BLE scan optimization, TCP BBR/Westwood congestion control, Adaptive Battery/Doze control, RNG entropy threshold, and quiet kernel `printk`.
  - - **6 Lag Fighter (`Lag Fixed`) Tweaks + Instant Action:** Zero-stutter frame pacing, deep RAM & cache purge, 60% anti-drop CPU min-freq floor, SurfaceFlinger & Audio `-10` nice priority boost, 4 MB socket jitter shield, shader cache hitch fix, plus one-tap **Run Lag Fix Now** and 4 Quick Profiles (`Gaming Mode`, `Balanced Daily`, `Battery Saver`, `Reset Stock`).
  - **4 Extra Pro Tweaks:** 8-thread JIT/dex2oat turbo, fast-charge kernel node unlock, Codec2/Stagefright media boost, and QTI precision aim input resampler.
- **Force Peak Refresh Rate:** Detects supported display Hz (`dumpsys display`) and locks `peak_refresh_rate`, `min_refresh_rate`, and `user_refresh_rate`, with a toggle to disable SurfaceFlinger content detection.
- **Per-Game Thermal Manager:** Background foreground-app watcher (`thermal_daemon.sh`) with per-package modes (`Cool`, `Balanced`, `Performance`, `Extreme`) and an adjustable `40°C – 48°C` safety cutoff.
- ** Supports **English, Indonesian, Spanish, Portuguese, Russian, Arabic (RTL), and Simplified Chinese**. Works natively in KernelSU / MMRL / KSUWebUIStandalone and via the Magisk **Action** button (`127.0.0.1` token-authenticated local bridge).
- **Clean Uninstall:** Stops background daemons and restores stock animation scales, refresh rate, and thermal settings on removal.
## Downloads & Installation

- `CHEDPS_TWEAKS_v0.2.0_KernelSU.zip` — For **KernelSU** & **APatch**
1. Flash the ZIP for your root manager and reboot.
2. Open the WebUI from KernelSU/APatch/MMRL or tap **Action** in Magisk.
## Official Links
- **Telegram:** https://t.me/chedps1
- **YouTube:** https://youtube.com/@chedps
- **TikTok:** https://tiktok.com/@chedps
- **GitHub:** https://github.com/huskaa7
