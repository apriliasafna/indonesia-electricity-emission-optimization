# Optimasi Bauran Pembangkit Listrik Indonesia untuk Minimasi Emisi CO₂e

**Linear Programming | Python | Energy Optimization | Data Science**

## Deskripsi Proyek

Proyek ini membahas penerapan metode *Linear Programming* untuk mengoptimalkan bauran pembangkitan listrik di Indonesia dengan tujuan meminimalkan total emisi CO₂e.

Model optimasi dibangun dengan mempertimbangkan kebutuhan pasokan listrik serta batas minimum dan maksimum produksi dari delapan kategori sumber pembangkit. Analisis menggunakan data ketenagalistrikan Indonesia dari Ember dengan fokus pada kondisi tahun 2025.

## Tujuan Proyek

1. Menerapkan metode *Linear Programming* dalam permasalahan optimasi pembangkitan listrik.
2. Menentukan komposisi produksi listrik yang menghasilkan emisi minimum.
3. Menganalisis potensi pengurangan emisi melalui optimalisasi bauran pembangkit.
4. Mengevaluasi pengaruh batas operasional pembangkit terhadap hasil optimasi.
5. Memahami penggunaan analisis sensitivitas dan *Shadow Price* dalam model optimasi.

## Sumber Data

Data utama diperoleh dari **Ember – Yearly Electricity Data** dengan kode negara ISO3 `IDN` (Indonesia).

Cakupan data yang digunakan:
- Data historis pembangkitan listrik: 2000–2025.
- Data produksi aktual dan intensitas emisi: 2025.
- Data kapasitas terpasang: 2024.
- Target pemenuhan pasokan listrik: 528,207 TWh.

Delapan kategori sumber pembangkit yang dianalisis:
1. Solar
2. Wind
3. Hydro
4. Bioenergy
5. Other Renewables
6. Coal
7. Gas
8. Other Fossil

Sumber data: [Ember – Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/)

## Tahapan Pengerjaan

### 1. Pengumpulan Data

Mengumpulkan data ketenagalistrikan Indonesia dari Ember, meliputi data produksi listrik, intensitas emisi, dan kapasitas pembangkit sebagai dasar analisis.

### 2. Data Preparation

Melakukan pemilihan dan pengolahan data sesuai kebutuhan model, termasuk penyesuaian kategori sumber pembangkit, pemeriksaan kelengkapan atribut, serta penentuan parameter produksi dan batas operasional.

### 3. Exploratory Data Analysis (EDA)

Melakukan analisis awal terhadap karakteristik data pembangkitan listrik, komposisi sumber energi, intensitas emisi, dan kondisi produksi aktual sebagai dasar penyusunan model optimasi.

### 4. Formulasi Model Linear Programming

Membangun model matematis yang terdiri atas:

- **Variabel keputusan:** jumlah produksi listrik dari masing-masing sumber pembangkit.
- **Fungsi tujuan:** meminimalkan total emisi CO₂e.
- **Kendala:** pemenuhan kebutuhan listrik, batas minimum dan maksimum produksi, serta nonnegativitas.

Fungsi tujuan:

$$
\\min Z = \\sum_{i=1}^{8} e_i x_i
$$

Dengan kendala utama:

$$
\\sum_{i=1}^{8} x_i = 528{,}207
$$

$$
L_i \\leq x_i \\leq U_i
$$

### 5. Implementasi dan Penyelesaian Model

Mengimplementasikan formulasi matematis menggunakan Python dan menyelesaikan permasalahan optimasi dengan fungsi `linprog` dari pustaka SciPy menggunakan metode HiGHS.

### 6. Validasi dan Analisis Hasil

Melakukan pemeriksaan kelayakan solusi dan validasi hasil perhitungan. Selanjutnya, hasil optimasi dianalisis melalui perbandingan produksi listrik, perubahan total emisi, serta analisis sensitivitas dan *Shadow Price*.

### 7. Interpretasi dan Dokumentasi

Menginterpretasikan hasil optimasi untuk memahami potensi pengurangan emisi, perubahan komposisi pembangkitan listrik, serta keterbatasan model dalam merepresentasikan sistem ketenagalistrikan Indonesia.

## Teknologi dan Tools

| Teknologi / Library | Kegunaan |
|---|---|
| Python | Pengolahan data dan implementasi model |
| Pandas | Manipulasi dan pengolahan data |
| NumPy | Perhitungan numerik |
| SciPy | Optimasi matematis |
| `scipy.optimize.linprog` | Penyelesaian model Linear Programming |
| HiGHS | Solver optimasi |

## Hasil Proyek

Proyek menghasilkan model optimasi pembangkitan listrik yang dapat menentukan komposisi produksi optimal berdasarkan parameter dan kendala yang ditetapkan.

Hasil analisis mencakup:
- Komposisi produksi listrik optimal.
- Perbandingan emisi aktual dan hasil optimasi.
- Evaluasi perubahan bauran pembangkitan.
- Hasil analisis sensitivitas dan *Shadow Price*.

## Keterbatasan Proyek

Model yang dikembangkan masih memiliki beberapa keterbatasan, antara lain:

1. Menggunakan model statis dan deterministik untuk satu periode analisis.
2. Belum memperhitungkan biaya investasi dan operasional pembangkit.
3. Belum memasukkan intermitensi energi terbarukan dan sistem penyimpanan energi.
4. Belum mempertimbangkan keterbatasan jaringan transmisi listrik.
5. Hasil optimasi bergantung pada asumsi serta kualitas data yang digunakan.


## Tim Proyek

**Institusi:** Universitas Negeri Surabaya

**Program Studi:** Sains Data

**Anggota Kelompok:**
- Aprilia Safna Anggraeni (24031554003)
- Khairun Nisa' (24031554043)
- Muhammad Arifin Ilham (24031554005)


