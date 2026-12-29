<div align="center">

# Portfolio Tomi — v1 (Vue 3 Edition)

**Website portofolio pribadi bertema gelap minimalis yang dibangun dengan Vue 3, Vite 8, Tailwind CSS v4, dan dukungan 3 bahasa (ID / EN / JP).**

[![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-8.4-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vue Router](https://img.shields.io/badge/Vue_Router-5.7-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://router.vuejs.org/)
[![ESLint](https://img.shields.io/badge/ESLint-10-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)](https://eslint.org/)

[Live Demo](https://portfolio-tomi.vercel.app/) · [Tampilan](#tampilan-aplikasi) · [Fitur](#fitur-utama) · [Tech Stack](#tech-stack) · [Instalasi](#instalasi--menjalankan-lokal)

<br />

<img src="docs/images/preview-home.png" alt="Portfolio Tomi v1 — Halaman Beranda" width="100%" />

</div>

---

## Ringkasan

**Portfolio Tomi v1** adalah edisi pertama website portofolio pribadi **Ilham Bustomi (Mas Tomi)** yang menonjolkan tampilan gelap bersih dengan aksen emas (*amber-gold*), navigasi responsif (top navbar di desktop dan bottom dock di mobile), katalog **29 proyek** pilihan, daftar Tech Stack & Tools interaktif, serta halaman artikel yang mengambil konten langsung dari **Dev.to API**.

Seluruh dependensi telah dimutakhirkan ke ekosistem terbaru (**Vue 3.5**, **Vue Router 5**, **Vite 8 + Rolldown**, **Tailwind CSS v4 via `@tailwindcss/vite`**, dan **ESLint 10**).

---

## Tampilan Aplikasi

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/images/preview-about.png" alt="Halaman Tentang & Keahlian" width="100%" /><br />
      <strong>Tentang & Keahlian (<code>/about</code>)</strong><br />
      <sub>Profil singkat beserta tab interaktif <em>Tech Stack</em> dan <em>Tools</em> dengan efek hover.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/images/preview-portfolio.png" alt="Halaman Katalog Proyek" width="100%" /><br />
      <strong>Katalog Proyek (<code>/portfolio</code>)</strong><br />
      <sub>Grid responsif berisi 29 proyek lengkap dengan badge teknologi, tautan GitHub, dan demo kondisional.</sub>
    </td>
  </tr>
</table>

---

## Fitur Utama

| Fitur | Deskripsi |
| :--- | :--- |
| **Multi-Bahasa (ID / EN / JP)** | Pergantian bahasa instan via `LanguageSwitcher.vue` dan composable `useI18n.js` yang menerjemahkan navigasi, profil, serta seluruh 29 proyek. |
| **Typewriter Hero** | Animasi ketik dinamis pada halaman beranda (`/`) dengan efek cahaya melingkar pada foto profil. |
| **Tab Tech Stack & Tools** | Pemisahan rapi antara bahasa pemrograman/framework (*Tech Stack*) dan perkakas pengembangan (*Tools*) di halaman `/about`. |
| **Katalog 29 Proyek** | Menampilkan thumbnail proyek, deskripsi terjemahan, ringkasan teknologi, serta tautan GitHub & Live Demo (tombol demo otomatis disembunyikan untuk proyek non-web). |
| **Blog Dinamis (Dev.to)** | Halaman `/blog` menarik artikel terbaru secara langsung melalui `axios` dengan indikator loading dan tampilan tag. |
| **Navigasi Adaptif** | Navbar tetap dengan efek *backdrop blur* di desktop dan navigasi bawah bergaya aplikasi di layar mobile. |

---

## Palet Warna

| Peran | Hex | Penggunaan |
| :--- | :--- | :--- |
| **Obsidian Base** | `#121212` | Latar utama & navbar blur |
| **Surface Card** | `#1e1e1f` | Kartu proyek, panel profil, dropdown bahasa |
| **Border Subtle** | `#383838` | Garis tepi kartu & pemisah halus |
| **Amber Gold** | `#ffdb70` | Aksen utama, indikator tab aktif, hover ikon |
| **Warm Ivory** | `#fffbeb` | Teks utama (`text-amber-50`) |

---

## Tech Stack

| Kategori | Teknologi | Versi |
| :--- | :--- | :--- |
| **Framework** | Vue 3 (Composition API) | `^3.5.48` |
| **Routing** | Vue Router | `^5.7.7` |
| **Styling** | Tailwind CSS + `@tailwindcss/vite` | `^4.3.5` |
| **Build Tool** | Vite (Rolldown) + `@vitejs/plugin-vue` | `^8.4.6` |
| **HTTP Client** | Axios | `^1.23.0` |
| **Linting** | ESLint + `eslint-plugin-vue` | `^10.17.0` |

---

## Struktur Proyek

```text
Portfolio_Tomi/
├── docs/
│   └── images/                  # Tangkapan layar dokumentasi README
├── public/
│   ├── img/                     # Thumbnail aset proyek lokal
│   └── favicon.ico
├── src/
│   ├── assets/
│   │   ├── css/style.css
│   │   └── tailwind.css         # Entry Tailwind CSS v4 (@import & @theme)
│   ├── components/
│   │   └── LanguageSwitcher.vue # Dropdown pemilih bahasa (ID / EN / JP)
│   ├── composables/
│   │   └── useI18n.js           # State & helper terjemahan reaktif
│   ├── locales/
│   │   └── translations.js      # Kamus teks EN, ID, dan JP (termasuk 29 proyek)
│   ├── router/
│   │   └── index.js             # Definisi route (/, /about, /portfolio, /blog)
│   ├── views/
│   │   ├── HomeView.vue         # Halaman beranda & animasi typewriter
│   │   ├── AboutView.vue        # Profil, Tech Stack, dan Tools
│   │   ├── PortfolioView.vue    # Katalog 29 proyek
│   │   └── BlogView.vue         # Artikel dari Dev.to API
│   ├── App.vue                  # Layout utama, navbar desktop & dock mobile
│   └── main.js
├── eslint.config.js             # ESLint 10 flat config (Vue)
├── index.html
├── package.json
└── vite.config.js
```

---

## Instalasi & Menjalankan Lokal

### Prasyarat

- **Node.js** `20.19+` atau `22+`
- **npm** `10+`

### Langkah Cepat

```bash
# 1. Clone repositori
git clone https://github.com/Tomi-012/Portfolio_Tomi.git
cd Portfolio_Tomi

# 2. Instal dependensi
npm install

# 3. Jalankan server pengembangan
npm run dev
```

### Daftar Perintah

| Perintah | Fungsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server pengembangan Vite dengan HMR |
| `npm run build` | Mem-build bundle produksi teroptimasi ke folder `dist/` |
| `npm run preview` | Menjalankan pratinjau lokal dari hasil build produksi |
| `npm run lint` | Menjalankan pemeriksaan ESLint pada seluruh file `.js` dan `.vue` |

---

## Seri Website Portofolio

| Versi | Tema & Stack | Live Demo | Repositori |
| :--- | :--- | :--- | :--- |
| **V1 (Repo ini)** | Dark Minimalist · Vue 3 + Tailwind v4 | [portfolio-tomi.vercel.app](https://portfolio-tomi.vercel.app/) | [Portfolio_Tomi](https://github.com/Tomi-012/Portfolio_Tomi) |
| **V2** | Light Editorial Bento · React 19 + TypeScript + Tailwind v4 | [portofolio-tomi-v2.vercel.app](https://portofolio-tomi-v2.vercel.app/) | [Portofolio_Tomi-v2](https://github.com/Tomi-012/Portofolio_Tomi-v2) |
| **V3 Raiden Ei** | Electro Violet · React 19 + Framer Motion 15 | [portofolio-tomi-v3-ei.vercel.app](https://portofolio-tomi-v3-ei.vercel.app/) | [Portofolio_Tomi-v3_Ei](https://github.com/Tomi-012/Portofolio_Tomi-v3_Ei) |
| **V3 Yae Miko** | Sakura Pink · React 19 + Framer Motion 15 | [portofolio-tomi-v3-yae.vercel.app](https://portofolio-tomi-v3-yae.vercel.app/) | [Portofolio_Tomi-v3_Yae](https://github.com/Tomi-012/Portofolio_Tomi-v3_Yae) |

---

<div align="center">

Dibuat oleh **[Ilham Bustomi (Mas Tomi)](https://github.com/Tomi-012)**

</div>
