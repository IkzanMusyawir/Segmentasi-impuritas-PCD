# Segmentasi Impuritas Sarang Burung Walet (PCD)

Repositori ini berisi eksperimen **Pengolahan Citra Digital (PCD)** untuk membandingkan metode **Otsu Thresholding**, **Adaptive Gaussian Thresholding**, dan **K-Means Clustering** dengan variasi **operasi morfologi** dalam melakukan segmentasi area impuritas pada citra sarang burung walet.

- **Mata Kuliah:** Pengolahan Citra Digital (PCD)
- **Kelompok:** 9
- **Notebook Utama:** [`code/EKSPERIMEN FINAL.ipynb`](code/EKSPERIMEN%20FINAL.ipynb)

---

## Struktur Repositori

```text
.
├── .gitignore
├── README.md
├── requirements.txt
├── code/
│   └── EKSPERIMEN FINAL.ipynb
└── data/
    ├── annotations_latest/
    │   └── project-1-at-2026-11-17-23-53-0b31523e.json
    └── raw/
        └── *.jpg (30 citra sarang burung walet)
```

> **Catatan:** Folder `data/ground_truth/`, `data/roi/`, dan `result/` tidak disertakan di repositori karena akan dibuat secara otomatis saat notebook dijalankan.

---

## Deskripsi Dataset

- **Sumber Dataset:** Edible Bird Nest Dataset – Roboflow Universe
- **Jumlah Data:** 30 citra `.jpg` pada direktori `data/raw/`
- **Anotasi:** File JSON ekspor dari Label Studio pada `data/annotations_latest/project-1-at-2026-11-17-23-53-0b31523e.json` yang berisi koordinat poligon (persentase) untuk dua kelas label:
  - `IMPURITAS`: area kotoran/impuritas yang menjadi target **Ground Truth** (`*_gt.png`).
  - `ROI_SARANG`: area sarang burung walet yang menjadi **Region of Interest** (`*_roi.png`) sebagai batas wilayah evaluasi.
- **Pembagian Data (`train_test_split`, `random_state=42`):**
  - **Development:** 10 citra (digunakan untuk audit, pemeriksaan awal, dan pemilihan parameter `C` terbaik pada Adaptive Gaussian).
  - **Evaluation:** 20 citra (digunakan untuk evaluasi akhir seluruh konfigurasi).

---

## Metode dan Konfigurasi Eksperimen

1. **Preprocessing:**
   - Konversi citra BGR ke *grayscale* dan penghalusan dengan *Gaussian Blur* kernel `3×3`.
   - Evaluasi dibatasi pada area piksel di dalam mask `ROI_SARANG`.
2. **Metode Segmentasi:**
   - **K-Means Clustering:** `n_clusters=3`, `init="k-means++"`, `random_state=42`, `n_init=10` (klaster dengan intensitas terendah dipilih sebagai impuritas).
   - **Otsu Thresholding:** `cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU` dihitung pada piksel di dalam ROI.
   - **Adaptive Gaussian Thresholding:** `cv2.ADAPTIVE_THRESH_GAUSSIAN_C` dengan `THRESH_BINARY_INV`, `block_size=11`, serta pemilihan nilai `C ∈ {2, 3, 4, 5}` terbaik berdasarkan rata-rata *Dice* pada data *development*.
3. **Operasi Morfologi (`MORPH_ELLIPSE`):**
   - Tanpa morfologi (`none`), *Opening* (`opening`), dan *Closing* (`closing`) dengan ukuran kernel `2×2`, `3×3`, dan `5×5`.
   - Total **16 konfigurasi** (`C0`–`C15`) dievaluasi menggunakan metrik **IoU**, **Dice**, **Precision**, **Recall**, dan waktu pemrosesan (**time_ms**).

---

## Panduan Menjalankan Kode

### 1. Prasyarat
- Python **3.10** atau lebih baru
- `pip` dan Jupyter Notebook / JupyterLab / VS Code (dengan ekstensi Jupyter)

### 2. Clone Repositori
```bash
git clone https://github.com/IkzanMusyawir/Segmentasi-impuritas-PCD.git
cd Segmentasi-impuritas-PCD
```

### 3. Buat Virtual Environment (Opsional, Disarankan)
**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Instal Dependensi
```bash
python -m pip install -r requirements.txt
```

Dependensi utama yang tercantum di `requirements.txt`:
- `ipython`, `jupyter`
- `numpy`, `pandas`, `scipy`, `scikit-learn`
- `opencv-python`, `matplotlib`

### 5. Jalankan Notebook
1. Buka `code/EKSPERIMEN FINAL.ipynb` menggunakan Jupyter Notebook, JupyterLab, atau VS Code.
2. Pastikan *working directory* berada di dalam folder repositori (atau subfoldernya `code/`) karena notebook mencari folder `data/raw/` secara otomatis.
3. Jalankan seluruh sel secara berurutan (**Run All**).

---

## Keluaran yang Dihasilkan

Saat notebook selesai dijalankan, file berikut akan dibuat secara otomatis:
- `data/ground_truth/` — mask biner ground truth (`*_gt.png`) dari anotasi JSON.
- `data/roi/` — mask biner ROI sarang (`*_roi.png`) dari anotasi JSON.
- `result/` — hasil audit dataset, pembagian split, ringkasan tuning parameter, tabel metrik evaluasi per konfigurasi dan per citra (`.csv`), parameter eksperimen (`experiment_parameters.json`), serta folder `result/figures/` dan `result/predictions/`.
