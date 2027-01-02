# Decision Brief — `kirim_cepat_delivery_events`

## 1. Rekomendasi
Rekomendasi ditujukan kepada team Business Development yang menentukan kurir-kurir apa yang bekerjasama dengan perusahaan Kirim Cepat. Tindakan berupa Evaluasi kerjasama dengan Antar Jaya dalam rangka menstandarisasi performance seluruh mitra kuris Kirim Cepat 
- Owner : Manager Business Develoopment
- Support : Manager Department Operations


## 2. Temuan Utama
- Menurut Hasil Analisa, ditemukan penurunan performa 'ontime' Antar Jaya di Surabaya pada periode 20 Juli 2026 s/d 30 Agustus 2026.
- Standar perminggu untuk seluruh Kurir per Kota, rata2 percentage ontime di atas 70%. Sedangkan Kurir Antar Jaya di Surabaya pada periode 20 Juli 2026 s/d 30 Agustus 2026 memiliki rata2 ontime dibawah 60%

## 3. Target Metric & Cost of Error
- Target min gap yang masih bisa di tolerir antara kurir Antar Jaya dan Kurir lainnya adalah 10 menit. Namun hasil analisa menunjukan Gapnya sekitar 27 s/d 30 menit. 
- Jika tidak dilakukan evaluasi. Bisa berakibat pada penurunan tingkat kepercayaan customer yang tidak sengaja menggunakan layanan Antar Jaya, kedepan bisa berakibat pada penurunan tingkat kepuasan mitra dan customer pada platform Kirim Cepat.
- Jika dilakukan evaluasi tapi langkahnya kurang tepat, maka akan mempersempit opsi customer, biasa evaluasi juga meningkat namun tidak diiringin dengan peningkatan kepuasan customer secara keseluruhan.

## 4. Definisi Kunci

**On-time**
`ontime = 1` jika `actual_time <= promised_time`; selain itu dianggap belum terbukti on-time.

**Missing scan**
Order tanpa `actual_time` tidak dihitung ontime maupun delayed. Order tersebut masuk flag status proses `in_transit`, sampai ada `actual_time` yang tercatat.

**Grouping mingguan**
Analisis weekly menggunakan grouping berdasarkan `promised_time` per week (bukan `actual_time`), supaya setiap order dianalisis sesuai minggu janji pengirimannya.

**Flagging (2 lapis)**
- Flag 1 (ketepatan waktu): `ontime` / `delayed`
- Flag 2 (status proses): `delivered` / `in_transit`

## 5. Asumsi yang Digunakan

- `order_id` perlu dibuktikan unik dulu lewat query. Kalau grain data mentah ternyata per item, perlu diubah ke 1 row per order sebelum analisis lanjut.
- Analisis ini belum mempertimbangkan human error atau niat jahat (salah input kota, manipulasi `promised_time`/`actual_time`). Kalau ditemukan saat validasi, akan ditindaklanjuti terpisah.
- Semua skenario kesimpulan menyesatkan diterima sebagai risiko yang mungkin, dan baru terbukti valid atau tidak setelah data dicek.
- Data ini mengasumsikan kalau semua data yang actual_timenya kosong berarti in_transit. Kedepan perlu dibuktikan apakah betul masih dalam perjalanan atau ada hal lain misalkan pengiriman gagal, terkirim namun belum tercatat dan sebagainya.
