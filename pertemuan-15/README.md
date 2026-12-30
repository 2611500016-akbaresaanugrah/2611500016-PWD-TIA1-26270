# PWD - Pertemuan 15

## Identitas

- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 15 - CRUD DELETE melalui POST dan Persiapan UAS
- Direktori: `pertemuan-15/`
- Baseline: P14
- Database: `db_pwd_2611500016`
- Tabel: `tbl_kontak_2611500016`

## Ringkasan

P15 melanjutkan aplikasi P14 dengan menambahkan DELETE pada tabel kontak.
Operasi CREATE, READ, dan UPDATE dari P14 tetap dipertahankan.
Proses DELETE menggunakan POST, konfirmasi JavaScript, validasi primary key,
MySQLi Prepared Statement, PRG, dan flash message berbasis session.

## Tahapan

- A: Ruang lingkup P15 telah dipahami.
- B.1: Baseline P14 diperiksa; READ, CREATE, UPDATE, dan data tabel berfungsi.
- B.2: Struktur P15 dan layanan Laragon Apache/MySQL tersedia.
- B.3: Basis data dan tabel P14 tersedia; `id` merupakan primary key dengan AUTO_INCREMENT.
- C: Alur DELETE dipahami dan ditentukan.
- D.1: Aksi `hapus` ditambahkan pada pemrosesan POST.
- D.2: `$idHapus` divalidasi menggunakan `FILTER_VALIDATE_INT` minimum `1`.
- E: DELETE dijalankan dengan `DELETE FROM tbl_kontak_2611500016 WHERE id = ?`.
- F: PRG mengarahkan ke `index.php#contact` dan pesan disimpan melalui session.
- G: Formulir dan tombol Edit/Delete ditambahkan pada halaman READ.
- H: Persiapan UAS CRUD, PHP, MySQLi, session, PRG, dan Git telah didokumentasikan.
- I: Seluruh penugasan P15 telah diselesaikan.

## Pengujian

- PHP syntax: Lulus.
- Halaman P15: Dapat diakses melalui localhost.
- Konfirmasi Cancel: Record tetap tersedia.
- Konfirmasi OK: Penghapusan berhasil.
- Primary key tidak valid: Pesan kesalahan tampil.
- Primary key tidak ditemukan: Pesan kesalahan tampil.
- CREATE: Berhasil membuat record uji.
- READ: Record uji dan data kontak tampil.
- UPDATE: Record uji berhasil diperbarui.
- DELETE: Record uji berhasil dihapus.
- Reload dan persistensi: Record uji tidak muncul kembali.
- Siklus CRUD: Berhasil melalui browser.

## Hasil Akhir

- P14 tidak diubah.
- Record uji dibersihkan.
- Database akhir berisi 6 record dengan ID 2 sampai 7.
- Struktur dan data diekspor ke `pertemuan-15/db_pwd_nim.sql`.
- README dan seluruh perubahan P15 telah dipush ke GitHub.
