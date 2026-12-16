# Analisis Pola Penjualan dan Prediksi Nilai Transaksi UMKM Food and Beverage

## Overview

Proyek ini merupakan penelitian berbasis data yang berfokus pada analisis pola penjualan dan prediksi nilai transaksi pada UMKM Food and Beverage (F&B) di Indonesia.

Penelitian dilakukan dengan memanfaatkan data transaksi penjualan dari tiga outlet selama periode Januari hingga September 2025. Data tersebut diolah untuk memahami karakteristik penjualan, mengidentifikasi faktor yang berkaitan dengan nilai transaksi, serta membangun model Machine Learning untuk melakukan estimasi nilai transaksi pelanggan.

Melalui pendekatan Exploratory Data Analysis (EDA) dan pemodelan regresi, proyek ini diharapkan dapat memberikan gambaran mengenai pemanfaatan data transaksi sebagai bahan pendukung pengambilan keputusan bisnis.

## Research Objectives

Penelitian ini memiliki beberapa tujuan utama:

1. Menganalisis pola penjualan berdasarkan waktu, hari, jam, dan outlet.
2. Mengidentifikasi variabel yang memiliki hubungan dengan nilai transaksi.
3. Melakukan preprocessing dan feature engineering terhadap dataset.
4. Mengembangkan model Machine Learning untuk memprediksi nilai transaksi.
5. Membandingkan performa beberapa algoritma regresi untuk menentukan model yang memberikan hasil terbaik.

## Dataset Description

Dataset yang digunakan adalah Anonymous Transactional Dataset Version 2 yang diperoleh dari Mendeley Data dan dipublikasikan pada 21 Januari 2026.

Dataset mencakup dua kelompok data:

**Transaction Data**
- 53.820 baris transaksi.
- 11 variabel.
- Periode Januari–September 2025.
- Terdiri dari tiga outlet: SHOP001, SHOP002, dan SHOP003.

**Product Data**
- 96 baris data produk.
- 6 variabel.
- Memuat informasi identitas produk, nama produk, varian, kategori, harga, dan deskripsi.

Data transaksi menjadi sumber utama analisis, sedangkan data produk digunakan untuk memberikan informasi tambahan mengenai karakteristik produk yang tersedia.

## Methodology

Proses penelitian dilakukan melalui beberapa tahapan berikut.

### 1. Data Preparation

Tahap awal dilakukan dengan memeriksa struktur dataset, tipe data, missing values, duplikasi, serta kesesuaian format tanggal dan waktu. Transaksi dengan nilai Rp0 juga diidentifikasi dan dikeluarkan dari proses pemodelan.

### 2. Feature Engineering

Variabel tanggal dan waktu dikembangkan menjadi beberapa fitur tambahan, seperti Year, Month, Day, DayOfWeek, Hour, IsWeekend, DayName, dan MonthName.

Tahapan ini bertujuan agar informasi waktu dapat dimanfaatkan dalam analisis dan proses pemodelan.

### 3. Exploratory Data Analysis

Analisis eksplorasi dilakukan untuk mengetahui karakteristik dan kecenderungan penjualan. Beberapa aspek yang dianalisis meliputi:

- Perkembangan penjualan harian.
- Perbandingan performa ketiga outlet.
- Pola transaksi berdasarkan hari dan jam.
- Distribusi kategori produk.
- Penggunaan metode pembayaran.
- Hubungan antarvariabel melalui analisis korelasi.

Hasil analisis disajikan menggunakan tabel dan visualisasi untuk mempermudah interpretasi data.

### 4. Machine Learning

Pemodelan dilakukan dengan menggunakan tiga algoritma regresi:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

Variabel target yang digunakan adalah TotalAmount, sedangkan variabel prediktor berasal dari karakteristik transaksi yang telah melalui proses pengolahan.

Dataset dibagi menjadi data training sebesar 80% dan data testing sebesar 20% dengan mempertimbangkan urutan waktu.

### 5. Model Optimization and Evaluation

Optimasi parameter dilakukan menggunakan GridSearchCV dengan metode TimeSeriesSplit sebanyak tiga folds.

Performa setiap model dievaluasi menggunakan tiga metrik utama:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

MAE dan RMSE digunakan untuk mengukur tingkat kesalahan prediksi, sedangkan R² digunakan untuk melihat kemampuan model dalam menjelaskan variasi nilai transaksi.

## Results

Hasil analisis menunjukkan bahwa terdapat perbedaan kontribusi penjualan pada ketiga outlet. SHOP001 memiliki total penjualan tertinggi sebesar Rp644.108.000, diikuti SHOP003 sebesar Rp409.504.000 dan SHOP002 sebesar Rp261.664.000.

Dari sisi waktu, aktivitas transaksi paling tinggi terjadi pada pukul 20.00 dengan total 3.981 transaksi. Sementara itu, BCA menjadi metode pembayaran yang paling banyak digunakan dengan proporsi sebesar 79,5%.

Berikut merupakan hasil perbandingan performa model setelah proses optimasi parameter:

| Model | MAE (Rp) | RMSE (Rp) | R² |
|---|---:|---:|---:|
| Linear Regression | 3.033,75 | 4.521,78 | 0,8152 |
| Decision Tree | 3.033,14 | 4.532,55 | 0,8143 |
| Random Forest | 3.085,09 | 4.552,03 | 0,8127 |

Berdasarkan hasil evaluasi, Linear Regression menghasilkan RMSE terendah dan nilai R² tertinggi. Oleh karena itu, model tersebut dipilih sebagai model dengan performa terbaik dalam pengujian ini.

Nilai R² sebesar 0,8152 menunjukkan bahwa model mampu menjelaskan sekitar 81,52% variasi nilai transaksi pada data pengujian.

Meskipun demikian, perbedaan performa ketiga model relatif kecil sehingga hasil tersebut belum menunjukkan keunggulan yang mutlak.

## Conclusion

Penelitian ini menunjukkan bahwa data transaksi UMKM F&B dapat dimanfaatkan tidak hanya sebagai catatan penjualan, tetapi juga sebagai sumber informasi untuk memahami pola bisnis dan mengembangkan model prediksi.

Berdasarkan hasil pemodelan, Linear Regression memberikan performa terbaik dibandingkan Decision Tree Regression dan Random Forest Regression pada pengujian yang dilakukan.

Namun, kemampuan prediksi masih dapat ditingkatkan dengan penggunaan informasi produk yang lebih terperinci, terutama jenis produk dan harga masing-masing item yang dibeli pelanggan.

## Tools and Libraries

Perangkat dan library yang digunakan dalam penelitian ini meliputi:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- OpenPyXL

## How to Run

Untuk menjalankan proyek ini:

1. Buka notebook menggunakan Google Colab.
2. Siapkan dataset transaksi dan produk dalam format Excel.
3. Upload kedua dataset sesuai permintaan pada notebook.
4. Jalankan seluruh cell secara berurutan.
5. Perhatikan hasil preprocessing, visualisasi, pemodelan, dan evaluasi yang dihasilkan.

## Project Information

**Project:** Final Project Data Science for Economics  
**Institution:** Universitas Andalas  
**Program:** Ilmu Ekonomi  
**Group:** Kelompok 7

### Team Members

- Najla Shifa Salsabila
- Sahara Adriano Lewis
- Syaza Sabrina Juwita
- Muhammad Daffa Hendri

**Lecturer:** Dr. Nadhifa Sofia, S.Kom
