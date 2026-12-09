# VoxelCraft 3D — Ready-to-Build Android APK Project

Is ZIP me aapka poora **VoxelCraft 3D** game (`app/src/main/assets/index.html`), fullscreen landscape WebGL Android wrapper (`MainActivity.java`), app icons, aur automatic cloud APK builder (`.github/workflows/build-apk.yml`) shamil hai.

## Option 1: Bina PC ke Phone se APK Banao (GitHub Actions — Free, ~2 min)
1. GitHub par ek naya repository banao (e.g. `voxelcraft-3d`).
2. Is ZIP ko extract karke saari files repository me upload kar do.
3. Repository ke **Actions** tab me jao → **Build VoxelCraft 3D APK** → **Run workflow**.
4. ~2 minute baad **Artifacts** section me **VoxelCraft3D-APK** (`app-debug.apk`) download karke apne Android phone me install kar lo!

## Option 2: PC par Android Studio se APK Banao
1. Is folder ko **Android Studio** me open karo.
2. Menu se **Build → Build Bundle(s) / APK(s) → Build APK(s)** click karo.
3. APK file `app/build/outputs/apk/debug/app-debug.apk` par ready mil jayegi.
