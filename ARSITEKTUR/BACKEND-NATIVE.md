# Backend Native dan Eksekusi Mandiri

Istilah **native** pada VieUnicorn dapat merujuk pada beberapa komponen berbeda. Halaman ini memisahkan backend ELF tahap awal dari Native CFIR Runner C11.

## 1. Backend native ELF pada CLI bootstrap

Perintah:

~~~sh
unicorn26 build-native halo.un --target linux-x86_64 -o halo
~~~

atau:

~~~sh
unicorn26 build-native halo.un --target linux-arm64 -o halo-arm64
~~~

Backend internal/native membuat ELF64 Linux mandiri untuk subset program yang sangat terbatas.

### Fitur yang diterima

- satu atau lebih pernyataan **cetak**;
- setiap keluaran berupa teks literal;
- tidak ada impor melalui **#masukan**.

### Fitur yang ditolak

Backend ini belum mengompilasi ekspresi umum, variabel, fungsi, kontrol alur, objek, larik, pustaka, atau seluruh runtime.

Jika program memakai fitur di luar subset, compiler harus mengeluarkan diagnostik. Backend native tidak boleh diam-diam menjalankan VM sebagai fallback karena hasilnya bukan executable native.

### Batas target

- Linux x86-64: ELF sudah dijalankan pada host menurut dokumen arsitektur sumber.
- Linux ARM64: header ELF telah diverifikasi pada catatan sumber; eksekusi di perangkat ARM64 fisik belum dinyatakan tervalidasi pada snapshot tersebut.
- Android PIE native, Windows PE/COFF, dan macOS Mach-O belum tersedia pada backend ini.

## 2. Native CFIR Runner C11

Runner ini merupakan interpreter native mandiri untuk subset artefak seed **UNICORN26-SEED-CFIR 1.2.0**.

Bangun:

~~~sh
make build-native-runner
~~~

Jalankan:

~~~sh
./dist/vu-cfir-runner program.ucfir
~~~

Bentuk pemanggilan yang mendukung kapabilitas dan argumen program:

~~~sh
./dist/vu-cfir-runner program.ucfir --cap 45 -- /jalur/program
~~~

Gunakan format argumen yang cocok dengan versi runner yang dibangun.

Runner tidak menautkan Go pada fase runtime. Namun, pembuatan artefak compiler dan pemakaian runner tetap merupakan tahapan terpisah pada checkpoint yang didokumentasikan.

## 3. Cakupan runner C11

README runner v5 mencatat dukungan subset berikut:

- nilai kosong, integer 64-bit bertanda, desimal binary64 hingga, teks UTF-8, boolean, referensi objek, dan referensi larik;
- operasi aritmetika dan perbandingan yang tercantum;
- variabel, stack, operasi boolean, dan konkatenasi teks;
- larik, indeks baca/tulis, serta operasi panjang;
- objek, properti baca, dan perbandingan objek;
- pemanggilan fungsi bernama, nested call, dan rekursi;
- jump, branch, output, Host ABI v3, dan pemeriksaan kapabilitas.

Ini adalah subset CFIR yang diimplementasikan, bukan bukti bahwa semua sintaks bahasa dapat dikompilasi atau seluruh API pustaka tersedia.

## 4. Batas Native CFIR Runner

Dokumentasi runner menyebut batas sumber daya, antara lain:

- paling banyak 2.048 larik;
- paling banyak 65.536 elemen larik total;
- paling banyak 8.192 elemen per larik;
- paling banyak 2.048 objek;
- paling banyak 32 properti per objek;
- kedalaman builder objek 64;
- paling banyak 128 call-frame fungsi.

Batas ditujukan untuk gagal secara terkendali ketika dilampaui. Assignment properti objek belum tersedia. Perbandingan struktural pada runner tidak melakukan deep compare rekursif seluruh referensi nested. Host ABI v3 juga tidak menyediakan payload binary64 langsung; nilai desimal dikirim ke operasi host dalam bentuk teks terformat.

## 5. Native Host ABI

Adapter C11 memisahkan efek host dari operasi VM. Operasi yang terdaftar mencakup I/O, berkas, argumen proses, dan waktu.

Batas penting: belum ada filesystem sandbox/root confinement penuh pada adapter C. Capability mask harus diturunkan dan diberlakukan oleh pemanggil yang benar. Jangan menganggap pemeriksaan kapabilitas sama dengan isolasi filesystem lengkap.

## 6. Dua pengertian native yang tidak boleh dicampur

| Komponen | Input | Hasil |
|---|---|---|
| build-native | Sumber .un | ELF Linux untuk subset cetak teks literal |
| Native CFIR Runner | Artefak .ucfir | Eksekusi subset CFIR secara mandiri |

Keduanya adalah pekerjaan native, tetapi berbeda fungsi, format input, cakupan bahasa, dan jalur build.

## 7. Kriteria sebelum menyebut dukungan native selesai

1. Backend menerima fitur bahasa yang diklaim.
2. Hasil executable cocok secara semantik dengan runtime acuan.
3. Target binary sesuai OS, arsitektur, ABI, dan format executable.
4. Pengujian dijalankan pada perangkat target, bukan hanya cross-build.
5. Kegagalan fitur yang belum didukung ditolak secara eksplisit.
6. Batas memori, kapabilitas host, dan operasi filesystem diverifikasi.
