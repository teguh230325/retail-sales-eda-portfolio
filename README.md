# Retail Sales Performance Analysis

**Data Cleaning & Exploratory Data Analysis (EDA) | Project A**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white) ![EDA](https://img.shields.io/badge/Analysis-EDA-1B365D)

**Teguh · Bisnis Digital · Universitas Cendekia Abditama**

Analisis penjualan historis retail untuk memahami pola permintaan, membandingkan performa toko dan mengidentifikasi peluang perbaikan operasional.

[Notebook Python](notebooks/retail_sales_eda.ipynb) · [Laporan PDF](docs/Laporan_Retail_EDA.pdf) · [Presentasi](presentation/) · [Dataset bersih](data/)

## Executive summary

| Total penjualan bersih | Jumlah toko | Selisih rata-rata minggu libur |
| :---: | :---: | :---: |
| **6,737 miliar** | **45** | **+7,84%** |

Penjualan mencapai puncak pada Desember 2010 dan 2011. Store 20 dan Dept 92 memimpin total penjualan. Prioritas bisnis adalah kesiapan stok dan staf menjelang libur, benchmarking toko sebanding, serta pengujian promosi dengan kelompok pembanding.



## Business problem
Bagaimana pola penjualan retail, performa toko dan departemen, serta hubungan libur dan promosi dapat membantu perencanaan operasional?

## Dataset
[Retail Data Analytics — Manjeet Singh](https://www.kaggle.com/datasets/manjeetsingh/retaildataset), lisensi CC0: Public Domain. Periode aktual: 5 Februari 2010–26 Oktober 2012.

## Ringkasan
| Indikator | Nilai |
|---|---:|
| Baris penjualan | 421.570 |
| Toko | 45 |
| Departemen | 81 |
| Total penjualan bersih | 6.737.218.987,11 |
| Observasi toko-minggu | 6.435 |

## Metode
Saya memeriksa tiga tabel (sales 421.570 baris, features 8.190, stores 45), menstandarkan tanggal dan tipe data, memeriksa duplikasi serta kunci wajib, lalu menggabungkan data berdasarkan Store dan Date serta Store. Seluruh 421.570 baris penjualan cocok dengan kedua tabel pendukung. Tidak ada baris yang dihapus. Sebanyak 1.285 nilai penjualan negatif dipertahankan karena mungkin merupakan retur atau penyesuaian. Nilai promosi yang tidak tersedia tidak diisi nol. Untuk perbandingan toko, saya menjumlahkan penjualan departemen menjadi 6.435 observasi toko-minggu.

## Hasil dan rekomendasi
### Tren bulanan
![Tren bulanan](visualizations/01_monthly.png)

Desember 2010 mencapai 288,76 juta dan Desember 2011 sekitar 288,08 juta. Pola akhir tahun terlihat, tetapi jumlah minggu pelaporan tiap bulan berbeda.

**Rekomendasi:** Siapkan stok dan tenaga kerja menjelang akhir tahun; bandingkan juga rata-rata per minggu.

### Performa toko
![Performa toko](visualizations/02_stores.png)

Store 20 memimpin dengan 301,40 juta, diikuti Store 4 dan 14. Total penjualan tidak mengukur efisiensi.

**Rekomendasi:** Pelajari praktik toko unggulan dengan mempertimbangkan ukuran dan pasar.

### Kontribusi departemen
![Kontribusi departemen](visualizations/03_departments.png)

Dept 92 mencatat 483,94 juta, sekitar 7,18% dari total. Identitas produk tidak tersedia.

**Rekomendasi:** Prioritaskan pemantauan ketersediaan di departemen utama.

### Minggu libur
![Minggu libur](visualizations/04_holiday.png)

Rata-rata toko-minggu libur 1,123 juta, dibanding 1,041 juta pada minggu biasa (+7,84%).

**Rekomendasi:** Sesuaikan rencana stok dan jadwal staf; uji perbedaan per toko.

### Tipe toko
![Tipe toko](visualizations/05_types.png)

Tipe A memiliki rata-rata 1,377 juta per toko-minggu; B 0,823 juta dan C 0,473 juta.

**Rekomendasi:** Bandingkan penjualan per luas dan biaya sebelum menentukan efisiensi.

### Distribusi penjualan
![Distribusi penjualan](visualizations/06_distribution.png)

Median 960.746 dan rata-rata 1.046.965 dari 6.435 observasi toko-minggu.

**Rekomendasi:** Gunakan median dan kuartil sebagai acuan target yang lebih realistis.

### Ukuran toko
![Ukuran toko](visualizations/07_size.png)

Korelasi Pearson antara ukuran dan rata-rata penjualan toko sebesar 0,846.

**Rekomendasi:** Pertimbangkan ukuran dalam benchmarking; korelasi bukan alasan ekspansi otomatis.

### Faktor eksternal
![Faktor eksternal](visualizations/08_correlation.png)

MarkDown1 berkorelasi 0,320 dengan penjualan; faktor ekonomi yang diamati memiliki korelasi absolut sekitar 0,11 atau lebih rendah.

**Rekomendasi:** Uji promosi dengan pembanding yang sesuai; data promosi tidak lengkap.

## Reproduksi
1. Unduh tiga CSV atau ZIP dataset dari Kaggle.
2. Buka [notebook](notebooks/retail_sales_eda.ipynb) di Google Colab.
3. Jalankan semua cell dan unggah dataset ketika diminta.
4. Notebook menghasilkan CSV, grafik, audit dan ZIP. README otomatis dari notebook adalah versi awal; README repository ini adalah versi dokumentasi lengkap.

## File proyek

| Komponen | Akses |
|---|---|
| Dataset bersih | [Folder data](data/) — `retail_clean.zip` |
| Notebook dan output | [retail_sales_eda.ipynb](notebooks/retail_sales_eda.ipynb) |
| Audit cleaning | [cleaning_audit.csv](results/cleaning_audit.csv) |
| Tabel hasil | [results](results/) |
| Delapan grafik | [visualizations](visualizations/) |
| Laporan Word | [Laporan_Retail_EDA.docx](docs/Laporan_Retail_EDA.docx) |
| Laporan PDF | [Laporan_Retail_EDA.pdf](docs/Laporan_Retail_EDA.pdf) |
| Presentasi modern | [Folder presentation](presentation/) — `Retail_Sales_EDA_Modern.pptx` dan `Retail_Sales_EDA_Modern.pdf` |
| Library Python | [requirements.txt](requirements.txt) |

Dataset bersih disimpan sebagai ZIP karena ukuran CSV asli melampaui batas unggah browser GitHub. Unduh ZIP dari folder data, lalu ekstrak untuk memperoleh `retail_clean.csv`. Alternatif pembacaan langsung dengan Pandas setelah ZIP diunduh:

```python
import pandas as pd

df = pd.read_csv("retail_clean.zip", compression="zip")
print(df.shape)  # (421570, 18)
```

## Prioritas aksi bisnis

| Prioritas | Aksi | KPI evaluasi |
|---|---|---|
| 1 — Tinggi | Persiapan stok dan staf sebelum libur | Stockout, penjualan |
| 2 — Menengah | Benchmark toko dengan ukuran sebanding | Penjualan per luas toko |
| 3 — Eksperimental | Uji promosi dengan kelompok pembanding | Incremental sales, margin |

Sebagai skenario ilustratif, peningkatan 1% dari rata-rata penjualan minggu libur setara dengan sekitar 11.229 satuan mata uang dataset per toko-minggu. Ini bukan prediksi dampak atau estimasi laba.

## Keterbatasan
Analisis bersifat deskriptif, bukan kausal. Data historis 5 Februari 2010–26 Oktober 2012 tidak mewakili kondisi sekarang. Mata uang tidak dinyatakan pada data card; angka menggunakan satuan dataset. Penjualan bukan laba; tidak tersedia biaya, margin, atau identitas produk. Data promosi tidak lengkap dan jumlah minggu per bulan berbeda.

## Penggunaan AI
ChatGPT membantu penyusunan kode awal, penjelasan metode, dan draf dokumentasi. Mahasiswa menjalankan notebook di Google Colab dan menyediakan hasil eksekusi untuk ditinjau. Sebelum pengumpulan, mahasiswa perlu memeriksa dan menyesuaikan interpretasi serta menjelaskan kontribusinya sendiri.

## Portofolio lainnya

[Chinook SQL Portfolio — Project B](https://github.com/teguh230325/chinook-sql-portfolio)
