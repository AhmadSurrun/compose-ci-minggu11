# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/AhmadSurrun/compose-ci-minggu11/actions/workflows/compose-check.yml/badge.svg)

**Nama:** Ahmad Tasyurrun Hidayah
**NIM:** 202557201033
**Mata Kuliah:** Teknologi Open Source

## Deskripsi
Repository ini merupakan proyek Docker Compose yang menjalankan WordPress dan MariaDB. Workflow CI dibuat untuk memvalidasi konfigurasi Docker Compose secara otomatis setiap kali terdapat push ke branch main atau Pull Request.

## Isi repositori
- .github/workflows/compose-check.yml : workflow CI
- docker-compose.yml : stack WordPress + MariaDB (tugas minggu 10)
- .env.example : contoh variabel lingkungan tanpa rahasia asli
- .gitignore : mengabaikan .env
- bukti/ : folder yang berisi tangkapan layar hasil praktikum

## Cara kerja workflow
Workflow CI menggunakan GitHub Actions dengan dua pemicu, yaitu push ke branch main dan pull_request. Workflow memiliki satu job bernama validate yang berjalan pada sistem ubuntu-latest. Di dalamnya terdapat tiga langkah, yaitu:
1. Checkout: mengambil kode dari repository GitHub.
2. Siapkan .env dari contoh: menyalin file .env.example menjadi .env.
3. Validasi file Compose: menjalankan perintah docker compose config -q untuk memeriksa apakah konfigurasi Docker Compose sudah benar.

## Bukti
1. Run hijau di tab Actions
   ![Run hijau](bukti/1-run-hijau.png)
2. Pull Request dengan check gagal (merah)
   ![PR merah](bukti/2-pr-merah.png)
3. Badge status di README
   ![Badge](bukti/3-badge.png)

Tautan Pull Request (sudah hijau dan di-merge): https://github.com/AhmadSurrun/compose-ci-minggu11/pull/1

## kendala dan cara mengatasinya
Kendala yang ditemukan saat praktikum adalah kesalahan penulisan indentasi pada file docker-compose.yml. Kesalahan tersebut menyebabkan proses validasi CI gagal dan status pemeriksaan menjadi merah. Untuk mengatasinya, indentasi pada bagian yang salah diperbaiki sesuai struktur YAML, kemudian dilakukan commit dan push kembali. Setelah diperbaiki, proses validasi berhasil dan status pemeriksaan berubah menjadi hijau.

## Refleksi singkat
Melalui praktikum ini, saya memahami cara menggunakan GitHub Actions untuk melakukan pemeriksaan konfigurasi Docker Compose secara otomatis. CI sangat membantu dalam menemukan kesalahan lebih awal sebelum perubahan digabungkan ke branch utama. Dengan demikian, kualitas dan keamanan proyek dapat lebih terjaga.
