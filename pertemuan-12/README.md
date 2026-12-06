# Pertemuan 12 - CRUD CREATE dengan MySQLi Prepared Statement

## Kondisi Awal P12

- Direktori P12 berada di `C:\laragon\www\pwd\ti1a\2611500016-PWD-TIA1-26270\pertemuan-12`.
- Direktori P11 tetap digunakan sebagai artefak acuan dan tidak diubah.
- Seluruh berkas aplikasi P11 yang diperlukan telah tersalin ke P12.
- Berkas P11 dan P12 identik untuk `index.php`, `koneksi.php`, `fungsi.php`, `script.js`, `style.css`, dan `db_pwd_2611500016.sql`.
- Aplikasi P12 dapat diakses melalui `http://localhost/pwd/ti1a/2611500016-PWD-TIA1-26270/pertemuan-12/`.
- Layanan Apache dan MySQL pada Laragon aktif.
- Profil, navigasi, formulir Kontak, dan penyajian data kontak tetap dapat ditampilkan.
- Database yang digunakan adalah `db_pwd_2611500016`.
- Tabel yang digunakan adalah `tbl_kontak_2611500016`.
- Struktur tabel memiliki sembilan atribut: `id`, `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, dan `pesan`.
- `id` merupakan primary key dengan `AUTO_INCREMENT`.
- Pemeriksaan awal menemukan empat record pada tabel kontak.

## B.2 Struktur dan Lingkungan Pengembangan

- Direktori proyek P12: `C:\laragon\www\pwd\ti1a\2611500016-PWD-TIA1-26270\pertemuan-12`.
- Apache dan MySQL pada Laragon aktif.
- Aplikasi P12 dapat diakses melalui `http://localhost/pwd/ti1a/2611500016-PWD-TIA1-26270/pertemuan-12/`.
- Pengujian akses halaman menghasilkan HTTP 200.
- [koneksi.php](koneksi.php) menggunakan database `db_pwd_2611500016` dan charset `utf8mb4`.
- Berkas P11 tidak dimodifikasi.

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Basis data `db_pwd_2611500016` tersedia pada MySQL.
- Tabel `tbl_kontak_2611500016` tersedia pada database tersebut.
- Struktur tabel diverifikasi melalui MySQL CLI.
- Kolom `id` bertipe `int`, merupakan primary key, dan memiliki `AUTO_INCREMENT`.
- Kolom data: `nama` varchar(50), `email` varchar(255), `semester` tinyint, `tanggal` date,
  `jenis_pesan` varchar(20), `minat` varchar(50), `prodi` varchar(2), dan `pesan` varchar(300).
- Jumlah data awal pada tabel adalah 4 record.

## D.1 Session pada Halaman Utama

- `session_start()` ditulis pada bagian awal `index.php`, sebelum pemanggilan berkas dan keluaran HTML.
- Session digunakan untuk menyimpan pesan flash dan old input P12.

## D.2 Pemeriksaan Metode POST

- Pemrosesan formulir menggunakan `$_SERVER["REQUEST_METHOD"] === "POST"`.
- Pengaksesan halaman melalui GET tidak menjalankan pemrosesan formulir.

## D.3 Pengambilan dan Normalisasi Data Formulir

- Nilai teks formulir diambil melalui `$_POST`.
- Nilai dinormalisasi menggunakan `trim()` pada awal dan akhir teks.
- Nilai non-teks diproses sebagai string kosong.

## D.4 Validasi Sisi Peladen

- Nama divalidasi panjangnya 3 sampai 50 karakter.
- Email diperiksa dengan `FILTER_VALIDATE_EMAIL`.
- Semester harus berupa bilangan bulat dari 1 sampai 14.
- Tanggal diverifikasi menggunakan format dan `checkdate()`.
- Jenis pesan hanya menerima `pertanyaan` atau `saran`.
- Program studi hanya menerima `SI` atau `TI`.
- Pesan wajib diisi dan maksimal 300 karakter.

## D.5 Pengolahan Checkbox

- Nilai checkbox diterima sebagai larik.
- Hanya pilihan `HTML` dan `CSS` yang diterima.
- Minimal satu topik yang diminati harus dipilih.

## D.6 Pengujian Validasi dan Normalisasi

- Halaman P12 masih dapat diakses melalui HTTP 200.
- Permintaan POST dengan nilai teks berpelanggaran validasi diproses oleh PHP.
- Validasi sisi peladen meliputi nama, email, semester, tanggal, jenis pesan, checkbox, program studi, dan pesan.

## E.1 Kueri INSERT

- Kueri INSERT diarahkan ke tabel `tbl_kontak_2611500016`.
- Delapan kolom data disiapkan dengan delapan placeholder `?`.
- Kolom `id` tidak disertakan karena menggunakan `AUTO_INCREMENT`.

## E.2 Persiapan Prepared Statement

- Statement INSERT disiapkan menggunakan `mysqli_prepare()`.
- Kegagalan persiapan menyimpan pesan kesalahan dan old input ke session.

## E.3 Binding Parameter

- Delapan parameter diikat dengan urutan tipe `ssisssss`.
- Semester menggunakan tipe integer `i`; tujuh parameter lainnya menggunakan tipe string `s`.

## E.4 Eksekusi Statement

- Statement dijalankan menggunakan `mysqli_stmt_execute()`.
- Keberhasilan menyimpan pesan sukses ke session.
- Kegagalan menyimpan pesan gagal serta old input ke session.

## E.5 Penutupan Statement

- `mysqli_stmt_close()` dipanggil setelah eksekusi dan pemeriksaan hasil statement selesai.

## E.6 Pengujian Penyimpanan INSERT

- Pengujian valid menggunakan data lengkap menghasilkan satu record baru pada `tbl_kontak_2611500016`.
- Record pengujian memiliki `id` 5 dan nilai sesuai dengan POST yang dikirim.
- Jumlah record berubah dari 4 menjadi 5; data praktikum tidak dihapus.

## F.1-F.6 PRG, Flash Message, dan Old Input

- Permintaan POST diarahkan kembali ke `index.php#contact` menggunakan pola PRG.
- Pesan hasil validasi dan penyimpanan disimpan sementara pada session.
- Pesan hanya ditampilkan satu kali setelah redirect.
- Nilai input, radio, checkbox, dan select dipulihkan dari session ketika proses tidak berhasil.
- Nilai old input ditampilkan menggunakan `htmlspecialchars(..., ENT_QUOTES, "UTF-8")`.
- Pengujian POST valid menampilkan flash success dan menambah satu record baru.
- Pengujian POST invalid menampilkan pesan kesalahan dan mempertahankan nama lama.
- Jumlah record pada akhir pengujian adalah 6.

## G Penugasan Pertemuan 12

- Pemrosesan dan validasi POST diterapkan dengan PHP.
- Normalisasi teks dan pilihan checkbox diterapkan.
- Penyimpanan dilakukan menggunakan MySQLi Prepared Statement.
- PRG, flash message, dan old input diterapkan.
- Keluaran HTML diamankan menggunakan `bersihkan()` dan `htmlspecialchars()`.
- Data berhasil disimpan ditampilkan kembali melalui operasi READ.
- Basis data diekspor ke `db_pwd_2611500016.sql` setelah pengujian CREATE.
- Folder `img/foto-profil.jpg` ditambahkan pada P12 dan dapat diakses melalui halaman P12.