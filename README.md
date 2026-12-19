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
Repositori ini berisi proyek analisis klasterisasi K-Means dengan pendekatan Bootstrap Resampling untuk mengevaluasi stabilitas pengelompokan kabupaten/kota di Provinsi Jawa Timur berdasarkan indikator sosial ekonomi tahun 2023. Proyek ini dikembangkan sebagai bagian dari tugas Mini Project Pemrograman Statistika.
</p>

</div>

---

## 📌 Daftar Isi
- [Latar Belakang](#-latar-belakang)
- [Tujuan Penelitian](#-tujuan-penelitian)
- [Dataset & Indikator](#-dataset--indikator)
- [Metodologi](#-metodologi)
- [Struktur Repositori](#-struktur-repositori)
- [Langkah Instalasi & Penggunaan](#-langkah-instalasi--penggunaan)
- [Hasil & Pembahasan](#-hasil--pembahasan)
- [Evaluasi Stabilitas (Bootstrap)](#-evaluasi-stabilitas-bootstrap)
- [Kesimpulan](#-kesimpulan)
- [Anggota Kelompok 12](#-anggota-kelompok-12)
- [Referensi](#-referensi)

---

## 📖 Latar Belakang
Pengelompokan wilayah berdasarkan indikator sosial ekonomi penting dilakukan untuk mendukung perencanaan pembangunan daerah. Namun, hasil algoritma partisi seperti **K-Means** rentan terhadap variasi data dan inisialisasi awal (*centroid*). 

Melalui metode **Resampling Bootstrap**, penelitian ini mengevaluasi seberapa stabil hasil klasterisasi kabupaten/kota di Provinsi Jawa Timur tahun 2023 ketika data mengalami perturbasi/resampling, guna menghasilkan pengelompokan yang lebih valid dan andal.

---

## 🎯 Tujuan Penelitian
1. Mengelompokkan kabupaten/kota di Jawa Timur berdasarkan indikator sosial ekonomi.
2. Mengevaluasi kestabilan hasil pengelompokan menggunakan resampling bootstrap.


---

## 📊 Dataset & Indikator
Data yang digunakan bersumber dari **Badan Pusat Statistik (BPS) Provinsi Jawa Timur 2023** yang mencakup 38 Kabupaten/Kota dengan indikator:
* **X1**: Angka Harapan Hidup (AHH)
* **X2**: Rata-rata Lama Sekolah (RLS) (Tahun)
* **X3**: Angka Melek Huruf (AMH)
* **X4**: Pengeluaran Perkapita Makanan dan Non-Makanan (Rupiah)
* **X5**: Persentase Penduduk Miskin (%)
* **X6**: Upah Minimum Kabupaten/Kota (Rupiah)

---

## ⚙️ Metodologi
Alur analisis yang diterapkan dalam proyek ini:
1.	Persiapan data: pada tahapan ini dilakukan pemeriksaan data hilang dan data ganda serta identifikasi dan penangangan pencilan.
2.	Eksplorasi data: tahapan ini berisi statistik deskriptif yang memuat ringkasan karakteristik data, distribusi dan sebaran data, serta korelasi antarindikator.
3.	Prapemrosesan data dan uji kecenderungan kluster: tahapan ini mencakup uji multikolinearitas, standarisasi data, serta uji kecenderungan kluster menggunakan Statistik Hopkins dan Visualisasi Matriks Jarak (VAT) sebelum dilakukan pemodelan.
4.	Klasterisasi dengan metode K-Means: tahapan ini mencakup penentuan jumlah kluster optimal, pembentukan dan profilisasi kluster, dan validasi internal awal menggunakan silhouette score. 
5.	Resampling dengan bootstrap: tahapan ini mencakup rancangan simulasi, penanganan label switching, dan pengukuran kesesuaian.
6.	Evaluasi kestabilan hasil pengelompokan: tahapan ini berisi pengecekan kestabilan tiap kluster, kestabilan keseluruhan, serta kestabilan tiap wilayah.

