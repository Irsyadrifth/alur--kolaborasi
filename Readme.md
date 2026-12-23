<div align="center">

# 🔀 alur? v4.5 *(Extended Edition)*

**Lingkungan belajar algoritma & pemrograman berbasis web — Editor Kode + Flowchart Interaktif *Real-Time* dengan dukungan kolaborasi, tema kustom, dan konverter bahasa.**

![Status](https://img.shields.io/badge/status-active-success?style=flat-square)
![Version](https://img.shields.io/badge/version-4.5%20Extended-blue?style=flat-square)
![Tech](https://img.shields.io/badge/built%20with-HTML%20%7C%20CSS%20%7C%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Realtime](https://img.shields.io/badge/collab-Yjs%20%2B%20Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange?style=flat-square)

[🚀 Fitur Utama](#-fitur-baru--pengembangan) • [📂 Detail Fitur](#-detail-fitur-klik-untuk-membuka) • [⌨️ Pintasan](#️-pintasan-keyboard) • [🙏 Atribusi & Lisensi](#-atribusi--lisensi)

</div>

---

> [!NOTE]
> **Atribusi & Lisensi:** Proyek ini adalah pengembangan/modifikasi **non-komersial** dari **alur? v4.5** karya **Mohamad Irwan Afandi** (Dosen Sistem Informasi, UPN "Veteran" Jawa Timur), yang dirilis di bawah lisensi [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

---

## 🖼️ Pratinjau Antarmuka

<!-- Ganti path di bawah dengan screenshot/GIF hasilmu sendiri -->
> *💡 Tips: Taruh screenshot tampilan **Editor + Flowchart** (misalnya saat pakai tema Dracula/Catppuccin) atau GIF saat **Live Cursor** bergerak di sini agar README makin hidup!*

---

## ✨ Fitur Baru & Pengembangan

Repositori ini mempertahankan seluruh inti **alur?** (editor + *syntax highlighting*, *flowchart drag-and-drop*, mode dwi-bahasa ID/EN, manajemen berkas virtual, ekspor HTML/PDF, dan dukungan grafik/suara/game), lalu menambahkan fitur-fitur berikut:

| Kategori | Fitur Tambahan | Manfaat Utama |
| :--- | :--- | :--- |
| **Kolaborasi** | **Live Cursor & Sorotan Flowchart** | Melihat posisi kursor, nama, warna teman, dan simbol *flowchart* yang sedang mereka klik/edit secara *real-time*. |
| **Kolaborasi** | **Kustomisasi Nama Kolaborator** | Ubah nama tampilan langsung dari *badge* kolaborator (tidak lagi terkunci nama acak). |
| **Kolaborasi** | **Mode Hanya-Baca (*Read-Only Share*)** | Membuat tautan *view-only* untuk membagikan contoh kode/soal tanpa risiko terubah. |
| **Editor** | **Cari & Ganti (`Ctrl+F` / `Ctrl+H`)** | Memudahkan navigasi dan *refactoring* nama variabel, `proc?`, atau `sub?`. |
| **Pembelajaran** | **Konverter Bahasa (*Read-Only View*)** | Menerjemahkan AST dari `parseProgram()` ke sintaks **Python**, **JavaScript**, atau **C++**. |
| **Visual** | **Tema Editor Beragam** | Dukungan palet **Dracula**, **Catppuccin**, **Nord**, dan **Tokyo Night**. |
| **Visual** | **Kustomisasi Font & *Split View*** | Pengaturan ukuran font (`Ctrl+` / `Ctrl-`), font ligatur (**Fira Code** / **JetBrains Mono**), dan *resizer* panel mulus. |
| **Visual** | **Gaya Diagram & Warna Cabang** | Pilihan gaya **Klasik (Raptor)**, **Minimalis Flat**, **Rounded Modern**, dan **Neon/Blueprint** dengan panah **Benar (hijau)** & **Salah (merah)**. |

---

## 📂 Detail Fitur *(Klik untuk Membuka)*

<details>
<summary><b>🤝 Detail Kolaborasi Real-Time (Yjs + Supabase)</b></summary>
<br>

- **Sinkronisasi Kursor:** Memanfaatkan Supabase *Broadcast* untuk mengirim posisi baris/kolom kursor dan ID node *flowchart* yang aktif.
- **Identitas Kolaborator:** Nama dan warna disimpan secara lokal di browser dan langsung disinkronkan melalui *Presence* saat diperbarui.
- **Tautan Read-Only:** Menambahkan parameter URL khusus sehingga penerima tautan dapat membaca dan menjalankan program tanpa bisa mengubah kode.
</details>

<details>
<summary><b>🎨 Detail Kustomisasi Visual & Antarmuka</b></summary>
<br>

- **Palet Warna Editor:** Tersedia tema *Dracula*, *Catppuccin*, *Nord*, dan *Tokyo Night* di samping tema gelap/terang bawaan.
- **Tipografi & Tata Letak:** Mendukung *Fira Code* dan *JetBrains Mono* (dengan ligatur) serta rasio lebar panel **Editor vs Flowchart** yang bisa digeser secara bebas.
- **Gaya Flowchart:** Pengguna dapat mengganti gaya bentuk simbol tanpa memengaruhi logika eksekusi.
</details>

<details>
<summary><b>🔁 Detail Konverter Pseudocode ke Bahasa Lain</b></summary>
<br>

- Membaca struktur **AST** hasil `parseProgram()` secara langsung.
- Menyediakan tampilan *read-only* dalam format **Python**, **JavaScript**, dan **C++** lengkap dengan tombol **Salin Kode** untuk membantu transisi belajar dari logika *flowchart* ke pemrograman teks.
</details>

---

## ⌨️ Pintasan Keyboard

<details open>
<summary><b>Lihat daftar pintasan cepat</b></summary>

| Pintasan | Fungsi |
| :--- | :--- |
| `Ctrl + F` | Membuka bilah **Cari** di editor |
| `Ctrl + H` | Membuka bilah **Cari & Ganti** di editor |
| `Ctrl + +` / `Ctrl + -` | Memperbesar / memperkecil ukuran font editor |
| `Esc` | Menutup bilah Cari & Ganti atau modal aktif |

</details>

---

## 🚀 Cara Menjalankan

1. **Unduh / Clone** repositori ini:
   ```bash
   git clone https://github.com/USERNAME/REPO-NAME.git
   ```
2. Buka file `index(1).html` (atau file HTML utama) langsung di browser modern (Chrome, Edge, atau Firefox).
3. *(Opsional)* Untuk mengaktifkan kolaborasi *real-time*, pastikan koneksi internet aktif agar dapat terhubung ke layanan **Supabase**.

---

## 🛠️ Teknologi

- **Core:** HTML5, CSS3, Vanilla JavaScript
- **Visualisasi:** SVG *Flowchart Renderer* kustom
- **Kolaborasi:** [Yjs](https://yjs.dev/) & [Supabase Realtime](https://supabase.com/) (*Presence* & *Broadcast*)

---

## 🙏 Atribusi & Lisensi

- **Karya Asli:** `alur? v4.5` — Copyright © 2026 **Mohamad Irwan Afandi** (Dosen Sistem Informasi, UPN "Veteran" Jawa Timur).
  - `alur?` adalah proyek pribadi dan bukan produk resmi universitas.
  - Terinspirasi oleh **RAPTOR** (Martin C. Carlisle, Terry A. Wilson, Jeffrey W. Humphries, dan Steven M. Hadfield — US Air Force Academy). Tidak mengandung kode RAPTOR dan tidak berafiliasi dengannya.
- **Pengembangan Lanjutan (Fitur Tambahan & UI/UX):** **Irsyad Rif'atulloh Fatah**
- **Lisensi:** Proyek ini berada di bawah **[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)**. Bebas digunakan dan dimodifikasi untuk keperluan belajar, mengajar, penggunaan pribadi, dan institusi pendidikan/riset publik/pemerintah. Penggunaan komersial memerlukan izin tertulis dari pembuat asli (`andy_afandi@yahoo.com`).
- *(Lihat file `LICENSE` dan `NOTICE` di repositori ini untuk informasi lengkap. Catatan: `alur?` v3.0 dan sebelumnya dirilis di bawah Apache License 2.0).*