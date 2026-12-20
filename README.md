# 📱 ScrollAware – Sistem Cerdas Pengendalian Adiksi Short-Video & Manajemen Kesadaran Digital

![Android](https://img.shields.io/badge/Platform-Android-green.svg)
![Language](https://img.shields.io/badge/Language-Kotlin-orange.svg)
![Architecture](https://img.shields.io/badge/Architecture-MVVM%20%2F%20Clean%20Architecture-blue.svg)
![License](https://img.shields.io/badge/License-MIT-brightgreen.svg)

**ScrollAware** adalah aplikasi Android berbasis *behavioral design pattern* yang dirancang untuk membantu pengguna mengatasi kecanduan konten video pendek (*short-video*) seperti TikTok, Instagram Reels, dan YouTube Shorts. 

Tidak seperti aplikasi pengontrol waktu biasa yang memblokir secara kaku (*hard limit*), ScrollAware menghadirkan mekanisme intervensi dua tingkat melalui **Gradual Behavioral Friction** serta perhitungan **Addiction Level Index (ALI)** untuk membangun kesadaran digital (*digital mindfulness*) secara mandiri dan berkelanjutan.

---

## 🚀 Fitur Utama

- **🔍 Real-Time Background Tracking**: Melacak durasi dan frekuensi (*launch count*) penggunaan aplikasi target secara akurat di latar belakang menggunakan Android `AccessibilityService`.
- **⚡ Gradual Behavioral Friction (Soft-Limit)**: Peringatan visual halus (seperti jeda transisi video atau efek konversi warna layar monokrom) untuk menyadarkan pengguna sebelum pemblokiran penuh.
- **🚫 Interactive App Blocker (Hard-Limit)**: Layar pemblokiran (*Overlay Window*) penuh saat batas alokasi waktu harian telah habis atau saat Jadwal Fokus/Tidur aktif.
- **🧠 Addiction Level Index (ALI)**: Kalkulasi skor adiksi kognitif berdasarkan rasio frekuensi buka dan durasi tanpa jeda sebagai instrumen evaluasi diri.
- **📊 Interactive Analytics Dashboard**: Visualisasi grafik konsumsi media sosial harian dan mingguan.
- **🧘 Micro-Break Mindfulness Prompt**: Sesi latihan pernapasan/rehat singkat sebelum tindakan pemblokiran.
- **🚨 Emergency Pass**: Fitur pintas darurat dengan sistem kuota ketat untuk melatih kedisiplinan mandiri.

---

## 🏗️ Arsitektur & Teknologi

* **Bahasa Pemrograman**: Kotlin
* **Arsitektur**: MVVM (Model-View-ViewModel) / Clean Architecture
* **Layanan Utama**: 
  * `AccessibilityService` (Pelacakan aktivitas *short-video* *real-time*)
  * `WindowManager Overlay` (Tampilan *Soft* & *Hard Limit*)
* **Persistence Layer**: Room Database (Penyimpanan data lokal terenkripsi)
* **Visualisasi Data**: MPAndroidChart / Jetpack Compose Charts
* **Metodologi Pengembangan**: Agile Scrum Framework

### Diagram Arsitektur Singkat

```
[Target Apps: TikTok/Reels/Shorts]
               │
               ▼
   [UsageTrackerService] ◄── (Android Accessibility API)
               │
               ▼
     [InterventionEngine]
     ├── Soft-Limit  ──► [Friction Overlay / Delay]
     └── Hard-Limit  ──► [Lock Window Blocker]
               │
               ▼
      [DatabaseHelper] ──► (Local Room DB Encryption)
```

---

## 🎓 Langkah-Langkah Pengujian

Versi yang dinilai pada tahap ini adalah **prototipe desain interaktif di Figma**. Penilai **tidak perlu** menginstal aplikasi Android atau menjalankan Android Studio. Cukup buka tautan di bawah lewat browser.

| Materi | Tautan |
| :--- | :--- |
| **Prototipe interaktif (Figma Design)** | https://www.figma.com/design/OvtNKNZs1GjA1yRALOSMGr |
| **Diagram alur prototipe (FigJam)** | https://www.figma.com/board/zn6r3noKN6eZ3VfHAqFXws |

### Langkah Membuka Prototipe

1. Buka tautan **Prototipe interaktif** di atas melalui browser (atau aplikasi desktop Figma). Login dengan akun Figma diperlukan jika file belum dibagikan secara publik.
2. Klik ikon **Play (▶)** di pojok kanan atas, atau tekan `Shift + Space`. Prototipe terbuka di tab baru.
3. Buka menu **Flows** di sisi kiri, lalu pilih salah satu titik mulai:
   * **ScrollAware · Alur utama**: mulai dari layar Masuk, memuat seluruh fitur.
   * **ScrollAware · Simulasi jadwal tidur**: langsung membuka layar blokir jam tidur.
4. Jika layar terpotong, atur skala lewat menu **Zoom** di bagian bawah, lalu pilih **Fit**.
5. Untuk mengulang dari awal, pilih ulang titik mulai di menu **Flows** atau gunakan opsi *restart* pada menu pratinjau.

### Skenario yang Dapat Diuji

| No | Skenario | Langkah | Hasil yang Diharapkan |
| :-: | :--- | :--- | :--- |
| 1 | Masuk dengan data lengkap | Ketuk kolom email dan kata sandi, lalu ketuk **Masuk** | Berpindah ke layar **Beranda** |
| 2 | Validasi formulir | Ketuk **Masuk** tanpa mengisi kolom | Pesan validasi tampil, layar tidak berpindah |
| 3 | Pendaftaran akun | Pilih tab **Daftar**, lengkapi kolom, ketuk **Daftar** | Berpindah ke layar **Beranda** |
| 4 | Mengatur batas waktu | Dari Beranda ketuk **Atur batas waktu**, ubah durasi dan jam blokir dengan **−** / **+**, ketuk **Simpan pengaturan** | Kembali ke Beranda dengan nilai batas yang baru |
| 5 | Melihat laporan | Ketuk tab **Laporan** pada navigasi bawah | Grafik 7 hari dan ringkasan tampil |
| 6 | Peringatan di 80% kuota | Dari Beranda ketuk **Simulasi peringatan** | Pop-up peringatan tampil |
| 7 | Meminta tambahan waktu | Pada pop-up ketuk **Minta tambahan 5 menit**, lalu tunggu 5 detik | Layar tambahan waktu berpindah otomatis ke **Blokir kuota** |
| 8 | Jadwal tidur | Pilih titik mulai **Simulasi jadwal tidur** | Layar blokir jadwal tidur tampil, tombol kembali menuju Beranda |

> **Catatan:** Prototipe ini menggambarkan alur dan tampilan antarmuka berdasarkan dokumen SRS v1.0. Fungsi pelacakan latar belakang (`AccessibilityService`), overlay, dan penyimpanan Room Database baru dapat diuji pada aplikasi Android sesungguhnya (lihat bagian instalasi di bawah).

---


## 👥 Tim Pengembang (Kelompok 1)

Proyek ini dikembangkan dalam rangka memenuhi Evaluasi Tengah Semester Mata Kuliah **Analisis dan Perancangan Perangkat Lunak (ADPL)** - Program Studi Teknik Informatika, Universitas Negeri Padang (2026).

**Dosen Pengampu**: Randi Proska Sandra, S.Pd, M.Sc

| NIM | Nama Anggota | Peran / Kontribusi |
| :--- | :--- | :--- |
| **24343090** | Fauzan Azhima Joendi | Project Lead / Developer |
| **24343072** | M. Afif Yusuf Anugrerah | Core Logic & Service Developer |
| **24343072** | Siti Nurhaliza | UI/UX & Analytics Specialist |
| **24343028** | Zafitra Ramadhan | QA, Testing & Documentation |

---
