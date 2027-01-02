# Kirim Cepat — Evaluasi Ketepatan Waktu Pengiriman

Analisis performa ontime delivery seluruh mitra kurir Kirim Cepat. Ontime rate kota Surabaya turun ke kisaran 57–60% pada periode 20 Juli–30 Agustus 2026 (dibanding baseline kota lain yang tetap di atas 70%), dan penurunan ini terkonsentrasi pada kurir Antar Jaya — dikonfirmasi lewat Welch's t-test: rata-rata Antar Jaya telat 10,5 menit dari jadwal, vs kurir lain rata-rata lebih cepat 19 menit, selisih ~29,5 menit dan signifikan (p < 0,001). Hasil analisis digunakan untuk merekomendasikan evaluasi kerjasama ke tim Business Development.

## Isi repo
- `decision_brief.md`: rekomendasi bisnis, temuan utama, definisi kunci (ontime, missing scan, grouping mingguan), dan asumsi yang dipakai selama analisis.
- `notebooks/kirim_cepat_eda.ipynb`: notebook data cleaning dan EDA — cek grain/duplikasi `order_id`, konversi tipe data timestamp, serta perhitungan metrik ontime per kurir, kota, dan minggu. Uji menggunakan Welch's t-test.

## Cara menjalankan
1. Buka notebook di Colab (badge "Open In Colab" ada di cell pertama notebook — sudah terkonfirmasi sinkron dengan versi di Colab).
2. Upload `kirim_cepat_delivery_events.csv` ke `/content/`.
3. Runtime > Restart session and run all.

## Data
Data bersifat sintetis/simulasi, dibuat untuk keperluan studi kasus Kirim Cepat sesuai brief (format meniru export sistem order management, periode 1 Juni–30 Agustus 2026, 13 minggu), bukan data pelanggan asli. File data tetap tidak disertakan di repo ini; folder `data/` dikecualikan lewat `.gitignore`.

## Penggunaan AI
- Gemini digunakan untuk menantang asumsi awal sebelum difinalkan ke `decision_brief.md`.

