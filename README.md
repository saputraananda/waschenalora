# Alora Group (Company Profile)

Website company profile **Alora Group**, perusahaan induk (holding) dari Waschen, IKM Laundry,
dan Cleanox.
Domain: https://wascenalora.com

## Tentang

Alora Group menaungi layanan commercial laundry, linen management, healthcare laundry, serta
cleaning service rumah dan kantor di Indonesia. Website ini menjadi pintu masuk grup: profil
perusahaan, ringkasan tiga unit usaha, galeri, testimoni, halaman karier, dan kontak. Konten
tersedia dalam dua bahasa (Indonesia dan Inggris).

Unit usaha yang dinaungi:

| Unit | Bidang | Website |
|---|---|---|
| Waschen Laundry | Laundry premium, kiloan, satuan, antar jemput, B2B | waschenlaundry.com |
| IKM Laundry | Laundry rumah sakit dan linen rental | ikmalora.com |
| Cleanox | Cleaning service rumah dan kantor | cleanoxindonesia.com |

## Lokasi

Daftar lokasi tampil di panel "Find Us" dan diatur di `src/components/ui/LocationSearch.tsx`
(array `locations`). Outlet baru cukup ditambahkan ke array tersebut; nama yang diawali
`Waschen Laundry` otomatis masuk grup outlet komersial.

| Lokasi | Alamat |
|---|---|
| Head Office | Raffles Hills Blok T.11 No. 18, Leuwinanggung, Tapos, Depok |
| IKM Laundry | Gunung Putri, Kabupaten Bogor |
| Waschen Laundry Raffles Hills | Cibubur, Ciracas, Jakarta Timur |
| Waschen Laundry Citra Grand | Nagrak, Gunung Putri, Kabupaten Bogor |
| Waschen Laundry Canadian | Kota Wisata, Bogor |
| Waschen Laundry Sentral Eropa | Kota Wisata, Cibubur |
| Waschen Laundry Legenda Wisata | Wanaherang, Gunung Putri, Kabupaten Bogor |
| Waschen Laundry Transyogi | Jl. Trace Yogie, Jl. Alternatif Cibubur |

## Halaman

| Rute | Isi |
|---|---|
| `/` | Beranda: hero, layanan, alur kerja, klien, testimoni, keberlanjutan, media sosial |
| `/about` | Tentang perusahaan |
| `/careers` | Lowongan kerja aktif |
| `/contact` | Kontak |
| `/[slug]` | Landing page SEO per kata kunci dan lokasi (data di `src/lib/keywords-data.ts`) |

## API

| Endpoint | Fungsi |
|---|---|
| `GET /api/careers` | Mengembalikan daftar lowongan aktif |
| `GET /api/cron/sync-glints-jobs` | Sinkronisasi lowongan dari profil perusahaan di Glints (scraper) |

Endpoint cron dilindungi `CRON_SECRET`. Kirim lewat header `Authorization: Bearer <secret>`
atau query `?secret=`. Di produksi tanpa `CRON_SECRET`, endpoint menolak permintaan.
Data lowongan disimpan sebagai file JSON di `src/lib/db.json`.

## Teknologi

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4, shadcn/ui, Radix UI
- Framer Motion, GSAP, Lenis (smooth scroll), Three.js / React Three Fiber, OGL
- Playwright dan Cheerio untuk scraping lowongan
- Vercel Analytics

## Environment

| Variabel | Fungsi |
|---|---|
| `CRON_SECRET` | Kunci akses endpoint sinkronisasi lowongan |
| `NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION` | Kode verifikasi Google Search Console |

## Menjalankan

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run start
npm run lint
```

Deploy di Vercel: https://wascenalora.com

## Struktur

```
src/
  app/                 halaman, API route, robots, sitemap
  components/
    sections/          seksi beranda (Hero, Services, Workflow, Gallery, dll.)
    animations/, ui/   animasi dan komponen UI dasar
  lib/
    keywords-data.ts   data landing page SEO
    scraper.ts, db.ts  scraper Glints dan penyimpanan lowongan
    LanguageContext.tsx pengalih bahasa ID/EN
  assets/              gambar dan logo
public/                aset statis
```
