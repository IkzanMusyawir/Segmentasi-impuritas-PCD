# Segmentasi Impuritas PCD

Notebook ini menjalankan eksperimen segmentasi citra untuk mendeteksi area
impuritas. Metode yang dibandingkan meliputi K-Means, Otsu, dan adaptive
thresholding, dengan evaluasi IoU, Dice, precision, dan recall.

## Isi repository

- `code/EKSPERIMEN FINAL.ipynb` - notebook eksperimen utama.
- `data/raw/` - 30 citra masukan.
- `data/annotations_latest/` - ekspor anotasi Label Studio dalam format JSON.
- `requirements.txt` - pustaka Python yang diperlukan.

Mask ground truth dan ROI dibuat dari JSON anotasi saat notebook dijalankan.
Hasil eksperimen disimpan ke folder `result/` dan tidak disertakan di repository.

## Menjalankan notebook

1. Gunakan Python 3.10 atau lebih baru.
2. Clone repository, lalu pindah ke folder repository.
3. Pasang dependensi:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Buka `code/EKSPERIMEN FINAL.ipynb` menggunakan Jupyter Notebook atau
   JupyterLab, lalu jalankan semua sel.

Notebook mencari folder proyek secara otomatis dari lokasi kerjanya. Jalankan
notebook dari dalam folder repository agar folder `data/` dapat ditemukan.

## Data dan keluaran

Notebook membaca citra dari `data/raw/` dan anotasi dari
`data/annotations_latest/`. Saat dijalankan, notebook membuat
`data/ground_truth/`, `data/roi/`, dan `result/` untuk mask serta keluaran
analisis.