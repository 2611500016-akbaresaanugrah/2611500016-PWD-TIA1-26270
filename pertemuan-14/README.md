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

## E.1 Pemeriksaan Metode Permintaan

- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: tetap tersedia sebelum pemrosesan data formulir.
- Hasil pemeriksaan: permintaan GET menampilkan halaman; pemrosesan formulir hanya masuk pada POST.
- Status: selesai.

## E.2 Pemeriksaan Aksi Formulir

- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan `in_array()`.
- Aksi selain nilai yang diizinkan menghasilkan pesan error melalui session, redirect, lalu `exit`.
- Pengujian aksi tidak valid: HTTP 200 setelah redirect dan pesan error tampil.
- Status: selesai.

## E.3 Validasi Primary Key

- Variabel masukan: `$idInput`, dari `$_POST["id"]`
- Variabel hasil: `$idUpdate`
- Fungsi validasi: `FILTER_VALIDATE_INT` dengan batas minimum 1.
- Pengujian `id=abc`: ditolak dengan pesan ID tidak valid.
- Pengujian `id=0`: ditolak dengan pesan ID tidak valid.
- Permintaan dengan aksi `tambah` tidak menjalani validasi ID.
- Status: selesai.

## E.4 Penanganan Permintaan Tidak Valid

- Aksi tidak valid: pesan kesalahan disimpan pada session, lalu redirect dan `exit`.
- Primary key tidak valid: pesan kesalahan dan nilai input kosong disimpan pada session, lalu redirect dan `exit`.
- Urutan: pemeriksaan aksi dan ID berlangsung sebelum pengambilan data formulir.
- Pada tahap E, UPDATE valid ditahan sementara agar tidak masuk ke INSERT; pengaman tersebut dilepas setelah cabang UPDATE selesai pada tahap G.
- Pengujian: semua skenario di atas menghasilkan HTTP 200 setelah redirect.
- Jumlah record setelah pengujian: 7, tidak berubah.
- Status: selesai.

## Status Tahapan

Tahap E selesai sebelum pekerjaan berlanjut ke F. Pengaman sementara UPDATE pada tahap tersebut dilepas setelah cabang penyimpanan selesai di G.5. Seluruh tahap A–K kini selesai.

## F.1 Mengambil Data Masukan dari Formulir

- Data teks `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `prodi`, dan `pesan` diambil melalui `$_POST`.
- Setiap nilai teks diperiksa bertipe string dan dinormalisasi dengan `trim()`.
- Checkbox `minat` hanya menerima nilai `HTML` dan `CSS`.
- Pengambilan data dilakukan untuk aksi tambah dan edit.
- Saat F.1 dikerjakan, pengaman sementara UPDATE masih aktif; pengaman tersebut dilepas setelah penyimpanan UPDATE selesai di G.5.
- Pemeriksaan sintaks PHP: berhasil.
- Pengujian aksi tambah dengan input kosong tetap menampilkan validasi.
- Pengujian saat itu memastikan UPDATE tidak masuk ke cabang CREATE; pengujian eksekusi UPDATE dicatat pada G.6 dan J.4.
- Status: selesai.

Tahap F.1 selesai.

## F.2 Normalisasi Data Masukan

- Normalisasi teks: `trim()`.
- Pembatasan checkbox: `in_array()` hanya menerima `HTML` dan `CSS`.
- Penghapusan duplikasi: `array_unique()`.
- Penyusunan ulang indeks: `array_values()`.
- Letak normalisasi checkbox: setelah nilai `minat` disaring, sebelum validasi.
- Status: selesai.

## F.3 Validasi Data Masukan

Validasi sisi peladen berlaku untuk aksi tambah dan edit:

- Nama: 3–50 karakter.
- Email: alamat email valid.
- Semester: integer 1–14.
- Tanggal: format `YYYY-MM-DD` dan tanggal kalender valid.
- Jenis pesan: `pertanyaan` atau `saran`.
- Minat: minimal satu nilai whitelist.
- Program studi: `SI` atau `TI`.
- Pesan: wajib diisi dan maksimal 300 karakter.

Setiap aturan diterapkan satu kali sebelum penyusunan `$oldInput`. Status: selesai.

## F.4 Penyusunan Nilai Masukan

Larik `$oldInput` berisi delapan nilai formulir yang sudah diambil:

- `nama`
- `email`
- `semester`
- `tanggal`
- `jenis_pesan`
- `minat`
- `prodi`
- `pesan`

Nilai semester disimpan sebagai teks masukan; minat disimpan sebagai larik whitelist yang telah dinormalisasi. Status pemeriksaan: selesai.

## F.5 Penanganan Kesalahan Validasi

- Pemeriksaan kesalahan dilakukan sebelum cabang UPDATE maupun CREATE.
- Jika terdapat kesalahan, `$errors` dan `$oldInput` disimpan melalui `$_SESSION`.
- Pesan keberhasilan sebelumnya dihapus.
- CREATE hanya berjalan pada cabang aksi `tambah` setelah validasi berhasil.
- Selama cabang UPDATE belum selesai, UPDATE valid ditahan dengan pesan eksplisit dan tidak diarahkan ke INSERT; pengaman sementara dilepas pada G.5.
- Pengujian validasi menunjukkan pesan kesalahan dan nilai kiriman tetap tersedia setelah redirect; record database tidak berubah.
- Status: selesai.

Tahap F selesai. Tahap berikutnya: G.1, pemeriksaan keberadaan record sebelum UPDATE.

## G.1 Pemeriksaan Keberadaan Record

- Kueri: `SELECT id FROM tbl_kontak_2611500016 WHERE id = ?`.
- Statement memakai `mysqli_prepare()` dan mengikat `$idUpdate` sebagai integer.
- Keberadaan record ditetapkan berdasarkan satu baris hasil SELECT.
- Kegagalan prepare, bind, execute, atau membaca hasil diperlakukan sebagai record yang tidak dapat diperiksa.
- Pengujian ID 1: record ditemukan.
- Pengujian ID 999: ditolak sebagai tidak ditemukan.
- Record tidak diubah pada tahap pemeriksaan.
- Status: selesai.

## G.2 Penyusunan Kueri UPDATE

- Tabel: `tbl_kontak_2611500016`.
- Delapan kolom kontak diperbarui dengan placeholder.
- Record dibatasi melalui `WHERE id = ?`.
- Pilihan checkbox digabungkan memakai `implode(", ", $minatValid)`.
- Kueri hanya disusun pada cabang ketika record ditemukan.
- Status: selesai.

## G.3 Persiapan Kueri UPDATE

- Statement disiapkan dengan `mysqli_prepare($koneksi, $sqlUpdate)`.
- Hasil persiapan disimpan pada `$stmtUpdate`.
- Statement ditutup setelah pemeriksaan karena parameter belum diikat pada tahap ini.
- Kegagalan prepare menyimpan pesan dan `$oldInput` ke session.
- Status: selesai.

## G.4 Pengikatan Parameter UPDATE

- Tipe parameter: `ssisssssi`.
- Jumlah placeholder/parameter: 9 (delapan kolom dan primary key).
- `$idUpdate` diikat sebagai integer pada parameter terakhir.
- Hasil `mysqli_stmt_bind_param()` diperiksa sebelum proses berikutnya.
- Statement ditutup selama tahap verifikasi pengikatan; eksekusi kueri belum dijalankan.
- Status: selesai.

## G.5 Eksekusi Kueri UPDATE

- Eksekusi hanya dilakukan setelah seluruh parameter berhasil diikat.
- Keberhasilan menyimpan flash message `Perubahan data berhasil disimpan.`.
- Kegagalan eksekusi menyimpan pesan error dan `$oldInput`.
- Statement ditutup setelah proses bind/execute.
- Uji integrasi dan verifikasi READ akan dicatat pada J.4.
- Status: selesai.

## G.6 Penanganan Hasil dan Kegagalan UPDATE

- Record tidak ditemukan atau tidak dapat diperiksa: pesan error dan `$oldInput` disimpan.
- Prepare UPDATE gagal: pesan error dan `$oldInput` disimpan.
- Pengikatan parameter gagal: pesan error dan `$oldInput` disimpan.
- Eksekusi UPDATE gagal: pesan error dan `$oldInput` disimpan.
- Eksekusi UPDATE berhasil: pesan sukses disimpan dan pesan error/input lama dihapus.
- Statement ditutup setelah proses.
- Cabang CREATE tetap terpisah dan menggunakan INSERT semula.
- UPDATE ID 7 berhasil diuji; READ menampilkan data uji. Seluruh nilai awal ID 7 dipulihkan setelah pengujian.
- Status: selesai.

Tahap G selesai. Tahap berikutnya: H.1, meninjau pola POST-Redirect-GET.

## H.1 Pola Post-Redirect-Get

- Formulir tambah dan edit dikirim menggunakan POST.
- Pemrosesan POST dilakukan sebelum HTML dirender.
- Setelah proses POST, `header()` mengarahkan browser ke GET dan `exit` menghentikan proses.
- Pesan status disimpan pada session untuk ditampilkan setelah redirect.
- Status pemeriksaan: selesai.

## H.2 Tujuan Redirect

- `$updateGagal` bernilai true jika aksi adalah `update` dan session memuat error.
- UPDATE gagal kembali ke `index.php?id={id}#contact`.
- UPDATE berhasil dan proses CREATE kembali ke `index.php#contact`.
- Redirect hanya dilakukan sekali pada akhir blok POST, lalu `exit`.
- Status: selesai.

## H.3 Pemertahanan Konteks Edit

- Kegagalan UPDATE mempertahankan ID pada tujuan redirect.
- Uji ID 1 menghasilkan `index.php?id=1#contact`.
- Uji ID 999 menghasilkan `index.php?id=999#contact`.
- Jalur sukses tidak menyertakan ID.
- Status pemeriksaan redirect: selesai.

## H.4 Penampilan Flash Message

- Kesalahan berasal dari `$errors` dan ditampilkan sebelum pesan keberhasilan.
- Pesan keberhasilan berasal dari `$statusValidasi`.
- Pesan ditampilkan sebelum formulir Kontak.
- Seluruh isi pesan di-escape dengan `bersihkan()`.
- Status pemeriksaan: selesai.

## H.5 Pengelolaan Session

- `form_errors`, `status_validasi`, dan `old_input` diambil sebelum dihapus.
- `blokir_form` diambil sebelum `unset()` dan tersedia untuk kondisi tampilan pada tahap J.
- Data flash hanya dipakai satu kali setelah redirect.
- Status pemeriksaan: selesai.

Tahap H selesai. Tahap berikutnya: I.1, memastikan nilai masukan disimpan untuk seluruh jalur gagal.

## I.1 Penyimpanan Nilai Masukan

`$oldInput` disimpan ke session pada:

- Kegagalan validasi.
- Record tidak ditemukan atau tidak dapat diperiksa.
- Prepare UPDATE gagal.
- Pengikatan parameter gagal.
- Eksekusi UPDATE gagal.

Status pemeriksaan jalur gagal: selesai.

## I.2 Pengambilan Nilai Masukan dari Session

- `$oldInput` diambil sebelum session dibersihkan.
- `$hasOldInput = isset($_SESSION["old_input"])` mencatat apakah data lama tersedia.
- `$_SESSION["old_input"]` kemudian dihapus agar hanya dipakai satu kali.
- Urutan pengambilan dan penghapusan: sesuai.
- Status: selesai.

## I.3 Penentuan Sumber Nilai Formulir

- Record ditemukan tanpa old input: `$nilaiForm` dan `$minatForm` berasal dari database.
- Old input tersedia: kedua sumber nilai berasal dari session.
- Checkbox `minat` tetap berupa array dan memakai daftar nilai yang sudah divalidasi.
- Status: selesai.

## I.4 Pengujian Pemertahanan Nilai Formulir

- Record uji: ID 1.
- Uji input invalid setelah POST mempertahankan nama, email, semester, tanggal, radio, checkbox, select, dan pesan.
- Nilai HTML-escape pada nama juga terverifikasi (`&` ditampilkan sebagai `&amp;`).
- Konteks edit ID 1 tetap terbawa setelah redirect.
- Status pengujian: berhasil.

## I.5 Primary Key Tidak Valid dan Record Tidak Ditemukan

- POST dengan ID `abc` menampilkan pesan `ID data tidak valid` dan menandai formulir untuk diblokir.
- POST dengan ID valid tetapi tidak tersedia (`999`) menampilkan pesan tidak ditemukan.
- Konteks edit ID 999 tetap terbawa; tombol `Simpan Perubahan` tidak tersedia.
- Nilai masukan tetap disimpan untuk ditampilkan pada konteks ID yang dicoba.
- Pengaturan tampilan untuk `blokir_form` diselesaikan dan diuji pada J.3.
- Status pemeriksaan: selesai.

## J.1 Pemisahan Aksi Formulir

- Mode tambah mengirim `aksi=tambah` tanpa primary key; tombol Kirim dan Batal tersedia.
- Mode edit record ID 1 mengirim `aksi=update` beserta `id=1`.
- Record yang tidak ditemukan tidak mengirim aksi maupun ID UPDATE.
- Pemeriksaan mode tambah/edit/tidak ditemukan: berhasil.

## J.2 Formulir Edit Berdasarkan Record

- ID 1 ditemukan: data awal ditampilkan, tombol Simpan Perubahan dan tautan Batal tersedia.
- ID 999 tidak ditemukan: pesan kondisi tampil dan tombol pengiriman tidak tersedia.
- Mode tambah tetap menampilkan tombol Kirim dan Batal.
- Status pemeriksaan: berhasil.

## J.3 Kondisi Penampilan Formulir

- Formulir hanya dirender ketika `$blokirForm` bernilai false.
- Mode normal: formulir tampil.
- Aksi atau ID POST tidak valid: pesan tampil, formulir diblokir pada respons redirect.
- Session `blokir_form` dikonsumsi sekali; permintaan berikutnya kembali menampilkan formulir normal.
- Status pengujian: berhasil.

## J.4 Verifikasi UPDATE melalui READ

- Record uji: ID 7, nama awal `Pengujian P13`.
- UPDATE uji berhasil mengubah nama menjadi `P14 Uji Berhasil`.
- Flash message keberhasilan tampil setelah redirect.
- Daftar READ menampilkan nama hasil perubahan.
- Data ID 7 dipulihkan ke seluruh nilai awal setelah uji.
- Status pengujian: berhasil.

Tahap J selesai. Tahap akhir K mencakup dokumentasi, ekspor database, pemeriksaan akhir, dan Git.

## K. Hasil Akhir P14

- Implementasi UPDATE menggunakan MySQLi Prepared Statement dengan primary key sebagai parameter.
- Validasi sisi peladen, normalisasi, PRG, flash message, dan pemertahanan input gagal telah selesai.
- Operasi CREATE dan READ tetap berjalan; DELETE tidak termasuk ruang lingkup P14.
- File utama proyek: `index.php`, `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, dan `img/foto-profil.jpg`.
- Database: `db_pwd_2611500016`; tabel: `tbl_kontak_2611500016`.
- Ekspor database: `db_pwd_nim.sql`, berisi struktur dan data akhir P14.
- Aplikasi lokal: `http://localhost/pwd/ti1a/2611500016-PWD-TIA1-26270/pertemuan-14/`.
- Pengujian sintaks PHP, HTTP, validasi input, pemisahan aksi, kegagalan edit, dan pemulihan nilai formulir berhasil.
- UPDATE melalui aplikasi berhasil diuji dan diverifikasi pada READ. Data ID 7 dipulihkan ke nilai semula sesudah pengujian.
- CREATE berhasil diuji. Record uji dihapus dan nilai AUTO_INCREMENT dipulihkan; jumlah record akhir 7.
- Tahap A sampai K selesai dan perubahan kode/dokumentasi telah di-commit serta di-push bertahap.
