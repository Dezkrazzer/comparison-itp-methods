<div align="center">

# 🌙 Hisab Hilal ITP — Comparison of ITP Methods

### Kelompok 1 - Informatika 2025D

**Penentuan Waktu Ijtimak dan Ketinggian Hilal Awal Ramadan & Syawal dengan Metode ITP (Interpolate, Truncate, Project)**, dibandingkan dengan metode Biseksi, Regula Falsi, dan Secant.

<br/>

[![GNU Octave](https://img.shields.io/badge/GNU%20Octave-11.3.0-0790C0?style=for-the-badge&logo=octave&logoColor=white)](https://octave.org/)
[![MATLAB Syntax](https://img.shields.io/badge/Language-MATLAB%20%2F%20Octave-E16737?style=for-the-badge&logo=mathworks&logoColor=white)](https://www.mathworks.com/)
[![Meeus](https://img.shields.io/badge/Astronomical%20Algorithms-Meeus%201998%20(2nd%20ed.)-6A5ACD?style=for-the-badge)](https://www.willbell.com/math/mc1.htm)
[![ELP-2000/82](https://img.shields.io/badge/Lunar%20Theory-ELP--2000%2F82%20(60%20suku)-4B0082?style=for-the-badge)](https://en.wikipedia.org/wiki/Ephemeride_Lunaire_Parisienne)
<br/>
[![PyMeeus](https://img.shields.io/badge/Data%20Tabel%2047.A%2FB-PyMeeus%200.5.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/architest/pymeeus)
[![JPL Horizons](https://img.shields.io/badge/Validasi-JPL%20Horizons%204.98d-0B3D91?style=for-the-badge&logo=nasa&logoColor=white)](https://ssd.jpl.nasa.gov/horizons/)
[![Kriteria](https://img.shields.io/badge/Kriteria-MABIMS%202021-2E8B57?style=for-the-badge)](#-kriteria-mabims)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## 📑 Daftar Isi

- [1. Deskripsi Project](#1-deskripsi-project)
  - [1.1 Latar Belakang](#11-latar-belakang)
  - [1.2 Tujuan](#12-tujuan)
  - [1.3 Ruang Lingkup](#13-ruang-lingkup)
  - [1.4 Ringkasan Hasil](#14-ringkasan-hasil)
  - [1.5 Anggota Kelompok](#15-anggota-kelompok)
- [2. Arsitektur Project](#2-arsitektur-project)
  - [2.1 Arsitektur Berlapis](#21-arsitektur-berlapis)
  - [2.2 Diagram Dependensi Fungsi](#22-diagram-dependensi-fungsi)
  - [2.3 Alur Eksekusi](#23-alur-eksekusi)
- [3. Struktur Project](#3-struktur-project)
- [4. Instalasi & Menjalankan](#4-instalasi--menjalankan)
- [5. Panduan Penggunaan](#5-panduan-penggunaan)
- [6. Rumus-rumus yang Digunakan](#6-rumus-rumus-yang-digunakan)
- [7. Detail Teknis](#7-detail-teknis)
  - [7.1 Skrip Utama](#71-skrip-utama)
  - [7.2 Metode Numerik](#72-metode-numerik-pencari-akar)
  - [7.3 Persamaan Nonlinier & Data Hilal](#73-persamaan-nonlinier--data-hilal)
  - [7.4 Model Posisi Astronomi](#74-model-posisi-astronomi)
  - [7.5 Utilitas Waktu & Evaluasi](#75-utilitas-waktu--evaluasi)
  - [7.6 Berkas Data](#76-berkas-data)
  - [7.7 Berkas Keluaran](#77-berkas-keluaran)
  - [7.8 Konvensi & Konstanta Global](#78-konvensi--konstanta-global)
- [8. Referensi](#8-referensi)
- [9. Lisensi](#9-lisensi)

---

## 1. Deskripsi Project

### 1.1 Latar Belakang

Awal bulan Ramadan dan Syawal di Indonesia ditentukan dari **posisi hilal** (bulan sabit muda) saat Matahari terbenam pada tanggal **29 bulan Hijriah**. Perhitungan astronomis (hisab) untuk keperluan ini bertumpu pada dua **persamaan nonlinier**:

1. **Persamaan waktu ijtimak (konjungsi)** `f(t) = 0` — saat bujur ekliptika Bulan sama dengan bujur ekliptika Matahari.
2. **Persamaan waktu terbenam Matahari** `g(t) = 0` — saat tinggi pusat Matahari mencapai nilai standar terbenam `h₀`.

Kedua persamaan tidak punya solusi analitik tertutup karena posisi Bulan dan Matahari merupakan deret trigonometri yang panjang, sehingga harus diselesaikan secara **numerik** dengan metode pencari akar.

Sejak 2022, Kementerian Agama (Kemenag) RI memakai **kriteria MABIMS**: hilal dianggap mungkin terlihat bila **tinggi ≥ 3°** dan **elongasi ≥ 6,4°**. Muhammadiyah memakai **Kalender Hijriah Global Tunggal (KHGT)** (tinggi ≥ 5°, elongasi ≥ 8°, di mana pun di dunia). Perbedaan nyata terjadi pada 1447 H (2026), sehingga hisab yang akurat dan dapat diverifikasi menjadi penting.

### 1.2 Tujuan

- Membangun program **GNU Octave** yang menghitung **waktu ijtimak, waktu terbenam Matahari, tinggi hilal, dan elongasi** menggunakan metode **ITP** (Oliveira & Takahashi, 2021).
- **Membandingkan** kinerja ITP dengan tiga metode klasik — **Biseksi, Regula Falsi, dan Secant** — dari sisi jumlah iterasi, jumlah evaluasi fungsi, galat akhir, serta pengaruh lebar interval awal.
- **Memvalidasi** hasil hisab tahun **1447 H (2026)** terhadap data **BMKG**, **Kemenag**, dan efemeris **NASA JPL Horizons**.
- **Memprediksi** awal Ramadan dan Syawal **1448 H (2027)** berdasarkan kriteria MABIMS dan membandingkannya dengan buku *Peta Ketinggian Hilal 2027* BMKG.

### 1.3 Ruang Lingkup

| Aspek | Keterangan |
|---|---|
| Peristiwa | Ramadan 1447 H, Syawal 1447 H, Ramadan 1448 H, Syawal 1448 H |
| Model Bulan | ELP-2000/82 versi ringkas Meeus Bab 47 (60 suku bujur/jarak + 60 suku lintang) |
| Model Matahari | Rumus ketelitian rendah Meeus Bab 25 (+ nutasi + aberasi) |
| Wilayah | Grid Indonesia: lintang −11° s.d. 6°, bujur 95° s.d. 141° BT |
| Kriteria keputusan | MABIMS 2021 (prinsip *wilayatul hukmi*); KHGT hanya sebagai pembanding |
| Toleransi akar | 0,01 detik (`TOL = 0.01/86400` hari) |
| Lingkungan | GNU Octave 11.3.0 (tanpa paket tambahan) |

### 1.4 Ringkasan Hasil

**Akurasi terhadap BMKG (17 data kota-tanggal):**

| Besaran | Rata-rata \|selisih\| |
|---|---|
| Waktu terbenam Matahari | **1,1 detik** |
| Tinggi hilal | **0,005°** |
| Elongasi | **0,004°** |

**Waktu ijtimak terhadap JPL Horizons:** program berselisih 14–59 detik (rata-rata 32,9 s), BMKG 2–6 detik (rata-rata 4,0 s). Sumber selisih adalah **model posisi Matahari**, bukan metode pencarian akar (akar sudah dicari hingga 0,01 s).

**Keputusan awal bulan (MABIMS):**

| Peristiwa | Program (MABIMS) | Kemenag Resmi | Muhammadiyah (KHGT) |
|---|---|---|---|
| 1 Ramadan 1447 H | Kamis, 19 Feb 2026 | Kamis, 19 Feb 2026 ✅ | Rabu, 18 Feb 2026 |
| 1 Syawal 1447 H | Sabtu, 21 Mar 2026 | Sabtu, 21 Mar 2026 ✅ | Jumat, 20 Mar 2026 |
| 1 Ramadan 1448 H | **Senin, 8 Feb 2027** (prediksi) | belum ditetapkan | Senin, 8 Feb 2027 |
| 1 Syawal 1448 H | **Rabu, 10 Mar 2027** (prediksi) | belum ditetapkan (SKB libur 10–11 Mar 2027) | Selasa, 9 Mar 2027 |

**Perbandingan metode numerik (rata-rata iterasi sampai galat ≤ 0,01 s):**

| Fungsi | Biseksi | Regula Falsi | Secant | ITP |
|---|---|---|---|---|
| Ijtimak `f(t)` (4 peristiwa × 3 interval) | 23,8 | 5,1 | **3,7** | 6,4 |
| Terbenam `g(t)` interval [17 ; 19,5] jam | 17,9 | **2,6** | 2,8 | 5,8 |
| Terbenam `g(t)` interval [12 ; 24] jam | 20,0 | **3,7** | 3,9 | 5,5 |

> **Kesimpulan:** Kedua fungsi hampir linear di sekitar akarnya sehingga ITP bukan yang tercepat. Kelebihan ITP adalah **akar selalu terkurung (bracketing)** dan **batas iterasi maksimum yang pasti** (`n_max = n_½ + n₀`), sementara Secant tidak menjamin konvergensi dan Regula Falsi bisa melambat pada fungsi cekung.

### 1.5 Anggota Kelompok

| Nama | NIM |
|---|---|
| Bintang Rizqika Ariyanto | L0125036 |
| Respananda Ayuning Tyas | L0125064 |
| Lazuardi Akbar Imani | L0125105 |

Program Studi S1 Informatika — Fakultas Teknologi Informasi dan Sains Data — Universitas Sebelas Maret, 2026.
*Paper Project Metode Numerik, Persamaan Nonlinier (PNL) – Tahap 3 (Minggu ke-15).*

---

## 2. Arsitektur Project

### 2.1 Arsitektur Berlapis

Program disusun secara **modular berlapis**: setiap lapisan hanya memanggil lapisan di bawahnya.

```mermaid
flowchart TD
    subgraph L1["Lapisan 1 - Skrip Eksperimen"]
        HM["hisab_main.m"]
        HT["hisab_tambahan.m"]
    end
    subgraph L2["Lapisan 2 - Analisis Wilayah & Evaluasi"]
        RI["rentang_indonesia.m"]
        IS["iter_sampai.m"]
    end
    subgraph L3["Lapisan 3 - Metode Numerik"]
        ITP["itp.m"]
        BIS["biseksi.m"]
        RF["regula_falsi.m"]
        SEC["secant.m"]
    end
    subgraph L4["Lapisan 4 - Persamaan Nonlinier & Data Hilal"]
        F["f_ijtimak.m"]
        G["g_terbenam.m"]
        DH["data_hilal.m"]
    end
    subgraph L5["Lapisan 5 - Model Posisi Astronomi (Meeus)"]
        PB["posisi_bulan.m"]
        PM["posisi_matahari.m"]
        NU["nutasi.m"]
        EE["ekliptika_ke_ekuator.m"]
        WS["waktu_sideris.m"]
        TB["tinggi_benda.m"]
        RE["refraksi.m"]
    end
    subgraph L6["Lapisan 6 - Utilitas Waktu & Data"]
        JK["jd_kalender.m"]
        JJ["jd_ke_jam.m"]
        DV["datevec_jd.m"]
        CSV[("moon_lr.csv / moon_b.csv / horizons_ijtimak.csv")]
    end
    L1 --> L2 --> L3 --> L4 --> L5 --> L6
    L1 --> L3
    L1 --> L4
    L1 --> L6
```

### 2.2 Diagram Dependensi Fungsi

```mermaid
flowchart LR
    HM["hisab_main"] --> ITP & BIS & RF & SEC & F & G & DH & RI & IS & JK & JJ & DV & PB & PM
    HT["hisab_tambahan"] --> ITP & BIS & RF & SEC & F & G & DH & RI & IS & JK & JJ & PB & PM
    HT -.-> HZ[("horizons_ijtimak.csv")]
    RI["rentang_indonesia"] --> ITP & G & DH & JK
    F["f_ijtimak"] --> PB & PM
    G["g_terbenam"] --> PM & EE & WS & TB
    DH["data_hilal"] --> PB & PM & EE & WS & TB & RE
    PB["posisi_bulan"] --> NU
    PB -.-> CSV[("moon_lr.csv, moon_b.csv")]
    PM["posisi_matahari"] --> NU
    ITP["itp"]
    BIS["biseksi"]
    RF["regula_falsi"]
    SEC["secant"]
    IS["iter_sampai"]
    JK["jd_kalender"]
    JJ["jd_ke_jam"]
    DV["datevec_jd"]
    NU["nutasi"]
    EE["ekliptika_ke_ekuator"]
    WS["waktu_sideris"]
    TB["tinggi_benda"]
    RE["refraksi"]
```

### 2.3 Alur Eksekusi

```mermaid
flowchart TD
    A["Mulai: set DT_DETIK = 69,184 s, TOL = 0,01 s"] --> B["Bagian 1: Uji model posisi vs Meeus 47.a & JPL Horizons"]
    B --> C["Untuk tiap peristiwa: cari akar f(t) = 0 dengan ITP pada [t0 - 1, t0 + 1] hari"]
    C --> D["Pindai grid Indonesia: untuk tiap titik cari akar g(t) = 0 dengan ITP"]
    D --> E["Hitung tinggi hilal toposentrik + refraksi dan elongasi saat terbenam"]
    E --> F{"Ada titik dengan tinggi >= 3 deg DAN elongasi >= 6,4 deg?"}
    F -- Ya --> G["1 bulan baru = besok"]
    F -- Tidak --> H["Istikmal: 1 bulan baru = lusa"]
    G --> I["Tabel kota: program vs BMKG"]
    H --> I
    I --> J["Bagian 4: Bandingkan 4 metode pada interval +-1, +-3, +-7 hari"]
    J --> K["Bagian 5: Simpan grafik PNG"]
    K --> L["Selesai"]
```

---

## 3. Struktur Project

```text
comparison-itp-methods/
├── README.md                       # Dokumentasi project (berkas ini)
├── LICENSE                         # Lisensi MIT
├── .gitignore
├── D_1_PNL_3.docx                  # Paper lengkap (laporan Tahap 3)
├── D_1_PNL_3_Presentasi.pptx       # Slide presentasi
└── src/
    │  ── Skrip utama ─────────────────────────────────────────────
    ├── hisab_main.m                # Validasi 1447 H, prediksi 1448 H, perbandingan metode, grafik 1-5
    ├── hisab_tambahan.m            # Validasi JPL Horizons, uji metode pada g(t), grafik 3b-8
    │
    │  ── Metode numerik (pencari akar) ───────────────────────────
    ├── itp.m                       # Interpolate-Truncate-Project (metode utama)
    ├── biseksi.m                   # Bisection / bagi dua
    ├── regula_falsi.m              # False position / posisi palsu
    ├── secant.m                    # Secant (metode terbuka)
    │
    │  ── Persamaan nonlinier & data hilal ────────────────────────
    ├── f_ijtimak.m                 # f(t): selisih bujur Bulan - Matahari
    ├── g_terbenam.m                # g(t): tinggi Matahari - h0
    ├── data_hilal.m                # Tinggi hilal (toposentrik + refraksi) & elongasi
    │
    │  ── Model posisi astronomi (Meeus 1998) ─────────────────────
    ├── posisi_bulan.m              # Bujur, lintang, jarak, paralaks Bulan (Bab 47)
    ├── posisi_matahari.m           # Bujur tampak & jarak Matahari (Bab 25)
    ├── nutasi.m                    # Nutasi bujur & kemiringan ekliptika (Bab 22)
    ├── ekliptika_ke_ekuator.m      # Konversi (lambda, beta) -> (alpha, delta) (Bab 13)
    ├── waktu_sideris.m             # Waktu sideris tampak Greenwich (Bab 12)
    ├── tinggi_benda.m              # Tinggi benda langit dari phi, delta, H
    ├── refraksi.m                  # Refraksi atmosfer Saemundsson (Bab 16)
    │
    │  ── Utilitas waktu & evaluasi ───────────────────────────────
    ├── jd_kalender.m               # Kalender Gregorius -> Julian Day (Bab 7)
    ├── datevec_jd.m                # Julian Day -> kalender Gregorius (Bab 7)
    ├── jd_ke_jam.m                 # Julian Day -> teks "hh:mm:ss.ss" zona tertentu
    ├── iter_sampai.m               # Iterasi pertama yang mencapai toleransi
    ├── rentang_indonesia.m         # Pemindaian grid tinggi/elongasi hilal se-Indonesia
    │
    │  ── Data ────────────────────────────────────────────────────
    ├── moon_lr.csv                 # Tabel 47.A Meeus (60 suku bujur & jarak)
    ├── moon_b.csv                  # Tabel 47.B Meeus (60 suku lintang)
    ├── horizons_ijtimak.csv        # Efemeris JPL Horizons per 2 menit di sekitar ijtimak
    │
    │  ── Petunjuk & keluaran ─────────────────────────────────────
    ├── PETUNJUK.txt                # Petunjuk menjalankan hisab_main
    ├── PETUNJUK_TAMBAHAN.txt       # Petunjuk menjalankan hisab_tambahan
    ├── output_hisab_main.txt       # Log keluaran Command Window hisab_main
    ├── output_hisab_tambahan.txt   # Log keluaran Command Window hisab_tambahan
    └── grafik*.png                 # 11 grafik hasil (lihat Bagian 7.7)
```

---

## 4. Instalasi & Menjalankan

### 4.1 Prasyarat

| Kebutuhan | Versi | Catatan |
|---|---|---|
| [GNU Octave](https://octave.org/download) | **11.3.0** (diuji) | Versi ≥ 6 kemungkinan besar kompatibel. Tidak butuh paket (*pkg*) tambahan. |
| Git | opsional | Untuk meng-*clone* repositori |
| MATLAB | — | Sebagian besar kode kompatibel, tetapi `hisab_tambahan.m` memakai sintaks khusus Octave `figure(n, 'Position', ...)`; ubah menjadi `figure(n); set(gcf, 'Position', ...)` bila dijalankan di MATLAB. |

### 4.2 Clone Repositori

```bash
git clone https://github.com/Dezkrazzer/comparison-itp-methods.git
cd comparison-itp-methods/src
```

Atau unduh ZIP dari GitHub lalu ekstrak. **Semua berkas `.m` dan `.csv` harus berada dalam satu folder** (`src/`).

### 4.3 Menjalankan Skrip Utama

Buka GNU Octave (GUI atau CLI), lalu:

```octave
>> cd 'C:\path\ke\comparison-itp-methods\src'
>> hisab_main
```

- Waktu jalan ± **1–5 menit** (ada pemindaian grid se-Indonesia untuk 5 tanggal; peta 7 Feb 2027 memakai grid 0,5°).
- Hasil: tabel di Command Window + 5 grafik PNG (`grafik1` … `grafik5`).

### 4.4 Menjalankan Analisis Tambahan

```octave
>> hisab_tambahan
```

- Waktu jalan ± **1–3 menit**.
- Hasil: tabel Bagian A, B, C di Command Window + 6 grafik PNG (`grafik3b`, `grafik4b`, `grafik5b`, `grafik6`, `grafik7`, `grafik8`).

### 4.5 Menjalankan dari Terminal (tanpa GUI)

```bash
cd src
octave --no-gui --eval "hisab_main"      > output_hisab_main.txt
octave --no-gui --eval "hisab_tambahan"  > output_hisab_tambahan.txt
```

> [!IMPORTANT]
> Skrip **harus dijalankan dari folder `src/`** karena `posisi_bulan.m` dan `hisab_tambahan.m` membaca berkas CSV memakai path relatif (`dlmread('moon_lr.csv', ...)`).

---

## 5. Panduan Penggunaan

### 5.1 Membaca Keluaran `hisab_main`

| Bagian | Isi |
|---|---|
| **Bagian 1 – Uji Model Posisi** | Membandingkan `posisi_bulan` dengan Contoh 47.a Meeus (12 Apr 1992) serta selisih bujur Bulan/Matahari terhadap JPL Horizons (detik busur). |
| **Bagian 2 – Validasi 1447 H** | Waktu ijtimak (ITP) vs BMKG, rentang tinggi & elongasi hilal se-Indonesia, jumlah titik memenuhi MABIMS, keputusan 1 Ramadan/Syawal, serta pembanding Kemenag & KHGT. |
| **Bagian 3 – Prediksi 1448 H** | Sama seperti Bagian 2 untuk tahun 2027. |
| **Tabel Kota** | 17 kota-tanggal: waktu terbenam, selisih (detik), tinggi hilal dan elongasi program vs BMKG. |
| **Bagian 4 – Perbandingan Metode** | Jumlah iterasi tiap metode sampai galat ≤ 0,01 s untuk interval ±1, ±3, ±7 hari, serta uji sensitivitas parameter `k1` ITP. |
| **Bagian 5 – Grafik** | Menyimpan `grafik1`–`grafik5`. |

### 5.2 Membaca Keluaran `hisab_tambahan`

| Bagian | Isi |
|---|---|
| **A – Ijtimak vs JPL Horizons** | Akar data Horizons (spline + ITP) vs program vs BMKG, beserta galat rata-rata bujur Bulan (`dLamB`) dan Matahari (`dLamM`). |
| **B – Metode pada g(t)** | Untuk 17 kota-tanggal dan 3 interval awal: iterasi sampai 0,01 s, iterasi berhenti, jumlah evaluasi `g`, galat maksimum. |
| **C – Ulang f(t)** | Rata-rata iterasi pada `f(t)` untuk grafik 3b. |
| **D – Grafik** | Menyimpan grafik perbaikan & grafik baru. |

### 5.3 Contoh Pemakaian Fungsi Secara Mandiri

Semua fungsi bisa dipanggil langsung dari Command Window. **Wajib** mendeklarasikan variabel global `DT_DETIK` terlebih dahulu:

```octave
global DT_DETIK
DT_DETIK = 69.184;                     % TT - UTC (detik)
TOL = 0.01/86400;                      % 0,01 detik dalam satuan hari

% 1) Waktu ijtimak di sekitar 17 Feb 2026
t0 = jd_kalender(2026, 2, 17, 0);
[t_ij, iter, riwayat, nfev] = itp(@f_ijtimak, t0 - 1, t0 + 1, TOL);
disp(jd_ke_jam(t_ij, 7))               % -> 19:01:52.27 (WIB)

% 2) Waktu terbenam Matahari di Jakarta, 18 Feb 2026
phi = -(6 + 10.21/60);  lon = 106 + 49.86/60;
t_lok0 = jd_kalender(2026, 2, 18, 0) - 7/24;      % 00:00 WIB dalam UT
ts = itp(@(t) g_terbenam(t, phi, lon), t_lok0 + 17/24, t_lok0 + 19.5/24, TOL);
disp(jd_ke_jam(ts, 7))                 % -> 18:15:03.74 (WIB)

% 3) Tinggi hilal & elongasi saat terbenam
[h_obs, h_topo, elong] = data_hilal(ts, phi, lon)

% 4) Peta tinggi hilal se-Indonesia (grid 1 derajat)
R = rentang_indonesia(2026, 3, 19, 1);
fprintf('Tinggi %.2f..%.2f, elongasi %.2f..%.2f, lolos MABIMS = %d\n', ...
        R.hmin, R.hmax, R.emin, R.emax, R.lolos);

% 5) Bandingkan metode
[x1, n1] = biseksi(@f_ijtimak, t0 - 3, t0 + 3, TOL);
[x2, n2] = regula_falsi(@f_ijtimak, t0 - 3, t0 + 3, TOL);
[x3, n3] = secant(@f_ijtimak, t0 - 3, t0 + 3, TOL);
[x4, n4] = itp(@f_ijtimak, t0 - 3, t0 + 3, TOL);
```

### 5.4 Kustomisasi

| Ingin mengubah… | Lokasi |
|---|---|
| Peristiwa / tanggal ijtimak | Variabel `nama`, `tgl_ij`, `tgl_29`, `ref_ij` di `hisab_main.m` |
| Kota pengamatan | Struktur `la`, `lo` dan matriks `dt` di `hisab_main.m` / `hisab_tambahan.m` |
| Toleransi akar | Variabel `TOL` |
| Nilai ΔT (TT − UTC) | Variabel global `DT_DETIK` |
| Kriteria visibilitas | Baris `R.lolos = sum(H(:) >= 3 & E(:) >= 6.4)` di `rentang_indonesia.m` |
| Resolusi peta | Argumen `langkah` pada `rentang_indonesia(thn, bln, tgl, langkah)` |
| Parameter ITP | Argumen opsional `k1`, `k2`, `n0` pada `itp(f, a, b, tol, k1, k2, n0)` |
| Lebar interval uji | Variabel `lebar = [1 3 7]` dan `jendela` |

### 5.5 Galeri Grafik

| Grafik | Deskripsi |
|---|---|
| ![](src/grafik1_fungsi_ijtimak.png) | **Grafik 1** — Fungsi ijtimak `f(t)` Ramadan 1447 H beserta akarnya |
| ![](src/grafik2_konvergensi.png) | **Grafik 2** — Konvergensi keempat metode (skala log), interval ±3 hari |
| ![](src/grafik3b_lebar_interval.png) | **Grafik 3b** — Pengaruh lebar interval awal pada `f(t)` |
| ![](src/grafik4b_tinggi_hilal.png) | **Grafik 4b** — Tinggi hilal program vs BMKG (17 kota-tanggal) |
| ![](src/grafik5b_peta_hilal_2027.png) | **Grafik 5b** — Peta prediksi tinggi hilal 7 Feb 2027 (kontur merah = 3°) |
| ![](src/grafik6_selisih_horizons.png) | **Grafik 6** — Selisih waktu ijtimak terhadap JPL Horizons |
| ![](src/grafik7_metode_terbenam.png) | **Grafik 7** — Rata-rata iterasi pada fungsi terbenam `g(t)` |
| ![](src/grafik8_konvergensi_terbenam.png) | **Grafik 8** — Konvergensi pada `g(t)`: Jakarta, 18 Feb 2026, interval 12–24 WIB |

---

## 6. Rumus-rumus yang Digunakan

> Semua sudut dalam derajat kecuali disebut lain. Rujukan utama: Meeus, *Astronomical Algorithms* (1998).
> Notasi: subskrip **B** = Bulan, subskrip **⊙** = Matahari.

### 6.1 Konversi Waktu

**Kalender → Julian Day** (Meeus Bab 7). Jika bulan $`M \le 2`$, maka $`Y \leftarrow Y-1`$ dan $`M \leftarrow M+12`$:

$$
A = \left\lfloor \frac{Y}{100} \right\rfloor,\qquad B = 2 - A + \left\lfloor \frac{A}{4} \right\rfloor
$$

$$
JD = \lfloor 365{,}25\,(Y+4716) \rfloor + \lfloor 30{,}6001\,(M+1) \rfloor + D + \frac{jam}{24} + B - 1524{,}5
$$

**Abad Julian (Terrestrial Time)** sejak J2000.0, dengan $`\Delta T = 69{,}184`$ s:

$$
T = \frac{JD_{UT} + \Delta T/86400 - 2451545{,}0}{36525}
$$

### 6.2 Posisi Matahari (Meeus Bab 25)

$$
L_0 = 280{,}46646 + 36000{,}76983\,T + 0{,}0003032\,T^2
$$

$$
M = 357{,}52911 + 35999{,}05029\,T - 0{,}0001537\,T^2
$$

$$
e = 0{,}016708634 - 0{,}000042037\,T - 0{,}0000001267\,T^2
$$

Persamaan pusat:

$$
C = (1{,}914602 - 0{,}004817T - 0{,}000014T^2)\sin M + (0{,}019993 - 0{,}000101T)\sin 2M + 0{,}000289\sin 3M
$$

Jarak (AU) dan bujur tampak (dengan nutasi dan aberasi):

$$
R = \frac{1{,}000001018\,(1-e^2)}{1 + e\cos(M + C)},\qquad
\lambda_{\odot} = L_0 + C + \Delta\psi - \frac{20{,}4898''}{R}
$$

### 6.3 Posisi Bulan (ELP-2000/82 ringkas, Meeus Bab 47)

Argumen fundamental $`L'`$ (bujur rata-rata), $`D`$ (elongasi rata-rata), $`M`$ (anomali Matahari), $`M'`$ (anomali Bulan), $`F`$ (argumen lintang) berupa polinomial derajat 4 dalam $`T`$. Faktor eksentrisitas $`E = 1 - 0{,}002516\,T - 0{,}0000074\,T^2`$.

$$
\Sigma l = \sum_{i=1}^{60} l_i\,E^{|m_i|}\sin(d_iD + m_iM + m'_iM' + f_iF) + 3958\sin A_1 + 1962\sin(L'-F) + 318\sin A_2
$$

$$
\Sigma r = \sum_{i=1}^{60} r_i\,E^{|m_i|}\cos(d_iD + m_iM + m'_iM' + f_iF)
$$

$$
\Sigma b = \sum_{i=1}^{60} b_i\,E^{|m_i|}\sin(\cdots) - 2235\sin L' + 382\sin A_3 + 175\sin(A_1-F) + 175\sin(A_1+F) + 127\sin(L'-M') - 115\sin(L'+M')
$$

$$
\lambda_{\mathrm{B}} = L' + \frac{\Sigma l}{10^6} + \Delta\psi,\qquad
\beta_{\mathrm{B}} = \frac{\Sigma b}{10^6},\qquad
\Delta = 385000{,}56 + \frac{\Sigma r}{1000}\ \text{km},\qquad
\pi = \arcsin\frac{6378{,}14}{\Delta}
$$

### 6.4 Nutasi & Kemiringan Ekliptika (Meeus Bab 22, versi ringkas ±0,5″)

$$
\Delta\psi = -17{,}20''\sin\Omega - 1{,}32''\sin 2L - 0{,}23''\sin 2L' + 0{,}21''\sin 2\Omega
$$

$$
\Delta\varepsilon = 9{,}20''\cos\Omega + 0{,}57''\cos 2L + 0{,}10''\cos 2L' - 0{,}09''\cos 2\Omega
$$

$$
\varepsilon = 23^\circ 26' 21{,}448'' - 46{,}8150''T - 0{,}00059''T^2 + 0{,}001813''T^3 + \Delta\varepsilon
$$

### 6.5 Transformasi Koordinat (Meeus Bab 12 & 13)

Ekliptika → ekuator:

$$
\alpha = \mathrm{atan2}(\sin\lambda\cos\varepsilon - \tan\beta\sin\varepsilon,\ \cos\lambda),\qquad
\delta = \arcsin(\sin\beta\cos\varepsilon + \cos\beta\sin\varepsilon\sin\lambda)
$$

Waktu sideris tampak Greenwich dan sudut jam lokal ($`L`$ = bujur timur positif):

$$
\theta_0 = 280{,}46061837 + 360{,}98564736629\,(JD - 2451545) + 0{,}000387933\,T^2 - \frac{T^3}{38710000} + \Delta\psi\cos\varepsilon
$$

$$
H = \theta_0 + L - \alpha
$$

Tinggi benda langit:

$$
h = \arcsin(\sin\varphi\sin\delta + \cos\varphi\cos\delta\cos H)
$$

### 6.6 Persamaan Nonlinier yang Dicari Akarnya

**Persamaan (1) — Ijtimak:** selisih bujur dibungkus ke rentang (−180°, 180°]:

$$
f(t) = \mathrm{wrap}\big(\lambda_{\mathrm{B}}(t) - \lambda_{\odot}(t)\big) = \big[(\lambda_{\mathrm{B}} - \lambda_{\odot} + 180) \bmod 360\big] - 180 = 0
$$

**Persamaan (2) — Terbenam Matahari:** dengan semidiameter $`s_{\odot} = 959{,}63''/R`$ dan elevasi pengamat $`e`$ (meter):

$$
h_0 = -\left(34' + s_{\odot} + 1{,}76'\sqrt{e}\right),\qquad g(t) = h_{\odot}(t) - h_0 = 0
$$

### 6.7 Tinggi Hilal & Elongasi

**Koreksi paralaks (toposentrik, Meeus Bab 40):**

$$
u = \arctan(0{,}99664719\tan\varphi),\quad
\rho\sin\varphi' = 0{,}99664719\sin u + \tfrac{e}{6378140}\sin\varphi,\quad
\rho\cos\varphi' = \cos u + \tfrac{e}{6378140}\cos\varphi
$$

$$
\Delta\alpha = \mathrm{atan2}\big(-\rho\cos\varphi'\sin\pi\sin H,\ \cos\delta - \rho\cos\varphi'\sin\pi\cos H\big)
$$

$$
\delta' = \mathrm{atan2}\big((\sin\delta - \rho\sin\varphi'\sin\pi)\cos\Delta\alpha,\ \cos\delta - \rho\cos\varphi'\sin\pi\cos H\big)
$$

$$
h_\text{topo} = h(\varphi,\ \delta',\ H - \Delta\alpha)
$$

**Refraksi Saemundsson (Meeus Bab 16)**, berlaku untuk $`h > -1^\circ`$ (selain itu 0):

$$
R = \frac{1{,}02'}{\tan\left(h + \dfrac{10{,}3}{h + 5{,}11}\right)},\qquad h_\text{obs} = h_\text{topo} + R
$$

**Elongasi geosentrik Bulan–Matahari:**

$$
\cos\psi = \sin\delta_{\mathrm{B}}\sin\delta_{\odot} + \cos\delta_{\mathrm{B}}\cos\delta_{\odot}\cos(\alpha_{\mathrm{B}} - \alpha_{\odot})
$$

### 6.8 Kriteria MABIMS

$$
\text{Hilal memenuhi} \iff h_\text{obs} \ge 3^\circ \ \wedge\ \psi \ge 6{,}4^\circ
$$

Jika **minimal satu** titik grid Indonesia memenuhi pada petang 29 Hijriah → tanggal 1 jatuh esok hari; jika tidak → **istikmal** (bulan digenapkan 30 hari).

### 6.9 Metode Numerik

**Biseksi** — berhenti saat $`b - a \le 2\,\text{tol}`$:

$$
x_k = \frac{a + b}{2}
$$

**Regula Falsi** — berhenti saat $`|x_k - x_{k-1}| \le \text{tol}`$:

$$
x_k = b - f(b)\,\frac{b - a}{f(b) - f(a)}
$$

**Secant** — berhenti saat $`|x_{k+1} - x_k| \le \text{tol}`$:

$$
x_{k+1} = x_k - f(x_k)\,\frac{x_k - x_{k-1}}{f(x_k) - f(x_{k-1})}
$$

**ITP (Interpolate–Truncate–Project)** — Oliveira & Takahashi (2021), parameter bawaan $`\kappa_1 = 0{,}2/(b-a)`$, $`\kappa_2 = 2`$, $`n_0 = 1`$:

$$
n_{1/2} = \left\lceil \log_2\frac{b-a}{2\,\text{tol}} \right\rceil,\qquad n_{\max} = n_{1/2} + n_0
$$

Pada iterasi ke-$`j`$:

1. **Interpolate:** $`\displaystyle x_f = \frac{y_b\,a - y_a\,b}{y_b - y_a}`$, $`\quad x_{1/2} = \frac{a+b}{2}`$
2. **Truncate:** $`\delta = \kappa_1 (b-a)^{\kappa_2}`$, $`\sigma = \mathrm{sign}(x_{1/2} - x_f)`$

$$
x_t = \begin{cases} x_f + \sigma\delta, & \delta \le |x_{1/2} - x_f| \\ x_{1/2}, & \text{lainnya} \end{cases}
$$

3. **Project:** $`r = \text{tol}\cdot 2^{\,n_{\max} - j} - \dfrac{b-a}{2}`$

$$
x_\text{ITP} = \begin{cases} x_t, & |x_t - x_{1/2}| \le r \\ x_{1/2} - \sigma r, & \text{lainnya} \end{cases}
$$

4. **Update interval** berdasarkan tanda $`f(x_\text{ITP})`$; berhenti saat $`b - a \le 2\,\text{tol}`$. Dijamin selesai dalam paling banyak $`n_{\max}`$ iterasi.

### 6.10 Ukuran Evaluasi

$$
e = t_\text{program} - t_\text{acuan},\qquad
\overline{|e|} = \frac{1}{N}\sum_{i=1}^{N} |e_i|
$$

**Iterasi sampai toleransi:** $`n^* = \min\{k : |x_k - x^*| \le \text{tol}\}`$, dengan akar acuan $`x^*`$ dihitung memakai Biseksi bertoleransi $`10^{-9}`$ hari.

---

## 7. Detail Teknis

### 7.1 Skrip Utama

#### `hisab_main.m`

| Aspek | Keterangan |
|---|---|
| **Fungsi** | Skrip eksperimen utama: uji model, validasi 1447 H, prediksi 1448 H, perbandingan metode, grafik 1–5. |
| **Input** | Data internal: tanggal ijtimak, waktu ijtimak BMKG, ketetapan Kemenag & KHGT, koordinat 7 kota, data BMKG 17 kota-tanggal. |
| **Output** | Tabel di Command Window + `grafik1`–`grafik5` (PNG). |

**Cara kerja:**
1. **Inisialisasi** — `clear; clc; close all`, set global `DT_DETIK = 69.184` (32,184 s + 37 detik kabisat), `TOL = 0.01/86400`.
2. **Bagian 1** — menghitung posisi Bulan pada 12 Apr 1992 0h TT dan membandingkannya dengan Contoh 47.a Meeus; lalu membandingkan bujur Bulan & Matahari dengan nilai JPL Horizons pada saat ijtimak 2026.
3. **Bagian 2 & 3** — untuk 4 peristiwa: (a) cari akar `f_ijtimak` dengan `itp` pada [t₀−1, t₀+1] hari; (b) bandingkan dengan BMKG (WIB); (c) panggil `rentang_indonesia` (grid 1°) pada malam 29 Hijriah; (d) jika `R.lolos > 0` maka tanggal 1 = besok, selain itu istikmal; (e) hari dalam pekan dihitung dengan `mod(floor(JD + 1.5), 7)`.
4. **Tabel kota** — untuk 17 kota-tanggal: waktu terbenam dicari dengan ITP pada jendela 17:00–19:30 waktu lokal, lalu `data_hilal` menghitung tinggi & elongasi; selisih terhadap BMKG dirata-rata.
5. **Bagian 4** — akar acuan diperoleh dengan Biseksi (tol 10⁻⁹ hari); keempat metode dijalankan pada interval ±1, ±3, ±7 hari, dan `iter_sampai` menghitung iterasi pertama yang galatnya ≤ 0,01 s. Juga uji sensitivitas `k1 ∈ {0,2; 0,05; 0,01; 0,001}/(b−a)`.
6. **Bagian 5** — membuat grafik dengan `plot`, `semilogy`, `bar`, `contourf` dan menyimpan dengan `print('-dpng', ...)`.

#### `hisab_tambahan.m`

| Aspek | Keterangan |
|---|---|
| **Fungsi** | Analisis tambahan untuk paper (Minggu 15): validasi vs JPL Horizons, uji metode pada `g(t)`, dan perbaikan grafik. |
| **Input** | `horizons_ijtimak.csv` + data kota internal. |
| **Output** | Tabel Bagian A–C + `grafik3b`, `grafik4b`, `grafik5b`, `grafik6`, `grafik7`, `grafik8` (PNG, 150 dpi). |

**Cara kerja:**
1. **Bagian A** — membaca CSV (`dlmread`, lewati baris judul). Untuk setiap peristiwa, selisih bujur Horizons `λ☾ − λ☉` diinterpolasi dengan **spline kubik** (`interp1(..., 'spline')`), lalu akarnya dicari dengan ITP (tol 0,01/60 menit). Hasilnya dibandingkan dengan akar program dan BMKG. Galat rata-rata bujur Bulan/Matahari program pada tiap titik data juga dihitung (detik busur).
2. **Bagian B** — 17 kota-tanggal × 3 jendela waktu lokal ([17; 19,5], [15; 21], [12; 24] jam) × 4 metode. Dicatat: iterasi sampai 0,01 s, iterasi saat kriteria henti tercapai, jumlah evaluasi fungsi `nfev`, dan galat akhir. Juga menghitung kasus gagal (`NaN`).
3. **Bagian C** — mengulang perbandingan pada `f(t)` untuk grafik 3b.
4. **Bagian D** — membuat grafik versi rapi (label nilai pada batang, barh dengan label kota+tanggal, garis toleransi, peta kontur dengan `daspect`).

---

### 7.2 Metode Numerik (Pencari Akar)

Keempat fungsi memiliki **antarmuka seragam** agar mudah dibandingkan:

```octave
[x, iter, riwayat, nfev] = metode(f, a, b, tol, ...)
```

| Output | Arti |
|---|---|
| `x` | Akar hampiran |
| `iter` | Jumlah iterasi saat kriteria henti tercapai |
| `riwayat` | Vektor hampiran tiap iterasi (untuk analisis konvergensi) |
| `nfev` | Jumlah total evaluasi fungsi (termasuk `f(a)` dan `f(b)`) |

| Berkas | Tipe | Kriteria Henti | Cara Kerja |
|---|---|---|---|
| **`itp.m`** | Tertutup (bracketing) | `b − a ≤ 2·tol` (dijamin ≤ `n_max` iterasi) | Menyamakan arah tanda (`s = −1` jika `f(a) > 0`) sehingga `ya < 0 < yb`. Tiap iterasi menghitung titik regula falsi `x_f`, menggesernya ke arah titik tengah sejauh `δ = k1·(b−a)^k2` (*truncate*), lalu memproyeksikannya agar berjarak ≤ `r` dari titik tengah (*project*). Interval diperbarui sesuai tanda `f(x_ITP)`. Parameter opsional `k1`, `k2`, `n0`. |
| **`biseksi.m`** | Tertutup | `b − a ≤ 2·tol` atau `maxit = 200` | Membagi dua interval; mempertahankan subinterval dengan `fa·fx ≤ 0`. Keluaran akhir = titik tengah interval terakhir. |
| **`regula_falsi.m`** | Tertutup | `|x_baru − x_lama| ≤ tol`, `fx == 0`, atau `maxit = 200` | Titik potong garis lurus antara `(a, fa)` dan `(b, fb)` dengan sumbu-x; interval diperbarui sesuai tanda. |
| **`secant.m`** | Terbuka | `|x_(k+1) − x_k| ≤ tol`, `f1 == f0`, atau `maxit = 200` | Memakai dua titik terakhir (tidak menjamin akar tetap terkurung). `a`, `b` dipakai sebagai tebakan awal `x0`, `x1`. |

> [!NOTE]
> Fungsi `biseksi`, `regula_falsi`, dan `itp` akan memanggil `error(...)` jika `f(a)` dan `f(b)` bertanda sama. `secant` tidak memeriksa tanda.

---

### 7.3 Persamaan Nonlinier & Data Hilal

| Berkas | Signature | Fungsi | Cara Kerja |
|---|---|---|---|
| **`f_ijtimak.m`** | `y = f_ijtimak(JD_UT)` | Fungsi yang akarnya waktu ijtimak (persamaan 1). | Memanggil `posisi_bulan` dan `posisi_matahari`, lalu mengembalikan `mod(λ☾ − λ☉ + 180, 360) − 180`. Pembungkusan ke (−180°, 180°] membuat fungsi kontinu dan berubah tanda tepat di ijtimak. |
| **`g_terbenam.m`** | `y = g_terbenam(JD_UT, phi, lon, elev)` | Fungsi yang akarnya waktu terbenam Matahari (persamaan 2). | Hitung `λ☉, R, ε, Δψ` → konversi ke `(α, δ)` → sudut jam `H = θ₀ + lon − α` → `h☉`. Kurangi dengan `h₀ = −(34′ + semidiameter + 1,76′√elev)`. `elev` bawaan 0 m. |
| **`data_hilal.m`** | `[h_obs, h_topo, elong] = data_hilal(JD_UT, phi, lon, elev)` | Menghitung tinggi hilal dan elongasi pada waktu tertentu (biasanya saat terbenam). | (1) Posisi Bulan → `(α, δ)` → `H`. (2) Koreksi paralaks toposentrik (Meeus Bab 40) memakai `ρ sin φ′`, `ρ cos φ′`, menghasilkan `Δα` dan `δ′`. (3) `h_topo` dari `tinggi_benda`. (4) `h_obs = h_topo + refraksi(h_topo)` — definisi yang cocok dengan tabel BMKG. (5) Elongasi geosentrik dari `(α, δ)` Bulan dan Matahari. |

---

### 7.4 Model Posisi Astronomi

| Berkas | Signature | Fungsi | Cara Kerja |
|---|---|---|---|
| **`posisi_bulan.m`** | `[lam, beta, jarak, paralaks, eps, dpsi] = posisi_bulan(JD_UT)` | Posisi tampak Bulan (ELP-2000/82 ringkas, Meeus Bab 47). | Tabel suku dibaca **sekali** dari CSV dan di-*cache* dengan variabel `persistent TLR TB`. Konversi UT → TT memakai `DT_DETIK`. Hitung argumen `L′, D, M, M′, F, A1, A2, A3, E`. Jumlahan 60 suku dilakukan secara **vektorisasi** (`TLR(:,1:4) * arg`) dengan faktor `E^|m|`. Tambahkan suku Venus, Jupiter, dan pepatan Bumi, lalu nutasi. Paralaks horizontal `π = asin(6378,14/Δ)`. |
| **`posisi_matahari.m`** | `[lam, R, eps, dpsi] = posisi_matahari(JD_UT)` | Bujur ekliptika tampak Matahari dan jarak Bumi–Matahari (AU). | Rumus ketelitian rendah Meeus Bab 25 (±0,01°): `L₀`, `M`, `e`, persamaan pusat `C`, anomali benar `v`, jarak `R`; ditambah nutasi `Δψ` dan dikurangi aberasi `20,4898″/R`. |
| **`nutasi.m`** | `[dpsi, eps] = nutasi(T)` | Nutasi bujur dan kemiringan ekliptika sejati. | Versi ringkas Meeus Bab 22 (4 suku, ±0,5″) dari `Ω`, `L`, `L′`. `ε = ε₀ + Δε`. |
| **`ekliptika_ke_ekuator.m`** | `[ra, dec] = ekliptika_ke_ekuator(lam, beta, eps)` | Konversi koordinat ekliptika → ekuator (Meeus Bab 13). | Rumus `atan2` untuk asensiorekta (dinormalkan 0–360°) dan `asin` untuk deklinasi. |
| **`waktu_sideris.m`** | `th = waktu_sideris(JD_UT, dpsi, eps)` | Waktu sideris tampak Greenwich (Meeus Bab 12). | Waktu sideris rata-rata + persamaan ekuinoks `Δψ·cos ε`, di-*mod* 360°. |
| **`tinggi_benda.m`** | `h = tinggi_benda(phi, dec, H)` | Tinggi benda langit. | `asind(sin φ sin δ + cos φ cos δ cos H)`. |
| **`refraksi.m`** | `R = refraksi(h)` | Refraksi atmosfer (derajat) untuk tinggi sejati `h`. | Rumus Saemundsson; untuk `h ≤ −1°` dikembalikan 0 agar tidak singular. |

---

### 7.5 Utilitas Waktu & Evaluasi

| Berkas | Signature | Fungsi | Cara Kerja |
|---|---|---|---|
| **`jd_kalender.m`** | `JD = jd_kalender(thn, bln, tgl, jam)` | Tanggal Gregorius (UT) → Julian Day. | Rumus Meeus Bab 7; `jam` boleh desimal (12.5 = 12:30). |
| **`datevec_jd.m`** | `[thn, bln, tgl] = datevec_jd(JD)` | Julian Day → tanggal Gregorius. | Algoritma kebalikan Meeus Bab 7 (Z, F, α, A, B, C, D, E). Dipakai untuk menampilkan tanggal 1 bulan Hijriah. |
| **`jd_ke_jam.m`** | `s = jd_ke_jam(JD, zona)` | JD (UT) → teks `"hh:mm:ss.ss"` pada zona waktu tertentu. | `mod(JD + 0.5 + zona/24, 1) * 24` lalu dipecah jam-menit-detik. Zona: 0 = UT, 7 = WIB, 8 = WITA, 9 = WIT. |
| **`iter_sampai.m`** | `n = iter_sampai(riwayat, akar, tol)` | Iterasi pertama yang memenuhi `|x_k − akar| ≤ tol`. | `find(..., 1)`; mengembalikan `NaN` jika toleransi tidak pernah tercapai. Ini memungkinkan perbandingan metode yang **adil** walau kriteria hentinya berbeda-beda. |
| **`rentang_indonesia.m`** | `R = rentang_indonesia(thn, bln, tgl, langkah)` | Peta tinggi hilal & elongasi saat Matahari terbenam di seluruh Indonesia. | Grid lintang −11..6 dan bujur 95..141 dengan resolusi `langkah` (bawaan 1°). Zona waktu ditentukan dari bujur (< 114° WIB, < 126° WITA, selainnya WIT). Untuk tiap titik: ITP mencari waktu terbenam (tol 1 s) pada 17:00–19:30 lokal → `data_hilal`. Mengembalikan struct `R` berisi `lat, lon, H, E, hmin, hmax, emin, emax, lolos` (jumlah titik memenuhi MABIMS). |

---

### 7.6 Berkas Data

| Berkas | Format Kolom | Sumber | Keterangan |
|---|---|---|---|
| **`moon_lr.csv`** | `D, M, M', F, koef_bujur (Σl), koef_jarak (Σr)` | Tabel 47.A Meeus via PyMeeus 0.5.12 | 60 baris; koefisien bujur dalam 10⁻⁶ derajat, jarak dalam 10⁻³ km. |
| **`moon_b.csv`** | `D, M, M', F, koef_lintang (Σb)` | Tabel 47.B Meeus via PyMeeus 0.5.12 | 60 baris; koefisien lintang dalam 10⁻⁶ derajat. |
| **`horizons_ijtimak.csv`** | `peristiwa, tahun, bulan, tanggal, menit_UTC_sejak_00, λ_bulan, λ_matahari` | JPL Horizons API, kuantitas 31 (ObsEcLon/ObsEcLat), pusat `500@399` (geosentris), langkah 2 menit, diambil 26 Nov 2026 | Baris pertama adalah komentar judul. 4 peristiwa × ±13 titik di sekitar ijtimak. |

---

### 7.7 Berkas Keluaran

| Berkas | Dihasilkan oleh | Isi |
|---|---|---|
| `grafik1_fungsi_ijtimak.png` | `hisab_main` | Kurva `f(t)` ±2 hari di sekitar ijtimak Ramadan 1447 H |
| `grafik2_konvergensi.png` | `hisab_main` | Galat \|t_k − t*\| vs iterasi (semilog), interval ±3 hari |
| `grafik3_lebar_interval.png` | `hisab_main` | Rata-rata iterasi vs lebar interval (versi awal) |
| `grafik3b_lebar_interval.png` | `hisab_tambahan` | Versi perbaikan grafik 3 (sumbu-y penuh, label nilai) |
| `grafik4_tinggi_hilal.png` | `hisab_main` | Tinggi hilal program vs BMKG (batang vertikal) |
| `grafik4b_tinggi_hilal.png` | `hisab_tambahan` | Versi perbaikan grafik 4 (batang horizontal, label kota+tanggal) |
| `grafik5_peta_hilal_2027.png` | `hisab_main` | Peta kontur tinggi hilal 7 Feb 2027 |
| `grafik5b_peta_hilal_2027.png` | `hisab_tambahan` | Versi rapi grafik 5 untuk paper |
| `grafik6_selisih_horizons.png` | `hisab_tambahan` | Selisih ijtimak program & BMKG terhadap Horizons |
| `grafik7_metode_terbenam.png` | `hisab_tambahan` | Rata-rata iterasi pada `g(t)` untuk 3 interval |
| `grafik8_konvergensi_terbenam.png` | `hisab_tambahan` | Konvergensi `g(t)` Jakarta 18 Feb 2026, interval 12–24 WIB |
| `output_hisab_main.txt` | `hisab_main` | Log lengkap Command Window (waktu jalan ±58 s) |
| `output_hisab_tambahan.txt` | `hisab_tambahan` | Log lengkap Command Window (waktu jalan ±30 s) |

---

### 7.8 Konvensi & Konstanta Global

| Konvensi / Konstanta | Nilai | Keterangan |
|---|---|---|
| `DT_DETIK` (global) | `69.184` s | ΔT = TT − UTC = 32,184 s + 37 detik kabisat. **Harus** dideklarasikan `global` sebelum memanggil `posisi_bulan`/`posisi_matahari`. |
| `TOL` | `0.01/86400` hari | Toleransi 0,01 detik |
| Satuan waktu | Julian Day (UT) | Semua fungsi menerima JD dalam UT; konversi ke TT dilakukan di dalam model posisi |
| Satuan sudut | derajat | Konversi ke radian dilakukan secara lokal (`deg2rad`, `sind`, `cosd`, ...) |
| Lintang `phi` | + Lintang Utara | Lintang Selatan bernilai negatif |
| Bujur `lon` | + Bujur Timur | |
| Elevasi `elev` | meter, bawaan 0 | Memengaruhi kerendahan ufuk & paralaks |
| Jari-jari ekuator Bumi | 6378,14 km | Untuk paralaks horizontal Bulan |
| Kriteria MABIMS | `h ≥ 3°`, `elongasi ≥ 6,4°` | Di `rentang_indonesia.m` |
| Akar acuan | Biseksi, tol `1e-9` hari | Untuk menghitung galat sebenarnya |

---

## 8. Referensi

1. Meeus, J. (1998). *Astronomical Algorithms* (2nd ed.). Willmann-Bell.
2. Oliveira, I. F. D., & Takahashi, R. H. C. (2021). An enhancement of the bisection method average performance preserving minmax optimality. *ACM Transactions on Mathematical Software*, 47(1), 1–24.
3. Chapront-Touzé, M., & Chapront, J. (1983). The lunar ephemeris ELP 2000. *Astronomy & Astrophysics*, 124, 50–62.
4. Jet Propulsion Laboratory. (2025). *Horizons System Manual* (versi 4.98d). NASA JPL Solar System Dynamics. https://ssd.jpl.nasa.gov/horizons/manual.html
5. Salazar, D. (2022). *PyMeeus: Library of astronomical algorithms in Python* (versi 0.5.12). https://github.com/architest/pymeeus
6. Northrop, P. J. (2026). *itp: The Interpolate, Truncate, Project (ITP) root-finding algorithm* (paket R versi 1.2.2). CRAN.
7. BMKG. *Informasi Prakiraan Hilal* & *Peta Ketinggian Hilal 2027*.

Daftar pustaka lengkap tersedia di [D_1_PNL_3.docx](D_1_PNL_3.docx).

---

## 9. Lisensi

Didistribusikan di bawah **Lisensi MIT**. Lihat berkas [LICENSE](LICENSE) untuk detail.

<div align="center">

**© Kelompok 1 - Kelas 2025D** — Metode Numerik
<p> Program Studi Informatika </p>
<p> Fakultas Teknologi Informasi dan Sains Data </p>
<p> Universitas Sebelas Maret </p>
<p> 2026 </p>

</div>
