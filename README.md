# Kedai Kopi Senja

## 1. Ringkasan

Website responsif ini membantu operasional Kedai Kopi Senja. Kasir dapat mencatat pesanan dan memperbarui statusnya, manajer dapat mengelola menu, resep, serta stok, dan pelanggan dapat memesan menu melalui portal web. Sistem menghitung kebutuhan bahan dari resep dan menyimpan rincian harga pesanan saat transaksi dibuat. Tampilan menggunakan palet biru dan menyesuaikan layar ponsel maupun desktop.

Aplikasi Android (APK) untuk pelanggan belum dibuat, sehingga bagian yang secara khusus mensyaratkan APK belum terpenuhi.

## 2. Teknologi

- PHP 8.2, Laravel 12, Blade, CSS.
- MySQL pada XAMPP/phpMyAdmin, menggunakan database `db_ukkcafe`.
- Logika pesanan, stok, biaya layanan, pajak, dan hak akses diproses di server.

## 3. Cara Menjalankan Server di Windows

1. Pasang XAMPP (MySQL), PHP 8.2 atau lebih baru, dan Composer.
2. Buka terminal di folder proyek dan jalankan `composer install`.
3. Salin `.env.example` menjadi `.env`:

   ```powershell
   Copy-Item .env.example .env
   ```

   Jika `.env` sudah tersedia, jangan timpa file tersebut.
4. Buat database MySQL bernama `db_ukkcafe` di phpMyAdmin. Periksa `DB_*` di `.env`; konfigurasi contoh menggunakan `127.0.0.1:3306`, pengguna `root`, dan password kosong.
5. Buat application key dan siapkan tabel serta akun staf:

   ```sh
   php artisan key:generate
   php artisan config:clear
   php artisan migrate --seed
   ```

6. Impor data awal dan data demo:

   ```sh
   php artisan cafe:import database/data-awal
   php artisan db:seed --class=CafeDemoSeeder
   ```

   Perintah impor membaca `bahan.csv`, `menu.csv`, dan `resep.csv` dari folder yang diberikan. Impor dapat dijalankan ulang; bahan dan menu diperbarui berdasarkan nama, sementara resep dicocokkan melalui kode menu.
7. Jalankan server lokal dan buka alamat yang ditampilkan (biasanya `http://127.0.0.1:8000`):

   ```sh
   php artisan serve
   ```

8. Untuk mengambil harga Supplier, isi `SUPPLIER_API_KEY` di `.env` menggunakan API key dari dokumen yang diberikan. Endpoint diatur ke `https://ukksmkn1katapang.nextit.co.id/kafe` dan nama header-nya `X-API-Key`. Jangan menulis nilai API key ke README atau mengunggah `.env`.

CSV awal tersedia di `database/data-awal`. Impor dapat dijalankan ulang; bahan dan menu diperbarui berdasarkan nama, sementara resep dicocokkan melalui kode menu.

## 4. Cara Memasang APK

APK pelanggan Android belum dibuat. Karena itu, belum ada file APK atau alamat server yang dapat dikonfigurasi untuk aplikasi pelanggan. Pemesanan pelanggan yang tersedia saat ini berjalan melalui website.

## 5. Akun Uji

| Peran | Email | Password |
|---|---|---|
| Manajer | `manager@senja.test` | `manajer123` |
| Kasir | `kasir@senja.test` | `kasir123` |

Akun pelanggan dapat dibuat sendiri melalui halaman Daftar. Akun di atas adalah akun uji lokal; jangan gunakan password tersebut untuk lingkungan produksi.

## 6. Letak Berkas

- Skema: `database/migrations`
- Seeder staf: `database/seeders/StaffSeeder.php`
- Data demo: `database/seeders/CafeDemoSeeder.php`
- Impor data awal: `app/Console/Commands/ImportCafeCsv.php`
- Layanan pesanan dan penghitungan stok: `app/Services/OrderService.php`
- CSV awal: `database/data-awal`
- Halaman: `resources/views`

## 7. Keputusan dan Aturan yang Dipilih

Saya menggunakan `g`, `ml`, dan `pcs` sebagai satuan dasar. Saat impor, `kg` dikonversi ke `g` dan `liter` dikonversi ke `ml`; harga per satuan ikut dikonversi agar sesuai dengan satuan dasar. Resep dicocokkan berdasarkan kode menu. Nama bahan yang salah ketik dicocokkan dengan nama terdekat hanya jika hasilnya tidak ambigu. Bahan yang tidak tersedia atau satuannya tidak sesuai dilewati.

Nomor HP pelanggan harus terdiri dari 10–15 angka, tanpa spasi atau tanda baca, dan tidak boleh digunakan oleh akun lain.

Untuk memperbarui harga, server memanggil `GET /harga-bahan` pada Supplier menggunakan header `X-API-Key`. Harga baru disimpan jika nama bahan dan satuan dasarnya cocok. Jika layanan tidak dapat dihubungi atau API key ditolak, website tetap menggunakan harga terakhir yang tersimpan dan menampilkan pemberitahuan.

Saat pesanan dibuat, sistem menghitung kebutuhan bahan untuk seluruh menu terlebih dahulu. Jika stok gabungan tidak mencukupi, pesanan ditolak tanpa mengurangi sebagian stok. Pembatalan hanya dapat dilakukan kasir saat status pesanan masih Baru, dan stok dikembalikan mengikuti resep yang tersimpan pada pesanan.

Struk menghitung biaya layanan sebesar 5% dari subtotal, kemudian pajak 10% dari subtotal ditambah biaya layanan. Harga menu dan rincian transaksi disimpan pada saat pesanan dibuat. Metode Tunai atau QRIS hanya dicatat; pembayaran tetap dilakukan di luar sistem.

Setelah impor, batas minimum bahan bernilai 0. Menu dianggap habis jika nonaktif, belum memiliki resep, atau bahan resepnya tidak cukup untuk satu porsi.

## 8. Lembar Self-check

Butir yang mensyaratkan APK dinyatakan **Tidak** karena APK tidak dibuat. Portal pelanggan web tersedia sebagai pengganti alur uji web, tetapi tidak memenuhi syarat APK pada modul.

| No. | Klaim | Langkah uji singkat |
|---:|:---:|---|
| 1 | Ya | Login manajer; tambah bahan, menu, nonaktifkan menu, dan ubah resep multi-bahan. |
| 2 | Ya | Catat stok masuk dan ubah batas minimum; cek daftar bahan menipis. |
| 3 | Ya | Login kasir; pesan beberapa menu, pastikan stok berkurang; uji menu nonaktif/tanpa resep. |
| 4 | Ya | Pesan dua menu yang memakai bahan sama saat stok gabungan tidak cukup; pesanan ditolak tanpa pengurangan stok sebagian. |
| 5 | Ya | Kurangi stok bahan resep di bawah kebutuhan satu porsi; menu tampil Habis. |
| 6 | Ya | Coba loncat status dan membatalkan pesanan Diproses; hanya Baru dapat dibatalkan dan stok kembali. |
| 7 | Ya | Periksa service 5%, pajak 10%, total; ubah harga menu dan buka struk lama. |
| 8 | Ya | Periksa HPP dan margin pada halaman manajer setelah mengisi harga bahan. |
| 9 | Ya | Uji laporan dan akses langsung halaman manajer sebagai kasir; kasir tidak dapat membuka fitur manajer. |
| 10 | Ya | Jalankan impor CSV; cek konversi kg/liter, typo `arabica`, bahan tidak dikenal, dan batas minimum awal. |
| 11 | Tidak | Sinkronisasi memakai endpoint resmi `GET /kafe/harga-bahan`, header `X-API-Key`, dan bentuk JSON pada dokumen. Verifikasi koneksi live secara manual lewat tombol Supplier setelah server berjalan. |
| 12 | Tidak | Alur akun tersedia melalui web; syarat APK belum dikerjakan. |
| 13 | Tidak | Pemesanan pelanggan tersedia melalui web; syarat APK belum dikerjakan. |
| 14 | Tidak | Status dan struk pelanggan dibatasi ke pesanan miliknya melalui web; syarat APK belum dikerjakan. |

Fitur opsional belum dikerjakan.

## 9. Belum Selesai / Keterbatasan

- APK Android pelanggan belum dibuat; butir yang mewajibkan APK ditandai Tidak.
- Format respons Supplier sudah diuji dengan data tiruan dari dokumentasi. Koneksi live perlu diperiksa dengan tombol **Perbarui harga Supplier** saat server dan layanan tersedia.

## 10. Referensi dan Bantuan

Saya menggunakan Laravel 12 dan dokumentasi resminya sebagai referensi pengembangan. Asisten AI membantu membaca kebutuhan, menyusun kode, dan memeriksa alur. Saya tetap perlu memahami kode dan menguji sendiri setiap bagian yang akan didemonstrasikan.

## 11. Menjalankan Tes

Jalankan tes otomatis dari folder proyek:

```sh
php artisan test
```

Tes menggunakan SQLite in-memory, sehingga tidak memerlukan database MySQL `db_ukkcafe`.
