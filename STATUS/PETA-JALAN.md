# Peta Jalan Pengembangan

Peta jalan ini merangkum pekerjaan yang tersisa dari kondisi source yang diaudit. Urutan dapat berubah setelah audit teknis dan persetujuan pemilik proyek.

## Tahap A — Menjaga baseline

- Pertahankan kompatibilitas sintaks Gaya A.
- Jaga tes Go, Host ABI, contoh, dan native runner.
- Catat versi format dan checksum artefak distribusi.
- Pastikan status 441 modul selalu berasal dari manifest terkini.
- Perbaiki dokumentasi yang berbeda dengan kode.

## Tahap B — Menyelesaikan pipeline seed

- Lengkapi lexer dan parser seed agar sesuai kontrak bahasa.
- Lengkapi semantic analyzer dan sistem tipe.
- Lengkapi verifier dan loader impor.
- Perluas CFIR untuk konstruksi bahasa yang belum tersedia.
- Bangun compiler seed secara deterministik.
- Uji artefak yang sama pada runner acuan dan runner native.

## Tahap C — Menghubungkan runtime native

- Hubungkan Host ABI native ke VM yang benar.
- Terapkan capability check secara konsisten dari artefak sampai operasi host.
- Putuskan dan uji model pembatasan filesystem.
- Tuntaskan perbedaan perilaku teks UTF-8, desimal, objek, dan error code.
- Uji batas sumber daya serta kegagalan input yang tidak valid.

## Tahap D — Self-hosting

- Compiler VieUnicorn mengompilasi source compiler sendiri.
- Bootstrap kedua menghasilkan artefak yang setara dengan bootstrap pertama.
- Hasil diuji pada host target yang disepakati.
- Reproduksibilitas dan diagnostik diverifikasi.
- Go dilepas hanya sesudah semua gerbang selesai.

## Tahap E — Backend dan platform

- Perluas ELF Linux x86-64 dan ARM64 dari subset cetak ke fitur bahasa yang telah ditentukan.
- Rancang Android PIE dan ABI Android.
- Rancang backend PE/COFF dan Mach-O.
- Pastikan linker, relocation, calling convention, dan debug information sesuai.
- Lakukan uji perangkat fisik untuk setiap klaim dukungan.

## Tahap F — Ekosistem proyek

- Finalisasi skema **unicorn.vie**.
- Implementasikan resolver dependency dan penguncian versi.
- Validasi konflik versi dan siklus dependency.
- Terapkan batas antara aplikasi dan pustaka.
- Implementasikan compiler/validator ekstensi sesuai spesifikasi.
- Sediakan alur build monorepo, aplikasi, dan pustaka.

## Tahap G — Pustaka dan kualitas

- Port modul berdasarkan prioritas dan dependency.
- Tingkatkan status modul hanya setelah seluruh API yang dijanjikan diuji.
- Lengkapi tes Unicode, quoting, fuzzing, resource limit, dan concurrency.
- Periksa API keamanan dan operasi host.
- Sediakan contoh untuk setiap fitur publik yang stabil.

## Gerbang rilis

Rilis tidak dinyatakan siap hanya karena versi berubah. Gerbang minimum:

1. Source dan artefak rilis berasal dari commit yang diketahui.
2. Tes wajib lulus dan kegagalannya dicatat.
3. Binary diperiksa pada OS/arsitektur tujuan.
4. Checksum artefak cocok.
5. Format dan API kompatibel atau memiliki catatan migrasi.
6. Dokumentasi diperbarui.
7. Pemilik proyek menyetujui publikasi.
