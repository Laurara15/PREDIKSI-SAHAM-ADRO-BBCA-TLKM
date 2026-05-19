# 📈 Prediksi Harga Saham ADRO, BBCA, dan TLKM Menggunakan Deep Learning

> Implementasi model LSTM, GRU, dan Bi-LSTM untuk prediksi harga saham perusahaan terkemuka di Bursa Efek Indonesia (BEI).

-----

## 📌 Overview

Penelitian ini mengaplikasikan tiga algoritma *deep learning* berbasis Recurrent Neural Network (RNN) untuk memprediksi harga saham harian tiga emiten besar Indonesia:

|Emiten                      |Sektor               |
|----------------------------|---------------------|
|**ADRO** (Adaro Energy)     |Energi & Pertambangan|
|**BBCA** (Bank Central Asia)|Perbankan            |
|**TLKM** (Telkom Indonesia) |Telekomunikasi       |

Model dievaluasi menggunakan metrik **RMSE** dan **MAPE** untuk membandingkan performa prediksi antar algoritma.

-----

## 🎯 Tujuan Penelitian

1. Mengimplementasikan model LSTM, GRU, dan Bi-LSTM pada data saham Indonesia
1. Membandingkan performa ketiga model dalam memprediksi harga penutupan saham
1. Mengidentifikasi model terbaik untuk masing-masing emiten

-----

## 📚 Referensi Metode

Penelitian ini mengadaptasi metodologi dari jurnal internasional:

> Seabe, P.L.; Moutsinga, C.R.B.; Pindza, E. **Forecasting Cryptocurrency Prices Using LSTM, GRU, and Bi-Directional LSTM: A Deep Learning Approach.** *Fractal Fract.* 2023, 7, 203. https://doi.org/10.3390/fractalfract7020203

Perbedaan utama dengan jurnal acuan:

- Dataset: **Saham Indonesia (BEI)** vs. cryptocurrency (BTC, ETH, LTC)
- Emiten: ADRO, BBCA, TLKM
- Konteks pasar: Pasar modal Indonesia

-----

## 🗂️ Struktur Proyek

```
stock-prediction-ADRO-BBCA-TLKM/
│
├── PREDIKSI_SAHAM_ADRO_BBCA_TLKM.ipynb   # Notebook utama
├── ADRO.csv                                # Data historis saham ADRO
├── BBCA.csv                                # Data historis saham BBCA
├── TLKM.csv                                # Data historis saham TLKM
└── README.md
```

-----

## 🔬 Metodologi

### Preprocessing

- Pembersihan data dan penanganan missing values
- Normalisasi data menggunakan **MinMaxScaler** (range 0–1)
- Pembagian data: **80% training / 20% testing**
- Sliding window dengan *time step* = 60 hari

### Arsitektur Model

Ketiga model dibangun dengan konfigurasi:

- 3 layer deep learning (LSTM / GRU / Bi-LSTM)
- **Dropout** layer untuk mencegah overfitting
- Output layer: Dense(1) untuk prediksi harga
- Epochs: 100 | Batch size: 32
- Optimizer: Adam | Loss: MSE

### Evaluasi

|Metrik|Formula                                 |
|------|----------------------------------------|
|RMSE  |√(Σ(Actual - Predicted)² / n)           |
|MAPE  |(100/n) × Σ|Actual - Predicted| / Actual|

-----

## 🛠️ Tools & Libraries

|Library           |Kegunaan                     |
|------------------|-----------------------------|
|Python 3.x        |Bahasa pemrograman utama     |
|TensorFlow / Keras|Membangun model deep learning|
|Pandas            |Manipulasi data              |
|NumPy             |Komputasi numerik            |
|Scikit-learn      |Preprocessing & evaluasi     |
|Matplotlib        |Visualisasi data             |
|Seaborn           |Visualisasi statistik        |

-----

## 📊 Dataset

Data historis harga saham harian (kolom: Date, Open, High, Low, Close) diperoleh dari sumber publik untuk masing-masing emiten di BEI.

-----

## ▶️ Cara Menjalankan

1. Clone repository ini
   
   ```bash
   git clone https://github.com/Laurara15/stock-prediction-ADRO-BBCA-TLKM.git
   cd stock-prediction-ADRO-BBCA-TLKM
   ```
1. Install dependencies
   
   ```bash
   pip install tensorflow pandas numpy scikit-learn matplotlib seaborn
   ```
1. Pastikan file CSV (ADRO.csv, BBCA.csv, TLKM.csv) ada di folder yang sama
1. Jalankan notebook
   
   ```bash
   jupyter notebook PREDIKSI_SAHAM_ADRO_BBCA_TLKM.ipynb
   ```

Atau buka langsung di **Google Colab** untuk menjalankan tanpa instalasi lokal.

-----

## 💡 Kesimpulan

Berdasarkan hasil eksperimen, model **GRU** secara konsisten menghasilkan nilai RMSE dan MAPE terendah dibandingkan **LSTM dan Bi-LSTM**, sehingga menunjukkan performa prediksi yang lebih baik pada dataset saham Indonesia. Hal ini diduga karena GRU memiliki arsitektur yang lebih sederhana dan jumlah parameter yang lebih sedikit, sehingga lebih efektif dalam menangani data saham Indonesia yang cenderung volatil dan memiliki tingkat noise yang tinggi.

-----

## 👩‍💻 Author

**Laura Rizka Amanda**  
Data Analyst | Deep Learning | Python


-----

*Proyek ini merupakan bagian dari penelitian tesis dengan mengadaptasi metode deep learning dari jurnal internasional untuk konteks pasar saham Indonesia.*
