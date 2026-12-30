# PWD - Pertemuan 15 (DELETE melalui POST dan Integrasi CRUD)

## Identitas Pengembangan

- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 15
- Topik: CRUD - DELETE melalui POST dan Persiapan UAS
- Direktori pengembangan: `pertemuan-15/`
- Baseline: Kode final P14
- Nama database: `db_pwd_2611500016`
- Nama tabel: `tbl_kontak_2611500016`

## Ruang Lingkup P15

Pengembangan P15 melanjutkan aplikasi P14 dengan menambahkan operasi DELETE pada tabel
`tbl_kontak_2611500016` serta mengintegrasikan operasi CRUD.

Ruang lingkup pengembangan meliputi:

1. Penambahan formulir Delete pada halaman READ.
2. Pengiriman permintaan penghapusan menggunakan metode POST setelah konfirmasi pengguna.
3. Pemeriksaan metode HTTP dan validasi *primary key*.
4. Eksekusi DELETE menggunakan MySQLi *Prepared Statement* dengan kondisi WHERE berdasarkan *primary key*.
5. Penerapan PRG dan *flash message* berbasis session.
6. Integrasi dan pengujian CREATE, READ, UPDATE, dan DELETE pada satu tabel.
7. Identifikasi dan perbaikan galat serta pembaruan dokumentasi.
8. Pengelolaan perkembangan kode menggunakan Git/GitHub.

Operasi CREATE, READ, dan UPDATE dari P14 tetap dipertahankan. Pengelolaan data lebih dari satu tabel
tidak termasuk dalam pembahasan P15.

## Catatan Tahapan Pengembangan

### Tahap A - Pendahuluan

- Posisi P15: Melanjutkan aplikasi P14 dengan menambahkan operasi DELETE dan mengintegrasikan CRUD.
- Fokus pengembangan: Penghapusan data melalui POST dan integrasi CRUD pada satu tabel.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

### Tahap B.1 - Pemeriksaan Artefak P14

- Direktori sumber: `pertemuan-14/`
- READ, CREATE, dan UPDATE: Implementasi tersedia pada baseline P14.
- DELETE: Belum tersedia pada baseline P14.
- Status aplikasi P14: Dapat dijalankan melalui `http://localhost/pwd/ti1a/2611500016-PWD-TIA1-26270/pertemuan-14/`.
- Fitur READ: Berhasil menampilkan data dari tabel P14.
- Fitur CREATE: Berhasil membuat record uji P14 pada tabel P14.
- Fitur UPDATE: Berhasil mengubah record uji P14 dengan ID 8 menjadi nama dan data terbaru.
- Status pemeriksaan: Berhasil.
- Catatan kendala: Tidak ada. Artefak P14 tidak diubah.

### Tahap B.2 - Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

- Lokasi direktori proyek: `pertemuan-15/`
- Berkas `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, dan `style.css`: Tersedia.
- Direktori `img/` dan `foto-profil.jpg`: Tersedia.
- README P15: Tersedia.
- Berkas SQL tidak disalin pada tahap penyalinan baseline; berkas `db_pwd_nim.sql` diekspor setelah pengujian P15.
- Apache: Berjalan dan berhasil merespons permintaan aplikasi P14/P15.
- MySQL: Berjalan dan dapat diakses melalui MySQL CLI Laragon.
- Alamat aplikasi P15: `http://localhost/pwd/ti1a/2611500016-PWD-TIA1-26270/pertemuan-15/`.
- Pemeriksaan sintaks PHP (`index.php`, `koneksi.php`, `fungsi.php`): Lulus.
- Status struktur berkas dan lingkungan: Berhasil.
- Catatan kendala: Tidak ada. Berkas P14 tetap tidak diubah.

### Tahap B.3 - Pemeriksaan Basis Data dan Tabel Kontak

- Konfigurasi aplikasi P14 yang dipertahankan: database `db_pwd_2611500016`, tabel `tbl_kontak_2611500016`.
- Primary key: `id`, bertipe `INT`, `PRIMARY KEY`, dan `AUTO_INCREMENT` menurut dump P14.
- Basis data live dan tabel tersedia serta dapat diakses.
- Jumlah record saat pemeriksaan awal: 9.
- Jumlah record setelah pengujian CRUD dan pembersihan record uji: 6.
- ID record akhir yang tersimpan: 2 sampai 7.
- Atribut sesuai struktur P14: `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, dan `pesan`.
- Record uji P14/CREATE tersedia; tidak ada database atau tabel baru yang ditambahkan.
- Status pemeriksaan: Berhasil.
- Catatan kendala: Tidak ada.

### Tahap C - Memahami Konsep dan Alur Operasi DELETE

- Operasi: DELETE berdasarkan primary key (`id`).
- Metode pengiriman: POST setelah konfirmasi pengguna.
- Pemrosesan: Validasi primary key dan MySQLi *Prepared Statement*.
- Penanganan hasil: PRG dan *flash message* berbasis session.
- Tujuan penghapusan: Satu record pada tabel P14 `tbl_kontak_2611500016`.
- Urutan pemrosesan: Periksa POST, validasi `id`, jalankan DELETE `WHERE id = ?`, simpan pesan session, lalu redirect.
- Perubahan kode: Belum dilakukan pada tahap ini.
- Status: Alur operasi DELETE telah dipahami.

### D.1 Menambahkan Aksi DELETE

- Berkas: `index.php`
- Lokasi: Pemeriksaan daftar aksi formulir POST.
- Aksi yang diizinkan: `tambah`, `update`, dan `hapus`.
- Status: Selesai.

### D.2 Validasi Primary Key DELETE

- Berkas: `index.php`
- Variabel: `$idInput` dan `$idHapus`.
- Validasi: `FILTER_VALIDATE_INT` dengan minimum `1`.
- Status: Kode validasi telah ditambahkan.
- Pengujian fungsional: Dilakukan pada tahap G.

### E. Menjalankan Operasi DELETE

- Berkas: `index.php`
- Kueri: `DELETE FROM tbl_kontak_2611500016 WHERE id = ?`.
- Pemrosesan: MySQLi Prepared Statement.
- Parameter: `$idHapus` dengan tipe integer.
- Pemeriksaan hasil: `mysqli_stmt_affected_rows()`.
- Penanganan hasil: Pesan keberhasilan atau kesalahan melalui session.
- Penutupan statement: `mysqli_stmt_close()`.
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Kode DELETE telah ditambahkan.

### F. Menerapkan PRG dan Flash Message

- Pengalihan: `index.php#contact` setelah pemrosesan DELETE.
- Pola: Post-Redirect-Get (PRG).
- Pesan: Keberhasilan dan kesalahan melalui session.
- Penampilan pesan: Menggunakan mekanisme flash message P14.
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Pemeriksaan kode selesai.

### G. Menambahkan Formulir DELETE

- Berkas: `index.php` dan `style.css`.
- Formulir: POST dengan nilai `aksi` dan `id`.
- Konfirmasi: JavaScript `confirm()`; pembatalan diuji dengan dialog dan record tetap ada setelah reload.
- Tampilan: Tombol Edit dan Delete pada setiap record.
- Pengujian penghapusan dan pesan flash: Berhasil.
- Pengujian konfirmasi OK melalui peramban: Berhasil menghapus record uji dengan ID 1.
- Pengujian konfirmasi Cancel melalui peramban: Record tetap ada dan tidak dihapus.
- Pengujian siklus CREATE-READ-UPDATE-DELETE melalui peramban: Berhasil.
- Record uji CREATE: `P15 CRUD Test`, dibuat melalui formulir dan ditampilkan pada halaman READ.
- Record uji UPDATE: `P15 CRUD Updated`, diperbarui melalui tautan Edit dan ditampilkan pada halaman READ.
- Record uji DELETE: Dihapus kembali melalui tombol Delete sehingga tidak tersimpan pada basis data akhir.
- Pemeriksaan primary key tidak valid: Pesan kesalahan berhasil ditampilkan.
- Pemeriksaan primary key yang tidak ditemukan: Pesan kesalahan berhasil ditampilkan.
- Pemeriksaan data setelah halaman dimuat ulang: Berhasil; record dengan ID 1 tidak muncul kembali dan flash berhasil hanya ditampilkan satu kali.
- Status: Selesai.

### H. Persiapan UAS

- Ruang lingkup: Pengembangan aplikasi CRUD satu tabel.
- Materi: HTML, CSS, PHP, MySQLi, validasi, session, PRG, dan Git/GitHub.
- Durasi UAS: 100 menit.
- Lingkungan pengerjaan: Laragon dan localhost.
- Pengumpulan: Repositori GitHub dan LMS.
- Status: Persiapan teknis dan materi telah diperiksa.

### I. Penugasan Pertemuan 15

- Baseline P14 dipertahankan tanpa perubahan.
- Formulir DELETE tersedia pada setiap record dengan metode POST dan konfirmasi JavaScript.
- Primary key `id` divalidasi sebelum DELETE dijalankan.
- Penghapusan menggunakan MySQLi Prepared Statement dengan `WHERE id = ?`.
- PRG dan flash message berhasil diterapkan.
- CREATE, READ, UPDATE, dan DELETE telah diuji pada aplikasi P15.
- Basis data diekspor ke `db_pwd_nim.sql`.
- Status akhir: Selesai.
