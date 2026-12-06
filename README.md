# Analisis Sensitivitas Klasifikasi Stunting Balita terhadap Galat Tinggi Badan

## Deskripsi Proyek

Proyek ini merupakan studi simulasi kuantitatif untuk mengevaluasi seberapa sensitif klasifikasi status stunting menurut TB/U (tinggi badan menurut umur) terhadap galat pengukuran tinggi badan. Klasifikasi status gizi di posyandu mengacu pada Permenkes Nomor 2 Tahun 2020 yang menggunakan ambang z-score yang kaku, sehingga kesalahan pengukuran yang kecil dapat memindahkan seorang anak dari satu kategori ke kategori lain.

Penelitian ini bertujuan untuk:
1. Mengukur penurunan akurasi dan perubahan kelas ketika galat tinggi badan disuntikkan pada data uji.
2. Membandingkan model Backpropagation (Multilayer Perceptron) dengan baseline aturan Permenkes.
3. Menentukan ambang galat maksimum yang masih dapat ditoleransi (σ\*) dengan batas penurunan akurasi tertentu.

Hasil penelitian masih bersifat pendahuluan. Seluruh hasil berasal dari satu pembagian data latih dan uji serta satu model Backpropagation terlatih.

## Metode Penelitian

Penelitian ini menggunakan empat tahap utama:

1. **Akuisisi Data** – Data sekunder antropometri balita usia 0–60 bulan (umur, jenis kelamin, tinggi badan).
2. **Preprocessing Data** – Pembersihan data, perhitungan ulang status TB/U menggunakan z-score (parameter L, M, S dari WHO), pembagian data latih dan uji 80:20 secara stratifikasi, serta normalisasi z-score yang parameternya hanya dihitung dari data latih.
3. **Pelatihan Model** – Backpropagation dengan satu lapisan tersembunyi (sigmoid) dan lapisan output softmax empat kelas. Hiperparameter dipilih dengan 5-fold stratified cross-validation pada 36 kombinasi (h, α, epoch).
4. **Evaluasi** – Model dilatih sekali pada data bersih, lalu diuji pada data uji yang diberi galat artifisial:
   - Galat Gaussian (skenario utama) dan Uniform (uji ketahanan tambahan)
   - Standar deviasi σ = 0; 0,5; 1; dan 2 cm
   - Setiap skenario diulang 30 kali dengan random seed berbeda

Variabel yang diukur meliputi akurasi, F1-score makro, penurunan akurasi (ΔA), laju perubahan kelas (LP), serta FPR dan FNR pada klasifikasi biner stunting. Klasifikasi biner menggabungkan kelas sangat pendek dan pendek sebagai stunting.

## Struktur Direktori

```text
Analisis_Sensitivitas_Stunting/
├── README.md
├── requirements.txt
├── eksperimen.ipynb
├── data_balita.csv
├── who_lms.csv
└── hasil/
    ├── hasil_cv_36.csv
    ├── hasil_mentah.csv
    └── grafik_delta_akurasi.png
```

Keterangan:
- `data_balita.csv` – Data antropometri balita (sumber: Kaggle, lihat bagian Dataset).
- `who_lms.csv` – Tabel parameter LMS WHO untuk menghitung z-score TB/U menurut umur dan jenis kelamin.
- `eksperimen.ipynb` – Seluruh alur eksperimen: preprocessing, pelatihan, injeksi galat, dan analisis.
- `hasil/` – Keluaran eksperimen berupa tabel hasil tuning, hasil mentah per ulangan, dan grafik.

## Teknologi dan Library

Proyek ini menggunakan:
- Python 3.14
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Joblib
- Matplotlib
- Jupyter Notebook

## Instalasi

Pastikan Python sudah terinstal pada komputer.

Clone repository:

```bash
git clone https://github.com/USERNAME/Analisis_Sensitivitas_Stunting.git
```

Masuk ke direktori proyek:

```bash
cd Analisis_Sensitivitas_Stunting
```

Instal dependensi:

```bash
pip install numpy pandas scipy scikit-learn joblib matplotlib notebook
```

Atau, jika tersedia file `requirements.txt`:

```bash
pip install -r requirements.txt
```

## Cara Menjalankan Program

**1. Membuka notebook**

```bash
jupyter notebook eksperimen.ipynb
```

**2. Menjalankan seluruh sel secara berurutan**

Jalankan sel dari atas ke bawah (*Run All*). Notebook akan:
- Membaca `who_lms.csv` dan `data_balita.csv`
- Membersihkan data dan menghitung ulang label status TB/U
- Melakukan tuning hyperparameter dengan cross-validation
- Menjalankan 30 ulangan injeksi galat untuk setiap skenario
- Menghasilkan tabel ringkasan dan grafik ΔA

**Catatan:** Path pada sel awal notebook masih berupa path Windows absolut (`D:\Kode Program Vscode\...`). Sebelum dijalankan di komputer lain, ubah menjadi path relatif, misalnya:

```python
lms_df = pd.read_csv("who_lms.csv")
df = pd.read_csv("data_balita.csv")
```

## Evaluasi

Performa dievaluasi menggunakan metrik berikut:
- Akurasi dan F1-score makro (klasifikasi empat kelas)
- Precision dan recall per kelas
- Penurunan akurasi ΔA (selisih akurasi bersih dan akurasi pada galat σ)
- Laju perubahan kelas (LP)
- FPR dan FNR (klasifikasi biner stunting)
- Akurasi pada kelompok borderline (jarak ≤ 0,5 standar deviasi dari ambang) dan per kelompok umur
- Ambang galat maksimum σ\* untuk δ = 1%, 2%, dan 5%

Hasil utama pada galat Gaussian σ = 1 cm: baseline Permenkes mengubah kategori sekitar 8,1% balita dan memiliki FNR 5,0%. Ambang galat maksimum yang dapat ditoleransi dengan batas penurunan akurasi 5% adalah sekitar 0,62 cm untuk baseline dan 0,87 cm untuk Backpropagation.

Hasil evaluasi disimpan di direktori `hasil/`.

## Dataset dan Anotasi

- **Sumber data:** Kaggle, *Stunting Toddler (Balita) Detection (121K rows)* oleh Rendiputra. Dataset awal berisi 120.999 baris.
- **Setelah pembersihan:** 38.487 balita. Sebanyak 81.574 baris duplikat pada umur, jenis kelamin, dan tinggi badan dihapus, dan 938 baris dikeluarkan karena nilai z-score di luar batas biologis WHO (Z < −6 atau Z > +6).
- **Label:** Label status gizi bawaan dataset tidak digunakan. Label dihitung ulang menggunakan z-score TB/U dan ambang Permenkes Nomor 2 Tahun 2020. Hasil perhitungan ulang cocok dengan label bawaan pada 99,50% data.
- **Asumsi:** Tinggi badan dalam dataset dianggap sebagai ground truth. Galat yang dianalisis adalah galat tambahan yang disuntikkan secara artifisial. Dataset ini kemungkinan bersifat sintetis, sehingga hasil belum tentu dapat digeneralisasi ke populasi lain.

## Reproducibility

Eksperimen menggunakan random seed tetap untuk pemisahan data (`random_state`), inisialisasi bobot, dan penyuntikan galat. Setiap ulangan galat menggunakan seed yang berbeda, yang diturunkan dari kombinasi seed utama, jenis galat, nilai σ, dan nomor ulangan.

## Keterbatasan

- Hasil berasal dari satu pembagian data dan satu model, sehingga variasi antar-pembagian dan antar-inisialisasi belum terwakili.
- Nilai hyperparameter terbaik berada di tepi grid pencarian (α = 0,1 dan epoch = 500), sehingga model kemungkinan belum konvergen penuh.
- Hanya galat acak (tanpa bias) pada tinggi badan yang disimulasikan. Galat umur tidak disimulasikan.
- Nilai σ\* untuk δ = 1% dan 2% diperoleh dari interpolasi antara σ = 0 dan σ terkecil (0,5 cm).

## Author

Kelompok 7 :

- **Aditya Firgiawan Barata** 

- **Adam Badiilah Anwar** 
