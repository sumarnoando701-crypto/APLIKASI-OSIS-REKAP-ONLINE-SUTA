PEMBUAT APK OSIS ABSENSI
========================
1. Edit capacitor.config.json: ganti server.url dengan alamat server rumah (disarankan https).
2. (Opsional) Ganti logo APK, lihat bagian "GANTI LOGO APK" di bawah.
3. Buat repo GitHub baru, unggah seluruh isi folder ini (branch main). Pastikan folder tersembunyi
   .github ikut terunggah.
4. Tab Actions > Build APK > Run workflow > tunggu centang hijau > unduh artifact
   "osis-absensi-apk" (isinya app-debug.apk).
5. Pasang APK di ponsel, buka, izinkan notifikasi.
Server (folder osis-absensi) tetap harus berjalan 24 jam di rumah.

NOTIFIKASI TETAP MASUK WALAU APLIKASI DITUTUP (OPSIONAL, FIREBASE)
==================================================================
Tanpa langkah ini, notifikasi APK hanya masuk saat aplikasi masih terbuka/berjalan di latar belakang.
1. Buka console.firebase.google.com > Add project (gratis).
2. Add app > Android, Package name: com.osis.absensi > unduh google-services.json,
   taruh di folder ini (sejajar dengan package.json), unggah ke GitHub, jalankan Build APK lagi.
3. Project settings > Service accounts > Generate new private key. Ganti namanya jadi
   firebase-key.json dan taruh di folder server: osis-absensi/data/firebase-key.json, lalu restart server.
   (Server menampilkan "Firebase (FCM) aktif" saat berhasil.)

GANTI LOGO APK
==============
Ikon di layar utama ponsel dan layar pembuka dibuat otomatis dari folder assets/:
  icon-only.png        1024x1024, ikon penuh (logo memenuhi kotak)
  icon-foreground.png  1024x1024, PNG transparan. Taruh logo di TENGAH dengan jarak tepi
                       sekitar 25 persen, supaya tidak terpotong bentuk bulat/kotak ponsel
  icon-background.png  1024x1024, warna/latar belakang ikon
  splash.png           2732x2732, layar pembuka (terang)
  splash-dark.png      2732x2732, layar pembuka (gelap)
Cukup timpa file-file itu dengan logo OSIS/sekolah (nama file harus sama), unggah ulang ke GitHub,
lalu jalankan Build APK lagi.
Catatan: logo di dalam aplikasi (header) diganti lewat menu Setelan di aplikasi, tidak perlu build ulang.

CETAK SURAT & UNDUH EXCEL DI APK (@capacitor/browser)
=====================================================
Di APK, tombol Cetak surat dan Unduh Excel memakai plugin @capacitor/browser (Custom Tab Android),
bukan window.open (yang menghasilkan halaman kosong). Plugin ini SUDAH ada di package.json paket ini
dan otomatis ikut terpasang saat Build APK di GitHub (npm install + cap sync). Bila Anda menambahkannya
sendiri ke proyek lain:
    npm install @capacitor/browser
    npx cap sync android
Di halaman surat, tekan "Cetak / Simpan PDF" lalu pilih "Simpan sebagai PDF" pada dialog cetak Android.
Bila tombol tidak merespons di Custom Tab, ketuk menu titik tiga > "Buka di Chrome".
