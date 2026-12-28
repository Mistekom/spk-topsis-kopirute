# Anabul — Sistem Pakar Identifikasi Penyakit Kulit Kucing (Forward Chaining & Certainty Factor)

Aplikasi **Sistem Pakar (*Expert System*)** berbasis web & PWA untuk skrining awal 5 penyakit kulit umum pada kucing menggunakan metode **Forward Chaining** dan **Certainty Factor (Shortliffe & Buchanan, 1975)**.

## Fitur Utama
- **Konsultasi Gejala Interaktif**: Input identitas pemilik & kucing (Jantan/Betina) serta 10 gejala klinis (`G01`–`G10`) dengan skala keyakinan pengguna 1–5 (`0.2`–`1.0`).
- **Mesin Inferensi Forward Chaining + Certainty Factor**: Menghitung `CF_gejala = CF_pakar × CF_user` dan kombinasi sekuensial `CF_combine = CF1 + CF2 × (1 − CF1)` secara transparan.
- **Dashboard Bento & Grafik Responsif**: Menampilkan diagnosa utama, *radial confidence gauge*, grafik batang keyakinan seluruh penyakit, dan saran penanganan awal.
- **Export Excel (`.xlsx`) & PWA Ready**: Ekspor laporan hasil diagnosa dan rincian perhitungan CF ke Excel bertema cokelat hangat, mendukung mode **Forest Moss** dan **Warm Sage**, serta siap di-deploy di GitHub Pages.

## Tim Pengembang
Dikembangkan untuk mata kuliah **TIF 341 – Sistem Pakar dan Penunjang Keputusan**, Program Studi **Teknik Informatika**, Fakultas Teknik & Sains, **Universitas Ibn Khaldun Bogor** (Dosen Pengampu: **Dr. Erwin Hermawan, S.Si, M.Sc**).

- **Nazri**
- **Yoga**
- **Rehan**
- **Virgi**
- **Zatia**
