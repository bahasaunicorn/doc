# Manifest Proyek dan Ekstensi Berkas

Halaman ini memisahkan kontrak desain ekosistem proyek dari fitur yang benar-benar diproses compiler bootstrap pada snapshot sumber yang diaudit.

## 1. Manifest wajib

Nama berkas manifest proyek yang ditetapkan adalah **unicorn.vie**. Berkas ini memakai ekstensi **.vie** dan berfungsi sebagai manifest orkestrasi, bukan source code umum.

Dalam rancangan ekosistem, manifest diperlukan pada:

- akar monorepo;
- akar setiap aplikasi;
- akar setiap pustaka/paket.

Setiap manifest memiliki lingkup sendiri dan tidak boleh tertukar dengan manifest pada tingkat lain.

## 2. Kontrak monorepo dan paket

Rancangan menetapkan:

1. Monorepo menyatakan aplikasi dan pustaka yang menjadi anggota.
2. Aplikasi menyatakan dependency aplikasi/pustaka yang digunakan.
3. Pustaka menyatakan dependency pustaka secara eksplisit.
4. Pustaka bersama dapat digunakan ulang oleh aplikasi yang bergantung padanya.
5. Pustaka tidak boleh mengakses detail internal aplikasi secara implisit.
6. Compiler memeriksa konflik versi dependency.
7. Compiler memeriksa siklus dependency.
8. Build dapat dilakukan pada lingkup monorepo, aplikasi, atau pustaka.

Dependency harus dideklarasikan, bukan ditemukan melalui akses implisit ke direktori lain.

## 3. Ekstensi yang memiliki definisi peran

| Ekstensi | Peran desain |
|---|---|
| .vie | Manifest orkestrasi proyek/paket; nama berkas wajib unicorn.vie |
| .un | Source utama, logika, dan kode umum VieUnicorn |
| .usitus | Antarmuka web, gaya, logika tampilan, dan efek |
| .uapk | Antarmuka serta komponen aplikasi Android native, activity, dan lifecycle |
| .ujaringan | Jaringan, API, rute, permintaan, dan respons |
| .udb | Skema basis data, query, transaksi, dan migrasi |

Tabel ini merekam peran desain yang telah ditetapkan. Jangan menganggap setiap ekstensi sudah memiliki parser, compiler backend, runtime, atau toolchain siap pakai.

## 4. Status implementasi pada baseline compiler

Snapshot source yang diaudit secara langsung memuat sumber **.un**, memuat berkas dan pustaka melalui loader, dan memiliki CLI compiler bootstrap. Snapshot tersebut belum menjadi bukti bahwa parser **unicorn.vie**, dependency resolver monorepo lengkap, atau compiler khusus untuk semua ekstensi di atas sudah tersedia.

Karena itu:

- jangan menyatakan unicorn.vie sudah dibaca oleh CLI B27 tanpa tes;
- jangan menyatakan .usitus atau .uapk menghasilkan aplikasi siap pasang tanpa backend;
- jangan menyatakan .ujaringan atau .udb mempunyai runtime lengkap tanpa API teruji;
- jangan mengganti .un sebagai source utama tanpa perubahan kontrak yang disetujui.

## 5. Inventaris ekstensi

Dokumentasi ini hanya menuliskan ekstensi yang memiliki deskripsi peran yang dapat dipastikan dari keputusan proyek saat ini. Nama atau fungsi ekstensi tambahan tidak boleh ditebak. Perluas tabel hanya setelah spesifikasi kanonis, contoh, aturan validasi, dan dukungan compiler ditetapkan.

## 6. Bentuk struktur yang dituju

~~~text
proyek/
├── unicorn.vie
├── aplikasi/
│   ├── aplikasi-utama/
│   │   ├── unicorn.vie
│   │   ├── sumber.un
│   │   ├── tampilan.usitus
│   │   ├── android.uapk
│   │   ├── jaringan.ujaringan
│   │   └── data.udb
│   └── aplikasi-lain/
│       └── unicorn.vie
└── pustaka/
    └── pustaka-bersama/
        └── unicorn.vie
~~~

Diagram tersebut adalah contoh struktur rancangan, bukan hasil generator proyek atau persyaratan parser bootstrap saat ini.

## 7. Kriteria penerapan manifest di compiler

- Skema manifest berversi dan tervalidasi.
- Resolusi jalur tidak dapat keluar dari akar proyek tanpa izin eksplisit.
- Dependency dikunci dan konflik versi ditampilkan dengan jelas.
- Siklus dependency ditolak dengan jejak siklus.
- Build aplikasi dan pustaka mempunyai batas akses yang tegas.
- Hasil build deterministik terhadap input dan dependency yang sama.
- Tes mencakup monorepo, satu aplikasi, satu pustaka, shared library, konflik versi, dan siklus.
