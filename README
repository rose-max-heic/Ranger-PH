# Blok Public Health · Ranger HQ

Halaman indeks untuk rangkuman kuliah Blok Public Health, Semester 7.
Dibuat oleh Ranger HQ.

Halaman ini membantu menemukan rangkuman dengan cepat dan menentukan kuliah mana yang perlu didahulukan, berdasarkan blueprint soal ujian blok.

## Fitur

- **Tiga cara melihat kuliah**: berdasarkan topik besar, prioritas soal, atau dosen pengampu.
- **Prioritas dari blueprint**: kuliah dengan 4 soal ditandai prioritas tinggi, 2 soal prioritas sedang, dan kuliah tanpa soal ditandai terpisah.
- **Pencarian**: menyaring judul kuliah dan nama dosen.
- **Penanda sudah dibaca**: centang di tiap kartu, lengkap dengan hitungan progres. Tanda disimpan di browser masing-masing pengguna (localStorage), jadi tidak dibagikan antar orang atau antar perangkat, dan akan hilang jika data browser dihapus.
- **Satu berkas, tanpa instalasi**: hanya HTML, CSS, dan JavaScript biasa, tanpa framework atau proses build.

## Struktur Folder

```
.
├── index.html                 # halaman indeks
├── K.1 Dasar IKM ... .html    # berkas rangkuman per kuliah
├── ...
├── README.md
├── LICENSE
└── .gitignore
```

Berkas rangkuman harus berada di folder yang sama dengan `index.html`, karena link ditulis relatif.

## Menambahkan atau Mengubah Link Rangkuman

Buka `index.html`, cari bagian `LINKS` di awal script, lalu isi dengan format `nomor kuliah: "nama file"`:

```js
var LINKS = {
  2: "K.1 Dasar IKM Epidemiologi - dr. Nining.html",
  9: "Program Imunisasi - dr Siti.html",   // contoh menambah kuliah baru
};
```

Nomor mengikuti nomor kuliah pada blueprint soal. Kuliah yang belum punya link otomatis tampil dengan label "rangkuman segera". Nama file harus persis sama, termasuk huruf besar-kecil, karena GitHub membedakannya.

## Deploy dengan GitHub Pages

1. Buat repositori baru di GitHub, lalu unggah semua berkas, termasuk berkas rangkuman. Ubah nama `ph-index.html` menjadi `index.html`.
2. Buka **Settings → Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Simpan. Setelah beberapa menit, halaman bisa diakses di `https://<username>.github.io/<nama-repo>/`.

Pembaruan berikutnya cukup dengan mengunggah berkas yang diubah ke repositori.

## Catatan Konten

Materi di dalam rangkuman bersumber dari kuliah Blok Public Health, Fakultas Kedokteran UMS, dan hak atas isi kuliah tetap pada para dosen pengampu. Rangkuman ini dibuat untuk keperluan belajar bersama dan bukan pengganti materi resmi atau panduan blok.

## Lisensi

Kode halaman indeks dirilis di bawah [Lisensi MIT](LICENSE). Lisensi ini mencakup kode halaman saja, bukan materi kuliah.
