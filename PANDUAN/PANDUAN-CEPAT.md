# Panduan Cepat VieUnicorn 26

Panduan ini membawa pengguna dari berkas sumber pertama sampai menjalankan program melalui compiler bootstrap.

## 1. Siapkan lingkungan

Repositori sumber menggunakan Go module dengan deklarasi versi bahasa Go 1.23. Untuk membangun dari sumber, siapkan Go yang sesuai dan Git.

Unduh atau klon sumber resmi:

~~~sh
git clone https://github.com/bahasaunicorn/unicorn.git
cd unicorn
~~~

Jika hanya ingin memakai binary distribusi, gunakan paket resmi yang sesuai dengan sistem operasi dan arsitektur perangkat. Jangan memakai binary Linux sebagai pengganti binary Android.

## 2. Tulis program pertama

Buat berkas bernama **halo.un**:

~~~un
program "Halo VieUnicorn"
    cetak "Halo, dunia!"
selesai
akhir
~~~

Aturan dasar:

- Satu pernyataan pada setiap baris.
- Isi blok memakai indentasi empat spasi.
- Kepala blok tidak memakai titik dua.
- Pernyataan tidak diakhiri titik koma.
- Gunakan kata kunci penutup blok yang sesuai.

## 3. Bangun compiler

Dari akar repositori sumber:

~~~sh
go build -trimpath -o build/unicorn26 ./cmd/unicorn26
~~~

Atau gunakan sasaran Makefile:

~~~sh
make build
~~~

## 4. Periksa dan jalankan program

~~~sh
./build/unicorn26 version
./build/unicorn26 check halo.un
./build/unicorn26 run halo.un
~~~

Perintah **check** memuat sumber, memeriksa sintaks dan analisis semantik, lalu melaporkan keberhasilan atau galat. Perintah **run** menjalankan sumber melalui runtime bootstrap.

## 5. Bangun IR portabel

~~~sh
./build/unicorn26 build halo.un -o halo.uobj
./build/unicorn26 run halo.uobj
~~~

Berkas **.uobj** adalah artefak IR produksi VieUnicorn pada jalur compiler bootstrap. Artefak tersebut bukan executable mesin mandiri; programnya dijalankan oleh VM yang sesuai.

## 6. Lihat representasi program

~~~sh
./build/unicorn26 dump-ir halo.un
~~~

Perintah ini mencetak representasi struktur program internal dalam JSON. Keluaran tersebut berguna untuk pemeriksaan, tetapi jangan menyamakannya dengan dump kode mesin atau format seed **.uir**.

## 7. Periksa target dan modul

~~~sh
./build/unicorn26 targets
./build/unicorn26 modules
~~~

- **targets** menampilkan matriks host compiler/VM bootstrap.
- **modules** menampilkan modul yang memiliki implementasi runtime parsial pada registry compiler.

Daftar target tidak menjamin semua binary tersedia atau telah diuji pada perangkat fisik. Daftar modul parsial juga bukan daftar seluruh katalog pustaka.

## 8. Contoh yang disediakan sumber

- **contoh/halo.un** — keluaran teks sederhana.
- **contoh/fungsi-larik.un** — fungsi, larik, dan penugasan elemen.
- **contoh/kendali-alur.un** — perulangan dan percabangan.
- **contoh/native-halo.un** — contoh untuk jalur backend native tahap awal.

Jalankan semua contoh melalui:

~~~sh
make examples
~~~

## 9. Langkah belajar berikutnya

Pelajari [sintaks dan struktur program](../REFERENSI/SINTAKS-DAN-STRUKTUR-PROGRAM.md), lanjutkan dengan [tipe data dan operator](../REFERENSI/TIPE-DATA-VARIABEL-OPERATOR.md), kemudian [fungsi dan kendali alur](../REFERENSI/KENDALI-ALUR-DAN-FUNGSI.md).

Jika perintah atau contoh tidak cocok dengan binary yang digunakan, catat keluaran **version**, target perangkat, dan commit sumber. Jangan menganggap dokumentasi B27 otomatis menjelaskan fitur dari checkpoint pengembangan yang lebih baru.
