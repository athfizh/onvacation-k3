# On Vacation K3 — Website Tugas Semester 1

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Arsip-6b7280?style=for-the-badge)

**Tugas mata kuliah K3 semester 1: website statis multi-halaman.** Dibangun dari template HTML/CSS publik, lalu disesuaikan isi dan temanya untuk kebutuhan tugas.

> Repository ini bersifat arsip akademik. Struktur dan styling berasal dari template pihak ketiga; kontribusi di sini adalah penyesuaian konten, konfigurasi, dan penyusunan halaman.

---

## 📂 Struktur Repository

```text
onvacation-k3/
├── index.html          # Halaman utama
├── about.html          # Tentang
├── feature.html        # Fitur / layanan
├── product.html        # Produk
├── service.html        # Layanan
├── team.html           # Tim
├── testimonial.html    # Testimoni
├── blog.html           # Blog
├── contact.html        # Kontak
├── 404.html            # Halaman error
├── css/                # Stylesheet hasil kompilasi
├── scss/               # Source SCSS
├── js/                 # Script halaman
├── lib/                # Library pihak ketiga (jQuery, slider, dll.)
├── img/                # Aset gambar
├── READ-ME.txt         # Catatan template asli
└── LICENSE.txt         # Lisensi template
```

---

## 📋 Daftar Halaman

| Halaman | File | Isi |
|---|---|---|
| Beranda | `index.html` | Hero, ringkasan layanan, ajakan |
| Tentang | `about.html` | Profil dan latar |
| Fitur | `feature.html` | Daftar keunggulan |
| Produk | `product.html` | Katalog produk |
| Blog | `blog.html` | Daftar artikel |
| Kontak | `contact.html` | Form dan informasi kontak |
| Error | `404.html` | Halaman tidak ditemukan |

---

## 🛠️ Tech Stack & Tools

| Kategori | Teknologi / Tools |
|---|---|
| **Markup** | HTML5 |
| **Styling** | CSS3, SCSS (Sass) |
| **Interaktivitas** | JavaScript, jQuery |
| **Library** | Slider, animasi, ikon (lihat `lib/`) |
| **Editor** | VS Code |
| **Build SCSS** | Sass CLI / ekstensi Live Sass Compiler |
| **Version Control** | Git & GitHub |

---

## 🚀 Cara Menjalankan

Website ini statis, jadi cukup dibuka di browser.

```bash
# Clone repository
git clone https://github.com/athfizh/onvacation-k3.git
cd onvacation-k3

# Buka langsung
start index.html        # Windows
# atau
open index.html         # macOS
```

### Menjalankan dengan live server (disarankan)

```bash
# Bila memakai VS Code
# Klik kanan index.html -> Open with Live Server

# Atau memakai Python
python -m http.server 8000
# lalu buka http://localhost:8000
```

### Mengubah SCSS

```bash
# Compile SCSS ke CSS
sass scss/main.scss css/main.css
```

---

## 🎯 Capaian Pembelajaran

- [x] Menyusun halaman web statis multi-halaman dengan HTML5.
- [x] Menerapkan styling dengan CSS3 dan SCSS.
- [x] Menyesuaikan template pihak ketiga tanpa merusak struktur.
- [x] Menambahkan interaktivitas halaman dengan JavaScript.
- [x] Menjaga konsistensi navigasi antar halaman.

---

## 📚 Referensi

| Referensi | Tautan |
|---|:---:|
| MDN Web Docs | [Akses](https://developer.mozilla.org/) |
| W3Schools HTML | [Akses](https://www.w3schools.com/html/) |
| Sass Documentation | [Akses Docs](https://sass-lang.com/documentation/) |
| jQuery Documentation | [Akses Docs](https://api.jquery.com/) |
| CSS-Tricks | [Akses](https://css-tricks.com/) |

> Lisensi template asli tercantum pada `LICENSE.txt` di dalam repository.

---

## 👨‍💻 Author

**Athaulla Hafizh** — D-IV Teknik Informatika, Politeknik Negeri Malang

[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:athaullahafizh@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athaullahafizh/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://athfizh.github.io/portofolio-athaulla-hafizh/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/athfizh)

---

<div align="center">

<sub>🌊 Arsip tugas semester 1 — website statis multi-halaman</sub>

</div>
