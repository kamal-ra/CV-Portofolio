# Panduan Edit CV dan Portofolio

Semua isi situs ada di satu file: `index.html`. Kamu cukup mengedit file itu dengan editor teks apa saja (Notepad, VS Code, atau langsung di GitHub).

## 1. Struktur folder

```
repo-kamu/
├── index.html        <- seluruh situs (CV + portofolio)
└── gambar/
    ├── foto.jpg      <- foto profil
    ├── qr.png        <- QR Code (setelah situs online)
    ├── logo/         <- logo tools buatan sendiri (opsional)
    └── ...           <- gambar karya portofolio
```

Nama file dan folder: huruf kecil, tanpa spasi (contoh: `poster-seminar.jpg`).

## 2. Cara mencari bagian yang mau diedit

Tekan **Ctrl+F** lalu cari kata ini:

| Cari | Untuk |
|---|---|
| `SECTION 1: CV` | semua isi CV |
| `TOOLS:` | logo aplikasi |
| `SECTION 2: PORTOFOLIO` | galeri karya |
| `QR CODE` | placeholder QR |
| `WARNA` | warna tema |

**Aturan emas:** untuk menambah item, salin satu blok utuh (dari tag pembuka sampai tag penutupnya), tempel tepat di bawahnya, lalu ganti isinya. Jangan menghapus tag penutup seperti `</li>` atau `</article>`.

## 3. Edit CV

**Pengalaman, pendidikan, organisasi** memakai blok ini:

```html
<article class="item">
  <header><h3>Nama Posisi</h3><span class="waktu">Jan 2025 - Jul 2025</span></header>
  <p class="meta">Nama Organisasi, Kota</p>
  <ul class="poin">
    <li>Apa yang kamu kerjakan + hasilnya.</li>
  </ul>
</article>
```

**Keahlian, bahasa, sertifikasi, kontak** cukup satu baris `<li>...</li>`.

Tips menulis poin: mulai dengan kata kerja, sebut hasilnya, dan pakai angka bila ada (jumlah konten, views, peserta, anggota tim).

## 4. Edit Tools (logo aplikasi)

Salin satu baris ini:

```html
<li class="app" data-nama="Figma" tabindex="0"><img src="https://cdn.simpleicons.org/figma" alt="Figma"></li>
```

- `data-nama` dan `alt`: nama yang muncul saat di-hover.
- Bagian `figma` di alamat gambar: nama logo di [simpleicons.org](https://simpleicons.org). Cari aplikasinya di sana, lalu pakai nama yang tertulis di alamat halaman logonya.
- Pakai logo sendiri: ganti `src` jadi `gambar/logo/nama.svg`.
- Hapus tools yang belum kamu kuasai: hapus satu baris `<li>` utuh.
- Bila logo gagal dimuat, kotaknya otomatis menampilkan dua huruf inisial.

## 5. Edit Portofolio

Satu karya = satu blok `<figure class="karya">`:

```html
<figure class="karya" data-rasio="poster" data-tag="poster desain">
  <img class="gambar" src="gambar/poster-seminar.jpg" alt="Poster seminar media santri">
  <figcaption>
    <h3>Judul Karya</h3>
    <p>Satu kalimat: untuk apa dan hasilnya.</p>
    <a class="link" href="https://alamat-proyek.com">Lihat proyek</a>
  </figcaption>
</figure>
```

**Mengganti placeholder dengan gambar:** ubah `<div class="gambar ph"></div>` menjadi `<img class="gambar" src="gambar/nama-file.jpg" alt="Deskripsi gambar">`.

**Mengatur ukuran (pilih salah satu):**

| Cara | Hasil |
|---|---|
| `data-rasio="kotak"` / `"tinggi"` / `"poster"` / `"lebar"` | bentuk siap pakai, gambar dipotong rapi |
| `style="--r:16/9"` pada `<figure>` | rasio bebas, tulis angka apa saja |
| `data-rasio="asli"` | gambar apa adanya, tanpa dipotong (hanya untuk `<img>`) |

Lebar kolom diatur otomatis: 3 kolom di desktop, 2 di tablet, 1 di HP.

**Tag dan filter:** isi `data-tag="poster desain"` (pisahkan dengan spasi, pakai tanda `-` untuk kata ganda). Tombol filter dan label tag dibuat otomatis.

**Urutan:** karya mengalir per kolom (turun dulu di kolom kiri). Taruh karya terbaik di urutan paling atas.

**Tips gambar:** lebar sekitar 1200 px, format JPG atau WebP, ukuran di bawah 300 KB supaya situs cepat dibuka.

## 6. Foto profil dan QR Code

- **Foto:** cari `<img class="foto"`, ganti isi `src` dengan `gambar/foto.jpg`.
- **QR Code:** setelah situs online, buat QR dari alamat situsmu di generator QR mana pun, simpan sebagai `gambar/qr.png`, lalu di bagian `QR CODE` ganti `<svg class="qr">...</svg>` dengan:

```html
<img class="qr" src="gambar/qr.png" alt="QR Code portofolio">
```

## 7. Warna, font, dan tema

Di awal file ada blok `WARNA`. Ubah nilai heksadesimalnya, jangan ubah namanya.

| Nama | Fungsi |
|---|---|
| `--accent` | oranye: matahari dan garis judul |
| `--hero-bg` | warna latar hero |
| `--bg`, `--surface` | latar halaman dan kartu CV |
| `--text`, `--muted` | teks utama dan teks kecil |
| `--link` | warna tautan dan filter |

Blok pertama untuk tema terang, blok `html[data-tema="gelap"]` untuk tema gelap. Edit keduanya agar serasi.

## 8. Export PDF

Tombol **Simpan PDF** di hero punya tiga pilihan: CV saja, portofolio saja, atau keduanya.

Pengaturan di jendela cetak Chrome:
1. Tujuan: **Simpan sebagai PDF**.
2. Ukuran kertas: **A4**.
3. Margin: **Default**.
4. Nyalakan **Background graphics**, matikan **Headers and footers**.

Kalau CV meluber ke halaman kedua: isi **Scale** dengan 90%, atau sembunyikan item yang kurang penting.

Penanda untuk mengatur apa yang tercetak:
- `data-cetak="sembunyi"`: item tidak ikut ke PDF.
- `class="print-only"`: hanya tampil di PDF (dipakai untuk nomor HP).
- `class="web-only"`: hanya tampil di web.

## 9. Update situs di GitHub

1. Buka repo, klik file yang mau diubah, lalu klik ikon pensil.
2. Edit, lalu klik **Commit changes**.
3. Tunggu 1-3 menit. Kalau tampilan belum berubah, tekan **Ctrl+F5**.

Untuk menambah gambar: **Add file** lalu **Upload files**, masukkan ke folder `gambar`, lalu **Commit changes**.

## 10. Daftar cek sebelum dibagikan

- [ ] Semua teks "Judul", "contoh.com", dan "Satu kalimat" sudah diganti
- [ ] Foto profil dan gambar karya sudah dipasang
- [ ] Tools yang tidak kamu kuasai sudah dihapus
- [ ] Nomor HP: baris `print-only` tetap terbaca lewat "View source" di situs publik. Hapus baris itu sebelum upload kalau kamu tidak mau nomormu publik
- [ ] QR Code sudah diganti dengan QR asli
- [ ] Sudah dites di HP dan di hasil cetak PDF
