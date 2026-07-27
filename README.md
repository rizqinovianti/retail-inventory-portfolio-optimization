# 📊 Retail Portfolio & Inventory Strategy Optimization

> **Analisis Strategis Optimasi Portofolio Produk & Efisiensi Stok Gudang**

---

## 📌 Executive Summary

Dalam industri retail, keberhasilan bisnis tidak hanya ditentukan oleh besarnya persentase margin keuntungan, tetapi juga oleh **kecepatan pergerakan barang (*inventory turnover*)** dan **efisiensi modal kerja**. 

Proyek ini bertujuan untuk mengevaluasi portofolio produk retail dengan mengombinasikan analisis pergerakan stok (*Moving Category*) dan kontribusi pendapatan (*Revenue Contribution*). Hasil analisis memberikan rekomendasi konkret untuk mengatasi penumpukan stok yang tidak produktif serta mengoptimalkan ruang gudang demi menjaga kelancaran arus kas (*cash flow*).

---

## ❓ Problem Statement

> *Dalam industri retail, tantangan terbesar bukan hanya sekadar menjual produk dengan margin tinggi, melainkan mengelola perputaran stok secara efisien demi menjaga kelancaran arus kas. Tanpa evaluasi pergerakan barang yang tepat, penumpukan stok yang lambat terjual berisiko mengunci modal kerja, menambah biaya penyimpanan, dan menyita kapasitas gudang.*
>
> **Main Question:**  
> **Bagaimana mengoptimalkan portofolio produk dan pengelolaan stok agar modal kerja serta kapasitas gudang dapat dimanfaatkan secara efisien?**

---

## 🛠️ Data & Methodology

Proyek ini menggunakan **Data Retail** (terdiri dari 14 tabel relational) dengan fokus analisis pada 182 Jenis Produk (*SKU*). 

Metodologi analisis dilakukan melalui tahap:
1. **Categorization & Segmentation:** Pengelompokan produk berdasarkan pergerakan stok (*Fast, Medium, Slow Moving*) dan kontribusi pendapatan (*Top Contributor vs Low Contributor*).
2. **Cross-Tabulation Matrix:** Pemetaan matriks silang untuk mengidentifikasi segmen produk yang paling produktif maupun yang problematik.
3. **Financial & Operational Impact Evaluation:** Analisis hubungan antara persentase margin (80%+) vs. nominal arus kas nyata.

---

## 💡 Key Findings

* **Profil Keuangan Sehat:** Secara umum, portofolio memiliki potensi margin yang sangat tebal (di atas 80%) dan didominasi oleh pergerakan stok *Medium* dan *Fast Moving*.
* **Segmen Problematik Identified:** Ditemukan kelompok produk di segmen **Low Contributor & Slow Moving** yang penjualannya lambat dan kontribusi omzetnya sangat minim.
* **Risiko Operasional:** Keberadaan segmen problematik ini terbukti mengunci modal kerja (*holding cost*) dan memenuhi kapasitas gudang tanpa memberikan imbal hasil nominal yang signifikan.

---

## 🎯 Actionable Recommendations

1. **Cuci Gudang Terarah (*Clearance Sale*):**  
   Gelar program diskon atau paket promo khusus untuk kelompok *Low Contributor & Slow Moving* guna mencairkan sisa stok menjadi uang tunai secara cepat.
2. **Hentikan Restok Otomatis (*Phasing Out*):**  
   Stop pembelian ulang (*reorder*) secara otomatis untuk kelompok produk ini dan alihkan ke sistem pemesanan *Just-In-Time* (berdasarkan permintaan khusus).
3. **Re-alokasi Modal & Gudang (*Growth Focus*):**  
   Arahkan kembali anggaran belanja dan ruang penyimpanan yang terbebas untuk memperkuat stok produk *Fast* dan *Medium Moving* agar terhindar dari kondisi kehabisan stok (*stockout*).

---

## 🔮 Next Reflection & Future Analysis

Untuk pengembangan analisis tingkat lanjut (*Advanced BI Analysis*), proyek ini dapat diperluas ke 3 fokus utama:

| Area Analisis | Focus & Objectives | Target Tables |
| :--- | :--- | :--- |
| **Efektivitas Kampanye** | Mengukur *ROI* biaya promo untuk memastikan efisiensi anggaran *marketing*. | `campanhas`, `vendas`, `clientes` |
| **Retur & Vendor Quality** | Evaluasi penyebab retur produk dan performa pasokan vendor pemicu *Slow Moving*. | `devolucoes`, `avaliacoes`, `fornecedores` |
| **Loyalitas Pelanggan (CLV)** | Memetakan profil pembeli utama berulang untuk meningkatkan retensi pelanggan. | `clientes`, `historico_vendas`, `satisfacao` |

---
