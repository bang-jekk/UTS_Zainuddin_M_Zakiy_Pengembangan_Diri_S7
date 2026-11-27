# Dari Lapangan Latihan ke Layar Browser: Web Edukasi Interaktif Sandi Pramuka & Semaphore

Repositori ini berisi proyek halaman blog teknis (*learning in public*) yang ditulis untuk memenuhi tugas **Ujian Tengah Semester (UTS)** mata kuliah di Program Studi Teknik Informatika, **Universitas Teknologi Bandung**.

Artikel ini mengisahkan pengalaman nyata membangun aplikasi web edukasi interaktif untuk melatih materi kepramukaan—seperti **Sandi Morse**, **Sandi AN (ROT13)**, **Sandi AZ (Atbash)**, **Sandi Kimia**, dan **peragaan posisi bendera Semaphore**—menggunakan pendekatan *single-file web application*.

## Identitas Mahasiswa

| Atribut | Keterangan |
| :--- | :--- |
| **Nama** | Zainuddin Muhammad Zakiy |
| **NIM** | `23552011173` |
| **Kelas** | `TIF K 23B` |
| **Program Studi** | Teknik Informatika |
| **Institusi** | Universitas Teknologi Bandung |
| **GitHub** | [@bang-jekk](https://github.com/bang-jekk) |

## Fitur Utama Halaman

* **Artikel *Storytelling* Teknis:** Menguraikan latar belakang masalah di lapangan latihan Pramuka, keputusan arsitektur *client-side*, tantangan pengembangan, serta refleksi pembelajaran.
* **Cuplikan Kode (*Code Snippet*):** Contoh implementasi logika transformasi Sandi AN dan Sandi AZ menggunakan manipulasi kode ASCII di JavaScript.
* **Mini Simulator Interaktif:**
  * Konversi teks *real-time* ke **Sandi AN**, **Sandi AZ**, **Sandi Kimia**, dan **Kode Morse Internasional**.
  * Visualisasi peragaan bendera **Semaphore** berbasis SVG dengan fitur putar animasi kata per huruf.
* **Indikator Progres Membaca & Responsif:** Dilengkapi *reading progress bar* dan tata letak yang menyesuaikan tampilan desktop maupun ponsel.

## Teknologi yang Digunakan

* **HTML5** (struktur semantik halaman)
* **Tailwind CSS** (styling & tata letak responsif)
* **Vanilla JavaScript** (logika sandi, animasi Semaphore, dan *scroll progress*)
* **Google Fonts** (`Plus Jakarta Sans` & `JetBrains Mono`)

## Struktur Proyek

```text
.
├── index.html    # Halaman blog utama beserta simulator interaktif & script
└── README.md     # Dokumentasi repositori
