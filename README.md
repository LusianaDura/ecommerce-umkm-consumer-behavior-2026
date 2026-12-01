# 📊 Analisis Perilaku Konsumen E-Commerce UMKM Indonesia 2026

Proyek analisis data *end-to-end* yang membedah **10.000 catatan transaksi e-commerce UMKM** senilai **Rp3,26 Miliar** menggunakan **Python (Pandas, Matplotlib, Seaborn)** dan **Google Looker Studio** untuk memetakan kategori produk terlaris, dominasi kanal penjualan, ketepatan logistik, dan preferensi pembayaran digital konsumen.

🔗 **[Buka Dashboard Interaktif Looker Studio](https://datastudio.google.com/reporting/47da17b2-a8d7-42f6-a57c-fd7806144968)**

![Preview Dashboard E-Commerce UMKM 2026](visualisasi_umkm_2026.png)

---

## 🎯 Latar Belakang & Tujuan Analisis
Pelaku UMKM di ekosistem perdagangan digital membutuhkan pemetaan data yang terukur untuk menentukan prioritas stok, alokasi anggaran promosi lintas platform, serta mitigasi keterlambatan pengiriman yang memengaruhi kepuasan pelanggan. Analisis ini dirancang untuk menjawab empat pertanyaan bisnis utama:
1. Kategori produk apa yang menyumbang pendapatan bersih (*netto*) tertinggi?
2. Platform e-commerce mana yang mendominasi volume dan nilai transaksi?
3. Bagaimana performa ketepatan pengiriman pesanan dan dampaknya terhadap kepuasan pelanggan?
4. Metode pembayaran apa yang paling diminati konsumen UMKM saat ini?

---

## 💡 Temuan Utama (*Key Insights*)

- **Ringkasan Performa Makro:**
  - Total Transaksi Unik: **10.000 transaksi**
  - Total Omzet Netto: **Rp3.261.010.000**
  - Rata-Rata Nilai Order (*Average Order Value*): **Rp326.101**
  - Rata-Rata Rating Kepuasan Produk: **4,14 / 5,00**

- **Kategori Produk Unggulan:**
  - **Fashion Muslim & Batik** memimpin perolehan omzet tertinggi sebesar **Rp956,22 Juta** (29,3% dari total omzet), disusul ketat oleh **Kriya & Kerajinan Tangan** sebesar **Rp871,43 Juta** (26,7%). Kedua kategori ini menyumbang lebih dari separuh total pendapatan bersih UMKM.

- **Dominasi Kanal Penjualan:**
  - **TikTok Shop Tokopedia** (**Rp1,239 Miliar**) dan **Shopee Indonesia** (**Rp1,129 Miliar**) mendominasi pasar dengan penguasaan **72,6%** dari total omzet bersih seluruh kanal, jauh mengungguli Lazada Indonesia (Rp359,38 Juta), Blibli (Rp291,03 Juta), serta WhatsApp Business & Instagram Shop (Rp242,06 Juta).

- **Keandalan Logistik Pengiriman:**
  - Sebanyak **80,82%** pesanan berhasil tiba **Tepat Waktu**, sementara **12,97%** mengalami *Terlambat 1–2 Hari* dan **6,21%** mengalami *Terlambat Kritis (>3 Hari)* yang berpotensi menurunkan skor ulasan pelanggan.

- **Preferensi Pembayaran Digital:**
  - Ekosistem pembayaran non-tunai instan mendominasi transaksi, dipimpin oleh **E-Wallet (ShopeePay / GoPay / OVO / DANA)** sebesar **31,88%** dan **QRIS** sebesar **26,17%**, diikuti Paylater (17,74%) dan Virtual Account Bank (13,97%), sedangkan **Cash on Delivery (COD)** hanya mencakup **10,24%**.

---

## 🛠️ Rekomendasi Strategis Bisnis
1. **Fokus Inventori & Live Shopping:** Memprioritaskan alokasi stok dan kampanye *live commerce* untuk kategori *Fashion Muslim & Batik* serta *Kriya & Kerajinan Tangan* di TikTok Shop Tokopedia dan Shopee Indonesia.
2. **Evaluasi Mitra Logistik:** Melakukan audit kurir pada rute pengiriman dengan tingkat keterlambatan kritis (>3 hari) sebesar 6,21% guna menjaga rating toko tetap di atas 4,14.
3. **Optimalisasi Promo Pembayaran Digital:** Memfokuskan subsidi *cashback* pada E-Wallet dan QRIS (yang mencakup 58,05% konsumen) sekaligus meminimalkan risiko gagal kirim pada transaksi COD.

---

## 📁 Struktur Repositori
- `Analisis_Perilaku_Konsumen_Ecommerce_UMKM_2026.ipynb` — Notebook Google Colab berisi proses *data cleaning*, *exploratory data analysis* (EDA), dan visualisasi statistik.
- `data_umkm_clean.csv` — Dataset bersih hasil pemrosesan (10.000 baris, 30 kolom).
- `visualisasi_umkm_2026.png` — Tampilan akhir dashboard interaktif Google Looker Studio.

## 🧰 Tools & Teknologi
- **Data Cleaning & EDA:** Python (`pandas`, `matplotlib`, `seaborn`) di Google Colab
- **Business Intelligence & Dashboarding:** Google Looker Studio
