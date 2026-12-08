# Persiapan dan Pemasangan

## 1. Pilih cara penggunaan

Ada dua jalur utama:

1. **Memakai binary distribusi:** gunakan artefak yang dibuat untuk OS dan arsitektur perangkat.
2. **Membangun dari sumber:** ambil repositori compiler, siapkan Go, lalu bangun CLI.

Jangan menyamakan pemasangan binary compiler dengan pemasangan semua pustaka, paket aplikasi, atau backend native.

## 2. Kebutuhan membangun dari sumber

Repositori sumber mendeklarasikan Go module **unicorn26** dan versi bahasa Go **1.23**. Makefile juga menggunakan compiler C untuk menguji Host ABI dan membangun Native CFIR Runner.

Periksa perkakas:

~~~sh
go version
git --version
cc --version
make --version
~~~

Compiler Go dapat dibangun tanpa dependensi Go pihak ketiga berdasarkan struktur module yang diaudit. Sasaran C membutuhkan compiler C11 yang mendukung opsi kompilasi dalam Makefile.

## 3. Ambil sumber

~~~sh
git clone https://github.com/bahasaunicorn/unicorn.git
cd unicorn
~~~

Periksa status sumber:

~~~sh
git status --short
git log -1 --oneline
cat go.mod
~~~

Catat commit yang dipakai. Dokumentasi harus selalu menyebut baseline sumbernya.

## 4. Bangun compiler bootstrap

~~~sh
mkdir -p build
go build -trimpath -o build/unicorn26 ./cmd/unicorn26
./build/unicorn26 version
~~~

Jika proses gagal, simpan keluaran lengkap dan jangan menganggap binary lama sebagai hasil build baru.

## 5. Android dan Termux

Untuk Android, gunakan binary target **android-arm64** pada perangkat ARM64 yang sesuai atau bangun dari toolchain Android yang tepat. Binary Android bukan binary Linux ARM64 biasa: target GOOS dan proses linking harus sesuai.

Repositori sumber mencantumkan artefak bootstrap Android ARM64 pada **dist/unicorn26-android-arm64**. Dokumen platform mengingatkan bahwa cross-build belum membuktikan binary tersebut telah dieksekusi pada setiap perangkat Android.

Langkah verifikasi pada perangkat:

~~~sh
uname -m
getprop ro.product.cpu.abi
./unicorn26 version
./unicorn26 check halo.un
./unicorn26 run halo.un
~~~

Jika binary didapat dari paket, ikuti instruksi resmi paket tersebut. Jangan menjalankan perintah instalasi dari sumber yang tidak diverifikasi.

## 6. Bangun Native CFIR Runner

Runner C11 adalah komponen mandiri yang terpisah dari CLI Go:

~~~sh
make build-native-runner
~~~

Hasil default Makefile berada di **build/vu-cfir-runner**. Target Makefile dapat menyalinnya ke direktori distribusi sesuai proses rilis. Jalur ini memerlukan compiler C11.

Jangan menyimpulkan runner telah terintegrasi ke perintah **unicorn26 run** hanya karena runner berhasil dibangun. Integrasi harus dibuktikan melalui jalur pemanggilan compiler/runtime.

## 7. Verifikasi hasil

~~~sh
make test
make examples
make vet
~~~

Untuk memeriksa Host ABI C saja:

~~~sh
make test-native-hostabi
~~~

Untuk membangun runner:

~~~sh
make build-native-runner
~~~

Catat OS, arsitektur, versi toolchain, commit, perintah, kode keluar, dan hasil aktual. Cross-build, kompilasi, dan uji eksekusi pada perangkat fisik adalah tiga bukti berbeda.

## 8. Paket distribusi dan sumber unduhan

Gunakan kanal distribusi resmi VieUnicorn. Periksa target, ukuran, dan SHA-256 paket sebelum memasang. Installer resmi menyatakan hanya menerima katalog dan paket dari repositori unduhan resmi serta menolak checksum atau ukuran yang tidak sesuai.

Jika katalog suatu jenis paket masih kosong, paket itu belum tersedia. Status tersebut tidak boleh diganti dengan unduhan contoh atau tautan yang tidak nyata.

## 9. Masalah umum

| Gejala | Pemeriksaan |
|---|---|
| Binary tidak dapat dijalankan | Periksa OS, arsitektur, format executable, dan izin berkas |
| Pesan format executable tidak cocok | Pastikan binary Android tidak tertukar dengan Linux |
| Perintah compiler tidak dikenal | Jalankan bantuan CLI dan cocokkan versi binary |
| Impor pustaka ditolak | Periksa nama modul dan status implementasinya |
| Program gagal saat runtime | Catat sumber, pesan galat, dan langkah reproduksi |
| Runner gagal membuka artefak | Pastikan berkas merupakan CFIR yang cocok dengan versi runner |
