# GameBooster Syahrul 🎮

Aplikasi Android untuk membersihkan aplikasi latar dari RAM sebelum main game,
lalu membuka game pilihanmu. Dibuat untuk HP seperti Infinix Note 40.

## Cara pakai
1. Buka GameBooster, pilih game dari daftar.
2. Tekan BOOST & MAIN — aplikasi latar dibersihkan, game langsung terbuka.
3. Opsional: aktifkan Mode Jangan Ganggu supaya notifikasi tidak muncul saat main.

## Batasan jujur Android
Android tanpa root TIDAK mengizinkan aplikasi apa pun memaksa berhenti
(force-stop) aplikasi lain. Yang dilakukan aplikasi ini adalah
killBackgroundProcesses: proses latar aplikasi non-sistem dibersihkan dari RAM.
Aplikasi sistem, keyboard, dan game yang dipilih tidak disentuh.
Sebagian aplikasi (WhatsApp, dll) bisa hidup lagi sendiri karena notifikasi —
itu perilaku Android dan tidak bisa dicegah tanpa root/Shizuku.
Untuk hasil maksimal: tutup manual aplikasi berat, aktifkan Jangan Ganggu,
dan matikan sinkronisasi otomatis saat main.

## Cara build jadi APK (gratis, tanpa PC kuat)
Cara termudah — GitHub Actions:
1. Buat repo baru di github.com, upload semua isi folder ini.
2. Buka tab Actions, jalankan workflow "Build APK".
3. Download artifact "gamebooster-apk", install app-debug.apk di HP.
   (Izinkan "install dari sumber tidak dikenal" saat diminta.)

Cara lain: buka folder ini di Android Studio, lalu Run / Build APK.

## Mode Shizuku (force-stop beneran) — v2
1. Install aplikasi Shizuku dari Play Store.
2. Aktifkan Shizuku lewat Wireless Debugging (Android 11+, tanpa PC):
   ikuti panduan di dalam aplikasi Shizuku. Perlu diulang tiap HP restart.
3. Di GameBooster tekan "Hubungkan Shizuku", izinkan di dialog Shizuku.
4. BOOST & MAIN sekarang mem-force-stop semua aplikasi non-sistem lain
   (kecuali WhatsApp & Telegram yang masuk daftar aman) sebelum game dibuka.
   Aplikasi yang di-force-stop tidak menerima notifikasi sampai dibuka lagi;
   datanya tidak hilang. Tanpa Shizuku, aplikasi tetap jalan mode biasa
   (bersihkan RAM saja).

## Resolution Changer (butuh Shizuku)
Tombol "Atur Resolusi Layar": preset untuk layar 1080x2436 (Infinix Note 40)
dengan rasio tetap — 80% (864x1949), 67% (720x1624, rekomendasi game berat),
50% (540x1218, paling ringan tapi agak buram), plus reset ke bawaan.
Menurunkan resolusi meringankan GPU sehingga game lebih lancar, dengan
tukaran gambar lebih buram. Density ikut disesuaikan supaya ukuran ikon/teks
tetap wajar. Kalau tampilan jadi aneh, pilih reset; restart HP juga
mengembalikan resolusi bawaan.

## Preset otomatis
Tombol "Preset otomatis resolusi saat BOOST" (bawaan AKTIF): sekali tekan
BOOST & MAIN, aplikasi lain di-force-stop, resolusi turun ke 720x1624, lalu
game dibuka. Saat kamu kembali membuka GameBooster setelah main, resolusi
otomatis dikembalikan ke normal. Bisa dimatikan dari tombol yang sama.

## Info RAM/suhu + Daftar Aman
Layar utama menampilkan RAM bebas/total dan perkiraan suhu HP (kalau sensor
terbaca). Tombol "Atur Daftar Aman" untuk memilih sendiri aplikasi yang
tidak boleh di-force-stop (bawaan: WhatsApp & Telegram); pilihan tersimpan.

## v6 (1.1) — auto-reconnect + urutan boost
- Shizuku tersambung otomatis saat aplikasi dibuka kalau izinnya sudah
  pernah diberikan, tidak perlu tekan tombol Hubungkan lagi.
- Kalau proses GameBooster mati saat main, resolusi tetap dikembalikan
  normal begitu aplikasi dibuka lagi dan Shizuku tersambung.
- Urutan BOOST sekarang: force-stop -> resolusi turun -> game dibuka,
  supaya game langsung mulai di resolusi ringan.
- Ikon aplikasi petir kuning di latar gelap.
