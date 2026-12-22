# J-Store Digital Asset E-Commerce

J-Store adalah aplikasi e-commerce berbasis web untuk penjualan produk digital seperti **top-up game**, **pulsa/token/PPOB**, **akun premium**, dan **e-book**. Aplikasi ini mendukung checkout oleh **guest** maupun **user yang login**, pembayaran melalui **Midtrans Snap**, serta pengiriman produk digital otomatis setelah pembayaran berhasil.

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Tech Stack](#tech-stack)
- [Prasyarat](#prasyarat)
- [Struktur Proyek](#struktur-proyek)
- [Quick Start](#quick-start)
- [Opsi A — Setup dengan Docker (Laravel Sail)](#opsi-a--setup-dengan-docker-laravel-sail)
- [Opsi B — Setup Local (XAMPP/Laragon/PHP langsung)](#opsi-b--setup-local-xampplaragonphp-langsung)
- [Konfigurasi .env](#konfigurasi-env)
- [Database, Migrasi, dan Seeder](#database-migrasi-dan-seeder)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [Konfigurasi Midtrans & Webhook](#konfigurasi-midtrans--webhook)
- [Akun Default & URL Penting](#akun-default--url-penting)
- [Alur Aplikasi](#alur-aplikasi)
- [Troubleshooting](#troubleshooting)
- [Aturan Kolaborasi](#aturan-kolaborasi)
- [Catatan & Keterbatasan](#catatan--keterbatasan)

## Fitur Utama

- Katalog produk digital berdasarkan kategori/brand (top-up, pulsa, token PLN, akun premium, e-book).
- Checkout guest (tanpa login) dan checkout user terautentikasi.
- Penerapan kode promo saat checkout.
- Pembayaran menggunakan Midtrans Snap.
- Webhook Midtrans untuk memperbarui status transaksi.
- Pengiriman produk digital otomatis lewat queue/job:
  - **Akun premium**: mengambil kredensial aset yang belum terjual (`is_sold = 0`), lalu menandainya terjual.
  - **E-book**: mengirim email dengan lampiran PDF.
  - **Token/Top-up/Pulsa**: menghasilkan SN/info pengiriman dan mengirim notifikasi email/log.
- Panel admin untuk mengelola kategori, brand, produk, aset produk, promo, user, dan riwayat transaksi.
- Riwayat pembelian user dan fitur ulasan.

## Tech Stack

- **Backend:** Laravel 13, PHP 8.3+
- **Database:** MySQL 8.x (default development), SQLite (opsional)
- **Frontend:** Blade, Tailwind CSS 4, Vite 8
- **Payment Gateway:** Midtrans Snap (`midtrans/midtrans-php`)
- **Queue/Mail:** Laravel Queue (`database` driver) + Laravel Mail
- **Local Dev (opsional):** Laravel Sail (`compose.yaml`)

## Prasyarat

### Untuk setup local

- PHP **8.3+**
- Composer **2.x**
- Node.js **20+** dan npm
- MySQL/MariaDB (disarankan MySQL 8.x)
- Git

Ekstensi PHP yang umum dibutuhkan Laravel: `bcmath`, `ctype`, `fileinfo`, `json`, `mbstring`, `openssl`, `pdo_mysql`, `tokenizer`, `xml`, `gd`.

### Untuk setup Docker

- Docker Engine + Docker Compose plugin
- Git

> Catatan: `composer.lock` mengunci dependency untuk PHP 8.3+. Pastikan versi PHP lokal/Docker sesuai.

## Struktur Proyek

```text
app/
  Http/Controllers/
    Admin/                  # CRUD admin (produk, kategori, brand, promo, user, transaksi)
    Auth/                   # Login/register/forgot password
    HomeController.php      # Katalog publik
    TransaksiController.php # Checkout, pembayaran, callback Midtrans
    UserController.php      # Riwayat & review user
  Jobs/
    ProsesPengirimanProduk.php  # Fulfillment produk digital setelah payment success
  Mail/
    StrukPembelianMail.php      # Email struk + lampiran e-book
  Models/                   # Eloquent models
config/
  midtrans.php              # Konfigurasi Midtrans dari .env
database/
  migrations/               # Skema database
  seeders/                  # AdminSeeder + DatabaseAssetSeeder
resources/
  views/                    # Blade templates
  css/app.css               # Tailwind entry
  js/app.js                 # Frontend entry
routes/
  web.php                   # Route web
  api.php                   # Callback Midtrans: POST /api/midtrans/callback
compose.yaml                # Laravel Sail (PHP 8.5 + MySQL 8.4)
```

## Quick Start

Pilih salah satu metode:

- **Docker/Sail**: paling konsisten antar mesin, tidak perlu install PHP/MySQL lokal.
- **Local**: cocok untuk XAMPP/Laragon atau PHP yang sudah terpasang di mesin.

Setelah aplikasi jalan, lanjutkan ke bagian [Database, Migrasi, dan Seeder](#database-migrasi-dan-seeder) dan [Konfigurasi Midtrans & Webhook](#konfigurasi-midtrans--webhook).

## Opsi A — Setup dengan Docker (Laravel Sail)

### 1. Clone repository

```bash
git clone https://github.com/fznnfitrah/e-commers-for-digital-product-RPL.git
cd e-commers-for-digital-product-RPL
```

### 2. Siapkan environment

```bash
cp .env.example .env
```

Edit `.env` untuk mode Sail:

```env
APP_URL=http://localhost
APP_PORT=80

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=sail
DB_PASSWORD=password

QUEUE_CONNECTION=database
```

> Jika port `80` sudah dipakai, ubah `APP_PORT=8080` lalu sesuaikan `APP_URL=http://localhost:8080`.

### 3. Install dependency PHP

Jika Composer belum ada di host, jalankan Composer lewat container:

```bash
docker run --rm \
  -u "$(id -u):$(id -g)" \
  -v "$(pwd):/var/www/html" \
  -w /var/www/html \
  laravelsail/php85-composer:latest \
  composer install --ignore-platform-reqs
```

Jika Composer host sudah ada:

```bash
composer install
```

### 4. Jalankan container

```bash
./vendor/bin/sail up -d
```

### 5. Setup aplikasi

```bash
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail artisan storage:link
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev
```

Aplikasi dapat diakses di:

- App: `http://localhost` (atau port `APP_PORT`)
- Vite dev server: `http://localhost:5173`

### 6. Jalankan queue worker

Pengiriman produk/email diproses lewat queue. Jalankan di terminal terpisah:

```bash
./vendor/bin/sail artisan queue:work
```

> Jangan gunakan `composer run dev` saat mode Sail, karena perintah tersebut menjalankan `php artisan serve` di host, bukan di dalam container.

### Perintah Sail yang sering dipakai

```bash
./vendor/bin/sail up -d        # jalankan container
./vendor/bin/sail down         # hentikan container
./vendor/bin/sail artisan ...  # jalankan artisan
./vendor/bin/sail npm ...      # jalankan npm
./vendor/bin/sail mysql        # masuk ke MySQL
```

## Opsi B — Setup Local (XAMPP/Laragon/PHP langsung)

### 1. Clone repository

```bash
git clone https://github.com/fznnfitrah/e-commers-for-digital-product-RPL.git
cd e-commers-for-digital-product-RPL
```

### 2. Install dependency

```bash
composer install
npm install
```

### 3. Siapkan environment

```bash
cp .env.example .env
```

Buat database MySQL (contoh nama: `j_store`), lalu sesuaikan `.env`:

```env
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=j_store
DB_USERNAME=root
DB_PASSWORD=

QUEUE_CONNECTION=database
```

### 4. Generate key, migrate, seed, dan storage link

```bash
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
```

> Jika `public/storage` sudah ada tetapi menunjuk ke path Docker yang salah, hapus dulu folder/link tersebut lalu jalankan `php artisan storage:link` kembali.

### 5. Jalankan aplikasi

Cara paling praktis (server + queue + log + Vite sekaligus):

```bash
composer run dev
```

Alternatif manual (4 terminal terpisah):

```bash
php artisan serve
php artisan queue:listen --tries=1 --timeout=0
php artisan pail --timeout=0
npm run dev
```

Minimal untuk fitur utama: jalankan **web server**, **Vite**, dan **queue worker**.

## Konfigurasi .env

Variabel yang penting untuk dicek:

| Variabel | Keterangan |
|---|---|
| `APP_NAME` | Nama aplikasi, dipakai juga di email sender name. |
| `APP_URL` | URL aplikasi lokal (`http://localhost` / `http://127.0.0.1:8000`). |
| `APP_KEY` | Diisi otomatis oleh `php artisan key:generate`. |
| `DB_*` | Koneksi database. Gunakan `DB_HOST=mysql` untuk Sail, `127.0.0.1` untuk local. |
| `QUEUE_CONNECTION` | Gunakan `database` agar job pengiriman produk berjalan. |
| `FILESYSTEM_DISK` | Default `local`; upload disimpan di `storage/app/public`. |
| `MAIL_*` | Konfigurasi email. Untuk development gunakan Mailtrap/log. |
| `MIDTRANS_*` | Kredensial Midtrans Sandbox dan URL notifikasi webhook. |

Contoh blok Midtrans:

```env
MIDTRANS_MERCHANT_ID=your_merchant_id
MIDTRANS_CLIENT_KEY=your_client_key
MIDTRANS_SERVER_KEY=your_server_key
MIDTRANS_IS_PRODUCTION=false
MIDTRANS_IS_SANITIZED=true
MIDTRANS_IS_3DS=true
MIDTRANS_NOTIFICATION_URL=https://your-public-domain/api/midtrans/callback
```

Catatan penting:

- Jangan commit file `.env`.
- Gunakan kredensial **Sandbox** Midtrans saat development.
- `MIDTRANS_NOTIFICATION_URL` dipakai oleh aplikasi saat membuat Snap token (override notification URL). Jika dikosongkan, pastikan Notification URL sudah diatur di dashboard Midtrans.

## Database, Migrasi, dan Seeder

### Migrasi + seed

```bash
php artisan migrate --seed
```

Perintah ini akan menjalankan:

- `DatabaseAssetSeeder` — menyalin aset contoh (gambar produk/PDF e-book) dari `database/seeders/seed-assets/` ke `storage/app/public/`.
- `AdminSeeder` — membuat akun admin default.

### Akun admin default

- Email: `admin@gmail.com`
- Password: `admin123`
- Role: `admin`

> Segera ganti password akun admin setelah setup, terutama sebelum demo/deploy.

### Menyiapkan data katalog

Seeder **tidak** membuat data kategori/brand/produk demo. Setelah login sebagai admin, isi data melalui panel admin dengan urutan:

1. **Kategori** (`/admin/kategori`)
2. **Brand** (`/admin/brand`) — brand terhubung ke kategori
3. **Produk** (`/admin/produk`) — produk terhubung ke brand
4. **Aset Produk** — isi stok aset sesuai tipe produk:
   - **Akun premium**: masukkan kredensial per baris (contoh `email:password`).
   - **E-book**: upload file PDF.
   - **Pulsa/Token/Top-up**: buat aset layanan sesuai kebutuhan produk.

### Reset database (opsional)

```bash
php artisan migrate:fresh --seed
php artisan storage:link
```

## Menjalankan Aplikasi

### Mode development

```bash
# local
composer run dev

# atau docker/sail
./vendor/bin/sail npm run dev
./vendor/bin/sail artisan queue:work
```

### Build asset production

```bash
npm run build
php artisan optimize
```

### Test

```bash
composer test
```

> `phpunit.xml` menggunakan database `testing`. Siapkan database/konfigurasi test sesuai environment Anda sebelum menjalankan feature test.

## Konfigurasi Midtrans & Webhook

J-Store menggunakan Midtrans Snap. Alur pembayarannya:

1. User melakukan checkout.
2. Aplikasi membuat transaksi `pending` dan meminta Snap token ke Midtrans.
3. User membayar melalui Snap popup.
4. Midtrans mengirim callback ke endpoint aplikasi.
5. Aplikasi memverifikasi signature, mengubah status transaksi menjadi `success/failed`, lalu dispatch job pengiriman produk.

### Endpoint callback

```text
POST /api/midtrans/callback
```

URL lengkap (contoh):

```text
https://<domain-publik-anda>/api/midtrans/callback
```

### Cara testing webhook di lokal

Midtrans tidak bisa mengirim callback ke `localhost` biasa. Gunakan tunnel publik seperti ngrok/cloudflared:

```bash
ngrok http 8000
```

Lalu set di `.env`:

```env
MIDTRANS_NOTIFICATION_URL=https://<subdomain-ngrok>/api/midtrans/callback
```

Setelah itu jalankan ulang proses aplikasi/queue jika perlu.

Anda juga bisa mengatur Payment Notification URL di dashboard Midtrans Sandbox ke URL callback yang sama.

### Checklist Midtrans

- `MIDTRANS_SERVER_KEY` dan `MIDTRANS_CLIENT_KEY` sudah diisi.
- `MIDTRANS_IS_PRODUCTION=false` untuk sandbox.
- Queue worker sedang berjalan.
- URL callback bisa diakses publik.
- Metode pembayaran yang dipilih di form sesuai kode Midtrans yang didukung (`gopay`, `dana`, `ovo`, `bca_va`, `bni_va`, `bri_va`, `echannel`, dll.).

## Akun Default & URL Penting

| Tipe | URL / Akun |
|---|---|
| Halaman utama | `/` |
| Login/Register | `/login` |
| Panel admin | `/admin` |
| Riwayat user | `/user/riwayat` (butuh login) |
| Callback Midtrans | `POST /api/midtrans/callback` |
| Admin default | `admin@gmail.com` / `admin123` |

## Alur Aplikasi

### 1. Checkout

- User memilih produk dan mengisi data target/kontak.
- `TransaksiController@checkout` memvalidasi input, mengecek stok (khusus produk tipe akun), menghitung promo, lalu menyimpan transaksi dengan status `pending`.

### 2. Pembayaran

- `TransaksiController@pembayaran` membuat Snap token Midtrans (jika belum ada) dan menampilkan halaman pembayaran.
- `enabled_payments` dibatasi sesuai metode yang dipilih user.

### 3. Callback Midtrans

- `TransaksiController@callback` memverifikasi signature key.
- Jika status `settlement/capture`, transaksi diubah ke `success` dan job `ProsesPengirimanProduk` di-dispatch.
- Jika `expire/cancel/deny`, transaksi diubah ke `failed`.

### 4. Fulfillment produk digital

Job `ProsesPengirimanProduk`:

- Mendeteksi tipe produk berdasarkan aset.
- Untuk akun: mengambil aset yang belum terjual, menandai `is_sold = 1`, lalu mengirim kredensial.
- Untuk e-book: mengambil file PDF dari storage dan mengirim sebagai lampiran email.
- Untuk token/top-up: menghasilkan SN/informasi pengiriman.
- Mengirim email ke `id_target` (jika email) atau `kontak_pelanggan`.

## Troubleshooting

| Masalah | Penyebab umum | Solusi |
|---|---|---|
| `php`/`composer`/`npm` tidak ditemukan | Belum terinstall atau belum masuk PATH | Install dependency sesuai prasyarat, lalu cek `php -v`, `composer -V`, `node -v`, `npm -v`. |
| `SQLSTATE[HY000] [2002] Connection refused` | Konfigurasi DB salah | Local: `DB_HOST=127.0.0.1`. Sail: `DB_HOST=mysql`. Pastikan MySQL berjalan. |
| `Vite manifest not found` | Asset frontend belum dibuild/dev server belum jalan | Jalankan `npm run dev` (development) atau `npm run build` (production). |
| Gambar/PDF tidak muncul | Storage link belum dibuat/salah path | Jalankan `php artisan storage:link`. Jika `public/storage` adalah symlink Docker lama, hapus lalu buat ulang. |
| `419 Page Expired` | Session/CSRF bermasalah | Pastikan `APP_KEY` sudah ada, clear cache (`php artisan optimize:clear`), lalu refresh halaman. |
| Halaman pembayaran Midtrans gagal | Key salah / koneksi / config sandbox | Cek `MIDTRANS_SERVER_KEY`, `MIDTRANS_CLIENT_KEY`, `MIDTRANS_IS_PRODUCTION=false`, dan log Laravel. |
| Status transaksi tidak berubah setelah bayar | Callback tidak masuk | Pastikan URL callback publik benar, Midtrans notification URL benar, dan endpoint `POST /api/midtrans/callback` bisa diakses. |
| Email/produk tidak terkirim setelah sukses bayar | Queue worker tidak jalan | Jalankan `php artisan queue:work` atau gunakan `composer run dev`. Cek tabel `jobs`/`failed_jobs` dan `storage/logs/laravel.log`. |
| `DatabaseSeeder` error saat seed | Versi lama memiliki duplikasi method `run()` | Gunakan versi kode terbaru di repo ini, lalu jalankan `php artisan migrate:fresh --seed`. |
| Port 80/3306 bentrok saat Sail | Port host sudah dipakai | Set `APP_PORT=8080` dan/atau `FORWARD_DB_PORT=3307` di `.env`, lalu `sail up -d`. |
| Tidak bisa upload gambar/file besar | Batas upload PHP terlalu kecil | Naikkan `upload_max_filesize` dan `post_max_size` di PHP (local) atau konfigurasi runtime yang dipakai. |

## Aturan Kolaborasi

1. **Jangan edit database manual.** Selalu gunakan migration (`php artisan make:migration`).
2. **Gunakan commit message yang jelas.** Contoh prefix: `feat:`, `fix:`, `refactor:`, `docs:`.
3. **Pull sebelum push.** Jalankan `git pull origin main` (atau branch target) sebelum push untuk mengurangi konflik.
4. **Jangan commit `.env`.** Gunakan `.env.example` untuk berbagi variabel baru.
5. **Jangan commit secret.** API key, password, token, dan credential harus lewat `.env`/secret manager.

## Catatan & Keterbatasan

- Route admin (`/admin/*`) saat ini **belum dilindungi middleware auth/role** di `routes/web.php`. Tambahkan middleware sebelum dipakai di lingkungan publik.
- Seeder hanya menyiapkan aset contoh dan akun admin; data katalog (kategori/brand/produk) perlu diinput manual lewat panel admin.
- Beberapa konfigurasi lama di repo menggunakan nilai development lokal (mis. Mailtrap/ngrok). Pastikan selalu memakai `.env` masing-masing.
- Pengiriman produk bergantung pada queue worker. Jika worker tidak aktif, status pembayaran bisa sukses tetapi fulfillment tertunda.
- Terdapat `public/storage` symlink dari environment sebelumnya; jika path tidak valid di mesin Anda, buat ulang dengan `php artisan storage:link`.
