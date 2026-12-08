# Bootstrap dan Perjalanan Menuju Self-hosting

## 1. Tujuan akhir

VieUnicorn diarahkan agar dapat membangun compiler VieUnicorn sendiri. Ketika compiler yang sudah dibangun oleh VieUnicorn mampu membangun ulang source compiler yang sama secara konsisten dan dapat diverifikasi, proyek dapat melewati gerbang self-hosting.

Go dipertahankan sebagai bootstrap tahap-0 sampai pengganti VieUnicorn memiliki kesesuaian perilaku dan hasil bootstrap berulang yang terbukti.

## 2. Tahapan migrasi

| Tahap | Sasaran | Posisi yang dicatat |
|---|---|---|
| 0 | Bootstrap Go | Aktif pada jalur produksi B27 |
| 1 | Lexer VieUnicorn | Sudah memiliki implementasi seed awal |
| 2 | Parser VieUnicorn | Parser seed berkembang, cakupan belum penuh |
| 3 | Semantic analyzer VieUnicorn | Pemeriksaan seed masih terbatas |
| 4 | IR writer/reader dan lowering | .uir, VIR-0, CFG-0, CFIR-0/1 tersedia sebagai pipeline seed |
| 5 | Runtime/VM VieUnicorn | VM seed dan runner C11 memiliki subset terpisah |
| 6 | Backend native VieUnicorn | Emitter ELF awal dan runner CFIR tersedia dengan batas berbeda |
| 7 | Bootstrap berulang | Belum dinyatakan selesai |
| 8 | Penghapusan Go | Belum boleh dilakukan |

## 3. Kemajuan pipeline seed

- Bootstrap awal: lexer dan parser seed.
- Tahap semantic: simbol lokal/global, parameter, scope dasar, tipe dasar, dan aturan fungsi.
- Bootstrap 10: Writer seed IR .uir.
- Bootstrap 11–15: Reader, graph, transformasi overlay, verifier, fingerprint.
- Bootstrap 16–17: VIR-0 dan verifier VIR-0.
- Bootstrap 18: CFG-0.
- Bootstrap 19: CFIR-0 dan resolusi jump.
- Bootstrap 20–21: VM-0 dan tagged value.
- Bootstrap 22–24: function runtime, source-level function lowering, dan penguatan semantic fungsi.
- Bootstrap 25: object runtime.
- Bootstrap 26: array runtime.
- Bootstrap 27: assignment indeks larik.
- Checkpoint B28 pada dokumentasi migrasi: driver compiler seed, source loader, writer/reader CFIR .ucfir, dan Host ABI v3.

Kemajuan di atas menjelaskan komponen seed, bukan berarti seluruh komponen telah menggantikan jalur produksi Go.

## 4. Posisi B28 yang tercatat

Dokumen migrasi mencatat **bibit/compiler.un** sebagai driver compiler Stage 0, **bibit/ir_cfir_artifact.un** sebagai writer/reader artefak seed CFIR, dan **bibit/ir_source_loader.un** untuk ekspansi impor berkas .un.

Catatan tersebut menyatakan artefak CFIR dapat diverifikasi dan dijalankan oleh runner yang sesuai. Namun:

- compiler seed belum berhasil dibangun ulang menjadi artefak CFIR siap pakai;
- impor native standar masih bergantung pada Go;
- jalur VM Stage 0 masih menggunakan adapter Go B27;
- Native Host Runtime C belum terhubung sebagai adapter VM seed;
- self-hosting belum tercapai.

## 5. Gerbang penghapusan Go

Go hanya boleh dihapus setelah semua kriteria berikut dipenuhi:

1. Lexer, parser, semantic analyzer, loader, IR produksi, VM produksi, dan backend memiliki pengganti VieUnicorn.
2. Compiler VieUnicorn dapat mengompilasi source compiler-nya sendiri.
3. Bootstrap berulang menghasilkan keluaran yang konsisten dan dapat dibandingkan.
4. Korpus bahasa dan pustaka yang disepakati lulus uji regresi.
5. Perangkat target yang didukung diuji pada OS/arsitektur nyata.
6. Tidak ada jalur produksi yang masih memerlukan implementasi Go yang belum digantikan.

## 6. Prinsip migrasi

- Migrasikan komponen secara bertahap.
- Jaga kontrak sintaks publik.
- Jangan membuat stub yang mengembalikan nilai palsu.
- Pisahkan fixture pengujian dari contoh pengguna.
- Setiap tahap harus menolak input yang belum didukung dengan diagnostik.
- Jangan mengklaim selesai hanya berdasarkan cross-build atau tes pada subset.
- Catat perbedaan hasil bootstrap dan lakukan analisis akar masalah sebelum melanjutkan.

## 7. Referensi sumber

- [Dokumen migrasi Go](https://github.com/bahasaunicorn/unicorn/blob/main/docs/MIGRASI-GO.md)
- [Dokumentasi bootstrap](https://github.com/bahasaunicorn/unicorn/blob/main/docs/BOOTSTRAP.md)
- [Modul seed](https://github.com/bahasaunicorn/unicorn/tree/main/bibit)
