# Host ABI dan Kapabilitas

## 1. Tujuan

Host ABI memisahkan instruksi program dari efek yang memerlukan layanan sistem host, seperti terminal, berkas, argumen proses, dan waktu.

Kontrak ini penting karena VM/runner tidak boleh menjalankan operasi host secara sewenang-wenang hanya karena sebuah opcode meminta operasi tersebut.

## 2. Host ABI v3

Dokumentasi adapter native menyatakan:

- Host ABI: **3.0**
- kontrak hasil: **HostCallResult-1**
- ID operasi: string kanonis yang diberikan kepada fungsi pemanggil host
- model kapabilitas: bitmask 7-bit yang sepadan dengan kontrak seed Host ABI
- kode galat stabil untuk operasi, arity, stack, tipe, kapabilitas, I/O, nilai, dan kesalahan internal.

Artefak dan adapter harus menggunakan kontrak versi yang cocok. Perubahan ID operasi, bentuk hasil, atau bitmask merupakan perubahan ABI yang memerlukan tes kompatibilitas.

## 3. Operasi yang didokumentasikan pada adapter C

| Kelompok | ID operasi |
|---|---|
| Keluaran/masukan | io.print_line, io.write, io.newline, io.read_text |
| Berkas | fs.read_text, fs.write_text, fs.append_text, fs.file_size, fs.remove_file, fs.absolute_path |
| Argumen proses | process.arg_count, process.arg_at |
| Waktu | time.unix_seconds |

Operasi murni seperti pembentukan larik dan pengukuran panjang nilai ditangani oleh lapisan VM/runner, bukan adapter efek host.

## 4. Model kapabilitas

Capability mask menentukan operasi host yang diizinkan untuk artefak atau pemanggil. Adapter C memeriksa mask yang diterimanya untuk setiap panggilan.

Keamanan kapabilitas memerlukan rantai yang utuh:

1. compiler mengidentifikasi kebutuhan efek host;
2. artefak menyimpan metadata kebutuhan yang benar;
3. runner memverifikasi metadata;
4. runner menghitung atau menerima izin dari sumber tepercaya;
5. adapter memeriksa izin pada saat operasi dijalankan;
6. kegagalan izin ditolak tanpa efek samping.

Jika salah satu tahap tidak memverifikasi data secara benar, pemeriksaan pada adapter saja tidak cukup.

## 5. Operasi filesystem dan batas isolasi

Adapter C mendokumentasikan pembacaan, penulisan, penambahan, pemeriksaan ukuran, penghapusan berkas, serta normalisasi jalur absolut.

Batas yang dinyatakan pada README adapter:

- belum ada filesystem sandbox/root confinement penuh;
- normalisasi jalur absolut bersifat leksikal;
- symbolic link tidak diselesaikan;
- panjang hasil teks dibatasi 65.535 byte.

Karena itu, jangan menggunakan capability mask sebagai bukti bahwa proses telah terisolasi dari seluruh filesystem host.

## 6. Keterhubungan adapter

Pada snapshot yang diaudit, Native CFIR Runner C11 menautkan adapter Host ABI C. Namun dokumentasi migrasi menyatakan adapter C belum dipanggil oleh **bibit/ir_vm.un**; jalur VM Stage 0 masih menggunakan adapter Go B27.

Artinya, keberadaan adapter native dan runner native tidak membuktikan seluruh VM seed telah berpindah ke adapter C atau compiler produksi telah bebas Go.

## 7. Pengujian

Jalankan tes adapter dari akar repositori sumber:

~~~sh
make test-native-hostabi
~~~

Tes ini mengompilasi dan menjalankan unit test C Host ABI. Untuk integrasi runner, jalankan pengujian artefak CFIR yang sesuai dan periksa hasil aktualnya. Unit test adapter bukan pengganti uji integrasi compiler–artefak–runner.

## 8. Kriteria penerimaan perubahan ABI

- ID operasi, arity, tipe, hasil, dan kode galat terdokumentasi.
- Capability mask diuji untuk operasi yang diizinkan dan ditolak.
- Kegagalan host tidak meninggalkan hasil parsial yang tidak aman.
- Batas ukuran teks dan sumber daya diuji.
- Perilaku path, symlink, dan filesystem confinement dinyatakan jelas.
- Runner dan adapter memakai versi yang kompatibel.
- Tes diferensial dilakukan apabila adapter Go dan C sama-sama menjadi implementasi acuan.
