# Panduan Operasional: Proses Upload & Validasi SD Card

Panduan ini wajib diikuti untuk menjaga integritas data dan mencegah bentrokan urutan data pada sistem.

## 1. Persiapan Sistem
* **Akses Browser:** Buka `localhost:8080`.
* **Persiapan Fisik:** Siapkan USB Hub dan kertas catatan untuk mapping posisi slot.

## 2. Prosedur Input & Mapping
Untuk menghindari tampilan dashboard yang acak akibat kecepatan deteksi slot yang berbeda-beda:
1. **Colok Satu Per Satu:** Masukkan SD Card ke slot USB Hub secara bertahap (tunggu satu terdeteksi, baru colok berikutnya).
2. **Mapping Manual:** Catat posisi fisik slot (misal: Slot A, B, C) dan sesuaikan dengan ID yang muncul di dashboard agar tidak tertukar saat mencabut.
3. **Labeling:** Disarankan memberi label nomor pada setiap slot USB Hub fisik.
4. **Pantau Status:** Pastikan *state* berjalan normal: `Reading` → `Queue` → `Uploading` → `Safe to Remove`.

## 3. Penanganan Error & Integritas Data
Jika muncul indikator **Error**, jangan langsung dicabut:
* **Analisis Penyebab:** Cek apakah kartu corrupt atau struktur folder tidak valid (misal: ada folder `.android_secure` atau `LOST.DIR` akibat dicolok ke smartphone).
* **Validasi Mandiri:** Cek SD Card di laptop lain untuk memastikan isinya masih valid.
* **Dokumentasi:** Screenshot pesan error dan foto struktur folder yang bermasalah, lalu laporkan ke grup koordinasi.

## 4. Troubleshooting Sistem (Stuck / Speed 0 Mb/s)
Jika proses upload berhenti:
1. Buka tab **Actions** di dashboard web, klik **Restart Daemon**.
2. Cek menu **Logs** untuk melihat aktivitas sistem.
3. Jika via web tidak merespons, jalankan perintah manual di terminal:
   ```bash
   systemctl restart bq-daemon
   ```

## 5. Pasca-Upload & Quality Control (QC)
1. **Verifikasi Akhir:** Pastikan status sudah berwarna **Hijau** atau bertuliskan `Safe to Remove`.
2. **Cek Tab Errors:** Buka menu Errors untuk memastikan tidak ada log kegagalan yang tertinggal meskipun status sudah hijau.
3. **Quality Control (QC):** Lakukan pengecekan kualitas file hasil upload (visual, durasi, dan kelengkapan).
4. **Format:** SD Card **HANYA** diperbolehkan untuk diformat setelah dinyatakan **QC PASS**.

## 6. Penanganan Anomali
Setiap anomali atau kejanggalan sistem yang tidak tercantum dalam panduan ini wajib difoto/screenshot, dilaporkan ke grup koordinasi, dan diteruskan ke pihak Developer untuk investigasi lebih lanjut.