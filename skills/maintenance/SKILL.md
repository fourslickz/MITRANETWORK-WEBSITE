---
name: mitranetwork-maintenance
description: Memelihara website Mitranetwork berbasis Nuxt 3, termasuk halaman, komponen, stylesheet, metadata SEO, dan aset publik.
---

# Skill Pemeliharaan Mitranetwork

Gunakan panduan ini saat memperbaiki bug, memperbarui konten, menambah halaman, atau merapikan website Mitranetwork.

## Alur kerja

1. Baca `AGENTS.md`, lalu periksa halaman atau komponen terkait dan pola implementasi yang sudah ada.
2. Tentukan perubahan sekecil mungkin yang memenuhi kebutuhan dan pertahankan struktur serta gaya situs.
3. Untuk halaman baru, gunakan pola dalam `pages/`, metadata Nuxt yang konsisten, dan tautan navigasi yang sesuai.
4. Untuk perubahan tampilan, periksa `assets/css/main.css` dan komponen bersama sebelum menambah aturan atau markup duplikat.
5. Untuk perubahan URL/domain, sinkronkan canonical, `nuxt.config.ts`, sitemap, robots, dan navigasi sesuai kebutuhan.
6. Periksa perubahan akhir dan jalankan perintah validasi yang relevan jika perubahan memengaruhi kode.

## Batasan khusus

- Bahasa Indonesia adalah bahasa utama/default dan English tersedia sebagai pilihan. Perbarui kedua terjemahan di `composables/useSiteLanguage.ts` untuk semua teks yang terlihat dan metadata SEO.
- Pertahankan atribut `lang` sesuai bahasa aktif dan jangan menghilangkan penyimpanan pilihan bahasa.
- Jangan memasukkan rahasia, kredensial, atau data pelanggan ke dalam repository.
- Jangan menganggap formulir kontak memiliki backend; saat ini formulir menyiapkan email melalui `mailto:`.
- Jangan membuat klaim bisnis atau statistik tanpa sumber yang diberikan.
- Hindari dependensi baru untuk kebutuhan yang bisa ditangani dengan stack saat ini.
- Jaga aksesibilitas dasar: elemen semantik, label jelas, alt gambar, dan fokus keyboard.

## Validasi

- Perubahan kode aplikasi: gunakan `npm run build` untuk memeriksa build produksi bila sesuai.
- Perubahan konten saja: periksa ejaan, tautan, heading, dan metadata terkait.
- Sampaikan file yang berubah serta validasi yang dijalankan atau kendala yang ditemukan.
