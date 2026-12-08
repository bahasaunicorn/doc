# Pemecahan Masalah VieUnicorn 26

Halaman ini membantu mengisolasi masalah CLI, sumber, artefak, runtime, dan platform. Perintah harus dijalankan dari lingkungan tempat binary VieUnicorn benar-benar dipasang.

## 1. Kumpulkan informasi awal

Sebelum mengubah source atau memasang ulang paket, catat:

~~~sh
unicorn26 version
unicorn26 targets
unicorn26 modules
uname -a
~~~

Untuk Android/Termux, tambahkan:

~~~sh
getprop ro.product.cpu.abi
getprop ro.build.version.release
~~~

Catat versi binary, OS, arsitektur, commit, perintah, pesan galat lengkap, dan kode keluar.

## 2. Binary tidak dapat dijalankan

Periksa:

- OS target binary;
- arsitektur CPU;
- ABI dan linker;
- izin executable;
- file rusak atau unduhan terpotong;
- apakah binary Android tertukar dengan binary Linux.

Jangan hanya membandingkan nama arsitektur. Android dan Linux ARM64 bukan target executable yang saling dapat dipertukarkan.

## 3. Perintah tidak dikenal

Tampilkan bantuan:

~~~sh
unicorn26 help
~~~

Cocokkan perintah dengan versi binary yang sedang dijalankan. CLI B27 yang diaudit menyediakan **version**, **targets**, **modules**, **check**, **build**, **build-native**, **run**, dan **dump-ir**. Perintah dari checkpoint yang lebih baru tidak otomatis ada pada binary lama.

## 4. Sumber ditolak oleh check

Jalankan:

~~~sh
unicorn26 check program.un
~~~

Periksa:

1. penutup blok;
2. indentasi;
3. kata kunci;
4. nama variabel dan fungsi;
5. jumlah serta tipe argumen;
6. impor yang dibutuhkan;
7. apakah fitur memang didukung pada compiler tersebut.

Minimalisasi sumber sampai tersisa konstruksi yang menyebabkan galat. Jangan mengubah banyak bagian sekaligus karena akan mempersulit analisis akar masalah.

## 5. Impor pustaka ditolak

Compiler mengenal katalog yang lebih luas daripada runtime yang diimplementasikan. Pada manifest snapshot yang diaudit, statusnya 22 **runtime-partial** dan 419 **catalogued-pending**.

Jika modul tercatat tetapi belum diporting, loader menolak impor. Periksa [status pustaka](../REFERENSI/PUSTAKA-STANDAR.md) dan manifest sumber. Jangan membuat fungsi pengganti yang hanya mengembalikan nilai tetap untuk melewati penolakan.

## 6. Artefak tidak dapat dibaca

Pastikan ekstensi dan runtime cocok:

| Format | Tujuan |
|---|---|
| .uobj | IR produksi bootstrap |
| .uir | AST datar seed IR |
| .ucfir | Artefak seed CFIR checkpoint B28 |

Format tersebut tidak dapat dipertukarkan. Periksa versi format, checksum, sumber pembuat artefak, dan versi reader/runner.

## 7. Program gagal saat run

Isolasi sumber dengan menghapus sementara bagian yang tidak terkait. Periksa input, indeks larik, pembagian nol, nilai yang tidak terdefinisi, dan impor. Catat apakah kegagalan terjadi pada runtime produksi Go atau Native CFIR Runner C11; kedua jalur memiliki cakupan dan kontrak yang berbeda.

## 8. build-native menolak program

Backend ELF awal hanya mendukung pernyataan **cetak** dengan teks literal dan tanpa **#masukan**. Variabel, ekspresi, fungsi, perulangan, objek, larik, dan pustaka berada di luar subset ini.

Gunakan IR/VM untuk fitur yang belum didukung, atau kecilkan program menjadi subset native yang sah. Jangan menganggap penolakan sebagai bukti bahwa compiler seharusnya diam-diam beralih ke VM.

## 9. Android ARM64

Cross-build bukan uji perangkat. Jalankan binary langsung di perangkat, periksa ABI, dan lakukan uji versi, check, run, I/O, dan akses berkas yang relevan. Catat hasil aktual dan jangan menyatakan dukungan seluruh perangkat Android dari satu perangkat uji.

## 10. Native CFIR Runner gagal

Periksa:

- apakah artefak benar-benar format CFIR yang didukung;
- versi format dan versi runner;
- apakah opcode berada pada subset runner;
- metadata stack, relocation, dan target branch;
- batas jumlah array/object dan call-frame;
- capability mask yang diberikan;
- apakah file host yang diminta dapat diakses.

Runner harus menolak opcode atau metadata yang tidak sah. Jangan menghapus verifikasi untuk memaksa program berjalan.

## 11. Format laporan bug

Gunakan susunan berikut ketika melaporkan masalah:

~~~text
Judul:
Versi VieUnicorn:
Commit sumber:
OS dan arsitektur:
Perintah:
Masukan minimal:
Keluaran aktual:
Keluaran yang diharapkan:
Kode keluar:
Apakah dapat diulang:
Tes yang sudah dicoba:
~~~

Jangan sertakan token, kata sandi, kunci privat, data pribadi, atau isi berkas rahasia dalam laporan.
