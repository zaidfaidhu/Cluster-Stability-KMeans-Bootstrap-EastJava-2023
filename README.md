# Mini-Project-Pemograman-Statistika-Kelompok-12
<div align="center">

<!-- Gambar Sampul / Banner -->
<img src="Sampul Mini Project Kelompok 12.png" alt="Cover Project" width="100%">

# Mini Project Pemrograman Statistika - Kelompok 12

### Evaluasi Stabilitas Hasil Clustering K-Means Menggunakan Resampling Bootstrap pada Pengelompokan Kabupaten/Kota di Provinsi Jawa Timur Berdasarkan Indikator Sosial Ekonomi Tahun 2023

[![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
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
1. Mengelompokkan 38 Kabupaten/Kota di Provinsi Jawa Timur berdasarkan indikator sosial ekonomi tahun 2023 menggunakan K-Means.
2. Mengevaluasi stabilitas hasil klasterisasi menggunakan teknik resampling Bootstrap (misalnya Jaccard Index / Adjusted Rand Index).
3. Mengidentifikasi karakteristik unik masing-masing klaster untuk rekomendasi kebijakan regional.

---

## 📊 Dataset & Indikator
Data yang digunakan bersumber dari **Badan Pusat Statistik (BPS) Provinsi Jawa Timur 2023** yang mencakup 38 Kabupaten/Kota dengan indikator:
* **X1**: Indeks Pembangunan Manusia (IPM)
* **X2**: Tingkat Pengangguran Terbuka (TPT) (%)
* **X3**: Persentase Penduduk Miskin (%)
* **X4**: PDRB per Kapita (Rupiah)
* **X5**: Angka Harapan Hidup (AHH) (Tahun)
* **X6**: Rata-rata Lama Sekolah (RLS) (Tahun)

---

## ⚙️ Metodologi
Alur analisis yang diterapkan dalam proyek ini:
```mermaid
graph TD
    A[Pengumpulan Data BPS Jatim 2023] --> B[Pra-pemrosesan & Standardisasi Z-score]
    B --> C[Penentuan Jumlah Klaster Optimal - Elbow / Silhouette]
    C --> D[Clustering K-Means Baseline]
    D --> E[Resampling Bootstrap - B Iterasi]
    E --> F[K-Means pada Sampel Bootstrap]
    F --> G[Evaluasi Stabilitas - Jaccard Similarity / Consensus Matrix]
    G --> H[Interpretasi Profil Klaster & Rekomendasi]
