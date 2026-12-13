# Retail Sales Performance Analysis

**Project A · Python Data Cleaning & EDA | Teguh**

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

MarkDown1 berkorelasi 0,320 dengan penjualan; faktor ekonomi yang diamati memiliki |r| di bawah 0,11.

**Rekomendasi:** Uji promosi dengan pembanding yang sesuai; data promosi tidak lengkap.

## Reproduksi
1. Unduh tiga CSV atau ZIP dataset dari Kaggle.
2. Buka [notebook](notebooks/retail_sales_eda.ipynb) di Google Colab.
3. Jalankan semua cell dan unggah dataset ketika diminta.
4. Notebook menghasilkan CSV, grafik, audit dan ZIP. README otomatis dari notebook adalah versi awal; README repository ini adalah versi dokumentasi lengkap.

## Struktur
- `data/processed/`: dataset bersih
- `notebooks/`: kode dan output eksekusi
- `results/`: tabel analisis dan audit
- `visualizations/`: 8 grafik
- `docs/`: laporan
- `presentation/`: slide

## Keterbatasan
Analisis bersifat deskriptif, bukan kausal. Data historis 5 Februari 2010–26 Oktober 2012 tidak mewakili kondisi sekarang. Mata uang tidak dinyatakan pada data card; angka menggunakan satuan dataset. Penjualan bukan laba; tidak tersedia biaya, margin, atau identitas produk. Data promosi tidak lengkap dan jumlah minggu per bulan berbeda.

## Penggunaan AI
ChatGPT membantu penyusunan kode awal, penjelasan metode, dan draf dokumentasi. Mahasiswa menjalankan notebook di Google Colab dan menyediakan hasil eksekusi untuk ditinjau. Sebelum pengumpulan, mahasiswa perlu memeriksa dan menyesuaikan interpretasi serta menjelaskan kontribusinya sendiri.
