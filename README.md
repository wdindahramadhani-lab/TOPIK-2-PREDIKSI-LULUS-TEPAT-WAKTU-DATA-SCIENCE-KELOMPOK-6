# Sistem Pendukung Pendampingan Akademik melalui Prediksi Risiko Keterlambatan Kelulusan Mahasiswa

**Topik 2 – Data Science | Kelompok 6**

Notebook ini mengembangkan model *machine learning* untuk membantu mengidentifikasi mahasiswa yang berisiko tidak lulus tepat waktu. Data angkatan 2018–2021 digunakan untuk pelatihan dan validasi model, sedangkan data angkatan 2022 disimpan sebagai data pengujian akhir.

## Tujuan Proyek

- Memahami karakteristik data akademik mahasiswa melalui *Exploratory Data Analysis* (EDA).
- Menyiapkan data numerik dan kategorikal untuk pemodelan.
- Menangani ketidakseimbangan kelas pada data pelatihan.
- Membandingkan model klasifikasi menggunakan Stratified 5-Fold Cross-Validation.
- Menentukan *threshold* prediksi untuk mendeteksi kelas `TIDAK`.
- Mengevaluasi model akhir pada data angkatan 2022.
- Menganalisis kepentingan fitur, fairness antarkelompok, dan mencatat eksperimen menggunakan MLflow.

## Berkas Proyek

| Berkas | Keterangan |
|---|---|
| `TOPIK_2_DATA_SCIENCE_KELOMPOK_6 (1).ipynb` | Notebook berisi tahapan analisis, preprocessing, pelatihan, evaluasi, dan tracking model. |
| `data 18-22.csv` | Dataset mahasiswa angkatan 2018–2022 yang digunakan dalam notebook. |

## Dataset

Dataset berisi **511 baris dan 27 kolom**. Kolom-kolomnya mencakup:

- **Identitas dan kelompok:** `NIM`, `Nama`, `angkatan`, `jenis_kelamin`, `asal_daerah`, `jalur_masuk`, dan `golongan_ukt`.
- **Target:** `status_akhir`.
- **Status akademik semester:** `status_sem1` sampai `status_sem4`.
- **Indikator akademik:** IPS semester 1–4, IPK semester 4, dan SKS kumulatif semester 4.
- **Nilai mata kuliah:** antara lain Algoritma dan Pemrograman, Basis Data, Kecerdasan Buatan, Pembelajaran Mesin, dan Struktur Data.
- **Indikator mengulang:** `jml_mk_mengulang`.

Distribusi data berdasarkan angkatan:

| Angkatan | Jumlah baris | Penggunaan |
|---|---:|---|
| 2018 | 69 | Training |
| 2019 | 87 | Training |
| 2020 | 108 | Training |
| 2021 | 98 | Training |
| 2022 | 149 | Testing |
| **Total** | **511** | |

Target `status_akhir` memiliki dua label, yaitu `LULUS` dan `TIDAK`. Pada keseluruhan dataset terdapat 408 data `LULUS` dan 103 data `TIDAK`. Distribusi tersebut merupakan ringkasan seluruh data; analisis pembelajaran dilakukan pada bagian training sesuai pembagian yang ditetapkan notebook.

> **Catatan:** Dataset memuat kolom identitas mahasiswa. Pastikan data digunakan sesuai izin dan ketentuan privasi yang berlaku. Jangan memublikasikan NIM atau nama mahasiswa jika tidak diperlukan.

## Pembagian Data

Pembagian dilakukan berdasarkan tahun angkatan, bukan pembagian acak:

- **Training:** angkatan 2018, 2019, 2020, dan 2021 (362 baris).
- **Testing:** angkatan 2022 (149 baris).

Data testing dipisahkan sebelum proses pembelajaran. Imputasi, encoding, standardisasi, dan penyeimbangan kelas dilakukan pada alur training agar informasi dari data testing tidak digunakan untuk melatih model.

## Alur Pengerjaan

1. **Persiapan data** – mengimpor library, mengunggah CSV, membaca dataset, memeriksa struktur kolom, lalu memisahkan training dan testing.
2. **Exploratory Data Analysis (EDA)** – statistik deskriptif, distribusi target dan angkatan, distribusi fitur numerik dan kategorikal, korelasi, missing values, duplikat, serta hubungan awal fitur dengan target.
3. **Preprocessing** – menyiapkan fitur numerik dan kategorikal, menangani nilai kosong, melakukan encoding dan standardisasi melalui pipeline.
4. **Penanganan ketidakseimbangan kelas** – menggunakan SMOTENC pada pipeline model non-baseline.
5. **Pemodelan dan validasi** – membandingkan Baseline, Logistic Regression, Random Forest, dan Gradient Boosting menggunakan Stratified 5-Fold Cross-Validation.
6. **Analisis threshold** – mengevaluasi beberapa nilai threshold berdasarkan probabilitas kelas `TIDAK` untuk menentukan threshold yang digunakan.
7. **Training model final dan testing** – melatih Logistic Regression pada data training dan mengevaluasinya pada data angkatan 2022.
8. **Permutation Feature Importance** – mengukur perubahan performa ketika fitur diacak untuk melihat kepentingan fitur terhadap prediksi.
9. **Fairness Evaluation** – memeriksa hasil prediksi berdasarkan `jenis_kelamin`, `asal_daerah`, dan `jalur_masuk`.
10. **MLflow Tracking** – mencatat eksperimen dan artefak model menggunakan MLflow.

## Teknologi dan Library

- Python
- pandas dan NumPy
- Matplotlib dan Seaborn
- scikit-learn
- imbalanced-learn (SMOTENC)
- MLflow
- Google Colab / Jupyter Notebook

## Cara Menjalankan

### Menggunakan Google Colab

1. Unggah file notebook `.ipynb` ke Google Colab.
2. Unggah file `data 18-22.csv` ketika sel upload dataset dijalankan.
3. Jalankan sel notebook secara berurutan dari bagian paling atas.
4. Pastikan nama file CSV mengandung teks `18-22`, karena notebook mencari file berdasarkan teks tersebut.
5. Tunggu proses EDA, preprocessing, cross-validation, training, evaluasi, dan MLflow selesai.

Notebook membaca CSV dengan pemisah titik koma (`;`) dan koma sebagai tanda desimal (`decimal=','`). Jangan mengubah format tersebut tanpa menyesuaikan kode pembacaan dataset.

### Menggunakan Jupyter Notebook Lokal

1. Pastikan Python dan Jupyter Notebook telah terpasang.
2. Instal library yang diperlukan:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn mlflow
   ```

3. Letakkan notebook dan file CSV dalam folder yang sama.
4. Jika menjalankan notebook secara lokal, sesuaikan bagian upload Google Colab (`google.colab.files`) agar membaca CSV dari lokasi file lokal.
5. Jalankan semua sel secara berurutan.

## Evaluasi Model

Notebook menghitung metrik klasifikasi, antara lain:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC (pada bagian evaluasi yang menggunakannya)
- Confusion matrix
- Classification report

Perhatian khusus diberikan pada kelas `TIDAK` karena kelas tersebut merepresentasikan mahasiswa yang diprediksi berisiko tidak lulus tepat waktu. Nilai threshold dipilih melalui analisis pada data training, kemudian digunakan saat evaluasi data testing.

## Catatan Interpretasi

- Hasil prediksi merupakan alat bantu pendampingan akademik, bukan keputusan final mengenai kelulusan mahasiswa.
- Analisis hubungan fitur dengan target bersifat eksploratif dan tidak membuktikan hubungan sebab-akibat.
- Hasil fairness perlu dibaca bersama jumlah sampel tiap kelompok; perbedaan metrik pada kelompok kecil dapat tidak stabil.
- Kinerja pada data angkatan 2022 menggambarkan evaluasi pada data uji yang tersedia dan belum menjamin kinerja yang sama pada angkatan berikutnya.

## Tim

**Kelompok 6 – Topik 2 Data Science**

Tambahkan nama anggota kelompok dan informasi kelas/program studi sesuai identitas tim sebelum mengumpulkan atau memublikasikan repository.
