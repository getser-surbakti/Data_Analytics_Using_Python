# Data Analytics Using Python

Proyek ini berisi analisis penjualan **Juli 2026** menggunakan Python, Pandas, dan Jupyter Notebook.  
Notebook utama: `main.ipynb`.

## 🎯 Tujuan
- Melakukan **Exploratory Data Analysis (EDA)** pada dataset penjualan.
- Mengidentifikasi **kategori produk dominan**.
- Menemukan **pelanggan premium/outlier**.
- Analisis kontribusi per **region**.
- Melakukan **RFM segmentation** untuk strategi marketing.

## 📂 Struktur Project

Data_Analytics_Using_Python/
│
├── main.ipynb                 # Notebook analisis lengkap
├── dashboard.ipynb (opsional) # Ringkasan insight & visualisasi
├── data/                      # Folder dataset (tidak di-push ke GitHub)
└── README.md                  # Dokumentasi project



## ⚙️ Tools & Library
- Python 3.x
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / VS Code + WSL

## 📊 Insight Utama
- **Revenue per Kategori**: Electronics mendominasi, diikuti Furniture & Stationery.
- **Pelanggan Premium**: Sari, Dewi, Fajar → kontribusi terbesar.
- **Region Analysis**: Semarang → Furniture, Yogyakarta → Stationery, Bandung & Bali → Premium.
- **RFM Segmentation**:
  - Champions → Budi, Citra, Dewi
  - Loyal → Hadi, Ika
  - Dormant → Andi, Gina

## 🚀 Cara Menjalankan
1. Clone repo:
   ```bash
   git clone git@github.com:getser-surbakti/Data_Analytics_Using_Python.git
2. Masuk folder project:

    ```bash
    cd Data_Analytics_Using_Python
3. Install dependencies:

    ```bash
    pip install -r requirements.txt
4. Jalankan notebook:

    ```bash
    jupyter notebook main.ipynb