# Panduan Agent Project

## Ringkasan

Website Mitranetwork dibuat dengan Nuxt 3 dan Vue. Pertahankan implementasi yang ringan dan ikuti pola yang sudah ada.

## Struktur

- `pages/`: halaman website dan routing otomatis Nuxt.
- `components/`: komponen Vue yang digunakan ulang.
- `assets/css/main.css`: stylesheet utama.
- `public/`: aset statis, termasuk `robots.txt` dan sitemap.
- `nuxt.config.ts`: konfigurasi Nuxt, metadata situs, font, dan prerender.

## Panduan perubahan

- Gunakan Vue Composition API dan `<script setup>` bila halaman memerlukan logika; halaman statis boleh tetap sederhana.
- Gunakan komponen bersama untuk elemen ant halaman yang berulang. Jangan menduplikasi header atau footer.
- Situs menyediakan Bahasa Indonesia dan English. Bahasa Indonesia adalah bahasa utama/default; perubahan teks yang terlihat dan metadata harus tersedia dalam kedua bahasa.
- Gunakan `useSiteLanguage()` dan dictionary `composables/useSiteLanguage.ts` untuk teks antarmuka. Jangan menambahkan terjemahan halaman yang terpisah dari dictionary.
- Pertahankan atribut bahasa dokumen agar mengikuti pilihan bahasa aktif.
- Pastikan layout responsif dan markup semantik serta mudah diakses.
- Untuk halaman baru atau perubahan URL, periksa metadata SEO, canonical URL, navigasi, dan konfigurasi prerender bila relevan.
- Jika domain atau halaman publik berubah, periksa `nuxt.config.ts`, `public/robots.txt`, dan `public/sitemap.xml`.
- Hindari dependensi baru jika kebutuhan dapat dipenuhi dengan Nuxt, Vue, atau CSS yang tersedia.
- Jangan mengklaim studi kasus, metrik, sertifikasi, atau kemampuan bisnis yang belum dikonfirmasi.
- Form kontak saat ini memakai `mailto:`; jangan menyatakan bahwa data disimpan atau dikirim ke backend.

## Perintah project

- `npm run dev`: jalankan server pengembangan.
- `npm run build`: buat build produksi.
- `npm run preview`: pratinjau build produksi.

Jika perubahan memengaruhi aplikasi, jalankan pemeriksaan yang sesuai dan laporkan hasilnya. Jangan mengubah `package-lock.json` secara manual.
