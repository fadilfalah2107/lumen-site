# Website Lumen

Website perkenalan **Lumen**, ekstensi Chrome yang membuat dua belas situs harianmu lebih tenang: tema kaca, iklan dan distraksi disingkirkan, mode privasi, dan pengingat waktu harian yang tidak memaksa.

**Buka situsnya: [fadilfalah2107.github.io/lumen-site](https://fadilfalah2107.github.io/lumen-site/)**

[![Halaman depan Lumen](og.png)](https://fadilfalah2107.github.io/lumen-site/)

![Version](https://img.shields.io/badge/versi-1.2.0-c6f432?style=flat-square&labelColor=111113)
![Manifest](https://img.shields.io/badge/Manifest-V3-e0a458?style=flat-square&labelColor=111113)
![Privacy](https://img.shields.io/badge/privasi-100%25%20lokal-7fb7a4?style=flat-square&labelColor=111113)
![Pages](https://img.shields.io/badge/GitHub%20Pages-aktif-8ea6de?style=flat-square&labelColor=111113)

---

## Pasang Lumen

1. Unduh [`lumen-1.2.0.zip`](https://fadilfalah2107.github.io/lumen-site/lumen-1.2.0.zip), lalu ekstrak ke sebuah folder.
2. Buka `chrome://extensions` (atau `edge://extensions`).
3. Nyalakan **Mode developer** di pojok kanan atas.
4. Klik **Muat yang belum dikemas**, lalu pilih folder hasil ekstrak.
5. Halaman sambutan terbuka: pilih suasana dan nama panggilanmu.

Lumen berjalan di Chrome, Edge, Brave, dan browser Chromium lain.

## Situs yang didukung

| Situs | Yang dilakukan Lumen |
| :--- | :--- |
| **YouTube** | Sembunyikan iklan dan Shorts, lewati iklan video, Shorts jadi player biasa, kecepatan diingat per channel, 5 tata letak |
| **Instagram** | Sembunyikan postingan promosi, saran akun, Reels, Stories, jumlah suka, dan promosi Threads |
| **Threads** | Kartu Hari Ini di kolom kanan, sembunyikan iklan, saran akun, dan angka suka, balasan, repost |
| **Facebook** | Sembunyikan postingan bersponsor, iklan kolom kanan, saran teman, Reels, dan Cerita |
| **WhatsApp Web** | Mode Privasi, sembunyikan Status, Saluran, Komunitas, Meta AI, dan ajakan aplikasi |
| **TikTok** | Lewati video bersponsor, sembunyikan angka, LIVE, Shop, drama pendek, dan koin |
| **Telegram Web** | Mode Privasi, sembunyikan Cerita, saran, dan pesan bersponsor (versi K dan A) |
| **Google Drive** | Mode Privasi untuk nama berkas dan pratinjau, sembunyikan tombol Gemini dan meteran penyimpanan |
| **Twitch** | Kartu Hari Ini di beranda, hentikan siaran otomatis di beranda, iklan video dibisukan dan diredupkan, sembunyikan iklan bingkai, sorotan di atas chat, ajakan belanja, saran channel, dan jumlah penonton |
| **Reddit** | Kartu Hari Ini dan Mode Fokus, sembunyikan postingan bersponsor, ajakan mendaftar, kolom kanan, dan angka upvote |
| **Pinterest** | Kartu Hari Ini dan Mode Fokus, tata letak pin Mozaik, Rapi, atau Galeri, sembunyikan pin bersponsor dan jendela masuk saat belum masuk akun |
| **Gmail** | Mode Privasi untuk pengirim dan subjek, sembunyikan angka belum dibaca, Kartu Hari Ini dan Mode Fokus di Kotak Masuk |

## Fitur utama

- **Tema kaca**: 6 preset suasana, 4 permukaan, 11 latar gradien atau foto sendiri.
- **Lumen Studio** (`Alt+Shift+L`): atur tampilan langsung di halaman, perubahan terlihat seketika.
- **Mode Sunting** (`Alt+Shift+E`): klik bagian halaman mana pun untuk mengatur bagian itu saja.
- **Mode Fokus** (`Alt+Shift+F`): sembunyikan beranda, sisakan jam dan niatmu.
- **Batas harian**: waktu dihitung saat tab dilihat, lalu diingatkan dengan tenang tanpa dikunci.
- **Lumi**: maskot kecil yang matanya mengikuti kursor, ikut menonton, dan tertidur saat kamu diam.

## Privasi

Tanpa akun, tanpa pelacak, tanpa koneksi keluar. Lumen hanya meminta izin `storage` lokal, dan semua pengaturan tetap di perangkatmu. Pengaturan bisa diekspor dan diimpor sebagai berkas JSON.

---

## Isi repo ini

| Berkas | Isi |
| :--- | :--- |
| `index.html` | Seluruh website dalam satu berkas: HTML, CSS, JavaScript, dan maskot Lumi |
| `og.png` | Gambar pratinjau 1200×630 saat tautan dibagikan |
| `lumen-1.2.0.zip` | Paket ekstensi yang diunduh dari tombol di website |
| `.nojekyll` | Menyuruh GitHub Pages menyajikan berkas apa adanya |

Website dilayani GitHub Pages dari branch `main`, folder root. Kode sumber ekstensi ada di repo terpisah yang privat. `index.html` di sini disalin dari `site/index.html` di repo itu.

### Memperbarui website

1. Ubah `site/index.html` di repo sumber, lalu salin ke sini.
2. Kalau ada versi Lumen baru, ganti `lumen-1.2.0.zip` dan sesuaikan nama berkas di `index.html` dan README ini.
3. Push ke `main`. GitHub Pages memperbarui situs dalam satu atau dua menit.

Untuk melihatnya di komputer sendiri, cukup buka `index.html` di browser. Tidak perlu build atau dependensi.
