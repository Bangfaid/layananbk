RUANGTENANG - STARTER NETLIFY (TANPA SUPABASE)

Isi:
- index.html: salinan file index03.html yang diberikan, diganti nama menjadi index.html.
- netlify.toml: konfigurasi publish dan folder Functions.
- netlify/functions/health.mjs: endpoint pemeriksaan backend.
- package.json: dependensi awal Netlify Database, Blobs, dan CLI.

PENTING:
Ini baru fondasi deploy, BELUM migrasi data ke server. Aplikasi HTML asli masih memiliki penyimpanan browser (localStorage/IndexedDB) dan kode sinkronisasi Supabase lama yang konfigurasi kosong. Jangan gunakan dengan data siswa sungguhan dan jangan mengumumkan bahwa chat/data sudah sinkron lintas perangkat.

Langkah setelah upload ke GitHub:
1. Hubungkan repository ke Netlify.
2. Pastikan deploy awal berhasil.
3. Aktifkan Netlify Database dari dashboard/CLI dan buat skema/migrasi.
4. Bangun autentikasi server, otorisasi per-peran, dan RLS PostgreSQL.
5. Migrasikan setiap fitur dari local DB ke API Functions secara bertahap.
6. Pindahkan file ke Netlify Blobs dengan akses privat dan endpoint download terotorisasi.
7. Uji backup/restore, penghapusan, dan akses lintas perangkat sebelum produksi.

Jangan pernah memasukkan password database, token admin, atau secret ke index.html.
