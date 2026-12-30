# Desi Brain Box

A 100% offline 5-in-1 Indian HTML5 puzzle arcade (**1,500 procedural levels**) wrapped with **Capacitor** for Android WebView.

## Included Games (300 Levels Each)
1. **Desi Jugaad: Pipe & Bijli** — Dual water & electricity flow puzzle with crossover bridges and short-circuit sparks
2. **Shadow Lock** — Real-time lantern silhouette matching puzzle
3. **Indian Chowk: Traffic Jam** — 6×6 sliding bazaar traffic puzzle with double-tap horn Sitting Cows
4. **Akshar Chakravyuh** — Concentric rotating Hindi/Hinglish word-lock puzzle
5. **Kabaad Se Jugaad** — Mechanical workshop pegboard with gears, pulleys/belts, and horseshoe magnets

## Android Build (GitHub Actions)
Every push to `main` (or manual run via **Actions → Build Android APK → Run workflow**) builds `DesiBrainBox.apk`:
- Portrait orientation locked
- Hardware acceleration enabled
- Zero internet permissions required (100% offline)
- Automatically uploaded as an Actions artifact **and** published under **Releases**
