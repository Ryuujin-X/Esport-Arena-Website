# 🏆 NEXUS ARENA — Esports Registration & Arena Gate System

**NEXUS ARENA** adalah aplikasi web pendaftaran event dan turnamen esports modern berbasis **HTML5, Tailwind CSS, dan Vanilla JavaScript** dengan antarmuka *Frosted Glassmorphism* serta efek spektrum **RGB** dinamis. Sistem ini dirancang mandiri (*zero-backend*) menggunakan penyimpanan otomatis `localStorage` sehingga dapat langsung dijalankan di browser tanpa instalasi server maupun database.

---

## ✨ Fitur Utama

- **🎨 Desain Futuristik & Performa Ringan**
  - Mengusung tema gelap *Cyber Arena* dengan efek kaca transparan (*Glassmorphism*), animasi spektrum RGB pada logo, teks judul, bilah progres, serta tombol interaktif yang teroptimasi GPU agar *scrolling* tetap mulus.
- **📅 Jadwal Multi-Hari & Pembagian Otomatis *Prize Pool***
  - Menampilkan rentang tanggal mulai & selesai event, hitung mundur (*countdown timer*), jam pertandingan per cabang game, serta pembagian otomatis total *Prize Pool* (**Rp 1 Triliun**) secara merata ke setiap cabang game yang dipertandingkan.
- **🎮 Kustomisasi Cabang Game & Latar Belakang Poster**
  - Admin dapat menambah, mengedit, atau menghapus cabang game esports secara bebas (seperti *Valorant*, *Counter-Strike 2*, *League of Legends*, *DOTA 2*, *PUBG: Battlegrounds*, *Call of Duty*, dll.) lengkap dengan pengaturan foto poster latar belakang.
- **🎟️ Alur Verifikasi Tiket 2 Tahap & *Direct Athlete Pass***
  - **Penonton (*Spectator*)**: Mendaftar kategori tiket -> tiket diterbitkan & ditunjukkan oleh **Pelayan 1** -> penonton menyerahkan e-Ticket kepada **Pelayan 2** saat memasuki pintu arena (*Gate In*).
  - **Peserta (*Atlet Esports*)**: Mendaftar tim/skuad & IGN -> langsung memperoleh **Official Athlete Stage Pass** untuk masuk ke area pertandingan tanpa antre tiket penonton.
- **🔒 Kebijakan Kepesertaan Tunggal**
  - Pengguna yang sudah terdaftar sebagai **Penonton** tidak dapat mendaftar sebagai **Atlet Esports**, dan begitu pula sebaliknya.

---

## 🛠️ Teknologi yang Digunakan

- **HTML5 & Vanilla JavaScript (ES6+)** — Logika aplikasi, manajemen *state*, RBAC (*Role-Based Access Control*), dan penyimpanan `localStorage`.
- **Tailwind CSS (CDN)** — *Styling* tata letak responsif untuk desktop maupun perangkat mobile.
- **Lucide Icons & Google Fonts** — Ikon vektor modern dengan tipografi *Inter* dan *JetBrains Mono*.

---

## 🚀 Cara Menjalankan Proyek

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/Ryuujin-X/Esport-Arena-Website.git
   ```
2. **Buka proyek di VSCode atau browser:**
   - Klik dua kali file `index.html` langsung di browser, **atau**
   - Jalankan menggunakan ekstensi **Live Server** di VSCode / taruh di folder `htdocs` XAMPP.

---

## 🔑 Akun Demo Pengujian (1-Klik Login)

Aplikasi dilengkapi fitur **1-Klik Masuk Demo** di halaman login untuk menguji seluruh peran aktor:

| Peran Aktor | Email | Kata Sandi | Hak Akses Utama |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@nexus-esport.id` | `admin123` | Kelola jadwal & tanggal event, atur total *prize pool*, kustomisasi game & poster, kelola akun |
| **Pelayan 1** | `pelayan1@nexus-esport.id` | `pelayan123` | Verifikasi pendaftaran penonton, terbitkan & tunjukkan kartu e-Ticket |
| **Pelayan 2** | `pelayan2@nexus-esport.id` | `pelayan123` | Terima & validasi tiket penonton di pintu masuk arena (*Gate In*) |
| **Pengguna (Penonton)** | `pengguna@nexus-esport.id` | `pengguna123` | Daftar sebagai penonton, tampilkan & serahkan e-Ticket ke Pelayan 2 |
| **Pengguna (Atlet)** | `atlet@nexus-esport.id` | `atlet123` | Daftar sebagai atlet esports & akses *Official Athlete Stage Pass* |

---

## 👨‍💻 Pengembang

Dibuat oleh **[Ryuujin-X](https://github.com/Ryuujin-X)**.