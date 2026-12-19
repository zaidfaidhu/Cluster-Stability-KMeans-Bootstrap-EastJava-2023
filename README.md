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

<div align="center">

<table>
  <thead>
    <tr>
      <th align="left">📌 <b>Sumber Data:</b> Badan Pusat Statistik (BPS) Provinsi Jawa Timur<br>📅 <b>Tahun:</b> 2023<br>📍 <b>Unit Analisis:</b> 38 kabupaten/kota (29 kabupaten dan 9 kota)<br>🧩 <b>Variabel:</b> 6 indikator sosial ekonomi (X1–X6)</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>

</div>

### Variabel

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Kode</th>
      <th align="center">Indikator</th>
      <th align="center">Satuan</th>
      <th align="center">Dimensi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">X1</td>
      <td align="center">Angka Harapan Hidup (AHH)</td>
      <td align="center">Tahun</td>
      <td align="center">Kesehatan</td>
    </tr>
    <tr>
      <td align="center">X2</td>
      <td align="center">Rata-rata Lama Sekolah (RLS)</td>
      <td align="center">Tahun</td>
      <td align="center">Pendidikan</td>
    </tr>
    <tr>
      <td align="center">X3</td>
      <td align="center">Angka Melek Huruf (AMH)</td>
      <td align="center">%</td>
      <td align="center">Pendidikan</td>
    </tr>
    <tr>
      <td align="center">X4</td>
      <td align="center">Pengeluaran Per Kapita (Makanan dan Non-Makanan)</td>
      <td align="center">Rupiah</td>
      <td align="center">Daya beli</td>
    </tr>
    <tr>
      <td align="center">X5</td>
      <td align="center">Persentase Penduduk Miskin</td>
      <td align="center">%</td>
      <td align="center">Kesejahteraan</td>
    </tr>
    <tr>
      <td align="center">X6</td>
      <td align="center">Upah Minimum Kabupaten/Kota (UMK)</td>
      <td align="center">Rupiah/bulan</td>
      <td align="center">Ekonomi</td>
    </tr>
  </tbody>
</table>

</div>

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

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Metode</th>
      <th align="center">Peran dalam analisis</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>K-Means</b></td>
      <td align="left">Metode partisi (non-hierarki): membagi objek ke K kluster dengan meminimalkan jarak kuadrat ke <i>centroid</i></td>
    </tr>
    <tr>
      <td align="center"><b>Bootstrap</b></td>
      <td align="left">Mengambil sampel ulang berukuran n = 38 dengan pengembalian sebanyak B kali untuk melihat konsistensi hasil</td>
    </tr>
    <tr>
      <td align="center"><b>Indeks Jaccard</b></td>
      <td align="left">Mencocokkan label kluster bootstrap dengan kluster asli dan mengukur kestabilan tiap kluster (Hennig, 2007)</td>
    </tr>
    <tr>
      <td align="center"><b>ARI</b></td>
      <td align="left">Kesamaan dua partisi yang dikoreksi kebetulan (−1 s.d. 1; mendekati 1 berarti konsisten)</td>
    </tr>
  </tbody>
</table>

</div>

Kriteria kestabilan Jaccard (Hennig, 2007): **sangat stabil** (≥ 0,85), **stabil** (0,75–0,85), **meragukan** (0,60–0,75), **tidak stabil** (< 0,60).

---

## A. Persiapan Data

**Pemeriksaan data hilang dan ganda.** Tidak ditemukan nilai hilang (0 sel) maupun baris atau nama wilayah ganda (0), sehingga tidak diperlukan imputasi atau penghapusan observasi. Seluruh 38 baris adalah wilayah administratif unik.

**Identifikasi pencilan.** Dua pendekatan dipakai: (1) univariat dengan aturan IQR dan (2) multivariat dengan jarak Mahalanobis kuadrat (batas kritis χ²₀,₉₇₅;₆ = 14,45).

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Indikator</th>
      <th align="center">Wilayah pencilan univariat (IQR)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">AMH</td>
      <td align="left">Kab. Sampang (84,00)</td>
    </tr>
    <tr>
      <td align="center">Pengeluaran</td>
      <td align="left">Kota Surabaya (Rp2.445.917)</td>
    </tr>
    <tr>
      <td align="center">% Miskin</td>
      <td align="left">Kab. Sampang (21,76)</td>
    </tr>
    <tr>
      <td align="center">UMK</td>
      <td align="left">Kab. Pasuruan, Sidoarjo, Mojokerto, Gresik, dan Kota Surabaya (Rp4,50–4,53 juta)</td>
    </tr>
  </tbody>
</table>

</div>

<div align="center">
<img src="Image/01_Mahalanobis_Outlier.png" alt="Outlier Multivariat Mahalanobis" width="75%">
</div>

Secara multivariat hanya **Kabupaten Sumenep** yang melampaui batas kritis (D² = 21,38 > 14,45), karena kombinasi RLS rendah (6,34 tahun) dan kemiskinan tinggi (18,70%) dengan pengeluaran per kapita yang relatif tinggi (Rp1.686.980). **Seluruh pencilan tetap dipertahankan** karena mencerminkan kesenjangan riil antarwilayah. Dampaknya terhadap kekokohan kluster dievaluasi pada tahap bootstrap.

---

## B. Statistik Deskriptif dan Eksplorasi Data

### Statistik Deskriptif

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Indikator</th>
      <th align="center">Mean</th>
      <th align="center">SD</th>
      <th align="center">Min</th>
      <th align="center">Q1</th>
      <th align="center">Median</th>
      <th align="center">Q3</th>
      <th align="center">Max</th>
      <th align="center">IQR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">AHH (tahun)</td>
      <td align="center">72,48</td>
      <td align="center">2,00</td>
      <td align="center">67,65</td>
      <td align="center">71,14</td>
      <td align="center">73,26</td>
      <td align="center">73,57</td>
      <td align="center">75,00</td>
      <td align="center">2,44</td>
    </tr>
    <tr>
      <td align="center">RLS (tahun)</td>
      <td align="center">8,71</td>
      <td align="center">1,50</td>
      <td align="center">5,96</td>
      <td align="center">7,87</td>
      <td align="center">8,20</td>
      <td align="center">9,90</td>
      <td align="center">11,63</td>
      <td align="center">2,03</td>
    </tr>
    <tr>
      <td align="center">AMH (%)</td>
      <td align="center">93,66</td>
      <td align="center">3,92</td>
      <td align="center">84,00</td>
      <td align="center">91,25</td>
      <td align="center">94,50</td>
      <td align="center">96,00</td>
      <td align="center">99,00</td>
      <td align="center">4,75</td>
    </tr>
    <tr>
      <td align="center">Pengeluaran per kapita (juta Rp)</td>
      <td align="center">1,30</td>
      <td align="center">0,38</td>
      <td align="center">0,74</td>
      <td align="center">1,04</td>
      <td align="center">1,18</td>
      <td align="center">1,58</td>
      <td align="center">2,45</td>
      <td align="center">0,54</td>
    </tr>
    <tr>
      <td align="center">Penduduk miskin (%)</td>
      <td align="center">10,29</td>
      <td align="center">4,32</td>
      <td align="center">3,31</td>
      <td align="center">7,19</td>
      <td align="center">9,66</td>
      <td align="center">12,36</td>
      <td align="center">21,76</td>
      <td align="center">5,17</td>
    </tr>
    <tr>
      <td align="center">UMK (juta Rp)</td>
      <td align="center">2,69</td>
      <td align="center">0,79</td>
      <td align="center">2,11</td>
      <td align="center">2,16</td>
      <td align="center">2,26</td>
      <td align="center">2,83</td>
      <td align="center">4,53</td>
      <td align="center">0,67</td>
    </tr>
  </tbody>
</table>

</div>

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

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Hubungan</th>
      <th align="center">r</th>
      <th align="center">Interpretasi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">RLS – AMH</td>
      <td align="center">0,87</td>
      <td align="center">Searah, kuat</td>
    </tr>
    <tr>
      <td align="center">RLS – Pengeluaran</td>
      <td align="center">0,79</td>
      <td align="center">Searah, kuat</td>
    </tr>
    <tr>
      <td align="center">AHH – AMH</td>
      <td align="center">0,78</td>
      <td align="center">Searah, kuat</td>
    </tr>
    <tr>
      <td align="center">% Miskin – RLS</td>
      <td align="center">−0,81</td>
      <td align="center">Berlawanan, kuat</td>
    </tr>
    <tr>
      <td align="center">% Miskin – AMH</td>
      <td align="center">−0,79</td>
      <td align="center">Berlawanan, kuat</td>
    </tr>
    <tr>
      <td align="center">% Miskin – Pengeluaran</td>
      <td align="center">−0,65</td>
      <td align="center">Berlawanan, sedang</td>
    </tr>
    <tr>
      <td align="center">UMK – indikator lain</td>
      <td align="center">|r| ≤ 0,53</td>
      <td align="center">Lemah–sedang, memberi dimensi informasi tersendiri</td>
    </tr>
  </tbody>
</table>

</div>

---

## C. Prapemrosesan dan Uji Kecenderungan Kluster

**Standarisasi.** Seluruh variabel ditransformasi menjadi skor Z agar setiap indikator berkontribusi setara pada jarak Euclidean:

$$Z_{ij} = \frac{X_{ij} - \bar{X}_j}{s_j}$$

**Uji multikolinearitas (VIF).** Semua indikator memiliki VIF < 10 sehingga keenam indikator dipertahankan.

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Indikator</th>
      <th align="center">VIF</th>
      <th align="center">Toleransi</th>
      <th align="center">Keterangan</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">AHH</td>
      <td align="center">2,757</td>
      <td align="center">0,363</td>
      <td align="center">Memenuhi</td>
    </tr>
    <tr>
      <td align="center">RLS</td>
      <td align="center">7,173</td>
      <td align="center">0,139</td>
      <td align="center">Memenuhi</td>
    </tr>
    <tr>
      <td align="center">AMH</td>
      <td align="center">6,942</td>
      <td align="center">0,144</td>
      <td align="center">Memenuhi</td>
    </tr>
    <tr>
      <td align="center">Pengeluaran per kapita</td>
      <td align="center">3,303</td>
      <td align="center">0,303</td>
      <td align="center">Memenuhi</td>
    </tr>
    <tr>
      <td align="center">% Penduduk miskin</td>
      <td align="center">3,221</td>
      <td align="center">0,310</td>
      <td align="center">Memenuhi</td>
    </tr>
    <tr>
      <td align="center">UMK</td>
      <td align="center">1,507</td>
      <td align="center">0,664</td>
      <td align="center">Memenuhi</td>
    </tr>
  </tbody>
</table>

</div>

**Uji kecenderungan kluster (Statistik Hopkins).** Dengan n = 10 titik sampel diperoleh **H = 0,6622**; pada tiga seed berbeda rata-ratanya 0,6542 (rentang 0,6344–0,6659). Seluruh nilai berada di atas 0,50, sehingga data memiliki kecenderungan membentuk kluster, namun dengan separasi **moderat**. Karena itu, evaluasi stabilitas pasca-klasterisasi tetap penting.

---

## D. Klasterisasi K-Means

### 1. Penentuan Jumlah Kluster Optimal

Dievaluasi pada K = 1–10 (`nstart = 50`) dengan tiga kriteria: Elbow (WSS), Average Silhouette Width, dan Gap Statistic (B = 500).

<div align="center">
<img src="Image/04_Penentuan_K_Optimal.png" alt="Penentuan jumlah kluster optimal" width="90%">
</div>

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">K</th>
      <th align="center">Total WSS</th>
      <th align="center">Avg. Silhouette</th>
      <th align="center">Gap Statistic</th>
      <th align="center">SE(Gap)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="center">222,00</td>
      <td align="center">–</td>
      <td align="center">0,2323</td>
      <td align="center">0,0506</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="center">123,66</td>
      <td align="center">0,3700</td>
      <td align="center">0,1704</td>
      <td align="center">0,0369</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="center">79,51</td>
      <td align="center">0,3681</td>
      <td align="center">0,2537</td>
      <td align="center">0,0370</td>
    </tr>
    <tr>
      <td align="center"><b>4</b></td>
      <td align="center"><b>63,15</b></td>
      <td align="center"><b>0,3748</b></td>
      <td align="center"><b>0,2847</b></td>
      <td align="center"><b>0,0366</b></td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="center">53,01</td>
      <td align="center">0,3903</td>
      <td align="center">0,2798</td>
      <td align="center">0,0375</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="center">45,80</td>
      <td align="center">0,3705</td>
      <td align="center">0,2691</td>
      <td align="center">0,0386</td>
    </tr>
  </tbody>
</table>

</div>

WSS turun tajam hingga K = 4 lalu melandai; Gap Statistic mencapai puncak lokal pada K = 4. Silhouette sedikit lebih tinggi pada K = 5 (0,3903), tetapi dengan mempertimbangkan keseimbangan antara kekompakan statistik dan interpretabilitas (memisahkan kawasan industri ber-UMK tinggi dari kelompok kota maju), **K = 4 ditetapkan sebagai jumlah kluster optimal**.

### 2. Pembentukan dan Profilisasi Kluster

K-Means dijalankan pada data terstandarisasi dengan `K = 4`, `nstart = 50`, dan `set.seed(123)`.

**Profil rata-rata indikator (skala asli)**

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Kluster</th>
      <th align="center">n</th>
      <th align="center">AHH</th>
      <th align="center">RLS</th>
      <th align="center">AMH (%)</th>
      <th align="center">Pengeluaran (Rp)</th>
      <th align="center">Miskin (%)</th>
      <th align="center">UMK (Rp)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1 – Sentra Industri</td>
      <td align="center">5</td>
      <td align="center">73,43</td>
      <td align="center">9,84</td>
      <td align="center">96,80</td>
      <td align="center">1.721.897</td>
      <td align="center">7,93</td>
      <td align="center">4.517.202</td>
    </tr>
    <tr>
      <td align="center">2 – Perkotaan Maju</td>
      <td align="center">8</td>
      <td align="center">73,52</td>
      <td align="center">10,71</td>
      <td align="center">97,38</td>
      <td align="center">1.687.866</td>
      <td align="center">5,70</td>
      <td align="center">2.662.175</td>
    </tr>
    <tr>
      <td align="center">3 – Agraris Menengah</td>
      <td align="center">17</td>
      <td align="center">73,09</td>
      <td align="center">8,29</td>
      <td align="center">93,82</td>
      <td align="center">1.129.608</td>
      <td align="center">10,60</td>
      <td align="center">2.372.945</td>
    </tr>
    <tr>
      <td align="center">4 – Prioritas Kemiskinan</td>
      <td align="center">8</td>
      <td align="center">69,53</td>
      <td align="center">6,88</td>
      <td align="center">87,62</td>
      <td align="center">1.017.320</td>
      <td align="center">15,70</td>
      <td align="center">2.272.215</td>
    </tr>
  </tbody>
</table>

</div>

**Centroid (skala Z-score)**

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Kluster</th>
      <th align="center">AHH</th>
      <th align="center">RLS</th>
      <th align="center">AMH</th>
      <th align="center">Pengeluaran</th>
      <th align="center">% Miskin</th>
      <th align="center">UMK</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="center">0,477</td>
      <td align="center">0,756</td>
      <td align="center">0,802</td>
      <td align="center">1,095</td>
      <td align="center">−0,547</td>
      <td align="center"><b>2,309</b></td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="center">0,521</td>
      <td align="center"><b>1,335</b></td>
      <td align="center">0,948</td>
      <td align="center">1,006</td>
      <td align="center"><b>−1,063</b></td>
      <td align="center">−0,041</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="center">0,309</td>
      <td align="center">−0,277</td>
      <td align="center">0,042</td>
      <td align="center">−0,447</td>
      <td align="center">0,072</td>
      <td align="center">−0,408</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="center"><b>−1,475</b></td>
      <td align="center"><b>−1,220</b></td>
      <td align="center"><b>−1,539</b></td>
      <td align="center">−0,740</td>
      <td align="center"><b>1,251</b></td>
      <td align="center">−0,535</td>
    </tr>
  </tbody>
</table>

</div>

**Keanggotaan kluster**

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Kluster</th>
      <th align="center">Anggota</th>
      <th align="center">Kabupaten/Kota</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1 – Sentra Industri dan Metropolitan</td>
      <td align="center">5</td>
      <td align="left">Kab. Pasuruan, Kab. Sidoarjo, Kab. Mojokerto, Kab. Gresik, Kota Surabaya</td>
    </tr>
    <tr>
      <td align="center">2 – Perkotaan Maju</td>
      <td align="center">8</td>
      <td align="left">Kota Kediri, Blitar, Malang, Probolinggo, Pasuruan, Mojokerto, Madiun, Batu</td>
    </tr>
    <tr>
      <td align="center">3 – Agraris dan Penyangga Menengah</td>
      <td align="center">17</td>
      <td align="left">Kab. Pacitan, Ponorogo, Trenggalek, Tulungagung, Blitar, Kediri, Malang, Lumajang, Banyuwangi, Jombang, Nganjuk, Madiun, Magetan, Ngawi, Bojonegoro, Tuban, Lamongan</td>
    </tr>
    <tr>
      <td align="center">4 – Prioritas Pengentasan Kemiskinan</td>
      <td align="center">8</td>
      <td align="left">Kab. Jember, Bondowoso, Situbondo, Probolinggo, Bangkalan, Sampang, Pamekasan, Sumenep</td>
    </tr>
  </tbody>
</table>

</div>

### 3. Peta Kluster

<div align="center">
<img src="Image/05_Peta_Kluster_KMeans.png" alt="Peta kluster sosial ekonomi Jawa Timur" width="75%">
</div>

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Warna</th>
      <th align="center">Kluster</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">🟦 Biru muda</td>
      <td align="center">Kluster 1 – Sentra Industri</td>
    </tr>
    <tr>
      <td align="center">🟩 Hijau</td>
      <td align="center">Kluster 2 – Perkotaan Maju</td>
    </tr>
    <tr>
      <td align="center">🟨 Kuning</td>
      <td align="center">Kluster 3 – Agraris Menengah</td>
    </tr>
    <tr>
      <td align="center">🟥 Merah</td>
      <td align="center">Kluster 4 – Prioritas Kemiskinan</td>
    </tr>
  </tbody>
</table>

</div>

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

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Kluster</th>
      <th align="center">Mean</th>
      <th align="center">Median</th>
      <th align="center">SD</th>
      <th align="center">Min</th>
      <th align="center">Max</th>
      <th align="center">Prop. ≥ 0,75</th>
      <th align="center">Kategori</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1 – Sentra Industri</td>
      <td align="center">0,7527</td>
      <td align="center">0,7500</td>
      <td align="center">0,2719</td>
      <td align="center">0,0000</td>
      <td align="center">1,0000</td>
      <td align="center">59,3%</td>
      <td align="center">🟡 Stabil</td>
    </tr>
    <tr>
      <td align="center">2 – Perkotaan Maju</td>
      <td align="center">0,8246</td>
      <td align="center">0,8571</td>
      <td align="center">0,1974</td>
      <td align="center">0,1429</td>
      <td align="center">1,0000</td>
      <td align="center">71,1%</td>
      <td align="center">🟡 Stabil</td>
    </tr>
    <tr>
      <td align="center">3 – Agraris Menengah</td>
      <td align="center">0,9335</td>
      <td align="center">1,0000</td>
      <td align="center">0,0946</td>
      <td align="center">0,4000</td>
      <td align="center">1,0000</td>
      <td align="center">95,9%</td>
      <td align="center">🟢 Sangat Stabil</td>
    </tr>
    <tr>
      <td align="center">4 – Prioritas Kemiskinan</td>
      <td align="center">0,9516</td>
      <td align="center">1,0000</td>
      <td align="center">0,1340</td>
      <td align="center">0,0769</td>
      <td align="center">1,0000</td>
      <td align="center">94,0%</td>
      <td align="center">🟢 Sangat Stabil</td>
    </tr>
  </tbody>
</table>

</div>

Kluster 3 dan 4 paling tangguh. Kluster 1 paling bervariasi (SD 0,2719), kemungkinan karena anggotanya sedikit (5 wilayah) dan sensitif terhadap wilayah perbatasan saat resampling.

### 2. Kestabilan Keseluruhan

<div align="center">
<img src="Image/08_Distribusi_ARI_FMI.png" alt="Distribusi ARI dan FMI bootstrap" width="80%">
</div>

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Metrik</th>
      <th align="center">Mean</th>
      <th align="center">Median</th>
      <th align="center">SD</th>
      <th align="center">CI 95% Bawah</th>
      <th align="center">CI 95% Atas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Adjusted Rand Index (ARI)</td>
      <td align="center"><b>0,8719</b></td>
      <td align="center">0,8902</td>
      <td align="center">0,1366</td>
      <td align="center">0,5161</td>
      <td align="center">1,0000</td>
    </tr>
    <tr>
      <td align="center">Fowlkes-Mallows Index (FMI)</td>
      <td align="center"><b>0,9107</b></td>
      <td align="center">0,9237</td>
      <td align="center">0,0954</td>
      <td align="center">0,6616</td>
      <td align="center">1,0000</td>
    </tr>
    <tr>
      <td align="center">Variation of Information (VI)</td>
      <td align="center"><b>0,2630</b></td>
      <td align="center">0,2339</td>
      <td align="center">0,2547</td>
      <td align="center">0,0000</td>
      <td align="center">0,8602</td>
    </tr>
  </tbody>
</table>

</div>

Partisi K-Means dengan K = 4 memiliki **stabilitas global yang tinggi**: ARI dan FMI mendekati 1, sedangkan VI rendah (semakin kecil semakin konsisten). Histogram menunjukkan banyak replikasi berada tepat di nilai 1,0 (partisi identik dengan data asli).

### 3. Kestabilan Tiap Wilayah

<div align="center">
<img src="Image/09_Stabilitas_per_Wilayah.png" alt="Stabilitas keanggotaan 38 kabupaten/kota" width="80%">
</div>

**Sepuluh wilayah dengan stabilitas terendah**

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Kabupaten/Kota</th>
      <th align="center">Kluster asli</th>
      <th align="center">Stabilitas</th>
      <th align="center">Kategori</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Kota Probolinggo</td>
      <td align="center">2</td>
      <td align="center">55,3%</td>
      <td align="center">🔴 Wilayah perbatasan (< 75%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Pasuruan</td>
      <td align="center">1</td>
      <td align="center">68,0%</td>
      <td align="center">🔴 Wilayah perbatasan (< 75%)</td>
    </tr>
    <tr>
      <td align="center">Kota Surabaya</td>
      <td align="center">1</td>
      <td align="center">72,8%</td>
      <td align="center">🔴 Wilayah perbatasan (< 75%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Sidoarjo</td>
      <td align="center">1</td>
      <td align="center">78,5%</td>
      <td align="center">🟡 Cukup stabil (75–89%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Sumenep</td>
      <td align="center">4</td>
      <td align="center">85,7%</td>
      <td align="center">🟡 Cukup stabil (75–89%)</td>
    </tr>
    <tr>
      <td align="center">Kota Pasuruan</td>
      <td align="center">2</td>
      <td align="center">88,5%</td>
      <td align="center">🟡 Cukup stabil (75–89%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Tulungagung</td>
      <td align="center">3</td>
      <td align="center">92,0%</td>
      <td align="center">🟢 Sangat konsisten (≥ 90%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Mojokerto</td>
      <td align="center">1</td>
      <td align="center">93,5%</td>
      <td align="center">🟢 Sangat konsisten (≥ 90%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Malang</td>
      <td align="center">3</td>
      <td align="center">93,9%</td>
      <td align="center">🟢 Sangat konsisten (≥ 90%)</td>
    </tr>
    <tr>
      <td align="center">Kab. Jombang</td>
      <td align="center">3</td>
      <td align="center">94,5%</td>
      <td align="center">🟢 Sangat konsisten (≥ 90%)</td>
    </tr>
  </tbody>
</table>

</div>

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

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Nama</th>
      <th align="center">NIM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Kandi Dwi Pratiwi</td>
      <td align="center">X1005261004</td>
    </tr>
    <tr>
      <td align="center">Zaid Faidhu Rabbani</td>
      <td align="center">M0501261087</td>
    </tr>
    <tr>
      <td align="center">Nadira Desiana Noviyanti M.</td>
      <td align="center">M0501261043</td>
    </tr>
  </tbody>
</table>

</div>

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
