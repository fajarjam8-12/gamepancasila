# Petualangan Garuda Pancasila

Game edukasi Pancasila untuk siswa SD kelas 1–3 (web/PWA + aplikasi Android).

## Isi folder
- `www/` – aplikasi web (index.html, manifest, service worker, ikon)
- `assets/` – ikon sumber untuk pembuatan ikon Android
- `capacitor.config.json`, `package.json` – pembungkus Android (Capacitor)
- `.github/workflows/build-apk.yml` – membuat APK otomatis di GitHub

## Cara 1 – APK otomatis lewat GitHub (tanpa Android Studio)
1. Buat repository GitHub baru, unggah semua isi folder ini ke branch `main`.
2. Buka tab **Actions** → workflow **Build APK Android** (otomatis jalan, atau klik *Run workflow*).
3. Setelah hijau (± 5–8 menit), buka run tersebut → bagian **Artifacts** → unduh `Petualangan-Garuda-Pancasila-APK`.
4. Ekstrak zip, kirim `app-debug.apk` ke HP, buka, izinkan "pasang dari sumber tidak dikenal", lalu pasang.

## Cara 2 – Build sendiri (Node 22 + Java 21 + Android Studio)
```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android      # lalu Build > Build APK(s)
```
Setiap mengubah `www/`, jalankan `npx cap sync android` lagi.

## Cara 3 – Tanpa APK
Unggah `www/` ke GitHub Pages / Netlify, buka di Chrome Android → ⋮ → *Pasang aplikasi*.

## Merilis ke Google Play
APK debug hanya untuk uji coba. Untuk Play Store buat keystore, lalu build **AAB release** bertanda tangan (Android Studio: Build > Generate Signed Bundle).

## Catatan
- Progres disimpan di penyimpanan lokal perangkat; tidak perlu akun atau internet.
- Aplikasi tidak menyertakan rekaman atau lirik lagu Garuda Pancasila.
- Materi sejarah diringkas untuk tingkat SD; sebaiknya didampingi guru/orang tua.
