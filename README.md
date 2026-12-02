<div align="center">

# 🌧️ Pengembangan Fungsi dan Kelas S3 pada R

## Untuk Validasi dan Analisis Data Curah Hujan Harian Tahun 2019

<img src="https://img.shields.io/badge/Tugas-Besar-Komputasi%20Statistika-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/BAHASA-R-276DC3?style=for-the-badge&logo=r&logoColor=white" />
<img src="https://img.shields.io/badge/PARADIGMA-Kelas%20S3-7957D5?style=for-the-badge" />
<img src="https://img.shields.io/badge/DATA-365%20Hari-00A98F?style=for-the-badge" />
<img src="https://img.shields.io/badge/STASIUN-2%20Lokasi-FF7A00?style=for-the-badge" />
<img src="https://img.shields.io/badge/KELOMPOK-7-success?style=for-the-badge" />

<br>

**Pengembangan Pemrograman Fungsi R**

**Studi Kasus:** Stasiun Meteorologi Radin Inten II & Stasiun Klimatologi Palembang

</div>

---

## 📌 Deskripsi Singkat

Repository ini berisi implementasi **Tugas Besar Komputasi Statistika Kelompok 7**. Program dikembangkan dalam bahasa R untuk:

| | Fitur |
|:---:|---|
| 🧩 | Memvalidasi data saat objek dibuat |
| 🧹 | Mengubah kode khusus `8888` dan `9999` menjadi `NA` |
| 🏷️ | Menyediakan status harian untuk setiap observasi |
| 📊 | Melakukan ringkasan dan analisis curah hujan |
| 📈 | Membuat visualisasi kualitas dan curah hujan |
| 🧪 | Menguji validasi konstruktor serta keterbatasan kelas S3 |

---

## 👥 Tim Penyusun

<div align="center">

### Kelompok 7 — RC

</div>

| No. | Nama | NIM |
|---:|---|---:|
| 1 | Hani Qurota Aini | 124450020 |
| 2 | Andra Ilham Bintang | 124450060 |
| 3 | Saskia Nova Magdalena | 124450074 |
| 4 | Rozak Ramdani | 124450100 |

<br>

<table align="center">
  <tr>
    <td align="center">🎓<br><b>Dosen Pengampu</b><br>Mika Alvionita S.<br>Linda Rassiyanti<br>Yustida Bellini<br>Yoga Aji Sukma</td>
  </tr>
</table>

---

## 📚 Daftar Isi

- [📖 Latar Belakang](#-latar-belakang)
- [❓ Rumusan Masalah](#-rumusan-masalah)
- [🎯 Tujuan](#-tujuan)
- [🗂️ Sumber dan Struktur Data](#️-sumber-dan-struktur-data)
- [🛠️ Implementasi](#️-implementasi)
- [📊 Hasil Utama](#-hasil-utama)
- [🖼️ Visualisasi](#️-visualisasi)
- [🚀 Cara Menjalankan](#-cara-menjalankan)
- [🧪 Uji Validasi](#-uji-validasi)
- [⚠️ Keterbatasan](#️-keterbatasan)
- [✅ Kesimpulan](#-kesimpulan)

---

## 📖 Latar Belakang

Data curah hujan harian berisi berbagai kondisi pengamatan, seperti nilai kosong dan kode khusus:

| Simbol | Arti |
|:---:|---|
| `8888` | ❌ Data tidak terukur |
| `9999` | 🚫 Tidak ada data atau tidak dilakukan pengukuran |
| `NA` | ◻️ Sel kosong |
| Angka numerik | 💧 Curah hujan harian dalam milimeter |

> ⚠️ Jika kode `8888` diperlakukan sebagai angka biasa, hasil statistik akan menjadi tidak realistis.

<div align="center">

| Sebelum Dibersihkan | Setelah Dibersihkan |
|:---:|:---:|
| **800,7 mm/hari** | **7,25 mm/hari** |

</div>

Dataset mencakup **365 hari**, tetapi kedua stasiun memiliki periode pengamatan yang berbeda:

- 🟦 **Radin Inten II:** Januari 2019
- 🟩 **Palembang:** Februari—Desember 2019

Karena periode keduanya tidak tumpang tindih, curah hujan antarstasiun tidak dibandingkan secara langsung.

---

## ❓ Rumusan Masalah

<table>
  <tr>
    <td align="center"><b>1️⃣</b></td>
    <td>Bagaimana merancang fungsi dan kelas S3 untuk memvalidasi data curah hujan harian?</td>
  </tr>
  <tr>
    <td align="center"><b>2️⃣</b></td>
    <td>Bagaimana mengidentifikasi kualitas data pada kedua stasiun?</td>
  </tr>
  <tr>
    <td align="center"><b>3️⃣</b></td>
    <td>Bagaimana menyediakan ringkasan, analisis, dan grafik melalui fungsi generik?</td>
  </tr>
  <tr>
    <td align="center"><b>4️⃣</b></td>
    <td>Apa keterbatasan mekanisme validasi pada kelas S3?</td>
  </tr>
</table>

---

## 🎯 Tujuan

- [x] Merancang konstruktor kelas S3 yang memvalidasi data saat objek dibuat
- [x] Mengubah kode khusus menjadi nilai hilang
- [x] Mencatat status setiap hari
- [x] Mengidentifikasi kualitas data kedua stasiun
- [x] Membuat fungsi generik untuk ringkasan dan visualisasi
- [x] Menguji validasi konstruktor serta keterbatasan kelas S3

---

## 🗂️ Sumber dan Struktur Data

**Sumber Data**

> **Mendeley Data — Dataset of Daily Rainfall over Four Provinces of Southern Sumatra in 2019**

Repository menyimpan dua belas berkas CSV pada folder [`data/`](data).

### Ringkasan Dataset

| Stasiun | WMO | Hari | Valid | Tidak Terukur (`8888`) | Kosong |
|---|---:|---:|---:|---:|---:|
| Stasiun Klimatologi Palembang | 96223 | 334 | 265 | 26 | 43 |
| Stasiun Meteorologi Radin Inten II | 96295 | 31 | 20 | 6 | 5 |
| **TOTAL** |  | **365** | **285** | **32** | **48** |

<div align="center">

### 🟦 Data Valid: 285 Hari — 78,1%

`9999` tidak ditemukan dalam dataset.

</div>

### Struktur Repository

```text
📦 Komputasi-Statistika_RC_7_2026
┣ 📁 PPT/
┃ ┗ 📄 PPT Komstat Tubes .pdf
┣ 📁 R/
┃ ┗ 📜 Kode TuBes KomStat.Rmd
┣ 📁 Video/
┃ ┗ 🎬 Video Tubes.mp4
┣ 📁 data/
┃ ┗ 📊 laporan_iklim_harian (25-36) 1-12.csv
┗ 📘 README.md
```

---

## 🛠️ Implementasi

Implementasi utama terdapat pada [`R/Kode TuBes KomStat.Rmd`](R/Kode%20TuBes%20KomStat.Rmd).

<div align="center">

```mermaid
flowchart LR
    A[365 Data Harian] --> B[Pisah berdasarkan ID WMO]
    B --> C[Konstruktor buat_hujan]
    C --> D[Validasi & Pembersihan]
    D --> E[Objek S3 hujan]
    E --> F[Fungsi Analisis]
    E --> G[Visualisasi]
```

</div>

### 1. Fungsi Dasar

| Fungsi | Fungsi Utama |
|---|---|
| `klasifikasi_status()` | Mengubah nilai mentah menjadi kategori status |
| `bersihkan_kode()` | Mengubah kode khusus menjadi `NA` |
| `deteksi_iqr()` | Mendeteksi pencilan menggunakan aturan IQR Tukey |

### 2. Konstruktor dan Validasi

`buat_hujan()` memeriksa:

- [x] Panjang semua vektor sama
- [x] Tanggal bertipe `Date`
- [x] Tidak ada tanggal `NA`, ganda, atau meloncat
- [x] Nilai `rr` bertipe numerik
- [x] Tidak ada curah hujan negatif
- [x] Satu objek hanya memuat satu stasiun
- [x] Kombinasi ID dan nama stasiun konsisten

Objek yang berhasil dibuat disimpan sebagai:

```r
class(obj) <- "hujan"
```

### 3. Fungsi Generik S3

| Fungsi | Hasil |
|---|---|
| `print.hujan` | Ringkasan objek stasiun |
| `laporan_kualitas()` | Jumlah hari menurut status per bulan |
| `ringkasan_bulanan()` | Hari valid, total hujan, rata-rata, dan kelengkapan |
| `hari_hujan()` | Jumlah hari hujan berdasarkan batas minimum |
| `hari_ekstrem()` | Pencilan pada hari hujan menggunakan IQR |
| `hari_kering_beruntun()` | Deret hari kering terpanjang |
| `plot.hujan` | Grafik curah hujan harian |
| `plot_kualitas()` | Grafik kualitas data |
| `plot_bulanan()` | Grafik total hujan bulanan |

---

## 📊 Hasil Utama

### 🔍 Kualitas Data

<table>
  <tr>
    <td align="center"><b>Palembang</b><br><br>265/334<br><h2>79,3%</h2>Data Valid</td>
    <td align="center"><b>Radin Inten II</b><br><br>20/31<br><h2>64,5%</h2>Data Valid</td>
  </tr>
</table>

- 🔴 Bulan paling bolong di Palembang: **Oktober — 67,7% data tidak valid**
- 🟡 Data Radin Inten II hanya tersedia pada **Januari**
- ⚖️ Perbandingan dilakukan hanya pada kualitas data, bukan curah hujan

### 🌧️ Analisis Curah Hujan Palembang

| Indikator | Hasil |
|---|---:|
| Hari hujan `>= 1 mm` | **104 hari** |
| Hari hujan `>= 5 mm` | Dapat diatur melalui argumen |
| Maksimum harian | **80,5 mm pada 27 Maret** |
| Hari ekstrem menurut IQR | **7 hari** |
| Total bulanan tertinggi | **485,2 mm pada Maret** |
| Total bulanan terendah | **0,5 mm pada Agustus** |
| Deret hari kering terpanjang | **9 hari — 12–20 September** |

> 💡 IQR dihitung hanya pada hari hujan. Banyaknya nilai 0 mm akan membuat batas atas IQR terlalu rendah jika seluruh hari digunakan.

---

## 🖼️ Visualisasi

Program dapat menghasilkan grafik berikut:

<div align="center">

| 📊 Kualitas Bulanan | 📈 Curah Hujan Harian |
|:---:|:---:|
| Grafik batang bertumpuk status harian | Pola hujan harian beserta data tidak valid |
| **📅 Total Bulanan** | **🥧 Komposisi Status** |
| Total hujan dengan penanda bulan kurang lengkap | Persentase status seluruh data |

</div>

Kode RMD juga menyediakan `simpan_png()` untuk menyimpan hasil ke folder:

```text
R/gambar_poster/
```

<details>
<summary><b>Daftar gambar yang dapat disimpan</b></summary>

- `1_dampak_kode8888.png`
- `2_komposisi_data.png`
- `3_kualitas_data_palembang.png`
- `4_curah_hujan_harian_palembang.png`
- `5_total_bulanan_palembang.png`
- `6_curah_hujan_harian_radininten.png`

</details>

---

## 🚀 Cara Menjalankan

### Prasyarat

<div align="center">

<img src="https://img.shields.io/badge/R-Language-276DC3?style=flat-square&logo=r&logoColor=white" />
<img src="https://img.shields.io/badge/RStudio-Recommended-75AADB?style=flat-square&logo=rstudio&logoColor=white" />
<img src="https://img.shields.io/badge/Dependencies-Minimal-green?style=flat-square" />

</div>

1. Kloning atau unduh repository.
2. Buka `R/Kode TuBes KomStat.Rmd` menggunakan RStudio.
3. Jadikan folder repository sebagai working directory.
4. Jalankan seluruh chunk atau pilih **Knit** untuk menghasilkan HTML.

```r
setwd("path/to/Komputasi-Statistika_RC_7_2026")
```

```r
rmarkdown::render("R/Kode TuBes KomStat.Rmd")
```

<details>
<summary><b>Masalah <i>figure margins too large</i></b></summary>

Perbesar panel **Plots** pada RStudio atau gunakan fungsi penyimpanan PNG yang tersedia di akhir RMD.

</details>

---

## 🧪 Uji Validasi

Bagian uji validasi memeriksa apakah konstruktor menolak data yang salah:

| Kasus Uji | Hasil |
|---|:---:|
| Kontrol berisi kode `8888` | ✅ Lolos |
| Curah hujan negatif | ❌ Ditolak |
| Nilai `rr` bukan angka | ❌ Ditolak |
| Tanggal ganda | ❌ Ditolak |
| Tanggal tidak berurutan | ❌ Ditolak |
| Tanggal loncat | ❌ Ditolak |
| Panjang vektor berbeda | ❌ Ditolak |
| Dua stasiun digabung | ❌ Ditolak |
| ID dan nama stasiun tidak konsisten | ❌ Ditolak |

---

## ⚠️ Keterbatasan

<details open>
<summary><b>1. Validasi hanya berlaku saat objek dibuat</b></summary>

Setelah objek S3 terbentuk, elemennya masih dapat diubah langsung:

```r
obj$rr[1] <- -5
```

Kelas S3 dasar tidak memiliki pengaman otomatis terhadap perubahan tersebut.

</details>

<details>
<summary><b>2. Periode kedua stasiun tidak tumpang tindih</b></summary>

Data Radin Inten II hanya untuk Januari, sedangkan Palembang dimulai Februari. Oleh karena itu, curah hujan kedua stasiun tidak dibandingkan.

</details>

<details>
<summary><b>3. Sel kosong memutus deret hari kering</b></summary>

Hari tanpa data tidak dihitung sebagai hari kering dan dapat memutus deret beruntun.

</details>

<details>
<summary><b>4. Ambang batas analisis bersifat contoh</b></summary>

Kelengkapan bulanan menggunakan minimum 20 hari, sedangkan hari hujan menggunakan batas `>= 1 mm`. Ambang tersebut sebaiknya disesuaikan dengan referensi meteorologi resmi.

</details>

---

## ✅ Kesimpulan

<div align="center">

**Konstruktor S3 berhasil menolak data tidak sah, memisahkan data per stasiun, mengubah kode khusus menjadi nilai hilang, dan menyediakan objek yang dapat dianalisis dengan fungsi generik.**

</div>

Penggunaan S3 membuat prosedur analisis lebih terstruktur, tetapi validasi tidak berlaku secara permanen setelah objek dimodifikasi. Pengembangan lanjutan dapat menambahkan pengaman nilai, menggunakan periode dan stasiun yang tumpang tindih, serta menguji sensitivitas ambang batas.

---

<div align="center">

### 📚 Tugas Besar Komputasi Statistika

**Kelompok 7 — RC**

<sub>Dibuat menggunakan R, Markdown, dan Implementasi Kelas S3</sub>

</div>
