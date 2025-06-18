Panduan Penggunaan Lengkap (Wiki)

Selamat datang di panduan lengkap untuk PHP-Kan-SQL. Halaman ini akan memandu Anda secara mendalam tentang cara menggunakan library ini secara efektif, mulai dari setup hingga testing API yang dihasilkan.
Daftar Isi

    [Memulai: Proyek Baru dengan Mode --setup](https://github.com/sehentak/php-kan-sql/wiki/_new#memulai-proyek-baru-dengan-mode---setup)

    [Memahami Kode yang Dihasilkan](https://github.com/sehentak/php-kan-sql/wiki/_new#memahami-kode-yang-dihasilkan)

    [Testing API Anda](https://github.com/sehentak/php-kan-sql/wiki/_new#testing-api-anda)

    [Integrasi ke Proyek yang Sudah Ada](https://github.com/sehentak/php-kan-sql/wiki/_new#integrasi-ke-proyek-yang-sudah-ada)

1. Memulai: Proyek Baru dengan Mode --setup

Ini adalah cara tercepat untuk membuat sebuah prototipe API dari nol.
Langkah 1: Inisialisasi Proyek

Buat sebuah direktori baru untuk proyek Anda dan inisialisasi Composer.

mkdir my-new-api
cd my-new-api
composer init # Ikuti instruksi untuk membuat composer.json

Langkah 2: Instal Library

Instal php-kan-sql. Untuk saat ini, kita akan menggunakan path lokal. Edit composer.json Anda:

{
    "name": "user/my-new-api",
    "require": {
        "sehentak/php-kan-sql": "@dev"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "repositories": [
        {
            "type": "path",
            "url": "../php-kan-sql" // Sesuaikan path ke library Anda
        }
    ]
}

Kemudian jalankan:

composer install

Langkah 3: Buat Skema SQL

Buat file SQL Anda. Contoh, database/schema/posts.sql:

CREATE TABLE `posts` (
  `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `title` VARCHAR(255) NOT NULL,
  `body` TEXT NOT NULL,
  `created_at` TIMESTAMP NULL,
  `updated_at` TIMESTAMP NULL,
  `deleted_at` TIMESTAMP NULL
);

Langkah 4: Jalankan Generator

Gunakan opsi --setup untuk membuat semua file yang dibutuhkan.

vendor/bin/generate make:crud database/schema/posts.sql --setup=apache

Langkah 5: Konfigurasi Final

    Setup Environment: Salin file .env.example yang baru dibuat menjadi .env.

    cp .env.example .env

    Edit .env: Buka file .env dan isi dengan kredensial database Anda.

    Jalankan Server: Gunakan server bawaan PHP untuk development.

    php -S localhost:8000 -t public

API Anda sekarang sudah berjalan di http://localhost:8000!
2. Memahami Kode yang Dihasilkan

    src/Models/{ModelName}.php: Ini adalah sebuah Data Transfer Object (DTO). Kelas ini tidak memiliki koneksi database. Tujuannya murni untuk merepresentasikan struktur data dari satu baris tabel, membuatnya mudah untuk di-passing antar-layer aplikasi.

    src/Http/Controllers/{ControllerName}.php: Ini adalah "otak" dari API Anda.

        Menggunakan PDO Murni: Semua interaksi database dilakukan menggunakan PDO, memastikan portabilitas.

        Dependency Injection: Koneksi database (PDO) diinjeksikan melalui constructor, sebuah praktik terbaik untuk testing dan fleksibilitas.

        Respons JSON Standar: Semua metode mengembalikan respons JSON yang konsisten.

    bootstrap/database.php: Script sederhana yang membaca file .env Anda dan membuat instance koneksi PDO.

    public/index.php: Sebuah front-controller dan router dasar. Semua request HTTP akan masuk melalui file ini, yang kemudian akan memanggil metode Controller yang sesuai berdasarkan URL dan metode HTTP.

3. Testing API Anda

Gunakan API client seperti [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/), atau curl dari terminal.

Contoh dengan curl untuk API posts:

    GET All Posts (dengan paginasi):

    curl "http://localhost:8000/posts?page=1&per_page=5"

    POST a New Post:

    curl -X POST http://localhost:8000/posts \
    -H "Content-Type: application/json" \
    -d '{"title":"Judul Baru", "body":"Isi dari post baru."}'

    GET a Single Post (ID 1):

    curl http://localhost:8000/posts/1

    UPDATE a Post (ID 1):

    curl -X PUT http://localhost:8000/posts/1 \
    -H "Content-Type: application/json" \
    -d '{"title":"Judul yang Diperbarui", "body":"Isi yang sudah diperbarui."}'

    DELETE a Post (ID 1, Soft Delete):

    curl -X DELETE http://localhost:8000/posts/1

    RESTORE a Post (ID 1):

    curl -X POST http://localhost:8000/posts/1/restore

4. Integrasi ke Proyek yang Sudah Ada

Jika Anda tidak menggunakan mode --setup, Anda hanya mendapatkan Model (DTO) dan Controller. Untuk menggunakannya:

    Pastikan Anda memiliki sebuah mekanisme untuk menyediakan koneksi PDO ke constructor Controller Anda.

    Integrasikan pemanggilan metode-metode Controller ke dalam sistem routing yang sudah Anda miliki.

Contoh:

// Dalam router Anda yang sudah ada
$pdo = // ... dapatkan koneksi PDO Anda
$postController = new App\Http\Controllers\PostController($pdo);

// GET /posts
$router->get('/posts', function() use ($postController) {
    $postController->index();
});