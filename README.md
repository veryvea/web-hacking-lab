# web-hacking-lab

Hands-on web application security lab for learning web hacking techniques, vulnerability analysis, exploitation, and mitigation using intentionally vulnerable applications in a safe and controlled environment.

---

> 📺 **Channel YouTube:** [Very Research — @veryresearch](https://www.youtube.com/@veryresearch) · 💻 **GitHub:** [veryacademy057-del](https://github.com/veryacademy057-del)

## 📖 Tentang

Seri lab keamanan aplikasi web: mulai dari menyiapkan server lab (Apache + PHP + MySQL), mengelola database lewat phpMyAdmin, sampai mendemonstrasikan kerentanan web seperti Stored XSS yang berujung web defacement. Aplikasi web sekolah di folder `projectnya/school_website/` sengaja dibuat rentan sebagai target latihan.

## 📚 Daftar Modul

| # | Modul | Isi | Video |
|:-:|-------|-----|:-----:|
| 1 | [PHP & MySQL Server — Instalasi LAMP Stack di Ubuntu](./php-mysql-server/) | Instalasi LAMP Stack (Apache + PHP + MySQL) sebagai fondasi server lab. | [▶️ Tonton](https://youtu.be/nktfpMGrIBc) |
| 2 | [phpMyAdmin & MySQL Setup](./phpmyadmin-mysql-setup/) | Hardening dasar MySQL lalu instal phpMyAdmin untuk kelola database lewat browser. | [▶️ Tonton](https://youtu.be/LI_qbWHc-4w) |
| 3 | [Stored XSS & Web Defacement](./01-stored-xss-defacement/) | Demo Stored XSS: payload tersimpan di database, halaman berubah, lalu cleanup. | [▶️ Tonton](https://youtu.be/XSEhGtyCxfM) |

## 🚀 Cara Mengikuti Lab

1. Ikuti modul sesuai urutan pada tabel di atas.
2. Tiap modul punya README sendiri berisi konsep, langkah praktik, verifikasi, dan troubleshooting bila ada.
3. Video YouTube di kolom terakhir adalah penjelasan langkah demi langkah untuk modul tersebut.
4. Jalankan praktik di lingkungan yang sah: VM lab sendiri atau platform latihan seperti TryHackMe.

## 🧰 Prasyarat

- VirtualBox atau mesin virtual lain (opsional, untuk meniru lingkungan lab)
- Ubuntu Server dengan Apache2, PHP, dan MySQL (lihat modul 1)
- phpMyAdmin untuk mengelola database (lihat modul 2)
- Browser untuk mengakses aplikasi

## 🗂️ Struktur Repo

```text
web-hacking-lab/
├── php-mysql-server/
├── phpmyadmin-mysql-setup/
├── 01-stored-xss-defacement/
├── projectnya/
│   └── school_website/          # aplikasi target (sengaja rentan)
├── LICENSE
└── README.md
```

## 📌 Catatan

- Aplikasi target lab ada di `projectnya/school_website/` — aplikasi sekolah berbasis PHP + MySQL yang sengaja rentan (SQL, upload, panel admin). Jalankan hanya di lingkungan lab, jangan di production.
- Semua teknik di repo ini untuk pembelajaran di lab milik sendiri.

## 🔗 Tautan

- ▶️ YouTube: https://www.youtube.com/@veryresearch
- 💻 GitHub: https://github.com/veryacademy057-del

## 📝 Lisensi

MIT — lihat [LICENSE](./LICENSE).
