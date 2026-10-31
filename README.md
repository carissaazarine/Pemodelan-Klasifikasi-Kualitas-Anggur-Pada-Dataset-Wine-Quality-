[README_wine_quality.md](https://github.com/user-attachments/files/34216645/README_wine_quality.md)
# Pemodelan Klasifikasi Kualitas Anggur (Wine Quality)

Proyek mata kuliah **Penambangan Data dan Analisis Bisnis**. Tujuannya membangun model klasifikasi untuk memprediksi kualitas anggur (skor `quality`) dari sifat kimianya, lalu memakai model terbaik untuk memprediksi data uji yang labelnya tidak diberikan.

## Dataset

| Berkas | Isi |
|---|---|
| `data_training.csv` | 857 observasi, 11 fitur kimia, kolom `quality` (target), dan `Id` |
| `data_testing.csv` | 286 observasi tanpa label `quality`, untuk diprediksi |

Fitur: fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol.

Temuan awal dari eksplorasi data:
- Tidak ada missing value.
- Kelas `quality` tidak seimbang: kelas 5 dan 6 mendominasi, sedangkan kelas 3, 4, dan 8 sangat sedikit.
- Skala antarfitur berbeda jauh, sehingga fitur distandarisasi.

## Alur Pengerjaan

1. **EDA**: struktur data, pengecekan missing value, statistik deskriptif, dan distribusi target.
2. **Preprocessing**: memisahkan fitur dan target, menghapus `Id`, standardisasi dengan `StandardScaler`, lalu membagi data 80:20 (stratified, `random_state=42`).
3. **Pemodelan tanpa SMOTE**: membandingkan Logistic Regression, KNN, Decision Tree, Random Forest, dan SVM.
4. **Pemodelan dengan SMOTE**: menangani ketidakseimbangan kelas dengan oversampling (`k_neighbors=2`), lalu membandingkan model yang sama.
5. **Evaluasi**: akurasi, confusion matrix, dan classification report.
6. **Prediksi data uji** dengan model terbaik, disimpan dalam format `Id, Quality`.

## Hasil

Akurasi pada data validasi (172 observasi):

| Model | Tanpa SMOTE | Dengan SMOTE |
|---|---|---|
| Logistic Regression | 0,6105 | 0,3895 |
| KNN | 0,4942 | 0,3256 |
| Decision Tree | 0,6047 | 0,5349 |
| **Random Forest** | **0,6279** | 0,6105 |
| SVM | 0,5988 | 0,4593 |

**Model akhir: Random Forest tanpa SMOTE** (akurasi 0,6279).

Catatan hasil:
- Model cukup baik pada kelas mayoritas: kelas 5 (recall 0,82, F1 0,74) dan kelas 6 (recall 0,57, F1 0,58).
- Kelas minoritas (3, 4, dan 8) masih sulit diprediksi karena datanya sangat sedikit. Macro F1 hanya sekitar 0,37.
- SMOTE sedikit membantu kelas 7 tetapi menurunkan akurasi keseluruhan, sehingga tidak dipilih.

## Teknologi

Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, imbalanced-learn. Dikerjakan di Google Colab.

## Struktur Repositori

```
├── Pemodelan Klasifikasi Kualitas Anggur pada Dataset Wine Quality.ipynb
├── data_training.csv
└── data_testing.csv
```
