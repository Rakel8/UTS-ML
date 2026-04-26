# Ujian Tengah Semester - Klasifikasi Jeruk vs Anggur

![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8-orange?logo=scikitlearn&logoColor=white)

## Deskripsi Tugas
Proyek ini mengimplementasikan klasifikasi buah **orange** dan **grapefruit** menggunakan dataset:
https://www.kaggle.com/datasets/joshmcadams/oranges-vs-grapefruit

Model yang dibandingkan:
1. Decision Tree
2. Naive Bayes
3. Support Vector Machine (SVM)

---

## Tahapan CRISP-DM

Catatan:
- Tahap **1. Business Understanding** dan **6. Deployment** bersifat opsional untuk laporan ini.
- Fokus implementasi pada tahap **2 sampai 5**.

### 2. Data Understanding

#### 2.1 Pengumpulan Data
- Dataset diunduh dari Kaggle: oranges-vs-grapefruit.
- File yang digunakan: `data/citrus.csv`.

#### 2.2 Pemahaman Struktur Data
Dataset memiliki kolom:
- `name` (label kelas: orange / grapefruit)
- `diameter`
- `weight`
- `red`
- `green`
- `blue`

#### 2.3 Eksplorasi Awal
- Mengecek ukuran dataset (shape) dan nama kolom.
- Mengecek missing values.
- Mengecek data duplikat.
- Mengecek distribusi kelas target.

### 3. Data Preparation

#### 3.1 Pembersihan Data
- Menghapus data duplikat.
- Menghapus data kosong (jika ada).
- Memastikan kolom wajib tersedia.

#### 3.2 Pemilihan Fitur dan Target
- Fitur: `diameter`, `weight`, `red`, `green`, `blue`.
- Target: `name`.

#### 3.3 Transformasi Data
- Encoding target `name` menjadi numerik dengan `LabelEncoder`.

#### 3.4 Pembagian Data
- Data dibagi menjadi:
  - Train set: 80%
  - Test set: 20%
- Metode split: `train_test_split` dengan `stratify=y` agar proporsi kelas tetap seimbang.

### 4. Modeling

Model yang dilatih:
- **Decision Tree Classifier**
- **Gaussian Naive Bayes**
- **Support Vector Machine (RBF kernel)**

Semua model dilatih pada data train, lalu digunakan untuk prediksi data train dan data test.

### 5. Evaluation

#### 5.1 Metrik Evaluasi
Setiap model dievaluasi menggunakan:
- Train Accuracy
- Test Accuracy
- Precision (macro)
- Recall (macro)
- F1-score (macro)
- Confusion Matrix
- Classification Report
- Cross-validation accuracy (5-fold) pada data train

#### 5.2 Perbandingan Model
- Hasil tiap model dirangkum dalam tabel perbandingan.
- Model terbaik dipilih berdasarkan nilai **F1 Macro** tertinggi.

**Data splitting untuk evaluasi model:**
- Train set: **80%**
- Test set: **20%**
- Metode: `train_test_split(..., test_size=0.2, random_state=42, stratify=y)`

**Tabel hasil evaluasi model**

| Model | Train Accuracy | Test Accuracy | Precision (Macro) | Recall (Macro) | F1 (Macro) | CV Mean Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Decision Tree | 1.0000 | 0.9475 | 0.9476 | 0.9475 | 0.9475 | 0.9352 |
| SVM | 0.9358 | 0.9395 | 0.9396 | 0.9395 | 0.9395 | 0.9324 |
| Naive Bayes | 0.9206 | 0.9260 | 0.9261 | 0.9260 | 0.9260 | 0.9208 |

**Kesimpulan otomatis:** Berdasarkan nilai F1 Macro tertinggi pada tabel, model terbaik adalah **Decision Tree** (F1 Macro = **0.9475**).

Sumber nilai: file `results_comparison.csv`.

#### 5.3 Visualisasi
Visualisasi yang ditampilkan:
- Distribusi kelas buah
- Rata-rata fitur per kelas
- Heatmap korelasi fitur
- Perbandingan metrik antar model
- Confusion Matrix Tiap Model
- Gap Train-Test Accuracy per Model

Berikut hasil visualisasi:

**Distribusi kelas buah**

![Distribusi Kelas Buah](assets/distribusi_kelas_buah.png)

**Rata-rata fitur per kelas**

![Rata-rata Fitur per Kelas](assets/rata_rata_fitur_per_kelas.png)

**Korelasi antar fitur**

![Korelasi Antar Fitur](assets/korelasi_antar_fitur.png)

**Perbandingan metrik utama antar model**

![Perbandingan Metrik Utama Antar Model](assets/perbandingan_metrik_utama_antar_model.png)

**Confusion Matrix tiap model**

![Confusion Matrix Tiap Model](assets/confusion_matrix_tiap_model.png)

**Gap train-test accuracy per model**

![Gap Train-Test Accuracy per Model](assets/gap_train_test_acc_per_model.png)

---

## Implementasi Program

### Struktur Berkas
- `UTS_Orange_vs_Grapefruit.ipynb` : Notebook dengan alur CRISP-DM tahap 2-5.
- `models/` : Folder artefak hasil training (model `.joblib`, encoder, metadata, dan ringkasan metrik).
- `requirements.txt` : Daftar dependensi Python.
- `README.md` : Dokumentasi langkah-langkah.

### Cara Menjalankan
1. (Opsional) Buat virtual environment.
2. Install dependensi:

```bash
pip install -r requirements.txt
```

3. Jalankan notebook untuk eksperimen dan evaluasi model:

- Buka file `UTS_Orange_vs_Grapefruit.ipynb`.
- Jalankan sel dari atas ke bawah.

### Output Program
Notebook akan menampilkan:
- Metrik evaluasi untuk tiap model (termasuk train accuracy dan test accuracy).
- Confusion matrix dan classification report.
- Ringkasan perbandingan model.
- Model terbaik berdasarkan F1 Macro.
- File CSV hasil ringkasan evaluasi (`results_comparison.csv`).

Notebook juga akan menyimpan artefak model ke folder `models/`, meliputi:
- `decision_tree.joblib`
- `naive_bayes.joblib`
- `svm.joblib`
- `label_encoder.joblib`
- `metrics_summary.csv`
- `metadata.json`

