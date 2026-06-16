#Jessica Andryani F55123051



# Analisis Tingkat Akurasi Prediksi Regresi Linear Sederhana pada Dataset Gaji Karyawan di Indonesia

Dokumentasi proyek ini disusun sebagai laporan Tugas Akhir (UAS) Mata Kuliah **Statistika dan Probabilitas** - Program Studi Teknik Informatika. Proyek ini berfokus pada penerapan algoritma *Machine Learning* Regresi Linear Sederhana untuk memodelkan dan memprediksi pengaruh masa pengalaman kerja terhadap nominal gaji karyawan di Indonesia menggunakan pendekatan Pemrograman Berorientasi Objek (OOP).

##1. Latar Belakang & Sumber Data
Dataset yang digunakan dalam eksperimen ini berasal dari kompetisi data bergengsi **Data Analytic FindIT 2022** yang diselenggarakan oleh Departemen Teknik Elektro dan Teknologi Informasi, **Universitas Gadjah Mada (UGM)**, Indonesia. 

Data mentah ini merupakan hasil *web scraping* dari berbagai situs lowongan kerja aktif di Indonesia dengan total **34.746 baris data**. Karakteristik data ini mencerminkan kondisi riil bursa kerja di Indonesia, sehingga memberikan nilai analisis statistik yang sangat objektif dan aplikatif.

---

##2. Arsitektur Kode Berbasis Pemrograman Berorientasi Objek (OOP)
Untuk memenuhi standar rekayasa perangkat lunak (*Software Engineering*) di bidang Teknik Informatika, kode program dirancang menggunakan paradigma OOP, bukan sekadar skrip prosedural biasa. Kode dibagi menjadi 3 *Class* utama yang modular:
1. `DataHandler`: Bertanggung jawab penuh atas manajemen data, pembersihan *missing values*, transformasi fitur menggunakan *Regular Expression*, dan pembagian dataset.
2. `SalaryPredictor`: Bertanggung jawab atas proses pelatihan model (*fitting*) menggunakan metode *Ordinary Least Squares* (OLS) serta kalkulasi metrik pengujian akurasi.
3. `Visualizer`: Bertanggung jawab memetakan hasil komputasi statistik ke dalam grafik visual yang intuitif.

---

##3. Spesifikasi Lingkungan Pengembangan (Requirements)
Proyek ini dikembangkan menggunakan **Python 3.10** di dalam lingkungan virtual (*environment*) Miniconda (`tugas_statistika`). Berikut adalah daftar pustaka kode (*library*) yang wajib terpasang:
* `pandas` (Manajemen data tabel)
* `numpy` (Komputasi array numerik)
* `scikit-learn` (Pemodelan Machine Learning & Data Splitting)
* `matplotlib` & `seaborn` (Visualisasi Data Statis)
* `statsmodels` (Analisis Evaluasi Statistik OLS)

---

##4. Alur Kerja Sistem & Penjelasan Kode (Pipeline Eksperimen)

Proyek ini dijalankan melalui 5 tahapan komputasi yang terstruktur di dalam Jupyter Notebook:

### Tahap 1: Inspeksi dan Eksplorasi Awal Dataset
Langkah awal dilakukan untuk memuat dataset mentah (`all.csv`) dan memeriksa struktur baris, kolom, serta tipe data awal. Karena berkas hasil *scraping* ini menggunakan pembatas karakter garis tegak (`|`), proses pembacaan data dioptimalkan menggunakan fungsi `pd.read_csv(file_name, sep='|')` agar tabel tidak berantakan. Hasil inspeksi mendeteksi adanya banyak nilai kosong (*missing values*) pada target gaji serta format teks string pada kolom pengalaman kerja.

### Tahap 2: Pembersihan Data (Data Preprocessing)
Melalui *class* `DataHandler`, data dibersihkan secara ketat. Baris yang memiliki nilai kosong (`NaN`) pada kolom gaji dan pengalaman otomatis dibuang menggunakan fungsi `dropna()`. 
Selanjutnya, karena Regresi Linear wajib menggunakan data numerik, dilakukan ekstraksi pintar menggunakan teknik *Regular Expression* (Regex) `str.extract('(\d+)')` untuk mengubah teks (misalnya: "5 tahun" atau "4 tahun") menjadi angka murni (`5.0` dan `4.0`). 
* **Hasil Pembersihan:** Dari total awal **34.746 baris**, diperoleh **8.570 baris data bersih** yang siap pakai. Data kemudian dibagi menggunakan proporsi **67% Data Latih (5.741 baris)** dan **33% Data Uji (2.829 baris)** dengan `random_state=42`.

### Tahap 3: Pelatihan Model (Training) & Perhitungan Parameter
Menggunakan *class* `SalaryPredictor`, data latih disuapi ke algoritma `LinearRegression()` dari Scikit-Learn. Komputer melakukan pencarian garis linier terbaik menggunakan pendekatan matematis *Ordinary Least Squares* (OLS) untuk mengekstrak parameter *Intercept* ($a$) dan *Coefficient/Slope* ($b$).

### Tahap 4: Visualisasi Grafik Tren
Melalui *class* `Visualizer`, hasil pemodelan diekspor menjadi sebuah grafik dua dimensi (`hasil_regresi_gaji.png`). Grafik ini menggabungkan diagram pencar (*scatter plot*) data aktual berwarna biru dengan garis tren regresi berwarna merah untuk membuktikan secara visual arah hubungan antar variabel.

### Tahap 5: Simulasi Prediksi (Uji Coba Sistem / Inference)
Sistem dilengkapi dengan fungsi khusus `simulasi_prediksi_gaji()` untuk melakukan pengujian fungsi tebakan. Pengguna dapat memasukkan angka tahun pengalaman kerja kustom, dan model akan menghitung estimasi gajinya secara instan memanfaatkan parameter matematika yang telah dipelajari.

---

##5. Hasil Pemodelan & Analisis Komputasi Statistika

### A. Persamaan Regresi Linear Sederhana
Berdasarkan fase *training*, model komputasi berhasil menyusun persamaan matematika regresi sebagai berikut:

$$Y = 3,220,557.95 + 1,936,392.39 \times X$$

* **Intercept ($a$) = Rp 3.220.557,95:** Secara statistik, jika seseorang memiliki pengalaman kerja **0 tahun (Fresh Graduate)**, nilai dasar atau konstanta estimasi gaji pokoknya adalah sekitar **3,2 Juta Rupiah**. Nilai ini sangat relevan dan logis dengan rata-rata standar UMR nasional di Indonesia.
* **Koefisien/Slope ($b$) = Rp 1.936.392,39:** Parameter ini menunjukkan hubungan linear positif, di mana setiap **penambahan 1 tahun pengalaman kerja**, model memprediksi akan terjadi kenaikan nominal gaji sebesar kurang lebih **1,9 Juta Rupiah**.

### B. Evaluasi Tingkat Akurasi Kinerja Model
Akurasi performa model diuji secara ketat menggunakan data uji (*test set*) dengan hasil metrik sebagai berikut:
* **R-Squared ($R^2$): 0.2865 (atau 28.65%)**
    * *Analisis:* Nilai $R^2$ sebesar 28.65% menunjukkan bahwa variasi masa pengalaman kerja mampu menjelaskan 28.65% dari variasi nominal gaji pada bursa kerja Indonesia. Angka ini dinilai wajar dan objektif untuk model regresi linear sederhana pada data riil. Di dunia nyata, besaran gaji bersifat kompleks dan tidak hanya ditentukan oleh faktor tunggal (pengalaman), melainkan dipengaruhi oleh variabel lain yang tidak masuk dalam model regresi sederhana ini, seperti lokasi kota kerja (UMR daerah), tingkat jabatan (*job title*), serta sektor industri perusahaan.
* **Mean Absolute Error (MAE): Rp 2.805.346,04**
    * *Analisis:* Rata-rata kesalahan absolut dari tebakan nominal gaji yang dihasilkan model meleset sekitar 2,8 Juta Rupiah dari nilai gaji aktualnya.
* **Root Mean Squared Error (RMSE): Rp 4.458.166,95**
    * *Analisis:* Nilai RMSE yang terpaut cukup jauh di atas MAE mendeteksi adanya varians tinggi akibat *outliers* (data pencilan) di dalam dataset UGM ini. Hal ini terjadi karena adanya data lowongan kerja tingkat eksekutif (seperti Direktur atau Senior Manager) yang memiliki lonjakan gaji sangat tinggi, sehingga menarik nilai rata-rata kuadrat kesalahan menjadi lebih besar.

---

##6. Visualisasi Hasil Eksperimen
Hasil visualisasi grafik menunjukkan persebaran data latih yang padat yang berhasil ditembus secara presisi oleh garis tren linear positif (garis merah). Berkas gambar grafik ini diperbarui secara otomatis setiap kali program dijalankan dan disimpan dengan nama:
`hasil_regresi_gaji.png`
![Grafik Regresi Gaji Indonesia](hasil_regresi_gaji.png)

---

##7. Contoh Hasil Uji Coba Prediksi (Output Sistem)
Berikut adalah visualisasi log output ketika fungsi simulasi pada Tahap 5 dieksekusi oleh sistem:
```text
HASIL UJI COBA PREDIKSI:
   - Jika Pengalaman Kerja : 0 Tahun
   - Estimasi Gaji Sistem  : Rp 3,220,557.95
--------------------------------------------------
HASIL UJI COBA PREDIKSI:
   - Jika Pengalaman Kerja : 2 Tahun
   - Estimasi Gaji Sistem  : Rp 7,093,342.73
--------------------------------------------------
HASIL UJI COBA PREDIKSI:
   - Jika Pengalaman Kerja : 5 Tahun
   - Estimasi Gaji Sistem  : Rp 12,902,520.00
--------------------------------------------------
HASIL UJI COBA PREDIKSI:
   - Jika Pengalaman Kerja : 10 Tahun
   - Estimasi Gaji Sistem  : Rp 22,584,481.85
--------------------------------------------------

##Referensi & Sumber Data
* **Dataset Asli Kaggle:** [Job Description and Salary in Indonesia](https://www.kaggle.com/datasets/canggih/jog-description-and-salary-in-indonesia) oleh Canggih.
* **Penyelenggara Kompetisi:** Data Analytic Competition FindIT 2022, Departemen Teknik Elektro dan Teknologi Informasi, Universitas Gadjah Mada (UGM), Indonesia.
