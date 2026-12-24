# Cemong TV dan Cemong ADB

Dua aplikasi Android gratis, tanpa iklan, tanpa akun, dan tanpa pelacak.

| Aplikasi | Untuk | Guna |
| --- | --- | --- |
| **Cemong TV** | Android TV dan Google TV, Android 8 ke atas | Beranda TV dengan widget yang bisa diganti dan digeser: jadwal salat dan suara adzan, cuaca dan gempa BMKG, sepak bola, kalender, catatan, hitung mundur, CCTV dari DVR di jaringan rumah, keadaan TV, ayat dan doa harian, serta deretan aplikasi |
| **Cemong ADB** | HP Android 8 ke atas | Bersihkan TV sekali tekan, remote, pasang dan matikan aplikasi TV, shell, kirim file, dan foto layar lewat Debugging USB |

## Memasang

1. Unduh `cemong-adb-….apk` di HP, lalu pasang.
2. Nyalakan **Debugging USB** di TV, lalu sambungkan Cemong ADB ke alamat IP TV.
3. Di tab **Aplikasi**, tekan **Pasang APK dari HP**, lalu pilih `cemong-tv-….apk`.

Sesudah itu keduanya memperbarui dirinya sendiri dari repo ini.

## Isi repo

- `versi.json` berisi nomor versi terbaru, nama berkasnya, dan sidik SHA-256-nya. Aplikasi membaca berkas ini.
- `*.apk` adalah aplikasinya. Semuanya ditandatangani dengan kunci yang sama, jadi Android menolak berkas yang sudah diubah orang lain.
- `LISENSI.md` berisi sumber data, huruf, ikon, dan foto yang dipakai.
