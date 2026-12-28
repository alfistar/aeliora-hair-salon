# Aeliora Hair Salon

Website statis bertema salon rambut (**Aeliora Hair Salon**) yang dibangun menggunakan HTML5, CSS3, JavaScript, serta pustaka frontend seperti Bootstrap, AOS, GLightbox, Isotope, Swiper, dan PureCounter. Situs ini dapat diakses secara langsung di [https://alfistar.github.io/aeliora-hair-salon/](https://alfistar.github.io/aeliora-hair-salon/).

---

## Fitur Utama

* **Halaman Beranda (`index.html`)**: Menampilkan bagian *hero*, *tentang kami*, ringkasan *layanan kami*, keunggulan dan statistik counter (*PureCounter*), galeri dengan filter kategori (*Isotope* / *GLightbox*), testimoni pelanggan (*Swiper*), *call-to-action*, serta informasi operasional dan kontak di *footer*.
* **Daftar Layanan (`layanan.html`)**: Menyajikan tabel layanan perawatan rambut beserta deskripsi dan harga (`Hair Cut`, `Hair Coloring`, `Smoothing`, `Hair Spa`, `Creambath`, dan `Hair Styling`).
* **Galeri Hasil Perawatan (`galeri.html`)**: Menampilkan koleksi foto hasil perawatan dan penataan rambut dengan tombol filter interaktif (`Semua`, `Coloring`, `Treatment`, `Styling`, `Cutting`).
* **Halaman Booking (`booking.html`)**: Menyediakan form pemesanan jadwal (nama lengkap, nomor WhatsApp, pilihan layanan, tanggal, jam, dan catatan) serta informasi keunggulan pemesanan.
* **Riwayat Pesanan (`riwayat.html`)**: Menampilkan tabel riwayat booking dengan filter status (`Semua`, `Proses`, `Selesai`), tombol aksi (`Detail`, `Edit`, `Batal`, `Rating`), serta modal detail booking.

---

## Struktur Direktori
* `index.html` — Halaman utama / beranda
* `layanan.html` — Halaman daftar layanan dan harga
* `galeri.html` — Halaman galeri dengan filter kategori
* `booking.html` — Halaman form pemesanan jadwal
* `riwayat.html` — Halaman riwayat pesanan dan modal detail booking
* `portfolio-details.html` & `inner-page.html` — Halaman tambahan dari template dasar
* `assets/css/` — Stylesheet utama (`style.css`, `style_booking.css`, `style_galeri.css`, `style_layanan.css`, `style_riwayat.css`)
* `assets/js/` — Skrip utama (`main.js`)
* `assets/img/` — Aset gambar logo, banner, foto salon, testimoni, dan foto portofolio/galeri
* `assets/vendor/` — Pustaka pihak ketiga (`aos`, `bootstrap`, `bootstrap-icons`, `glightbox`, `isotope-layout`, `php-email-form`, `purecounter`, `swiper`)
* `assets/scss/` & `forms/` — Berkas SCSS serta berkas formulir bawaan template (`contact.php`)

---

## Cara Menjalankan
* **Akses Langsung**: Kunjungi tautan live di [https://alfistar.github.io/aeliora-hair-salon/](https://alfistar.github.io/aeliora-hair-salon/).
* **Menjalankan secara Lokal**: Ekstrak berkas proyek lalu buka `index.html` di peramban web atau jalankan melalui *local server* (seperti Live Server di VS Code).

---

## Catatan Pengembangan
* Form pemesanan pada `booking.html` dan tombol aksi pada `riwayat.html` saat ini masih berupa antarmuka/navigasi statis tanpa penyimpanan data persisten atau integrasi backend/WhatsApp otomatis.
* Beberapa halaman tambahan seperti `portfolio-details.html` dan `inner-page.html` masih berisi struktur awal template *Rapid* dan belum disesuaikan sepenuhnya dengan konten Aeliora Hair Salon.
