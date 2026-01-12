# Proyek Minimarket - Dokumentasi Keamanan dan Fitur

Selamat datang di dokumentasi proyek Minimarket. Dokumen ini menjelaskan berbagai konsep keamanan dan fitur yang diimplementasikan dalam proyek ini, beserta panduan implementasinya.

## Daftar Isi
1.  [RBAC (Role-Based Access Control)](#rbac-role-based-access-control)
2.  [Google reCAPTCHA](#google-recaptcha)
3.  [Two-Factor Authentication (2FA)](#two-factor-authentication-2fa)
4.  [Pencegahan SQL Injection](#pencegahan-sql-injection)
5.  [Enkripsi Data](#enkripsi-data)
6.  [Backup & Restore Database](#backup--restore-database)
7.  [Panduan Push ke GitHub](#panduan-push-ke-github)

---

## RBAC (Role-Based Access Control)

RBAC adalah sebuah metode untuk mengatur hak akses pengguna ke dalam sistem berdasarkan peran (role) yang mereka miliki. Daripada memberikan hak akses secara individual, kita mengelompokkan pengguna ke dalam peran seperti `admin`, `user`, `kasir`, dll. Setiap peran memiliki seperangkat izin (permission) yang telah ditentukan.

**Tujuan**: Untuk memastikan bahwa pengguna hanya dapat mengakses fitur dan data yang relevan dengan tanggung jawab mereka. Misalnya, hanya `admin` yang boleh menambah produk baru atau melihat laporan penjualan, sedangkan `user` hanya bisa berbelanja.

---

### Cara Implementasi di Proyek Ini

Berikut adalah langkah-langkah untuk mengimplementasikan RBAC di proyek Laravel ini.

#### 1. Perubahan pada Database

Langkah pertama adalah menambahkan kolom `role` pada tabel `users` untuk menyimpan informasi peran setiap pengguna.

**a. Buat File Migrasi**

Jalankan perintah Artisan berikut di terminal untuk membuat file migrasi baru:
```bash
php artisan make:migration add_role_to_users_table --table=users
```
Perintah ini akan membuat file baru di direktori `database/migrations/`.

**b. Edit File Migrasi**

Buka file migrasi yang baru dibuat (contoh: `2026_01_12_000000_add_role_to_users_table.php`), dan modifikasi method `up()` dan `down()` seperti ini:

```php
// database/migrations/xxxx_xx_xx_xxxxxx_add_role_to_users_table.php

public function up(): void
{
    Schema::table('users', function (Blueprint $table) {
        // Menambahkan kolom 'role' setelah kolom 'password'
        // Nilai default-nya adalah 'user'
        $table->string('role')->default('user')->after('password');
    });
}

public function down(): void
{
    Schema::table('users', function (Blueprint $table) {
        // Perintah untuk menghapus kolom jika migrasi di-rollback
        $table->dropColumn('role');
    });
}
```

**c. Jalankan Migrasi**

Setelah file disimpan, jalankan migrasi untuk menerapkan perubahan ke database:
```bash
php artisan migrate
```
Sekarang, tabel `users` di database Anda memiliki kolom `role`.

#### 2. Buat Middleware untuk Pengecekan Peran

Middleware berfungsi sebagai "penjaga gerbang" untuk rute-rute tertentu. Kita akan membuat middleware yang memeriksa apakah peran pengguna sesuai dengan yang diizinkan.

**a. Buat File Middleware**

Jalankan perintah Artisan ini:
```bash
php artisan make:middleware RoleMiddleware
```
Perintah ini akan membuat file `RoleMiddleware.php` di dalam direktori `app/Http/Middleware/`.

**b. Edit File Middleware**

Buka file `app/Http/Middleware/RoleMiddleware.php` dan modifikasi method `handle()`:

```php
// app/Http/Middleware/RoleMiddleware.php

public function handle(Request $request, Closure $next, ...$roles)
{
    // Cek apakah pengguna sudah login dan memiliki peran yang diizinkan
    if ($request->user() && in_array($request->user()->role, $roles)) {
        // Jika sesuai, lanjutkan request
        return $next($request);
    }

    // Jika tidak, kembalikan halaman error 403 (Forbidden)
    abort(403, 'ANDA TIDAK MEMILIKI AKSES.');
}
```
Kode di atas memeriksa peran pengguna yang sedang login (`$request->user()->role`) dan membandingkannya dengan daftar peran yang diizinkan (`$roles`) untuk mengakses rute tersebut.

#### 3. Daftarkan Middleware

Agar middleware dapat digunakan pada rute, kita perlu mendaftarkannya terlebih dahulu.

Buka file `app/Http/Kernel.php` dan tambahkan `RoleMiddleware` ke dalam array `$middlewareAliases` (sebelumnya `$routeMiddleware` di Laravel versi lama).

```php
// app/Http/Kernel.php

protected $middlewareAliases = [
    'auth' => \App\Http\Middleware\Authenticate::class,
    // ... middleware lainnya
    
    // Tambahkan baris ini
    'role' => \App\Http\Middleware\RoleMiddleware::class,
];
```

#### 4. Lindungi Rute dengan Middleware

Sekarang kita bisa menggunakan alias `role` yang baru saja didaftarkan untuk melindungi rute-rute di file `routes/web.php`.

**Contoh Penggunaan:**

Buka file `routes/web.php` dan terapkan middleware pada rute atau grup rute.

```php
// routes/web.php

use App\Http\Controllers\ProductController;
use App\Http\Controllers\DashboardController;

// Rute ini bisa diakses oleh semua yang sudah login
Route::get('/dashboard', [DashboardController::class, 'index'])->middleware('auth');

// Grup rute yang HANYA bisa diakses oleh 'admin'
Route::middleware(['auth', 'role:admin'])->group(function () {
    Route::get('/products/create', [ProductController::class, 'create']);
    Route::post('/products', [ProductController::class, 'store']);
    // ...tambahkan rute lain yang khusus untuk admin di sini
});

// Rute yang bisa diakses oleh 'admin' DAN 'kasir'
Route::get('/orders', [OrderController::class, 'index'])->middleware(['auth', 'role:admin,kasir']);
```

Dengan konfigurasi di atas:
-   Hanya pengguna dengan peran `admin` yang bisa mengakses halaman tambah produk.
-   Pengguna dengan peran `admin` atau `kasir` bisa mengakses daftar pesanan.
-   Jika pengguna dengan peran `user` mencoba mengakses `/products/create`, mereka akan otomatis mendapatkan halaman error 403.

---

## Google reCAPTCHA

Google reCAPTCHA adalah layanan gratis dari Google yang membantu melindungi situs web dari spam dan penyalahgunaan oleh bot. Ini bekerja dengan cara menyajikan "tantangan" yang mudah bagi manusia tetapi sulit bagi program komputer otomatis. Versi yang paling umum (v2 "I'm not a robot") meminta pengguna untuk mencentang kotak.

**Tujuan**: Untuk mencegah bot melakukan registrasi akun palsu, mengirim spam melalui form kontak, atau mencoba serangan *brute-force* pada halaman login.

---

### Cara Implementasi di Proyek Ini

Berikut adalah langkah-langkah untuk menambahkan Google reCAPTCHA v2 pada form registrasi.

#### 1. Dapatkan Kunci API dari Google

Sebelum memulai, Anda perlu mendapatkan `Site Key` dan `Secret Key`.

1.  Buka [Google reCAPTCHA Admin Console](https://www.google.com/recaptcha/admin/).
2.  Login dengan akun Google Anda.
3.  Daftarkan situs baru:
    *   **Label**: Beri nama yang mudah dikenali (misal: "Proyek Minimarket").
    *   **reCAPTCHA type**: Pilih **Challenge (v2)**, lalu pilih **"I'm not a robot" Checkbox**.
    *   **Domains**: Tambahkan domain yang akan menggunakan reCAPTCHA ini. Untuk pengembangan lokal, tambahkan `localhost` atau `127.0.0.1`.
4.  Setujui persyaratan layanan, lalu klik **Submit**.
5.  Anda akan diberikan **Site Key** dan **Secret Key**. Salin kedua kunci ini.

#### 2. Konfigurasi Proyek Laravel

Simpan kunci yang Anda dapatkan ke dalam file konfigurasi environment agar aman.

**a. Edit File `.env`**

Buka file `.env` di direktori utama proyek dan tambahkan dua baris berikut di bagian akhir:

```ini
RECAPTCHA_SITE_KEY=ISI_DENGAN_SITE_KEY_ANDA
RECAPTCHA_SECRET_KEY=ISI_DENGAN_SECRET_KEY_ANDA
```
Ganti `ISI_DENGAN_...` dengan kunci yang Anda peroleh dari Google.

**b. Buat Aturan Validasi Kustom (Opsional tapi Direkomendasikan)**

Untuk validasi yang lebih rapi, kita bisa membuat *custom validation rule*.

Jalankan perintah Artisan:
```bash
php artisan make:rule reCaptcha
```
Ini akan membuat file `reCaptcha.php` di `app/Rules/`. Buka file tersebut dan modifikasi isinya:

```php
// app/Rules/reCaptcha.php

namespace App\Rules;

use Illuminate.Contracts\Validation\Rule;
use Illuminate\Support\Facades\Http;

class reCaptcha implements Rule
{
    public function passes($attribute, $value)
    {
        $response = Http::asForm()->post('https://www.google.com/recaptcha/api/siteverify', [
            'secret' => config('services.recaptcha.secret'), // Ambil secret key
            'response' => $value,
        ])->json();

        return $response['success'];
    }

    public function message()
    {
        return 'Verifikasi reCAPTCHA gagal. Silakan coba lagi.';
    }
}
```

*Catatan: Agar `config('services.recaptcha.secret')` berfungsi, Anda perlu menambahkan konfigurasi di `config/services.php` seperti ini:*
```php
// config/services.php
'recaptcha' => [
    'secret' => env('RECAPTCHA_SECRET_KEY'),
],
```


#### 3. Tampilkan Widget di Form Registrasi

Sekarang, tampilkan widget reCAPTCHA di halaman registrasi.

Buka file view registrasi Anda (kemungkinan di `resources/views/auth/register.blade.php` atau serupa).

**a. Tambahkan Script Google reCAPTCHA**

Letakkan script ini sebelum tag penutup `</head>` atau sebelum tag penutup `</body>`:
```html
<script src="https://www.google.com/recaptcha/api.js" async defer></script>
```

**b. Tambahkan Widget di Dalam Form**

Letakkan kode ini di dalam tag `<form>`, sebelum tombol "Register" atau "Daftar".

```html
<!-- resources/views/auth/register.blade.php -->

<div class="form-group">
    <div class="g-recaptcha" data-sitekey="{{ env('RECAPTCHA_SITE_KEY') }}"></div>
    @error('g-recaptcha-response')
        <span class="invalid-feedback" role="alert">
            <strong>{{ $message }}</strong>
        </span>
    @enderror
</div>
```

#### 4. Validasi di Sisi Backend

Langkah terakhir adalah memvalidasi input reCAPTCHA saat pengguna mengirimkan form registrasi.

Buka controller yang menangani registrasi, yaitu `app/Http/Controllers/RegisterController.php`. Modifikasi method `validator` (jika ada) atau proses validasi di dalam method `create`.

```php
// app/Http/Controllers/RegisterController.php

use Illuminate\Support\Facades\Validator;
use App\Rules\reCaptcha; // <-- Import custom rule

// ...

protected function validator(array $data)
{
    return Validator::make($data, [
        'name' => ['required', 'string', 'max:255'],
        'email' => ['required', 'string', 'email', 'max:255', 'unique:users'],
        'password' => ['required', 'string', 'min:8', 'confirmed'],
        
        // Tambahkan aturan validasi untuk reCAPTCHA
        'g-recaptcha-response' => ['required', new reCaptcha()],
    ]);
}
```

Dengan ini, setiap kali ada pendaftaran baru, Laravel akan otomatis memvalidasi reCAPTCHA ke server Google. Jika validasi gagal, pengguna akan melihat pesan error dan proses registrasi akan dihentikan.

---

## Two-Factor Authentication (2FA)

Two-Factor Authentication (2FA) adalah lapisan keamanan tambahan untuk proses login. Setelah pengguna memasukkan password (faktor pertama), mereka harus memberikan bukti identitas kedua (faktor kedua). Faktor kedua ini biasanya berupa kode unik yang dibuat secara real-time dan hanya berlaku sesaat.

**Contoh Faktor Kedua**:
*   Kode dari aplikasi authenticator di smartphone (Google Authenticator, Authy).
*   Kode yang dikirim melalui SMS.
*   Notifikasi *push* yang harus disetujui.

**Tujuan**: Untuk melindungi akun pengguna bahkan jika password mereka bocor. Tanpa akses fisik ke perangkat milik pengguna (seperti smartphone), peretas tidak akan bisa login.

---

### Cara Implementasi di Proyek Ini

Laravel secara default tidak menyertakan 2FA, tetapi bisa diimplementasikan dengan mudah menggunakan **Laravel Fortify** atau paket pihak ketiga. Berikut adalah gambaran umum langkah-langkahnya menggunakan paket `pragmarx/google2fa-laravel`:

1.  **Install Paket**:
    ```bash
    composer require pragmarx/google2fa-laravel
    ```

2.  **Jalankan Migrasi**: Paket ini biasanya memerlukan kolom tambahan di tabel `users` untuk menyimpan secret key 2FA. Jalankan migrasi yang disediakan oleh paket.
    ```bash
    php artisan migrate
    ```

3.  **Modifikasi Proses Login**: Ubah `LoginController` untuk memeriksa apakah 2FA aktif untuk pengguna. Jika ya, setelah password valid, arahkan pengguna ke halaman untuk memasukkan kode 2FA, bukan langsung ke dashboard.

4.  **Buat Halaman Verifikasi 2FA**: Buat sebuah form di mana pengguna bisa memasukkan kode 6 digit dari aplikasi authenticator mereka.

5.  **Buat Halaman Pengaturan**: Di profil pengguna, sediakan fitur untuk:
    *   Mengaktifkan 2FA (dengan menampilkan QR code untuk di-scan).
    *   Menonaktifkan 2FA.
    *   Melihat *recovery codes* (kode cadangan jika pengguna kehilangan akses ke perangkatnya).

---

## Pencegahan SQL Injection

SQL Injection adalah serangan di mana peretas menyisipkan perintah SQL berbahaya ke dalam query yang dijalankan oleh aplikasi. Jika aplikasi tidak aman, peretas bisa membaca, mengubah, atau bahkan menghapus seluruh data di database.

**Kabar baiknya: Jika Anda menggunakan Laravel dengan benar, Anda sudah terlindungi dari SQL Injection.**

Laravel melindungi kita melalui dua mekanisme utama:
1.  **Eloquent ORM**: Saat Anda menggunakan Eloquent untuk berinteraksi dengan database.
2.  **Query Builder**: Saat Anda menggunakan Query Builder.

Kedua mekanisme ini menggunakan **Parameter Binding**. Artinya, input dari pengguna tidak pernah digabungkan langsung ke dalam string query SQL. Sebaliknya, input tersebut dikirim secara terpisah dan "diikat" (bound) ke query sebagai parameter. Mesin database kemudian akan membersihkan (sanitize) input tersebut sebelum query dieksekusi, sehingga kode berbahaya apa pun tidak akan aktif.

---

### Contoh Praktik yang Aman dan Tidak Aman

**✅ Praktik Aman (Menggunakan Eloquent/Query Builder)**

```php
// Menggunakan Eloquent
$user = User::where('email', $request->email)->first();

// Menggunakan Query Builder
$user = DB::table('users')->where('email', $request->email)->first();
```
Dalam kedua contoh di atas, nilai dari `$request->email` akan di-sanitize secara otomatis oleh Laravel. Jika seorang peretas memasukkan ` ' OR '1'='1' ` pada input email, itu tidak akan berfungsi.

**❌ Praktik Tidak Aman (Menggunakan Raw Query Tanpa Sanitasi)**

**JANGAN PERNAH MELAKUKAN INI:**
```php
// CONTOH BERBAHAYA - JANGAN DITIRU
$email = $request->email;
$user = DB::select("SELECT * FROM users WHERE email = '$email'");
```
Dalam contoh ini, string dari `$request->email` digabungkan langsung ke dalam query. Jika peretas memasukkan `' OR '1'='1'`, query final akan menjadi `SELECT * FROM users WHERE email = '' OR '1'='1'`, yang akan mengembalikan semua data pengguna.

Jika Anda terpaksa menggunakan query mentah (`DB::raw`, `DB::select`), selalu gunakan parameter binding:
```php
// Cara aman menggunakan raw query
$user = DB::select("SELECT * FROM users WHERE email = ?", [$request->email]);
```

---

## Enkripsi Data

Enkripsi adalah proses mengubah data (plain text) menjadi format kode rahasia (ciphertext) yang tidak dapat dibaca tanpa kunci yang benar. Di Laravel, enkripsi digunakan untuk melindungi data sensitif baik saat transit maupun saat disimpan di database (*at rest*).

#### 1. Kunci Aplikasi (`APP_KEY`)

Ini adalah "kunci utama" enkripsi di Laravel. Kunci ini ada di file `.env` Anda.
```ini
APP_KEY=base64:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=
```
Kunci ini digunakan oleh semua layanan enkripsi Laravel. **Sangat penting** untuk memastikan setiap proyek Laravel memiliki `APP_KEY` yang unik dan tidak pernah membagikannya secara publik. Jika kunci ini bocor, semua data terenkripsi Anda bisa dibobol.

Untuk membuat kunci baru, jalankan:
```bash
php artisan key:generate
```

#### 2. Enkripsi Password (Hashing)

Laravel tidak pernah menyimpan password dalam bentuk teks biasa. Sebagai gantinya, Laravel menggunakan algoritma hashing yang kuat (Bcrypt) untuk mengubah password menjadi string hash yang tidak bisa dikembalikan ke bentuk semula.

Ini terjadi secara otomatis saat registrasi pengguna di `RegisterController`:
```php
// app/Http/Controllers/RegisterController.php
protected function create(array $data)
{
    return User::create([
        'name' => $data['name'],
        'email' => $data['email'],
        'password' => Hash::make($data['password']), // <-- Di sinilah hashing terjadi
    ]);
}
```
Saat login, Laravel akan men-hash input password dari pengguna dan membandingkan hasilnya dengan hash yang ada di database.

#### 3. Enkripsi Data Lainnya

Terkadang, Anda perlu menyimpan data sensitif yang nantinya perlu dibaca kembali (contoh: API key, nomor KTP). Untuk ini, Laravel menyediakan helper `encrypt()` dan `decrypt()`.

**Cara Menggunakan**:
```php
use Illuminate\Support\Facades\Crypt;

// Untuk mengenkripsi data sebelum disimpan
$encryptedData = Crypt::encryptString('Informasi Rahasia');

// Untuk mendekripsi data setelah diambil dari database
$decryptedData = Crypt::decryptString($encryptedData);
```
Anda bisa menerapkan ini di dalam Model menggunakan **Eloquent Casts** agar prosesnya berjalan otomatis. Misalnya, jika Anda punya kolom `secret_key` di tabel `products`:
```php
// app/Models/Product.php
protected $casts = [
    'secret_key' => 'encrypted',
];
```
Dengan ini, setiap kali Anda menyimpan nilai ke `secret_key`, Laravel akan mengenkripsinya secara otomatis. Dan saat Anda mengaksesnya, Laravel akan mendekripsinya secara otomatis.

---

## Backup & Restore Database

Backup adalah proses membuat salinan dari database Anda. Ini adalah salah satu tindakan paling krusial untuk mencegah kehilangan data akibat kegagalan hardware, serangan, atau kesalahan manusia. Restore adalah proses mengembalikan data dari file backup ke dalam database.

Berikut adalah cara melakukan backup dan restore menggunakan **phpMyAdmin**, sebuah tool administrasi database berbasis web yang populer.

---

### Cara Backup (Export) Database

1.  **Buka phpMyAdmin**: Akses phpMyAdmin melalui panel kontrol hosting Anda atau melalui URL lokal (misal: `http://localhost/phpmyadmin`).

2.  **Pilih Database**: Di panel sebelah kiri, klik nama database yang ingin Anda backup (misal: `minimarket`).

3.  **Buka Tab Export**: Setelah database terpilih, klik tab **Export** di menu bagian atas.

4.  **Pilih Metode Export**:
    *   **Quick**: Metode ini akan mengunduh file `.sql` dengan pengaturan default. Ini sudah cukup untuk sebagian besar kasus.
    *   **Custom**: Memberikan Anda lebih banyak kontrol, seperti memilih tabel mana yang akan di-backup, mengubah format kompresi, dll. Untuk backup lengkap, metode `Quick` sudah memadai.

5.  **Pilih Format**: Pastikan format yang dipilih adalah **SQL**.

6.  **Mulai Export**: Klik tombol **Export** (atau **Go** di beberapa versi). Browser Anda akan mulai mengunduh file `.sql` yang berisi seluruh struktur dan data dari database Anda. Simpan file ini di lokasi yang aman.

### Cara Restore (Import) Database

Proses ini akan menimpa data yang ada di database Anda dengan data dari file backup.

1.  **Buka phpMyAdmin** dan **Pilih Database**: Lakukan seperti langkah 1 & 2 di atas. Jika Anda ingin mengimpor ke database yang benar-benar kosong, Anda bisa membuat database baru terlebih dahulu, atau menghapus semua tabel yang ada di database target.

    **PENTING**: Untuk menghapus semua tabel lama (jika ada), pilih database, scroll ke bawah ke daftar tabel, klik **Check all**, lalu pada dropdown "With selected:", pilih **Drop**. Berhati-hatilah karena ini akan menghapus semua data yang ada secara permanen.

2.  **Buka Tab Import**: Klik tab **Import** di menu bagian atas.

3.  **Pilih File Backup**: Di bagian "File to import", klik tombol **Choose File** (atau **Browse**) dan pilih file `.sql` yang sudah Anda simpan sebelumnya.

4.  **Pastikan Pengaturan Sesuai**: Pastikan format yang terdeteksi adalah **SQL**. Biasanya pengaturan lain bisa dibiarkan default.

5.  **Mulai Import**: Klik tombol **Import** (atau **Go**) di bagian bawah halaman. phpMyAdmin akan mulai mengeksekusi perintah SQL dari file backup Anda. Tunggu hingga prosesnya selesai.

Jika berhasil, Anda akan melihat pesan sukses, dan database Anda kini telah terisi dengan data dari file backup.

### Alternatif: Command Line (mysqldump)

Untuk proses yang lebih cepat dan bisa diotomatisasi, Anda bisa menggunakan `mysqldump` dari terminal/command prompt.

*   **Backup**:
    ```bash
    mysqldump -u [username] -p [database_name] > backup.sql
    ```
*   **Restore**:
    ```bash
    mysql -u [username] -p [database_name] < backup.sql
    ```

---

## Panduan Push ke GitHub

Setelah Anda puas dengan perubahan pada file `README.md` ini, berikut adalah cara untuk menyimpannya ke dalam riwayat Git dan mengunggahnya ke repository Anda di GitHub.

Proses ini terdiri dari 3 langkah utama: **Add**, **Commit**, dan **Push**.

#### 1. (Opsional) Cek Status

Sebelum memulai, Anda bisa menjalankan perintah ini di terminal untuk melihat file mana saja yang telah berubah.
```bash
git status
```
Anda akan melihat `README.md` terdaftar di bawah "Changes not staged for commit".

#### 2. `git add` - Menyiapkan Perubahan

Langkah ini adalah untuk "menyiapkan" atau "mementaskan" (stage) file yang ingin Anda simpan.
```bash
git add README.md
```
Perintah ini memberitahu Git bahwa perubahan pada `README.md` siap untuk dimasukkan ke dalam "paket" commit berikutnya. Jika Anda ingin menambahkan semua file yang telah diubah, Anda bisa menggunakan `git add .`.

#### 3. `git commit` - Menyimpan Perubahan Secara Lokal

Langkah ini membuat "snapshot" atau "titik simpan" dari perubahan yang sudah Anda siapkan. Setiap commit memiliki pesan yang menjelaskan perubahan apa yang Anda buat.

```bash
git commit -m "Lengkapi dokumentasi keamanan dan panduan implementasi"
```
*   `git commit`: Perintah untuk membuat commit.
*   `-m`: Flag yang menandakan Anda akan menulis pesan commit langsung di baris perintah.
*   `"..."`: Pesan commit Anda. Buatlah pesan yang jelas dan ringkas.

Sekarang perubahan Anda sudah tersimpan dengan aman di riwayat Git lokal (di komputer Anda).

#### 4. `git push` - Mengunggah Perubahan ke GitHub

Langkah terakhir adalah mengunggah commit lokal Anda ke repository remote di GitHub.
```bash
git push origin main
```
*   `git push`: Perintah untuk mengunggah.
*   `origin`: Nama default untuk repository remote Anda (URL GitHub Anda).
*   `main`: Nama branch utama tempat Anda bekerja. Terkadang nama branch ini adalah `master`.

Setelah perintah ini berhasil, buka halaman repository Anda di situs GitHub. Anda akan melihat file `README.md` sudah diperbarui sesuai dengan versi di komputer Anda.