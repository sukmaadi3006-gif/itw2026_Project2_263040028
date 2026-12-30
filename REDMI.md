# Pangkas Raka

Dokumentasi ini menjelaskan struktur HTML, stylesheet CSS, pilihan warna dan font, serta layout situs **Pangkas Raka**. Situs ini merupakan website sederhana untuk usaha pangkas rambut, dibuat dengan HTML dan CSS tanpa framework.

## Isi proyek

```text
.
├── index.html        # Beranda dan informasi keunggulan
├── layanan.html      # Daftar layanan dan harga
├── galeri.html       # Contoh model rambut
├── tentang.html      # Profil pemilik
├── kontak.html       # Form pemesanan dan informasi lokasi
└── css/
    └── style.css     # Gaya visual yang digunakan semua halaman
```

Semua halaman memakai stylesheet yang sama sehingga navigasi, warna, tipografi, dan elemen visual tetap konsisten.

## Halaman

- **Beranda (`index.html`)** — menampilkan bagian hero, tombol pemesanan, dan tiga keunggulan layanan.
- **Layanan (`layanan.html`)** — menampilkan daftar layanan, durasi atau keterangan, dan harga.
- **Galeri (`galeri.html`)** — menampilkan enam nama model rambut dalam susunan kartu.
- **Tentang (`tentang.html`)** — memperkenalkan pemilik dan konsep layanan personal.
- **Kontak (`kontak.html`)** — menyediakan form pesan yang diarahkan ke WhatsApp serta informasi alamat dan jam buka.

Navigasi di bagian atas menghubungkan kelima halaman. Bagian bawah setiap halaman menampilkan alamat dan jam operasional.

## Warna

Warna utama disimpan sebagai custom properties pada `:root` di `css/style.css`, sehingga dapat digunakan kembali dan diubah dari satu tempat.

| Variabel     | Kode warna | Penggunaan                                                                      |
| ------------ | ---------- | ------------------------------------------------------------------------------- |
| `--kopi-tua` | `#2b1a10`  | Latar header dan footer, serta teks utama pada latar terang.                    |
| `--coklat`   | `#5a3620`  | Tautan, latar hero, garis/border kartu, dan teks harga.                         |
| `--kulit`    | `#9a6236`  | Aksen, garis fokus, efek hover tombol, dan salah satu warna pola tiang barber.  |
| `--karamel`  | `#d8b48a`  | Logo, latar tombol dan tautan aktif, serta teks footer.                         |
| `--susu`     | `#f0e2cf`  | Latar halaman, teks pada area gelap, dan warna selang-seling pola tiang barber. |

Kombinasi cokelat dan krem memberi kesan hangat yang sesuai dengan tema barbershop. Teks utama menggunakan warna kopi tua di atas latar susu, sedangkan hero memakai teks susu di atas cokelat. Tombol berubah menjadi warna kulit dengan teks putih saat diarahkan kursor. Elemen interaktif juga memiliki outline saat menerima fokus keyboard.

Ada beberapa warna langsung di CSS selain palet utama: teks tombol saat hover menggunakan putih (`#fff`), dan textarea memakai latar putih (`#fff`) agar area input mudah dibedakan.

## Font dan tipografi

Setiap halaman memuat dua font dari Google Fonts:

- **Karla** digunakan untuk teks isi, navigasi, tombol, label, dan form. Teks normal menggunakan bobot 400, sedangkan teks tebal menggunakan bobot 700.
- **Alfa Slab One** digunakan untuk judul `h1`–`h3` dan logo. Bentuk slab-serif tebal memberi karakter kuat pada identitas barbershop. CSS menetapkan bobot 400 untuk keluarga font ini.
- **Arial** dan **Georgia** berfungsi sebagai fallback jika font Google tidak tersedia; kategori generik `sans-serif` dan `serif` menjadi fallback terakhir.

Ukuran judul utama dan subjudul memakai `clamp()`, sehingga dapat menyesuaikan ukuran layar tanpa menjadi terlalu kecil atau terlalu besar. Tinggi baris global `1.7` membantu keterbacaan paragraf.

## Layout dan komponen CSS

- **Kerangka halaman:** `body` menggunakan Flexbox dengan arah kolom dan tinggi minimum satu viewport. `main` mengisi ruang yang tersisa, sehingga footer terdorong ke bawah pada halaman yang kontennya pendek.
- **Lebar konten:** `.wadah` membatasi lebar maksimum konten hingga 1100 px, dengan lebar 92% pada layar yang lebih kecil dan margin otomatis untuk menengahkan konten.
- **Header dan navigasi:** `.kepala` menjadi bilah berwarna gelap. `.baris` menggunakan Flexbox untuk menempatkan logo dan navigasi serta mengatur jarak dan perataan.
- **Hero:** `.hero` menonjolkan pesan utama pada beranda dengan latar cokelat, teks terang, perataan tengah, dan padding responsif.
- **Kisi kartu:** `.kisi` menggunakan CSS Grid dengan kolom `auto-fit`. Lebar minimum kartu mengikuti ruang yang tersedia, sehingga jumlah kolom menyesuaikan lebar layar.
- **Dua kolom:** `.dua` menggunakan Grid dua kolom untuk profil dan kontak. Pada layar berukuran 768 px ke bawah, susunan berubah menjadi satu kolom.
- **Daftar harga:** `.harga li` menggunakan Flexbox untuk memisahkan nama layanan dan harga; garis putus-putus membedakan tiap baris.
- **Galeri dan potret:** `.foto` memakai rasio aspek dan latar gradasi sebagai area foto. Saat ini isi galeri dan potret berupa teks placeholder, bukan gambar foto sungguhan.
- **Form kontak:** textarea dibuat selebar kontainer, memiliki padding, border, dan latar putih. Tombol form menggunakan gaya `.tombol`.
- **Footer:** memakai latar kopi tua, teks karamel, dan perataan tengah.
- **Tiang barber:** `.tiang` membuat garis dekoratif berpola diagonal menggunakan `repeating-linear-gradient`.

## Tampilan responsif

CSS menggunakan media query untuk menyesuaikan tampilan:

- Pada lebar layar **700 px ke bawah**, navigasi desktop disembunyikan dan tombol hamburger ditampilkan. Checkbox tersembunyi mengendalikan buka-tutup menu, dan tiga garis ikon berubah menjadi tanda silang saat menu terbuka.
- Pada lebar layar **768 px ke bawah**, bagian `.dua` berubah menjadi satu kolom dan isi header diratakan ke tengah.
- Pada lebar layar **480 px ke bawah**, navigasi dipusatkan, jarak tautan diperkecil, dan tombol dibuat selebar kontainer.

## Form pemesanan

Form di `kontak.html` mengirimkan pesan ke URL WhatsApp melalui `https://wa.me/6281234567890` dengan metode GET. Isi textarea memiliki atribut `required`, jadi browser meminta pesan diisi sebelum form dikirim.

Sebelum situs digunakan sungguhan, ganti nomor contoh pada URL WhatsApp dengan nomor bisnis dalam format internasional tanpa tanda `+` atau spasi. Tautan Google Maps saat ini mencari lokasi umum “Bandung”; sesuaikan URL-nya dengan alamat usaha yang sebenarnya.

## Menjalankan situs

Tidak ada proses build atau instalasi dependency. Buka `index.html` di browser untuk melihat situs. Untuk pengalaman pengembangan yang lebih konsisten, jalankan server web lokal dari folder proyek, lalu akses `index.html` melalui alamat server tersebut.

Font Google memerlukan koneksi internet. Jika koneksi tidak tersedia, browser akan menggunakan font fallback yang ditentukan di CSS.
