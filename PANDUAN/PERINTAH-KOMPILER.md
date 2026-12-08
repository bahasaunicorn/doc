# Perintah Compiler VieUnicorn 26

CLI pada snapshot sumber yang diaudit menyediakan perintah berikut. Nama dan opsi di bawah mengikuti implementasi pada **cmd/unicorn26/main.go**, bukan daftar aspirasi.

## Bantuan

~~~sh
unicorn26 help
unicorn26 --help
unicorn26 -h
~~~

## Versi

~~~sh
unicorn26 version
unicorn26 --version
unicorn26 -v
~~~

Menampilkan versi VieUnicorn dan OS/arsitektur binary yang sedang berjalan.

## Matriks target

~~~sh
unicorn26 targets
~~~

Menampilkan kombinasi host compiler/VM bootstrap dan statusnya. Ini bukan perintah yang membuktikan bahwa backend native program tersedia untuk semua target.

## Daftar modul runtime parsial

~~~sh
unicorn26 modules
~~~

Menampilkan modul yang dicatat oleh registry runtime sebagai implementasi parsial. Katalog lengkap berada di **pustaka/manifest.json** dan dokumentasi katalog sumber.

## Pemeriksaan sumber

~~~sh
unicorn26 check program.un
~~~

Memuat sumber dan modul yang diimpor, menjalankan lexer/parser, lalu analisis semantik. Jika lolos, CLI menampilkan **OK**. Pemeriksaan ini bukan bukti bahwa seluruh jalur runtime atau setiap fitur program telah diuji.

## Membangun artefak IR

~~~sh
unicorn26 build program.un
unicorn26 build program.un -o hasil.uobj
unicorn26 build program.un --target portable-ir
~~~

Opsi:

- **-o nama** menentukan jalur artefak.
- **--target id** menentukan label target yang dikenal oleh registry target.
- Jika keluaran tidak ditentukan, nama sumber dipakai dengan ekstensi **.uobj**.

Target baku adalah **portable-ir**. Pemilihan target pada perintah **build** tidak membuat kode mesin target; hasilnya tetap artefak IR yang dijalankan VM.

## Menjalankan program

~~~sh
unicorn26 run program.un
unicorn26 run hasil.uobj
~~~

Sumber **.un** dikompilasi melalui frontend bootstrap, kemudian dijalankan oleh runtime. Artefak **.uobj** dibaca terlebih dahulu, lalu program di dalamnya dijalankan oleh runtime yang sama.

## Dump representasi program

~~~sh
unicorn26 dump-ir program.un
unicorn26 dump-ir hasil.uobj
~~~

Mengeluarkan struktur program internal dalam JSON untuk pemeriksaan. Keluaran ini bukan berkas executable.

## Backend native ELF tahap awal

~~~sh
unicorn26 build-native halo.un
unicorn26 build-native halo.un --target linux-x86_64 -o halo
unicorn26 build-native halo.un --target linux-arm64 -o halo-arm64
~~~

Batasan backend native tahap awal:

- Hanya target **linux-x86_64** dan **linux-arm64**.
- Hanya pernyataan **cetak** dengan teks literal.
- Tidak mendukung impor **#masukan**.
- Tidak mengompilasi seluruh bahasa.
- Jika fitur tidak didukung, compiler harus menolak program. Jalur native tidak boleh diam-diam beralih ke VM.

Nama keluaran baku menggunakan nama sumber dan akhiran target ELF.

## Kode keluar

Kode keluar yang tampak pada implementasi CLI:

| Kode | Makna umum |
|---|---|
| 0 | Perintah berhasil |
| 1 | Pemeriksaan, kompilasi, pembacaan, atau eksekusi gagal |
| 2 | Argumen atau perintah tidak sah |

Pesan kesalahan tetap menjadi sumber informasi utama untuk menemukan letak kegagalan.

## Perintah Makefile pada repositori sumber

~~~sh
make build
make test
make test-go
make test-native-hostabi
make build-native-runner
make examples
make vet
make fmt
make clean
make help
~~~

Perintah Makefile dijalankan dari akar repositori sumber, bukan dari repositori dokumentasi.
