# Sistem Pendukung Pendampingan Akademik melalui Prediksi Risiko Keterlambatan Kelulusan Mahasiswa

Proyek ini mengembangkan sistem prediksi risiko keterlambatan kelulusan mahasiswa menggunakan pendekatan **Machine Learning**. Sistem dirancang sebagai alat bantu untuk mengidentifikasi mahasiswa yang berpotensi tidak lulus tepat waktu sehingga dapat menjadi bahan pertimbangan dalam pendampingan akademik.

> **Catatan penting:** Dataset yang digunakan pada proyek ini merupakan data sintetis/dummy, bukan data akademik aktual. Hasil eksperimen tidak boleh dianggap sebagai gambaran kinerja akademik mahasiswa sebenarnya.

## Tujuan Proyek

- Mengolah dan menyiapkan data mahasiswa untuk kebutuhan pemodelan.
- Menganalisis karakteristik data melalui Exploratory Data Analysis (EDA).
- Membandingkan beberapa algoritma klasifikasi.
- Mengidentifikasi mahasiswa yang berpotensi tidak lulus tepat waktu.
- Mengevaluasi model dari sisi performa dan perbedaan hasil antarkelompok mahasiswa.
- Mencatat eksperimen dan artefak model menggunakan MLflow.

## Dataset

Proyek menggunakan dua file CSV yang diekspor dari sheet **`data_contoh`** pada file Excel sumber:

| File | Isi |
|---|---|
| `data_ds_terisi_18-22_v4_data_contoh.csv` | Data mahasiswa angkatan 2018–2022 (511 baris, 28 kolom) |
| `data_ds_terisi_23-26_v4_data_contoh.csv` | Data mahasiswa angkatan 2023–2026 (363 baris, 28 kolom) |

Kedua file CSV tersebut kemudian digabungkan menjadi satu dataset di dalam notebook. Sheet `petunjuk` dan `catatan_asumsi` dari workbook Excel tidak disertakan dalam CSV karena notebook menggunakan data pada sheet `data_contoh`.

Data mencakup informasi angkatan, jenis kelamin, asal daerah, jalur masuk, golongan UKT, status semester, IPS semester 1–4, IPK semester 4, SKS kumulatif semester 4, jumlah mata kuliah mengulang, serta nilai beberapa mata kuliah.

### Catatan kualitas dan batasan data

Data pada kedua file Excel dibentuk secara sintetis berdasarkan asumsi yang tercantum pada sheet `catatan_asumsi`. Beberapa atribut dibuat secara acak atau diperkirakan, dan status akhir kelulusan juga merupakan label sintetis. Karena itu, dataset ini sesuai untuk demonstrasi alur analisis dan pemodelan, tetapi belum dapat digunakan untuk menyimpulkan risiko kelulusan mahasiswa secara nyata.

## Target Prediksi

Target dibentuk dari kolom `status_akhir` menjadi label biner:

| Label | Keterangan |
|---|---|
| `1` | LULUS tepat waktu (maksimal 8 semester) |
| `0` | TIDAK lulus tepat waktu (lebih dari 8 semester) |

Dalam proses prediksi, kelas `0` diperlakukan sebagai kelas berisiko dan digunakan untuk menghitung probabilitas risiko.

## Alur Pengerjaan

Notebook `TOPIK_2_PREDIKSI_LULUS_TEPAT_WAKTU_DATA_SCIENCE_KELOMPOK_6.ipynb` berisi tahapan berikut:

1. **Persiapan data dan anonimisasi**
   - Mengunggah dan menggabungkan dua file Excel.
   - Memeriksa serta menghapus data duplikat.
   - Melakukan anonimisasi NIM menggunakan SHA-256 dengan salt.
   - Merapikan tipe data dan membentuk target.

2. **Exploratory Data Analysis (EDA)**
   - Melihat distribusi target.
   - Membandingkan status kelulusan berdasarkan angkatan.
   - Memeriksa missing value.
   - Menganalisis IPS dan IPK berdasarkan target.
   - Membuat visualisasi data.

3. **Pemilihan fitur dan pembagian data**
   - Fitur numerik: `ips_sem1`, `ips_sem2`, `ips_sem3`, `ips_sem4`, `ipk_sem4`, `sks_kumulatif_sem4`, dan `jml_mk_mengulang`.
   - Fitur kategorikal: `status_sem1`, `status_sem2`, `status_sem3`, dan `status_sem4`.
   - Data training: angkatan 2020–2021.
   - Data testing: angkatan 2022.
   - Data prediksi: angkatan 2023–2024.

4. **Preprocessing dan penanganan ketidakseimbangan kelas**
   - Standardisasi fitur numerik menggunakan `StandardScaler`.
   - Encoding fitur kategorikal menggunakan `OneHotEncoder`.
   - Penanganan ketidakseimbangan kelas menggunakan **SMOTENC**.
   - Preprocessing dan SMOTENC ditempatkan dalam pipeline agar proses sampling diterapkan pada data training di setiap fold.

5. **Perbandingan model**
   - Dummy Classifier sebagai baseline.
   - Logistic Regression.
   - Random Forest.
   - Gradient Boosting.
   - Evaluasi menggunakan Stratified 5-Fold Cross-Validation.

6. **Pemilihan threshold dan evaluasi model final**
   - Menganalisis beberapa nilai threshold untuk probabilitas kelas TIDAK.
   - Memilih threshold kandidat berdasarkan Macro F1 pada data training.
   - Melatih model final Logistic Regression.
   - Mengevaluasi data testing menggunakan Accuracy, Precision, Recall, F1-score, Macro F1, ROC-AUC, Classification Report, dan Confusion Matrix.

7. **Analisis model**
   - Permutation Feature Importance untuk melihat kontribusi fitur.
   - Fairness Evaluation berdasarkan jenis kelamin, asal daerah, dan jalur masuk.

8. **MLflow Tracking dan prediksi**
   - Mencatat parameter, metrik, artefak, dan model final ke MLflow.
   - Memeriksa hasil run dan artefak eksperimen.
   - Menghasilkan prediksi risiko untuk data angkatan 2023–2024.

## Teknologi dan Library

- Python
- Google Colab / Jupyter Notebook
- Pandas dan NumPy
- Matplotlib
- Scikit-learn
- imbalanced-learn (SMOTENC)
- MLflow
- OpenPyXL

## Cara Menjalankan

### 1. Siapkan file

Letakkan atau siapkan dua file berikut untuk diunggah saat notebook meminta input:

- `data_ds_terisi_18-22_v4_data_contoh.csv`
- `data_ds_terisi_23-26_v4_data_contoh.csv`

### 2. Buka notebook

Buka file `TOPIK_2_PREDIKSI_LULUS_TEPAT_WAKTU_DATA_SCIENCE_KELOMPOK_6.ipynb` melalui Google Colab atau Jupyter Notebook.

### 3. Jalankan notebook

Jalankan sel secara berurutan dari tahap pertama sampai tahap terakhir. Pada tahap upload, unggah kedua file CSV tersebut.

### 4. Masukkan salt anonimisasi

Saat diminta, masukkan salt rahasia untuk proses hash SHA-256. Jangan membagikan salt tersebut. NIM asli dan informasi identitas mahasiswa juga tidak boleh dipublikasikan.

### 5. Lihat hasil

Notebook akan menampilkan hasil EDA, perbandingan cross-validation, evaluasi model final, permutation feature importance, fairness evaluation, pencatatan MLflow, dan tabel prediksi risiko.

## Instalasi Library

Jika menjalankan notebook di lingkungan lokal dan library belum tersedia, instal dependensi berikut:

```bash
pip install pandas numpy matplotlib scikit-learn imbalanced-learn mlflow openpyxl
```

Notebook menggunakan Google Colab untuk proses upload file (`google.colab.files`). Jika dijalankan secara lokal, bagian upload tersebut perlu disesuaikan dengan lokasi file CSV di komputer.

## Hasil yang Dihasilkan

- Visualisasi dan ringkasan EDA.
- Tabel perbandingan model dari Stratified 5-Fold Cross-Validation.
- Analisis threshold Logistic Regression.
- Metrik evaluasi dan Confusion Matrix pada data testing.
- Permutation Feature Importance.
- Tabel Fairness Evaluation.
- Run eksperimen, metrik, parameter, artefak, dan model final pada MLflow.
- Tabel prediksi risiko kelulusan mahasiswa angkatan 2023–2024.

## Interpretasi Hasil Prediksi

Pada tabel prediksi akhir, kategori yang digunakan adalah:

- **Perlu Pendampingan**: probabilitas tidak lulus tepat waktu mencapai atau melebihi threshold yang dipilih.
- **Diprediksi Lulus Tepat Waktu**: probabilitas tidak lulus tepat waktu berada di bawah threshold.

Prediksi merupakan keluaran model dan bukan keputusan akademik. Hasilnya perlu ditinjau lebih lanjut oleh pihak yang berwenang sebelum digunakan sebagai dasar pendampingan.

## Struktur File

```text
project/
├── TOPIK_2_PREDIKSI_LULUS_TEPAT_WAKTU_DATA_SCIENCE_KELOMPOK_6.ipynb
├── data_ds_terisi_18-22_v4_data_contoh.csv
├── data_ds_terisi_23-26_v4_data_contoh.csv
└── README.md
```

Folder dan file artefak MLflow akan terbentuk ketika bagian tracking dijalankan.

## Tim

**Kelompok 6 — Data Science**

---

