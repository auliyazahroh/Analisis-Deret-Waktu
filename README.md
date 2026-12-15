# Evaluasi Performa Model SARIMA vs Tree-Based Machine Learning (XGBoost) pada Prediksi Ketersediaan Rantai Pasok Hasil Panen Urban Farming Surabaya

Repositori ini berisi dataset, kode analisis, buku catatan (*notebook*), serta hasil evaluasi untuk **Proyek Akhir Mata Kuliah Analisis Deret Waktu**. Penelitian ini membandingkan kinerja model deret waktu statistik **SARIMA(1,1,1)(1,1,1)₇** dan model *tree-based machine learning* **XGBoost** terhadap patokan ***Seasonal Naive*** (m = 7) dalam meramalkan ketersediaan pasokan panen harian *urban farming* Pasar Tani Surabaya.

## Struktur Repositori

```text

├── README.md
├── Rancangan_Keberlanjutan_Rantai_Pasok_Pasar_Tani.xlsx   # Dataset sumber (BRIDA Kota Surabaya)
├── analisis_sarima_vs_xgboost_urban_farming.ipynb         # Notebook analisis (Jupyter / Google Colab)
├── hasil_evaluasi_model.csv                               # Output tabel metrik MAE, RMSE, dan MASE
├── grafik_1_data_aktual.png                               # Grafik deret waktu aktual (300 DPI)
├── grafik_2_aktual_vs_prediksi.png                        # Grafik aktual vs prediksi pada periode uji (300 DPI)
└── poster_adw.pdf                                         # Poster ilmiah A1 portrait (594 × 841 mm)
```

## Ringkasan Dataset

- **Sumber Data:** Rancangan Keberlanjutan Rantai Pasok Pasar Tani (*Sheet* `4_Jadwal_Tanam_Panen`) – BRIDA Kota Surabaya.
- **Periode:** 26 Agustus 2026 – 27 Januari 2028.
- **Frekuensi & Jumlah Data:** Harian (*daily*), 520 pengamatan tanpa nilai hilang.
- **Satuan Target:** Agregasi harian `Unit/Kg/Ikat` berdasarkan kolom `Target Panen Harian` dan `Tanggal Mulai Panen`.
- **Statistik Utama:** Rata-rata `306,72`; standar deviasi `590,11`; median `10,00`; rentang `0,00 – 2.456,00`; sebanyak `250 hari (48,1%)` bernilai nol.
- **Stasioneritas:** Uji ADF (p = 0,9146) dan uji KPSS (p = 0,0329) mengonfirmasi data bersifat non-stasioner.

## Rancangan Eksperimen

1. **Penyiapan Data:** Ekstraksi angka pertama pada `Target Panen Harian`, agregasi harian per `Tanggal Mulai Panen`, serta pengisian tanggal tanpa jadwal panen dengan `0`.
2. **Pemisahan Kronologis (80:20 tanpa pengacakan):**
   - **Data Latih:** 416 hari (`26 Agustus 2026 – 15 Oktober 2027`)
   - **Data Uji:** 104 hari (`16 Oktober 2027 – 27 Januari 2028`)
3. **Model yang Dibandingkan:**
   - **Seasonal Naive (m = 7):** Mengulang pola 7 hari terakhir data latih sebagai tolok ukur musiman.
   - **SARIMA(1,1,1)(1,1,1)₇:** Peramalan langsung (*direct multi-step*) pada horizon 104 hari.
   - **XGBoost:** Menggunakan fitur lag (`lag_1`, `lag_7`, `lag_14`) dan peubah kalender (`day_of_week`, `day_of_month`, `month`, `is_weekend`, `time_idx`) dengan strategi peramalan **rekursif** tanpa kebocoran data uji.
4. **Metrik Evaluasi:** MAE, RMSE, dan MASE (menggunakan kesalahan naif musiman m = 7 pada data latih sebagai penyebut).

## Cara Menjalankan

### 1. Melalui Python Lokal

Pastikan Python 3.9+ telah terpasang, lalu jalankan:

```bash
pip install pandas numpy openpyxl matplotlib statsmodels xgboost
python analisis_sarima_vs_xgboost_urban_farming.py
```

### 2. Melalui Google Colab

1. Unggah `analisis_sarima_vs_xgboost_urban_farming.ipynb` dan `Rancangan_Keberlanjutan_Rantai_Pasok_Pasar_Tani.xlsx` ke sesi Google Colab.
2. Jalankan seluruh sel secara berurutan (*Runtime → Run all*).
3. Output berupa `hasil_evaluasi_model.csv`, `grafik_1_data_aktual.png`, dan `grafik_2_aktual_vs_prediksi.png` akan tersimpan otomatis di direktori kerja.

## Ringkasan Hasil Evaluasi (Periode Uji 104 Hari)

| Model | MAE (Unit/Kg/Ikat) ↓ | RMSE (Unit/Kg/Ikat) ↓ | MASE ↓ |
| :--- | :---: | :---: | :---: |
| Seasonal Naive (m = 7) | 311,81 | 625,95 | 0,47 |
| **SARIMA(1,1,1)(1,1,1)₇** | **122,89** | **337,05** | **0,18** |
| XGBoost (Rekursif) | 174,12 | 383,02 | 0,26 |

Pada periode uji 16 Oktober 2027 – 27 Januari 2028, **SARIMA(1,1,1)(1,1,1)₇** menghasilkan kesalahan peramalan terkecil pada seluruh metrik evaluasi. Hasil ini hanya berlaku pada dataset, pembagian periode uji, dan rancangan eksperimen ini, serta tidak dapat digeneralisasi untuk seluruh kasus deret waktu.

## Daftar Pustaka

- BRIDA Kota Surabaya. (2026). *Rancangan Keberlanjutan Rantai Pasok Pasar Tani (Jadwal Tanam Panen)*. Badan Riset dan Inovasi Daerah Kota Surabaya.
- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (edisi ke-5). John Wiley & Sons.
- Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 785–794. https://doi.org/10.1145/2939672.2939785
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (edisi ke-3). OTexts. https://otexts.com/fpp3/
- Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting*, 22(4), 679–688. https://doi.org/10.1016/j.ijforecast.2006.03.001
