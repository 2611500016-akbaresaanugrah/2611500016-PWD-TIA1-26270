# PWD - Pertemuan 14 (UPDATE II)

## Identitas Pengembangan

- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD - UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan-14/`
- Baseline: kode final Pertemuan 13
- Nama database: `db_pwd_2611500016`
- Nama tabel: `tbl_kontak_2611500016`

## Ruang Lingkup P14

Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan perubahan data melalui operasi UPDATE.

Ruang lingkup pengembangan meliputi:

1. Pemrosesan formulir edit menggunakan metode POST.
2. Validasi primary key dan data masukan di sisi peladen.
3. Normalisasi masukan sebelum penyimpanan.
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
5. Penerapan pola Post-Redirect-Get (PRG) dan flash message.
6. Pemertahanan nilai masukan ketika validasi atau UPDATE gagal.
7. Pengujian UPDATE dan verifikasi hasil melalui READ.
8. Dokumentasi perkembangan kode pada README ini.

## Catatan Tahapan Pengembangan

### Tahap A - Pendahuluan

- Posisi P14: melanjutkan UPDATE dari pemilihan dan prefill formulir edit pada P13.
- Fokus pengembangan: validasi dan penyimpanan perubahan data.
- Status: ruang lingkup pengembangan telah dipahami.
- Perubahan kode: belum dilakukan pada tahap ini.

### Tahap B.1 - Pemeriksaan Artefak P13

- Direktori sumber: `pertemuan-13/`
- Status aplikasi P13: dapat dijalankan melalui Laragon.
- Fitur READ: data kontak berhasil ditampilkan.
- Formulir edit: dapat menampilkan data record yang dipilih.
- Fitur CREATE: tetap tersedia pada baseline P13.
- Catatan: pengujian penyimpanan perubahan belum dilakukan karena merupakan implementasi P14.
- Status pemeriksaan: berhasil.

### Tahap B.2 - Penyiapan Direktori P14

- Lokasi proyek: `C:\laragon\www\pwd\ti1a\2611500016-PWD-TIA1-26270\pertemuan-14`
- Berkas yang disalin dari P13: `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, dan `img/foto-profil.jpg`.
- Berkas P13 tidak diubah.
- `README.md` P14 dibuat terpisah dari README P13.
- Status penyiapan: berhasil.

### Tahap B.3 - Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_2611500016`
- Nama tabel: `tbl_kontak_2611500016`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: Ya
- Jumlah record saat pemeriksaan: 7
- Record yang tersedia untuk pengujian: ID 1 sampai 7
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Struktur atribut sesuai: Ya
- Primary key dan `AUTO_INCREMENT` sesuai: Ya
- Record kontak tersedia: Ya
- Hasil pemeriksaan sintaks PHP: `index.php`, `koneksi.php`, dan `fungsi.php` valid.
- Aplikasi P14: HTTP 200 dan bagian READ dapat ditemukan.
- Status pemeriksaan: berhasil.
- Kendala: tidak ada.

## Tahap Berikutnya

Tahap implementasi UPDATE belum dimulai. Langkah berikutnya adalah menyiapkan formulir edit agar mengirim `aksi=update` dan `id` melalui POST.

## D.1 Pemeriksaan Struktur Formulir Edit

- Berkas yang diperiksa: `index.php`
- Elemen formulir: `#contactForm`
- Metode formulir: `POST`
- Tujuan pengiriman: `index.php`
- Pencegahan pengiriman pada mode edit: ditemukan pada baseline P13 dan P14 awal.
- Data lama pada formulir edit: ditampilkan.
- Tombol formulir tambah: tersedia.
- Status pemeriksaan: selesai.

## D.2 Mengaktifkan Pengiriman Formulir Edit

- Berkas: `index.php`
- Lokasi perubahan: elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: sudah dihapus.
- Kelas mode tambah: `form-tambah`
- Kelas mode edit: `form-edit`
- Validasi JavaScript: hanya aktif pada mode tambah.
- Status: selesai.
- Catatan: pengiriman formulir edit telah diaktifkan, tetapi pemrosesan aksi UPDATE belum ditambahkan.

## D.3 Menambahkan Aksi Formulir dan Primary Key

- Lokasi penambahan: setelah elemen pembuka `<form>` pada formulir Kontak.
- Input tersembunyi `aksi=tambah`: ditambahkan pada mode tambah.
- Input tersembunyi `aksi=update`: ditambahkan pada mode edit dengan record ditemukan.
- Input tersembunyi `id`: ditambahkan pada mode edit menggunakan ID data hasil pencarian.
- Nilai ID disisipkan melalui fungsi `bersihkan()`.
- Status: selesai.
- Catatan: mode edit dengan record tidak ditemukan tidak mengirimkan aksi atau primary key.

## D.4 Membedakan Tombol Formulir

- Mode tambah: tombol `Kirim` dan `Batal` ditampilkan.
- Mode edit dengan record ditemukan: tombol `Simpan Perubahan` dan tautan `Batal` ditampilkan.
- Mode edit dengan record tidak ditemukan: tombol pengiriman tidak ditampilkan.
- Tautan Batal: menuju `index.php#contact`.
- Status: selesai.
