# Decision Brief — `kirim_cepat_delivery_events`

## 1. Pemahaman Data (Context)

- **Grain:** 1 baris = 1 `order_id` (unik per order), bukan per item atau per percobaan pengiriman.
- **`courier_partner`**: kurir pihak ketiga (Antar Jaya, Kilat Express, Mitra Kirim) yang menangani last-mile delivery.
- **`city`**: kota operasi, diinput manual oleh hub staff — rawan inconsistency.
- **`promised_time`**: estimasi waktu kirim yang dijanjikan ke customer saat checkout.
- **`actual_time`**: waktu customer scan barang diterima; kosong kalau belum ada scan.
- **`distance_km`**: jarak hub ke customer.
- **`package_type`**: kategori paket (Document, Small, Medium, Large).

## 2. Definisi Kunci

**On-time**
`ontime = 1` jika `actual_time <= promised_time`; selain itu dianggap belum terbukti on-time.

**Missing scan**
Order tanpa `actual_time` tidak dihitung ontime maupun delayed. Order tersebut masuk flag status proses `in_transit`, sampai ada `actual_time` yang tercatat.

**Grouping mingguan**
Analisis weekly menggunakan grouping berdasarkan `promised_time` per week (bukan `actual_time`), supaya setiap order dianalisis sesuai minggu janji pengirimannya.

**Flagging (2 lapis)**
- Flag 1 (ketepatan waktu): `ontime` / `delayed`
- Flag 2 (status proses): `delivered` / `in_transit`

## 3. Asumsi yang Digunakan

- `order_id` perlu dibuktikan unik dulu lewat query. Kalau grain data mentah ternyata per item, perlu diubah ke 1 row per order sebelum analisis lanjut.
- Analisis ini belum mempertimbangkan human error atau niat jahat (salah input kota, manipulasi `promised_time`/`actual_time`). Kalau ditemukan saat validasi, akan ditindaklanjuti terpisah.
- Semua skenario kesimpulan menyesatkan diterima sebagai risiko yang mungkin, dan baru terbukti valid atau tidak setelah data dicek.
- Data ini mengasumsikan kalau semua data yang actual_timenya kosong berarti in_transit. Kedepan perlu dibuktikan apakah betul masih dalam perjalanan atau ada hal lain misalkan pengiriman gagal, terkirim namun belum tercatat dan sebagainya.

## 4. Pertanyaan yang Sudah Dipertimbangkan

- `city` perlu distandardisasi, untuk menghindari segmentasi yang salah akibat input yang kurang tepat (typo/variasi penulisan nama kota).
- `courier_partner` juga perlu dicek konsistensinya — kalau ditemukan typo atau alias, dibetulkan sesuai dengan masalah spesifiknya (bukan dihapus begitu saja).
- `distance_km` yang bernilai 0 atau negatif diberi flag (distance_invalid), karena tidak ada data asli yang bisa memvalidasi pola angkanya — kecuali ada sumber lain yang bisa dipercaya (misalnya GPS dari sisi kurir) yang mengonfirmasi angka tersebut.
