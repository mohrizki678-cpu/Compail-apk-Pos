# Panduan Build APK KasirPro lewat GitHub (Step by Step)

## A. Upload ke GitHub
1. Buka https://github.com dan login (atau daftar gratis).
2. Klik tombol **+** (kanan atas) > **New repository**.
3. Nama repo: `kasirpro-pos`. Pilih **Private** (disarankan, lihat catatan keamanan). Jangan centang README. Klik **Create repository**.
4. Ekstrak zip ini di HP/komputer. Di halaman repo klik **uploading an existing file**.
5. Seret **isi** folder hasil ekstrak (folder `app`, `backend`, `gradle`, `.github`, file `build.gradle.kts`, dll). Pastikan folder `.github` ikut terupload. Jika file tersembunyi tidak terlihat di HP, aktifkan "tampilkan file tersembunyi", atau pakai komputer.
6. Klik **Commit changes**.

## B. Jalankan build
1. Buka tab **Actions** di repo. Jika muncul tombol "I understand my workflows, enable them", klik.
2. Build jalan otomatis setelah upload. Atau klik workflow **Build APK** > **Run workflow**.
3. Tunggu 5-10 menit (build pertama paling lama). Centang hijau = sukses.

## C. Download APK
1. Klik run yang sukses.
2. Scroll ke bagian **Artifacts** paling bawah.
3. Klik **KasirPro-debug-apk** (zip). Ekstrak, di dalamnya ada `app-debug.apk`.
4. Kirim ke HP, buka, izinkan "Install dari sumber tidak dikenal", lalu install.

## D. (Opsional) APK Release bertanda tangan
Untuk Play Store atau APK yang lebih rapi:
1. Buat keystore di komputer:
   `keytool -genkeypair -v -keystore my-upload-key.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`
   (alias harus `upload`).
2. Ubah ke base64: Linux/Mac `base64 -w0 my-upload-key.jks`, Windows PowerShell `[Convert]::ToBase64String([IO.File]::ReadAllBytes("my-upload-key.jks"))`.
3. Di repo: **Settings > Secrets and variables > Actions > New repository secret**. Buat 3 secret:
   - `KEYSTORE_BASE64` = hasil base64
   - `STORE_PASSWORD` = password keystore
   - `KEY_PASSWORD` = password key
4. Jalankan ulang workflow. Akan muncul artifact **KasirPro-release-apk**.
5. SIMPAN file `.jks` dan password di tempat aman. Jika hilang, update aplikasi tidak bisa.

## E. Kalau build gagal
- Buka run yang merah > klik step yang merah > baca error terakhir, lalu kirim ke saya.
- Pastikan folder `.github/workflows/build-apk.yml` benar-benar ada di repo.

## Catatan keamanan
- `app/google-services.json` berisi Firebase API key. Itu normal untuk aplikasi Android, tapi sebaiknya repo **Private** dan batasi key di Google Cloud Console (Credentials > API restrictions > batasi ke package `com.kasirpro.pos`).
- Jangan commit `.env`, keystore, atau password.
- Folder `.aistudio` dan `public/assets/aistudio` hanya sisa dari AI Studio, tidak dipakai build. Boleh dihapus untuk memperkecil repo.
