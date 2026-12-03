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
| 1 | Sri Utami Desi Setyawati | K1D025068 | `@utami.ds` |
| 2 | Zahirah Putri Ramadhana | K1D025070 | `@zahirahputri` |
| 3 | Hanna Allyaardana | K1D025072 | `@hanna` |
| 4 | Nisrinaya Aprilla | K1D025074 | `@nisrinayaaprilla` |

**Kelompok:** H
**Kelas:** Statistika B

## 3. Pembagian Tugas dan Kontribusi

Setiap anggota memiliki minimal satu pekerjaan yang jelas, dan kontribusinya dapat ditelusuri melalui riwayat commit repositori ini.

### 3.1 Tahapan *Data Science Workflow*

| No | Tahapan | Penanggung Jawab | Bukti Kontribusi (link commit) |
|---|---|---|---|
| 1 | Perumusan Tujuan dan Pengumpulan Data | Utami | _(diisi setelah commit)_ |
| 2 | Penelaahan Data (*Data Understanding*) | Nanay | _(diisi setelah commit)_ |
| 3 | Validasi Data (*Data Validation*) | Zahira | _(diisi setelah commit)_ |
| 4 | Pembersihan Data (*Data Cleaning*) | Hanna | _(diisi setelah commit)_ |
| 5 | Penentuan Objek Data (*Feature Selection*) | Zahira | _(diisi setelah commit)_ |
| 6 | Mengonstruksi Data (*Feature Construction and Transformation*) | Hanna | _(diisi setelah commit)_ |
| 7 | Penentuan Label Data (*Target Label Definition*) | Utami | _(diisi setelah commit)_ |
| 8 | Pemodelan Data (*Modeling*) | Zahira | _(diisi setelah commit)_ |
| 9 | Evaluasi Pemodelan dan Proyek Data Science | Nanay | _(diisi setelah commit)_ |

### 3.2 Penyusunan Laporan

| Bagian Laporan | Penanggung Jawab | Bukti Kontribusi (link commit) |
|---|---|---|
| BAB I Pendahuluan | Hanna | _(diisi setelah commit)_ |
| BAB II Tinjauan Pustaka | Nanay | _(diisi setelah commit)_ |
| BAB III Metodologi Penelitian | Zahira | _(diisi setelah commit)_ |
| BAB IV Hasil dan Pembahasan | Utami | _(diisi setelah commit)_ |
| BAB V Kesimpulan dan Saran | Hanna | _(diisi setelah commit)_ |
| Daftar Pustaka | Nanay | _(diisi setelah commit)_ |
| Lampiran | Zahira | _(diisi setelah commit)_ |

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
├── <nama_notebook>.ipynb          # kode, output, visualisasi, evaluasi (MENYUSUL)
├── <Laporan_Proyek>.pdf           # laporan BAB I-V, Daftar Pustaka, Lampiran (MENYUSUL)
├── <Slide_Presentasi>.pdf         # maksimal 20 slide (PDF/PPTX) (MENYUSUL)
└── requirements.txt               # daftar library Python (MENYUSUL)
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
