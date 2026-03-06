# Preprocessing Dataset: Pothole Object Detection

Repositori ini berisi file kode untuk proses preprocessing dan augmentasi dataset gambar jalan berlubang (Pothole Detection) menggunakan Python dan OpenCV.

## Deskripsi Proses
File `preprocessing_obj_detection.ipynb` melakukan langkah-langkah otomatis berikut pada data gambar mentah:
1. **Standarisasi:** Konversi warna ke RGB dan Resize ke 224x224 piksel.
2. **Normalisasi:** Scaling rentang nilai piksel menjadi 0-1 (dibagi 255.0).
3. **Augmentasi Data:**
   - Darken (Menurunkan kecerahan)
   - Brighten (Menaikkan kecerahan)
   - Horizontal Flip
   - Rotation (15 derajat)

Dataset awal berjumlah ~400 gambar dilipatgandakan menjadi ~2.000 gambar untuk mencegah *overfitting* pada saat proses *training* model Object Detection.

## Tautan
* Dataset Lengkap (Raw & Preprocessed) dapat diakses melalui: https://drive.google.com/drive/folders/12kgLo4DBnTt9Yz3-c0uUrMQXQdo9hQRJ?usp=drive_link