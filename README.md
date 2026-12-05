# Prediksi Churn E-Commerce Bebas Kebocoran

Kode, notebook, dan hasil eksperimen untuk artikel:

> A. Setiawan dan A. Rahman, "Prediksi Churn E-Commerce Bebas Kebocoran: Optimasi Bayesian, Strategi Ketidakseimbangan Kelas, dan SHAP," *Journal of Applied Computer Science and Technology (JACOST)*, diajukan 2026.

Repositori ini memuat pipeline lengkap: audit duplikasi dan pengelompokan baris hampir-duplikat, pembagian data berkelompok (*stratified group split*), optimasi Bayesian (Optuna-TPE) untuk XGBoost, LightGBM, dan CatBoost pada empat strategi ketidakseimbangan kelas (tanpa penanganan, bobot kelas, SMOTE, SMOTE-ENN), *nested cross-validation* untuk penyetelan *threshold*, uji Friedman, Wilcoxon, dan Nadeau–Bengio, analisis sensitivitas lima protokol, serta interpretasi TreeSHAP.

## Data

Dataset tidak disertakan dalam repositori ini. Unduh **E-commerce Customer Churn Analysis and Prediction** dari Kaggle:
https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction

Simpan berkas `E Commerce Dataset.xlsx` di folder `data/`.

## Cara menjalankan

### Google Colab (paling mudah)
1. Buka `notebooks/pipeline_revisi_colab.ipynb` di Colab.
2. Unggah `E Commerce Dataset.xlsx` ke `/content/`.
3. Pilih **Runtime → Restart session → Run all**. Perkiraan waktu sekitar 50 menit di CPU.

### Lokal
```bash
pip install -r requirements.txt

# Run utama (protokol berkelompok d = 2)
MAX_DIFF=2 OUT_DIR=results/utama_d2 CHURN_DATA="data/E Commerce Dataset.xlsx" python src/pipeline_v5.py

# Analisis sensitivitas (naif, d = 0, 1, 2, 3)
MODE=sensitivity TUNED_JSON=results/utama_d2/tahap2_best_params.json \
  OUT_DIR=results/sensitivitas CHURN_DATA="data/E Commerce Dataset.xlsx" python src/pipeline_v5.py

# Gambar naskah
python src/make_fig_framework.py
python src/make_figs.py
```

## Struktur repositori

| Folder / berkas | Isi |
| --- | --- |
| `src/pipeline_v5.py` | Pipeline utama dan mode analisis sensitivitas |
| `src/make_figs.py`, `src/make_fig_framework.py` | Pembuat gambar naskah |
| `notebooks/pipeline_revisi_colab.ipynb` | Notebook Colab yang menjalankan seluruh eksperimen |
| `results/utama_d2/` | Hasil run utama: baseline, parameter terbaik, riwayat Optuna, *nested* CV, uji statistik, evaluasi data uji, SHAP |
| `results/sensitivitas/` | Hasil analisis sensitivitas lima protokol |
| `results/log_*.txt` | Log lengkap eksekusi |
| `figures/` | Gambar naskah (300 dpi) |

## Lingkungan eksperimen

Python 3.13, scikit-learn 1.9.1, imbalanced-learn 0.14.2, XGBoost 3.4.1, LightGBM 4.7.0, CatBoost 1.2.10, Optuna 5.1.0, SHAP 0.54.1; 2 vCPU, memori 7 GB; *seed* 42. Versi pustaka yang berbeda dapat menggeser hasil pada digit ketiga.

## Sitasi

Jika memakai kode ini, mohon sitasi artikel di atas atau berkas `CITATION.cff`.

## Lisensi

Kode dirilis di bawah lisensi MIT (lihat `LICENSE`). Dataset tunduk pada ketentuan pemiliknya di Kaggle.
