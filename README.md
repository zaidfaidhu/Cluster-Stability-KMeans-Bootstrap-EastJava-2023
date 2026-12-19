<div align="center">

<!-- Gambar Sampul / Banner -->
<img src="Sampul Mini Project Kelompok 12.png" alt="Cover Project" width="100%">

# Mini Project Pemrograman Statistika - Kelompok 12

### Evaluasi Stabilitas Hasil Clustering K-Means Menggunakan Resampling Bootstrap pada Pengelompokan Kabupaten/Kota di Provinsi Jawa Timur Berdasarkan Indikator Sosial Ekonomi Tahun 2023

[![R Version](https://img.shields.io/badge/R-4.3%2B-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![Quarto](https://img.shields.io/badge/Quarto-Document-75AADB?style=for-the-badge&logo=quarto&logoColor=white)](https://quarto.org/)
[![Topic](https://img.shields.io/badge/Data_Mining-Clustering-darkgreen?style=for-the-badge)](https://github.com/)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](https://github.com/)

---

<p align="justify">
Repositori ini berisi proyek analisis klasterisasi K-Means dengan pendekatan Bootstrap Resampling untuk mengevaluasi stabilitas pengelompokan kabupaten/kota di Provinsi Jawa Timur berdasarkan indikator sosial ekonomi tahun 2023. Proyek ini dikembangkan sebagai bagian dari tugas Mini Project Pemrograman Statistika (STA2561), Sekolah Pascasarjana IPB University.
</p>

</div>

---

## 📌 Daftar Isi
- [Pendahuluan](#-pendahuluan)
- [Latar Belakang](#-latar-belakang)
- [Tujuan Penelitian](#-tujuan-penelitian)
- [Data dan Variabel](#-data-dan-variabel)
- [Metodologi Penelitian](#️-metodologi-penelitian)
- [A. Persiapan Data](#a-persiapan-data)
- [B. Statistik Deskriptif dan Eksplorasi Data](#b-statistik-deskriptif-dan-eksplorasi-data)
- [C. Prapemrosesan dan Uji Kecenderungan Kluster](#c-prapemrosesan-dan-uji-kecenderungan-kluster)
- [D. Klasterisasi K-Means](#d-klasterisasi-k-means)
- [E. Resampling dengan Bootstrap](#e-resampling-dengan-bootstrap)
- [F. Evaluasi Kestabilan Hasil Pengelompokan](#f-evaluasi-kestabilan-hasil-pengelompokan)
- [Kesimpulan dan Saran](#-kesimpulan-dan-saran)
- [Manfaat Penelitian](#-manfaat-penelitian)
- [Struktur Repositori](#-struktur-repositori)
- [Langkah Instalasi dan Penggunaan](#-langkah-instalasi-dan-penggunaan)
- [Tim Penyusun](#-tim-penyusun)
- [Referensi](#-referensi)

---

# 📖 **Pendahuluan**

Proyek ini mengelompokkan **38 kabupaten/kota di Provinsi Jawa Timur** berdasarkan **enam indikator sosial ekonomi tahun 2023** menggunakan metode ***K-Means***, kemudian **mengevaluasi kestabilan hasil pengelompokan** tersebut dengan ***resampling bootstrap*** (B = 1.000). Hasilnya menunjukkan wilayah mana yang konsisten berada pada kelompoknya dan wilayah mana yang berada di perbatasan antarkluster.

---

# 💡 **Latar Belakang**

Kemiskinan masih menjadi persoalan sosial ekonomi di Indonesia. Jawa Timur, sebagai provinsi dengan jumlah penduduk miskin terbesar, memperlihatkan perbedaan karakteristik kesehatan, pendidikan, dan ekonomi yang cukup lebar antarkabupaten/kota. Karena itu, kebijakan daerah tidak dapat diseragamkan dan membutuhkan pemetaan karakteristik wilayah.

**Analisis klaster** digunakan untuk mengelompokkan wilayah yang mirip. Salah satu metodenya, **K-Means**, membentuk kelompok berdasarkan kedekatan jarak ke pusat kelompok (*centroid*). Namun hasilnya dapat berubah bila data atau sampel yang digunakan berbeda. Oleh karena itu, hasil pengelompokan perlu diuji kestabilannya.

**Bootstrap** (pengambilan sampel ulang dengan pengembalian) digunakan untuk menjawab pertanyaan tersebut: *apakah keanggotaan kluster tetap konsisten ketika data diganggu (diresampling)?* Kestabilan diukur dengan indeks Jaccard (per kluster), *Adjusted Rand Index*/ARI, *Fowlkes-Mallows Index*/FMI, dan *Variation of Information*/VI (keseluruhan), serta proporsi konsistensi penempatan (per wilayah).

---

# 🎯 **Tujuan Penelitian**

1️⃣ **Mengelompokkan** kabupaten/kota di Jawa Timur berdasarkan indikator sosial ekonomi menggunakan **K-Means**.  
2️⃣ **Mengevaluasi kestabilan** hasil pengelompokan menggunakan **resampling bootstrap**.

---

# 📊 **Data dan Variabel**

| 📌 **Sumber Data:** Badan Pusat Statistik (BPS) Provinsi Jawa Timur<br>📅 **Tahun:** 2023<br>📍 **Unit Analisis:** 38 kabupaten/kota (29 kabupaten dan 9 kota)<br>🧩 **Variabel:** 6 indikator sosial ekonomi (X1–X6) |
| --- |

### Variabel

| Kode | Indikator | Satuan | Dimensi |
| ---- | --------- | ------ | ------- |
| X1 | Angka Harapan Hidup (AHH) | Tahun | Kesehatan |
| X2 | Rata-rata Lama Sekolah (RLS) | Tahun | Pendidikan |
| X3 | Angka Melek Huruf (AMH) | % | Pendidikan |
| X4 | Pengeluaran Per Kapita (Makanan dan Non-Makanan) | Rupiah | Daya beli |
| X5 | Persentase Penduduk Miskin | % | Kesejahteraan |
| X6 | Upah Minimum Kabupaten/Kota (UMK) | Rupiah/bulan | Ekonomi |

---

# ⚙️ **Metodologi Penelitian**

```mermaid
flowchart LR
    A[Persiapan Data<br/>missing, duplikat, pencilan] --> B[Eksplorasi Data<br/>deskriptif, distribusi, korelasi]
    B --> C[Prapemrosesan<br/>VIF, Z-score, Hopkins]
    C --> D[K-Means<br/>K optimal, profil, silhouette]
    D --> E[Bootstrap<br/>B = 1.000, label switching]
    E --> F[Evaluasi Kestabilan<br/>kluster, global, wilayah]
```

1. **Persiapan data:** pemeriksaan data hilang dan data ganda serta identifikasi dan penanganan pencilan.
2. **Eksplorasi data:** statistik deskriptif, distribusi dan sebaran data, serta korelasi antarindikator.
3. **Prapemrosesan dan uji kecenderungan kluster:** uji multikolinearitas (VIF), standarisasi data (Z-score), serta uji kecenderungan kluster dengan Statistik Hopkins.
4. **Klasterisasi K-Means:** penentuan jumlah kluster optimal (Elbow, Silhouette, Gap Statistic), pembentukan dan profilisasi kluster, validasi internal awal dengan silhouette.
5. **Resampling bootstrap:** rancangan simulasi, penanganan *label switching*, dan pengukuran kesesuaian (ARI, FMI, VI).
6. **Evaluasi kestabilan:** kestabilan tiap kluster, keseluruhan, dan tiap wilayah.

**Ringkasan metode**

| Metode | Peran dalam analisis |
| ------ | -------------------- |
| **K-Means** | Metode partisi (non-hierarki): membagi objek ke K kluster dengan meminimalkan jarak kuadrat ke *centroid* |
| **Bootstrap** | Mengambil sampel ulang berukuran n = 38 dengan pengembalian sebanyak B kali untuk melihat konsistensi hasil |
| **Indeks Jaccard** | Mencocokkan label kluster bootstrap dengan kluster asli dan mengukur kestabilan tiap kluster (Hennig, 2007) |
| **ARI** | Kesamaan dua partisi yang dikoreksi kebetulan (−1 s.d. 1; mendekati 1 berarti konsisten) |

Kriteria kestabilan Jaccard (Hennig, 2007): **sangat stabil** (≥ 0,85), **stabil** (0,75–0,85), **meragukan** (0,60–0,75), **tidak stabil** (< 0,60).

---

## A. Persiapan Data

**Pemeriksaan data hilang dan ganda.** Tidak ditemukan nilai hilang (0 sel) maupun baris atau nama wilayah ganda (0), sehingga tidak diperlukan imputasi atau penghapusan observasi. Seluruh 38 baris adalah wilayah administratif unik.

**Identifikasi pencilan.** Dua pendekatan dipakai: (1) univariat dengan aturan IQR dan (2) multivariat dengan jarak Mahalanobis kuadrat (batas kritis χ²₀,₉₇₅;₆ = 14,45).

| Indikator | Wilayah pencilan univariat (IQR) |
| --------- | -------------------------------- |
| AMH | Kab. Sampang (84,00) |
| Pengeluaran | Kota Surabaya (Rp2.445.917) |
| % Miskin | Kab. Sampang (21,76) |
| UMK | Kab. Pasuruan, Sidoarjo, Mojokerto, Gresik, dan Kota Surabaya (Rp4,50–4,53 juta) |

<div align="center">
<img src="Image/01_Mahalanobis_Outlier.png" alt="Outlier Multivariat Mahalanobis" width="75%">
</div>

Secara multivariat hanya **Kabupaten Sumenep** yang melampaui batas kritis (D² = 21,38 > 14,45), karena kombinasi RLS rendah (6,34 tahun) dan kemiskinan tinggi (18,70%) dengan pengeluaran per kapita yang relatif tinggi (Rp1.686.980). **Seluruh pencilan tetap dipertahankan** karena mencerminkan kesenjangan riil antarwilayah. Dampaknya terhadap kekokohan kluster dievaluasi pada tahap bootstrap.

---

## B. Statistik Deskriptif dan Eksplorasi Data

### Statistik Deskriptif

| Indikator | Mean | SD | Min | Q1 | Median | Q3 | Max | IQR |
| --------- | ---- | -- | --- | -- | ------ | -- | --- | --- |
| AHH (tahun) | 72,48 | 2,00 | 67,65 | 71,14 | 73,26 | 73,57 | 75,00 | 2,44 |
| RLS (tahun) | 8,71 | 1,50 | 5,96 | 7,87 | 8,20 | 9,90 | 11,63 | 2,03 |
| AMH (%) | 93,66 | 3,92 | 84,00 | 91,25 | 94,50 | 96,00 | 99,00 | 4,75 |
| Pengeluaran per kapita (juta Rp) | 1,30 | 0,38 | 0,74 | 1,04 | 1,18 | 1,58 | 2,45 | 0,54 |
| Penduduk miskin (%) | 10,29 | 4,32 | 3,31 | 7,19 | 9,66 | 12,36 | 21,76 | 5,17 |
| UMK (juta Rp) | 2,69 | 0,79 | 2,11 | 2,16 | 2,26 | 2,83 | 4,53 | 0,67 |

Ketimpangan paling menonjol pada dimensi kemiskinan dan ekonomi: persentase penduduk miskin berkisar **3,31% (Kota Batu)** hingga **21,76% (Kabupaten Sampang)**. Rata-rata UMK (Rp2,69 juta) lebih tinggi daripada median (Rp2,26 juta), menandakan sebaran menceng ke kanan. Perbedaan skala antarindikator menegaskan perlunya standarisasi sebelum menghitung jarak.

### Distribusi dan Sebaran Data

<div align="center">
<img src="Image/02_Distribusi_Indikator.png" alt="Distribusi dan sebaran enam indikator" width="80%">
</div>

Koefisien kemencengan: AHH (−0,90; ke kiri), RLS (0,31; relatif simetris), AMH (−0,79; ke kiri), Pengeluaran (0,99; ke kanan), % Miskin (0,70; ke kanan), UMK (1,55; ke kanan). Sebanyak 76,3% wilayah memiliki AHH di atas 71 tahun dan 81,6% memiliki AMH di atas 90%, tetapi ekor kiri masih ditempati Bondowoso, Probolinggo, dan Pamekasan (AHH terendah) serta Sampang, Situbondo, dan Probolinggo (AMH terendah). Pada UMK, 73,7% wilayah berada di Rp2,8 juta ke bawah, sedangkan lima wilayah industri berada di atas Rp4,5 juta.

### Korelasi Antarindikator

<div align="center">
<img src="Image/03_Matriks_Korelasi.png" alt="Heatmap korelasi Pearson" width="60%">
</div>

Hubungan antarindikator konsisten dengan teori pembangunan manusia:

| Hubungan | r | Interpretasi |
| -------- | - | ------------ |
| RLS – AMH | 0,87 | Searah, kuat |
| RLS – Pengeluaran | 0,79 | Searah, kuat |
| AHH – AMH | 0,78 | Searah, kuat |
| % Miskin – RLS | −0,81 | Berlawanan, kuat |
| % Miskin – AMH | −0,79 | Berlawanan, kuat |
| % Miskin – Pengeluaran | −0,65 | Berlawanan, sedang |
| UMK – indikator lain | \|r\| ≤ 0,53 | Lemah–sedang, memberi dimensi informasi tersendiri |

---

## C. Prapemrosesan dan Uji Kecenderungan Kluster

**Standarisasi.** Seluruh variabel ditransformasi menjadi skor Z agar setiap indikator berkontribusi setara pada jarak Euclidean:

$$Z_{ij} = \frac{X_{ij} - \bar{X}_j}{s_j}$$

**Uji multikolinearitas (VIF).** Semua indikator memiliki VIF < 10 sehingga keenam indikator dipertahankan.

| Indikator | VIF | Toleransi | Keterangan |
| --------- | --- | --------- | ---------- |
| AHH | 2,757 | 0,363 | Memenuhi |
| RLS | 7,173 | 0,139 | Memenuhi |
| AMH | 6,942 | 0,144 | Memenuhi |
| Pengeluaran per kapita | 3,303 | 0,303 | Memenuhi |
| % Penduduk miskin | 3,221 | 0,310 | Memenuhi |
| UMK | 1,507 | 0,664 | Memenuhi |

**Uji kecenderungan kluster (Statistik Hopkins).** Dengan n = 10 titik sampel diperoleh **H = 0,6622**; pada tiga seed berbeda rata-ratanya 0,6542 (rentang 0,6344–0,6659). Seluruh nilai berada di atas 0,50, sehingga data memiliki kecenderungan membentuk kluster, namun dengan separasi **moderat**. Karena itu, evaluasi stabilitas pasca-klasterisasi tetap penting.

---

## D. Klasterisasi K-Means

### 1. Penentuan Jumlah Kluster Optimal

Dievaluasi pada K = 1–10 (`nstart = 50`) dengan tiga kriteria: Elbow (WSS), Average Silhouette Width, dan Gap Statistic (B = 500).

<div align="center">
<img src="Image/04_Penentuan_K_Optimal.png" alt="Penentuan jumlah kluster optimal" width="90%">
</div>

| K | Total WSS | Avg. Silhouette | Gap Statistic | SE(Gap) |
| - | --------- | --------------- | ------------- | ------- |
| 1 | 222,00 | – | 0,2323 | 0,0506 |
| 2 | 123,66 | 0,3700 | 0,1704 | 0,0369 |
| 3 | 79,51 | 0,3681 | 0,2537 | 0,0370 |
| **4** | **63,15** | **0,3748** | **0,2847** | **0,0366** |
| 5 | 53,01 | 0,3903 | 0,2798 | 0,0375 |
| 6 | 45,80 | 0,3705 | 0,2691 | 0,0386 |

WSS turun tajam hingga K = 4 lalu melandai; Gap Statistic mencapai puncak lokal pada K = 4. Silhouette sedikit lebih tinggi pada K = 5 (0,3903), tetapi dengan mempertimbangkan keseimbangan antara kekompakan statistik dan interpretabilitas (memisahkan kawasan industri ber-UMK tinggi dari kelompok kota maju), **K = 4 ditetapkan sebagai jumlah kluster optimal**.

### 2. Pembentukan dan Profilisasi Kluster

K-Means dijalankan pada data terstandarisasi dengan `K = 4`, `nstart = 50`, dan `set.seed(123)`.

**Profil rata-rata indikator (skala asli)**

| Kluster | n | AHH | RLS | AMH (%) | Pengeluaran (Rp) | Miskin (%) | UMK (Rp) |
| ------- | - | --- | --- | ------- | ---------------- | ---------- | -------- |
| 1 – Sentra Industri | 5 | 73,43 | 9,84 | 96,80 | 1.721.897 | 7,93 | 4.517.202 |
| 2 – Perkotaan Maju | 8 | 73,52 | 10,71 | 97,38 | 1.687.866 | 5,70 | 2.662.175 |
| 3 – Agraris Menengah | 17 | 73,09 | 8,29 | 93,82 | 1.129.608 | 10,60 | 2.372.945 |
| 4 – Prioritas Kemiskinan | 8 | 69,53 | 6,88 | 87,62 | 1.017.320 | 15,70 | 2.272.215 |

**Centroid (skala Z-score)**

| Kluster | AHH | RLS | AMH | Pengeluaran | % Miskin | UMK |
| ------- | --- | --- | --- | ----------- | -------- | --- |
| 1 | 0,477 | 0,756 | 0,802 | 1,095 | −0,547 | **2,309** |
| 2 | 0,521 | **1,335** | 0,948 | 1,006 | **−1,063** | −0,041 |
| 3 | 0,309 | −0,277 | 0,042 | −0,447 | 0,072 | −0,408 |
| 4 | **−1,475** | **−1,220** | **−1,539** | −0,740 | **1,251** | −0,535 |

**Keanggotaan kluster**

| Kluster | Anggota | Kabupaten/Kota |
| ------- | ------- | -------------- |
| 1 – Sentra Industri dan Metropolitan | 5 | Kab. Pasuruan, Kab. Sidoarjo, Kab. Mojokerto, Kab. Gresik, Kota Surabaya |
| 2 – Perkotaan Maju | 8 | Kota Kediri, Blitar, Malang, Probolinggo, Pasuruan, Mojokerto, Madiun, Batu |
| 3 – Agraris dan Penyangga Menengah | 17 | Kab. Pacitan, Ponorogo, Trenggalek, Tulungagung, Blitar, Kediri, Malang, Lumajang, Banyuwangi, Jombang, Nganjuk, Madiun, Magetan, Ngawi, Bojonegoro, Tuban, Lamongan |
| 4 – Prioritas Pengentasan Kemiskinan | 8 | Kab. Jember, Bondowoso, Situbondo, Probolinggo, Bangkalan, Sampang, Pamekasan, Sumenep |

### 3. Peta Kluster

<div align="center">
<img src="Image/05_Peta_Kluster_KMeans.png" alt="Peta kluster sosial ekonomi Jawa Timur" width="75%">
</div>

| Warna | Kluster |
| ----- | ------- |
| 🟦 Biru muda | Kluster 1 – Sentra Industri |
| 🟩 Hijau | Kluster 2 – Perkotaan Maju |
| 🟨 Kuning | Kluster 3 – Agraris Menengah |
| 🟥 Merah | Kluster 4 – Prioritas Kemiskinan |

Terlihat **aglomerasi geografis** yang jelas: Kluster 1 membentuk koridor metropolitan Gerbangkertosusila; Kluster 2 berupa kantong perkotaan di tengah wilayah agraris; Kluster 3 mendominasi barat, tengah, dan selatan; sedangkan Kluster 4 terkonsentrasi di **seluruh Pulau Madura** dan **Tapal Kuda bagian timur** (Probolinggo, Situbondo, Bondowoso, Jember).

### 4. Validasi Internal Awal

<div align="center">
<img src="Image/06_Silhouette_PCA.png" alt="Silhouette plot dan proyeksi PCA" width="90%">
</div>

Rata-rata silhouette keseluruhan **0,3748**, termasuk struktur kelompok **lemah** menurut Kaufman dan Rousseeuw (1990). Silhouette per kluster: 0,1684 / 0,4088 / 0,4618 / 0,2848 (terkompak Kluster 3, terendah Kluster 1). Nilai terendah per wilayah dimiliki Kab. Pasuruan (−0,0153, bernilai negatif sehingga berada di perbatasan) dan Kab. Sumenep (0,0478). Dua komponen utama PCA menjelaskan **82,8%** keragaman (PC1 68,3%, PC2 14,4%) dan memperlihatkan beberapa wilayah transisi di dekat batas antarkluster.

---

## E. Resampling dengan Bootstrap

**Rancangan simulasi**

1. Pada setiap iterasi b = 1, 2, …, B ditarik sampel acak berukuran n = 38 **dengan pengembalian** dari matriks terstandarisasi Z.
2. **B = 1.000** ulangan, dengan `set.seed(2026)` untuk reproduksibilitas.
3. K-Means dijalankan dengan spesifikasi identik (K = 4, `nstart = 50`) tanpa standarisasi ulang agar metrik jarak konsisten.

**Penanganan *label switching*.** Penomoran kluster K-Means bersifat arbitrer, sehingga label pada tiap sampel bootstrap tidak dapat dibandingkan langsung dengan label data asli. Masalah ini diatasi dengan dua mekanisme:

- **Pencocokan label** berdasarkan indeks Jaccard maksimum (Hennig, 2007) pada observasi unik yang terpilih di sampel bootstrap ke-b:

$$J(C_k, C_m^{(b)}) = \frac{|C_k \cap C_m^{(b)}|}{|C_k \cup C_m^{(b)}|}$$

- **Metrik global yang invarian terhadap pertukaran label:** ARI, FMI, dan VI.

---

## F. Evaluasi Kestabilan Hasil Pengelompokan

### 1. Kestabilan Tiap Kluster

<div align="center">
<img src="Image/07_Jaccard_per_Kluster.png" alt="Distribusi indeks Jaccard tiap kluster" width="75%">
</div>

| Kluster | Mean | Median | SD | Min | Max | Prop. ≥ 0,75 | Kategori |
| ------- | ---- | ------ | -- | --- | --- | ------------ | -------- |
| 1 – Sentra Industri | 0,7527 | 0,7500 | 0,2719 | 0,0000 | 1,0000 | 59,3% | 🟡 Stabil |
| 2 – Perkotaan Maju | 0,8246 | 0,8571 | 0,1974 | 0,1429 | 1,0000 | 71,1% | 🟡 Stabil |
| 3 – Agraris Menengah | 0,9335 | 1,0000 | 0,0946 | 0,4000 | 1,0000 | 95,9% | 🟢 Sangat Stabil |
| 4 – Prioritas Kemiskinan | 0,9516 | 1,0000 | 0,1340 | 0,0769 | 1,0000 | 94,0% | 🟢 Sangat Stabil |

Kluster 3 dan 4 paling tangguh. Kluster 1 paling bervariasi (SD 0,2719), kemungkinan karena anggotanya sedikit (5 wilayah) dan sensitif terhadap wilayah perbatasan saat resampling.

### 2. Kestabilan Keseluruhan

<div align="center">
<img src="Image/08_Distribusi_ARI_FMI.png" alt="Distribusi ARI dan FMI bootstrap" width="80%">
</div>

| Metrik | Mean | Median | SD | CI 95% Bawah | CI 95% Atas |
| ------ | ---- | ------ | -- | ------------ | ----------- |
| Adjusted Rand Index (ARI) | **0,8719** | 0,8902 | 0,1366 | 0,5161 | 1,0000 |
| Fowlkes-Mallows Index (FMI) | **0,9107** | 0,9237 | 0,0954 | 0,6616 | 1,0000 |
| Variation of Information (VI) | **0,2630** | 0,2339 | 0,2547 | 0,0000 | 0,8602 |

Partisi K-Means dengan K = 4 memiliki **stabilitas global yang tinggi**: ARI dan FMI mendekati 1, sedangkan VI rendah (semakin kecil semakin konsisten). Histogram menunjukkan banyak replikasi berada tepat di nilai 1,0 (partisi identik dengan data asli).

### 3. Kestabilan Tiap Wilayah

<div align="center">
<img src="Image/09_Stabilitas_per_Wilayah.png" alt="Stabilitas keanggotaan 38 kabupaten/kota" width="80%">
</div>

**Sepuluh wilayah dengan stabilitas terendah**

| Kabupaten/Kota | Kluster asli | Stabilitas | Kategori |
| -------------- | ------------ | ---------- | -------- |
| Kota Probolinggo | 2 | 55,3% | 🔴 Wilayah perbatasan (< 75%) |
| Kab. Pasuruan | 1 | 68,0% | 🔴 Wilayah perbatasan (< 75%) |
| Kota Surabaya | 1 | 72,8% | 🔴 Wilayah perbatasan (< 75%) |
| Kab. Sidoarjo | 1 | 78,5% | 🟡 Cukup stabil (75–89%) |
| Kab. Sumenep | 4 | 85,7% | 🟡 Cukup stabil (75–89%) |
| Kota Pasuruan | 2 | 88,5% | 🟡 Cukup stabil (75–89%) |
| Kab. Tulungagung | 3 | 92,0% | 🟢 Sangat konsisten (≥ 90%) |
| Kab. Mojokerto | 1 | 93,5% | 🟢 Sangat konsisten (≥ 90%) |
| Kab. Malang | 3 | 93,9% | 🟢 Sangat konsisten (≥ 90%) |
| Kab. Jombang | 3 | 94,5% | 🟢 Sangat konsisten (≥ 90%) |

- **32 dari 38** wilayah (84,2%) sangat konsisten (≥ 90%), **3** wilayah cukup stabil, dan **3** wilayah berada di bawah 75%.
- **Kota Probolinggo** berjarak 1,64 ke *centroid* Kluster 2 dan 1,96 ke Kluster 3; **Kab. Pasuruan** berjarak 2,46 ke Kluster 1 dan 2,98 ke Kluster 3. Karakter hibrida ini membuat keanggotaannya mudah berpindah ketika komposisi sampel berubah.
- **Kab. Sumenep**, meski pencilan multivariat, tetap stabil (85,7%) di Kluster 4.

---

# ✅ **Kesimpulan dan Saran**

### Kesimpulan

1. **Kesenjangan** antarwilayah paling menonjol pada kemiskinan (3,31% di Kota Batu hingga 21,76% di Kab. Sampang) dan UMK (lima wilayah di atas Rp4,5 juta).
2. **Pendidikan berkaitan kuat dengan kemiskinan**: persentase penduduk miskin berkorelasi negatif kuat dengan RLS dan AMH. Data bebas dari nilai hilang, duplikasi, dan multikolinearitas berat.
3. Data memiliki kecenderungan kluster (Hopkins 0,6622). Berdasarkan Elbow, Silhouette, dan Gap Statistic, **K = 4** dipilih dengan profil **Sentra Industri (5)**, **Perkotaan Maju (8)**, **Agraris Menengah (17)**, dan **Prioritas Pengentasan Kemiskinan (8)**.
4. Walau silhouette awal tergolong lemah (0,3748), bootstrap membuktikan **stabilitas global tinggi** (ARI 0,8719; FMI 0,9107; VI 0,2630).
5. Kluster 3 dan 4 **sangat stabil**; Kluster 1 dan 2 **stabil**.
6. **32 dari 38** wilayah sangat konsisten. Tiga wilayah perbatasan adalah **Kota Probolinggo, Kab. Pasuruan, dan Kota Surabaya**.

### Saran

1. **Kluster Prioritas Kemiskinan** (Madura dan Tapal Kuda): fokus anggaran pada akses dan kualitas pendidikan (RLS, AMH), layanan kesehatan (AHH), serta penguatan ekonomi lokal dan perluasan lapangan kerja.
2. **Kluster Agraris Menengah:** peningkatan nilai tambah sektor unggulan (hilirisasi pertanian dan UMKM) agar daya beli meningkat.
3. **Kluster Sentra Industri dan Perkotaan Maju:** diarahkan sebagai pusat pertumbuhan dan transfer tenaga kerja terampil ke wilayah penyangga, sambil menjaga keseimbangan biaya hidup dan upah.
4. **Penelitian lanjutan:** bandingkan dengan Fuzzy C-Means atau Hierarchical Clustering untuk menangkap wilayah transisi secara lebih fleksibel, dan tambahkan variabel seperti PDRB sektoral, tingkat pengangguran terbuka, atau indikator infrastruktur.

---

# 💎 **Manfaat Penelitian**

Penelitian ini memberi gambaran pengelompokan kabupaten/kota di Jawa Timur berdasarkan kondisi sosial ekonomi **sekaligus tingkat keandalannya**. Informasi kestabilan per wilayah membantu pengambil kebijakan membedakan wilayah yang pasti masuk suatu kelompok dari wilayah perbatasan yang perlu penanganan hibrida, sehingga program pembangunan dapat lebih tepat sasaran.

---

# 📁 **Struktur Repositori**

```text
.
├── Data/                                  # Data BPS Jawa Timur 2023 (38 kab/kota, 6 indikator)
├── Image/                                 # Visualisasi hasil analisis (Gambar 1–9 pada README ini)
│   ├── 01_Mahalanobis_Outlier.png
│   ├── 02_Distribusi_Indikator.png
│   ├── 03_Matriks_Korelasi.png
│   ├── 04_Penentuan_K_Optimal.png
│   ├── 05_Peta_Kluster_KMeans.png
│   ├── 06_Silhouette_PCA.png
│   ├── 07_Jaccard_per_Kluster.png
│   ├── 08_Distribusi_ARI_FMI.png
│   └── 09_Stabilitas_per_Wilayah.png
├── Source Code/                           # Kode R / Quarto (.qmd)
├── Sampul Mini Project Kelompok 12.png    # Banner
├── Laporan_Mini_Project_Kelompok_12.pdf   # Laporan lengkap
└── README.md
```

---

# 🚀 **Langkah Instalasi dan Penggunaan**

**Prasyarat:** [R](https://www.r-project.org/) ≥ 4.3, [Quarto](https://quarto.org/), dan RStudio (disarankan).

```bash
# 1. Clone repositori
git clone https://github.com/<username>/<nama-repo>.git
cd <nama-repo>

# 2. Render dokumen Quarto
quarto render "Source Code/<nama-file>.qmd"
```

```r
# 3. Paket R (sesuaikan dengan library() pada kode Anda)
install.packages(c("tidyverse", "cluster", "factoextra", "mclust",
                   "fpc", "car", "hopkins", "corrplot", "sf"))
```

**Reproduksibilitas:** K-Means awal memakai `set.seed(123)`, `nstart = 50`; Gap Statistic memakai B = 500; simulasi bootstrap memakai `set.seed(2026)`, B = 1.000, K = 4, `nstart = 50`.

---

# 👥 **Tim Penyusun**

| Nama | NIM |
| ---- | --- |
| Kandi Dwi Pratiwi | X1005261004 |
| Zaid Faidhu Rabbani | M0501261087 |
| Nadira Desiana Noviyanti M. | M0501261043 |

Sekolah Pascasarjana, Program Studi Statistika dan Sains Data, Institut Pertanian Bogor, 2026.

---

# 📚 **Referensi**

- Badan Pusat Statistik Provinsi Jawa Timur. (2024). *Provinsi Jawa Timur dalam Angka 2024 / Indikator Sosial Ekonomi Kabupaten/Kota Tahun 2023*.
- Binhimd, S. M., & Kalantan, Z. I. (2023). Bootstrap approach for clustering method with applications. *International Journal of Advanced and Applied Sciences, 10*(3), 189–195.
- Chacón, J. E. (2021). A close-up comparison of the misclassification error distance and the adjusted Rand index for external clustering evaluation. *British Journal of Mathematical and Statistical Psychology, 74*(2), 203–231.
- Hennig, C. (2007). Cluster-wise assessment of cluster stability. *Computational Statistics & Data Analysis, 52*(1), 258–271.
- Hubert, L., & Arabie, P. (1985). Comparing partitions. *Journal of Classification, 2*(1), 193–218.
- Kaufman, L., & Rousseeuw, P. J. (2009). *Finding Groups in Data: An Introduction to Cluster Analysis*. Wiley.
- Mulyana, A. A., Juwita, A. R., Siregar, A. M., & Fauzi, A. (2024). Penerapan Algoritma K-Means Clustering dan Hierarchical Clustering dalam Mengelompokkan Data Pengangguran di Karawang. *Jurnal Algoritma, 21*(2), 209–220.
- Tibshirani, R., Walther, G., & Hastie, T. (2001). Estimating the number of clusters in a data set via the gap statistic. *JRSS Series B, 63*(2), 411–423.
- Yu, H., Chapman, B., DiFlorio, A., Eischen, E., Gotz, D., Jacob, M., & Blair, R. H. (2019). Bootstrapping estimates of stability for clusters, observations and model selection. *Computational Statistics, 34*(1), 349–372.

> Daftar pustaka lengkap tersedia pada `Laporan_Mini_Project_Kelompok_12.pdf`.
