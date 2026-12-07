# Pertemuan 13 - CRUD UPDATE: Pemilihan dan Prefill Record

## Kondisi dan Lingkungan

- Direktori P13: `C:\laragon\www\pwd\ti1a\2611500016-PWD-TIA1-26270\pertemuan-13`.
- Artefak P12 disalin ke P13 sebagai baseline; berkas P12 tidak diubah.
- Apache dan MySQL Laragon aktif.
- Aplikasi P13 diuji melalui `http://localhost/pwd/ti1a/2611500016-PWD-TIA1-26270/pertemuan-13/`.
- Database baseline: `db_pwd_2611500016`.
- Tabel baseline: `tbl_kontak_2611500016`.
- Kolom `id` bertipe `INT`, primary key, dan `AUTO_INCREMENT`.

## Implementasi P13

### A. Persiapan Baseline

- Berkas `index.php`, `koneksi.php`, `fungsi.php`, `script.js`, `style.css`, SQL, dan `img/foto-profil.jpg` telah tersalin ke P13.
- GET `index.php?id=<ID>#contact` digunakan untuk memasuki mode edit.
- Fungsi CREATE dan READ P12 tetap dipertahankan.

### B. Link Edit dan READ Daftar

- Setiap kartu record memiliki tautan `Edit`.
- URL tautan dibangun menggunakan ID record dan diarahkan ke `index.php?id=<ID>#contact`.
- Nilai ID dan data kontak lainnya diamankan saat disisipkan ke HTML menggunakan `bersihkan()`.

### C. Validasi ID pada GET

- `$_GET["id"]` diperiksa melalui `filter_var(..., FILTER_VALIDATE_INT)`.
- ID harus bernilai bilangan bulat positif.
- ID non-positif dan teks menghasilkan pesan `ID data tidak valid.`.
- ID positif yang tidak memiliki record menghasilkan `Data dengan ID tersebut tidak ditemukan.`.

### D. Prepared Statement SELECT

- Record diambil dengan:
  `SELECT * FROM tbl_kontak_2611500016 WHERE id = ?`
- Nilai ID diikat sebagai integer menggunakan `mysqli_stmt_bind_param($stmtEdit, "i", $idValid)`.
- Kegagalan persiapan, eksekusi, atau pembacaan hasil memiliki pesan khusus.
- Hasil dibaca melalui `mysqli_fetch_assoc()`, lalu result dan statement ditutup.

### E. Pemisahan Mode Tambah dan Edit

- `$modeEdit` menunjukkan bahwa parameter `id` ada pada URL.
- `$dataEdit` menyimpan record yang ditemukan.
- `$recordDitemukan` menyimpan status pencarian.
- `$oldInput` tetap menjadi sumber nilai mode tambah.
- `$nilaiForm` memilih `$dataEdit` pada mode edit dan `$oldInput` pada mode tambah.
- Nilai `minat` yang tersimpan sebagai teks dipisahkan dengan `explode(",", ...)` dan dibersihkan dengan `array_map("trim", ...)`.

### F. Prefill Form Edit

- Nilai teks, email, semester, tanggal, pesan, radio, checkbox, dan select diprefill dari record database.
- Semua keluaran database menggunakan `bersihkan()` atau fungsi sanitasi yang setara.
- Mode edit menampilkan pesan `Data berhasil ditemukan.`.

### G. Pembatasan Mode Edit

- Tombol submit dan reset tidak ditampilkan pada mode edit.
- Form edit memiliki `onsubmit="return false;"`.
- Atribut `data-validation="contact"` tidak diaktifkan pada mode edit, sehingga JavaScript validation P12 tidak berjalan untuk proses edit.
- UPDATE belum diimplementasikan pada pertemuan ini dan diserahkan ke P14.

## Hasil Pengujian Aktual

- Pemeriksaan HTTP P13: `HTTP 200`.
- Pemeriksaan sintaks `index.php`, `koneksi.php`, dan `fungsi.php`: berhasil tanpa error.
- Tambah/CREATE P12: dipertahankan pada P13 dan tidak mengubah P12.
- Pengujian POST CREATE P13 berhasil menambah satu record dengan nama `Pengujian P13` pada ID 7.
- READ daftar record P13: berhasil menampilkan record dari database.
- Link Edit: berhasil terbentuk untuk setiap record.
- Edit ID 1: berhasil menampilkan `Data berhasil ditemukan.` dan prefill Nama `Andi`.
- Edit ID `abc`: berhasil ditolak dengan `ID data tidak valid.`.
- Edit ID `0`: berhasil ditolak dengan `ID data tidak valid.`.
- Edit ID `999`: berhasil menampilkan `Data dengan ID tersebut tidak ditemukan.`.
- Mode edit: tombol Kirim/Batal tidak tampil dan submit diblokir oleh `onsubmit="return false;"`.

## Basis Data

- Basis data diekspor ke `db_pwd_nim.sql`.
- Salinan SQL yang memakai nama database P12 disimpan sebagai `db_pwd_2611500016.sql`.
- Jumlah record sebelum pengujian P13 adalah 6; setelah pengujian CREATE menjadi 7 record.

## Langkah Commit dan Push Git

1. Masuk ke direktori repository:

   ```powershell
   Set-Location "C:\laragon\www\pwd\ti1a\2611500016-PWD-TIA1-26270"
   ```

2. Pastikan P12 tidak memiliki perubahan:

   ```powershell
   git diff -- pertemuan-12
   ```

   Jika tidak ada keluaran, berarti P12 tidak berubah.

3. Periksa status seluruh berkas P13:

   ```powershell
   git status --short
   ```

4. Tambahkan seluruh artefak P13 ke staging:

   ```powershell
   git add -- pertemuan-13
   ```

5. Periksa isi yang akan di-commit:

   ```powershell
   git diff --cached --stat
   git diff --cached -- pertemuan-12
   ```

6. Buat commit P13:

   ```powershell
   git commit -m "Selesaikan pemilihan record edit P13"
   ```

7. Kirim commit ke GitHub:

   ```powershell
   git push origin main
   ```

8. Verifikasi commit terbaru:

   ```powershell
   git log -1 --oneline
   git status --short
   ```

Commit implementasi P13 yang telah dibuat adalah `d15f383 Selesaikan pemilihan record edit P13`.