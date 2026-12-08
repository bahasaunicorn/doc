# Pengujian dan Validasi

## 1. Prinsip

Pengujian harus membuktikan perilaku komponen yang diubah. Pemeriksaan sintaks, uji unit, cross-build, uji eksekusi host, dan uji perangkat fisik adalah bentuk bukti yang berbeda.

Jangan memakai status **lulus** untuk langkah yang hanya berhasil dikompilasi.

## 2. Sasaran Makefile

Jalankan dari akar repositori sumber:

~~~sh
make test
~~~

Menjalankan pengujian Go dan pengujian native Host ABI.

~~~sh
make test-go
~~~

Menjalankan:

~~~sh
go test ./...
~~~

~~~sh
make test-native-hostabi
~~~

Mengompilasi lalu menjalankan tes adapter C11 Host ABI.

~~~sh
make build-native-runner
~~~

Membangun Native CFIR Runner mandiri.

~~~sh
make examples
~~~

Membangun compiler, memeriksa contoh, lalu menjalankannya.

~~~sh
make vet
~~~

Menjalankan pemeriksaan statis Go.

~~~sh
make fmt
~~~

Memformat source Go dengan gofmt. Perintah ini mengubah berkas sumber; tinjau diff sebelum commit.

## 3. Matriks pengujian

Setiap perubahan sebaiknya mencakup kategori yang relevan:

| Kategori | Yang diperiksa |
|---|---|
| Lexer | Token, string, komentar, UTF-8, nomor baris/kolom |
| Parser | Struktur blok, ekspresi, penutup blok, diagnostik |
| Semantic | Nama, scope, signature, tipe, return-path |
| Loader | Impor relatif, deduplikasi, siklus, modul tidak tersedia |
| IR | Serialisasi, pembacaan, versi, integritas, referensi |
| Runtime | Hasil normal, galat, batas indeks, pembagian nol |
| CFIR | Opcode, target jump, stack, metadata, call-frame |
| Host ABI | Arity, tipe, kapabilitas, galat I/O, path |
| Backend | Format executable, ABI, target, perilaku program |
| Platform | Binary benar-benar dijalankan pada OS/arsitektur sasaran |

## 4. Pengujian regresi

Untuk setiap bug:

1. Buat contoh minimal yang menghasilkan bug.
2. Pastikan contoh gagal dengan cara yang benar sebelum perbaikan.
3. Tambahkan fixture atau tes regresi.
4. Terapkan perbaikan.
5. Jalankan tes yang relevan dan seluruh regresi yang terdampak.
6. Bandingkan keluaran runtime dan diagnostik.
7. Catat platform dan versi toolchain.

## 5. Pengujian lintas implementasi

Jika satu program dijalankan oleh VM produksi dan runner CFIR, bandingkan hasilnya untuk subset fitur yang benar-benar didukung oleh keduanya. Pengujian diferensial harus mencakup:

- keluaran dan hasil fungsi;
- error code dan jenis kegagalan;
- aritmetika integer/desimal;
- nilai boolean dan truthiness;
- array dan object;
- batas stack dan call-frame;
- batas jumlah nilai dan sumber daya;
- operasi Host ABI serta kegagalan kapabilitas.

Perbedaan yang disengaja harus dicatat sebagai batas kontrak, bukan disembunyikan.

## 6. Fuzzing dan kasus ekstrem

Prioritaskan string UTF-8, escape/quoting, karakter multibyte, identifier, file terpotong, JSON rusak, indeks negatif/terlalu besar, kedalaman bersarang, siklus impor, stack underflow, relocation tidak sah, dan metadata kapabilitas yang tidak cocok.

Dokumen migrasi sumber menyebut bahwa edge-case Unicode/quoting belum difuzz secara menyeluruh pada checkpoint yang dicatat. Jangan menganggap celah pengujian tersebut telah tertutup tanpa bukti baru.

## 7. Validasi perangkat fisik

Sebelum menyatakan Android ARM64 terdukung penuh, jalankan binary pada perangkat ARM64 nyata. Catat:

- model/SoC dan versi Android;
- ABI aplikasi;
- binary dan checksum;
- versi compiler;
- perintah uji;
- hasil stdout/stderr;
- kode keluar;
- akses filesystem dan kapabilitas yang dipakai.

Cross-build dari host x86-64 bukan pengganti uji eksekusi Android.

## 8. Pelaporan

Gunakan laporan yang menyebut:

- perubahan yang diuji;
- perintah;
- target;
- jumlah tes berhasil/gagal;
- hasil aktual;
- pengujian yang tidak dapat dilakukan;
- batasan yang masih terbuka.

Jangan menyatakan seluruh proyek lulus hanya karena satu paket tes berhasil.
