<div align="center">

# Pengembangan Fungsi dan Kelas S3 R untuk Analisis Curah Hujan

## Validasi dan Analisis Data Curah Hujan Harian Tahun 2019

<img src="https://img.shields.io/badge/TUGAS-BESAR-2962FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/KOMPUTASI-STATISTIKA-0F9D58?style=for-the-badge" />
<img src="https://img.shields.io/badge/Bahasa-R-276DC3?style=for-the-badge&logo=r&logoColor=white" />
<img src="https://img.shields.io/badge/Kelas-S3-7957D5?style=for-the-badge" />
<img src="https://img.shields.io/badge/Stasiun-2-FF7A00?style=for-the-badge" />
<img src="https://img.shields.io/badge/Data-365%20Hari-00A98F?style=for-the-badge" />
<img src="https://img.shields.io/badge/Kelompok-7-success?style=for-the-badge" />

**Topik:** Pengembangan Pemrograman Fungsi R

**Studi Kasus:** Stasiun Meteorologi Radin Inten II dan Stasiun Klimatologi Palembang

</div>

Repository ini berisi implementasi Tugas Besar Komputasi Statistika Kelompok 7. Program dikembangkan dalam bahasa R untuk memvalidasi dan menganalisis data curah hujan harian tahun 2019 pada dua stasiun.

## Anggota Kelompok

| Nama | NIM |
|---|---:|
| Hani Qurota Aini | 124450020 |
| Andra Ilham Bintang | 124450060 |
| Saskia Nova Magdalena | 124450074 |
| Rozak Ramdani | 124450100 |

## Latar Belakang

Data curah hujan harian berperan penting dalam analisis klimatologi dan pengamatan pola musim. Data curah hujan harian mengandung kode khusus (`8888` = tidak terukur) dan nilai kosong.

Jika kode `8888` diperlakukan sebagai angka biasa, rata-rata curah hujan menjadi tidak realistis. Pada Stasiun Klimatologi Palembang, rata-rata mencapai sekitar 800,7 mm/hari sebelum kode tersebut ditangani, tetapi menjadi 7,25 mm/hari setelah pembersihan.

Data dari dua stasiun dengan periode pengamatan berbeda tergabung dalam satu dataset:

- Stasiun Meteorologi Radin Inten II: Januari 2019
- Stasiun Klimatologi Palembang: Februari-Desember 2019

Karena periode keduanya tidak tumpang tindih, curah hujan antarstasiun tidak dibandingkan secara langsung.

## Rumusan Masalah

Bagaimana merancang fungsi dan kelas S3 untuk memvalidasi dan menganalisis data curah hujan, serta mengetahui keterbatasan kelas tersebut?

## Tujuan

- Merancang konstruktor kelas S3 yang memvalidasi data.
- Mengidentifikasi kualitas data kedua stasiun.
- Membuat fungsi generik untuk ringkasan dan grafik.
- Menguji keterbatasan kelas S3.

## Data

Sumber data:

**Mendeley Data, Dataset of Daily Rainfall over Four Provinces of Southern Sumatra in 2019**

Keterangan kode:

- `8888`: data tidak terukur.
- `9999`: tidak ada data atau tidak dilakukan pengukuran.
- `NA`: sel kosong.
- Nilai numerik: curah hujan harian dalam milimeter.

Ringkasan data:

| Stasiun | WMO | Hari | Valid | 8888 | Kosong |
|---|---:|---:|---:|---:|---:|
| Stasiun Klimatologi Palembang | 96223 | 334 | 265 | 26 | 43 |
| Stasiun Meteorologi Radin Inten II | 96295 | 31 | 20 | 6 | 5 |
| Total | | 365 | 285 | 32 | 48 |

Data valid keseluruhan adalah 285 hari atau 78,1%. Kode `9999` tidak ditemukan dalam dataset.

## Struktur Repository

```text
.
├── Laporan/
│   └── Laporan_7_RC.docx
├── Poster/
│   └── Poster_7_RC.png
├── PPT/
│   └── PPT_7_RC.pdf
├── R/
│   └── codeR_7_RC.Rmd
├── Video/
│   └── Video_7_RC.mp4
├── data/
│   └── 12 file CSV data curah hujan
└── README.md
```

## Implementasi

Implementasi utama terdapat pada [`R/codeR_7_RC.Rmd`](R/codeR_7_RC.Rmd). Alur sistemnya adalah:

1. Membaca 365 data curah hujan harian tahun 2019.
2. Memecah data berdasarkan `id_wmo` menjadi satu objek per stasiun.
3. Membuat objek S3 bertipe `hujan` melalui konstruktor `buat_hujan()`.
4. Mengubah `8888` dan `9999` menjadi `NA`.
5. Menyimpan status harian sebagai `valid`, `tidak terukur`, `tidak ada data`, atau `kosong`.
6. Menjalankan fungsi analisis dan visualisasi untuk setiap objek.

### Fungsi Dasar

- `klasifikasi_status()` mengubah nilai mentah menjadi kategori status.
- `bersihkan_kode()` mengubah kode khusus menjadi `NA`.
- `deteksi_iqr()` mendeteksi pencilan menggunakan aturan IQR Tukey.

### Konstruktor dan Validasi

`buat_hujan()` memeriksa:

- Data tidak boleh kosong.
- Panjang semua vektor harus sama.
- Tanggal bertipe `Date`.
- Tanggal tidak boleh `NA`, ganda, tidak berurutan, atau meloncat.
- Nilai `rr` harus numerik dan tidak negatif.
- Satu objek hanya boleh memuat satu stasiun.
- Kombinasi ID dan nama stasiun harus konsisten.

Objek yang berhasil dibuat disimpan sebagai list dengan atribut kelas `hujan`:

```r
class(obj) <- "hujan"
```

### Fungsi Generik S3

- `print.hujan`: menampilkan ringkasan objek stasiun.
- `laporan_kualitas()`: menghitung jumlah hari berdasarkan status per bulan.
- `ringkasan_bulanan()`: menghitung hari valid, total hujan, rata-rata, hari hujan, dan kelengkapan bulan.
- `hari_hujan()`: menghitung hari hujan berdasarkan batas minimum.
- `hari_ekstrem()`: mendeteksi pencilan pada hari hujan menggunakan aturan IQR.
- `hari_kering_beruntun()`: mencari deret hari kering terpanjang.
- `plot.hujan`: menampilkan grafik curah hujan harian.
- `plot_kualitas()`: menampilkan grafik kualitas data per bulan.
- `plot_bulanan()`: menampilkan grafik total curah hujan bulanan.

## Hasil Utama

### Kualitas Data

- Palembang memiliki 265 dari 334 hari valid (79,3%).
- Radin Inten II memiliki 20 dari 31 hari valid (64,5%).
- Bulan paling bolong di Palembang adalah Oktober dengan 67,7% data tidak valid.
- Data Radin Inten II hanya tersedia untuk Januari, sehingga visualisasinya terbatas pada satu bulan.

### Analisis Curah Hujan Palembang

- Hari hujan `>= 1 mm`: 104 hari.
- Maksimum harian: 80,5 mm pada 27 Maret.
- Hari ekstrem menurut IQR pada hari hujan: 7 hari.
- Total bulanan tertinggi: 485,2 mm pada Maret.
- Total bulanan terendah: 0,5 mm pada Agustus.
- Deret hari kering terpanjang: 9 hari, yaitu 12-20 September.

IQR dihitung hanya pada hari hujan karena banyak hari bernilai 0 mm akan membuat batas atas IQR terlalu rendah jika seluruh hari digunakan.

## Visualisasi

Program dapat menghasilkan:

- Grafik kualitas data per bulan.
- Grafik curah hujan harian.
- Grafik total curah hujan bulanan.
- Diagram komposisi status data.
- Grafik dampak pembacaan kode `8888` sebagai angka.

Kode RMD juga menyediakan fungsi `simpan_png()` untuk menyimpan grafik ke folder `gambar_poster/`.

## Cara Menjalankan

### Prasyarat

- R
- RStudio, opsional tetapi direkomendasikan

### Langkah

1. Kloning atau unduh repository.
2. Buka `R/codeR_7_RC.Rmd` menggunakan RStudio.
3. Jadikan folder repository sebagai working directory.
4. Jalankan seluruh chunk atau klik **Knit** untuk menghasilkan HTML.

Contoh membuka dari terminal R:

```r
setwd("path/to/Komputasi-Statistika_RC_7_2026")
```

Kemudian jalankan:

```r
rmarkdown::render("R/codeR_7_RC.Rmd")
```

Jika panel plot RStudio terlalu kecil dan muncul error *figure margins too large*, perbesar panel Plots atau gunakan fungsi penyimpanan PNG yang tersedia di akhir RMD.

## Uji Validasi

Bagian uji validasi memeriksa apakah konstruktor menolak data yang salah:

| Kasus Uji | Hasil |
|---|---|
| Kontrol berisi kode `8888` | Lolos |
| Curah hujan negatif | Ditolak |
| Nilai `rr` bukan angka | Ditolak |
| Tanggal ganda | Ditolak |
| Tanggal tidak berurutan | Ditolak |
| Tanggal loncat | Ditolak |
| Panjang vektor berbeda | Ditolak |
| Dua stasiun digabung | Ditolak |
| ID dan nama stasiun tidak konsisten | Ditolak |

## Keterbatasan

1. Validasi hanya berlaku saat objek dibuat. Setelah objek S3 terbentuk, elemennya masih dapat diubah langsung, misalnya `obj$rr[1] <- -5`. Kelas S3 dasar tidak memiliki pengaman otomatis terhadap perubahan tersebut.

2. Periode kedua stasiun tidak tumpang tindih. Curah hujan kedua stasiun tidak dibandingkan karena data Radin Inten II hanya untuk Januari, sedangkan data Palembang dimulai Februari.

3. Sel kosong memutus perhitungan deret hari kering. Hari tanpa data tidak dihitung sebagai hari kering dan akan memutus deret beruntun.

4. Ambang batas analisis bersifat contoh. Kelengkapan bulanan menggunakan batas minimum 20 hari, sedangkan hari hujan menggunakan batas `>= 1 mm`. Batas tersebut perlu disesuaikan dengan referensi resmi BMKG atau sumber meteorologi yang digunakan.

## Kesimpulan

Konstruktor S3 berhasil menolak data tidak sah, memisahkan data per stasiun, mengubah kode khusus menjadi nilai hilang, dan menghasilkan objek yang dapat dianalisis dengan fungsi generik. Penggunaan S3 membuat prosedur analisis lebih terstruktur, tetapi validasi tidak berlaku secara permanen setelah objek dimodifikasi.

Pengembangan lanjutan dapat menambahkan pengaman nilai, menggunakan periode dan stasiun yang tumpang tindih, serta menguji sensitivitas ambang batas.
