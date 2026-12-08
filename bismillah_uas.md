# Bahan Presentasi UAS MSBD — SumateraMall

## Ringkasan

SumateraMall adalah aplikasi web pencarian dan eksplorasi mall/toko di Sumatra. Aplikasi menggunakan **dua jenis penyimpanan/query katalog**:

1. **Database relasional melalui Laravel Eloquent** untuk akun, katalog yang diimpor, reservasi, voucher, itinerary, sesi, dan log chatbot.
2. **Apache Jena Fuseki (RDF/SPARQL)** untuk pencarian semantik, rekomendasi, perbandingan mall, peta, dan perhitungan anggaran. Chatbot membaca ekspor RDF JSON lokal.

Dengan demikian, SumateraMall bukan hanya situs katalog mall; ia menggabungkan relational database dengan graph/RDF. Data katalog direpresentasikan pada dua tempat dengan URI sumber sebagai penghubung konseptual.

## 1. Gambaran aplikasi dan arsitektur data

### Fitur yang tersedia

- **Beranda dan pencarian toko**: pencarian typo-tolerant pada nama toko, mall, kota, kategori, dan lokasi; filter kota, mall, kategori, rating, dan jam buka.
- **Jelajah mall dan perbandingan**: daftar/detail mall, filter lokasi, serta perbandingan dua mall beserta jumlah toko dan kategori.
- **Peta dan tempat sekitar**: lokasi mall; masjid, ATM, dan toilet sekitar diambil dari OpenStreetMap saat diminta.
- **Rekomendasi dan anggaran**: rekomendasi toko berdasarkan kategori/rating; anggaran dihitung dari level harga RDF atau nilai fallback, jadi bukan harga aktual.
- **Perencana rute**: rute beberapa mall menggunakan Google Routes API atau OpenStreetMap/OSRM sebagai alternatif; rute dapat diekspor sebagai PDF/ICS dan disimpan sebagai itinerary.
- **Chatbot**: mengenali intent dan menjawab pertanyaan yang didukung dari file ekspor TTL JSON; percakapan disimpan sebagai log. Ini bukan chatbot yang menjalankan query SQL untuk menjawab katalog.
- **Akun dan administrasi**: registrasi/login, dashboard admin, pengelolaan voucher, serta pengelolaan status reservasi restoran.
- **Reservasi dan voucher pengguna**: pemesanan meja, klaim voucher gratis, pembelian simulasi voucher berbayar, dan riwayat kepemilikan voucher.

Rute dan pembagian fitur dapat dilihat di [`routes/web.php`](routes/web.php). Gambaran sumber data dan batas fitur juga dijelaskan dalam [`README.md`](README.md).

### Peta controller dan layanan

| Area | Controller/layanan utama | Tanggung jawab |
|---|---|---|
| Beranda dan dashboard | `HomeController`, `AdminController` | Menyajikan mall buka/daftar mall dan ringkasan jumlah pengguna, mall, toko. |
| Katalog | `MallController`, `SearchController` | Detail/daftar/perbandingan mall; filter toko dan pencarian typo-tolerant. |
| Pencarian semantik | `RecommendationController`, `BudgetController`, `SparqlService` | Query Fuseki untuk rekomendasi dan level harga. |
| Lokasi dan rute | `MapController`, `RoutePlannerController`, `OsmService`, `GoogleMapsService` | Data peta, amenitas sekitar, optimasi rute, ekspor PDF/ICS. |
| Chatbot | `ChatbotController`, model `ChatLog` | Membaca ekspor RDF JSON, mendeteksi intent, menyimpan dan mengambil riwayat. |
| Akun dan itinerary | `AuthController`, `ItineraryController`, model `User`/`Itinerary` | Registrasi/login/logout serta penyimpanan dan pengelolaan itinerary per pengguna. |
| Reservasi | `ReservationController`, `Admin\ReservationController` | Membuat/membatalkan reservasi dan memperbarui status oleh admin. |
| Voucher | `VoucherController`, `Admin\VoucherController` | Menampilkan, membuat/mengelola, mengklaim, membeli, dan membayar voucher simulasi. |
| Data masuk | `ImportSumateraMallData`, `GeocodeMalls` | Import katalog JSON ke database dan mengisi koordinat mall dari Nominatim. |

### Relasi tabel utama

```text
provinces 1 ── N cities 1 ── N malls 1 ── N stores
                                      stores N ── M categories
                                             melalui store_categories

users 1 ── N reservations N ── 1 stores
reservations 1 ── N reservation_status_logs
users 1 ── N user_vouchers N ── 1 vouchers
vouchers N ── 0..1 malls
vouchers N ── 0..1 stores
users 1 ── N itineraries
users 1 ── N chat_logs
users 1 ── N favorites
```

Penjelasan tabel dan integritasnya:

- **Katalog** — `provinces`, `cities`, `malls`, `stores`, `categories`, `store_categories`. Setiap kota memiliki `province_id`, setiap mall memiliki `city_id`, dan setiap toko memiliki `mall_id`. Hubungan toko-kategori adalah many-to-many melalui tabel pivot dengan primary key gabungan `(store_id, category_id)`. URI RDF (`resource_uri`) unik di tabel katalog untuk mengidentifikasi sumber data. Skema utamanya ada di [`2026_11_18_040347_create_sumateramall_catalog_tables.php`](database/migrations/2026_11_18_040347_create_sumateramall_catalog_tables.php).
- **Akun** — `users` menyimpan email unik, hash password, dan role. Role ditambahkan oleh [`2026_11_20_150308_add_role_to_users_table.php`](database/migrations/2026_11_20_150308_add_role_to_users_table.php).
- **Voucher** — `vouchers` menyimpan aturan diskon, harga/kuota, masa aktif, dan opsional mall/toko sasaran. `user_vouchers` menghubungkan pengguna dengan voucher serta menyimpan status, kode klaim dan status pembayaran. Ada foreign key, unique code, dan indeks status untuk pencarian.
- **Reservasi** — `reservations` menghubungkan pengguna dengan toko/restoran, berisi kontak, waktu, jumlah tamu, catatan dan status. `reservation_status_logs` menyimpan perubahan status, pelaku, dan waktu sehingga riwayat status dapat ditelusuri.
- **Itinerary** — `itineraries` mengaitkan rencana dengan pengguna/sesi dan menyimpan detail rute sebagai JSON `payload`.
- **Chat dan favorit** — `chat_logs` menyimpan sesi, pesan, jawaban, intent, dan opsional user; `favorites` menyimpan resource URI dan tipe favorit. Tabel favorit sudah ada di skema, tetapi tidak ditemukan route/controller favorit pada rute web saat ini.
- **Tabel infrastruktur Laravel** — migrasi juga menyediakan sesi, cache, queue/jobs, password reset, dan tabel migrasi.

Foreign key, aturan hapus (`cascade`, `restrict`, `nullOnDelete`), unique key, dan indeks ditetapkan pada migrasi. Model Eloquent terkait—misalnya [`Mall`](app/Models/Mall.php), [`Store`](app/Models/Store.php), [`User`](app/Models/User.php), [`Voucher`](app/Models/Voucher.php), dan [`Reservation`](app/Models/Reservation.php)—mendefinisikan relasi yang digunakan controller.

### Alur data katalog

[`ImportSumateraMallData`](app/Console/Commands/ImportSumateraMallData.php) membaca `storage/app/rdf_import.json`, lalu mengimpor bertahap provinsi → kota → mall → toko → kategori → relasi toko-kategori. `updateOrCreate` menggunakan URI sebagai kunci sehingga pengulangan import memperbarui record yang sama; satu transaksi membungkus seluruh import agar kegagalan tidak meninggalkan sebagian hasil.

Di sisi RDF, [`SparqlService`](app/Services/SparqlService.php) mengirim SPARQL ke Fuseki. Contohnya rekomendasi/perbandingan/peta membaca graph, sementara pencarian dan pengelolaan transaksi memakai model Eloquent. Karena ada dua representasi katalog, kesesuaian URI/nama antara database relasional dan graph penting untuk hasil yang konsisten.

## 2. Masalah nyata yang diselesaikan

### Bagi pengunjung

- Mengurangi waktu mencari **toko apa yang ada di mall mana**, termasuk pencarian yang masih menemukan hasil ketika terdapat salah ketik.
- Membantu memilih mall berdasarkan kota/provinsi, rating, kategori, jam buka, dan perbandingan informasi.
- Mengurangi kebingungan saat merencanakan kunjungan beberapa mall melalui rute, perkiraan jarak/waktu, dan ekspor itinerary.
- Memberi perkiraan biaya makan dan rekomendasi yang lebih terarah; angkanya tetap estimasi, bukan harga real-time.
- Menampilkan amenitas sekitar dan memungkinkan reservasi/penggunaan voucher dari aplikasi.
- Menyediakan tanya-jawab katalog dalam bahasa natural untuk pertanyaan yang didukung chatbot.

### Bagi pengelola

- Memusatkan katalog mall/toko yang berasal dari dataset RDF dan memudahkan sinkronisasi/import berulang.
- Mengelola voucher, masa aktif, kuota, klaim/pembayaran simulasi, dan relasi voucher ke mall/toko.
- Melihat reservasi masuk dan mengubah statusnya dengan catatan serta log perubahan.
- Melihat ringkasan jumlah pengguna, mall, dan toko pada dashboard admin.
- Menyediakan data interaksi chatbot yang dapat digunakan untuk analisis intent melalui komponen SQL opsional.

## 3. Keamanan database: yang diterapkan dan batasnya

### Kontrol yang terlihat di kode

1. **Kredensial lewat konfigurasi environment**  
   [`config/database.php`](config/database.php) membaca host, database, username, password, dan pengaturan koneksi dari environment. `.env` dikecualikan dari Git oleh [`.gitignore`](.gitignore); [`.env.example`](.env.example) hanya contoh konfigurasi. Jangan mempresentasikan nilai `.env` lokal sebagai nilai produksi.

2. **Query relasional memakai Eloquent/binding**  
   Sebagian besar query dibentuk melalui Eloquent (`where`, `whereHas`, `exists`, relasi), yang memisahkan nilai input dari SQL. Contoh khusus: pencocokan kategori memakai `whereRaw('LOWER(category_text) = ?', [...])`, yaitu placeholder parameter, bukan menyisipkan teks pengguna langsung ke SQL. Filter request divalidasi terlebih dahulu.

3. **Input dan alur bisnis divalidasi**  
   Controller membatasi tipe/rentang, panjang string, status yang diizinkan, foreign key yang harus ada, dan format ID/URI. Contoh berada di [`SearchController`](app/Http/Controllers/SearchController.php), [`ReservationController`](app/Http/Controllers/ReservationController.php), dan controller voucher admin. Untuk SPARQL, [`SparqlService`](app/Services/SparqlService.php) mengizinkan resource internal berdasarkan tipe/slug; nilai literal dikodekan dengan `json_encode`. Ini perlindungan query RDF, bukan prepared statement SQL.

4. **Password di-hash, bukan disimpan sebagai teks biasa**  
   [`User`](app/Models/User.php) menggunakan cast `password => hashed`; password dan remember token disembunyikan dari serialisasi model. Registrasi menerapkan konfirmasi dan minimum delapan karakter di [`AuthController`](app/Http/Controllers/AuthController.php). Hash password bersifat satu arah, berbeda dari enkripsi yang bisa dibuka kembali.

5. **Autentikasi, role aplikasi, dan ownership**  
   Route transaksi/itinerary memerlukan `auth` dan middleware `user`; route `/admin` dibatasi middleware `admin`. Alias middleware didaftarkan di [`bootstrap/app.php`](bootstrap/app.php), sedangkan [`AdminMiddleware`](app/Http/Middleware/AdminMiddleware.php) dan [`UserMiddleware`](app/Http/Middleware/UserMiddleware.php) memeriksa `users.role`. Itinerary dan riwayat reservasi diambil melalui relasi milik pengguna, mencegah pengguna biasa membaca record pengguna lain melalui alur tersebut.

6. **Konsistensi dan konkurensi transaksi**  
   Pembelian/klaim/pembayaran voucher dan perubahan reservasi memakai `DB::transaction`. Alur voucher juga mengunci row voucher dengan `lockForUpdate` sebelum mengecek kuota lalu menaikkan jumlah klaim. Pembuatan reservasi dan log status dibungkus satu transaksi. Foreign key, unique constraint, dan indeks menegakkan integritas tambahan di database.

7. **Pembatasan laju endpoint tertentu**  
   Route chatbot dibatasi 10 request/menit dan endpoint amenitas 20 request/menit. Ini membantu mengurangi penyalahgunaan endpoint, tetapi bukan pengganti hak akses database.

### Batas keamanan yang harus disampaikan

- **Role-based access adalah kontrol di aplikasi**, bukan role/grant database. Tidak tampak konfigurasi row-level security atau pembatasan hak akses SQL per pengguna aplikasi. Hak akses akun database bergantung konfigurasi deployment dan tidak dapat disimpulkan dari kode.
- **Tidak ada bukti enkripsi kolom sensitif atau enkripsi-at-rest yang diwajibkan aplikasi.** `SESSION_ENCRYPT` pada contoh environment bernilai `false`; catatan reservasi/nomor telepon, isi chat, dan payload itinerary tersimpan sebagai data biasa. `APP_KEY` tersedia untuk fasilitas enkripsi Laravel, tetapi keberadaan key saja tidak berarti kolom-kolom tersebut dienkripsi.
- **Koneksi TLS database tidak diwajibkan secara eksplisit di konfigurasi yang terlihat.** Sertifikat SSL MySQL opsional dan konfigurasi PostgreSQL memakai nilai default `sslmode` `prefer`; keamanan jaringan perlu dikonfirmasi pada server.
- **Chatbot dikecualikan dari pemeriksaan CSRF** di `bootstrap/app.php`, tetapi route memiliki throttle dan input divalidasi. Ini kontrol request web, bukan perlindungan data database.
- [`.env.example`](.env.example) memilih `DB_CONNECTION=pgsql`, sedangkan [`README.md`](README.md) menjelaskan setup MySQL dan file SQL akademik manual menggunakan sintaks MySQL. Beberapa query controller menggunakan `ILIKE` (PostgreSQL). Konfigurasi aktual perlu diselaraskan sebelum deploy; contoh environment bukan bukti koneksi runtime yang aktif.
- [`database/sql/sumateramall-academic-components.sql`](database/sql/sumateramall-academic-components.sql) **bukan migrasi Laravel otomatis**: README meminta operator menjalankannya manual pada MySQL setelah migrasi dan akun DB memerlukan privilege trigger/routine/index. Jangan menganggap trigger/procedure/view tersebut aktif hanya karena file tersedia.

## 4. Contoh query kompleks yang benar-benar ada

### Contoh 1 — Filter toko dengan relasi dan kategori

File: [`app/Http/Controllers/SearchController.php`](app/Http/Controllers/SearchController.php), method `filter()`.

```php
$query = Store::with(['mall.city.province', 'categories']);

if ($cityId !== null) {
    $query->whereHas('mall', function ($mallQuery) use ($cityId) {
        $mallQuery->where('city_id', $cityId);
    });
}

if ($mallId !== null) {
    $query->where('mall_id', $mallId);
}

if ($categoryId !== null) {
    $category = Category::findOrFail($categoryId);

    $query->where(function ($storeQuery) use ($category) {
        $storeQuery
            ->whereRaw('LOWER(category_text) = ?', [mb_strtolower($category->name)])
            ->orWhereHas('categories', function ($categoryQuery) use ($category) {
                $categoryQuery->where('categories.id', $category->id);
            });
    });
}

if (isset($validated['min_rating'])) {
    $query->where('rating', '>=', $validated['min_rating']);
}
```

**Alur baris demi baris:**

1. `Store::with(...)` meminta Eloquent memuat mall → kota → provinsi dan kategori toko sekaligus; ini mengurangi query berulang saat hasil ditampilkan.
2. `whereHas('mall', ...)` hanya memilih toko yang mall-nya berada di kota terpilih. Eloquent menerjemahkan pemeriksaan relasi ini menjadi kondisi SQL relasional (umumnya `EXISTS`).
3. `where('mall_id', ...)` menambahkan filter langsung pada foreign key mall.
4. `Category::findOrFail` memastikan kategori yang dirujuk memang ada.
5. Grup `where(...)` membuat dua cara pencocokan kategori sebagai kondisi **OR**: teks kategori lama (`category_text`) atau relasi many-to-many melalui `categories`.
6. `whereRaw` tetap menggunakan `?` dan array binding, jadi nama kategori tidak digabung sebagai fragmen SQL.
7. Jika rating minimum dikirim, `where('rating', '>=', ...)` menambahkan batas rating menggunakan binding.
8. `$query->get()` (sesudah blok filter pada file) mengeksekusi query dan mengambil record yang lolos.

### Contoh 2 — Perbandingan mall dengan subquery agregasi RDF

File: [`app/Http/Controllers/MallController.php`](app/Http/Controllers/MallController.php), method `compare()`. **Ini SPARQL ke Fuseki, bukan SQL relasional.**

```sparql
SELECT ?mall ?name ?city ?province ?dbId ?storeCount ?categoryCount
WHERE {
    VALUES (?selectedName ?dbId) {
        {$values}
    }

    ?mall a mm:Mall ;
          schema1:name ?name ;
          mm:inCity ?cityResource .
    FILTER(STR(?name) = STR(?selectedName))
    ?cityResource schema1:name ?city .

    OPTIONAL {
        ?mall mm:inProvince ?provinceResource .
        ?provinceResource schema1:name ?province .
    }

    OPTIONAL {
        SELECT ?mall
            (COUNT(DISTINCT ?store) AS ?storeCount)
            (COUNT(DISTINCT ?category) AS ?categoryCount)
        WHERE {
            ?store a mm:Store ;
                   mm:locatedIn ?mall .
            OPTIONAL { ?store mm:hasCategory ?category . }
        }
        GROUP BY ?mall
    }
}
ORDER BY ?name
```

**Alur baris demi baris:**

1. `SELECT` menentukan kolom mall, identitas database relasional, dan jumlah toko/kategori yang akan ditampilkan.
2. `VALUES` menyuntikkan pasangan nama mall dan ID relasional yang sebelumnya diambil dari database SQL. Nilai nama dikodekan lewat `SparqlService::literal`.
3. Pola `?mall ... ?name ... ?cityResource` mencari resource bertipe mall, nama, dan resource kota; pola `?cityResource ... ?city` mengambil label kotanya. Rangkaian pola ini bekerja seperti join pada graph.
4. `FILTER` membatasi hasil ke nama yang dipilih pengguna.
5. `OPTIONAL` provinsi mempertahankan hasil mall walaupun relasi provinsi tidak tersedia.
6. Subquery `OPTIONAL` menghitung toko dan kategori untuk setiap mall.
7. `COUNT(DISTINCT ...)` menghindari penghitungan ganda akibat beberapa relasi kategori pada toko.
8. `GROUP BY ?mall` menghasilkan satu agregat per mall; `ORDER BY ?name` mengurutkan hasil.

### Contoh 3 — View agregasi aktivitas chatbot di SQL

File: [`database/sql/sumateramall-academic-components.sql`](database/sql/sumateramall-academic-components.sql). Ini SQL MySQL manual yang **perlu dijalankan terpisah**.

```sql
CREATE OR REPLACE VIEW vw_chat_intent_activity AS
SELECT
    DATE(created_at) AS activity_date,
    COALESCE(intent_detected, 'unknown') AS intent,
    COUNT(*) AS interaction_count,
    COUNT(DISTINCT session_id) AS session_count
FROM chat_logs
GROUP BY DATE(created_at), COALESCE(intent_detected, 'unknown');
```

**Alur baris demi baris:**

1. `CREATE OR REPLACE VIEW` membuat atau mengganti view bernama `vw_chat_intent_activity`; view ini menyimpan definisi query, bukan salinan hasil agregasi.
2. `DATE(created_at)` mengelompokkan waktu berdasarkan tanggal tanpa jam.
3. `COALESCE(intent_detected, 'unknown')` mengganti nilai `NULL` pada intent menjadi `unknown`.
4. `COUNT(*)` menghitung jumlah interaksi pada tiap kelompok.
5. `COUNT(DISTINCT session_id)` menghitung sesi unik, bukan jumlah baris chat.
6. `GROUP BY` memakai dimensi tanggal dan intent yang sama dengan kolom hasil, sehingga dashboard/analisis dapat membaca agregat harian per intent.

### Catatan transaksi yang juga penting untuk presentasi

Pada [`app/Http/Controllers/VoucherController.php`](app/Http/Controllers/VoucherController.php), `purchase()` menjalankan transaksi, mengunci voucher (`lockForUpdate`), mengecek status/kuota dan kepemilikan, lalu membuat `user_vouchers`. Alur `pay()` kembali mengunci transaksi, mengubah status kepemilikan menjadi aktif, dan menaikkan `claimed_count`. Tujuannya menjaga perubahan kuota dan kepemilikan tetap konsisten ketika beberapa pengguna bertransaksi bersamaan.

## Kesimpulan singkat untuk disampaikan

> “SumateraMall memakai database relasional untuk identitas dan transaksi pengguna, serta Fuseki/RDF untuk eksplorasi semantik katalog. Relasi FK, validasi input, Eloquent binding, hashing password, middleware role, dan transaksi sudah diterapkan. Namun role masih dikendalikan di aplikasi, enkripsi data sensitif dan privilege database bergantung deployment, dan SQL akademik MySQL di folder `database/sql` harus dijalankan manual serta perlu diselaraskan dengan konfigurasi PostgreSQL pada `.env.example`.”
