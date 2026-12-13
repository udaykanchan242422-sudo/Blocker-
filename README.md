# FocusGuard — Kotlin Android Screen Time, App/Website & Shorts/Reels Blocker

**FocusGuard** ek complete Kotlin Android app hai jo:
1. **Daily Mobile Screen Time Track** karta hai (`UsageStatsManager`).
2. **Phone Auto-Lock** karta hai jab daily usage limit khatam ho jati hai (`AccessibilityService` / `DevicePolicyManager`).
3. **Apps & Software Block** karta hai (direct block ya per-app daily minute limit ke saath).
4. **Websites Block** karta hai (Chrome, Brave, Edge, Firefox, Samsung Internet ke URL bar detect karke).
5. **YouTube Shorts & Instagram/Facebook Reels Block** karta hai automatically.

---

## GitHub par APK kaise banaye (Bina Android Studio ke bhi!)

Is project me `.github/workflows/android-build.yml` pehle se ready hai.

1. GitHub par ek **New Repository** banayein (jaise `FocusGuard`).
2. Is ZIP ko unzip karein aur saari files apni GitHub repository me upload/push karein:
   ```bash
   git init
   git add .
   git commit -m "Initial FocusGuard Kotlin app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/FocusGuard.git
   git push -u origin main
   ```
3. Push hote hi GitHub repo ke **Actions** tab me jayein.
4. **Build Android APK** workflow automatically run hoga (2–3 minute lagenge).
5. Build green hone ke baad niche **Artifacts** section me **`FocusGuard-Debug-APK`** download karein, unzip karein, aur `app-debug.apk` apne Android phone me install karein.

---

## Phone me Install karne ke baad Setup

App open karke **Required Permissions** card se ye 4 permissions ON karein:
1. **Usage Access** — Screen time aur app usage track karne ke liye.
2. **Accessibility Blocker** — Apps, websites, YouTube Shorts, aur Instagram/Facebook Reels block karne ke liye.
3. **Display Over Apps** — Block screen show karne ke liye.
4. **Device Admin (Optional/Recommended)** — Daily limit khatam hone par phone lock karne ke liye.

## Common App Package Names (Testing ke liye)
- Instagram: `com.instagram.android`
- YouTube: `com.google.android.youtube`
- Facebook: `com.facebook.katana`
- Snapchat: `com.snapchat.android`
- X (Twitter): `com.twitter.android`
