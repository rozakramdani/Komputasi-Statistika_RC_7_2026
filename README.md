# Pengembangan Fungsi dan Kelas S3 R untuk Analisis Curah Hujan

Repository ini berisi implementasi **Tugas Besar Komputasi Statistika Kelompok 7**. Program dikembangkan dalam bahasa R untuk memvalidasi dan menganalisis data curah hujan harian tahun 2019 pada dua stasiun:

- Stasiun Meteorologi Radin Inten II (ID WMO 96295)
- Stasiun Klimatologi Palembang (ID WMO 96223)

Topik utama adalah pengembangan fungsi R, fungsi generik, konstruktor, dan kelas S3 yang dapat menangani kode khusus, nilai kosong, validasi objek, ringkasan statistik, serta visualisasi data.

## Anggota Kelompok

| Nama | NIM |
|---|---:|
| Hani Qurota Aini | 124450020 |
| Andra Ilham Bintang | 124450060 |
| Saskia Nova Magdalena | 124450074 |
| Rozak Ramdani | 124450100 |

## Latar Belakang

Data curah hujan harian berisi berbagai kondisi pengamatan, termasuk nilai kosong dan kode khusus:

- `8888`: data tidak terukur
- `9999`: tidak ada data atau tidak dilakukan pengukuran
- `NA`: sel kosong
- Nilai numerik: curah hujan harian dalam milimeter

Jika kode `8888` diperlakukan sebagai angka biasa, rata-rata curah hujan dapat menjadi tidak realistis. Pada Stasiun Klimatologi Palembang, rata-rata mencapai sekitar **800,7 mm/hari** sebelum pembersihan, tetapi menjadi **7,25 mm/hari** setelah kode khusus ditangani.

Dataset mencakup **365 hari**, tetapi kedua stasiun memiliki periode pengamatan yang berbeda:

- Radin Inten II: Januari 2019
- Palembang: Februari-Desember 2019

Karena periode keduanya tidak tumpang tindih, curah hujan antarstasiun tidak dibandingkan secara langsung. Perbandingan yang dilakukan hanya pada kualitas data.

## Rumusan Masalah

1. Bagaimana merancang fungsi dan kelas S3 untuk memvalidasi data curah hujan harian?
2. Bagaimana mengidentifikasi kualitas data pada kedua stasiun?
3. Bagaimana menyediakan ringkasan, analisis, dan grafik melalui fungsi generik?
4. Apa keterbatasan mekanisme validasi pada kelas S3?

## Tujuan

- Merancang konstruktor kelas S3 yang memvalidasi data saat objek dibuat.
- Mengubah kode khusus menjadi nilai hilang dan mencatat status setiap hari.
- Mengidentifikasi kualitas data kedua stasiun.
- Membuat fungsi generik untuk ringkasan statistik dan visualisasi.
- Menguji validasi konstruktor serta keterbatasan kelas S3.

## Data

Sumber data:

**Mendeley Data — Dataset of Daily Rainfall over Four Provinces of Southern Sumatra in 2019**

Repository menyimpan data harian dalam dua belas berkas CSV pada folder [`data/`](data):

| Stasiun | WMO | Hari | Valid | Tidak terukur (`8888`) | Kosong |
|---|---:|---:|---:|---:|---:|
| Stasiun Klimatologi Palembang | 96223 | 334 | 265 | 26 | 43 |
| Stasiun Meteorologi Radin Inten II | 96295 | 31 | 20 | 6 | 5 |
| **Total** | | **365** | **285** | **32** | **48** |

Data valid keseluruhan adalah **285 hari atau 78,1%**. Kode `9999` tidak ditemukan dalam dataset.

## Struktur Repository

```text
.
├── PPT/
│   └── PPT Komstat Tubes .pdf
├── R/
│   └── Kode TuBes KomStat.Rmd
├── Video/
│   └── Video Tubes.mp4
├── data/
│   └── laporan_iklim_harian (25-36) 1-12.csv
└── README.md
```

## Implementasi

Implementasi utama terdapat pada [`R/Kode TuBes KomStat.Rmd`](R/Kode%20TuBes%20KomStat.Rmd). Alur sistemnya adalah:

1. Membaca 365 data curah hujan harian tahun 2019.
2. Memecah data berdasarkan `id_wmo` menjadi satu objek per stasiun.
3. Membuat objek S3 bertipe `hujan` melalui konstruktor `buat_hujan()`.
4. Mengubah `8888` dan `9999` menjadi `NA`.
5. Menyimpan status harian sebagai `valid`, `tidak terukur`, `tidak ada data`, atau `kosong`.
6. Menjalankan fungsi analisis dan visualisasi untuk tiap objek.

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

Objek yang dibuat disimpan sebagai list dengan atribut kelas `hujan`.

### Fungsi Generik S3

- `print.hujan`: menampilkan ringkasan objek stasiun.
- `laporan_kualitas()`: menghitung jumlah hari berdasarkan status per bulan.
- `ringkasan_bulanan()`: menghitung hari valid, total hujan, rata-rata, hari hujan, dan kelengkapan bulan.
- `hari_hujan()`: menghitung hari hujan berdasarkan batas minimum, default `>= 1 mm`.
- `hari_ekstrem()`: mendeteksi pencilan pada hari hujan menggunakan aturan IQR.
- `hari_kering_beruntun()`: mencari deret hari kering terpanjang.
- `plot.hujan`, `plot_kualitas()`, dan `plot_bulanan()`: membuat visualisasi data.

## Hasil Utama

### Kualitas Data

- Palembang memiliki **265 dari 334 hari valid (79,3%)**.
- Radin Inten II memiliki **20 dari 31 hari valid (64,5%)**.
- Bulan paling bolong di Palembang adalah **Oktober dengan 67,7% data tidak valid**.
- Data Radin Inten II hanya tersedia untuk Januari, sehingga visualisasinya terbatas pada satu bulan.

### Analisis Curah Hujan Palembang

- Hari hujan `>= 1 mm`: **104 hari**
- Hari hujan `>= 5 mm`: dapat dihitung dengan mengubah argumen batas
- Maksimum harian: **80,5 mm pada 27 Maret**
- Hari ekstrem menurut IQR pada hari hujan: **7 hari**
- Total bulanan tertinggi: **485,2 mm pada Maret**
- Total bulanan terendah: **0,5 mm pada Agustus**
- Deret hari kering terpanjang: **9 hari**, yaitu 12-20 September

Perhitungan IQR dilakukan hanya pada hari hujan karena banyak hari bernilai 0 mm akan membuat batas atas IQR terlalu rendah jika seluruh hari digunakan.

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
- Paket R dasar bawaan sudah cukup untuk skrip utama

### Langkah

1. Kloning atau unduh repository.
2. Buka `R/Kode TuBes KomStat.Rmd` menggunakan RStudio.
3. Jadikan folder repository sebagai working directory.
4. Jalankan seluruh chunk atau klik **Knit** untuk menghasilkan HTML.

Contoh membuka dari terminal R:

```r
setwd("path/to/Komputasi-Statistika_RC_7_2026")
```

Kemudian jalankan:

```r
rmarkdown::render("R/Kode TuBes KomStat.Rmd")
```

Jika panel plot RStudio terlalu kecil dan muncul error *figure margins too large*, perbesar panel Plots atau gunakan fungsi penyimpanan PNG yang tersedia di akhir RMD.

## Uji Validasi

Bagian uji validasi memeriksa apakah konstruktor menolak data yang salah:

- Kontrol berisi kode `8888`: **lolos**
- Curah hujan negatif: **ditolak**
- Nilai `rr` bukan angka: **ditolak**
- Tanggal ganda, tidak berurutan, atau loncat: **ditolak**
- Panjang vektor berbeda: **ditolak**
- Dua stasiun digabung dalam satu objek: **ditolak**
- ID dan nama stasiun tidak konsisten: **ditolak**

## Keterbatasan

1. **Validasi hanya berlaku saat objek dibuat.**

   Setelah objek S3 terbentuk, elemennya masih dapat diubah langsung, misalnya `obj$rr[1] <- -5`. Kelas S3 dasar tidak memiliki pengaman otomatis terhadap perubahan tersebut.

2. **Periode kedua stasiun tidak tumpang tindih.**

   Curah hujan kedua stasiun tidak dibandingkan karena data Radin Inten II hanya untuk Januari, sedangkan data Palembang dimulai Februari.

3. **Sel kosong memutus perhitungan deret hari kering.**

   Hari tanpa data tidak dihitung sebagai hari kering dan akan memutus deret beruntun.

4. **Ambang batas analisis bersifat contoh.**

   Kelengkapan bulanan menggunakan batas minimum 20 hari, sedangkan hari hujan menggunakan batas `>= 1 mm`. Batas tersebut perlu disesuaikan dengan referensi resmi BMKG atau sumber meteorologi yang digunakan.

## Kesimpulan

Konstruktor S3 berhasil menolak data tidak sah, memisahkan data per stasiun, mengubah kode khusus menjadi nilai hilang, dan menghasilkan objek yang dapat dianalisis dengan fungsi generik. Penggunaan S3 membuat prosedur analisis lebih terstruktur, tetapi validasi tidak berlaku secara permanen setelah objek dimodifikasi. Pengembangan lanjutan dapat menambahkan pengaman nilai, menggunakan periode dan stasiun yang tumpang tindih, serta menguji sensitivitas ambang batas.
