# Dashboard Prediksi Risiko Kebangkrutan Perusahaan (Gradio)

Proyek akhir mata kuliah **Lab Fintech** — S1 Bisnis Digital, FEB Universitas Diponegoro.
Penulis: Rafi Favian Hendri (NIM 12010223140011).

Dashboard interaktif berbasis **Gradio** yang memprediksi risiko kebangkrutan perusahaan dari 10 rasio keuangan memakai **Logistic Regression**.

## Isi dashboard
1. **Prediksi Satu Perusahaan** – slider rasio, memuat perusahaan nyata dari dataset, faktor pendorong risiko.
2. **Prediksi Banyak Perusahaan (CSV)** – unggah CSV, hasil dapat diunduh.
3. **Kinerja Model** – metrik, confusion matrix, kurva ROC, koefisien, heatmap korelasi.

## Data
Taiwanese Bankruptcy Prediction (UCI / Kaggle "Company Bankruptcy Prediction"), 6.819 perusahaan, 220 bangkrut. Lisensi CC BY 4.0. DOI: 10.24432/C5004D.

## Cara menjalankan
**Google Colab:** buka `dashboard_kebangkrutan_gradio.ipynb`, unggah `data.csv` ke folder yang sama, lalu *Runtime → Run all*.
**Lokal:** `pip install -r requirements.txt`, buka notebook dengan Jupyter dan jalankan semua sel.

## Hasil singkat (data uji 1.364 perusahaan)
ROC-AUC 0,9166; ambang 0,5: akurasi 0,8746, precision 0,1809, recall 0,8182.

Laporan lengkap: folder `laporan/`.
