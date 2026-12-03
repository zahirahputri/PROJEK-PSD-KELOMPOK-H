# Klasifikasi Kebakaran Hutan di Aljazair (Algerian Forest Fires)

Klasifikasi biner untuk memprediksi apakah pada suatu hari terjadi kebakaran hutan (`fire`) atau tidak (`not fire`)
berdasarkan data cuaca dan indeks kebakaran hutan.

## 1. Deskripsi Singkat Proyek

Kebakaran hutan merugikan lingkungan dan ekonomi, sehingga deteksi dini berdasarkan kondisi cuaca sangat berguna.
Proyek ini menerapkan tahapan dasar *data science workflow*: perumusan masalah, eksplorasi data, validasi dan pembersihan data,
pemilihan dan transformasi fitur, pemodelan, evaluasi, serta interpretasi hasil.

**Dataset:** Algerian Forest Fires Dataset (UCI Machine Learning Repository)

- Sumber: https://archive.ics.uci.edu/dataset/547/algerian+forest+fires+dataset
- Periode data: Juni sampai September 2012
- Wilayah: Bejaia (timur laut Aljazair) dan Sidi-Bel Abbes (barat laut Aljazair)
- Jumlah observasi: 244 baris (122 per wilayah)
- Jumlah variabel: 14 kolom (13 fitur + 1 target)
- Data setelah pembersihan: 244 baris, 12 kolom (10 fitur numerik, `Region`, dan `Classes`)

**Variabel target (`Classes`):**

- `fire` = kode 1 (kelas positif): terjadi kebakaran hutan pada hari tersebut
- `not fire` = kode 0 (kelas negatif): tidak terjadi kebakaran hutan pada hari tersebut

**Data dictionary:**

| Variabel | Keterangan |
|---|---|
| `day`, `month`, `year` | Tanggal pengamatan (tidak digunakan sebagai fitur) |
| `Temperature` | Suhu maksimum pada tengah hari (°C) |
| `RH` | Kelembapan relatif (%) |
| `Ws` | Kecepatan angin (km/jam) |
| `Rain` | Curah hujan total dalam sehari (mm) |
| `FFMC` | Fine Fuel Moisture Code (indeks FWI System) |
| `DMC` | Duff Moisture Code (indeks FWI System) |
| `DC` | Drought Code (indeks FWI System) |
| `ISI` | Initial Spread Index (indeks FWI System) |
| `BUI` | Buildup Index (indeks FWI System) |
| `FWI` | Fire Weather Index (indeks FWI System) |
| `Region` | Wilayah pengamatan (`Bejaia` atau `Sidi-Bel Abbes`), dibentuk dari dua blok data pada berkas asli |
| `Classes` | Target, berisi `fire` atau `not fire` |

**Algoritma yang dibandingkan:** (sementara)

1. Logistic Regression
2. Decision Tree

## 2. Anggota Kelompok

| No | Nama | NIM | GitHub |
|---|---|---|---|
| 1 | Sri Utami Desi Setyawati | K1D025068 | `@sriutamids` |
| 2 | Zahirah Putri Ramadhana | K1D025070 | `@zahirahputri` |
| 3 | Hanna Allyaardana | K1D025072 | `@hanna072` |
| 4 | Nisrinaya Aprilla | K1D025074 | `@nisrinayaaprilla` |

**Kelompok:** H
**Kelas:** Statistika B

## 3. Pembagian Tugas dan Kontribusi

Setiap anggota memiliki minimal satu pekerjaan yang jelas, dan kontribusinya dapat ditelusuri melalui riwayat commit repositori ini.

### 3.1 Tahapan *Data Science Workflow*

| No | Tahapan | Penanggung Jawab | Bukti Kontribusi (link commit) |
|---|---|---|---|
| 1 | Perumusan Tujuan dan Pengumpulan Data | Utami | _https://colab.research.google.com/drive/1RCNRC-N31l2ii7_k59eTqoRHr2maXHhz?usp=sharing_ |
| 2 | Penelaahan Data (*Data Understanding*) | Nanay | _https://colab.research.google.com/drive/1lP1jJ7z7rfjx0Lkqrzb8VK4yP-4HxVr0?usp=sharing_ |
| 3 | Validasi Data (*Data Validation*) | Zahira | _https://colab.research.google.com/github/zahirahputri/PROJEK-PSD-KELOMPOK-H/blob/main/3.%20VALIDITAS_DATA.ipynb_ |
| 4 | Pembersihan Data (*Data Cleaning*) | Hanna | _https://colab.research.google.com/drive/10tnzRVd_Lj7jCsYcncg8NCDpRtrqj5ki?usp=sharing_ |
| 5 | Penentuan Objek Data (*Feature Selection*) | Zahira | _https://colab.research.google.com/drive/10leWQghq-H1zYKaXhGDl4I6GGQcZIMBv?usp=sharing_ |
| 6 | Mengonstruksi Data (*Feature Construction and Transformation*) | Hanna | _https://colab.research.google.com/drive/1bg0_mWTVe3G5TAJXMY-CepULSO_J5OXJ?usp=sharing_ |
| 7 | Penentuan Label Data (*Target Label Definition*) | Utami | _https://colab.research.google.com/drive/1F5lDmorhThvUz6L-uR5HkOGHJ1jbPwxK?usp=sharing_ |
| 8 | Pemodelan Data (*Modeling*) | Zahira | _https://colab.research.google.com/drive/1WizLKB6loXXJl-8z0G3ubWf0fasvUVVJ?usp=sharing_ |
| 9 | Evaluasi Pemodelan dan Proyek Data Science | Nanay | _https://colab.research.google.com/drive/1QO_eGPrqeMm1SxqRezmlxdmdKUaa8Do9?usp=sharing_ |

### 3.2 Penyusunan Laporan

| Bagian Laporan | Penanggung Jawab | Bukti Kontribusi (link commit) |
|---|---|---|
| BAB I Pendahuluan | Hanna | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |
| BAB II Tinjauan Pustaka | Nanay | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |
| BAB III Metodologi Penelitian | Zahira | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |
| BAB IV Hasil dan Pembahasan | Utami | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |
| BAB V Kesimpulan dan Saran | Hanna | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |
| Daftar Pustaka | Nanay | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |
| Lampiran | Zahira | _https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU_ |

### 3.3 Ringkasan Beban Kerja

| Anggota | Tahapan Workflow | Bagian Laporan |
|---|---|---|
| Utami | 1, 7 | BAB IV |
| Nanay | 2, 9 | BAB II, Daftar Pustaka |
| Zahira | 3, 5, 8 | BAB III, Lampiran |
| Hanna | 4, 6 | BAB I, BAB V |

## 4. Struktur Repositori

```
PROJEK-PSD-KELOMPOK-H/
├── README.md
├── Algerian_forest_fires_dataset_UPDATE.csv
├── https://colab.research.google.com/drive/1QO_eGPrqeMm1SxqRezmlxdmdKUaa8Do9?usp=sharing          # kode, output, visualisasi, evaluasi (MENYUSUL)
├── https://1drv.ms/w/c/394D9802789CF7C5/IQDDLLQyNqPuQ5gTAhiOXm7DAUH8MFYrdkFq3M_mTNbgpXU           # laporan BAB I-V, Daftar Pustaka, Lampiran (MENYUSUL)       
└── https://canva.link/1zgknpdu2tdfowp
```

## 5. Petunjuk Menjalankan Notebook

Langkah (Google Colab):

1. Unggah notebook ke Colab (**File > Upload notebook**).
2. Unggah file `Algerian_forest_fires_dataset_UPDATE.csv` ke sesi Colab, atau sesuaikan path pada sel pembacaan data.
3. Jalankan **Runtime > Run all**.

## 6. Penggunaan AI

Penggunaan AI sebagai alat bantu didokumentasikan pada **Lampiran 2** laporan (aplikasi, tujuan, prompt, tautan percakapan, bentuk modifikasi, dan halaman penerapan).

## 7. Sumber Data dan Referensi

Abid, F., & Izeboudjen, N. (2020). *Predicting Forest Fire in Algeria Using Data Mining Techniques: Case Study of the Decision Tech Algorithm.*
Dataset: Algerian Forest Fires Dataset, UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/547/algerian+forest+fires+dataset
