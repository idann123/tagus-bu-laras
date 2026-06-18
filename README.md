# 🌲 Taman Wisata Alam Gunung Pancar — Cibuluhland

Website profil destinasi wisata alam di Sentul, Bogor. Menampilkan hutan pinus, perkemahan, glamping, trekking, outbound perusahaan, pemandian air panas, dan galeri foto.

## Tech Stack

- **HTML5** — Struktur halaman
- **Tailwind CSS** (CDN) — Styling utility-first
- **Google Fonts** — Manrope, Inter, Material Symbols Outlined

## Struktur Halaman

| Halaman | File | Deskripsi |
|---------|------|-----------|
| **Beranda** | `index.html` | Hero carousel (3 slide otomatis + tombol prev/next + dots), 
section tentang taman, grid 4 aktivitas (camping, gathering, pre-wedding, trekking), footer |
| **Tentang** | `about.html` | Hero section, misi & cerita, 3 pilar keberlanjutan (konservasi hutan, nol sampah, edukasi lingkungan) |
| **Aktivitas** | `activities.html` | Grid bento 4 aktivitas (camping klasik, glamping, trekking, outbound) + modal detail masing-masing dengan fasilitas, itinerary, harga, dan tombol pesan WhatsApp |
| **Fasilitas** | `facilities.html` | Bento grid fasilitas: pemandian air panas alami, keamanan 24/7, kafe alam, parkir luas |
| **Galeri** | `gallery.html` | Layout masonry 3 kolom dengan lightbox modal (klik gambar untuk zoom) + filter kategori |
| **Kontak** | `contact.html` | Info kontak (WA, email, jam operasional, lokasi), form pesan, peta Google Maps embed |

## Fitur

- **Navigasi responsif** — Navbar sticky dengan menu desktop & mobile toggle
- **Carousel otomatis** — Hero slides berganti tiap 5 detik, pause saat hover
- **Modal detail aktivitas** — Informasi lengkap dengan itinerary, fasilitas, dan link WhatsApp
- **Lightbox galeri** — Klik foto untuk tampilan fullscreen dengan caption
- **Integrasi WhatsApp** — Tombol "Pesan via WhatsApp" pada setiap aktivitas
- **Mobile-first** — Layout menyesuaikan dari HP hingga desktop lebar

## Cara Menjalankan

Website ini **static site** — cukup buka file `index.html` di browser:

```bash
start index.html
```

Atau double-click `index.html` di File Explorer.

## Kontak

- **WhatsApp:** +62 838 5335 9389
- **Email:** info@cibuluhland.com
- **Lokasi:** Sentul, Babakan Madang, Bogor, Jawa Barat
