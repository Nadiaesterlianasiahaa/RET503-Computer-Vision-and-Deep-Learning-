# PJ1 RET503 – Praktikum Object Detection YOLO26n
# NIM 4222401001 - Nadia Esterliana Siahaan
## Computer Vision and Deep Learning

### Deskripsi

Repository ini berisi hasil pengerjaan Praktikum PJ1 mata kuliah Computer Vision and Deep Learning (RET503). Pada praktikum ini dilakukan percobaan deteksi objek menggunakan model YOLO26n dengan dataset yang telah disiapkan sendiri.

Dataset yang digunakan terdiri dari dua kelas objek, yaitu Blue Left Arrow dan Green Right Arrow. Proses praktikum dilakukan menggunakan Google Colab dengan bahasa pemrograman Python dan library Ultralytics.

Praktikum ini mengikuti tahapan yang ada pada panduan PJ1, mulai dari persiapan dataset, training model, tuning, evaluasi, sampai pengujian hasil deteksi.

## Dataset

Dataset yang digunakan memiliki dua kelas:

| Class ID | Class Name |
|---|---|
| 0 | Blue Left Arrow |
| 1 | Green Right Arrow |

Pembagian dataset:

| Dataset | Jumlah Gambar |
|---|---:|
| Train | 3.700 |
| Validation | 1.043 |
| Test | 544 |
| **Total** | **5.287** |

Dataset menggunakan format anotasi YOLO dengan file gambar dan label yang dipisahkan ke dalam folder masing-masing.

## Tools yang Digunakan

- Python
- Google Colab
- YOLO26n
- Ultralytics
- PyTorch
- Pandas
- NumPy
- Matplotlib

## Tahapan Praktikum

Pada praktikum ini dilakukan tiga percobaan training model.

### 1. E1 – Pretrained

Pada percobaan pertama, model YOLO26n dilatih menggunakan pretrained weights `yolo26n.pt`.

Konfigurasi:
- Epoch: 30
- Image Size: 416
- Batch Size: 16
- Seed: 0

### 2. E2 – Scratch

Pada percobaan kedua, model dilatih dari awal tanpa menggunakan pretrained weights. Model menggunakan konfigurasi `yolo26n.yaml`.

Konfigurasi:
- Epoch: 30
- Image Size: 416
- Batch Size: 16
- Seed: 0

### 3. E3 – Tuning

Pada percobaan ketiga, dilakukan tuning dengan menggunakan hasil model E1 sebagai bobot awal. Perubahan yang dilakukan adalah meningkatkan ukuran gambar dari 416 menjadi 640.

Konfigurasi:
- Epoch: 30
- Image Size: 640
- Batch Size: 16
- Seed: 0

## Evaluasi Model

Setelah proses training selesai, ketiga model dievaluasi untuk melihat hasil performanya.

Metrik yang digunakan:

- Precision
- Recall
- mAP50
- mAP50-95

Hasil evaluasi dari masing-masing percobaan dibandingkan untuk menentukan model yang memberikan hasil terbaik. Setelah itu, model terbaik diuji kembali menggunakan dataset test.

## Hasil Praktikum

Beberapa hasil yang diperoleh selama praktikum:

- Hasil training dari E1, E2, dan E3.
- Grafik training dan validation.
- Confusion matrix.
- Hasil evaluasi setiap model.
- Perbandingan performa ketiga eksperimen.
- Hasil deteksi objek menggunakan model terbaik.

Hasil lengkap dapat dilihat pada folder `hasil_praktik`.

## Struktur Folder

```text
PJ1_RET503/
│
├── dataset_yolo_v12/
│
├── hasil_praktik/
│   ├── E1_pretrained/
│   ├── E2_scratch/
│   ├── E3_tuning/
│   ├── prediksi/
│   ├── prediksi_semua/
│   ├── hasil_validasi.csv
│   ├── hasil_test.csv
│   └── hasil_praktik.txt
│
└── PJ1_RET503_YOLO26n.ipynb
```

## Referensi

1. [Ultralytics Documentation](https://docs.ultralytics.com/)
2. [YOLO26 Documentation](https://docs.ultralytics.com/models/yolo26/)

---

**Mata Kuliah:** Computer Vision and Deep Learning (RET503)  
**Praktikum:** PJ1 – Object Detection  
**Model:** YOLO26n  
**Platform:** Google Colab
